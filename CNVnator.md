*09/12/2017*

Started playing with CNVnator today. The first thing I noticed is that it's not set up to work with hg38. I'll keep working on hg18, but we'll need to convert it later. Actually, this might not matter, as we might be able to not specify the genome option and get the positional information from the BAM headers.

Running it looks quite easy:

```bash
module load cnvnator
cnvnator -root out.root -tree project2/final/CCGO_800818/CCGO_800818-ready.bam
```

It takes only one thread, but 7Gb of memory. So, we can easy swarm it later.

