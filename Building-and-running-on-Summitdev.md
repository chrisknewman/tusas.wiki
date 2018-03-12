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

## CMake - need edits

<pre>$ cmake -DTRILINOS_DIR:string=/ccs/home/cnewman/src/trilinos-12.6.4-Source/GCC_6_3_1_OPT/ ..</pre>

For now comment out lines 78 - 80 of CMakeLists.txt (need to make this more portable):
<pre>
#INCLUDE_DIRECTORIES( ${Trilinos_INCLUDE_DIRS} )

#TARGET_LINK_LIBRARIES( tusas ${Trilinos_LIBRARIES} ${Trilinos_TPL_LIBRARIES} )
</pre>
and run
<pre>
$cmake -DTRILINOS_DIR:string=/opt/cray/trilinos/12.8.1.0/GNU/4.9/x86_64/ -DTUSAS_CXX_FLAGS='-DTUSAS_HAVE_ACML' .
</pre>