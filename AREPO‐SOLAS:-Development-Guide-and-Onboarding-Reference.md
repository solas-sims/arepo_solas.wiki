**Repository:** [solas-sims/arepo_solas](https://github.com/solas-sims/arepo_solas)(https://github.com/solas-sims/arepo_solas)

**Branch documented:** `Star_feedback_radiation`

**Document generated:** July 2026, covering development from November 2024 – July 2026

**Base code:** [[AREPO public release](https://gitlab.mpcdf.mpg.de/vrs/arepo/)](https://gitlab.mpcdf.mpg.de/vrs/arepo/) (Springel 2010; Pakmor et al. 2011, 2013, 2016; Weinberger et al. 2019), mirrored in this repo's `public` branch.

This document is meant as a starting point for new students, postdocs, and collaborators joining the group. It explains **what has been built on top of public AREPO**, **why**, and **where to find it in the code**, so you don't have to reconstruct 984 commits of history from scratch. It is not a substitute for reading the code — it's a map.

---

## 1. How this repo is organized

The repo has four branches worth knowing about:

| Branch | What it is |
|---|---|
| `public` | Unmodified mirror of the official AREPO release. Use this as the reference point for "what did we change?" |
| `main` | An earlier integration branch (last updated Jan 2026, "fof branch" update) |
| `Star_feedback` | The predecessor development branch, focused on star/BH particles and feedback before radiative transfer was added |
| `Star_feedback_radiation` (**active**) | Current working branch. Contains everything in `Star_feedback` plus radiative transfer from star particles |

If you want to see the *total* accumulated difference from vanilla AREPO at any time, diff against `public`:
```bash
git diff origin/public...Star_feedback_radiation --stat
```
As of this writing that's **121 files changed, ~20,000 lines added** relative to public AREPO, concentrated in two brand-new subsystems (`src/stars`, `src/blackholes`) plus substantial modification of the domain decomposition, I/O, cooling, and timestep code needed to support them.

**Primary contributors (last 24 months, by commit count):** Nick Maragkakis (majority of commits, under both "Nick Maragkakis" and "Nick"), Balu Sreedhar, Chris Power, Pascal Jahan Elahi.

---

## 2. The one-paragraph summary

Starting from public AREPO (a moving-mesh gravity + magnetohydrodynamics code), this fork adds **resolved star particles** and **black hole particles** as first-class entities with their own physics modules, feeding back onto the gas through **mechanical feedback (winds, supernovae), radiation (photoionization, photoelectric heating, radiation pressure, dissociation), and AGN feedback (thermal and jet-mode)**. Star formation can proceed either in the traditional "particle represents a stellar population" mode or in a newer **individual, star-by-star formation** mode where single resolved stars are drawn from an IMF. Cooling and chemistry now run through the **Grackle** library rather than AREPO's built-in tables. None of this exists in public AREPO — it's the core scientific contribution of this fork.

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

### Phase 5 — Radiative transfer (`Star_feedback_radiation` branch, Feb 2026–present)
Branched off `Star_feedback` at the end of February 2026 specifically to add **radiation transport from star particles**: a tree-based ray-tracing walk (`star_radiation_tree.c`) delivering photoionization, photoelectric heating, radiation pressure, and H2 dissociation to gas cells. This is the most active area of development right now (most commits in the last 8 weeks touch `src/stars/star_radiation*`), and includes recent work on radiative-transfer-aware timestep limiters and per-species (HI/HeI/HeII) heating rates that need a modified Grackle build to function — see the caveat in Section 6.

### Phase 6 — AGN jets, refinement, ongoing hardening (Apr–Jul 2026, interleaved)
In parallel: a jet tracer field for AGN jet-mode feedback, mesh refinement triggered around black holes and around cells hosting many star particles, domain-balance weighting so MPI load-balancing accounts for feedback cost, and a large number of correctness fixes (guarding against zero-mass cells, array overflows, infinite loops in the radiation tree walk, MPI export buffer sizing).

---

## 4. New physics modules — what's where

### `src/stars/` — entirely new, 17 files
The star particle framework: density estimation around stars (`star_density*.c`), stellar feedback delivery — both the SPH-like neighbor-loop variant and mesh-based variant (`star_feedback*.c`, `host_injection.c`), the radiative transfer implementation (`star_radiation*.c`), and lookup tables for stellar properties (`star_tables.c`, driven by `StarTablesFile` in the parameter file — see Section 5).

### `src/blackholes/` — entirely new, 11 files
Mirrors the star module's structure for black holes: density (`bh_density.c`), accretion (`bh_accretion.c`, supports Bondi, torque, and ADP accretion models — see Config flags), feedback (`bh_feedback.c` for thermal, `bh_jet_feedback.c`/`bh_jet_density.c` for jet mode), particle swallowing (`bh_swallow.c`), and refinement of cells near BHs (`bh_refinement.c`).

### `src/star_formation/individual_star_formation/` — entirely new, 4 files
The star-by-star formation scheme described in Phase 4 above: `individual_star_formation.c` (core logic), `sf_massdrain.c` (removing formed stellar mass from the gas reservoir), `sf_starbystar.c` / `sfr_starbystar.c` (IMF sampling and star formation rate bookkeeping).

### `src/star_formation/` (top level) — 2 new files, several modified
Two additional star-formation criteria beyond public AREPO's default: `sfr_AGORA.c` (AGORA-project-style prescription) and `sfr_JEANS.c` (Jeans-length/mass-based threshold). The pre-existing `starformation.c` and `sfr_eEOS.c` were modified to interface with the new feedback framework.

### `src/cooling/` — modified, not new
`cooling.c`, `cooling_proto.h`, `cooling_vars.h` were extended to support the Grackle path (Phase 3) alongside AREPO's native cooling, and later to zero out radiation-transfer fields after each Grackle call and to pass through per-species photoionization heating rates.

### Everything else that changed (`domain`, `io`, `init`, `main`, `time_integration`, `mesh/voronoi`, `gravity`, `hydro`, `utils`) — supporting infrastructure
These weren't given new physics — they were modified so the rest of the code correctly handles the new particle types: domain decomposition and MPI exchange of star/BH structs, snapshot I/O fields, timestep criteria that now account for radiative-transfer and star/BH activity, mesh refinement criteria triggered by star/BH proximity, and passive scalar advection for metals.

---

## 5. Build system and configuration

- **Two build systems coexist**: the original AREPO `Makefile`/`Template-Config.sh`/`prepare-config.perl` workflow, and a newer **CMake** build (introduced Oct 2025 – Feb 2026: `CMakeLists.txt`, `cmake/`, `template_config.yaml`, `example_cmake_build.sh`). If you're setting up a new build environment, check with whoever onboarded you which is currently preferred for cluster you're using — both are actively maintained as of this writing.
- **New Config.sh flags** (the compile-time physics switches), all listed under a `SOLAS additions` header in `Template-Config.sh` ahead of the untouched public-AREPO options:

  | Category | Key flags |
  |---|---|
  | Metals/passive scalars | `PASSIVE_SCALARS`, `METALS` |
  | Cooling | `USE_GRACKLE`, `GRACKLE_CHEMISTRY` (currently only tabulated mode 0 supported) |
  | Star formation | `EEOS_SF`, `AGORA_SF`, `JEANS_SF`, `JEANS_MASS_BASED`, `INDIVIDUAL_STAR_BY_STAR_FORMATION` (requires `STAR_PARTICLES=2` and `USE_SFR`) |
  | Stars/feedback | `STARS`, `STAR_PARTICLES` (0/1 = population particles, 2 = resolved individual stars), `STAR_FEEDBACK`, `WINDS`, `RADIATION`, `RADIATION_PRESSURE`, `PHOTOELECTRIC_HEATING`, `DISSOCIATION`, `PHOTOIONIZATION`, `SUPERNOVAE` |
  | Black holes | `BLACKHOLES`, `BH_CONSTANT_RADIUS`, `BONDI_ACCRETION`/`TORQUE_ACCRETION`/`ADP_ACCRETION`, `BH_FEEDBACK`, `BH_THERMAL_FEEDBACK`, `BH_JET_FEEDBACK`, `BURST_MODE`, `JET_TRACER`, `REFINEMENT_AROUND_BH` and variants |
  | Misc | `FEEDBACK_TESTING_RESTRICT_SNAPSHOTS`, `FIND_HALOS` |

  ⚠️ **As flagged directly in the source comments**: `BH_JET_FEEDBACK`, `BURST_MODE`, and `JET_TRACER` are explicitly marked "**not operational yet**" — don't assume jet-mode AGN feedback works end-to-end without checking current status with the team.

- **New `param.txt` runtime parameters**, also grouped under a `SOLAS additions` header: `InitMetallicityinSolar`, `TreecoolFile`, `GrackleDataFile`, `StarFormationEfficiency`, `StarFormationNumberDensityThreshold`, `IMF`, `StarTablesFile`, and (commented out/optional) `RefStarsPerCell` for refinement around star-hosting cells.

- **Worked example**: `examples/galaxy_merger_star_formation_3d/` is the example problem set up to exercise this fork's star formation physics — good first thing to compile and run.

---

## 6. Known caveats worth flagging to newcomers

- **AGN jet feedback is not operational yet** (see Section 5) — present in the code and Config system but explicitly marked incomplete.
- **Grackle chemistry mode is currently restricted to mode 0** (tabulated, no reaction network) per the Config.sh comment.
- The most recent commits (July 2026) are actively reworking how the radiative-transfer timestep interacts with the hydro timestep criterion, and adding per-species (HI/HeI/HeII) photoionization heating rates that **require a modified build of Grackle** to function — if you pull the latest `Star_feedback_radiation` and something related to ionization heating doesn't compile/run, check whether your Grackle build is the modified version referenced in the commit `Include specific heating rate fields for ionization of HI, HeI, and HeII (needs modified grackle to work)`.
- CELib was fully removed in Feb 2026 — if you find references to it in old notes, papers-in-progress, or a collaborator's memory of "how feedback yields work," that's now handled by the individual star-by-star formation module instead.

---

## 7. Keeping this document current

This document reflects the state of `Star_feedback_radiation` as of **July 2026**. The codebase is under active development (commits as recent as the day this was written), so treat Section 3 (timeline) as solid history and Section 6 (caveats) as the part most likely to go stale first.

To regenerate or extend this yourself:
```bash
# See everything that's changed vs. vanilla AREPO
git diff origin/public...Star_feedback_radiation --stat

# See commits since this doc was written
git log --since="2026-07-07" --oneline

# See which modules a recent batch of commits touched
git log --since="1 month ago" --name-only --format="%s"
```