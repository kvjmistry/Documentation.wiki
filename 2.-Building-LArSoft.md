I have created a script to do this for you!
Just run the script by in the folder you want to build:  
`source build_larsoft.sh <code> <version> <qualifier>`  
Where `<code>` is either uboonecode, sbndcode, lariatsoft.  
`<version>` is something like v06_26_01_13  
`<qualifier>` is something like e10  

The code will create a setup script in the directory too, so whenever you log back in, just do `source setup*` to set up your environment. 

[Find the code here](https://github.com/kvjmistry/BashScripts/blob/master/Setup_Scripts/build_larsoft.sh)

There is also some hardcoded stuff in there at the moment. So the commented out stuff you can uncomment if you want to install something like larsim. Just follow the [instructions here](https://github.com/kvjmistry/Documentation/wiki/LArSoft-Troubleshooting) about what versions to input at the top. (Its the never get a larsoft dependency problem section). 