# Final Report

## Introduction

### All our findings and analyses were based on the paper: 

_**Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone” by J. Cameron Thrash et al (2017)**_


We performed this study in order to learn more about gene expression and the general metabolic activity in a number of bacteria who inhabit in the so called Dead Zones (DO) of the northern Gulf of Mexico (nGOM) during hypoxia. We have very little knowledge regarding these organisms, that is why we want to study how they flourish, live and their metabolic roles in the ecosystem. 

Our samples from six different locations contained ten liters of seawater, filtered with a peristaltic pump. Four of them represents hypoxic dissolved oxygen concentrations, whereas the remaining two represents oxic dissolved oxygen concetrations.  After filtering, DNA and RNA were extracted and sequenced separately with Illumina HiSeq 2000 Sequencing Systems generating 100 bp, paired-end reads.

As follows in this report, we present our results and conclusions for the following analyses: 

* Reads preprocessing: trimming & quality check 

* Metagenome assembly

* Metagenome evaluation

* Binning

* Binning evaluation

* Functional annotation

* Analyses of activity (expression level and differential activity) of different bins

* Basic phylogenetic placement of bins (Taxonomic ID).

***

### Reads preprocessing: quality check & trimming 

#### Quality Check with FastQC

As we know, it is recommended to evaluate the quality of our data before we perform any kind of analysis. That is why, and as we are working with reads, it's a good idea to use tools that asses the quality of our data and if needed to trim low quality parts. In this case we used the FastQC software to check the quality of DNA and RNA reads (We know that DNA is already trimmed and RNA is not). This tool takes as input FASTQ files<sup>1</sup> and performs a modular set of analyses to generate a report stating if our data have the sufficient quality in order to perform further tests or not. 

We will present only one sample per case (Trimmed DNA, Untrimmed RNA, Trimmed DNA). All our results regarding Quality control can be found [here](https://github.com/blackadder901/Genome_Analysis/tree/master/Results/fastqc_trimmomatic_results)

* **Trimmed DNA**

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/fastqc_trimmomatic_results/Images/DNA%20(Trimmed)/2129_1_DNA.png?raw=true)

We can see that all reads are of very good quality and have a score bigger than 30.

* **Untrimmed RNA**

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/fastqc_trimmomatic_results/Images/RNA/Before%20Trimming/2137_RNA.png?raw=true)

We can see that many reads have not acceptable scores, with many of them having scores below 20. This is happening due to the overlapping read clusters after the amplification phase during the Illumina sequencing by synthesis technique. Ideally each fragment has even spacing before being bound to the flow-cell, but many times the spacing is disturbed, leading to overlaps that mess up the sequence <sup>2</sup>.

To improve the quality of our RNA sample we used a tool called Trimmomatic. Trimmomatic takes as input single-end or paired-end Illumina reads and produces as output trimmed data with better quality scores. In our case, Illumina HiSeq produced paired-end reads, henceforth we used the pair-end mode Trimmomatic offers. This mode takes as input two files and produces four output files (2 for the 'paired' output
where both reads survived the processing, and 2 for corresponding 'unpaired' output where a
read survived, but the partner read did not).

You can see the script we used for trimming our RNA samples [here](https://github.com/blackadder901/Genome_Analysis/blob/master/Scripts/Trimmomatic_script)

After trimming our RNA samples, we got an acceptable result with all reads having scores above 30.

* **Trimmed RNA**

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/fastqc_trimmomatic_results/Images/RNA/After%20Trimming/2139_1FP_RNA.png?raw=true)

                                           2139_1_FP_RNA_Sample

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/fastqc_trimmomatic_results/Images/RNA/After%20Trimming/2139_1FU_RNA.png?raw=true)

                                          2139_1_FU_RNA_Sample

***
### Metagenome assembly
 
After the quality control of our reads, we proceeded to the assembly of our samples. Genome assembly, is the process of aligning and merging small pieces of DNA into bigger ones with the aim of reconstructing the original DNA sequence. An assembler, uses reads in order to create contigs, contigs to create scaffolds and finally scaffolds to produce the reconstructed sequence.

In order to perform our metagenomic assembly, we used a tool called Megahit, which is especially designed for large metagenomic reads<sup>3</sup>. With the following settings: `--kmin-1pass`, we resulted in 640915 contigs of total 468165329 bp (min 200 bp, max 116963 bp, avg 730 bp, N50 821 bp). You can see our script for the metagenome assembly [here](https://github.com/blackadder901/Genome_Analysis/blob/master/Scripts/Assembly_script)

When Thrash et al. performed their assembly, they produced 28080 contigs of total 217,715,956 bp a number much smaller than ours, as our metagenome assembly produced 640915 contigs. In order to interpret this difference in contigs number, we have to focus on the samples. We only used a portion of the actual sample, whereas Thrash et al. used all six samples in their analysis. With a larger amount of information, an assembler will produce less in number but larger contigs, instead we produced a bigger number of contigs but smaller in size. Based on that, we can say that, even though there is a significant difference in the contigs numbers, our result is acceptable.



***
### Metagenome evaluation




## References
1. https://support.illumina.com/bulletins/2016/04/fastq-files-explained.html
2. De Wit P et al. The simple fool's guide to population genomics via RNA-Seq: an introduction to high-throughput sequencing data analysis. Mol Ecol Resour. 2012 Nov;12(6):1058-67. doi: 10.1111/1755-0998.12003.
3. Dinghua Li et al. MEGAHIT: an ultra-fast single-node solution for large and complex metagenomics assembly via succinct de Bruijn graph. Bioinformatics. 2015 May 15;31(10):1674-6. doi: 10.1093/bioinformatics/btv033.