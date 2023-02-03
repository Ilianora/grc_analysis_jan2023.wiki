We're going to have to install PLINK first (from: https://www.cog-genomics.org/plink/). Their website contains documentation for each function on the sidebar.

I did this using a simple `wget` and copying the link address of the Linux version I wanted. I then unzipped the download using `unzip`.

## Make .bed, .bim, and .fam files

Within PLINK, this converts your merged VCF to binary plink files. We'll pull only SNPs from autosomal regions.

```
nano convert_to_plink.sh
```

```
#!/bin/bash
#SBATCH -J convert-mh
#SBATCH -A XX
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=2
#SBATCH --partition=XX
#SBATCH --time=0-48:00:00
#SBATCH --qos=XX
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mhennige@vols.utk.edu

path/to/plink --vcf merged_filtered.vcf.gz --cow --chr 1-29 --maf 0.05 --geno 0.9 --make-bed --out cmf_vcfs
```

Once this is complete, you will have all the log file, .bed, .bim, and .fam files.





