This page contains a place for useful commands in LArsoft.

# LArSoft and ROOT
**Building LArSoft**  
The usual way to build for the first time larsoft is to run this command in the build directory: `mrb i -j8`. On subsequent builds run the command `Make install -j8` which will avoid running the CMake files and it will be a little quicker. 

The full set of commands needed ... Update

**Cloning repositories such as larsim larreco etc**  
`mrb g -t LARSOFT_SUITE_v06_79_00 larsim`

**Looking at all the parameters in a fcl file**  
`fhicl-dump [-a] <the fcl file in question>`

**See what products have been setup**  
`ups active`

**Check availability of a product over ups**  
`ups list -aK+ <product_name>`

**Histogram Commands**   
In Begin Job:
* Legend  
`legend = tfs->make<TLegend>(0.55,0.65,0.76,0.82);`  
`legend->AddEntry(hLeftFVCosmic,"Left FV Cosmic","f");`  

In End Job:
* Set Fill Colour
`hist->SetFillColor(kTeal);` 

# Unix
**Printing the path in a nice way**  
`printenv PATH | tr : \\n`

**Kill a process**  
`ps aux | grep <process name/username>`

`kill -9 <number of the service>`
