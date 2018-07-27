**RTE+RRTMGP** is a set of codes for computing radiative fluxes in planetary atmospheres. 

**RTE** [computes](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-Solvers) radiative _fluxes_ given values of _optical properties_, [_source functions_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-source-functions), and boundary conditions.

**RRTMGP** computes the _optical properties_ and [_source functions_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-source-functions) of the gaseous atmosphere given the distribution of temperature, pressure, and [_gas concentrations_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RRTMGP:-gas-concentrations) within the atmosphere. 

**RTE+RRTMGP** is a collaboration between the University of Colorado and Atmospheric and Environmental Research, Inc. Please contact Robert Pincus and Eli Mlawer at [rrtmgp@aer.com](mailto:rrtmgp@aer.com) or open an issue on this Github site. 

In the Fortran 2003 interface documented here each of the italicized phrases above corresponds to a class which bundles some combination of code and data.

# Table of contents

[Workflow](https://github.com/RobertPincus/rte-rrtmgp/wiki/Workflow)

[Conventions](https://github.com/RobertPincus/rte-rrtmgp/wiki/Conventions)

RTE (Radiative Transfer for Energetics) 
* [Solvers](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-Solvers)
* Optical properties
* [Source functions](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-source-functions) 

RRTMGP (RRTM for GCM Applications - Parallel) 
* [Gas concentrations](https://github.com/RobertPincus/rte-rrtmgp/wiki/RRTMGP:-gas-concentrations) 
* Gas optics 

Migrating from RRTMG