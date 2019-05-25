# Final Report

## Introduction

### All our findings and analyses were based on the paper: 

_**Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone” by J. Cameron Thrash et al (2017)**_


We performed this study in order to learn more about gene expression and the general metabolic activity in a number of bacteria who inhabit in the so called Dead Zones (DO) of the northern Gulf of Mexico (nGOM) during hypoxia. We have very little knowledge regarding these organisms, that is why we want to study how they flourish, live and their metabolic roles in the ecosystem. 

Our samples from six different locations contained ten liters of seawater, filtered with a peristaltic pump. Four of them represents hypoxic dissolved oxygen concentrations, whereas the remaining two represents oxic dissolved oxygen concetrations.  After filtering, DNA and RNA were extracted and sequenced separately with Illumina HiSeq 2000 Sequencing Systems generating 100 bp, paired-end reads.

As follows in this report, we present our results and conclusions for the following analyses : 

* Reads preprocessing: trimming + quality check 

* Metagenome assembly

* Metagenome evaluation

* Binning

* Binning evaluation

* Functional annotation

* Analyses of activity (expression level and differential activity) of different bins

* Basic phylogenetic placement of bins (Taxonomic ID).

***

### Reads preprocessing: quality check + trimming 

#### Quality Check with FastQC

As we know, it is recommended to evaluate the quality of our data before we perform any kind of analysis. That is why, and as we are working with reads, it's a good idea to use tools that asses the quality of our data and if needed to trim low quality parts. In this case we used the FastQC software to check the quality of DNA and RNA reads (We know that DNA is already trimmed and RNA is not). This tool performs a modular set of analyses to
generate a report stating if our data have the sufficient quality in order to perform further tests or not.

* **Trimmed DNA**







