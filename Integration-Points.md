**Last updated:** Aug 2026, against `main` commit `eb2becd` ("Merge FOF halo seeding, blackhole physics, and star feedback into main"). Note in particular that `star_radiation()` moved to the end-of-step hook on 21 July 2026, and that `Star_feedback_radiation` was promoted to `main` in early Aug 2026 — every reference below to "this branch" means `main`.

**Scope:** The code *outside* `src/stars/` and `src/blackholes/` that those two modules depend on, call into, or are called from. Written for someone who has already read the technical reference and wants to know where to look next when something doesn't behave as expected.

Neither module is self-contained. They're extensions bolted onto specific, mostly pre-existing hook points in AREPO. This document is a map of those hook points, ordered roughly by how central each one is to daily development work.

---

## 1. The integration spine: `src/main/run.c`

This is the single most important file outside the two modules themselves, because it's where every star/BH physics routine is actually invoked, once per timestep, in a specific order. Two functions carry almost all of it — and both are **pre-existing AREPO extension hooks** that ship as no-ops in public AREPO. This fork's entire star/BH physics program is, structurally, "just" a very elaborate filling-in of these two functions:

**`calculate_non_standard_physics_prior_mesh_construction()`** (run.c:390) — called once per step, before the Voronoi mesh is (re)built. All physics is guarded by `if(All.Time > 0)` and the relevant derived `_ACTIVE` flags:

```
fof_seeding()                                      # FIND_HALOS, at halo-finding intervals (retired, see below)
sfr_create_star_particles()                        # COOLING+USE_SFR, population-particle mode
individual_starbystar_formation()                  # INDIVIDUAL_STAR_BY_STAR_FORMATION
star_in() → star_update_timesteps() → star_prep() → star_density()   # STAR_FEEDBACK_ACTIVE
bh_update_timesteps() → bh_density()               # BH_ACTIVE
bh_accretion() → bh_swallow()                      # BH_ACCRETION_ACTIVE
bh_feedback()                                      # BH_THERMAL_FEEDBACK
bh_jet_density() → bh_jet_feedback()               # BH_JET_FEEDBACK (not operational)
```

**`calculate_non_standard_physics_end_of_step()`** (run.c:449) — called once per step, after the gravity/hydro second half-kick:

```
star_radiation()                     # STAR_RADIATION_ACTIVE — moved here 21 Jul 2026, "needs testing"
star_perform_end_of_step_physics()   # WINDS || RADIATION_PRESSURE || SUPERNOVAE
bh_perform_end_of_step_physics()
cooling_and_starformation()   (or cooling_only() if USE_SFR is off)
```

**Separately, after `calculate_non_standard_physics_end_of_step()`, in the main loop itself** (not inside either hook function) — added by the `merge-fof-into-star-feedback` merge: the on-the-fly FOF-seeding synchronisation check.

```
if(All.Time >= All.NextTimeOfHaloFinding && All.HighestActiveTimeBin == All.HighestOccupiedTimeBin)
  fof_seeding_list() → seed_black_holes_from_events()   # HALO_SEEDING / BLACKHOLE_SEEDING
```

This is gated on full particle synchronisation (`HighestActiveTimeBin == HighestOccupiedTimeBin`), because the donor gas-cell indices identified during the FOF pass are only valid at that point, and a new black hole particle can only be safely injected there — before the next domain decomposition. This **replaces** the old `fof_seeding()` call shown in the prior-mesh-construction block above, which was the retired `FIND_HALOS` mechanism — if you see `fof_seeding()` still being called from inside `calculate_non_standard_physics_prior_mesh_construction()` in a checkout, that checkout predates the Phase 8 merge. See `documentation/source/fof_halo_seeding.md` for the full seeding pipeline and channel list.

⚠️ `star_radiation()` used to run in the prior-mesh-construction hook; it was moved to the end of the step on 21 July 2026 (commit `ea772a6`, explicitly flagged "needs testing"). Radiation therefore now sees the *post-hydro, post-kick* state of the step, with feedback quantities (`StarMassFeed` etc.) still pending on the cells — which is why the radiation module reads conserved `mass + StarMassFeed` rather than primitive density.

**Mid-hydro-step, separately:** `star_feedback()` (mechanical feedback — winds/supernovae, gated by `#if defined(WINDS) || defined(SUPERNOVAE)`) is called right after `exchange_primitive_variables_and_gradients()` and before `compute_interface_fluxes()` (run.c:296) — i.e. mechanical feedback is injected as a source term *within* the hydro step, not as a bracketing "extra physics" call like everything else above.

