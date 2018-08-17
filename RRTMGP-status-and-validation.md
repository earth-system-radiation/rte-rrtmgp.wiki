### How RRTMGP is validated

RRTMGP gas optics has been built from LBLRTM_v12.8 (including MT_CKD_3.2) and line parameter file aer_v_3.6. (Code and data are available on the [AER web site](http://rtweb.aer.com).) Clear sky validations have been performed with respect to calculations using the same LBLRTM version, with 6 streams used for the LW and 8 steams used for scattering (Rayleigh) calculations with the adding-doubling code CHARTS in the SW. 

Calculations of flux and heating rates by RRTMGP are validated for the clear sky using a suite of 42 atmospheres covering a wide range of temperatures and water vapor and ozone abundances. Fluxes and heating rates are validated for individual bands, as well as for the broadband. Radiative forcings are validated using these 42 atmospheres for CO2 and CH4 using 2 x pre-industrial (PI) - 1xPI and 4xPI - 1xPI, and for N2O using present-day - PI. Although attention is  given to the accuracy of the band-by-band forcing values, primary consideration is given to the broadband forcing at the TOA, surface, as well as for the troposphere and stratosphere regions individually.

### RRTMGP_LW status

As of [commit 158fe...](https://github.com/RobertPincus/rte-rrtmgp/pull/2) on 9-Aug-2018 the gas optics data has been validated for the clear sky and is ready for scientific use. There are some caveats:
1. Halocarbons (e.g. CFC11) have not yet been implemented.
2. The validation has been done for a 6-stream (i.e. 3-angle option) calculation by RTE+RRTMGP. As currently implemented, 1-angle calculations in all bands use the "diffusivity angle", and are somewhat less accurate (typical increase in RMS error for broadband flux and heating rates - 20%) than the 3-angle calculations. An upcoming code enhancement will switch to the use of optimized variable diffusivity angle, as is used in RRTMG_LW.
3. The current gas optics has 16 monochromatic points (g-points) per band, for a LW total of 256. An upcoming enhancement will reduce the total number of g-points with a minimal reduction in accuracy, as was done in the development of RRTMG.

### RRTMGP_SW status

The available gas optics data are prototypes to test implementations but should not be used for science. The development of a validated gas optics has been completed (i.e. accurate with respect to validation measures described above), but is undergoing further validation with respect to additional validation cases.