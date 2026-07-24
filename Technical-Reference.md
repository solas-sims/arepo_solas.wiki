**Branch documented:** `Star_feedback_radiation`

**Last updated:** 24 July 2026, against commit `f692626`. Line numbers were re-checked at that commit; the radiation module (§1.7) and SN feedback (§1.4) were rewritten to reflect the July 2026 restructuring.

**Scope:** File-by-file, function-level detail on the two new physics modules, plus the supporting star-formation and infrastructure changes referenced there.

This is the "what does this file actually do" document. Read it with the code open — line numbers are given so you can jump straight to a function.

---

## 1. `src/stars/` — star particle framework

### 1.1 Data model (`star.h`, `star_particle.h`, `star_tables.h`)

Every simulation particle of the star type gets a companion struct `Star_Particle_Data` (in `star.h`), accessed via the `SPP(i)` / `PPS(i)` macros (mirrors how AREPO already does this for gas via `SphP`/`P`). Key fields, each gated by a `#ifdef` so they only exist in builds that need them:

- `MassOfStar`, `PhysicalAge_yr`, `Hsml`, `NgbsMass`, `NgbsVolume` — basic bookkeeping and the SPH-like smoothing length/neighbor mass used to find a star's host gas.
- `Active` / `WithFeedback` — lifecycle flags: `Active` is a permanent state (`STAR_UNBORN` = 0, `STAR_ACTIVE` = 1, `STAR_INACTIVE` = −1, defined in `star.h`), while `WithFeedback` marks per-timestep whether the star produced any feedback this step. Feedback stages are tracked separately as `STAR_MS` / `STAR_SN` / `STAR_POST_SN` in the `Star_Feedback.Stage` field.
- `MechanicalFeedback` (a nested `Mechanical_Feedback` struct) — the per-star payload of mass, metals, momentum, and radiated energy/photons **by waveband** that gets delivered to gas each step.
- `MassToDrain` — only present under `INDIVIDUAL_STAR_BY_STAR_FORMATION`; tracks how much gas mass still needs to be siphoned out of the surrounding cells to "pay for" a star that already formed (see §3).
- `TimeSN_yr` — only present with `TREE_BASED_TIMESTEPS` + `SUPERNOVAE`; the precomputed time of this star's supernova, so the tree-based timestep criterion can see it coming and shrink the timestep in advance.

Two mass thresholds are defined in `star.h` (both in M☉): `LOWEST_MASS_FEEDBACK = 2` (below this a star contributes no feedback at all; centralised here on 24 July 2026 instead of being hardcoded in several places) and `LOWEST_MASS_SN = 8` (below this a star never explodes as a supernova).

Three companion structs handle **delivering** feedback:
- `Mechanical_Feedback` — the physical payload: the star's position and velocity, wind mass/metals/momentum (`WINDS`), per-waveband radiated energy and photons as `WavebandData` pairs (`STAR_RADIATION_ACTIVE`), and SN ejecta mass/metals/energy (`SUPERNOVAE`).
- `Mechanical_Feedback_Data` — wraps a payload with the star's and host cell's local/MPI-task indices (`StarIndex`/`StarTask`/`HostIndex`/`HostTask`), so a feedback event can be routed to whichever process owns the target gas cell.
- `Mechanical_Feedback_Events` — a dynamically-resized event list (`NumEvents`/`MaxEvents`/`TotEvents` plus the data array), managed by `feedback_init`/`feedback_allocate`/`feedback_reallocate`/`feedback_free` (`star_update.c:63–85`). The global instance `MechanicalFeedbackEvents` lives in `star.c`, which also holds the `NumStars` counter, `TimeBinsStar`, and the `SP` array itself.

