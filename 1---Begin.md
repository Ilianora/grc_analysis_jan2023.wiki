First, we're going to `scp` our files to the server. From within the directory containing my VCF files, I then put the following command.

```
scp *.vcf.gz 'pathyouwantthemtogo'
```

Then, I'm going to check that all the files uploaded on the server. I know there should be 41.

```
ls -1 | wc -l
```

Looks good.
