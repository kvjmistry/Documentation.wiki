This tutorial will show you how to rename a filelist for xrootd streaming. 

The objective is to replace `/pnfs/` in the file name by <br /> `xroot://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/`

We can do this by running the command in the terminal: <br /> `sed -i 's#/pnfs/#xroot://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/#' /path/to/file/<file name>`

Or to replace the entire folder: <br /> `sed -i 's#/pnfs/#xroot://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/#' /path/to/folder/<foldername>/*`

In order to run over these files, you will need to generate a certificate by the commands:

// Generate Kerberos ticket <br /> `kdestroy -A; /usr/bin/kinit -Af -l 24h <username>@FNAL.GOV` 

// Generate the certificate <br /> `kx509` 
 
// Create a "proxy" from the certificate <br /> `voms-proxy-init -noregen -voms fermilab:/fermilab/uboone/Role=Analysis;`

You can then run over the file list by:
`lar -c <fhiclfile>.fcl -S /path/to/file/list`
