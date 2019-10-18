# Directories, etc. 

Set the environment variable `RRTMGP_DIR` to point to your local installation and specify that we'll use the OpenACC kernels (regardless of whether they run on the GPU or the CPU)

```
export RRTMGP_DIR=$SCRATCH/rte-rrtmgp/build
export RTE_KERNELS=openacc
```

# Building the code
## Modules, compilers etc.
For both CPU and GPU we'll use current PGI compilers and netcdf libraries: 

```
# Workaround to get the correct PGI libraries
export PATH=$CRAY_BINUTILS_BIN:$PATH

module load cdt/19.08
module swap PrgEnv-cray PrgEnv-pgi
module load cray-netcdf cray-hdf5
module unload cray-libsci_acc
export LD_LIBRARY_PATH=$CRAY_LD_LIBRARY_PATH:$LD_LIBRARY_PATH
export FC=ftn
```

You may also want to use the more recent PGI 19.9.0 compiler, which is installed only on the Haswell+P100 partition of the Piz Daint:
```
module load daint-gpu
module swap pgi PGI/19.9.0
```

For building the CPU version you can try debugging compiler flags: 

```
export FCFLAGS="-g -Kieee -Minfo -Mstandard -Mallocatable=03 -Mbounds -Mchkptr -Mchkstk"
```
PGI 19.9 also supports function inlining, which improves the performance: ```FCFLAGS+=-Minline,reshape,maxsize:40```

For the GPU version you'll need another module for compiler and will want to skip debugging flags: 

```
module load craype-accel-nvidia60
export FCFLAGS="-O -acc -g -Kieee -Minfo=accel -Mstandard -Mallocatable=03"
```

## Build 
```
cd $RRTMGP_DIR
make clean; make -j 4
cd $RRTMGP_DIR/../examples/rfmip-clear-sky
make -j 2
```

With the current set of modules on daint the last step gives warnings: `/usr/bin/ld: skipping incompatible /lib/libgcc_s.so.1 when searching for libgcc_s.so.1`


# Running the test cases, checking the results 
## Setting up a Python virtual environment (first time only)

Before you run the test cases you'll need a Python virtual environment. If you haven't done so before, go to the RFMIP test directory

`cd $RRTMGP_DIR/../examples/rfmip-clear-sky`

and create the environment: 
```
module load cray-python/3.6.5.3
python3.6 -m venv   --system-site-packages venv-3.6
source venv-3.6/bin/activate
pip install --upgrade pip
pip install netCDF4
pip install xarray
```

Invoke the Python virtual environment and download the files needed for the test case: 
```
module load cray-python/3.6.5.3
source venv-3.6/bin/activate
python stage_files.py
```
## Running the test cases 

`cd $RRTMGP_DIR/../examples/rfmip-clear-sky`

### CPU

Run both long wave and shortwave examples on the CPU with a fixed problem size: 

`python run-rfmip-examples.py`

### GPU

To run on the GPU you'll need to request a node: 

`salloc -N 1 -C gpu --account=XXX`

The GPUs are better suited to large problem sizes: 
```
srun ./rrtmgp_rfmip_lw 1800 multiple_input4MIPs_radiation_RFMIP_UColorado-RFMIP-1-2_none.nc ../../rrtmgp/data/rrtmgp-data-lw-g256-2018-12-04.nc
srun ./rrtmgp_rfmip_sw 1800 multiple_input4MIPs_radiation_RFMIP_UColorado-RFMIP-1-2_none.nc ../../rrtmgp/data/rrtmgp-data-sw-g224-2018-12-04.nc
```

## Comparison

`python compare-to-reference.py`