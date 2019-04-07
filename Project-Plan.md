# Project Plan

## Main Objective
Our main objective is to study the metabolic activity and gene expression in a number of bacteria found in the so called Dead Zones (DO) of the northern Gulf of Mexico (nGOM) during hypoxia. We aim in enriching our knowledge and improving our understanding about these organisms and their metabolic roles in the ecosystem. 

## Analyses
Main analyses:
* Reads Quality Control
* Reads preprocessing
* Metagenomic Assembly
* Binning Assembly
* Quality check of assembly and bins
* Functional annotation
* Phylogenetic placement of bins
* Reads preprocessing: trimming + quality check (before and after)
* Analyses of activity (expression level) of different bins

Extra Analyses:
* Abundance of different organisms/ bins
* Refine taxonomic ID of assembled genomes
* Metabolic pathway reconstructions for chosen bins
* Analysis of expression data of chose gene groups (i.e: respiratory genes, genes involved in carbohydrate metabolism, etc)
* Comparisons across bins (pathways, expression certain genes groups, etc)
* Comparative genomics of bins
* Ortholog gene clustering of bins

## Software
1. **Reads Quality Control: FastQC ~15 min**

   FastQC aims to provide a simple way to check the quality of short reads coming from high throughput 
   sequencing pipelines. It performs a modular set of analyses to generate a report that you can use to 
   have a quick impression of whether your data have any problems of which you should be aware before 
   doing any further analysis.
2. **Reads preprocessing: Trimmomatic ~10 min, 2 cores**

   Trimmomatic is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) 
   data as well as to remove adapters.
3. **Metagenomic Assembly: Megahit ~6 hours, 2 cores**

   Megahit is an assembler especially designed for large and complex metagenomics NGS reads.
4. **Binning Assembly: Metabat ~30 min, 2 cores**

   Metabat is an automated metagenome binning software which integrates empirical probabilistic distances of 
   genome abundance and tetranucleotide frequency.
5. **Quality check of assembly and bins: QUAST ~45 min, 2 cores (Assembly evaluation) and CheckM ~2 hours,2 
   cores (Binning evaluation)**

   QUAST evaluates how good is a newly generated genome assembly. It can work both with and without a 
   reference genome to compare with, and accepts multiple assemblies.
   
   CheckM provides a set of tools for assessing the quality of genomes that is very useful when working 
   with metagenomes. It gives you several basic statistics of the genomes/bins, calculates the 
   estimated completeness and contamination, and gives you a rough taxonomic ID. 
6. **Functional annotation: Prokka ~1 hour, 2 cores**

   Prokka is a software pipeline that combines different tools for the annotation of prokaryotic genomes. It 
   combines both structural and functional annotation by predicting and identifying genetic elements encoded 
   in the genome.
7. **Analyses of activity (expression level) of 
   different bins: BWA ~4-6 hours, 2 cores**

   BWA is a package for mapping low-divergent sequences against a reference genome, as long as they do not 
   contain an exon-intron structure. It will be extensively used across these labs to map reads against 
   assembled genomes with different purposes.
8. **Phylogenetic placement of bins: PhyloPhlan ~6 
   hours,2 cores**

   PhyloPhlan is a computational pipeline for reconstructing highly accurate and resolved phylogenetic trees 
   based on whole-genome sequence information. It is especially indicated for metagenomic analyses.
9. **Additional analyses: TBA**

## Time frame and Checkpoints
   29/3 - 4/4  -> Project Planning

   5/4  - 12/4 -> Reads Quality Control, Reads Preprocessing and Metagenomic Assembly

   13/4 - 24/4 -> Binning Assembly

   25/4 - 2/5  -> Quality check of assembly and bins and Functional annotation

   3/5  - 7/5  -> Analyses of activity (expression level) of different bins

   8/5  - 13/5 -> Phylogenetic placement of bins
   
