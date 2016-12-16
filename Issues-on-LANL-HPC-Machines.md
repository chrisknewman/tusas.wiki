There is a major issue on LANL HPC machines in that there is no working CLapack installed. CLapack is required for the error estimator and gradient recovery capabilities in Tusas. Currently a fix on pinto requires two steps: 

1. Configure Trilinos with the ACML enabled attachment:do-configure script.

2. Configure Tusas as follows:
<pre>
$ cmake -DTRILINOS_DIR=/lustre/scratch2/yellow/cnewman/trilinos-12.6.4-Source/GCC_5_3_0_MPI_OMP_OPT/ -DTUSAS_CXX_FLAGS="-DTUSAS_HAVE_ACML" .
</pre>

Most tests fail on the head node as there is no access to mpi. Most tests fail on an interactive node as serial runs are not permitted. The best bet to see what kind of testing coverage is run on an interactive node as:
<pre>
$ ctest -R Par
</pre>to run only parallel tests. At this time, *PhaseHeatQuadPar* diffs significantly. This is being investigated.

For help with this and issues on other platforms contact cnewman@lanl.gov.