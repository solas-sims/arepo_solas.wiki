## Isolated Disc

The AGORA disc galaxy (ICs: lo- and med-res) includes a gas disc, dark matter halo, and a stellar bulge and disc, and has been used in [Kim et al. (2016)](https://ui.adsabs.harvard.edu/abs/2016ApJ...833..202K/abstract).

Download the ICs (without background grid): [low](https://www.dropbox.com/scl/fi/2vi1duuf3j1e5fjbwi71v/agora_disc_diagnostics.py?rlkey=55q4try0c34j6qqlnkdf7hp5r&dl=0), [medium](https://www.dropbox.com/scl/fi/kgset7s5qq8xm7pewqdk9/agora_galaxy_med_arepo.hdf5?rlkey=8i7wvnxe5pgygk7mwtvhjhpbo&dl=0) and [high](https://www.dropbox.com/scl/fi/5m75hkc63604l0xvx9pav/agora_galaxy_hi_arepo.hdf5?rlkey=pl4efady0vzj7ngirk7dt7iz1&dl=0) 

Download the ICs (with background grid): [low](https://www.dropbox.com/scl/fi/o2hf4vavi95phk9voak02/agora_galaxy_low_arepo-with-grid.hdf5?rlkey=7bbb23drtdr7n6b1sw7330paw&dl=0), [medium](https://www.dropbox.com/scl/fi/s2at1p5qv21upyhrf7y47/agora_galaxy_med_arepo-with-grid.hdf5?rlkey=cpmhlpok6heh8xk2u1a99q3xe&dl=0)

Recommended values for the low-resolution Arepo run.

```
GridSize = 32
MeanVolume = 244.141
ReferenceGasPartMass = 8.59322e-05
BoxSize = 200
```

Recommended values for the medium-resolution Arepo run.

```
GridSize = 32
MeanVolume = 255.767
ReferenceGasPartMass = 8.59322e-06
BoxSize = 203.126
```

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