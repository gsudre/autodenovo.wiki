*09/08/2017*

Here I'm just waiting for the aligned BAMs from bcbio-nextgen to start playing. I can actually just use my currently aligned BAMs to see if software is working. I actually tried the sample data for XHMM, and it seems to work. But reading their paper it looks like there will be lots of sample-specific configuration, so I need to make sure it will work with my data (which is not even final).

In sum, the software I want to test are:

* XHMM: http://atgu.mgh.harvard.edu/xhmm/tutorial.shtml
* Excavator: https://sourceforge.net/projects/excavatortool/
* CNVKit: https://cnvkit.readthedocs.io/en/stable/
* CNVnator: https://github.com/abyzovlab/CNVnator
* CODEX: https://github.com/yuchaojiang/CODEX
* CopywriteR (formerly ENCODER): https://github.com/PeeperLab/CopywriteR

There's also CONIFER, but most review papers don't have it in great light, and the code is a bit old. In fact, it's breaking because pyTables changes its naming convention from camel to _, and it totally breaks CONIFER. I fixed that, but other things are still breaking. So, for now I'll skip CONIFER.