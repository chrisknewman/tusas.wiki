## ORNL help:
[https://www.olcf.ornl.gov/support/](https://www.olcf.ornl.gov/support/)

## Right now, 6-28-17, the trilinos module is built with mpixlC, mpixlc and xlf90; and has an empty bin directory (ie no seacas binaries).  Path forward is probably to build a local trilinos with gcc?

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