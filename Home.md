**MetaCherchant** is a tool for analysing genomic environment of a nucleotide sequence within a metagenome. The implementation is based on [MetaFast](https://github.com/ctlab/metafast/wiki) source code.

It also provides user with tools for comparing two metagenomes. For more details, please consult the [reads classifier description](https://github.com/ivartb/metacherchant/blob/master/ReadsClassifier.md).

In the MetaCherchant was added possiblilty to build genomic environment of a nucleotide sequence using Hi-C pair reads. The implemetation is based on [MetaCherchant, tool environment-finder](https://github.com/ctlab/metacherchant), [BWA](http://bio-bwa.sourceforge.net/bwa.shtml) and [SAMTOOLS](http://www.htslib.org/doc/samtools.html). For more details, please consult the [Hi-C environment finder description](https://github.com/ivartb/metacherchant/blob/master/HiCEnvironmentFinder.md).

It is proposed to build genomic environment using Hi-C links in four stages:
1. Build genomic environment of a target nucleotide sequence using [MetaCherchant, tool environment-finder](https://github.com/ctlab/metacherchant).
After the end of analysis, metagenomic environment without Hi-C links is found. On the figure below, there is a schematic representation of the original genomic environment. Target contig are marked in red. Contigs included in the genomic environment are marked in blue. The other contigs have greq colour.

<img src="https://github.com/Shostina/metacherchant/blob/master/images/hiccontext_1.png" alt="Original genomic environment" width="650">


2. On the second step, pair of Hi-C reads, that extend the original genomic environment, will be found. For it will be found pair of Hi-C reads, in which one read is inside the original genomic environment and the other - outside the original environment. On the figure below, Hi-C links, which extend the original genomic environment, is shown as a red dotted line, all othet Hi-C link have black colour.

<img src="https://github.com/Shostina/metacherchant/blob/master/images/hiccontext_2.png" alt="Hi-C links that extend original genomic environment" width="650">


3. On the third step, the genomic environment with Hi-C links will be build. The genomic environment arount target genes and all Hi-C reads, found on the second step, will be constructed and joined into a single graph. It is possible with MetaCherchant multiple-metagenome mode. On the figure below, there is a schematic representation of the extended genomic environment. After the end of analysis, found metagenomic environment can be visualised using de Bruijn graph.

<img src="https://github.com/Shostina/metacherchant/blob/master/images/hiccontext_3.png" alt="Extended genomic environment" width="650">


4. On the last step all Hi-C reads will be mapped on the final graph. The result of this step is hic_map.txt file that can be used by Bandage to visualize Hi-C links in the de Bruijn graph. On the figure below, there is example of de Bruine graph visualization with Hi-C links.