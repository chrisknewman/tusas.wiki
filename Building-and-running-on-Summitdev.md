## ORNL help:
[https://www.olcf.ornl.gov/support/](https://www.olcf.ornl.gov/support/)

## Need to login to home first:
<pre>$ ssh home.ccs.ornl.gov
$ ssh summitdev</pre>


## Modules
<pre> $ module swap PrgEnv-pgi PrgEnv-gnu;module load cray-trilinos/12.8.1.0;module load acml;module load boost;module load cmake3;module load cray-tpsl;module load cray-netcdf</pre>

## CMake
For now comment out lines 78 - 80 of CMakeLists.txt (need to make this more portable):
<pre>
#INCLUDE_DIRECTORIES( ${Trilinos_INCLUDE_DIRS} )

#TARGET_LINK_LIBRARIES( tusas ${Trilinos_LIBRARIES} ${Trilinos_TPL_LIBRARIES} )
</pre>
and run
<pre>
$cmake -DTRILINOS_DIR:string=/opt/cray/trilinos/12.8.1.0/GNU/4.9/x86_64/ -DTUSAS_CXX_FLAGS='-DTUSAS_HAVE_ACML' .
</pre>