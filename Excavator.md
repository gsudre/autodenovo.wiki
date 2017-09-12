*09/12/2017*

Here are my experiences with EXCAVATORtool. First, it's not in BW, so I had to install it by hand. then, we need the requirements to run it:

```bash
module load R
module load samtools
```

Now, unfortunately this one needs hg19... in fact I don't even know where I'd add hg38 to it. I'll contact the author about how to generate the uniqueome file for hg38, as this would be the only tool that would run with hg19, and I don't want to realign all BAMS for that.