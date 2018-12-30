This page will be home to various problems I have seen in LArSoft and their potential solutions.

I also have a small troubleshooting section in the grid page of this wiki. 

# General LArSoft Debugging
**If a file on pnfs is taking a very long time to open (on the order of minutes)**  
Check that files are staged on disk, tape or both  
`cat <file directory>/".(get)(<filename.root>)(locality)"`  
`ONLINE` means it's on disk  
`NEARLINE` means it's on tape  
`ONLINE and NEARLINE` means it's on both.  

**Using gdb to debug**  
execute:  
`gdb lar`  
then:  
`run -c example.fcl`

**Sumdata problem**
```
%MSG-s ArtException:  RootOutput:out@EndJob 24-Aug-2018 06:10:22 CDT  BeforeEvents
cet::exception caught in art
---- ProductCannotBeAggregated BEGIN
  Products of type "sumdata::RunData" cannot be aggregated.
  Please contact artists@fnal.gov.
  cet::exception caught in EventProcessor and rethrown
---- ProductCannotBeAggregated END
%MSG
Art has completed and will exit with status 65.
```

The easiest fix to this is is to add:  
```  
source:
{
  module_type: RootInput
  inputCommands: [ "keep *", "drop sumdata::RunData_*_*_*" ]
}
```  
To you fhicl file. There is an alternative workaround [being discussed here.](https://cdcvs.fnal.gov/redmine/issues/18943) 


# CMake Errors  
Don't ever put an underscore in the file directory name of module otherwise will break the CMake build. 

# Never get a larsoft dependency problem again!
When builing a version of uboonecode, first go to [this website](http://scisoft.fnal.gov/scisoft/bundles/uboone/) and select version of uboonecode->manifest->eXX:prof file. 

You then want to search for the larsoft version and setup that version, and then if you want to setup a package such as larcore/larevt you want to do `mrb g -t larevt v06_` where you select the version from that webpage. This method overwrites the usual mrb g -t LARSOFT_SUITE_v.... method which doesnt really work. 

# Tmux and Mrb  
I am now finding 30/12/18 that the commands `mrbsetenv` and `mrblp` are not working. My current workaround is to use these commands as a replacement:  
`mrbslp`: `source /cvmfs/larsoft.opensciencegrid.org/products/mrb/v2_00_01/bin/setup_local_products`  
`mrbsetev`:  `source /cvmfs/larsoft.opensciencegrid.org/products/mrb/v2_00_01/bin/mrbSetEnv`

