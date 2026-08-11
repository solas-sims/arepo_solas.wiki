**Branch documented:** `main` (formerly `Star_feedback_radiation`)

**Document generated:** July 2026, covering development from November 2024 – July 2026. **Last updated:** Aug 2026, branch-structure correction against `main` commit `eb2becd` ("Merge FOF halo seeding, blackhole physics, and star feedback into main").

This document is meant as a starting point for new students, postdocs, and collaborators joining the group. It explains **what has been built on top of public AREPO**, **why**, and **where to find it in the code**, so you don't have to reconstruct the commit history from scratch. It is not a substitute for reading the code — it's a map.

---

## 1. How this repo is organized

The repo has three branches worth knowing about, plus a few module branches (see `Home`):

| Branch | What it is |
| --- | --- |
| `public` | Unmodified mirror of the official AREPO release. Use this as the reference point for "what did we change?" |
| `main` (**active**, formerly `Star_feedback_radiation`) | Current working branch. `Star_feedback_radiation` was promoted to `main` in early Aug 2026, and `merge-fof-into-star-feedback` (on-the-fly FOF halo/BH seeding, `BH_MERGER`, and the `documentation/source/` migration) merged in shortly after. Everything below that refers to `Star_feedback_radiation` refers to this branch. |
| `Star_feedback` | The predecessor development branch, focused on star/BH particles and feedback before radiative transfer was added |

If you want to see the *total* accumulated difference from vanilla AREPO at any time, diff against `public`:

```
git diff origin/public...main --stat
```

As of the last full count that's **121 files changed, ~20,000 lines added** relative to public AREPO, concentrated in two brand-new subsystems (`src/stars`, `src/blackholes`) plus substantial modification of the domain decomposition, I/O, cooling, and timestep code needed to support them. This count predates the `merge-fof-into-star-feedback` merge (new `src/fof/fof_seeding*.c`, `src/blackholes/bh_seed.c`, `bh_merger.c`), so it's now an underestimate — rerun the diff above if you need a current number.

**Primary contributors (by commit count, as of the last full count):** Nick Maragkakis (majority of commits, under both "Nick Maragkakis" and "Nick"), Balu Sreedhar, Chris Power, Pascal Jahan Elahi. This predates the FOF-seeding merge too, so it may not reflect current standing.

---

## 2. The one-paragraph summary

Starting from public AREPO (a moving-mesh gravity + magnetohydrodynamics code), this fork adds **resolved star particles** and **black hole particles** as first-class entities with their own physics modules, feeding back onto the gas through **mechanical feedback (winds, supernovae), radiation (photoionization, photoelectric heating, radiation pressure, dissociation), and AGN feedback (thermal and jet-mode)**. Star formation can proceed either in the traditional "particle represents a stellar population" mode or in a newer **individual, star-by-star formation** mode where single resolved stars are drawn from an IMF. Cooling and chemistry now run through the **Grackle** library rather than AREPO's built-in tables. Black holes can also be seeded on the fly during the code's regular FOF passes, and can merge with each other (`BH_MERGER`) — both added in the `merge-fof-into-star-feedback` merge. None of this exists in public AREPO — it's the core scientific contribution of this fork.

---

## 3. Development timeline

The commit history breaks cleanly into phases. Use this to orient yourself, then drill into the relevant module section (Section 4) for detail.

### Phase 1 — Star & black hole particle infrastructure (Nov–Dec 2024)

The foundational work: adding a new `stars` particle struct and a black hole struct into AREPO's core data structures (`allvars.h`), and teaching every subsystem that touches particles — domain decomposition, I/O, restart files, initial conditions — to recognize them. This is why `src/domain`, `src/init`, `src/io`, and `src/main` show heavy modification: star/BH particles need to migrate between MPI domains, be read from/written to snapshots, and survive restarts just like gas and dark matter. The first AGN jet-feedback model was also sketched out in this window.

### Phase 2 — Star formation ↔ feedback coupling, CELib (Dec 2024 – early 2025)

Star formation was wired up to feed newly-formed star particles into the feedback framework, and the **CELib** chemical evolution library (stellar yields for winds/supernovae) was integrated to give feedback events realistic mass and metal-loading. CELib was later removed (Feb 2026) once the individual star-by-star scheme (Phase 4) matured and took over this role.

### Phase 3 — Grackle cooling/chemistry (Apr–May 2025)

