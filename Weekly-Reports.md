# 1/4 - 5/4

* Lab 1

Today we started by creating a folder, with the name "genome_analysis", in which we will place all our data from the analyses. 

Our first task is to read the quality of the data by running the fastqc module. So, we created a folder to place the results called "fastqc_results", two sub-folders (DNA and RNA) and 2 soft links connecting our home directory to our raw DNA and RNA data.

Then we executed the fastqc command and got our results (The DNA is already trimmed, RNA isn't). We can see the quality difference between RNA and DNA results and in order to fix that, we need to use trimmomatic, a trimming software tool.

Due to some missing RNA files we couldn't continue, so it was time to call it a day.

* Lab 2

Today we had to continue our RNA quality control check from previous lab. 

We created a folder called "trimmomatic_results",a sub-folder (RNA) and a soft link pointing in the raw RNA data. We ran the trimmomatic module for the untrimmed RNA files. In order to do so, we created a bash script, which we executed twice (37_1 - 37_2, 39_1 - 39_2).

We created a new subfolder in the "fastqc_results" folder called "results_trim", a new soft link and we checked the quality with fastqc module again and we saw the quality improvement in our RNA trimmed files. 

Next step was the assembly. For that step we created and a new folder called "assembly_results",a sub-folder (DNA), four soft links pointing in the raw DNA data and a bash script which we executed twice (29_1 - 29_2, 33_1 - 33_2). The megahit module created two separate output folders with the results.

# 11/4 - 12/4

* Lab 3

Next step in our analysis is the evaluation of our assembly. In order to do so we create a folder by the name of "assembly_evaluation_quast_results" and two sub-folders ("2129","2133") for the output results. We load the quast module and we ran twice the script for the assembly evaluation.

* Lab 4

After the assembly evaluation, we are ready to proceed to the classification of contigs into different organisms, also known as binning. For this step we create a folder called "binning_metabat_results" and two sub-folders for the output results ("results_metabat_2129","results_metabat_2133"). Apart from this, we create two soft links pointing to the megahit results (assembly). We load the module metabat and we ran it twice.

