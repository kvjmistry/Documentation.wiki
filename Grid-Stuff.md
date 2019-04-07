Most of this info has been taken from the on the [Tutorial for Analyzers and using the Grid](https://redmine.fnal.gov/redmine/projects/uboonecode/wiki/Tutorial_for_Analyzers_and_Using_the_Gird) uboone Redmine wiki.

# SAMWEB
[SAM uBooNE Link](https://cdcvs.fnal.gov/redmine/projects/uboonecode/wiki/Sam)  

Useful SAM commands
```  
samweb list-files "defname: <query>"  
samweb count-files "defname: <query>"  
samweb prestage-dataset --defname="<your_dataset_name_here>" --parallel=<Num of parallel processes to run>
```

You can see a summary of how many files and events make up a data set by running:  
`samweb list-files --summary defname:prod_extbnb_swizzle_inclusive_tutorial`

Locate a file on pnfs:  
`samweb locate-file <filename>`  

Get a summary of the SAM project created:  
`samweb project-summary <SAM project name>`  

List the available sam dimensions that can be queried:  
`samweb list-files --help-dimensions`


See what parameters make up a definintion by:  
`samweb describe-definition prod_extbnb_swizzle_inclusive_tutorial`  

# XML 

Get a summary of the definition
`samweb list-files --summary defname:prod_blah_blah_blah`

Note: you might need to add after this the command `with availability physical` to see if the files are actually stored somewhere and are not just there for bookkeeping.

```
File count:    33
Total size:    7006376102
Event count:    165
```
This data set contains 165 events spread over 33 files. 

In our xml file we can then tune some parameters based on this:

`<numjobs>` The number of jobs sent to the grid nodes.

`<maxfilesperjob>` Tells SAM how many files to copy over per job. 

We should tune our jobs such that the `File count` as above is equal to `<numjobs>*<maxfilesperjob>` if we want to process the entire dataset.

If `<maxfilesperjob>` is not specified, then SAM will try and evenly distribute tthe files across num jobs. 

`<numevents>` is the maximum number of events to process in a given job. 

**jobsub specifiers**  
`<memory>500</memory>`  // in MB  
`<disk>500MB</disk>`  
`<jobsub>--expected-lifetime=short</jobsub>` // short = 3h  

**Makeup specifier to project.py**  
You may find that sometimes you estimate the memory of a job wrong and say 13/2000 jobs get held due to runtime or memory etc. When these jobs get held, remove them from the nodes using `jobsub_rm --jobid=jobid` and when the other jobs have finished you can then edit the xml file with the new job parameters such as giving more memory and then run `project.py --xml file.xml --stage yourstage --makeup`. This will then launch a job of the failed and unprocessed files in your definition. Make sure you change the number of jobs to match the number of files in the failed list, so 13 in this case. Otherwise you willl lauch 2k jobs to run over 13 files!    

# Making a Tarball
`make_tar_<experiment>.sh -d <dir OF LOCAL PRODUCTS to make tar of> <name_of_tar>.tar`

Notes on getting it to work?
* Add the edited fcl file to the Larsoft srcs dir and then build it to Larsoft.
* Make sure .tar file is not made in /uboone/app area or you will get into trouble! Place in the resilient if on uboone or on persistent else. 
* In xml file in larsoft category <local>/pnfs/…. .tar<\local>
* Command lar not found error… due to a version of larsoft specified being depreciated. See what larsoft versions are available...

# Project.py
```
project.py --xml <xmlfile.xml>--stage gen --makeup // submits a with the files that fails 

jobsub_q --user=kmistry //check job submission

jobsub_fetchlog -J 6855614.0@fifebatch2.fnal.gov  //look for why job failed if no info

jobsub_rm --jobid=3192684.1@jobsub01.fnal.gov // remove a job which has held 

```
**Sending a file that needs to be read in to the grid**  
Add this to the jobsub catagory:   
`<jobsub> -f <pathtofileonpnfs>/filename.txt --expected-lifetime=short</jobsub>`  
in the fhicl where it is read in, just put the file name as input. The --expected lifetime is just showing how you can additionally add more inputs to the jobsub catagory.

# Useful Commands
* Combine a .root file list to one file
`hadd outputname.root @file.list`
* Destroy a proxy if initialized too many times
`voms-proxy-destroy`

# Troubleshooting
* If using uboonecode, make sure the most recent version of larbatch is setup. You should add the setup larbatch command to your setup larsoft script. 

*  `XrdClientMessage::ReadRaw: Failed to read header (8 bytes)` errors usually indicate that the worker node is having trouble reading an input file. It retries a certain number of times and then gives up.

* The service desk has said to try putting this into the project.py file:  
`export XRD_CONNECTIONRETRY=32`  
`export XRD_REDIRECTLIMIT=255`  
`export XRD_REQUESTTIMEOUT=3600`    

These can be implemented in the xml file by putting in the jobsub field:  
`-e XRD_CONNECTIONRETRY=32`

* Exit status 137 on the Grid:  
HERB: The exit status of 137=128+9 indicates that your job was killed (kill -9), presumably by the batch system. This likely means that your job exceeded some resource you specified (time/memory/disk). The most likely culprit is memory if you know that your job didn't run for a long time. Try requesting more memory.


