This page contains a place for useful commands in LArsoft.

**Building LArSoft**
The usual way to build for the first time larsoft is to run this command in the build directory: `mrb i -j8`. On subsequent builds run the command `Make install -j8` which will avoid running the CMake files and it will be a little quicker. 

The full set of commands needed ... Update

** Printing the path in a nice way **
`printenv PATH | tr : \\n`


**Cloning repositories such as larsim larreco etc**
`mrb g -t LARSOFT_SUITE_v06_79_00 larsim`