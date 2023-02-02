We're going to have to install PLINK first (from: https://www.cog-genomics.org/plink/). Their website contains documentation for each function on the sidebar.

I did this using a simple `wget` and copying the link address of the Linux version I wanted. I then unzipped the download using `unzip`.

## Make .bed, .bim, and .fam files

Within PLINK, this converts your merged VCF to binary plink files. We'll pull only SNPs from autosomal regions.

```
nano bedplink.sh
```

```

```






