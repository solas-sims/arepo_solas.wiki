## Isolated Disc

**Recommend updating the links below.** All four now have an in-repo, version-controlled
equivalent in [`examples/agora_disc_star_formation_3d/`](https://github.com/solas-sims/arepo_solas/tree/main/examples/agora_disc_star_formation_3d)
on `main` — `Config.sh`, `param.txt`, `get_ics.sh`/`get_tables.sh` (which fetch the ICs and
tables that used to be standalone Dropbox files), and `agora_disc_diagnostics.py` — with its
own [README](https://github.com/solas-sims/arepo_solas/blob/main/examples/agora_disc_star_formation_3d/README.md)
walking through build/run. It's also the example CI now builds and runs on every push to
`pawsey-pulse-gpu` (see [Home](./Home)'s "Pawsey PULSE GPU branch" section), so it's the
version that's actually kept working, unlike the standalone files below.

The AGORA disc galaxy (ICs: lo- and med-res) includes a gas disc, dark matter halo, and a stellar bulge and disc, and has been used in [Kim et al. (2016)](https://ui.adsabs.harvard.edu/abs/2016ApJ...833..202K/abstract).

Download the ICs (with background grid): [low](https://www.dropbox.com/scl/fi/m439mkz9vfjvcbflucu3f/agora_lowres_arepo_ic_without_u-with-grid.hdf5?rlkey=c142iij59ruj9nwehj28licsp&dl=0)

The Config file used to generate the Arepo executable is [here](https://www.dropbox.com/scl/fi/f9kjtwfwmqkwy7gfuceas/AGORAConfig.sh?rlkey=dg6eukeli97y674bvb9z96vs1&dl=0).

The parameter file used to run Arepo is [here](https://www.dropbox.com/scl/fi/8pkmnxfbd85qk5jmvsm08/agora_param.txt?rlkey=7bvdjclw8voh70qx7inm3g07y&dl=0).

Python script to analyse outputs: [agora_disc_diagnostics.py](https://www.dropbox.com/scl/fi/2vi1duuf3j1e5fjbwi71v/agora_disc_diagnostics.py?rlkey=55q4try0c34j6qqlnkdf7hp5r&dl=0)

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