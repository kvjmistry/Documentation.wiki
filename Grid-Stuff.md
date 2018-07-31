Most of this info has been taken from the on the [Tutorial for Analyzers and using the Grid](https://redmine.fnal.gov/redmine/projects/uboonecode/wiki/Tutorial_for_Analyzers_and_Using_the_Gird) uboone Redmine wiki.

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
