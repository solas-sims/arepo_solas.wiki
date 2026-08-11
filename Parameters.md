# Parameters

This page has moved into the main repo, alongside `parameters.c` and `Template-Config.sh`, so it
can be checked/updated in the same PR as the flags and parameters it documents rather than
drifting out of sync in a separate wiki repo (the previous version of this page was carrying
parameter names — `StarFormationNumberDensityThreshold`, `DesNgb`/`DesDev`, `FeedbackTime`,
`WindVelocity`, `Ftherm`, `Fsn` — that no longer exist in the source):

**[documentation/source/solas-parameters.md](https://github.com/solas-sims/arepo_solas/blob/main/documentation/source/solas-parameters.md)**

It covers every SOLAS-added compile-time flag and runtime parameter, cross-checked directly
against `src/io/parameters.c` — required Config flags, type, units (verified against source where
possible, flagged where not), and known-good values where a real example exists.

For narrative detail beyond a parameter table — the multi-BH-refinement-submode logic, the
`bh_merger.c` mechanism, the FOF halo-seeding pipeline — see `technical-reference.md` and
`fof_halo_seeding.md` in the same directory, linked from the parameter table where relevant.

This wiki page is now just this pointer — please don't add new parameter documentation here; edit
the file above instead so it stays versioned with the code.
