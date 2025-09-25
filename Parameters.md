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


### Feedback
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