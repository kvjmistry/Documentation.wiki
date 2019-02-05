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

# Kirby's Tip for file streaming  

Use this method instead of using `<jobsub> -f` to send a file to a grid node

If the file is located in SAM, then you can get the xrootd url with this command:  
```samweb get-file-access-url prodgenie_bnb_nu_cosmic_uboone_0_20170426T174816_gen2_3ad9d822-2eeb-4f6f-8486-ab45b0bf5953_20180102T154933_reco1_20180102T161801_reco2.root --schema=root```  

But if you just have the directory in dCache and the file isn't already in SAM, then you can "translate" it by hand. For example, this directory:  
```/pnfs/uboone/mc/uboone/reconstructed/prod_v06_26_06/prodgenie_bnb_nu_cosmic_uboone_reco/reco```

becomes 
 
```root://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/uboone/mc/uboone/reconstructed/prod_v06_26_06/prodgenie_bnb_nu_cosmic_uboone_reco/reco```  

You still need to put the filename onto the line in the <inputlist> text file, but that should have things streamed over xrootd if I understand correctly.