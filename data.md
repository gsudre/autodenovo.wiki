*09/13/2017*

I didn't want to wait for bcbio to finish running to get the final files aligned to hg38. So, I just created symlinks in fake_trios/bam for the work/ files. Need to update them later!

```
while read s; do ln -s /data/NCR_SBRB/fake_trios/gatk_unique_and_population/work/align/${s}/${s}-sort.bam ${s}-sort.bam; done < ../sample_ids.txt
```