AREPO's cooling routines were extended to optionally call out to **Grackle** (tabulated mode, no reaction network) instead of/alongside the native cooling tables, giving access to a standard, actively-maintained astrochemistry cooling library. Metal-dependent cooling was hardcoded at first and refined over subsequent months.

### Phase 4 — Individual star-by-star formation (Feb–Mar 2026)

A significant rewrite (`src/star_formation/individual_star_formation/`) introduced a mode where the code forms **individual resolved stars** (as opposed to star particles representing a whole stellar population), sampled from an IMF, with their own lifetimes, timestep activation logic, and mass budget bookkeeping ("mass draining" from the gas reservoir). This is more expensive but physically resolved, and is the direction the group has continued to invest in — most of the June–July 2026 commits are refinements to this scheme (cleanup of struct initialization, handling of merged/dead/low-mass stars, retiring ad hoc parameters).

### Phase 5 — Radiative transfer (`Star_feedback_radiation` branch, now `main`, Feb 2026–present)

Branched off `Star_feedback` at the end of February 2026 specifically to add **radiation transport from star particles**: a tree-based ray-tracing walk (`star_radiation_tree.c`) delivering photoionization, photoelectric heating, radiation pressure, and H2 dissociation to gas cells. This was the most active area of development through mid-2026 (most commits touched `src/stars/star_radiation*`), and includes work on radiative-transfer-aware timestep limiters and per-species (HI/HeI/HeII) heating rates that need a modified Grackle build to function — see the caveat in Section 6.

The scheme was substantially reworked in July 2026 (the "Big renaming and restructuring radiation update" of 21 July and surrounding commits): opacities are now split into **energy-weighted and photon-weighted means** (`Kappa_E`/`Kappa_N`, Draine 2003 MW dust model), with separate **true-absorption and re-radiation fractions** per band (dust re-emission, including Lyman-Werner reradiation); H2 dissociation gained a proper **Wolcott-Green et al. (2011) self-shielding treatment** with a precomputed log-column-density table and per-ray accumulated H2 column; a new **`RAD_OPENING_ANGLE` mode** lets rays interact with whole tree nodes (silhouette-based opening criterion with an aspect-ratio check, new `RadOpeningAngle`/`NodeAspectRatio` parameters) instead of individual cells, with absorbed radiation later distributed down to cells by `distribute_node_rad()`; ray splitting is now controlled by a `RaySplitFactor` parameter; the module was rewritten to use **conserved variables** (mass/volume, conserved Grackle species) rather than primitives; and `star_radiation()` was **moved from before mesh construction to the end of the timestep** (21 July, explicitly flagged "needs testing").

### Phase 6 — AGN jets, refinement, ongoing hardening (Apr–Jul 2026, interleaved)

In parallel: a jet tracer field for AGN jet-mode feedback, mesh refinement triggered around black holes and around cells hosting many star particles, domain-balance weighting so MPI load-balancing accounts for feedback cost, and a large number of correctness fixes (guarding against zero-mass cells, array overflows, infinite loops in the radiation tree walk, MPI export buffer sizing).

### Phase 7 — SN feedback rework and simplification (Jul 2026)

A focused mid-July pass over the mechanical feedback path: the SPH-variant density/feedback files (`star_density_sph.c`, `star_feedback_sph.c`) and `host_injection.c` were **deleted** (the SPH variants moved to a separate branch; host injection "not needed right now"), leaving a single mesh-based delivery path with a built-in host-only fallback. The supernova coupling now distinguishes the resolved and unresolved regimes explicitly using the **theoretical Kim & Ostriker cooling radius** `r_SN = 22.6 pc × E51^0.29 × n^(-0.42)`; momentum injection is solved energy-consistently from a quadratic (with the terminal-momentum cap following Kimm et al. 2015), and a new `SN_HostShellSweepFrac` parameter controls how much host-cell mass is swept into the SN shell (internally capped at 0.9 regardless of the value given). Feedback and radiation computations were also switched to conserved variables, and the star/BH timestepping received type-consistency fixes and a new `LOWEST_MASS_FEEDBACK` (2 M☉) threshold in `star.h` (24 July).

### Phase 8 — FOF halo/BH seeding and BH merging (`merge-fof-into-star-feedback`, merged Aug 2026)

