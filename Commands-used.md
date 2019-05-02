# Lab 1 - 4/4

**1. Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/ 

**2. Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/RNA_untrimmed/

**3. Load module**
* module load fastqc

**4. Run fastqc**
* fastqc DNA_trimmed/* -o resutls/

# Lab 2 - 5/4

**1. Load module**
* module load trimmomatic

**2. Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/RNA_untrimmed/

**3. Bash Script for running Trimmomatic**

**4. Create soft link**
* ln -s /home/georg/genome_analysis/analyses/trimmomatic_results/RNA/RNA_trim_resutls RNA_trimmed

**5. Run fastqc**
* fastqc RNA_trimmed/* -o results/

**6. Create soft link**
* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz

* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz

* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342133_1.paired.trimmed.fastq.gz

* ln -s /proj/g2019003/nobackup/private/4_Thrash_2017/DNA_trimmed/SRR4342133_2.paired.trimmed.fastq.gz

**7. Bash Script for running Assembly**

# Lab 3 - 11/4

**1. Load module**
* module load quast

**2. Bash Script for running metaquast**

# Lab 4 - 12/4

**1. Create soft link**
* ln -s  /home/georg/genome_analysis/analyses/assembly_results/DNA/assembly_results_2129/final.contigs.fa contigs_2129

* ln -s  /home/georg/genome_analysis/analyses/assembly_results/DNA/assembly_results_2133/final.contigs.fa contigs_2133

**2. Load module**
* module load MetaBat/2.12.1

**3. Run module**

* metabat -i contigs_2129 -o /home/georg/genome_analysis/analyses/binning_results/2129 -t 2
* metabat -i contigs_2133 -o /home/georg/genome_analysis/analyses/binning_results/2133 -t 2

# Lab 5 - 24/4

**1. Load module**
* module load CheckM/1.0.12

**2. Bash Script for running checkm**

# Lab 6 - 2/5

**1. Load module**
* module load prokka/1.12-12547ca

**2. Bash Script for running prokka**


