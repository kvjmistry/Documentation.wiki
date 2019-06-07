This page contains a place for useful commands in LArsoft.

# LArSoft and ROOT
**Building LArSoft**  
I have actually written a setup script which will build larsoft for either uboonecode,sbndcode, or lariatsoft. You can find the code [here](https://github.com/kvjmistry/BashScripts/blob/master/Setup_Scripts/build_larsoft.sh). This script will build larsoft after running the command `source build_larsoft.sh uboonecode v06_26_01_13 e10` and will then create a setup script which you can source everytime you log back in.  

**Cloning repositories such as larsim larreco etc**  
`mrb g -t LARSOFT_SUITE_v06_79_00 larsim`  
`mrb g -t UBOONE_SUITE_v08_00_0014 ubsomething`  

**Find a fhicl file or module**  
`find_fhicl.sh <fhicl file name name>`  

**cat contents of a fhicl file (not in current dir but in fcl path)**  
`fhicl-expand <fhicl file in question>`

**Looking at all the parameters in a fcl file**  
`fhicl-dump [-a] <the fcl file in question>`

**See what products have been setup**  
`ups active`

**See the dependency of products**  
`ups depend <productname>`

**Check availability of a product over ups**  
`ups list -aK+ <product_name>`

**Check that files are staged on disk, tape or both**  
`cat <file directory>/".(get)(<filename.root>)(locality)"`  
`ONLINE` means it's on disk   
`NEARLINE` means it's on tape  
`ONLINE and NEARLINE` means it's on both.  

**Clone larsim/larevt** 
`mrb g -t LARSOFT_SUITE_v06_79_00 larsim`   
NOTE: if this gives a package conflict problem, [see this link. ](https://github.com/kvjmistry/Documentation/wiki/LArSoft-Troubleshooting)

**Histogram Commands**   
In Begin Job:
* Legend  
`legend = tfs->make<TLegend>(0.55,0.65,0.76,0.82);`  
`legend->AddEntry(hLeftFVCosmic,"Left FV Cosmic","f");`  

In End Job:
* Set Fill Colour
`hist->SetFillColor(kTeal);` 

**Combine multiple ROOT files to one**  
`hadd output.root @infilelist.txt`    

**Access the name of a file the art analyser is using**  
`art::EDAnalyzer::respondToOpenInputFile`
[See this link for the documentation.](http://nusoft.fnal.gov/larsoft/doxsvn/html/classart_1_1EDAnalyzer.html#af6293da0a2ee0b505a1856078a717a72)
You can use like beginSubRun etc. 

# Unix
**Printing the path in a nice way**  
`printenv PATH | tr : \\n`

**Kill a process**  
`ps aux | grep <process name/username>`

`kill -9 <number of the service>`

**Send an email when process finished**  
`command; echo "Script has finished" | mail -s "Finished running  Version!" krishan.mistry@manchester.ac.uk;`  

**Searching for files**  
Look recursively in all file directories for target string  
` grep -ri <string>`  
 
**Look for file names in all sub file directories target string**  
` find . -name "*string*" -print` 

Some useful ttree comands   
```  
EventTree->Draw("TruthEnergyDeposit:TruthZPos","event==3","colz”); // Plots colz version of energy profile 
EventTree->Draw("TruthZPos","event==9","E7”); // plots shape of energy profile 
EventTree->Draw("TruthZPos", "event < 5”); // Energy Profile shape for said number of events // As above but applies a cut to the events
EventTree->Draw("TruthXPos", "event == 5");
```    

**Useful Commands for executing**  
```
A; B    # Run A and then B, regardless of success of A
A && B  # Run B if and only if A succeeded
A || B  # Run B if and only if A failed
A &     # Run A in background.
```
**Command to replace newlines with a space**  
`sed ':a;N;$!ba;s/\n/ /g' inlist.txt`  