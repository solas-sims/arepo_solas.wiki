Welcome to the arepo_solas wiki!

Here you can find information about the project, its features, and how to get started.

1. This [Development Guide Onboarding Reference](./Development-Guide-and-Onboarding-Reference) explains what we have been done to the public version of Arepo over the last few years.
2. This [Technical Guide](./Technical-Reference) gives more details about key sections of the code where most development has taken place, in `src/stars` and `src/blackholes`.
3. This [Integration Guide](./Integration-Points) gives more details about how developments hook into the main `Arepo` codebase.

Please get in touch if you have any questions or suggestions.

On the right you can select the different pages of the wiki. These are:

1. [Code](./Code): That gives an overview of the Solas additions with some a running list of todos.
2. [Parameters](./Parameters): Pointer to the parameter reference — see `documentation/source/` in
   the main repo for the actual content.
3. [Test-Runs](./Test-Runs): Info about some ICs - (1) AGORA disc galaxy.

The star feedback tables can be found [here](https://www.dropbox.com/scl/fi/a085tatarnwrx3we553eu/star_feedback_tables.hdf5?rlkey=t07hdi3t5k18868kojd6nsk1y&st=ufge977k&dl=0)

## Branch structure (updated Aug 2026)

`Star_feedback_radiation` was promoted to `main` in early Aug 2026 — everything previously
described as living on `Star_feedback_radiation` is now on `main`. The `merge-fof-into-star-feedback`
branch (on-the-fly FOF halo/BH seeding, plus the `documentation/source/` migration described below)
merged into `main` shortly afterward. If you're reading an older note, PR, or paper draft that
refers to either branch name, it means `main` as of Aug 2026 or later.

## Documentation has moved into the main repo

`Technical Reference`, `FOF seeding branch`, and now the parameter reference live (or are moving)
as versioned Markdown in `documentation/source/` on `main`, alongside a Sphinx build
(`documentation/Makefile`, `conf.py`) that also carries the **untouched public AREPO manual**
(`parameterfile.md`, `config-options.md`, `running.md`, etc.) — the SOLAS-specific pages sit next
to that, not merged into it, so check `index.md`'s `toctree` to see what's actually wired in versus
what's an orphaned file. This keeps documentation in the same PRs as the code changes it describes,
rather than drifting out of sync in a separate wiki repo. This wiki is increasingly just an entry
point pointing into that directory — please edit there, not here, for anything beyond a one-line
status/link update.

## Self Interacting Dark Matter module (`sidm_module` branch)
1. [Development notes](https://github.com/solas-sims/arepo_solas/blob/sidm_module/SIDM.md): what has been implemented, what needs to be done.
2. [Implementation notes](https://github.com/solas-sims/arepo_solas/blob/sidm_module/IMPLEMENTATION.md): precisely what has been implemented, how, and where.

## Fuzzy Dark Matter module (`fdm_module` branch)
1. [Development notes](https://github.com/solas-sims/arepo_solas/blob/fdm_module/FDM.md): what has been implemented, what needs to be done.
2. [Implementation notes](https://github.com/solas-sims/arepo_solas/blob/fdm_module/FDM_IMPLEMENTATION.md): precisely what has been implemented, how, and where.

## On-the-fly FOF halo/BH seeding — now merged into `main`

*(previously "FOF Seeding module (`merge-fof-into-star-feedback` branch)" — that branch is merged,
so this is no longer a separate-branch feature to point people at.)*

1. [Development notes - BH seeding and merging](https://github.com/solas-sims/arepo_solas/blob/main/documentation/source/fof_halo_seeding.md): what has been implemented, including seeding channels not yet reflected on the wiki's own `FOF-seeding-branch` page.
2. [Development notes - Star formation thresholds](https://github.com/solas-sims/arepo_solas/blob/main/documentation/source/sf_threshold_halo_mass.md): what has been implemented. *(Not currently linked from the Sphinx docs' own homepage — orphaned in the `toctree`, worth fixing there too.)*

## Dust module (`dust_module` branch)
1. [Development notes](https://github.com/solas-sims/arepo_solas/blob/dust_module/DUST_PHASE1_IMPLEMENTATION.md): what has been implemented, what needs to be done.

## Pawsey PULSE GPU branch (`pawsey-pulse-gpu` branch)
Stable base branch for the Pawsey PULSE team's work porting stellar/BH feedback code to GPU.
1. [CI and branch protection setup](https://github.com/solas-sims/arepo_solas/blob/pawsey-pulse-gpu/documentation/source/pawsey_pulse_gpu_ci.md): compile-matrix and AGORA-disc smoke-test CI, and the branch protection requiring both to pass before merge.
