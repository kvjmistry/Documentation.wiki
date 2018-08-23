This page will be home to various problems I have seen in LArSoft and their potential solutions.

I also have a small troubleshooting section in the grid page of this wiki. 

**If a file is taking a very long time to open (on the order of minutes)**  
Check that files are staged on disk, tape or both  
`cat <file directory>/".(get)(<filename.root>)(locality)"`  
`ONLINE` means it's on disk  
`NEARLINE` means it's on tape  
`ONLINE and NEARLINE` means it's on both.  

# CMake Errors  
Don't ever put an underscore in the file directory name of module otherwise will break the CMake build. 

# Never get a larsoft dependency problem again!
When builing a version of uboonecode, first go to [this website](http://scisoft.fnal.gov/scisoft/bundles/uboone/) and select version of uboonecode->manifest->eXX:prof file. 

You then want to search for the larsoft version and setup that version, and then if you want to setup a package such as larcore/larevt you want to do `mrb g -t larevt v06_` where you select the version from that webpage. This method overwrites the usual mrb g -t LARSOFT_SUITE_v.... method which doesnt really work. 