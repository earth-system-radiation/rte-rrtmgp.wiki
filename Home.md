**RTE+RRTMGP** is a set of codes for computing radiative fluxes in planetary atmospheres. 

**RTE** [computes](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-Solvers) 
radiative [_fluxes_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-fluxes) 
given values of [_optical properties_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-optical-properties),
[_source functions_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-source-functions), 
and boundary conditions.

**RRTMGP** [computes](https://github.com/RobertPincus/rte-rrtmgp/wiki/RRTMGP:-gas-optics) the 
[_optical properties_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-optical-properties) and 
[_source functions_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-source-functions) of the gaseous atmosphere given the distribution of temperature, pressure, and 
[_gas concentrations_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RRTMGP:-gas-concentrations) within the atmosphere. 

**RTE+RRTMGP** is a collaboration between the University of Colorado and Atmospheric and Environmental Research, Inc. with support from a growing community. Please contact Robert Pincus and Eli Mlawer at [rrtmgp@aer.com](mailto:rrtmgp@aer.com) or [open an issue](https://github.com/RobertPincus/rte-rrtmgp/issues) on this Github site. 

In the Fortran 2003 interface documented here each of the italicized phrases above corresponds to a class which bundles some combination of code and data.

### Spectral discretization 

The spectral properties of the atmosphere and the source functions depend on electromagnetic wavelength (or frequency or wavenumber). RTE treats this spectral dependence by dividing the spectrum into one or more _bands_, each of which represents a continuous set of wavelengths/frequencies. Bands may be further sub-divided into _g-points_ (the language is borrowed from _k_-distributions). Each _g_-point is treated as a independent psudo-monchromatic calculation but there is no inherent mapping between _g_-points and wavelengths; the sum over _g_-points is the band-average value. 

The bands defined by RRTMGP cover the full spectrum of radiation emitted by the Sun and Earth: these are _broadband_ calculations. In RRTMGP the bands are continuous so that the ending wavelength of one band is the starting wavelength of the next.  

# Table of contents

[Workflow](https://github.com/RobertPincus/rte-rrtmgp/wiki/Workflow)

[Conventions](https://github.com/RobertPincus/rte-rrtmgp/wiki/Conventions)

RTE (Radiative Transfer for Energetics) 
* [Solvers](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-Solvers)
* [Optical properties](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-optical-properties)
* [Source functions](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-source-functions)
* [Fluxes](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-fluxes) 

RRTMGP (RRTM for GCM Applications - Parallel) 
* [Gas concentrations](https://github.com/RobertPincus/rte-rrtmgp/wiki/RRTMGP:-gas-concentrations) 
* [Gas optics](https://github.com/RobertPincus/rte-rrtmgp/wiki/RRTMGP:-gas-optics) 
* [Planck source functions](https://github.com/earth-system-radiation/rte-rrtmgp/wiki/RTE:-source-functions)

[Migrating from RRTMG](https://github.com/RobertPincus/rte-rrtmgp/wiki/Migrating-from-RRTMG)