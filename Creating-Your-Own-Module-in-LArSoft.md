This tutorial will show you how to create your own module in larsoft.

The place to put your module is usually in a location such as `srcs/<experimentcode>/<experimentcode>/<yourmodulefolder>/`

You can create your module in this folder using the command:
 
`cetskelgen -v -e beginJob -e endJob analyzer ModuleName`

This will create a module skeleton with the begin job and end job functions (these are compulsory). You can give it other flags such as:
 
`cetskelgen -v -d srcs/mypkg/mypkg -e beginJob -e endJob analyzer namespace::ModuleName`

The full documentation for `cetskelgen` can be found [here](https://cdcvs.fnal.gov/redmine/projects/cetlib/wiki/Cetskelgen). 

Doing this and compiling won't do, you will need to create a CMakeLists.txt file in the same directory. For sbndcode an example of such a file can be found [here](https://github.com/kvjmistry/MolRadReco/blob/master/SBND_MolRadReco/CMakeLists.txt). In `lariatsoft` you may not need to do this if you choose not to add a module subdirectory. In uboonecode, there are a few differences too. It may be possible to just copy and paste the CMakeList.txt file and edit the file based on what the compiler throws at you. 

Sometimes it helps to rebuild LArSoft. i.e. mrb z in build directory and then re-run the build command. 

If it still doesn't work then get help from an expert!
