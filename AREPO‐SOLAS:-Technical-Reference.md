**Companion to:** `Onboarding_Guide.md`
**Scope:** File-by-file, function-level detail on the two new physics modules, plus the supporting star-formation and infrastructure changes referenced there.
**Based on:** direct inspection of source (headers, function signatures, and key algorithm bodies) on `Star_feedback_radiation` as of July 2026.

This is the "what does this file actually do" document. Read it with the code open — line numbers are given so you can jump straight to a function.

---

## 1. `src/stars/` — star particle framework

### 1.1 Data model (`star.h`, `star_particle.h`, `star_tables.h`)

Every simulation particle of the star type gets a companion struct `Star_Particle_Data` (in `star.h`), accessed via the `SPP(i)` / `PPS(i)` macros (mirrors how AREPO already does this for gas via `SphP`/`P`). Key fields, each gated by a `#ifdef` so they only exist in builds that need them:

- `MassOfStar`, `PhysicalAge_yr`, `Hsml`, `NgbsMass`, `NgbsVolume` — basic bookkeeping and the SPH-like smoothing length/neighbor mass used to find a star's host gas.
- `MechanicalFeedback` (a nested `Mechanical_Feedback` struct) — the per-star payload of mass, metals, momentum, and radiated energy/photons **by waveband** that gets delivered to gas each step.
- `MassToDrain` — only present under `INDIVIDUAL_STAR_BY_STAR_FORMATION`; tracks how much gas mass still needs to be siphoned out of the surrounding cells to "pay for" a star that already formed (see §3).
- `TimeSN_yr` — only present with `TREE_BASED_TIMESTEPS` + `SUPERNOVAE`; the precomputed time of this star's supernova, so the tree-based timestep criterion can see it coming and shrink the timestep in advance.

Three companion structs handle **delivering** feedback:
- `Mechanical_Feedback` — the physical payload (mass/metal/momentum/radiation loss).
- `Mechanical_Feedback_Data` — wraps a payload with the star's and host cell's local/MPI-task indices, so a feedback event can be routed to whichever process owns the target gas cell.
- `Mechanical_Feedback_Events` — a dynamically-resized array (`feedback_allocate`/`feedback_reallocate`/`feedback_free` in `star_update.c`) of pending events, since a star can affect a variable number of neighboring cells.

`star_tables.h`/`star_tables.c` define 2D/3D lookup tables (`Age`, `Radius`, `Temperature`, `MassLossRate`, `SN_MassLoss`, `Flux[WAVEBANDS]`, etc.), indexed by metallicity bin and mass bin, loaded from an HDF5 file (`load_star_tables()`, `star_tables.c:164`) named by the `StarTablesFile` parameter. This is a stellar-evolution table interface — think of it as this fork's equivalent of a stellar population synthesis lookup (Age/Radius/Temperature/mass-loss/radiation output as a function of stellar mass and metallicity), used instead of an analytic stellar evolution model.

### 1.2 Two star-particle "modes" (`STAR_PARTICLES`)

The code branches heavily on the `STAR_PARTICLES` value:
- `STAR_PARTICLES` = 0 or 1: a star particle represents a **population** of stars sampled from an IMF and binned by mass (`NBINS = 114` bins between `MMIN=0.1` and `MMAX=120` solar masses, in `star_particle.h`). `star_particle.c` implements three IMF choices — Kroupa (`imf_kroupa`), Chabrier (`imf_chabrier`), Salpeter (`imf_salpeter`) — selected via `imf(m)`, plus `build_imf_cdf()`/`sample_imf()` which build a 10,000-point inverse-CDF table for fast stochastic sampling, and `setup_mass_bins()`/`sample_star_particle()` which distribute a population's mass across the 114 mass bins.
- `STAR_PARTICLES == 2`: **individual, resolved stars** — one particle is one star (see §3, `INDIVIDUAL_STAR_BY_STAR_FORMATION`). In this mode the mass-bin machinery above is compiled out.

### 1.3 Density / host-finding (`star_density.c`, `star_density_sph.c`)

