# Lab 1 - 4/4

**1. Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/ 

**2. Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/RNA_untrimmed/

**3. Load module**
* module load fastqc

**4. Run fastqc**
* fastqc DNA_trimmed/* -o DNA/

**5. Run fastqc**
* fastqc DNA_trimmed/* -o RNA/results_untrim

**6. Load module**
* module load trimmomatic

**7. Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/RNA_untrimmed/

**8. Bash Script for running Trimmomatic**

**9. Create soft link**
* ln -s /home/georg/genome_analysis/analyses/fastqc_trimmomatic_results/trimmomatic_results/RNA/RNA_trim_resutls RNA_trimmed

**10. Run fastqc**
* fastqc RNA_trimmed/* -o RNA/results_trim/

# Lab 2 - 5/4

**1. Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz

* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz

* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342133_1.paired.trimmed.fastq.gz

* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342133_2.paired.trimmed.fastq.gz

**2. Bash Script for running Assembly**

# Lab 3 - 11/4

**1. Bash Script for running metaquast**

# Lab 4 - 12/4

**1. Create soft link**
* ln -s  /home/georg/genome_analysis/analyses/assembly_megahit_results/results assembly_contigs

**2. Bash Script for running metabat**

# Lab 5 - 24/4

**1. Load module**
* module load CheckM/1.0.12

**2. Bash Script for running checkm**

# Lab 6 - 2/5

**1. Load module**
* module load prokka/1.12-12547ca

**2. Bash Script for running prokka**


