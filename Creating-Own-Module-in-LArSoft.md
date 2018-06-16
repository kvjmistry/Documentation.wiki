You can create your own module using: 
`cetskelgen -v -e beginJob -e endJob analyzer ModuleName`

This will create the module with the begin job and end job function. You can give it other flags such as:
 
`cetskelgen -v -d srcs/mypkg/mypkg -e beginJob -e endJob analyzer namespace::ModuleName`

Generate srcs/mypkg/mypkg/FancyAnalyzer_module.cc with entry points analyze(), beginJob() and endJob(), with their correct signatures.

You can't just add the module into the srcs directory as it may start to flag a package dependency problem so you need to create your own folder in srcs and then add a CMake.txt to the directory. Also add the module to the general CMake.txt so that it builds properly.

Other thing to consider is that if it still doesn't work then you have to check the packages loaded in the cmake file and the ones that the module uses. 

Sometimes it helps to rebuild LArSoft. i.e. mrb z in build directory and then re-run the build command. 

If it still doesn't work then get help from an expert!