Two parallel implementations of the same idea, both structured as a standard AREPO two-phase tree/ngb-loop (`particle2in` → tree walk → `out2particle`, run via `kernel_local`/`kernel_imported`, the same pattern used throughout AREPO's SPH-like loops):

- **`star_density.c`** — the mesh-aware version. Uses a **two-pass** scheme (`pass` static variable, `star_density_evaluate1`/`_evaluate2`, `star_density.c:19,396,496`): pass 1 finds each star's host Voronoi cell; pass 2 gathers the properties (density, metallicity, etc.) needed to compute feedback yields. `star_density()` (line 275) drives both passes.
- **`star_density_sph.c`** — a simpler SPH-kernel-based neighbor search (single pass, `star_density_evaluate` at line 299) used when the mesh-aware host-finding isn't needed/available.

### 1.4 Feedback delivery — two delivery mechanisms

**Mesh-face delivery (`star_feedback.c`, `star_feedback_sph.c`):** distributes a star's mass/momentum/energy/metals across the Voronoi faces of neighboring gas cells (`apply_kick`/`apply_kick_primexch`, `star_feedback.c:37,69`), weighting each neighbor by solid angle so the kick is manifestly momentum-conserving. This is the standard multi-cell deposition path.

**Host-only delivery (`host_injection.c`):** a resolution-dependent shortcut. `SN_feedback_radius()` (`star_feedback.c:153`) checks whether the local Sedov-Taylor radius,
```
r_SN = 30 pc × (E_SN / 1e51 erg)^0.29 × (n_H / cm^-3)^(-0.46)
```
is *smaller* than the host cell itself — i.e., the cell is too coarse to resolve the free-expansion phase of the supernova. If so, `SN_feedback_host()` (`star_feedback.c:179`) dumps the star's entire mass/momentum/energy/metal budget directly into the host cell rather than distributing it across faces, since face-distribution would be unphysical at that resolution. `host_injection.c` implements the corresponding lower-level kick application (`F_HOST = 1/20`, a fixed fraction of feedback scalars assigned to the host cell specifically).

**The core physics (`SN_compute()`, `star_feedback.c:92`)** implements a **momentum- and energy-conserving supernova feedback scheme** in the Kim & Ostriker (2015) formalism:
- Computes the terminal momentum of an (unresolved) supernova remnant, `p_term = 3×10^5 Msun·km/s × E51^(16/17) × n_H^(-2/17) × Z_sol^(-0.14)`.
- Boosts the injected momentum using a kinetic-energy fraction `fkin = 0.28`, capped at `p_term` so that once the remnant would have radiated away most of its energy, injection switches from energy-driven to the (lower) momentum-conserving terminal value — this is exactly the standard "resolution-independent" SN feedback trick used across the galaxy-formation literature to avoid resolution-dependent overcooling.
- Pure thermal injection (no ejecta mass) is handled as a trivial special case.

### 1.5 Stellar evolution interpolation (`star_interpolation.c`)

Given a star's age, mass, and metallicity, this file interpolates the lookup tables from `star_tables.c` to get instantaneous mass-loss rate, wind velocity, temperature, radius, and (if radiation is active) per-waveband flux:
- `lifetime()`/`star_lifetime()` (lines 39, 73) — stellar lifetime as a function of mass/metallicity, used to schedule supernovae.
- `next_SN_time()` (line 95) — only under `TREE_BASED_TIMESTEPS` + `SUPERNOVAE`; precomputes *when* a star's SN will go off so the tree-based timestep criterion (in `src/time_integration/timestep_treebased.c`) can see it coming.
- `interpolate_age()`, `interpolate_mass()`, `interpolate_metallicity()` (lines 109, 205, 248) — successive 1D interpolations across the age/mass/metallicity table axes.
- `SN_interpolate_mass()`/`SN_interpolate_metallicity()` (lines 293, 346) — same idea, specifically for the SN ejecta-mass/metals tables.
- `star_feedback_compute()` (line 380) and `star_particle_feedback()` (line 479) — the top-level entry points that a calling routine uses to get a fully-populated `Star_Feedback` struct for a given star at a given timestep.

### 1.6 Timesteps and bookkeeping (`star_update.c`)

- `star_timestep()` (line 91) — computes a star's own timestep (distinct from gas/BH timesteps), feeding into AREPO's hierarchical timebin system.
- `star_update_timesteps()`, `star_reconstruct_timebins()`, `star_update_list_of_active_particles()` (lines 118, 144, 179) — maintain the `TimeBinsStar` structure (mirrors `TimeBinsHydro`/`TimeBinsGravity`) so only "active" stars are processed each step.
- `star_in()`/`star_exit()` (lines 53, 58) — thin wrapper functions called once at startup/shutdown that currently just allocate/deallocate the mechanical feedback event buffer; a natural place to hang future star-module init/teardown logic.
- `star_prep()` (line 202) and `star_perform_end_of_step_physics()` (line 308) — per-step driver functions, analogous to how gas physics is bookended each step in `run.c`.
- `gaussian_weight(r, h)` (line 20) — a Gaussian kernel weight used in the individual-star host-finding logic (§3).

### 1.7 Radiative transfer (`star_radiation.h`, `star_radiation.c`, `star_radiation_tree.c`)

This is the newest and most actively-developed part of the codebase (Phase 5 in the companion development guide) — a **tree-based, HEALPix-directional ray-tracing radiative transfer scheme**, run as its own physics step (`star_radiation()`).

**Wavebands.** Radiation is tracked in 7 discrete bands (`Waveband` enum, `star_radiation.h`), split by physical effect:
```
INFRARED        (0 – 1 eV)     — dust IR re-emission
OPTICAL         (1 – 6 eV)
ULTRAVIOLET     (6 – 11.2 eV)  — drives photoelectric heating
LYMAN_WERNER    (11.2 – 13.6 eV) — drives H2 dissociation
IONIZING_HI     (13.6 – 24.6 eV)
IONIZING_HeI    (24.6 – 54.4 eV)
IONIZING_HeII   (>54.4 eV)
```
Each band has a reference dust opacity `Kappa[w]` at solar metallicity (`update_kappa()`, `star_radiation.c:37`) — e.g. 3.0 cm²/g (IR), 25.0 cm²/g (optical), 180.0 cm²/g (UV), citing a Draine & Li (2007)/Cardelli+89 dust model in the source comments — while the Lyman-Werner opacity is computed directly from the local H2 abundance rather than a fixed dust value.

**Ray casting.** `start_healpix()` (line 68) initializes `HealpixDirs`, a set of `NRays = 12·NSIDE²` directions (HEALPix pixelization, imported via `src/extern/chealpix.h`) that each active star emits a ray along. `init_rays()` (line 104) seeds one `RayPacket` per direction per star, each carrying its own remaining photon/energy budget **per band** (`Radiated[WAVEBANDS]`) and a bitmask (`active_bands`) marking which bands still have enough flux left to bother tracing (`RAD_TRUNC_FRAC = 1%` — a ray's contribution to a band is dropped once it's radiated away 99% of its initial budget in that band).

**Adaptive refinement.** `split_ray()` (line 165) can split a ray into 4 children at finer HEALPix resolution (`NSIDE_MIN=1` up to `NSIDE_MAX=32`) — this is how the scheme keeps angular resolution adequate close to a star without needing an enormous fixed ray count everywhere.

**Tree walk (`star_radiation_tree.c`).** `raytrace_treewalk()` (line 162) is the actual per-ray tree traversal: `ray_box_intersect()` (line 7) and `ray_sphere_intersect()` (line 74) do geometric intersection tests against tree-node bounding boxes/spheres (using AREPO's usual minimum-image/periodic `NEAREST_X/Y/Z` macros), and `ray_absorb()` (line 116) computes how much of each band's flux is absorbed traversing a given chord length, given the local density × opacity.

**MPI ray exchange (`star_radiation.c`).** Because rays cross domain-decomposition boundaries, there's a full export/import cycle: `append_ray()`/`free_work_stack()` manage a per-task ray work-stack, `sort_by_task()` (line 211) and `exchange_rays()` (line 249) hand off rays whose next step lands on another MPI task, and `send_results_home()` (line 299) returns absorbed-energy results to the ray's originating task via the `Rad_ResultsActiveImported` buffer (declared in `star_radiation.h`).

**Depositing energy onto the mesh.** `distribute_node_rad()` (line 390) is a recursive tree-node routine: once a chunk of radiation has been absorbed by a *node* (aggregated over many cells for efficiency), it recurses down the tree splitting the absorbed energy/photon budget between children in proportion to each child's own optical depth (`volume × density × kappa`), bottoming out at individual gas cells.

**Applying the physics (`radiation_feedback()`, line 463).** Once energy has been deposited into each cell's `SphP[i].Absorbed[w]` accumulator, this function converts it into actual heating/ionization rates:
- `PHOTOELECTRIC_HEATING` — a fixed efficiency `epsilon_pe = 0.05` converts absorbed UV energy into a volumetric heating rate fed to Grackle.
- `DISSOCIATION` — converts absorbed Lyman-Werner energy/photons into an H2 dissociation rate, referencing the local H2 number density from Grackle's chemistry species array.
- `PHOTOIONIZATION` — for each of HI/HeI/HeII, computes both a **heating rate** (absorbed energy above the ionization threshold, 13.6/24.6/54.4 eV respectively) and an **ionization rate**, both handed to Grackle per-species.

**Radiative-transfer timestep (`rt_timestep()`, line 572).** Limits each cell's allowed timestep so that `RTIonizationTimestepFraction × 1/rate` isn't exceeded by the fastest of the three ionization rates — i.e., cells being rapidly photoionized get a shorter timestep, analogous to a Courant condition but for radiation-driven chemistry. This is exactly the mechanism referenced in the development guide's Phase 5/6 timeline (`rt timestep limiter`, `rt timestep in the hydro timestep criteria`) and is still being actively adjusted as of the most recent commits.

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
3. `src/stars/star_feedback.c` (mechanical feedback) — the clearest example of the physics, with an explicit citation (Kim & Ostriker 2015) to read alongside it.
4. `src/blackholes/bh_accretion.c` — pick whichever accretion model (`#ifdef`) your simulations actually use and read only that branch.
5. `src/stars/star_radiation.c` + `star_radiation_tree.c` — leave for last; it's the most complex piece and the one most likely to have changed again by the time you read this.