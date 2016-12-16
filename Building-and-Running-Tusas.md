h1. Building and Running Tusas with CMake

h2. Building Tusas

Here, we are inside the @trunk@ directory. As you enter the CMake command to build the tusas executable, the path to your Trilinos download must be provided as TRILINOS_DIR, shown below. 
<pre>$ cmake -DTRILINOS_DIR:string=/Users/cnewman/src/trilinos-11.12.1-Source/GCC_4_9_2_MPI_OMP_OPT/ .
$ make</pre>
If any mistakes are made with this CMake command, make sure to delete @CMakeCache.txt@, @CMakeFiles@, @Makefile@, and @cmake_install.cmake@, to be sure that the corrected commands may go through properly.

h2. Running Tusas

<pre>$ ~/work/tusas/trunk
$ ./tusas.x --input-file=tusas.xml</pre>

h2. Input files

1. An example xml input file is @tusas/trunk/tusas.xml@. Options and default values can be found in the file @tusas/trunk/input/include/ParamNames.h@.
2. The xml file points to a meshfile (in exodusII format). There are example meshfiles in @tusas/trunk/meshes@. Meshfiles can be produced with: http://cubit.sandia.gov Contact *cnewman at lanl.gov* for a copy of cubit.

h2. Output files

There are three (optionally four) output files produced by Tusas.

1. @results.e@ is an ExodusII (binary) file that contains the solution on the mesh.  It can be viewed easily with Paraview: http://www.paraview.org
Two useful tools can be found in the @$(TRILINOS_DIR)/bin@ directory. @exodiff@ can be used to difference two ExodusII files. @exotxt@ can be used to dump the contents of an ExodusII file in text to the terminal or a file.
2. @time.dat@ is an ASCI file that provides solver timing diagnostics.
3. @jfnk.dat@ is an ASCI file that provides solver performance diagnostics.
4. Some test cases produce an ASCI file @vtip.dat@ that contains dendrite tip velocity and position along the x-axis as a function of time.

h1. Testing Tusas

We utilize CTest, a testing tool that is distributed with CMake. All tests are created and run from within @Test@, which is a subdirectory of @trunk@. 

h2. Running Tests

From within the @Test@ directory, you can run the testing suite as follows

<pre>
$ ctest
</pre>

Additionally, you may use these features of @ctest@ to specify certain conditions you may want.
# <pre>
$ ctest --rerun-failed
</pre>
This will show the results of only the tests that failed in the last execution of @ctest@
# <pre>
$ ctest -R MyTest
</pre>This will show the results of only the tests that contain the phrase "MyTest" in their title.
# <pre>
$ ctest --help </pre> For more @ctest@ information.

h2. [[Issues on LANL HPC Machines]]