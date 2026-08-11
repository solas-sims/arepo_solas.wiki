# What is implemented

This fork adds two new first-class particle types on top of public [AREPO](https://gitlab.mpcdf.mpg.de/vrs/arepo)
— resolved star particles and black hole particles — with their own physics modules feeding back
onto the gas. For detail beyond the summary below, see:

- **[Development Guide and Onboarding Reference](./Development-Guide-and-Onboarding-Reference)** — timeline of what was built, when, and why.
- **[Technical Reference](./Technical-Reference)** — file-by-file, function-level detail for `src/stars/` and `src/blackholes/` (maintained in `documentation/source/` on `main`, not here).
- **[Integration Points](./Integration-Points)** — how those two modules hook into the rest of AREPO.
- **[FOF seeding branch](./FOF-seeding-branch)** — on-the-fly FOF halo seeding for black holes.
- **[Parameters](./Parameters)** — compile-time flags and runtime parameters, in one place.

This page is now a summary and a running todo list, not the technical detail itself — please
edit the linked pages/files for anything more than a one-line status change here.

## Summary

Star formation can proceed as traditional population particles (`AGORA_SF`, `JEANS_SF`,
`JEANS_MASS_BASED`) or as individually resolved, IMF-sampled stars
(`INDIVIDUAL_STAR_BY_STAR_FORMATION`). Stars feed back mechanically (winds, supernovae, with
mass/metal injection) and radiatively (photoionization, photoelectric heating, radiation
pressure, H2 dissociation via a tree-based ray trace). Black holes accrete via Bondi, torque, or
ADP models, feed back thermally, and can be seeded either by the older fixed-schedule route or,
since the `fof`-branch merge, on-the-fly during the code's regular FOF passes
(mass- or zero-metallicity-triggered). Cooling and chemistry run through **Grackle**, with
`GRACKLE_CHEMISTRY≥2` (H2 network) required for any radiation build. AGN jet feedback exists in
the code and Config system but is explicitly marked **not operational yet**.

Cooling: contact Balu. Star formation / feedback: contact Chris/Balu. Radiation/BH: contact Nick.

# What needs to be implemented / confirmed

*(Reviewed against the codebase as of the `Star_feedback_radiation`→`main` promotion and the
`merge-fof-into-star-feedback` merge, Aug 2026. Items below marked "confirm" are things the
Development Guide and Integration Points pages don't settle definitively — check with the named
person rather than trusting this list blindly.)*

Balu:

1. **Confirm** whether the current `GRACKLE_CHEMISTRY≥2` build is genuinely non-equilibrium
   chemistry, or still a tabulated network with H2 species tracked but equilibrium assumed —
   the original ask (non-equilibrium cooling + H2 tracking) may now be partially rather than
   fully done.
2. ~~Overdensity condition for the Jeans-based SF models, to avoid spurious star formation in
   low-density regions~~ — **done**. `CritOverDensity` now applies across all star formation
   flags (not just the Jeans-based ones), gating star formation on overdensity in addition to
   each model's own density/Jeans criterion.

Nick:

1. ~~Replace CELib with our own tabulated values~~ — **done**. CELib was fully removed Feb 2026;
   superseded by the individual star-by-star formation module and `star_tables.c`.
2. ~~Photo-ionisation and photo-electric heating~~ — **done**. This is now the whole
   `src/stars/star_radiation*` module (Phase 5 of the Development Guide).
3. Port BH feedback to cosmological runs; rethink the BH feedback strategy for cosmo runs if
   needed — **confirm current status**, not addressed in the Development Guide or Integration
   Points as far as I can tell.
4. AGN jet feedback (`BH_JET_FEEDBACK`, `BURST_MODE`, `JET_TRACER`) — present in the code and
   Config system but explicitly flagged **"not operational yet"** in source comments as of the
   last Development Guide update. Needs finishing before it can be relied on.

Chris:

1. Refinement for BH jets — `bh_refinement.c` / `REFINEMENT_AROUND_BH` exist and refine around
   black holes generally, but jet-specific refinement logic isn't obviously separated out.
   **Confirm** whether this satisfies the original question or whether jets (once operational)
   need their own refinement criterion.
2. ~~On-the-fly FOF for BH seeding~~ — **done**, see [FOF seeding branch](./FOF-seeding-branch)
   (`HALO_SEEDING`/`BLACKHOLE_SEEDING`, merged into `main`). The PopIII/PopII transition switch
   based on metallicity — `BH_SEED_ON_ZERO_METALLICITY` exists as a *seeding* channel, but
   **confirm with Balu** whether it also drives a PopIII/PopII star-formation-mode switch, or
   whether that half of the original request is still open.

Nicole:

1. ~~BH accretion: Bondi, infall/torque-driven, sink+accretion radius~~ — **done**.
   `BONDI_ACCRETION`, `TORQUE_ACCRETION`, `ADP_ACCRETION` all exist as Config flags.

New items surfaced since the last update of this page:

- Host-mode wind injection is a stub (`Wind_feedback_host()` currently calls `terminate()`) —
  only the mesh delivery path for winds is implemented.
- `RAD_OPENING_ANGLE` is consumed throughout the source but is **not yet listed** in
  `Template-Config.sh` or `template_config.yaml` — needs adding for discoverability.
- `star_radiation()` was moved to the end-of-step hook (21 Jul 2026) and was explicitly flagged
  "needs testing" at the time — worth confirming that's been validated since.

### Collaboration meet on 31/08/2025

*(date corrected — 31/09 doesn't exist; if this was actually a different date, please fix)*

A whiteboard summary of above:
![solas physics](./images/solas_physics.jpg)

A rough science goal:
![science goals](./images/solas_plans.jpg)

*This meeting summary is now ~1 year old relative to the current state of the code — a refreshed
planning session covering radiation, AGN jets, and halo seeding might be due.*
