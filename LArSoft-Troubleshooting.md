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