**Why this matters in practice:** the ordering here is the real source of truth for the physics, not anything inside the modules themselves. Density must run before feedback (feedback needs neighbor properties); accretion must run before swallow (swallow consumes what accretion decided); BH density before BH accretion; FOF seeding needs full synchronisation, unlike everything else in this list. If you're debugging something that looks like a one-step lag (e.g. a star radiates using yesterday's density), this file — and the exact call order above — is usually where the answer is, not in `star_radiation.c` itself.

---

## 2. The data model: `src/main/allvars.h`

Both modules only function because AREPO's core `P` (particle) and `SphP` (gas cell) structs were extended. This is the first file to open when adding any new physics quantity, because it's the only place a field can be declared such that every subsystem (I/O, domain exchange, restart) picks it up consistently.

- **`P[i].SID`** / **`P[i].BhID`** (`#ifdef STARS` / `#ifdef BLACKHOLES`) — the link from a generic particle to its `SP[]` / `BhP[]` companion struct (accessed via the `SPP(i)`/`BPP(i)` macros described in the technical reference).
- **`SphP[i].Host`**, **`StarMassFeed`**, **`StarMetalsFeed`**, **`StarMomentumFeed[3]`**, **`StarEnergyFeed`** — where mechanical (wind/SN) feedback actually lands on a gas cell.
- **`SphP[i].HostHaloMass`** (`#ifdef HALO_SEEDING`, added by the `merge-fof-into-star-feedback` merge) — the FOF mass of the gas cell's host halo (0 if not in a halo), refreshed at every FOF pass by `fof_seeding_tag_host_halo_mass()`. Used elsewhere in the code, e.g. to select star formation mode by halo mass under `SF_THRESHOLD_HALO_MASS_DEPENDENT`.
- **`SphP[i].DtauOverLength_E[WAVEBANDS]`** / **`DtauOverLength_N[WAVEBANDS]`**, **`Absorbed[WAVEBANDS]`** — per-band optical depth per unit length (energy- and photon-weighted, replacing the older single `Kappa` field in the 21 July 2026 restructuring) and absorbed radiation (a `WavebandData {Photons, Energy}` pair), populated by `update_dtau()` and the ray-tracing tree walk respectively.
- **`SphP[i].PE_VolHeatingRate`**, **`H2_DissociationRate`**, **`HI/HeI/HeII_HeatingRate`**, **`HI/HeI/HeII_IonizationRate`**, **`RT_Timestep`** — the derived rates that `radiation_feedback()` computes and that Grackle (see §6) then consumes.
- **`BhMassDrain`**, **`StarMassDrain`** — the gas-side bookkeeping fields that `sf_massdrain.c` and BH accretion drain against.
- **`HaloSeeds`** (`#ifdef HALO_SEEDING`) — not a per-particle field but a global registry (`HaloSeedRegistry` type, declared in `fof_seeding.h`) tracking already-seeded halos so they aren't reseeded; persisted across restarts (see §5).
- **The `GrackleSpecies(i)` / `GrackleSpeciesConserved(i)` macros** (`#define GrackleSpecies(i) PScalars[(i)]`, `#define GrackleSpeciesConserved(i) PConservedScalars[(i)]`) — chemistry species ride on AREPO's *generic* passive-scalar array (`PScalars`/`PConservedScalars`), the same array metals (`GasMetallicity`/`GasMetals`) and the jet tracer (`JetTracer`/`JetTracerConserved`) use. This is a shared, finite-sized array — adding a new advected species means checking `PASSIVE_SCALARS` sizing and index assignment here, not just adding a field. Since 21 July 2026, the radiation and feedback modules deliberately read the **conserved** variants (`GrackleSpeciesConserved`, `GasMetals`, mass/volume) rather than primitives, which can be stale on foreign neighbours. Beware: `GasMetals` is itself a macro that expands against `SphP` — use the underlying `Metals` scalar index outside the `SphP` struct (the 23 July commit fixed exactly this).

If you ever add a new feedback channel or radiation band, this is where the new field goes first — everything downstream (I/O, domain exchange) reads its layout from this struct.

---

## 3. The neighbor tree: `src/ngbtree/ngbtree.c`

