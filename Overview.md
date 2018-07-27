**RTE+RRTMGP** is a set of codes for computing radiative fluxes in planetary atmospheres. 

**RTE** [computes](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-Solvers) radiative _fluxes_ given values of _optical properties_, [_source functions_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-source-functions), and boundary conditions.

**RRTMGP** computes the _optical properties_ and [_source functions_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-source-functions) of the gaseous atmosphere given the distribution of temperature, pressure, and [_gas concentrations_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RRTMGP:-gas-concentrations) within the atmosphere. 

**RTE+RRTMGP** is a collaboration between the University of Colorado and Atmospheric and Environmental Research, Inc. Please contact Robert Pincus and Eli Mlawer at [rrtmgp@aer.com](mailto:rrtmgp@aer.com) or open an issue on this Github site. 

In the Fortran 2003 interface documented here each of the italicized phrases above corresponds to a class which bundles some combination of code and data.

A typical workflow for a clear-sky calculation is to 
1. allocate memory
2. set gas concentration values
3. compute the optical properties of the gaseous atmosphere
4. compute radiative fluxes   

This repository contains all the pieces needed to perform a clear-sky calculation. An [example](https://github.com/RobertPincus/rte-rrtmgp/tree/master/examples/rfmip-clear-sky) is provided. 

An all-sky calculation is a small variant 
1. allocate memory
2. set gas concentration values
3. compute the optical properties of the gaseous atmosphere
4. compute the optical properties of aerosol and add these to the optical properties
5. compute the optical properties of clouds and add these to the optical properties
6. compute radiative fluxes

Users must provide methods for computing the optical properties of clouds and gases. 