*09/12/2017*

Here are my experiences with EXCAVATORtool. First, it's not in BW, so I had to install it by hand. then, we need the requirements to run it:

```bash
module load R
module load samtools
```

Now, unfortunately this one needs hg19... in fact I don't even know where I'd add hg38 to it. I'll contact the author about how to generate the uniqueome file for hg38, as this would be the only tool that would run with hg19, and I don't want to realign all BAMS for that.

Nevermind, looking at the discussion section I should be using EXCAVATOR2tool instead... https://sourceforge.net/projects/excavator2tool/

I still needed to get a .bed file for our kit (SeqCap EZ Exome + UTR lib, so I got it from here: http://sequencing.roche.com/products/nimblegen-seqcap-target-enrichment/seqcap-ez-system/seqcap-ez-exome-v3.html

the issue there is the file is on hg19, and again, I don't want to realign everything. So, let's convert it to hg38.

```bash
module load crossmap
crossmap bed ../crossmap_chains/hg19ToGRCh37.over.chain.gz SeqCapEZ_Exome_v3.0_Design_Annotation_files/SeqCap_EZ_Exome_v3_hg19_capture_targets.bed capture_targets_GRCh37.bed
crossmap bed ../crossmap_chains/GRCh37_to_GRCh38.chain.gz capture_targets_GRCh37.bed capture_targets_GRCh38.bed
```

And had to download the GRCh38 fasta file from 1000genomes:

```
wget http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/GRCh38_reference_genome/GRCh38_full_analysis_set_plus_decoy_hla.fa
```