Non-obvious, but essential for the radiative transfer scheme specifically. This is a *pre-existing* AREPO tree (originally built just for SPH-like neighbor searches) that was extended with a `RtNgbNODE` struct (`RtNgb_Nodes` array, `ngbtree.h`), present whenever `STAR_RADIATION_ACTIVE` is on. It always carries `Nchildren`; under `RAD_OPENING_ANGLE` it additionally carries per-node, volume-weighted radiation moments aggregated bottom-up during tree construction — `Volume`, `DtauOverLength_E[WAVEBANDS]`, `DtauOverLength_N[WAVEBANDS]`, `dN_H2_OverLength` (volume-weighted H2 column contribution, for Lyman-Werner self-shielding), and the `Absorbed[WAVEBANDS]` accumulators — the same pattern AREPO's gravity tree uses to aggregate mass moments node-by-node. The `RtNgb_Nodes` array must be allocated, freed, and shifted alongside the other node arrays whenever `STAR_RADIATION_ACTIVE` is defined (a 22 July 2026 fix).

`star_radiation_tree.c`'s `raytrace_treewalk()` and `star_radiation.c`'s `distribute_node_rad()` both walk *this* tree and rely on those per-node moments being correct and current. If radiative transfer results look wrong after a mesh/domain change, check whether the neighbor tree was rebuilt (and its radiation moments recomputed) at the right point relative to the ray-tracing call — this is a more likely culprit than a bug in the ray-tracing logic itself. This matters even more now that `star_radiation()` runs at the end of the step rather than just after mesh construction.

---

## 4. Domain decomposition: `domain_counttogo.c`, `domain_exchange.c`, `domain_rearrange.c`, `domain_vars.c`, `peano.c`

All five files were modified, gated by `#ifdef STARS` / `#ifdef BLACKHOLES`, so star and BH particles migrate correctly between MPI ranks during load balancing — same underlying mechanism AREPO already uses for gas/dark matter, extended to two more particle types with their own companion arrays (`SP[]`, `BhP[]`) that have to move in lockstep with `P[]`.

**Practical implication:** if stars or black holes appear to duplicate, vanish, or silently lose their feedback-event backlog across an MPI rank boundary, the bug is very likely here, not in `src/stars/`/`src/blackholes/` — those modules assume the domain layer has already handed them a consistent, locally-owned set of particles.

---

## 5. I/O: `io_fields.c`, `io.c`, `parameters.c`, `read_ic.c`, `restart.c`

- **`io_fields.c`** registers every star/BH quantity for snapshot output — e.g. `IO_BHID` → `BlackholeIDs`, `IO_BHHSML` → `BlackholeHsml`. Any new diagnostic field you want in a snapshot gets an `init_field(...)` call here. As of the `merge-fof-into-star-feedback` merge, this also registers `HostHaloMass` as output field `HHMA` under `HALO_SEEDING`.
- **`parameters.c`** reads the new `param.txt` entries referenced in the development guide (`StarFormationEfficiency`, `NumberDensThreshold`, `StarTablesFile`, `IMF`, `InitMetallicityinSolar`, `TreecoolFile`, `GrackleDataFile`, `RefStarsPerCell`), plus the July 2026 additions: `SN_HostShellSweepFrac` (under `SUPERNOVAE`), `RaySplitFactor` (under `STAR_RADIATION_ACTIVE`), `RadOpeningAngle` and `NodeAspectRatio` (under `RAD_OPENING_ANGLE`), and `RTIonizationTimestepFraction` (under `PHOTOIONIZATION`) — and, from the Aug 2026 merge, the full `HALO_SEEDING`/`BLACKHOLE_SEEDING`/`BH_MERGER` parameter set (`TimeOfFirstHaloFinding`, `TimeBetweenHaloFinding`, `MinHaloMassForFOFSeeding`, `ZeroMetallicityThresholdForFOFSeeding`, `MinVelDispForFOFSeeding`, `PotentialDonorSearchNSoft`, `BlackHoleSeedMass`, `BhMergerRadiusFactor`, `BhMergerRadiusCriterion`). Full unit/type table now in `documentation/source/solas-parameters.md`.
- **`read_ic.c`** / **`restart.c`** need to know about the new particle types and struct layouts to correctly read initial conditions and write/restore restart files — a struct change in `allvars.h` that isn't mirrored in restart-file versioning here is a classic way to make old restart files unreadable. As of the Phase 8 merge, `restart.c` also calls `fof_seeding_registry_io(&HaloSeeds, modus)` to persist the halo-seed registry across restarts, alongside (not replacing) the existing black hole particle restart I/O — a separate read/write path from the particle data itself, easy to miss if you're only looking at particle-struct versioning.

---

## 6. Cooling/chemistry: `src/cooling/grackle.c` (new file), `cooling.c`, `cooling_vars.h`

