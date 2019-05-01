# Lab 1 - 4/4

**Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/ 

**Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/RNA_untrimmed/

**Load module**
* module load fastqc

**Run fastqc**
* fastqc DNA_trimmed/* -o resutls/


# Lab 2 - 5/4

**Load module**
* module load trimmomatic

**Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/RNA_untrimmed/

**Bash Script for running Trimmomatic**

dir=/home/georg/genome_analysis/analyses/trimmomatic_results/RNA/RNA_untrimmed

out_dir=/home/georg/genome_analysis/analyses/trimmomatic_results/RNA/RNA_trim_resutls

java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE $dir/SRR4342139.1.fastq.gz $dir/SRR4342139.2.fastq.gz $out_dir/SRR4342139.1FP.fastq.gz $out_dir/SRR4342139.1FU.fastq.gz $out_dir/SRR4342139.2FP.fastq.gz $out_dir/SRR4342139.2UP.fastq.gz 
HEADCROP:15 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE $dir/SRR4342137.1.fastq.gz $dir/SRR4342137.2.fastq.gz $out_dir/SRR4342137.1FP.fastq.gz $out_dir/SRR4342137.1FU.fastq.gz $out_dir/SRR4342137.2FP.fastq.gz $out_dir/SRR4342137.2UP.fastq.gz 
HEADCROP:15 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

**Create soft link**
* ln -s /home/georg/genome_analysis/analyses/trimmomatic_results/RNA/RNA_trim_resutls RNA_trimmed

**Run fastqc**
* fastqc RNA_trimmed/* -o results/

**Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz

* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz

* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342133_1.paired.trimmed.fastq.gz

* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342133_2.paired.trimmed.fastq.gz

**Bash Script for running Assembly**

#!/bin/bash -l

#SBATCH -A g2019003

#SBATCH -p core

#SBATCH -n 2

#SBATCH -t 10:00:00

#SBATCH -J assembly_run

#SBATCH --mail-type=ALL

#SBATCH --mail-user g_nikiforos@hotmail.com

module load bioinfo-tools
module load megahit

megahit -1 SRR4342133_1.paired.trimmed.fastq.gz -2 SRR4342133_2.paired.trimmed.fastq.gz -o\
/home/georg/genome_analysis/analyses/assembly/DNA/assembly_results_2133

megahit -1 SRR4342129_1.paired.trimmed.fastq.gz -2 SRR4342129_2.paired.trimmed.fastq.gz -o\
/home/georg/genome_analysis/analyses/assembly/DNA/assembly_results_2129


# Lab 3 - 11/4

**Bash Script for running metaquast**

#!/bin/bash -l

#SBATCH -A g2019003

#SBATCH -p core

#SBATCH -n 2

#SBATCH -t 10:00:00

#SBATCH -J quast_run

#SBATCH --mail-type=ALL

#SBATCH --mail-user g_nikiforos@hotmail.com

module load bioinfo-tools

module load quast

metaquast.py -o /home/georg/genome_analysis/analyses/quast_results/2129 /home/georg/genome_analysis/analyses/assembly_results/DNA/assembly_results_2129/final.contigs.fa -1 SRR4342129_1.paired.trimmed.fastq.gz -2 SRR4342129_2.paired.trimmed.fastq.gz

metaquast.py -o /home/georg/genome_analysis/analyses/quast_results/2133 /home/georg/genome_analysis/analyses/assembly_results/DNA/assembly_results_2133/final.contigs.fa -1 SRR4342133_1.paired.trimmed.fastq.gz -2 SRR4342133_2.paired.trimmed.fastq.gz

# Lab 4 - 12/4

**Create soft link**
* ln -s  /home/georg/genome_analysis/analyses/assembly_results/DNA/assembly_results_2129/final.contigs.fa contigs_2129

* ln -s  /home/georg/genome_analysis/analyses/assembly_results/DNA/assembly_results_2133/final.contigs.fa contigs_2133

**Load module**
* module load MetaBat/2.12.1

**Run module**

* metabat -i contigs_2129 -o /home/georg/genome_analysis/analyses/binning_results/2129 -t 2
* metabat -i contigs_2133 -o /home/georg/genome_analysis/analyses/binning_results/2133 -t 2

# Lab 5 - 24/4

**Load module**
* module load CheckM/1.0.12

**Bash Script for running checkm**

#!/bin/bash -l

#SBATCH -A g2019003

#SBATCH -p core

#SBATCH -n 5

#SBATCH -t 04:00:00

#SBATCH -J checkm_run

#SBATCH --mail-type=ALL

#SBATCH --mail-user g_nikiforos@hotmail.com

module load bioinfo-tools

module load CheckM/1.0.12

checkm lineage_wf -t 5 -x fa --reduced_tree /home/georg/genome_analysis/analyses/binning_results/results_2133/home/georg/genome_analysis/analyses/binning_evaluation_results/binning_2129

checkm lineage_wf -t 5 -x fa --reduced_tree /home/georg/genome_analysis/analyses/binning_results/results_2133/home/georg/genome_analysis/analyses/binning_evaluation_results/binning_2133

