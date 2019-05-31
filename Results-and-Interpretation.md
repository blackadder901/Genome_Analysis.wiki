# Final Report

## Introduction

### All our findings and analyses were based on the paper: 

_**Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone” by J. Cameron Thrash et al (2017)**_


We performed this study in order to learn more about gene expression and the general metabolic activity in a number of bacteria who inhabit in the so called Dead Zones (DO) of the northern Gulf of Mexico (nGOM) during hypoxia. We have very little knowledge regarding these organisms, that is why we want to study how they flourish, live and their metabolic roles in the ecosystem. 

Our samples from six different locations contained ten liters of seawater, filtered with a peristaltic pump. Four of them represents hypoxic dissolved oxygen concentrations, whereas the remaining two represents oxic dissolved oxygen concetrations.  After filtering, DNA and RNA were extracted and sequenced separately with Illumina HiSeq 2000 Sequencing Systems generating 100 bp, paired-end reads.

As follows in this report, we present our results and conclusions for the following analyses: 

* Reads preprocessing: quality control & trimming

* Metagenome assembly

* Metagenome evaluation

* Binning

* Binning evaluation

* Functional annotation

* Basic phylogenetic placement of bins (Taxonomic ID).

* Analyses of activity (expression level & differential expression) of different bins

***

### Reads preprocessing: quality control & trimming 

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

After trimming our RNA samples, we got an acceptable result with most of ours reads having scores above 30.

* **Trimmed RNA**

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/fastqc_trimmomatic_results/Images/RNA/After%20Trimming/2139_1FP_RNA.png?raw=true)

                                           2139_1_FP_RNA_Sample

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/fastqc_trimmomatic_results/Images/RNA/After%20Trimming/2139_1FU_RNA.png?raw=true)

                                          2139_1_FU_RNA_Sample

***
### Metagenome assembly
 
After the quality control of our reads, we proceeded to the assembly of our samples. Genome assembly, is the process of aligning and merging small pieces of DNA into bigger ones with the aim of reconstructing the original DNA sequence. An assembler, uses reads in order to create contigs, contigs to create scaffolds and finally scaffolds to produce the reconstructed sequence.