Merged from a separate `arepo_solas_features` repo's `fof` branch: on-the-fly black hole seeding during the code's regular FOF passes (`HALO_SEEDING`/`BLACKHOLE_SEEDING`, four seeding channels — mass, zero-metallicity, DM velocity dispersion, potential-position donor selection), replacing the older fixed-schedule `FIND_HALOS`. Also added `bh_merger.c` (`BH_MERGER`) for BH–BH merging, and a `STAR_HOST_REFINEMENT` flag (`RefStarsPerCell`) separated out from `REFINEMENT_AROUND_BH`. This merge is also what brought the `documentation/source/` Sphinx-based docs (`technical-reference.md`, `fof_halo_seeding.md`, `sf_threshold_halo_mass.md`) into `main` alongside the pre-existing public-AREPO manual (`parameterfile.md`, `config-options.md`, etc.) that shipped with the fork from the start. Full detail on the seeding/merging physics is in `documentation/source/fof_halo_seeding.md` and `technical-reference.md` §2.3 — the wiki's own `FOF-seeding-branch` page predates this merge and covers only two of the four seeding channels.

---

## 4. New physics modules — what's where

### `src/stars/` — entirely new, 14 files

The star particle framework: density estimation around stars (`star_density.c`), mesh-based stellar feedback delivery with a host-only fallback (`star_feedback.c`), the radiative transfer implementation (`star_radiation.c`, `star_radiation_tree.c`, `star_radiation.h`), stellar-evolution interpolation (`star_interpolation.c`), lookup tables for stellar properties (`star_tables.c`/`.h`, driven by `StarTablesFile` in the parameter file — see Section 5), IMF machinery (`star_particle.c`/`.h` — stars are IMF-binned across `NBINS = 114` mass bins), timestep/bookkeeping code (`star_update.c`), and global definitions (`star.c`, `star.h`, `star_proto.h`). Note: earlier SPH-variant files (`star_density_sph.c`, `star_feedback_sph.c`) and `host_injection.c` were deleted in mid-July 2026 — the SPH variants now live on a separate branch.

### `src/blackholes/` — 12 files (11 original + `bh_merger.c` from Phase 8)

Mirrors the star module's structure for black holes: density (`bh_density.c`), accretion (`bh_accretion.c`, supports Bondi, torque, and ADP accretion models — see Config flags), feedback (`bh_feedback.c` for thermal, `bh_jet_feedback.c`/`bh_jet_density.c` for jet mode), particle swallowing (`bh_swallow.c`), refinement of cells near BHs (`bh_refinement.c`, three sub-modes — see `documentation/source/solas-parameters.md`), BH seeding from FOF halos (`bh_seed.c`, Phase 8), and BH–BH merging (`bh_merger.c`, Phase 8, `BH_MERGER`).

### `src/fof/` — modified, plus new files (Phase 8)

`fof.c` extended to track per-group densest gas cell, host halo mass, and (optionally) metallicity/velocity-dispersion moments needed for seeding decisions. New: `fof_seeding.c`/`.h` (seed-event list construction) and `fof_seeding_registry.c` (persistent record of already-seeded halos, to avoid reseeding). See `documentation/source/fof_halo_seeding.md`.

### `src/star_formation/individual_star_formation/` — entirely new, 4 files

The star-by-star formation scheme described in Phase 4 above: `individual_star_formation.c` (core logic), `sf_massdrain.c` (removing formed stellar mass from the gas reservoir), `sf_starbystar.c` / `sfr_starbystar.c` (IMF sampling and star formation rate bookkeeping).

### `src/star_formation/` (top level) — 2 new files, several modified

Two additional star-formation criteria beyond public AREPO's default: `sfr_AGORA.c` (AGORA-project-style prescription) and `sfr_JEANS.c` (Jeans-length/mass-based threshold). The pre-existing `starformation.c` and `sfr_eEOS.c` were modified to interface with the new feedback framework. A `SF_THRESHOLD_HALO_MASS_DEPENDENT` flag also exists, multiplying the density threshold by a halo-mass-dependent factor — see `documentation/source/sf_threshold_halo_mass.md` (currently orphaned from the Sphinx docs' own `toctree` — not linked from `index.md`, worth a one-line fix).

### `src/cooling/` — modified, not new

`cooling.c`, `cooling_proto.h`, `cooling_vars.h` were extended to support the Grackle path (Phase 3) alongside AREPO's native cooling, and later to zero out radiation-transfer fields after each Grackle call and to pass through per-species photoionization heating rates.

### Everything else that changed (`domain`, `io`, `init`, `main`, `time_integration`, `mesh/voronoi`, `gravity`, `hydro`, `utils`) — supporting infrastructure

