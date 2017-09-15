*09/08/2017*

I'm currently struggling with a few things here:

* The IDs for participants' SNP chip data does not correspond to their IDs in the WES data. I need to wait for my co-worker get back next Monday to get the maping from him.
* Participants were genotyped in two different arrays, so I need to come up with different processing depending on the array in which samples were run. 
* Need to find Chr and position for all SNPs in each array. I might need to re-export the project final report files using BeadStudio.

Bullet 2  is not necessarily an issue, as the data I'l, be finally using won't be this. I'm currently using a standby just to test the scripts. So, hopefully I won't have this issue with the actual data.

But in the spirit that I'm just trying to get this to work, I don't care about the participant identity. I did find files in the Illumina website to give me population frequency for B allele (PFB), so I don't have to calculate it in my own data. <https://support.illumina.com/array/downloads.html> and <ftp://webdata:webdata@ussd-ftp.illumina.com/Downloads/ProductFiles/HumanExome/ProductSupportFiles/HumanExome-12v1-2_A_MAF.txt>

So, I should be about ready to call CNVs for a set of participants, and then do the de novo calculations.

*09/15/2017*

I just found  this other option: http://www.bioconductor.org/packages/release/bioc/html/MinimumDistance.html which according to their paper is a bit better than PennCNV in some cases. Worth trying? 