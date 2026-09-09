## Isolated Disc

The AGORA disc galaxy (ICs: lo- and med-res) includes a gas disc, dark matter halo, and a stellar bulge and disc, and has been used in [Kim et al. (2016)](https://ui.adsabs.harvard.edu/abs/2016ApJ...833..202K/abstract).

Run via [`examples/agora_disc_star_formation_3d/`](https://github.com/solas-sims/arepo_solas/tree/main/examples/agora_disc_star_formation_3d)
on `main` — see its [README](https://github.com/solas-sims/arepo_solas/blob/main/examples/agora_disc_star_formation_3d/README.md)
for full build/run steps. It's also the example CI builds and runs on every push to
`pawsey-pulse-gpu` (see [Home](./Home)'s "Pawsey PULSE GPU branch" section).

Get the ICs (with background grid) and data tables:
[`get_ics.sh`](https://github.com/solas-sims/arepo_solas/blob/main/examples/agora_disc_star_formation_3d/get_ics.sh) /
[`get_tables.sh`](https://github.com/solas-sims/arepo_solas/blob/main/examples/agora_disc_star_formation_3d/get_tables.sh)
— both still pull from Dropbox under the hood, but now keep the URLs (and a recorded SHA256
for the ICs) in one script instead of a bare link that can silently rot.

The Config file used to generate the Arepo executable is
[`Config.sh`](https://github.com/solas-sims/arepo_solas/blob/main/examples/agora_disc_star_formation_3d/Config.sh).

The parameter file used to run Arepo is
[`param.txt`](https://github.com/solas-sims/arepo_solas/blob/main/examples/agora_disc_star_formation_3d/param.txt).

Python script to analyse outputs:
[`agora_disc_diagnostics.py`](https://github.com/solas-sims/arepo_solas/blob/main/examples/agora_disc_star_formation_3d/agora_disc_diagnostics.py)

```
    # single snapshot
    python agora_disc_diagnostics.py --snapshot snap_200.hdf5

    # multiple snapshots, overlaid profiles + per-snapshot grid images
    python agora_disc_diagnostics.py \
        --snapshot snap_100.hdf5 snap_150.hdf5 snap_200.hdf5 \
        --output disc_profiles.png \
        --grid-output "disc_grid_{name}.png" \
        --mask-radius 50 \
```