In order to perform our metagenomic assembly, we used a tool called Megahit, which is especially designed for large metagenomic reads<sup>3</sup>. With the following settings: `--kmin-1pass`, we resulted in 640915 contigs of total 468,165,329 bp (min 200 bp, max 116,963 bp, avg 730 bp, N50 821 bp). You can see our script for the metagenome assembly [here](https://github.com/blackadder901/Genome_Analysis/blob/master/Scripts/Assembly_script)

When Thrash et al. performed their assembly, they produced 28,080 contigs of total 217,715,956 bp a number much smaller than ours, as our metagenome assembly produced 640,915 contigs. In order to interpret this difference in contigs number, we have to focus on the samples. We only used a portion of the actual sample, whereas Thrash et al. used all six samples in their analysis. With a larger amount of information, an assembler will produce less in number but larger contigs, instead we produced a bigger number of contigs but smaller in size. Based on that, we can say that, even though there is a significant difference in the contigs numbers, our result is acceptable.



***
### Metagenome evaluation

In order to evaluate our newly generated assembly, we used Metaquast a tool based on Quast but specifically used for metagenomes. Metaquast compares assemblies based on alignments to close references and produces reports and plots with the resutls. You can see our script for the assembly evaluation [here](https://github.com/blackadder901/Genome_Analysis/blob/master/Scripts/Metaquast_script) 

Metaquast reported the following : 

| Genome statistics  | final.contigs |
| ------------- | ------------- |
| contigs (>= 0 bp)  | 640,915  |
| contigs (>= 1000 bp)  | 89,148  |
| contigs (>= 5000 bp)  | 5,875 |
| contigs (>= 10000 bp) | 1,451 |
| contigs (>= 25000 bp)  | 178 |
| contigs (>= 50000 bp)  | 28 |
| Largest contig  | 116,963|
| Total length | 331,573,141 |
| Total length (>= 0 bp)  | 468,165,329  |
| Total length (>= 1000 bp)  | 203,782,998  |
| Total length (>= 5000 bp)  | 54,328,558 |
| Total length (>= 10000 bp) | 24,717,684 |
| Total length (>= 25000 bp)  | 6,809,038  |
| Total length (>= 50000 bp)  | 1,856,138  |
| N50  | 1335 |
| N75 | 753 |
| L50  | 56,000  |
| L75  | 140,787  |

Metaquast also reported the following closely related reference genomes found in our assembly: 

* Synechococcus sp. KORDI-49

| Genome statistics  | final.contigs |
| ------------- | ------------- |
| contigs (>= 0 bp)  | 876  |
| contigs (>= 1000 bp)  | 110  |
| contigs (>= 5000 bp)  | 6 |
| contigs (>= 10000 bp) | 3 |
| contigs (>= 25000 bp)  | 2 |
| contigs (>= 50000 bp)  | 0 |
| Largest contig  | 29,069 |
| Total length | 734,264 |
| Total length (>= 0 bp)  | 230,657 |
| Total length (>= 1000 bp)  | 203,782,998  |
| Total length (>= 5000 bp)  | 92,641 |
| Total length (>= 10000 bp) | 75,083 |
| Total length (>= 25000 bp)  | 56,054 |
| Total length (>= 50000 bp)  | 0 |
| N50  | 768 |
| N75 | 610 |
| L50  | 270 |
| L75  | 540 |
| GC (%) | 63.13 |

Even though our assembly maps back to only one reference genome from Metaquast databases, doesn't mean that the assembly had low quality for the following reasons:

* Metaquast uses a predefined number of databases. It is possible that the reference genomes the tool used were not a good match for our assembly. 

* Our samples contained uncultivated bacteria, meaning that possible genomes in our samples may not yet be available in public databases. 


***

### Binning

After assembling reads, we have to distinguish the different organisms that are present in our sample. For this task, we used Metabat, a metagenome binning software which integrates empirical probabilistic distances of genome abundance and tetranucleotide frequency.

Metabat formed 39 bins of 96,098,462 bases in total.

***

### Binning evaluation

Next step is the evaluation of our bins. This involves getting basic statistics for each bin such as size and GC content, verifying if each bin represents a complete genome or only part of it, checking if you have only one genome per bin or if it still a mix of different organisms, and so on. 

For this task we used CHeckM, a quality control tool which produces several reports regarding bins or genomes in a sample and calculates the estimated completeness and contamination. You can see the script we executed for binning evaluation [here](https://github.com/blackadder901/Genome_Analysis/blob/master/Scripts/CheckM_script)

CheckM among others,reported the following:


| Bin_ID | Marker Lineage | Contamination | Completeness | Contigs |
|-------------|------------|------------|------------|------------|
| bin_1          | p__Actinobacteria (UID1454)  | 0.00   | 27.66      | 154 |
| bin_2          | k__Bacteria (UID2565)     | 1.63      | 68.51      | 610 |
| bin_3          | root (UID1)               | 0.00      | 0.00       | 80  | 
| bin_4          | k__Bacteria (UID2495)     | 0.00      | 86.08      | 73  |
| bin_5          | root (UID1)               | 0.00      | 0.00       | 50  |
| bin_6          | k__Bacteria (UID2565)     | 0.10      | 94.19      | 391 |
| bin_7          | c__Gammaproteobacteria (UID4267)    | 1.34         | 61.56       | 389      |
| bin_8          | f__Rhodobacteraceae (UID3340) | 0.77  | 50.62      | 364 |
| bin_9          | k__Bacteria (UID3187)     | 3.42      | 79.81      | 324 |
| bin_10         | k__Bacteria (UID203)      | 0.00      | 8.21       | 91  |
| bin_11         | root (UID1)               | 0.00      | 12.50      | 286 |
| bin_12         | p__Cyanobacteria (UID2143)| 1.66      | 77.72      | 248 |
| bin_13         | k__Bacteria (UID2565)     | 1.18      | 77.22      | 945 |
| bin_14         | c__Gammaproteobacteria (UID4274) | 1.84     | 96.56     | 147    |
| bin_15         | k__Bacteria (UID2982)     | 0.00      | 35.13      | 343 |
| bin_16         | k__Bacteria (UID2565)     | 7.54      | 73.99      | 472 |
| bin_17         | k__Bacteria (UID203)      | 1.72      | 30.17      | 219 |
| bin_18         | p__Euryarchaeota (UID3)   | 0.80      | 35.62      | 126 |
| bin_19         | p__Euryarchaeota (UID3)   | 32.60     | 73.21      | 517 |
| bin_20         | o__Actinomycetales (UID1663) | 1.94   | 72.63      | 341 |
| bin_21         | k__Bacteria (UID203)      | 101.47    | 90.23      | 961 |
| bin_22         | k__Bacteria (UID2495)     | 0.68      | 80.75      | 245 |
| bin_23         | k__Bacteria (UID203)      | 0.00      | 6.90       | 69  |
| bin_24         | k__Bacteria (UID1452)     | 0.00      | 25.48      | 148 |
| bin_25         | k__Bacteria (UID203)      | 65.40     | 93.65      | 1059|
| bin_26         | k__Bacteria (UID1453)     | 3.96      | 91.45      |  243|
| bin_27         | k__Archaea (UID2)         | 187.07    | 90.65      | 1253|
| bin_28         | k__Bacteria (UID2982)     | 0.03      | 9.99       | 91  |
| bin_29         | k__Bacteria (UID2565)     | 2.72      | 81.02      | 761 |
| bin_30         | root (UID1) | 1007.11     | 100.00    | 3898       |
| bin_31         | k__Bacteria (UID2495)     | 0.00      | 62.49      | 335 |
| bin_32         | k__Archaea (UID2)         | 0.00      | 23.83      | 105 |
| bin_33         | k__Archaea (UID2)         | 43.52     | 66.13      | 319 |
| bin_34         | k__Bacteria (UID203)      | 84.48     | 67.24      | 706 |
| bin_35         | k__Bacteria (UID203)      | 19.91     | 91.38      | 393 |
| bin_36         | k__Bacteria (UID2565)     | 3.48      | 53.84      | 637 |
| bin_37         | p__Euryarchaeota (UID3)   | 1.07      | 78.40      | 65  |
| bin_38         | k__Bacteria (UID203)      | 29.79     | 68.40      | 549 |
| bin_39         | k__Bacteria (UID2495)     | 8.74      | 62.10      | 462 |

CheckM, identify the genes in a sequence, as it places a genome (in this case bins) on a tree and then by using phylogenetic analysis, classifies sets of genes that should be present in the genome. It takes into account the contamination and completeness of the sample. Those two values are estimated "by marker genes that are specific to a genome's inferred lineage within a reference genome tree"<sup>4</sup>. (Another value important for CheckM is Strain heterogeneity).
Contamination and completeness are percentages indicating genome/bin quality. Contamination in a sample can be a result of multiple sources, including the samples themselves during selection or laboratory contamination. 

Based on the above table, we have an initial, informative map about our sample. Even though a number of bins are unrecognizable (root (UID1)), we can see a basic taxonomic ID containing bacteria and archaea with many of them describing information such as phylum, class and order. We can use this output as a helper, when we try to reconstruct the phylogenetic tree of the samples.


***
### Functional annotation

Next step of our analysis is the annotation of the bins. Each bin contains, among others, genetic material where encodes into proteins. For annotation, we used Prokka, a tool that can recognize and label useful genomic information. You can find our script for Prokka [here](https://github.com/blackadder901/Genome_Analysis/blob/master/Scripts/Prokka_script)

As we mentioned earlier, Prokka outputs a number of useful features regarding possible proteins in a sample. For each bin this tool found the following, among other:

| Bin_ID   | Domain  | CDS     | Contigs | bases   | tRNA    | tmRNA   |rRNA     |Hypothetical proteins |
|----------|---------|---------|---------|---------|---------|---------|---------|---------|
| bin_1    | Bacteria| 599     | 154     | 546,193 | 16      |  -      |   -     | 281     |
| bin_2    | Bacteria| 2226    | 610     | 546,193 | 11      |  1      |   2     | 1132    |
| bin_3    | Bacteria| 280     | 80      | 291,748 | 4       |  -      |   -     | 158     |
| bin_4    | Bacteria| 1451    | 73      | 1,614,158 | 25      |  1      |   1     | 559     |
| bin_5    | Bacteria| 221     | 50      | 221,657   | 2       |  1      |   -     | 168     |
| bin_6    | Bacteria| 2642    | 391     | 3,366,855 | 44      |  1      |   -     | 1219    |
| bin_7    | Bacteria| 1888    | 389     | 1,918,796 | 7       |  -      |   -     | 761     |
| bin_8    | Bacteria| 1463    | 364     | 1,535,897| 10      |  -      |   -     | 484     |
| bin_9    | Bacteria| 2327    | 324     | 2,506,427 | 24      |  -      |   -     | 932     |
| bin_10   | Bacteria| 263     | 91      | 297,785  | 1       |  -      |   -     | 108     |
| bin_11   | Bacteria| 944     | 286     | 1,081,942 | 5       |  -      |   -     | 410     |
| bin_12   | Bacteria| 1961    | 248     | 1,581,576 | 26      |  1      |   -     | 969     |
| bin_13   | Bacteria| 4711    | 945     | 5,843,633 | 41      |  -      |   -     | 2883    |
| bin_14   | Bacteria| 2438    | 147     | 2,488,542 | 30      |  1      |   1     | 832     |
| bin_15   | Bacteria| 1298    | 343     | 1,287,455 | 11      |  -      |   -     | 775     |
| bin_16   | Bacteria| 1816    | 472     | 2,290,140 | 21      |  -      |   1     | 797     |
| bin_17   | Bacteria| 759     | 219     | 800,915   | 2       |  -      |   -     | 245     |
| bin_18   | Archaea | 571     | 126     | 606,727   | 11      |  -      |   -     | 326     |
| bin_19   | Archaea | 2577    | 517     | 2,666,287 | 45      |  -      |   -     | 1734    |
| bin_20   | Bacteria| 1779    | 341     | 1,798,163 | 26      |  1      |   -     | 767     |
| bin_21   | Bacteria| 4907    | 961     | 4,876,190 | 38      |  -      |   -     | 1678    |
| bin_22   | Bacteria| 1374    | 245     | 1,518,426 | 28      |  1      |   1     | 541     |
| bin_23   | Bacteria| 217     | 69      | 229,231   | 3       |  -      |   -     | 121     |
| bin_24   | Bacteria| 486     | 148     | 544,285   |  6      |  -      |   -     | 183     |
| bin_25   | Bacteria| 5433    | 1059    | 5,134,008 | 57      |  1      |   -     | 3462    |
| bin_26   | Bacteria| 2324    | 243     | 2,398,337 | 42      |  1      |   1     | 737     |
| bin_27   | Archaea | 4953    | 1253    | 5,825,203 | 79      |  -      |   -     | 3028    |
| bin_28   | Bacteria| 307     | 91      | 306,297   | 3       |  -      |   -     | 167     |
| bin_29   | Bacteria| 3620    | 761     | 4,747,783 | 35      |  1      |   -     | 1932    |
| bin_30   | Bacteria| 16606   | 3898    | 16,936,861| 281     |  8      |   1     | 6105    |
| bin_31   | Bacteria| 1667    | 335     | 1,853,862 | 10      |  -      |   -     | 737     |
| bin_32   | Archaea | 397     | 105     | 387,007   | 1       |  -      |   -     | 265     |
| bin_33   | Archaea | 1769    | 319     | 1,503,966 | 24      |  -      |   1     | 981     |
| bin_34   | Bacteria| 3387    | 706     | 2,984,538 | 51      |  1      |   1     | 1680    |
| bin_35   | Bacteria| 2288    | 393     | 2,389,386 | 30      |  -      |   2     | 744     |
| bin_36   | Bacteria| 2523    | 637     | 2,732,914 | 34      |  1      |   1     | 1512    |
| bin_37   | Archaea | 1269    | 65      | 1,504,604 | 41      |  -      |   2     | 666     |
| bin_38   | Bacteria| 2116    | 549     | 2,232,310 | 15      |  1      |   -     | 863     |
| bin_39   | Bacteria| 2266    | 462     | 2,327,820 | 19      |  -      |   -     | 1145    |

Prokka with the help of external prediction tools can identify the position of genetic material within contigs and then compare the result in well-known databases. Initially, it predicts Coding sequences (CDS), Ribosomal RNA genes (rRNA), Transfer RNA genes (tRNA), Signal leader peptides and Non-coding RNA and after the identification phase, associates the result with a large number of protein sequence databases<sup>5</sup>. In the case where, no matches are found in any database, Prokka labels the specific sequence as "hypothetical protein".

It is important to mention that our bins are mostly prokaryotic organisms (Bacteria and Archaea). Identifying genetic material in prokaryotes is a much easier process than in eukaryotes, as eykaryotic organisms are considered to be more complex, with a larger amount of coding (or non-coding) proteins and very rich in repetitive sequences ('low-complexity’ sequences and transposable elements)<sup>6</sup>.


***
### Basic phylogenetic placement of bins (Taxonomic ID).

In order to examine the evolutionary history and the relationships of our organisms we must create a phylogeny. That way, we will be able to observe the evolutionary history of our bins, their heritable traits and other closely related organisms.

For this task we used Phylophlan, a tool which is used for reconstructing phylogenetic trees and it is especially indicated for metagenomic analyses. You can see our script for Phylophlan [here](https://github.com/blackadder901/Genome_Analysis/blob/master/Scripts/Phylophlan_script)

We inserted our bins in the tree of life and Phylophlan produced the following tree:
![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/Tree%20of%20life.png)

We can observe bins grouping together forming closely related neighbors, as well as bins creating their own clade. This is logical as our genomes reside in the same environment and they are closely related. 

For more information and deeper understanding of the phylogenetic placement of each bin, take a look of the next block, Analyses of activity of different bins.

***
### Analyses of activity (expression level & differential expression) of different bins

It is time to analyse the activity of our bins. Initially, we investigated the expression level in each RNA sample for every bin with the help of BWA a tool for mapping low-divergent sequences against a reference
genome. Then, we examined the differential expression in each bin, by using HTSeq. This tool is used for counting reads that map on genomes and reports the quantitave differences in expression levels between samples. 

You can see our scripts for BWA and HTSeq [here ](https://github.com/blackadder901/Genome_Analysis/blob/master/Scripts/BWA_script_sample37.sh),[here](https://github.com/blackadder901/Genome_Analysis/blob/master/Scripts/BWA_script_sample39.sh) and [here](https://github.com/blackadder901/Genome_Analysis/blob/master/Scripts/Htseq_script.sh)

For more reliable results, we filtered our bins and we kept only the ones with completeness above 70 and contamination below 100. So, we ended up with bin 4,6,9,12,13,14,16,20,22,25,26,29 and 35 from bacteria and bin 19 and 37 from archaea.

ΒWA reported the following:

| Bin_ID   | Domain  | Mapped Reads Oxic| Percentage | Mapped Reads Hypoxic| Percentage |
|----------|---------|     ---------    |  --------- |        ---------    |  --------- |
| Bin 4    |Bacteria |   8803           |   0.40%    | 7778                |  0.38%     |
| Bin 6    |Bacteria |   2984           |   0.14%    | 1938                |  0.09%     |
| Bin 9    |Bacteria |   4038           |   0.18%    | 13651               |  0.67%     |
| Bin 12   |Bacteria |   6742           |   0.31%    | 1784                |  0.09%     |
| Bin 13   |Bacteria |   6015           |   0.27%    | 3667                |  0.18%     |
| Bin 14   |Bacteria |   5256           |   0.24%    | 6067                |  0.30%     |
| Bin 16   |Bacteria |   5325           |   0.24%    | 2179                |  0.11%     |
| Bin 19   |Archaea  |   2296           |   0.10%    | 145                 |  0.01%     |
| Bin 20   |Bacteria |   5169           |   0.23%    | 5086                |  0.25%     |
| Bin 22   |Bacteria |   6756           |   0.31%    | 8266                |  0.40%     |
| Bin 25   |Bacteria |   2977           |   0.13%    | 3088                |  0.15%     |
| Bin 26   |Bacteria |   5116           |   0.23%    | 986                 |  0.05%     |
| Bin 29   |Bacteria |   6766           |   0.31%    | 3303                |  0.16%     |
| Bin 35   |Bacteria |   4225           |   0.30%    | 2871                |  0.14%     |
| Bin 37   |Archaea  |   6968           |   0.32%    | 6869                |  0.33%     |

HTSeq results for each bin (We present the top 10 hits):

**Bin 4**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| DNA repair protein RadA         |   137      |    15    |
|  30S ribosomal protein S19        |    78     |    102    |
|   hypothetical protein       |    3     |     96   |
|   TonB-dependent receptor SusC       |  15       |   64     |
| Chaperone protein DnaK         |    19     |    51    |
|   hypothetical protein       |    1     |     47   |
|  Lon protease  2      |    2     |   46     |
|  hypothetical protein      |    41     |   21     |
|  putative zinc protease      |    4     |   40     |
|  hypothetical protein      |    2     |   39    |

**Notable Proteins**: TonB-dependent receptor SusC (Involved in the process of starch degradation), Lon protease  2 (Required for cellular homeostasis and for survival from DNA damage and developmental changes induced by stress<sup>7</sup>)

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin4.png)

Our bins are closely related and form a clade. All closely related organisms are marine bacteria. For example, Thermomonospora curvata is an aerobic bacterium and can utilize many organic compounds present in the natural environment, such as cellulose starch.

**Bin 6**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| 60 kDa chaperonin 1         |   10      |    14    |
|  hypothetical protein       |    3     |    13    |
|   hypothetical protein       |    3     |     96   |
|   Creatinine amidohydrolase       |  10       |   10     |
| Elongation factor Tu        |    8     |    7    |
|   60 kDa chaperonin 1       |    8     |     7   |
|  DNA-directed RNA polymerase subunit beta      |    6     |   3     |
|  hypothetical protein      |    41     |   21     |
| Putative tyrosine-protein kinase YveL    |    0     |  6     |

**Notable Proteins**: 60 kDa chaperonin 1 (Prevents misfolding and promotes the refolding and proper assembly of unfolded polypeptides generated under stress conditions<sup>8</sup>)

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin6.png)

Our bins are closely related and form a clade. All closely related organisms are marine bacteria. The phylogeny of this bin was questionable and not very helpful as a neighbor organism is the bacterium Xylella fastidiosa, a plant pathogen bacterium.

**Bin 9**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| hypothetical protein         |   205      |    0    |
|  hypothetical protein       |    16     |    97    |
|   hypothetical protein       |    11     |     92   |
|   Isocitrate dehydrogenase [NADP]       |  3       |   77     |
| hypothetical protein        |    73     |   43    |
|   hypothetical protein     |    1     |     73   |
|  NADH-quinone oxidoreductase subunit L      |  5    |   70     |
|  hypothetical protein      |    8     |   66   |
| hypothetical protein      |    3     |  65     |
| hypothetical protein      |    2    |  65     |

This bin contains many hypothetical proteins, thus we have no insight in notable proteins.

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin9.png)

All closely related organisms are aerobic marine bacteria. For example, Acidobacterium capsulatum is an aerobic organism able to use a variety of carbon sources.


**Bin 12**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| Elongation factor Tu        |   71      |    17    |
|  60 kDa chaperonin 1      |    58     |    14    |
|   hypothetical protein       |    16     |     42   |
|   Aminodeoxychorismate synthase component 1       |  3       |  41     |
| Ferredoxin       |    40     |   32   |
|   6'''-hydroxyparomomycin C oxidase     |    6     |     31   |
|  30S ribosomal protein S1     |  29    |   3     |
|  50S ribosomal protein L10     |   28    |   1   |
| Ribulose bisphosphate carboxylase large chain 2     |   26    |  9     |
| 30S ribosomal protein S10      |    22    |  0     |

**Notable Proteins**: 60 kDa chaperonin 1

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin12.png)

All closely related organisms are rare marine bacteria. For example, Candidatus Kuenenia stuttgartiensis is an uncultured bacterium capable of anaerobic ammonium oxidation.

**Bin 13**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| Arylsulfatase    |  138      |    366    |
|  SCO1 protein      |    114     |    294    |
|   hypothetical protein       |    142     |     22  |
|   hypothetical protein       |  72       |  16     |
| hypothetical protein      |    0     |   18   |
|   hypothetical protein     |    14     |    2   |
|  hypothetical protein     |  14    |   0     |
|  Elongation factor Tu    |   11    |  4  |
| hypothetical protein     |   11    |  0     |
| hypothetical protein      |    7  | 11     |

This bin contains many hypothetical proteins, thus we have no insight in notable proteins.

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin13.png)

All closely related organisms are marine bacteria. Especially Allochromatium vinosum is a sulfur-oxidizing anoxygenic phototroph.

**Bin 14**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| 60 kDa chaperonin    |  44      |    42  |
|  3-hydroxylaminophenol mutase     |    1    |    43   |
|   hypothetical protein       |    0     |     38  |
|   hypothetical protein       |  0       |  37     |
| D-alanyl-D-alanine carboxypeptidase DacC      |    37     |   5   |
|  Isocitrate lyase     |    1     |   33  |
|  hypothetical protein     |  7    |   25     |
|  hypothetical protein    |  0    |  24  |
| Poly(3-hydroxyalkanoate) polymerase subunit PhaE    |   0    | 24     |
| Methylmalonyl-CoA carboxyltransferase 5S subunit     |    2  | 21     |

**Notable Proteins**: 60 kDa chaperonin 1, Isocitrate lyase

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin14.png)

Our bins are closely related and form a clade. All closely related organisms are marine bacteria. For example Pedosphaera parvula, an abundant bacterium in a variety of aquatic ecosystems, which is specialized to the utilization of sugars.

**Bin 16**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| hypothetical protein   |  4       |    27  |
|  Phosphoglycerate kinase     |    25    |    2   |
|   RNA polymerase principal sigma factor HrdA      |   25    |     13 |
|   hypothetical protein       |  25      |  12     |
| Aliphatic amidase expression-regulating protein      |    0     |   23  |
|  Thioredoxin     |    16     |   3  |
|  hypothetical protein     |  9    |   15     |
|  Membrane lipoprotein TmpC   |  13    |  13 |
| 3-oxoacyl-[acyl-carrier-protein] synthase 2    |   8    | 11     |

**Notable Proteins**: Thioredoxin (Participates in various redox reactions and catalyzes dithiol-disulfide exchange reactions<sup>9</sup>)

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin16.png)

Our bins are closely related and form a clade. All closely related organisms are marine bacteria. For example, Roseobacter denitrificans has the capability of anaerobic anoxygenic photosynthesis.

**Bin 19**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| hypothetical protein   |  49       |    0  |
|  hypothetical protein   |   18    |    0   |
|   hypothetical protein      |   16    |     0 |
|   Glycosyltransferase AglJ      |  15      |  10     |
| hypothetical protein |    15     |   0  |
|   hypothetical protein    |    15     |  0  |
|  hypothetical protein     |  13    |   0     |
|  Elongation factor 1-alpha  |  8    |  11 |
| Digeranylgeranylglyceryl phosphate synthase    |   11    | 0     |
| 50S ribosomal protein L29   |   10    | 0     |

This bin contains many hypothetical proteins, thus we have no insight in notable proteins. Apart from that, the activity in the hypoxic sample is almost insignificant.

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin19.png)

Our bins are closely related and form a clade. All closely related organisms are marine archaea living in extreme enviroments. Especially, Haloterrigena turkmenica is an aerobic chemo organotrophic archeon found in Turkish salt lakes.

**Bin 20**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| hypothetical protein   |  375       |    154  |
|  hypothetical protein   |   79    |    92   |
|   DNA topoisomerase      |   0    |     90 |
|   hypothetical protein      |  5      |  33     |
|Bifunctional IPC transferase and DIPP synthase |    20    |   29 |
|   Elongation factor G    |    15     |  26  |
|  Ammonia channel     |  3    |   20     |
|  Elongation factor Tu  |  19    |  14 |
| 3-methylmercaptopropionyl-CoA dehydrogenase    |   7    | 15   |
| 60 kDa chaperonin 2   |   14    | 7     |

**Notable Proteins**: 3-methylmercaptopropionyl-CoA dehydrogenase (Involved in the assimilation of dimethylsulphoniopropionate, a compound in the fixation of carbon in marine phytoplankton<sup>10</sup>), 60 kDa chaperonin 2 

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin20.png)

All closely related organisms are marine bacteria. For example, Thermomonospora curvata is an aerobic bacterium and can utilize many organic compounds present in the natural environment, such as cellulose starch.

**Bin 22**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| 50S ribosomal protein L35   |  55       |    113  |
|  Chaperone protein DnaK |   74    |    110   |
|   hypothetical protein     |   17   |     67 |
|   hypothetical protein      |  13      |  60     |
|Lon protease 2 |    52    |   58 |
|   Elongation factor Tu   |    37     |  53  |
|  DNA-directed RNA polymerase subunit beta     |  23    |   35     |
|  50S ribosomal protein L20  |  12    |  33 |
| Glycerol-3-phosphate dehydrogenase [NAD(P)+]    |   0    | 33   |
| 60 kDa chaperonin  |   32    | 31  |

**Notable Proteins**: 60 kDa chaperonin, Lon protease 2

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin22.png)

Our bins are closely related and form a clade. All closely related organisms are green sulfur bacteria. For example, Chloroherpeton thalassium is a photolithotroph, that obtains energy by anoxygenic photosynthesis using sulfide or sulfur as the electron donor.

**Bin 25**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| hypothetical protein   |  30       |    64  |
|  Leu/Ile/Val-binding protein |   34    |    42   |
|   Short-chain-enoyl-CoA hydratase     |   20   |  33 |
|   Elongation factor Tu    |  13      |  23     |
|  hypothetical protein |    7    |   20 |
|   Dimethlysulfonioproprionate lyase DddP   |    1    |  18  |
|  3-methylmercaptopropionyl-CoA dehydrogenase     | 5   |   16     |
|  Ammonia channel  |  5   |  14 |
| Elongation factor Tu    |   4    | 12   |
| Ammonia channel  |   2    | 12  |

**Notable Proteins**:3-methylmercaptopropionyl-CoA dehydrogenase, Dimethlysulfonioproprionate lyase DddP (Able to cleave dimethlysulfonioproprionate (DMSP), releasing dimethyl sulfide (DMS). DMS is the principal form by which sulfur is transported from oceans to the atmosphere. The real activity of the protein is however subject to debate<sup>11</sup>)

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin25.png)

All closely related organisms are uncultivated bacteria and very little is known other than their taxonomic characterization.

**Bin 26**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| Light-harvesting protein B-870 beta chain |  462       |    17  |
|  Light-harvesting protein B-870 alpha chain |   101    |   0  |
|   Chaperone protein DnaK    |   33  |  1 |
|   Elongation factor Tu    |  26     | 11     |
|  Elongation factor G |    24   |   6 |
|   60 kDa chaperonin 1  |    17    | 4  |
|  30S ribosomal protein S12    | 15  |   0     |
|  DNA-directed RNA polymerase subunit beta |  11   |  2 |
| Putative amidase AmiD    |   5   | 11   |
| DNA-directed RNA polymerase subunit beta  |   10    | 4  |

**Notable Proteins**:60 kDa chaperonin 1

**The phylogenetic analysis has already completed -- Check bin 14**

**Bin 29**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| hypothetical protein |  58       |    74  |
|  hypothetical protein|   73    |   14  |
|  hypothetical protein    |  60  |  34 |
|   hypothetical protein   |  43     | 15    |
| hypothetical protein |    39   |   9 |
|   hypothetical protein |    3    | 26  |
| Glutamate-1-semialdehyde 2%2C1-aminomutase   | 2  |   24     |
| Putative S-adenosyl-L-methionine-dependent methyltransferase|  22  |  6 |
| hypothetical protein   |   19   | 0   |
| hypothetical protein  |   14    |1  |

This bin contains many hypothetical proteins, thus we have no insight in notable proteins.

![](https://github.com/blackadder901/Genome_Analysis/blob/master/Results/Phylogenetic%20placement/bin29.png)

An unexpected result, as bin 29 was characterized from CheckM as bacteria, but the phylogeny showed the archaeal organism Halobacterium salinarum as a close neighbor. A possible solution could be to analyze the bin again with Prokka, but this time specify the --kingdom Archaea  option.

**Bin 35**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| F420H(2)-dependent quinone reductase |  33  |  226  |
|  Endoribonuclease YbeY|   14    |  56  |
|  Dipeptidyl aminopeptidase 4    |  8  |  30 |
|   Chaperone protein DnaK   |  28     | 8    |
| DNA-directed RNA polymerase subunit beta |    11   |  24 |
|   hypothetical protein |    0    | 22  |
| 2-hydroxy-3-oxopropionate reductase   | 2  |   20     |
| ATP-dependent Clp protease ATP-binding subunit ClpC1 |  16 | 5 |
| Elongation factor Tu   |   14   | 8   |
| 3-oxoacyl-[acyl-carrier-protein] reductase FabG  |   0    |14  |

**Notable Proteins**: F420H(2)-dependent quinone reductase (Involved in a anti-oxidant mechanism that protects against oxidative stress and bactericidal agents<sup>12</sup>)

**The phylogenetic analysis has already completed -- Check bin 25**

**Bin 37**

| Product  |   Oxic  | Hypoxic|
|----------|---------|--------|
| hypothetical protein |  421  |  162  |
|  hypothetical protein|   192    |  72  |
|  hypothetical protein    |  49  |  101 |
|  Elongation factor 1-alpha   |  33   | 79   |
| Chaperone protein DnaK |    66   |  70 |
|   hypothetical protein |   53   |66 |
| hypothetical protein  | 25  |   57    |
| hypothetical protein|  24 | 51 |
| Transcription initiation factor IIB  |   51   |2   |
| hypothetical protein  |   13    |48 |

This bin contains many hypothetical proteins, thus we have no insight in notable proteins.

**The phylogenetic analysis has already completed -- Check bin 19**

Primarily we observe that the HTSeq count reads are in accordance with the BWA percentages in our samples. That is a good sign regarding those two analyses. We managed to find, count and output the top ten proteins present in every gff file but we don't have a clear view in specific proteins affecting the metabolic pathways of genes especially in the hypoxic zone, as we got a number of hypothetical proteins as well. However, we reported a number of significant proteins both in the oxic and hypoxic samples. Proteins, that show to act on low temperatures, oxidative stress,glucose/starch degradation and ion pumps.

We produced a phylogeny for each bin and we mainly noticed that the taxonomic placement performed by Phylophlan was in accordance with the CheckM report (except for bin 29). Every bin seems to be in the right place and with the right neighbors, mostly bacteria (uncultivated, sulfur, photosynthetic, etc) living in marine environments. 

## References
1. https://support.illumina.com/bulletins/2016/04/fastq-files-explained.html
2. De Wit P et al. The simple fool's guide to population genomics via RNA-Seq: an introduction to high-throughput sequencing data analysis. Mol Ecol Resour. 2012 Nov;12(6):1058-67. doi: 10.1111/1755-0998.12003.
3. Dinghua Li et al. MEGAHIT: an ultra-fast single-node solution for large and complex metagenomics assembly via succinct de Bruijn graph. Bioinformatics. 2015 May 15;31(10):1674-6. doi: 10.1093/bioinformatics/btv033.
4. Parks et al. CheckM: assessing the quality of microbial genomes recovered from isolates, single cells, and metagenomes (2015). Genome Res. 25:1043-1055. doi: 10.1101/gr.186072.114.
5. Seemann. Prokka: rapid prokaryotic genome annotation (2014). Bioinformatics 30(14):2068–2069. https://doi.org/10.1093/bioinformatics/btu153.
6. Mark Yandell et al. A beginner’s guide to eukaryotic genome annotation. Nat Rev Genet. 2012 Apr 18;13(5):329-42. doi: 10.1038/nrg3174.
7. https://www.uniprot.org/uniprot/P42425
8. https://www.uniprot.org/uniprot/A1AJ51
9. https://www.uniprot.org/uniprot/P0AA25
10. https://www.uniprot.org/uniprot/Q5LLW7
11. https://www.uniprot.org/uniprot/A3SK19
12. https://www.uniprot.org/uniprot/P9WP11