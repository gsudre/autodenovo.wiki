*09/19/2017*

I'm now playing with the refinement steps to the GATK pipeline which take into consideration population and family priors. From that we can also infer denovo mutations. Following directions from https://gatkforums.broadinstitute.org/gatk/discussion/4723/genotype-refinement-workflow and https://software.broadinstitute.org/gatk/documentation/article.php?id=4727.

Note that I'll need to make small modifications to these commands (e.g. reference, file locations) after I run all pipeline on my own. But for now, let's use a few hacks to use the files Linus has produced, and also a few commands from Sijung's pipeline to produce a jointly called VCF file (instead of merging it...).

```
gatk_memory="50g"
ref_fa="/fdb/igenomes/Homo_sapiens/NCBI/build37.2/Sequence/WholeGenomeFasta/genome.fa"
GATK -m ${gatk_memory} GenotypeGVCFs -R ${ref_fa} -V ../../Linus/gVCFs/CCGO_800734_raw_variants.g.vcf -V ../../Linus/gVCFs/CCGO_800983_raw_variants.g.vcf -V ../../Linus/gVCFs/CCGO_800984_raw_variants.g.vcf -V ../../Linus/gVCFs/CCGO_800986_raw_variants.g.vcf -o joint.vcf
```

Now we actually start the refinement steps:

```
```