# Setting Up Python Environment

On Summit, it's easiest to managed python with anaconda. First, you need to load python with anaconda via:
```
python/3.7.0-anaconda3-5.3.0
```
If you don't know whether you've installed an anaconda environment before or you've forgotten what you named it, type:
```
ls ~/.conda/envs
```
and the will all be listed there. If you don't see anything there, they you need to create an anaconda environment with:
```
conda create -n yourenvname python=3.7 anaconda
```
Once you've installed your conda environment, you need to activate it with:
```
source activate yourenvname
```
Now that you've activated your conda environment, you need to install a few modules:
```
conda install netcdf4 xarray numpy
```
And now you're ready to go! Before you can run the tests, though, you'll need to stage in the files
```
cd rte-rrtmgp/examples/rfmip-clear-sky
python stage_files.py
```

# Building RRTMGP
The following scripts will build rte-rrtmgp and the example rfmip drivers using PGI on the CPU and the GPU
## build_summit_cpu.sh
```
#!/bin/bash

RRTMGP_HOME=/gpfs/alpine/scratch/imn/stf006/rte-rrtmgp

source /sw/summit/lmod/7.7.10/rhel7.3_gnu4.8.5/lmod/lmod/init/bash
module purge
module load DefApps pgi cuda netcdf netcdf-fortran

unset RTE_KERNELS

cd $RRTMGP_HOME/build
rm -f Makefile.conf
export FC=mpif90
export FCFLAGS=-O1
make clean
make -j8

cd $RRTMGP_HOME/examples/rfmip-clear-sky
export NCHOME=$OLCF_NETCDF_ROOT
export NFHOME=$OLCF_NETCDF_FORTRAN_ROOT
export RRTMGP_DIR=$RRTMGP_HOME/build
rm -f rrtmgp_rfmip_sw rrtmgp_rfmip_lw *.o *.mod *.optrpt
make -j8
```

## build_summit_gpu.sh
```
#!/bin/bash

RRTMGP_HOME=/gpfs/alpine/scratch/imn/stf006/rte-rrtmgp

source /sw/summit/lmod/7.7.10/rhel7.3_gnu4.8.5/lmod/lmod/init/bash
module purge
module load DefApps pgi cuda netcdf netcdf-fortran

export RTE_KERNELS=openacc

cd $RRTMGP_HOME/build
rm -f Makefile.conf
export FC=mpif90
export FCFLAGS="-O0 -g -ta=nvidia,cc70,ptxinfo -Minfo=accel"
make clean
make -j8

cd $RRTMGP_HOME/examples/rfmip-clear-sky
export NCHOME=$OLCF_NETCDF_ROOT
export NFHOME=$OLCF_NETCDF_FORTRAN_ROOT
export RRTMGP_DIR=$RRTMGP_HOME/build
make clean
make -j8
```

# Running RFMIP Tests

On Summit, it's is strongly discouraged to run things directly on the login nodes because this is a shared resource people are using to compile and process their codes and data. If you're on the login node, everything you do will run on the login node, and `jsrun` will not run correctly. If you're in an interactive job, everything you do runs on the batch node you've been placed on unless you run it inside `jsrun`. Therefore, we need to run the rfmip executables inside `jsrun`.

The following script will setup the environment, run the model, and compare against baseline. You should change `RRTMGP_HOME`, `RRTMGP_RUN`, and `CONDA_ENV` to match your environment.

## run_and_verify_pgi.sh
```
#!/bin/bash
#BSUB -P stf006
#BSUB -J rte-rrtmgp
#BSUB -eo rte-rrtmgp.%J
#BSUB -W 10
#BSUB -nnodes 1

RRTMGP_HOME=/gpfs/alpine/scratch/imn/stf006/rte-rrtmgp
#The "RUN" directory must be somewhere in /gpfs, or this will fail. jsrun cannot see anything but gpfs
RRTMGP_RUN=/gpfs/alpine/scratch/imn/stf006/rrtmgp-run
CONDA_ENV=netcdf

source /sw/summit/lmod/7.7.10/rhel7.3_gnu4.8.5/lmod/lmod/init/bash
module purge
module load DefApps pgi cuda netcdf netcdf-fortran

module load python/3.7.0-anaconda3-5.3.0
source activate $CONDA_ENV

mkdir -p $RRTMGP_RUN
cd $RRTMGP_RUN
rm *.nc
cp $RRTMGP_HOME/examples/rfmip-clear-sky/rrtmgp_rfmip_lw .
cp $RRTMGP_HOME/examples/rfmip-clear-sky/rrtmgp_rfmip_sw .
cp $RRTMGP_HOME/examples/rfmip-clear-sky/*.nc .
cp $RRTMGP_HOME/rrtmgp/data/*.nc .
cp $RRTMGP_HOME/rrtmgp/data/*.nc .
cp $RRTMGP_HOME/examples/rfmip-clear-sky/compare-to-reference.py .
ln -sf $RRTMGP_HOME/examples/rfmip-clear-sky/reference .

jsrun -n 1 -c 1 -a 1 -g 1 ./rrtmgp_rfmip_lw 1800 ./multiple_input4MIPs_radiation_RFMIP_UColorado-RFMIP-1-2_none.nc ./rrtmgp-data-lw-g256-2018-12-04.nc
jsrun -n 1 -c 1 -a 1 -g 1 ./rrtmgp_rfmip_sw 1800 ./multiple_input4MIPs_radiation_RFMIP_UColorado-RFMIP-1-2_none.nc ./rrtmgp-data-sw-g224-2018-12-04.nc

python compare-to-reference.py
```

## Dealing with the batch system
You can either setup an interactive job with:
```
bsub -W 120 -nnodes 1 -P projid -Is bash
# -W is the walltime in minutes, (2 hours max for 1-node jobs)
# replace projid with the project you're running under (e.g., cli115, atm111, etc.)
### Wait for the job to start
./run_and_verify_pgi.sh
```
Or you can submit each test as a separate job with
```
bsub run_and_verify_pgi.sh
```
