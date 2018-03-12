## ORNL help:
[https://www.olcf.ornl.gov/support/](https://www.olcf.ornl.gov/support/)

## Hacks:
Right now there is an issue linking with <pre>clapack.h</pre>; the offending lines are commented out in <pre>error_estimator.cpp</pre>.

## Need to login to home first, PASSCODE is 6 digit PIN + RSA token:
<pre>$ ssh home.ccs.ornl.gov
$ ssh summitdev</pre>

## Interative batch job:
<pre>$ bsub -W 1:00 -nnodes 1 -P CSC249ADSE10 -Is /bin/bash</pre>


## Modules
<pre> $ module swap xl gcc;module load boost;module load cmake;module load netlib-lapack;module load netcdf;module load hdf5</pre>

## CMake

<pre>$ cmake -DTRILINOS_DIR:string=/ccs/home/cnewman/src/trilinos-12.6.4-Source/GCC_6_3_1_OPT/ ..</pre>

## Run in an interactive node with the following script:
<pre>#!/bin/bash
jsrun -n 1 rm -rf results.e
jsrun -n 1 rm -rf decomp
jsrun -n 1 rm -rf decompscript
jsrun -n 1 rm -rf nem_spread.inp
jsrun -n $1 ../../build/tusas --input-file=tusas.xml --writedecomp
jsrun -n 1 bash decompscript
jsrun -n $1 ../../build/tusas --input-file=tusas.xml --skipdecomp </pre>