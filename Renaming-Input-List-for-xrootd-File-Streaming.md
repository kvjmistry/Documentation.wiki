This tutorial will show you how to rename a filelist for xrootd streaming. 

The objective is to replace `/pnfs/` in the file name by

 `xroot://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/`

We can do this by running the command:

`sed -i 's#/pnfs/#xroot://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/#' <file name>`

Or to replace the entire folder:

`sed -i 's#/pnfs/#xroot://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/#' <foldername>/*`

In order to run over these files, you will need to generate a certificate by the commands:
`kdestroy -A; /usr/bin/kinit -Af -l 24h <username>@FNAL.GOV` // generate Kerberos ticket

`kx509` // Generate the certificate

`voms-proxy-init -noregen -voms fermilab:/fermilab/uboone/Role=Analysis;` // create a "proxy" from the certificate

You can then run over the file list by:
`lar -c <fhiclfile>.fcl -S /path/to/file/list`
