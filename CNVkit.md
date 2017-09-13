*09/13/2017*

I started playing with CNVKit, but I'm not terribly hopeful of it, because it didn't look very well suited to run analysis other than cancer. It does have an option for germline analysis, but it says it's not very accurate.

In any case, I had to jump through a few hoops to get it working. First, to create the access file, I had to clone the latest repository because the code imported in the module was breaking. There's a closed issue saying the bug was fixed, so it worked alright. After cloning the repo, it's just:

```
 ./cnvkit.py access /fdb/igenomes/Homo_sapiens/NCBI/GRCh38/Sequence/WholeGenomeFasta/genome.fa -s 5000 -o access-5kb.hg38.bed
```

Then, I used the .bed I changed using crossmap and added the chr prefix (see [[Excavator|excavator]]), and had to copy the whole reference file to the local directory, as I couldn't figure out how to tell it not to rebuild the fasta index without going into the code. Then, it's just a matter of running:

```
cnvkit.py batch project2/final/CCGO_800818/CCGO_800818-ready.bam -n -t capture_targets_GRCh38_chrAdded.bed -f genome.fa --access access-5kb.hg38.bed --output-reference my_flat_reference.cnn -d example2/
```


## TODO:
* Run more subjects to get values for a denovo analysis