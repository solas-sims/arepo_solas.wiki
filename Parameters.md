### Star Formation

```
StarFormationEfficiency			0.1
```

In the `AGORA_SF` model there is a threshold on the number density of hydrogen atoms that determines when star formation can proceed. In `sfr_AGORA.c`, this is used as follow;

```
  sf_dens_threshold=All.StarFormationNumberDensityThreshold*PROTONMASS/All.UnitDensity_in_cgs;

  ...

  flag = 1; /* default is normal cooling */

  /* enable star formation if gas is above SF density threshold */
  if(dens * All.cf_a3inv >= sf_dens_threshold)
     flag = 0;

```
The default value is,
```
StarFormationNumberDensityThreshold	10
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