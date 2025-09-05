# What is implemented

There are quite a few additions with respect to the [public Arepo code](https://gitlab.mpcdf.mpg.de/vrs/arepo).

### Cooling

Grackle can be used for cooling and chemistry. Grackle will have to compiled as a library and linked via the Makefile. Please contact Balu for more info.
The code now tracks the total Metallicity. The current implmentation only takes care of equilibrium cooling mode of Grackle. Non-equilibrium cooling is not implemented yet.
Relevant compile-time flags are:
  - `COOLING` : Enable gas cooling
  - `USE_GRACKLE` : Master switch for Grackle
  - `GRACKLE_CHEMISTRY=0` : Currently only supports this mode
  - `METALS` : Track total metallicity as a passive scalar
  - `PASSIVE_SCALARS=1` : Needed by `METALS`

* What needs to be implemented

* [Test Cases](https://github.com/solas-sims/arepo_solas/wiki/Test-Cases)
