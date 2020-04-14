# Summit 4/14/2020
## Environment:
## Trilinos:
## Tusas:
## Running:
# Summitdev

## ORNL help:
[https://www.olcf.ornl.gov/support/](https://www.olcf.ornl.gov/support/)

[https://www.olcf.ornl.gov/for-users/system-user-guides/summitdev-quickstart-guide/](https://www.olcf.ornl.gov/for-users/system-user-guides/summitdev-quickstart-guide/)

## Hacks:
Right now there is an issue linking with `clapack.h`; the offending lines are commented out in `error_estimator.cpp`.
Note that in master code one can specify `-DTUSAS_CXX_FLAGS="-DTUSAS_NO_LAPACK"`.

## Need to login to home first, PASSCODE is 6 digit PIN + RSA token:
<pre>$ ssh home.ccs.ornl.gov
$ ssh summitdev</pre>

## Interative batch job:
<pre>$ bsub -W 1:00 -nnodes 1 -P CSC249ADSE10 -Is /bin/bash</pre>

## Some environment hacks:
<pre>$ alias ls='ls --color';alias ll='ls -laF';export PROJECTID=csc249;alias grep='grep --color'</pre>
Project space is: `/lustre/atlas/proj-shared/$PROJECTID`

# GCC

## Modules
<pre> $ module swap xl gcc;module load boost/1.66.0;module load cmake;module load netlib-lapack;module load netcdf;module load hdf5</pre>
<pre> $ module swap xl gcc/7.1.1-20170802;module load boost/1.66.0;module load cmake;module load netlib-lapack;module load netcdf;module load hdf5</pre>

## CMake

<pre>$ cmake -DTRILINOS_DIR:string=/lustre/atlas/proj-shared/csc249/cnewman/summitdev/trilinos-12.6.4-Source/GCC_6_3_1_OMP_OPT/ -DTUSAS_CXX_FLAGS="-DTUSAS_COLOR_CPU -DTUSAS_NO_LAPACK" ../../</pre>

## Run in an interactive node with the following script:
<pre>#!/bin/bash
jsrun -n 1 rm -rf results.e
jsrun -n 1 rm -rf decomp
jsrun -n 1 rm -rf decompscript
jsrun -n 1 rm -rf nem_spread.inp
jsrun -n $1 ../../build/tusas --input-file=tusas.xml --writedecomp
jsrun -n 1 bash decompscript
jsrun -n $1 ../../build/tusas --input-file=tusas.xml --skipdecomp </pre>

# xl
Maybe we need to use xlc_r instead of xlc?

## Modules
<pre> $ module load boost;module load cmake;module load netlib-lapack;module load netcdf;module load hdf5</pre>

## CMake
<pre> cmake -DTRILINOS_DIR:string=/lustre/atlas/proj-shared/csc249/cnewman/summitdev/trilinos-12.6.4-Source/IBM/ -DTUSAS_CXX_FLAGS="-DTUSAS_NO_LAPACK" -DCMAKE_C_FLAGS="-qxlcompatmacros" -DCMAKE_CXX_FLAGS="-qxlcompatmacros" ../../</pre>