# 1/4 - 5/4

* Lab 1

Today we started by creating a folder, with the name "genome_analysis" and a sub-folder with the name  "analyses", in which we will place all our data from the tests. 

Our first task is to read the quality of our samples by running the fastqc module (with the help of trimmomatic module). So, we created a folder to place the results called "fastqc_trimmomatic_results", two sub-folders ("fastqc_results" and "trimmomatic_results") and 2 soft links connecting our home directory to our raw DNA and RNA data.

We loaded,executed and got our results from the fastqc module (The DNA is already trimmed, RNA it is not). We can see the quality difference between RNA and DNA results and in order to fix that, we need to use trimmomatic, a trimming software tool. We create a script and we ran trimmomatic twice (37_1 - 37_2, 39_1 - 39_2) 
for the untrimmed RNA files.

The folder "fastqc_results" contains the results form the quality control for DNA and RNA (trimmed and untrimmed) and the folder "trimmomatic_results" contains the results of trimmomatic module (only RNA!!!) and the script we used to run the command.

* Lab 2

Next step was the assembly. For that step we created and a new folder called "assembly_megahit_results", four soft links pointing in the raw DNA data and a bash script. 

Megahit module created a folder by the name "results" containing the output of the analysis.

# 11/4 - 12/4

* Lab 3

Next step in our analysis is the evaluation of our assembly. In order to do so we create a folder by the name of "assembly_evaluation_quast_results" and a sub-folder by the name "results" for the output. In order to execute quast module we create a bash script. 

In the output folder we can see the results of quast module.

* Lab 4

After the assembly evaluation, we are ready to proceed to the classification of contigs into different organisms, also known as binning. For this step we create a folder called "binning_metabat_results", a sub-folder called "results" and a soft link pointing to our contigs file in our assembly folder by the name "assembly_contigs". In order to execute metabat module we create a bash script.

Folder "results" contains all the bin files generated from metabat module.

# 24/4 - 25/4

* Lab 5

Next step is the binning evaluation and we are going to complete this task by running the CheckM tool. We begin by creating a folder called "binning_evaluation_checkm_results" and a sub-folder by the name "results" for the output. In order to execute CheckM module we create a bash script.

Folder "results" contains the evaluation results for our bins.

# 2/5

* Lab 6

Today we are going to annotate our bins. In order to do that we are going to use a tool called Prokka. We begin by creating a folder by the name of "annotation_prokka_results" and a sub-folder by the name "results". We need to apply prokka in all our bins and in order to do that we create a bash script

Inside the "results" folder we can see two sub-folders ("archaea" and "bacteria") containing our annotated bins.

# 7/5

* Lab 7

Next step of our analysis is mapping and we are going to use a software tool called BWA. Here we have to compare our sequences against a reference and analyze the activity of each bin. As always, we create a folder by the name "mapping_bwa_results" and two sub-folders, "bins_and_index" and "sam_files".

The folder "bins_and_index" contains our bin fasta files, and after the successful execution of BWA module the index database sequence files in fasta format.

Once more, we need to apply BWA for all bins per RNA sample (today we will complete RNA sample 37) and in order to do that we create a bash script

The folder "sam_files" contains the output of BWA, a .sam file for each bin.

# 16/5

* Lab 8

The last main analysis for this project was the phylogenetic placement of the bins. For this step, we will use a module called Phylophlan.

We create a folder called "phylogeny_phylophlan_results" and a sub-folder called "nsegata-phylophlan-1d174e34b2ae" (the name of the phylophlan executable). This folder already contains a number of folders such as, "input", "output", "data" and "taxcuration" along with some other files.

In order to run this analysis, we need the .faa files for each bin from our previous annotation results. So, we create a sub-folder by the name "metagenome" inside the "input" folder and we copy each .faa file from our bins in this folder. After this step, we create a bash script in order to execute the phylophlan module.

The folder "output" contains the results our analysis.

# 23/5

* Lab 9

Today we started by converting .sam files to .bam in the "folder mapping_bwa_results". We have to do this for 2 reason, firstly because sam files are very big and secondly if we want to run Htseq module we need to convert and sort them. Meanwhile, we executed bwa script for the 39 RNA sample.

Moreover, we have to prepare some things for running htseq. We edited (nucleotide sequence removed) and copied the .gff files from annotation folder to a newly created folder by the name "read_counting_htseq_results", and created a soft link with all the .bam files (sorted) in order to run the htseq module.

We create a bash script for Htseq module and an output folder for the results, which will contain the count reads for each .gff file