`star_tables.h`/`star_tables.c` define 2D/3D lookup tables (`Age`, `Radius`, `Temperature`, `MassLossRate`, `SN_MassLoss`, `Flux[WAVEBANDS]`, etc.), indexed by metallicity bin and mass bin, loaded from an HDF5 file (`load_star_tables()`, `star_tables.c:164`) named by the `StarTablesFile` parameter. This is a stellar-evolution table interface — think of it as this fork's equivalent of a stellar population synthesis lookup (Age/Radius/Temperature/mass-loss/radiation output as a function of stellar mass and metallicity), used instead of an analytic stellar evolution model.

### 1.2 Two star-particle "modes" (`STAR_PARTICLES`)

The code branches heavily on the `STAR_PARTICLES` value:
- `STAR_PARTICLES` = 0 or 1: a star particle represents a **population** of stars sampled from an IMF and binned by mass (`NBINS = 114` bins between `MMIN=0.1` and `MMAX=120` solar masses, in `star_particle.h`). `star_particle.c` implements three IMF choices — Kroupa (`imf_kroupa`), Chabrier (`imf_chabrier`), Salpeter (`imf_salpeter`) — selected via `imf(m)`, plus `build_imf_cdf()`/`sample_imf()` which build a 10,000-point inverse-CDF table for fast stochastic sampling, and `setup_mass_bins()`/`sample_star_particle()` which distribute a population's mass across the 114 mass bins.
- `STAR_PARTICLES == 2`: **individual, resolved stars** — one particle is one star (see §3, `INDIVIDUAL_STAR_BY_STAR_FORMATION`). In this mode the mass-bin machinery above is compiled out.

### 1.3 Density / host-finding (`star_density.c`)

