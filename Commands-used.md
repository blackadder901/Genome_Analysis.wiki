# Lab 1 - 4/4

**Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/ 

**Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/RNA_untrimmed/ --> Soft link

**Load module**
* load module fastqc

**Run fastqc**
* fastqc DNA_trimmed/* -o resutls/


# Lab 2 - 5/4

**Load module**
* load module trimmomatic

**Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/RNA_untrimmed/ --> Soft link

**Bash Script for running Trimmomatic**

dir =...
                               
out_dir =...

java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE $dir/"input_file1" $dir/"input_file2" $out_dir/"output_file1_FP"\ 
$out_dir/"output_file1_FU" $out_dir/"output_file2_FP" $out_dir/"output_file2_FU"\
HEADCROP:15 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

**Create soft link**
* ln -s /home/georg/genome_analysis/analyses/trimmomatic_results/RNA/RNA_trim_resutls RNA_trimmed

**Run fastqc**
* fastqc RNA_trimmed/* -o results/

**Bash Script for running Assembly**

#!/bin/bash -l

#SBATCH -A g2019003

#SBATCH -p core

#SBATCH -n 2

#SBATCH -t 10:00:00

#SBATCH -J assembly_second_run

#SBATCH --mail-type=ALL

#SBATCH --mail-user mail_example@hotmail.com

module load bioinfo-tools
module load megahit

megahit -1 input_1.paired.trimmed.fastq.gz -2 input_2.paired.trimmed.fastq.gz -o /output_directory