These weren't given new physics — they were modified so the rest of the code correctly handles the new particle types: domain decomposition and MPI exchange of star/BH structs, snapshot I/O fields, timestep criteria that now account for radiative-transfer and star/BH activity, mesh refinement criteria triggered by star/BH proximity, and passive scalar advection for metals.

---

## 5. Build system and configuration

- **Two build systems coexist**: the original AREPO `Makefile`/`Template-Config.sh`/`prepare-config.perl` workflow, and a newer **CMake** build (introduced Oct 2025 – Feb 2026: `CMakeLists.txt`, `cmake/`, `template_config.yaml`, `example_cmake_build.sh`). If you're setting up a new build environment, check with whoever onboarded you which is currently preferred for cluster you're using — both are actively maintained as of this writing.

- **New Config.sh flags** (the compile-time physics switches), all listed under a `SOLAS additions` header in `Template-Config.sh` ahead of the untouched public-AREPO options:

    | Category               | Key flags |
    | ---------------------- | --------- |
    | Metals/passive scalars | `PASSIVE_SCALARS`, `METALS` |
    | Cooling                | `USE_GRACKLE`, `GRACKLE_CHEMISTRY` (see caveat below on which modes are supported) |
    | Star formation         | `EEOS_SF`, `AGORA_SF`, `JEANS_SF`, `JEANS_MASS_BASED`, `INDIVIDUAL_STAR_BY_STAR_FORMATION` (requires `STAR_PARTICLES=2` and `USE_SFR`), `SF_THRESHOLD_HALO_MASS_DEPENDENT` |
    | Stars/feedback         | `STARS`, `STAR_PARTICLES` (0/1 = population particles, 2 = resolved individual stars), `STAR_FEEDBACK`, `WINDS`, `RADIATION`, `RADIATION_PRESSURE`, `PHOTOELECTRIC_HEATING`, `DISSOCIATION`, `PHOTOIONIZATION`, `SUPERNOVAE`, `RAD_OPENING_ANGLE` (node-based ray absorption — **not yet listed in `Template-Config.sh`**, only consumed in the source), `STAR_HOST_REFINEMENT` |
    | Black holes            | `BLACKHOLES`, `BH_CONSTANT_RADIUS`, `BONDI_ACCRETION`/`TORQUE_ACCRETION`/`ADP_ACCRETION`, `BH_FEEDBACK`, `BH_THERMAL_FEEDBACK`, `BH_JET_FEEDBACK`, `BURST_MODE`, `JET_TRACER`, `REFINEMENT_AROUND_BH` and variants (`REFINEMENT_AROUND_BH_FIXED`, `REFINEMENT_AROUND_BH_HYBRID`, and a third, default sub-mode — three distinct parameter sets, not two) |
    | Black hole seeding/merging (Phase 8) | `HALO_SEEDING`, `BLACKHOLE_SEEDING`, `BH_SEED_ON_MASS`, `BH_SEED_ON_ZERO_METALLICITY`, `BH_SEED_ON_VELDISP`, `BH_SEED_ON_POTENTIAL_POSITION` (+`EVALPOTENTIAL`), `BH_MERGER` |
    | Misc                   | `FEEDBACK_TESTING_RESTRICT_SNAPSHOTS`, `FIND_HALOS` (retired, superseded by `HALO_SEEDING`) |

    The Makefile derives several **umbrella flags** from these: `STAR_FEEDBACK` expands to `WINDS`+`RADIATION`+`SUPERNOVAE`; `RADIATION` expands to `RADIATION_PRESSURE`+`PHOTOELECTRIC_HEATING`+`DISSOCIATION`+`PHOTOIONIZATION`; and the internal gates `STAR_FEEDBACK_ACTIVE`, `STAR_RADIATION_ACTIVE`, `BH_ACTIVE`, `BH_ACCRETION_ACTIVE`, `BH_FEEDBACK_ACTIVE` (which you'll see throughout the source as `#ifdef` guards) are defined automatically whenever any of their constituent flags is on. The Makefile also enforces dependencies (e.g. `STAR_FEEDBACK_ACTIVE` requires `STAR_PARTICLES`; `STAR_RADIATION_ACTIVE` requires `GRACKLE_CHEMISTRY >= 2`).

    ⚠️ **As flagged directly in the source comments**: `BH_JET_FEEDBACK`, `BURST_MODE`, and `JET_TRACER` are explicitly marked "**not operational yet**" — don't assume jet-mode AGN feedback works end-to-end without checking current status with the team.

- **New `param.txt` runtime parameters**, also grouped under a `SOLAS additions` header. Full list with units and required flags is now in `documentation/source/solas-parameters.md` rather than duplicated here — highlights: `InitMetallicityinSolar`, `TreecoolFile`, `GrackleDataFile`, `CritOverDensity`/`CritPhysDensity`, `NumberDensThreshold`, `StarFormationEfficiency`, `IMF`, `StarTablesFile`, `SN_HostShellSweepFrac`, `RaySplitFactor`, `RadOpeningAngle`/`NodeAspectRatio` (under `RAD_OPENING_ANGLE`), `RTIonizationTimestepFraction`, `RefStarsPerCell` (under `STAR_HOST_REFINEMENT`), and — from Phase 8 — `TimeOfFirstHaloFinding`, `TimeBetweenHaloFinding`, `MinHaloMassForFOFSeeding`, `ZeroMetallicityThresholdForFOFSeeding`, `MinVelDispForFOFSeeding`, `PotentialDonorSearchNSoft`, `BlackHoleSeedMass`, `BhMergerRadiusFactor`, `BhMergerRadiusCriterion`.

- **Worked example**: `examples/galaxy_merger_star_formation_3d/` and `examples/cosmo_box_star_formation_3d/` both currently use plain `EEOS_SF` (public AREPO's default model) rather than any SOLAS-specific physics — **neither exercises `AGORA_SF`, `JEANS_SF`, `BLACKHOLES`, `RADIATION`, or `HALO_SEEDING`**. There is currently no committed example that exercises this fork's own physics; adding one would fix a real gap (no in-repo source of "known-good" parameter values for the fork's own additions).

---

## 6. Known caveats worth flagging to newcomers

- **AGN jet feedback is not operational yet** (see Section 5) — present in the code and Config system but explicitly marked incomplete.
- **The Grackle-mode comment in `Template-Config.sh` is stale.** It still says only tabulated mode 0 is supported, but the Makefile now *requires* `GRACKLE_CHEMISTRY >= 2` (chemistry network with H2 species) for any radiation build (`STAR_RADIATION_ACTIVE`). Mode 0 only applies to non-radiation builds.
- **`star_radiation()` was moved to the end of the timestep on 21 July 2026 with an explicit "needs testing" flag** — treat radiation results from very recent commits with corresponding care.
- The per-species (HI/HeI/HeII) photoionization heating rates **require a modified build of Grackle** — if you pull the latest `main` and something related to ionization heating doesn't compile/run, check whether your Grackle build is the modified version referenced in the commit `Include specific heating rate fields for ionization of HI, HeI, and HeII (needs modified grackle to work)`.
- **Host-mode wind injection is a stub** — `Wind_feedback_host()` currently calls `terminate()`; only the mesh path is implemented for winds. Similarly, the `send_results_home()` MPI result-return path in `star_radiation.c` is compiled out behind `#ifdef TREEPOINTS` and marked "not operational yet".
- `RAD_OPENING_ANGLE` is consumed throughout the source (ngbtree, radiation, parameters) but **is not yet listed in `Template-Config.sh` or `template_config.yaml`** — you have to know it exists.
- CELib was fully removed in Feb 2026 — if you find references to it in old notes, papers-in-progress, or a collaborator's memory of "how feedback yields work," that's now handled by the individual star-by-star formation module instead.
- `host_injection.c`, `star_density_sph.c`, and `star_feedback_sph.c` were deleted in mid-July 2026 — if your notes or an older checkout reference them, see Phase 7 above.
- **`IRDtauMomentumBoostCoeff`** (under `RADIATION_PRESSURE`) is read from `param.txt` but, as of this checkout, is never referenced anywhere else in `src/` — a dead parameter. Worth confirming with whoever's working on radiation pressure before tuning it.
- `FIND_HALOS` is retired (Phase 8) — replaced by `HALO_SEEDING`/`BLACKHOLE_SEEDING`. If you see `FIND_HALOS` in an old checkout or notes, that predates the Phase 8 merge.

---

## 7. Keeping this document current

This document reflects the state of `main` (formerly `Star_feedback_radiation`) as of the Phase 8 merge, **Aug 2026**. The codebase is under active development, so treat Section 3 (timeline) as solid history and Section 6 (caveats) as the part most likely to go stale first.

To regenerate or extend this yourself:

```
# See everything that's changed vs. vanilla AREPO
git diff origin/public...main --stat

# See commits since this doc was last updated
git log --since="2026-08-01" --oneline

# See which modules a recent batch of commits touched
git log --since="1 month ago" --name-only --format="%s"
```