A single mesh-aware implementation, structured as a standard AREPO two-phase tree/ngb-loop (`particle2in` → tree walk → `out2particle`, run via `kernel_local`/`kernel_imported`, the same pattern used throughout AREPO's SPH-like loops). It uses a **two-pass** scheme (`pass` static variable, dispatched by `star_density_evaluate` at line 19 to `star_density_evaluate1`/`_evaluate2` at lines 392/469): pass 1 finds each star's host Voronoi cell; pass 2 gathers the properties (density, metallicity, etc.) needed to compute feedback yields. `star_density()` (line 275) drives both passes.

*(An alternative SPH-kernel-based implementation, `star_density_sph.c` + `star_feedback_sph.c`, was deleted from this branch on 14 July 2026 — it is being developed on a separate branch.)*

### 1.4 Feedback delivery (`star_feedback.c`) — mesh path with a host-only fallback

*(This section was reworked in mid-July 2026: the separate `host_injection.c` and the SPH delivery variant were deleted; everything now lives in `star_feedback.c`, with delivery mode selected per event by the `MESH`/`HOST` constants defined at the top of the file.)*

**Mesh-face delivery (the default, `MESH`):** `star_feedback()` (line 251) distributes a star's mass/momentum/energy/metals across the Voronoi faces of neighboring gas cells (up to `MAX_FACES = 128` per cell), weighting each neighbor by solid angle so the kick is manifestly momentum-conserving, with the low-level kick application in `apply_kick`/`apply_kick_primexch` (lines 43/75). For SNe, the mesh path also **sweeps a fraction of the host cell's own mass into the shell**, controlled by the `SNHostShellSweepFrac` parameter (capped at 0.9 in the code).

**Host-only fallback (`HOST`):** a resolution-dependent shortcut. `SN_feedback_radius()` (line 176) computes the Kim & Ostriker (2015) cooling radius using the theoretical estimate
```
r_SN = 22.6 pc × (E_SN / 1e51 erg)^0.29 × (n / cm^-3)^(-0.42),   n = rho / (1.4 m_p)
```
and returns `HOST` when the host cell radius is smaller than `r_SN / 10` — i.e. the cell is *so small* relative to the cooling radius that a simple thermal dump into the host is adequate (the momentum buildup is then resolved hydrodynamically). Otherwise it returns `MESH`. `SN_feedback_host()` (line 210) implements the dump: ejecta mass/metals are advected in carrying the star's own velocity (no directed momentum — an earlier directed-momentum host kick was rolled back on 16 July because it broke isotropy), and the energy deposited is `E_SN + ½ m_ej v_star²`. `Wind_feedback_radius()`/`Wind_feedback_host()` (lines 154/164) are the wind-side analogues, but the host path for winds is currently a stub that calls `terminate()` — winds always go through the mesh path.

**The core physics (`SN_compute()`, line 106)** implements a **momentum- and energy-conserving supernova scheme**: the injected momentum `p` is obtained as the positive root of a quadratic `α p² + β p + γ = 0` (with `γ = ΔU_SN,th − E_SN ≤ 0`), which enforces energy conservation across the affected faces, then capped at the terminal momentum of an unresolved remnant,
```
p_term = 3×10^5 Msun·km/s × E51^(16/17) × n_H^(-2/17) × Z_sol^(-0.14)
```
(source comment cites T. Kimm et al. 2015 and Matthew Smith 2026; metallicity floored at 0.01 Z☉). Once the remnant would have radiated away most of its energy, injection switches from energy-driven to the (lower) momentum-conserving terminal value — the standard "resolution-independent" SN feedback approach used to avoid resolution-dependent overcooling.

### 1.5 Stellar evolution interpolation (`star_interpolation.c`)

Given a star's age, mass, and metallicity, this file interpolates the lookup tables from `star_tables.c` to get instantaneous mass-loss rate, wind velocity, temperature, radius, and (if radiation is active) per-waveband flux. *(Reworked on 24 July 2026 as part of the timestepping update — line numbers below are current as of `f692626`.)*
- `star_lifetime()`/`lifetime()` (lines 39, 73) — stellar lifetime as a function of mass/metallicity, used to schedule supernovae.
- `next_SN_time()` (line 97) — only under `TREE_BASED_TIMESTEPS` + `SUPERNOVAE`; precomputes *when* a star's SN will go off so the tree-based timestep criterion (in `src/time_integration/timestep_treebased.c`) can see it coming.
- `interpolate_age()`, `interpolate_mass()`, `interpolate_metallicity()` (lines 117, 214, 259) — successive 1D interpolations across the age/mass/metallicity table axes.
- `SN_interpolate_mass()`/`SN_interpolate_metallicity()` (lines 308, 365) — same idea, specifically for the SN ejecta-mass/metals tables.
- `star_feedback_compute()` (line 401), `units_for_feedback()` (line 480), and `star_particle_feedback()` (line 507) — the top-level entry points that a calling routine uses to get a fully-populated `Star_Feedback` struct (including its `Stage`: `STAR_MS`/`STAR_SN`/`STAR_POST_SN`, and `State`) for a given star at a given timestep, with `units_for_feedback()` handling the unit conversions.

### 1.6 Timesteps and bookkeeping (`star_update.c`)

- `star_timestep()` (line 92) — computes a star's own timestep (distinct from gas/BH timesteps), feeding into AREPO's hierarchical timebin system. Return type and internal types were made consistent with the `integertime` timebin machinery on 24 July 2026.
- `star_update_timesteps()`, `star_reconstruct_timebins()`, `star_update_list_of_active_particles()` (lines 119, 148, 183) — maintain the `TimeBinsStar` structure (mirrors `TimeBinsHydro`/`TimeBinsGravity`) so only "active" stars are processed each step.
- `star_in()`/`star_exit()` (lines 53, 58) — thin wrapper functions called once at startup/shutdown; a natural place to hang future star-module init/teardown logic.
- `feedback_init()`/`feedback_allocate()`/`feedback_reallocate()`/`feedback_free()` (lines 63–85) — management of the `MechanicalFeedbackEvents` buffer (see §1.1).
- `star_prep()` (line 206) and `star_perform_end_of_step_physics()` (line 317) — per-step driver functions, analogous to how gas physics is bookended each step in `run.c`.
- `gaussian_weight(r, h)` (line 20) — a Gaussian kernel weight used in the individual-star host-finding logic (§3).

### 1.7 Radiative transfer (`star_radiation.h`, `star_radiation.c`, `star_radiation_tree.c`)

This is the newest and most actively-developed part of the codebase (Phase 5 in the companion development guide) — a **tree-based, HEALPix-directional ray-tracing radiative transfer scheme**, run as its own physics step (`star_radiation()`, now invoked at the **end of the timestep** in `run.c`, moved there on 21 July 2026 with an explicit "needs testing" flag). *(This whole section was rewritten for the 21 July "Big renaming and restructuring radiation update" and re-checked at `f692626`.)*

**Wavebands.** Radiation is tracked in 7 discrete bands (`Waveband` enum, `star_radiation.h`), split by physical effect:
```
INFRARED        (0 – 1 eV)     — dust IR re-emission
OPTICAL         (1 – 6 eV)
ULTRAVIOLET     (6 – 11.2 eV)  — drives photoelectric heating
LYMAN_WERNER    (11.2 – 13.6 eV) — drives H2 dissociation (+ contributes to PE heating)
IONIZING_HI     (13.6 – 24.6 eV)
IONIZING_HeI    (24.6 – 54.4 eV)
IONIZING_HeII   (>54.4 eV)
```
Each band's energy and photon-number budgets are tracked separately as `WavebandData {Photons, Energy}` pairs, with **two opacity sets** (top of `star_radiation.c`): `Kappa_E[w]` (energy-weighted) and `Kappa_N[w]` (photon-weighted), band-averaged over a Draine (2003) MW R_V=3.1 dust model at solar metallicity — e.g. Kappa_E = 34.9 (IR), 278.3 (optical), 417.7 (UV), 736.6 (Lyman-Werner dust component) cm²/g. Two further per-band arrays refine the physics: `TrueAbsorbedFraction[w]` (the fraction of attenuated energy that actually heats grains, vs. non-forward-scattered light that removes energy from the ray and delivers momentum but must not heat) and `ReradiatedFraction[w]` (dust re-emission; zero for the ionizing bands). Ionizing-band opacities come from band-averaged HI/HeI/HeII photoionization cross-sections applied to the **conserved Grackle species masses**, not from dust.

**Per-cell optical depth (`update_dtau()`, line 64).** At the start of each radiation step, every gas cell's `SphP[i].DtauOverLength_E[w]` / `DtauOverLength_N[w]` (optical depth per unit length, energy- and photon-weighted) are computed from conserved quantities: `(mass + StarMassFeed)/Volume` for density, metals including `StarMetalsFeed`, and `GrackleSpeciesConserved(...)` for HI/HeI/HeII. `dtau_IR()` (line 116) handles the IR band separately.

**H2 self-shielding (new, 20 July 2026).** The Lyman-Werner line component uses the **Wolcott-Green et al. (2011) self-shielding function** (`f_selfshield_H2`, line 138): `init_h2shield()` (line 148, called from `init.c`) precomputes a 1024-point log-spaced table of the integrated absorption `A(N_H2)` between column densities 10^11 and 10^24 cm⁻²; `h2shield_dtau()` (line 198) then gives the exact per-cell line optical depth for a cell adding `dN_H2` to a ray that has already accumulated column `N_H2` (each `RayPacket` carries its accumulated H2 column since the source). Constants: `SIGMA_DISS = 2.47e-18 cm²`, dissociation branching `F_DISS = 0.15`, Doppler parameter b = 3 km/s.

**Ray casting.** `start_healpix()` (line 207) initializes `HealpixDirs`, a set of `NRays = 12·NSIDE²` directions (HEALPix pixelization, imported via `src/extern/chealpix.h`). `init_rays()` (line 243) seeds one `RayPacket` per direction per **feedback event** (iterating `MechanicalFeedbackEvents`), each carrying its remaining photon *and* energy budget per band (`Radiated[WAVEBANDS]` as `WavebandData`) and a bitmask (`active_bands`) marking which bands still have enough flux left to bother tracing (`RAD_TRUNC_FRAC = 1%` — a band is dropped once 99% of its initial budget is gone; rays start with `NO_IR_ACTIVE`, i.e. the IR band is excluded at emission).

**Adaptive refinement.** `split_ray()` (line 304) splits a ray into 4 children at finer HEALPix resolution (`NSIDE_MIN=1` up to `NSIDE_MAX=32`), copying full ray state and quartering the budgets. The splitting *criterion* lives in the tree walk and is based on the node silhouette, controlled by the `RaySplitFactor` parameter (higher = more aggressive splitting).

**Tree walk (`star_radiation_tree.c`).** `raytrace_treewalk()` (line 181) is the per-ray tree traversal: `ray_box_intersect()` (line 7) and `ray_sphere_intersect()` (line 72) do geometric intersection tests (using AREPO's minimum-image/periodic `NEAREST_X/Y/Z` macros), and `ray_absorb()` (line 108) removes flux from each band over a chord given the cell's `DtauOverLength_E/N`, handling the Lyman-Werner dust and self-shielded line components separately and accumulating the ray's H2 column. **Radiation pressure is applied here, inside the tree walk** (momentum added to `SphP.StarMomentumFeed`), not in `radiation_feedback()`. Under `RAD_OPENING_ANGLE`, a ray may absorb against a whole **tree node** instead of individual cells when the node subtends a small enough angle (silhouette-based criterion with an aspect-ratio guard, `All.RadOpeningAngle`/`All.NodeAspectRatio`), depositing into the node-level `RtNgb_Nodes[no].Absorbed[w]` accumulators.

**MPI ray exchange (`star_radiation.c`).** Because rays cross domain-decomposition boundaries, there's a full export/import cycle: `append_ray()` (line 228) and the work-stack/export-buffer helpers manage per-task ray queues (plain `malloc`/`realloc` with geometric growth — the export buffer resizes instead of terminating), `sort_by_task()` (line 360, a counting sort) orders exports, and `exchange_rays()` (line 392) hands rays to their next task via `MPI_Alltoallv` using a committed `MPI_RAYPACKET` datatype. The whole thing iterates in `star_radiation()` until no task has rays in flight. *(A `send_results_home()` routine exists at line 447 but is compiled out behind `#ifdef TREEPOINTS` and marked "not operational yet — Ngb tree does not use Tree_Points".)*

**Depositing node-absorbed energy (`distribute_node_rad()`, line 538, only under `RAD_OPENING_ANGLE`).** Recursive tree-node routine: radiation absorbed at node level is pushed down the tree, split between children in proportion to each child's own optical depth (`Volume × DtauOverLength`, with the Lyman-Werner photon share weighted by the node's `dN_H2_OverLength`), bottoming out at individual gas cells' `SphP.Absorbed[w]`.

**Applying the physics (`radiation_feedback()`, line 675).** Once energy/photons are in each cell's `SphP[i].Absorbed[w]` accumulators, this converts them into rates (all from conserved species masses, in the units Grackle expects):
- `PHOTOELECTRIC_HEATING` — a fixed efficiency `epsilon_pe = 0.05` converts truly-absorbed UV **and Lyman-Werner** energy (via `TrueAbsorbedFraction`) into a volumetric heating rate.
- `DISSOCIATION` — converts absorbed Lyman-Werner *photons* into an H2 dissociation rate via the `F_DISS` branching ratio.
- `PHOTOIONIZATION` — for each of HI/HeI/HeII, computes both a **heating rate** (absorbed energy above threshold, 13.6/24.6/54.4 eV, normalized per ion) and an **ionization rate** (absorbed photons per ion per time).

**Radiative-transfer timestep (`rt_timestep()`, line 770, only under `PHOTOIONIZATION`).** Sets `SphP[i].RT_Timestep = RTIonizationTimestepFraction / max(ionization rates)` — cells being rapidly photoionized get a shorter timestep, analogous to a Courant condition for radiation-driven chemistry. Folded into the hydro timestep criterion in `src/time_integration/timestep.c`; still being actively adjusted as of the most recent commits.

**Driver (`star_radiation()`, line 791).** Order of operations: `update_dtau()` → zero node and cell accumulators → `init_rays()` → iterate {drain local work stack via `raytrace_treewalk()`, `exchange_rays()`} until globally done → `distribute_node_rad()` (if `RAD_OPENING_ANGLE`) → `radiation_feedback()` → `rt_timestep()` (if `PHOTOIONIZATION`), all inside the `CPU_STARS_RADIATION` timer.

---

## 2. `src/blackholes/` — black hole framework

Structurally this module closely parallels `src/stars/`: a `Bh_Particle_Data` struct (`bh.h`) accessed via `BPP(i)`/`PPB(i)`, a `TimeBinsBh` timebin system, and the same two-phase tree/ngb-loop pattern for density and feedback loops.

### 2.1 Data model (`bh.h`)

Fields are again `#ifdef`-gated by which accretion model is compiled in:
- Always present (`BH_ACTIVE`): `Hsml`, `NgbsMass`, `NgbsVolume`, `AngularMomentum[3]`, `DensityFlag`, `TimeBinBh`.
- `BH_ACCRETION_ACTIVE`: `Accretion`, `MassToDrain` (mass still to be removed from gas to realize the accretion that's already been credited to the BH).
- `BONDI_ACCRETION`: local gas velocity/density/internal energy at the BH's position.
- `TORQUE_ACCRETION`: enclosed gas/star mass and disk-component mass within the accretion radius, disk fraction `TorqueFd`.
- `ADP_ACCRETION` ("Accretion-Disk-Particle", a 3-stage capture→reservoir→disk→BH model): `ADP_CapturedMass`, `ADP_ReservoirMass`, `ADP_DiscMass`.

### 2.2 Density loop (`bh_density.c`)

Same two-phase tree-walk pattern as `star_density.c` (`particle2in`/`out2particle`/`kernel_local`/`kernel_imported`, driven by `bh_density()` at line 178), gathering the local gas density, velocity, and (depending on accretion model) angular momentum and disk-mass information needed by whichever `bh_accretion_rate()` variant is compiled in.

### 2.3 Accretion models (`bh_accretion.c`) — three interchangeable prescriptions

All three share the same driver structure (`bh_accretion()` at line 226, per-BH loop over `TimeBinsBh.NActiveParticles`) but differ entirely in `bh_accretion_rate()`, selected at compile time via `#if defined(...)`:

- **`BONDI_ACCRETION`** (lines ~484–540) — classic Bondi-Hoyle accretion: `Ṁ_Bondi = 4π G² M_BH² ρ_gas / (c_s² + v_rel²)^(3/2)`, capped at the Eddington rate (`Ṁ_Edd`, computed from `All.Epsilon_r`, the radiative efficiency parameter).
- **`TORQUE_ACCRETION`** (lines ~544–658) — a gravitational-torque-limited accretion rate following **Anglés-Alcázar et al. (2016)**, explicitly cited in the source comments. Computes a disk fraction `f_d`, a gas fraction within the disk `f_gas`, a normalization `f0 ≈ 0.31 f_d² (M_disk/10⁹ M_sun)^(-1/3)`, and combines them into `Ṁ_torque = ε_T × f_d^2.5 × (M_BH/10⁸M_sun)^(1/6) × (M_disk/10⁹M_sun) × (R0/100pc)^(-3/2) / (1 + f0/f_gas)`, allowed to exceed Eddington by up to 10× (also per the cited paper, §2.3).
- **`ADP_ACCRETION`** (lines ~658–740) — a three-reservoir model: captured gas mass first enters a **reservoir** (angular-momentum-carrying gas that hasn't circularized yet), drains into a **disk** on a capture timescale `All.ADP_tcap`, and the disk drains onto the BH on a viscous timescale `All.ADP_tvisc`, Eddington-limited via `All.ADP_EddFactor`. This is the most detailed of the three and is the only one that carries state (`ADP_ReservoirMass`, `ADP_DiscMass`) between timesteps rather than computing an instantaneous rate.

All three print diagnostics to the `FdBlackHoles` log file via `mpi_printf` (max accretion rate across all active BHs each step).

### 2.4 Swallowing gas (`bh_swallow.c`)

Implements the actual mass transfer from gas cells to the BH once `bh_accretion_rate()` has determined how much mass should be removed — the standard tree/ngb-loop pattern again (`bh_swallow()`, line 155), using an `AccretionLimited` buffer to avoid over-draining a cell if multiple BHs compete for the same gas.

### 2.5 Thermal feedback (`bh_feedback.c`)

Simpler than the star feedback machinery — a single-pass tree/ngb-loop (`bh_feedback()`, line 135) that deposits thermal energy into neighboring gas cells, presumably scaled by the accretion rate and a radiative efficiency, following the standard AGN thermal-feedback prescription used across most cosmological codes.

### 2.6 Jet-mode feedback (`bh_jet_density.c`, `bh_jet_feedback.c`) — flagged not yet operational

- `bh_jet_density.c` — a variant density loop (`bh_jet_density()`, line 167) that additionally computes a jet-axis direction, using `DEG_TO_RAD` for an opening-angle calculation — i.e., it's finding which gas cells lie within the jet cone.
- `bh_jet_feedback.c` — the corresponding feedback deposition (`bh_feedback()`, line 142, same function name as the thermal version but compiled under `BH_JET_FEEDBACK` instead).
- As noted in the development guide, `BH_JET_FEEDBACK`, `BURST_MODE`, and `JET_TRACER` are explicitly commented "not operational yet" in `Template-Config.sh` — treat this code as scaffolding rather than a validated feedback channel.

### 2.7 Refinement (`bh_refinement.c`) — imported, not original to this fork

Unlike every other file in `src/blackholes/`, this file's header attributes it explicitly to **Mike Curtis**, maintained by **Martin Bourne & Debora Sijacki**, as part of the main AREPO repository, citing **Curtis & Sijacki (2015), MNRAS 454, 3445**. In other words: this is an adapted implementation of an existing, published AREPO black-hole refinement scheme (mesh refinement of cells near a BH so accretion/feedback is resolved), not something written from scratch for this project. `blackhole_mark_cells_for_refinement()` (line 135) flags nearby cells for splitting; the corresponding de-refinement guard logic lives in the shared `src/mesh/criterion_refinement.c`/`criterion_derefinement.c` (modified, not shown here).

### 2.8 Timesteps and bookkeeping (`bh_update.c`)

Mirrors `star_update.c`: `bh_timestep()` (line 47), `bh_update_timesteps()`/`bh_reconstruct_timebins()`/`bh_update_list_of_active_particles()` (lines 79, 101, 135) maintain `TimeBinsBh`; `bh_kernel()` (line 21) is a standard cubic-spline SPH kernel and derivative, used by the density loop; `bh_perform_end_of_step_physics()` (line 157) is the per-step driver.

---

## 3. Individual star-by-star formation (`src/star_formation/individual_star_formation/`)

This is the newer of the two star-formation approaches (Phase 4 in the companion guide), compiled in under `INDIVIDUAL_STAR_BY_STAR_FORMATION`, and is where most of the very recent (June–July 2026) development effort has gone.

- **`individual_star_formation.c`** — `individual_starbystar_formation()` (line 69) is the top-level per-step driver. `spawn_heavy()`/`spawn_light()` (lines 272, 326) create a new star particle two different ways depending on whether the star's mass is a large or small fraction of the parent gas cell's mass — `spawn_heavy` likely converts the cell fully into a star, `spawn_light` spawns a low-mass star while leaving a (lighter) gas cell behind, avoiding a gas cell being fully consumed by a single low-mass star. `make_individual_star()` (line 422) does the actual particle-type conversion/creation and mass bookkeeping.
- **`sf_starbystar.c`** — decides *where and how many* individual stars form each step, via a tree/ngb-loop (`sf_starbystar()`, line 148) — this is presumably where an IMF sample (from `star_particle.c`'s `sample_imf()`) is turned into an actual candidate star at a specific gas-cell location.
- **`sfr_starbystar.c`** — `cooling_and_starformation()` (line 79) and `get_starformation_rate()` (line 132) — the rate-equation counterpart, i.e. how much *mass* should be converted to stars this step, following the same interface pattern (`sf_criteria()`, `cooling_and_starformation()`, `get_starformation_rate()`) as the two conventional criteria below.
- **`sf_massdrain.c`** — `sf_massdrain()` (line 168) is the neighbor-loop that actually removes the `MassToDrain` budget (tracked per-star in `Star_Particle_Data`) from surrounding gas cells over subsequent steps, rather than instantaneously stealing all the mass from a single cell at formation time — this smooths out what would otherwise be a sharp, possibly unphysical mass discontinuity at the exact moment of star formation.
- **`gaussian_weight(r, h)`** (declared in `star_proto.h`, implemented in `star_update.c`) is used by both `sf_starbystar` and `sf_massdrain` to weight nearby cells' contributions smoothly by distance.

### Companion star-formation-rate criteria (`src/star_formation/`, top level)

Two files were added alongside the pre-existing `sfr_eEOS.c` (public AREPO's default effective-multiphase model), each following the identical three-function interface (`sf_criteria()`, `cooling_and_starformation()`, `get_starformation_rate()`) so they're drop-in alternatives selected via `Config.sh`:
- **`sfr_AGORA.c`** — an AGORA-project-style star formation prescription (a common comparison standard in the galaxy-formation simulation community).
- **`sfr_JEANS.c`** — `get_jeans_length()`/`get_jeans_mass()` (lines 56, 73) compute the local Jeans length/mass from cell density and temperature/pressure; `sf_criteria()` (line 85) gates star formation on exceeding a Jeans-based threshold rather than eEOS's density/temperature threshold. Both `JEANS_SF` and `JEANS_MASS_BASED` Config flags select variants of this.

---

## 4. Cross-cutting infrastructure (brief, since these are modifications, not new files)

These weren't covered file-by-file above because they're existing AREPO files that were *extended*, but they're essential to how `src/stars/` and `src/blackholes/` actually function inside the rest of the code:

- **`src/domain/*`** — teaches domain decomposition, MPI particle exchange, and the Peano-Hilbert ordering to migrate star/BH particles between tasks correctly, and (per the timeline) weights domain balancing by feedback cost so tasks with many active feedback events aren't left overloaded.
- **`src/io/*`** — adds snapshot read/write fields for all the new star/BH quantities, and new parameter-file options (Section 5 of the companion guide).
- **`src/mesh/voronoi/*`, `src/mesh/criterion_refinement.c`/`criterion_derefinement.c`** — mesh refinement/de-refinement triggered by star/BH proximity (`RefStarsPerCell`, `REFINEMENT_AROUND_BH*`).
- **`src/time_integration/*`** — timestep criteria extended to account for star/BH activity and (most recently) the radiative-transfer timestep from `rt_timestep()`.
- **`src/cooling/*`** — the Grackle integration that `radiation_feedback()` (§1.7) and the SN energy injection ultimately feed into.

---

## 5. Suggested reading order for a new student

1. `src/stars/star.h` and `src/blackholes/bh.h` — get the data model in your head first.
2. `src/stars/star_density.c` — see the two-phase tree-walk pattern once; every other loop in both modules reuses it.
3. `src/stars/star_feedback.c` (mechanical feedback) — the clearest example of the physics, with explicit citations (Kim & Ostriker 2015 for the cooling radius; Kimm et al. 2015 for the terminal momentum) to read alongside it.
4. `src/blackholes/bh_accretion.c` — pick whichever accretion model (`#ifdef`) your simulations actually use and read only that branch.
5. `src/stars/star_radiation.c` + `star_radiation_tree.c` — leave for last; it's the most complex piece and the one most likely to have changed again by the time you read this.