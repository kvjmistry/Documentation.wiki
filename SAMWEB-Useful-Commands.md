The page is a place for useful stuff relating to SAM.

[SAM uBooNE Link](https://cdcvs.fnal.gov/redmine/projects/uboonecode/wiki/Sam)  

Useful SAM commands
```  
samweb list-files "defname: <query>"  
samweb count-files "defname: <query>"  
samweb prestage-dataset --defname="<your_dataset_name_here>"  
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

