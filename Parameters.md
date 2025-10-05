# Build Parameters

```
#STARS
#STAR_BY_STAR
#WINDS
#SUPERNOVAE
#USE_CELIB              # Use the CELib libraries

#--------------------------------------- Star Formation parameters
#EEOS_SF                # Default SF scheme in Arepo - effective equation of state scheme from Springel & Hernquist (2003)
#AGORA_SF               # Agora based SF
#JEANS_SF               # Jeans length based SF
#JEANS_MASS_BASED       # Jeans mass based SF

#--------------------------------------- Black Hole parameters
#BLACKHOLES
#BURST_MODE
#BONDI_ACCRETION
#INFALL_ACCRETION
#OUTPUT_TIMEBIN_BH

#REFINEMENT_AROUND_BH
#MIN_REFINEMENT_BH_MASS
#REFINEMENT_AROUND_BH_FIXED
#REFINEMENT_AROUND_BH_HYBRID
#BH_JET_FEEDBACK
#BH_JET_REFINEMENT
#OUTPUT_REFBHCOUNTER

#OUTPUT_TIMEBIN_STAR
#OUTPUTTIMESTEP_BH

#--------------------------------------- Cooling parameters
#USE_GRACKLE
#GRACKLE_CHEMISTRY=0 # Curretly only grackle mode=0 (lookup tables) with no chemistry network is supported

#--------------------------------------- Metal parameters
#METALS # Advect all metals, ie metal mass fraction, as a PASSIVE_SCALARS.

#WENDLAND_C2_KERNEL
```
## Star Formation

### AGORA_SF model
There is a threshold on the number density of hydrogen atoms that determines when star formation can proceed. The default value is,
```
StarFormationNumberDensityThreshold	10
```
In `sfr_AGORA.c`, this is used as follows;

```
  sf_dens_threshold=All.StarFormationNumberDensityThreshold*PROTONMASS/All.UnitDensity_in_cgs;

  ...

  flag = 1; /* default is normal cooling */

  /* enable star formation if gas is above SF density threshold */
  if(dens * All.cf_a3inv >= sf_dens_threshold)
     flag = 0;

```
The efficiency of star formation is set by,
```
StarFormationEfficiency			0.1
```
This is a dimensionless parameter and is used as follows to fix the star formation rate in `sfr_AGORA.c`;
```
    //  Compute the freefall time
    t_freefall=sqrt(3.*M_PI/32/All.G/SphP[i].Density); // freefall time in code units

    SphP[i].Sfr=All.StarFormationEfficiency*P[i].Mass/t_freefall * (All.UnitMass_in_g / SOLAR_MASS) / (All.UnitTime_in_s / SEC_PER_YEAR);
```

## JEANS_SF model
The `JEANS_SF` model can be `JEANS_MASS_BASED` or Jeans Length based (the default). If `JEANS_MASS_BASED` is used, the parameter `JeansMassThreshold` needs to be set. The default is,
```
JeansMassThreshold                     1.0
```
In both cases, this defines the threshold condition for star formation to proceed. If star formation occurs, the efficiency of star formation is set by,
```
StarFormationEfficiency			0.1
```
This is a dimensionless parameter and fixes the star formation rate. These are implemented in `sfr_JEANS.c` as follows;

```
#ifdef JEANS_MASS_BASED
  double jeans_mass, jeans_mass_thresh;
#else 
  double cell_size, jeans_length;
#endif

   ....

#ifdef JEANS_MASS_BASED
    {
      jeans_mass = get_jeans_mass(i);
      /* enable star formation if jeans mass is smaller than factor x gas cell mass */
      if(jeans_mass < All.JeansMassThreshold * P[i].Mass)
        flag = 0;
    }
#else 
      cell_size = 2.0 * get_cell_radius(i);
      jeans_length = get_jeans_length(i);     
      /* enable star formation if jeans length is smaller than the gas cell, i.e. we are not resolving the jeans length */
      if(jeans_length < cell_size)
        flag = 0;
#endif

    ....

    //  Compute the freefall time
    t_freefall=sqrt(3.*M_PI/32/All.G/SphP[i].Density); // freefall time in code units

    SphP[i].Sfr=All.StarFormationEfficiency*P[i].Mass/t_freefall * (All.UnitMass_in_g / SOLAR_MASS) / (All.UnitTime_in_s / SEC_PER_YEAR);

```

### Feedback
Both stars and black holes require the local density to be estimated. `DesNgb` and `DesDev` define the number of neighbours and the range of deviation in that number allowed. 
```
DesNgb					32
DesDev					8
```

```
FeedbackTime				0.01
WindVelocity				100
Ftherm					1
Fsn					1
```