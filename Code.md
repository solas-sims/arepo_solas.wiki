# What is implemented

There are quite a few additions with respect to the [public Arepo code](https://gitlab.mpcdf.mpg.de/vrs/arepo).

### Cooling

Please contact Balu for more info.  

Grackle can be used for cooling and chemistry. Grackle will have to compiled as a library and linked via the Makefile.
The code now tracks the total Metallicity. The current implmentation only takes care of equilibrium cooling mode of Grackle.
Relevant compile-time flags are:

- `COOLING` : Enable gas cooling
- `USE_GRACKLE` : Master switch for Grackle
- `GRACKLE_CHEMISTRY=0` : Currently only supports this mode
- `METALS` : Track total metallicity as a passive scalar
- `PASSIVE_SCALARS=1` : Needed by `METALS`

### Star Formation

Please contact Chris/Balu for this part.

Currently we have two extra models of star formation implemented:

1. `AGORA_SF`:  based on the agora paper (Kim et al. 2016)
2. `JEANS_SF`: based on the idea that star formation happens in Jeans unstable cells. Cells are flagged as star forming when the Jeans length is not resolved.
3. `JEANS_MASS_BASED`: Similar to `JEANS_SF` but now the condition is that the Jeans mass is not resolved. We compare the Jeans mass against input parameter `JeansMassThreshold` times that of the gas cell mass.

### Feedback

Please contact Nick for this section.

1. Thermal and Kinetic feedback from supernovae. Along with Mass and Metal injection.
2. Winds as well.

# What needs to be implemented

Balu:

1. Non-equilibrium cooling with Grackle. Also enable tracking of molecular Hydrogen (H_{2}).

2. Add an overdensity condition for the Jeans based SF models. To avoid spurious star formation in low density regions.

Nick:

1. Replace CeLIB with our own tabulated values. This should enable continuous energy injection.

2. Photo-ionisation and photo-elctric heating (eg. Smith+21). Both of these can be passed as a heating term to Grackle. Balu to liase on this.

3. Port BH feedback to cosmo runs; Do we need to rethink the BH feedback strategy for cosmo runs?

Chris:

1. Do we need to do refinement for BH jets? How can this be done?

2. On the fly FOF for BH seeding. Balu is also interested in interacting with on the fly FOFs to have a switch that can enable PopIII/PopII transition based on metallicity.

Nicole:

1. BH accertion: Bondi, infall accretion, torque-driven, sink+accretion radius.

### Collaboration meet on 31/09/2025

A whiteboard summary of above:
![solas physics](./images/solas_physics.jpg)

A rough science goal:
![science goals](./images/solas_plans.jpg)
