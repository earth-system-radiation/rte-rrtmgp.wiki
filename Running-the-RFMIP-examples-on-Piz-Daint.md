# Directories, etc. 

Set the environment variable `RRTMGP_DIR` to point to your local installation, i.e. 

`export RRTMGP_DIR=$SCRATCH/rte-rrtmgp/build
`

# Building the code
## Modules, compilers etc.
For both CPU and GPU we'll use current PGI compilers and netcdf libraries: 

`module swap PrgEnv-cray PrgEnv-pgi`

`module swap pgi pgi/19.4.0`

`module load cray-netcdf/4.6.3.0 cray-hdf5/1.10.5.0`

`module load craype-accel-nvidia60`

`module unload cray-libsci_acc`
 
Set the Fortran compiler with
`export FC=ftn`

For building the CPU version you can try debugging compiler flags: 
`export FCFLAGS="-g -Minfo -Mbounds -Mchkptr -Mstandard -Kieee -Mchkstk -Mallocatable=03"`

For the GPU version -Mbounds doesn't work: 
`export FCFLAGS="-g -Minfo          -Mchkptr -Mstandard -Kieee -Mchkstk -Mallocatable=03 -ta=tesla:cc60,cuda9.2"`

## Build 
cd $RRTMGP_DIR

make clean; make -j 4

cd $RRTMGP_DIR/../examples/rfmip-clear-sky

make -j 2
