# Directories, etc. 

Set the environment variable `RRTMGP_DIR` to point to your local installation, i.e. 

`export RRTMGP_DIR=$SCRATCH/rte-rrtmgp/build
`

# Building the code
## Modules, compilers etc. 
Set the Fortran compiler with
`export FC=ftn
`

export FCFLAGS=-g -Minfo -Mbounds -Mchkptr -Mstandard -Kieee -Mchkstk -Mallocatable=03