`grackle.c` is a genuinely new file (not a modification of an existing one) that wraps calls into the external **Grackle** library. It's the direct downstream consumer of everything `radiation_feedback()` computes in `star_radiation.c`: the photoelectric heating rate, H2 dissociation rate, and per-species (HI/HeI/HeII) heating and ionization rates all get handed to Grackle here, in the units and conventions Grackle expects (the source comments in `star_radiation.c` are explicit about which quantities need no unit conversion vs. which do — see the technical reference, §1.7).

If you change what units or normalization the radiation module outputs, `grackle.c` is where you check that the consumer side still agrees — this is exactly the kind of mismatch the very recent (`GRACKLE_TINY`, "name collision `GasMetallicity`") commits in the development timeline were fixing.

Note the build-system constraint here: the Makefile **requires `GRACKLE_CHEMISTRY >= 2`** (a chemistry network including H2 species) for any `STAR_RADIATION_ACTIVE` build — the "only mode 0 supported" comment still in `Template-Config.sh` predates the radiation module and applies only to non-radiation builds. The H2 self-shielding table (`init_h2shield()`) is built once at startup from `init.c`.

---

## 7. Mesh refinement: `criterion_refinement.c` / `criterion_derefinement.c`

Contains the actual refinement *triggers*, as opposed to the mechanism (which lives in `src/mesh/voronoi/` and, for BHs specifically, in `src/blackholes/bh_refinement.c` — see the technical reference §2.7 for why that file is attributed to Curtis & Sijacki 2015 rather than original to this fork):

- `SphP[i].Host > All.RefStarsPerCell` under `STAR_HOST_REFINEMENT` — split a cell that's hosting more star particles than the configured threshold. **Correction from an earlier version of this page**: this is its own flag, not bundled under `REFINEMENT_AROUND_BH`.
- The `REFINEMENT_AROUND_BH` variants — `REFINEMENT_AROUND_BH_FIXED`, `REFINEMENT_AROUND_BH_HYBRID`, and a third, default sub-mode when neither is defined — refine cells within a set or adaptively-scaled radius of a black hole. Each sub-mode reads a **different** parameter set (`RefBHRadius` vs `RefBHRadiusHSML`, `RefBHMinCellRadius` vs `RefBHMinCellRadiusRBondi`, etc.) — see `documentation/source/solas-parameters.md` for the exact mapping, it's easy to mix these up.

This is where `RefStarsPerCell` and the `REFINEMENT_AROUND_BH*` Config flags actually get consumed — useful to know if refinement near stars/BHs isn't behaving as the parameter file suggests it should.

---

## 8. Time integration: `timestep.c`, `timestep_treebased.c`

Where `star_timestep()`, `bh_timestep()`, and the radiative-transfer `SphP[i].RT_Timestep` field actually get folded into AREPO's global hierarchical timebin system. This is the code path behind the "rt timestep in the hydro timestep criterion" and "rt timestep limiter on the sphp struct" commits from the development timeline — i.e. this is genuinely still-moving code as of the most recent commits, not settled infrastructure. Recent commits (late Jul 2026: "A few updates on timestepping", "Fix some type inconsistencies in the star/blackhole timestepping") touched `timestep.c`, `do_gravity_hydro.c`, `star_update.c`, and `bh_update.c` — if you're rebasing work that touches star/BH timesteps, expect conflicts here.

---

## 9. Gravity: `forcetree.c`, `forcetree_ewald.c`, `grav_external.c`, `pm_periodic.c`

Star and black hole particles are gravitating masses like any other particle type in AREPO — these files were updated so the tree-gravity and PM (particle-mesh) solvers correctly include them: softening-type assignment, force summation over the new particle types, and periodic (Ewald) corrections. Not physics specific to stars/BHs, but a star or BH that seems to have the wrong dynamics (drifting oddly, wrong orbit) is as likely to be a gravity-softening misconfiguration here as a bug in `src/stars/`/`src/blackholes/`.

---

## 10. Build/config plumbing: `Makefile`, `Template-Config.sh`, `prepare-config.perl`, `check.py`, `src/utils/tags.h`, `src/utils/timer.h`

Not physics, but you will hit these constantly during development:

- **`tags.h`** defines MPI message tags: `TAG_STARDATA=15` and `TAG_BHDATA=16` (added under `#ifdef STARS`/`BLACKHOLES`), plus radiation's own `TAG_RAD=18` (defined separately inside `star_radiation.h`). Get a tag collision wrong and you get silent MPI message corruption, not a crash — this is a common source of "it works on 1 rank but not on 64" bugs.
- **`timer.h`** defines the CPU-time profiling categories actually used to see where time goes: `CPU_STARS_PREP`, `CPU_STARS_DENSITY`, `CPU_STARS_RADIATION`, `CPU_STARS_FEEDBACK`, `CPU_BLACKHOLES_DENSITY`, `CPU_BLACKHOLES_ACCRETION`, `CPU_BLACKHOLES_SWALLOW`, `CPU_BLACKHOLES_FEEDBACK`. If a run seems slow, these are the timer labels you'd look for in the log/cpu-time output before assuming it's the ray-tracing tree walk specifically.
- **`Makefile`**, **`Template-Config.sh`**, **`prepare-config.perl`**, **`check.py`**, **`config-makefile`**, **`defines_extra`** — the compile-time `#ifdef` machinery that turns your `Config.sh` choices into actual preprocessor defines. The Makefile also *derives* the umbrella gates you'll see all over the source (`STAR_FEEDBACK_ACTIVE`, `STAR_RADIATION_ACTIVE`, `BH_ACTIVE`, `BH_ACCRETION_ACTIVE`, `BH_FEEDBACK_ACTIVE`) and expands `STAR_FEEDBACK` → `WINDS`+`RADIATION`+`SUPERNOVAE` and `RADIATION` → its four sub-effects, and it enforces dependency errors (`STAR_FEEDBACK_ACTIVE` requires `STAR_PARTICLES`; `STAR_RADIATION_ACTIVE` requires `GRACKLE_CHEMISTRY >= 2`). Given how heavily both modules are gated by `#ifdef`, most "this function doesn't exist" compile errors trace back to a missing or misordered Config.sh flag rather than a real source bug — check those dependencies before assuming the source is broken. One trap: `RAD_OPENING_ANGLE` is consumed by the source and `parameters.c` but is **not listed in `Template-Config.sh` or `template_config.yaml`** as of this writing — you must add it to your Config by hand.
- The parallel **CMake** build (`CMakeLists.txt`, `cmake/`, `template_config.yaml`) reads the same Config options from a YAML file instead of `Config.sh` — if you're chasing a build discrepancy between two machines, check which build system each is actually using.

---

## 11. Initialization and startup: `src/init/begrun.c`, `init.c`

`begrun.c` is where the star and BH timebin structures are actually created at startup (`timebins_init(&TimeBinsStar, "Star", &All.MaxPartStars)`, `timebins_init(&TimeBinsBh, "Bh", &All.MaxPartBhs)`) — if a run crashes very early with a timebin-related error, this is the first place to look, before assuming it's a physics-loop bug. `init.c` calls `star_density()`/`bh_density()` once directly (outside the main run loop) as part of setting up the initial state from an IC file, separate from their per-step calls in `run.c`. As of the Phase 8 merge, `begrun.c` also initialises `All.NextTimeOfHaloFinding` from `All.TimeOfFirstHaloFinding` on fresh starts (not on restart, where it's restored from the restart file via the registry I/O in §5).

---

## 12. Passive scalar advection: `src/hydro/scalars.c`, `update_primitive_variables.c`

Metals, Grackle chemistry species, and the jet tracer are all implemented as generic AREPO "passive scalars" (quantities advected with the fluid but not affecting the dynamics) rather than bespoke fields — `scalars.c` and `update_primitive_variables.c` are where that generic advection machinery lives. Both `star_feedback()` (metal injection) and `bh_jet_feedback()` (jet tracer injection) deposit into cells whose passive-scalar bookkeeping is handled entirely by these two files, not by the star/BH modules themselves.

---

## Suggested order for tracing a bug across these boundaries

If something in `src/stars/` or `src/blackholes/` is producing an unexpected result, in rough order of likelihood for *not* being a bug in those two directories:

1. **Wrong Config.sh combination** → check `Template-Config.sh` comments and the flag dependencies noted in the technical reference.
2. **Wrong call order or a hook not being reached** (`All.Time > 0` guards, `#ifdef` gating) → `run.c`.
3. **A struct field not being read/written where you'd expect** → `allvars.h`, then whichever of I/O / domain / restart touches that field.
4. **Something wrong across MPI ranks specifically** → domain decomposition files (§4) or a `tags.h` collision.
5. **Radiative transfer specifically looks wrong near a domain or refinement boundary** → the neighbor tree (§3) and mesh refinement criteria (§7).
6. **Halo/BH seeding looks wrong** (missed seed, duplicate seed, wrong donor cell) → check synchronisation timing first (§1) — this is the one call in the whole physics program that requires full timebin sync, and is a different code path from everything else in this list.
7. **Only then**, assume the bug is in the physics implementation inside `src/stars/`/`src/blackholes/` itself.
