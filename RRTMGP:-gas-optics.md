Class `ty_gas_optics` in module `mo_gas_optics` in the RRTMGP library computes the 
[_optical properties_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-optical-properties) and 
[_source functions_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-source-functions) of the gaseous atmosphere given the distribution of temperature, pressure, and 
[_gas concentrations_](https://github.com/RobertPincus/rte-rrtmgp/wiki/RRTMGP:-gas-concentrations) within the atmosphere. 

Class `ty_gas_optics` extends class `ty_optical_props` from module [`mo_optical_properties`](https://github.com/RobertPincus/rte-rrtmgp/wiki/RTE:-optical-properties) and so inherits methods for describing the spectral discretization including the number of bands and _g_-points. 

There are two variants of the `ty_gas_optics` class: one for problems for which the source of radiation are internal to the planetary atmosphere ("longwave" or "terrestrial" problems) and one for which radiation comes from a star ("shortwave" or "solar" problems). Since the data required are different these variants have slightly different `load()` and `gas_optics()` interfaces as described below. 

The example below assume a declaration like `type(ty_gas_optics) :: go`. 

### Initialization

Variables of class `ty_gas_optics` require a relatively involved set of lookup tables in order to compute optical properties from atmospheric state and composition. These data are provided in netCDF files in the `rrtmgp/data/` directory. The fields in the netCDF file must be passed to the `load()` functions, invoked as `err_msg = go%load(...)`, before the gas optics class can be used. 

The longwave/shortwave variant is set depending on what data are provided to `load()`. Logical functions `go%source_is_external()` and `go%source_is_internal()` can be used to determine the variant. 

RRTMGP does not read the netCDF files directly (we expect the code to be used in many environment with specific requirements) but a straightforward implementation is available in `examples/rfmip-clear-sky/mo_load_coefficients.F90`. 

### Computing optical properties and source functions 

RRTMGP implements a _k_-distribution in which the mapping between frequency and _g_-point depends on the state of the atmosphere so that optical properties and source functions are computed simultaneously. For computing the quantities for longwave/internal-source problems the interface is 

```fortran
  function gas_optics(play, plev, tlay, tsfc, gas_desc, &
                      optical_props, sources,           &
                      col_dry, tlev) result(error_msg)
    real(wp), dimension(:,:), intent(in   ) :: play, &   ! layer pressures [Pa, mb]; (ncol,nlay)
                                               plev, &   ! level pressures [Pa, mb]; (ncol,nlay+1)
                                               tlay      ! layer temperatures [K]; (ncol,nlay)
    real(wp), dimension(:),   intent(in   ) :: tsfc      ! surface skin temperatures [K]; (ncol)
    type(ty_gas_concs),       intent(in   ) :: gas_desc  ! Gas volume mixing ratios
    ! output
    class(ty_optical_props_arry),  &
                              intent(inout) :: optical_props ! Optical properties
    class(ty_source_func_lw    ),  &
                              intent(inout) :: sources       ! Planck sources
    character(len=128)                      :: error_msg
    ! Optional inputs
    real(wp), dimension(:,:),   intent(in   ), &
                           optional, target :: col_dry, &  ! Column dry amount; dim(ncol,nlay)
                                               tlev        ! level temperatures [K]l (ncol,nlay+1)
```

The interface for shortwave/stellar-source problems is 
```fortran 
  function gas_optics(play, plev, tlay, gas_desc,   & ! mandatory inputs
                      optical_props, toa_src,       & ! mandatory outputs
                      col_dry) result(error_msg)      ! optional input

    real(wp), dimension(:,:), intent(in   ) :: play, &   ! layer pressures [Pa, mb]; (ncol,nlay)
                                               plev, &   ! level pressures [Pa, mb]; (ncol,nlay+1)
                                               tlay      ! layer temperatures [K]; (ncol,nlay)
    type(ty_gas_concs),       intent(in   ) :: gas_desc  ! Gas volume mixing ratios
    ! output
    class(ty_optical_props_arry),  &
                              intent(inout) :: optical_props
    real(wp), dimension(:,:), intent(  out) :: toa_src     ! Incoming solar irradiance(ncol,ngpt)
    character(len=128)                      :: error_msg

    ! Optional inputs
    real(wp), dimension(:,:), intent(in   ), &
                           optional, target :: col_dry ! Column dry amount; dim(ncol,nlay)
```
Both routines are called as `err_msg = go%gas_optics(...)`

The data provided to the gas optics class is defined for a range of temperatures and pressures, the limits of which can be determined via calls to real-valued functions `go%get_press_ref_min()`, `go%get_press_ref_max()`, `go%get_temp_ref_min()`, and `go%get_temp_ref_max()`. RRTMGP will not extrapolate; if the temperatures or pressures outside this range are provided as inputs to `gas_optics()` the calculation will fail and report an error. 