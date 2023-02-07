# Running GREML

https://yanglab.westlake.edu.cn/software/gcta/#GREML

## Make GRM

Make a new directory for the GCTA analysis for the basic `--reml` analysis.

```
nano makegrm.sh
```

```
#!/bin/bash
#SBATCH -J makegrm-mh
#SBATCH -A XX
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=10
#SBATCH --partition=XX
#SBATCH --time=0-48:00:00
#SBATCH --qos=XX
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mhennige@vols.utk.edu

/lustre/isaac/proj/XX/mhennige/bin/gcta-1.94.1-linux-kernel-3-x86_64/gcta-1.94.1 --make-grm \
--autosome-num 29 \
--maf 0.05 \
--bfile cmf_vcfs \
--out cmf_vcfs \
--thread-num 10
```

## Making the pheno file for `--reml`

For my pheno file, I referenced how the family and sample ID columns were formatted from my .fam file and applied those to my phenotypes. My phenotypes are ASVs are their counts per animal. The pheno file was saved a a .txt file and I used `scp` to put it on the server.

## Running `--reml`

Since I have multiple phenotypes, I made a file that contains the number of phenotypes that I have for this.

```
seq 1 99 >> epi_counts.txt
```

```
nano rungreml_mpheno.sh
```

```

```