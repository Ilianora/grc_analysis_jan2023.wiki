Now that the files are uploaded onto the server, I am going to make a text file that contains all the sample names.

```
ls *.gz > mergevcfnames.txt
```
## Remove headers

Let's remove headers from our VCF files.

```
nano removeheaders.sh
```

```
#!/bin/bash
#SBATCH -J zipnoheader_mh
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH -A XX
#SBATCH --qos=XX
#SBATCH --partition=XX
#SBATCH -t 24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mhennige@vols.utk.edu

for i in $(find -L ./ -type f -name "*.vcf.gz" | while read F; do basename $F | rev | cut -c 8- | rev; done | sort | uniq)
do
echo $i
bcftools view ${i}.vcf.gz -O z --no-header -o noheader_${i}.vcf.gz
done
```

```
sbatch removeheaders.sh
```

## Count SNPs per file

To count SNPs per file, we're going to use `grep` piped with `wc`. You can write this into an sbatch file to concatenate all the snp numbers into a file.

```
xzgrep -v '#' 1091.vcf.gz | wc -l
```

Example output for 1091: 59204179

I also checked that after I removed headers, that I had not lost any data.

## Index VCF files

Let's create a script to index all the files (gives them a .csi ending). You have to index the files before you perform a merge. We'll use 'bcftools' to manipulate our VCF files.

```
nano indexvcf.sh
```

```
#!/bin/bash
#SBATCH -J indexvcfs
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH -A XX
#SBATCH --qos=XX
#SBATCH --partition=XX
#SBATCH -t 24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mhennige@vols.utk.edu

module load bcftools/1.14

for v in noheader*
do
bcftools index ${v}
done
```

```
sbatch indexvcf.sh
```

This did not take very long to run at all. Once you index the files, you will have zip them in a different format to meet the expectations for `bcftools merge`. To do this, I ran the following:

```

```

## Merge VCFs

Now that we have our indexed files, let's merge our VCFs.

```
nano mergevcf.sh
```

```
#!/bin/bash
#SBATCH -J mergevcfs
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH -A XX
#SBATCH --qos=XX
#SBATCH --partition=XX
#SBATCH -t 24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mhennige@vols.utk.edu

module load bcftools/1.14

bcftools merge -l mergevcfnames.txt -o merged_vcfs.vcf.gz --threads 2
```

```
sbatch mergevcf.sh
```