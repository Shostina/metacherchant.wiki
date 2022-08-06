**MetaCherchant** is a tool for analysing genomic environment of a nucleotide sequence within a metagenome. The implementation is based on [MetaFast](https://github.com/ctlab/metafast/wiki) source code.

It also provides user with tools for comparing two metagenomes. For more details, please consult the [reads classifier description](https://github.com/ivartb/metacherchant/blob/master/ReadsClassifier.md).

In the MetaCherchant was added possibility to build genomic environment of a nucleotide sequence using Hi-C pair reads. The implementation is based on [MetaCherchant, tool environment-finder](https://github.com/ctlab/metacherchant), [BWA](http://bio-bwa.sourceforge.net/bwa.shtml) and [SAMTOOLS](http://www.htslib.org/doc/samtools.html). For more details, please consult the [Hi-C environment finder description](https://github.com/ivartb/metacherchant/blob/master/HiCEnvironmentFinder.md).

## Description ##

It is proposed to build genomic environment using Hi-C links in four stages:
1. Build genomic environment of a target nucleotide sequence using [MetaCherchant, tool environment-finder](https://github.com/ctlab/metacherchant).
After the end of analysis, metagenomic environment without Hi-C links is found. On the figure below, there is a schematic representation of the original genomic environment. Target contig are marked in red. Contigs included in the genomic environment are marked in blue. The other contigs have grey colour.
<img src="https://github.com/Shostina/metacherchant/blob/master/images/hiccontext_1.png" alt="Original genomic environment" width="650">

2. On the second step, pair of Hi-C reads, that extend the original genomic environment, will be found. For it will be found pair of Hi-C reads, in which one read is inside the original genomic environment and the other - outside the original environment. On the figure below, Hi-C links, which extend the original genomic environment, is shown as a red dotted line, all other Hi-C link have black colour.
<img src="https://github.com/Shostina/metacherchant/blob/master/images/hiccontext_2.png" alt="Hi-C links that extend original genomic environment" width="650">

3. On the third step, the genomic environment with Hi-C links will be build. The genomic environment around target genes and all Hi-C reads, found on the second step, will be constructed and joined into a single graph. It is possible with MetaCherchant multiple-metagenome mode. On the figure below, there is a schematic representation of the extended genomic environment. After the end of analysis, found metagenomic environment can be visualised using de Bruijn graph.
<img src="https://github.com/Shostina/metacherchant/blob/master/images/hiccontext_3.png" alt="Extended genomic environment" width="650">

4. On the last step all Hi-C reads will be mapped on the final graph. The result of this step is hic_map.txt file that can be used by Bandage to visualize Hi-C links in the de Bruijn graph. On the figure below, there is example of de Bruijn graph visualization with Hi-C links.
<img src="https://github.com/Shostina/metacherchant/blob/wiki/images/Salm_2.png" alt="Visualization of extended genomic environment" width="500">

## Implementation ##
Developed algorithm was implemented like bash script.
Project pipeline is shown in the picture below.
<img src="https://github.com/Shostina/metacherchant/blob/wiki/images/pipeline.png" alt="Pipeline">

## Input file ##
* `$GENE_FILE.fasta` - a FASTA file with the target nucleotide sequences, for each of which a genomic environment will be built.
* `$READS_DIR/*.fasta` - files with metagenomic reads. FASTA and FASTQ formats are supported.
* `$HI-C_READS_DIR/*.fasta` - folder with two files with paired Hi-C reads. Assume that the i-th read in first file and the i-th read in second file constitute a read pair. FASTA and FASTQ formats are supported.

## Output file ##
* `$WORK_DIR/output/1/merged/graph.gfa` - de Bruijn graph in GFA format for original genomic environment
* `$WORK_DIR/1/selected_reads.fasta` - Hi-C reads that extend the original genomic environment
* `$WORK_DIR/output/2/merged/graph.gfa` - de Bruijn graph in GFA format for extended genomic environment
* `$WORK_DIR/output/2/hic_map.txt` - mapping Hi-C reads to the contigs in the format: <contig id 1> <contig id 2> <Hi-C weight> where hi-c weight is equal to count of Hi-C crosslink between this two contigs.

## Installation ##
**Prerequisites**
* java (>= 1.8 version)
* python (>= 3.5 version)
* [bwa](http://bio-bwa.sourceforge.net/bwa.shtml) `conda install bwa`
* [samtools](http://www.htslib.org/doc/samtools-view.html) `conda install -c bioconda samtools`

## Parameters of HiCEnvironmentFinder.sh script ##
* `--reads` list of all input files with metagenomic reads separated by space. FASTA and FASTQ formats are supported.
* `--seq` a FASTA file with the target nucleotide sequences, for each of which a genomic environment will be built.
* `--hi-c-r1` and `--hi-c-r2` two input files with paired Hi-C reads. This parameters assumes the i-th read in hic_R1.fastq and the i-th read in hic_R2.fastq constitute a read pair. FASTA and FASTQ formats are supported.
* `--work-dir` working directory with intermediate files, logs and output folder.
* `--metacherchant` path to metacherchant jar file.
* `--k` --- the size of k-mer used in de Bruijn graph. It is optioanl parameter. Default value is 31.
* `--coverage` the minimum coverage threshold for a k-mer to be included in the graph. It is optional parameter. Default value is 200.
* `--maxradius` maximum allowed distance between every k-mer and target gen. It is optional parameter. Default value is 3000.

## Usage example ##
**Prerequisites:**
* [InSilicoSeq](https://github.com/HadrienG/InSilicoSeq): `pip install InSilicoSeq`
* [Sim3C](https://github.com/cerebis/sim3C): `pip install --user git+https://github.com/cerebis/sim3C`

**Reads generation:**

Test based on generated WGS and Hi-C reads. Fragment of [Salmonella's genome](https://www.ncbi.nlm.nih.gov/nuccore/NC_003197.2) and [genome of Salmonella's plasmid pSLT](https://www.ncbi.nlm.nih.gov/nuccore/NC_003277.2) was used for reads generation.
The file [salmonella.fasta]() contains fragment of Salmonella's nucleotide sequences (~100 000 pair of nucleotide) and plasmid's nucleotide sequences (~100 000 pair of nucleotide).
* WGS readsets was generated by [InSilicoSeq](https://insilicoseq.readthedocs.io/en/latest/index.html) tool. Was generated 30 000 WGS read pairs.
`iss generate -p 8 -g salmonella.fasta --coverage exponential --model HiSeq -n 0.03M -o wgs_reads`.
* Hi-C readsets was generated by [sim3C](https://github.com/cerebis/sim3C) tool. Was generated 30 000 Hi-C read pairs.
`sim3C -n 30000 -l 126 --profile sim3c_profile.txt -m hic -e HpaII --convert salmonella.fasta hic.fastq`
* File hic.fastq should be separated to two fastq files (hic_R1.fastq and hic_R2.fastq) with pair of Hi-C reads. You can use for it bash script:
~~~
#!/bin/bash
paste - - - - - - - - < hic.fastq \
    | tee >(cut -f 1-4 | tr "\t" "\n" > hic_R1.fastq) \
    | cut -f 5-8 | tr "\t" "\n" > hic_R2.fastq
~~~

**The extended Hi-C environment construction:**

Folder [example](https://github.com/Shostina/metacherchant/tree/master/Hi-C%20pipline/example) contains generated WGS and Hi-C read paris for this two source genomes.

[Seq.fasta](https://github.com/Shostina/metacherchant/blob/master/Hi-C%20pipline/example/seq.fasta) file contains target nucleotide sequence from genome of Salmonella.

Genomic environment with Hi-C links was constructed with [HiCEnvironmentFinder.sh](https://github.com/Shostina/metacherchant/blob/wiki/Hi-C%20pipline/HiCEnvironmentFinder.sh) script:
~~~
./HiCEnvironmentFinder.sh --reads "example/wgs_reads/*.fastq" \
		--seq "example/seq.fasta" \
		--hi-c-r1 "example/hic_R1.fastq" \
		--hi-c-r2 "example/hic_R2.fastq" \
		--work-dir "example_work_dir" \
		--metacherchant "../out/metacherchant.jar" \
		--k 31 \
		--coverage 5 \
		--maxradius 100000
~~~
The following parameters were used:
k = 31,
coverage = 5,
maximum radius = 100 000.

**Results visualisation:**

The obtained genomic environment can be visualized in [Bandage](http://rrwick.github.io/Bandage/). 
The original context contains only genome of plasmid because source gen is from plasmid's genome. The extended Hi-C context contains genome of plasmid and genome of Salmonella, because there are Hi-C links between plasmid’s and bacteria's genomes. ["1/merged/graph.gfa"](https://github.com/Shostina/metacherchant/blob/wiki/Hi-C_pipline/example_work_dir/output/1/merged/graph.gfa) file contains de Bruijn graph for original context. ["2/merged/graph.gfa"](https://github.com/Shostina/metacherchant/blob/wiki/Hi-C_pipline/example_work_dir/output/2/merged/graph.gfa) file contains de Bruijn graph for extended Hi-C context. ["2/hic_map.txt"](https://github.com/Shostina/metacherchant/blob/wiki/Hi-C_pipline/example_work_dir/2/hic_map.txt) contains list of contig pairs that have Hi-C links.

![example](https://github.com/Shostina/metacherchant/blob/wiki/images/Salm_ex.png)