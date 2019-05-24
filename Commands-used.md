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

# Lab 5 - 24/4 - 25/4

**1. Bash Script for running checkm**

# Lab 6 - 2/5

**1. Bash Script for running prokka**

# Lab 7 - 7/5

**1. Copy all bin .fa files in the folder bin_and_index_**

*cp bin_1.fa ~/genome_analysis/analyses/mapping_bwa_results/bins_and_index/bin_and_index_1 -- Do this for all the bins from /home/georg/genome_analysis/analyses/bining_metabat_results/results

**2. Bash Script for running bwa_sample37**

# Lab 8 - 16/5

**1. Copy all .faa files from annotation_prokka_results -- For all bins in both archaea and bacteria folders**

*cp PROKKA_05102019.faa ~/genome_analysis/analyses/phylogeny_phylophlan_results/nsegata-phylophlan-1d174e34b2ae/input/metagenome/

**2. Rename the .faa files**

* mv PROKKA_05102019.faa abin_x.faa -- For archaea

* mv PROKKA_05102019.faa bbin_x.faa -- For bacteria

**3. Bash Script for running phylophlan**

# Lab 9 - 23/5

**1.Bash script to convert .sam files to .bam**

**2.Rename all files**

* rename _37.bam _rna_37.bam *.bam*

**3. Bash script for bwa_sample39**

**4.Rename all files**

* rename _39.bam _rna_39.bam *.bam*

**4. Bash script for sorting bam files**

**5. Edit .gff files - remove the nucleotide sequence**

**6. Copy .gff files to read_counting_htseq_results directory**

* cp PROKKA_05102019.gff ~/genome_analysis/analyses/read_counting_htseq_results/gff_files

**7. Rename the .gff files**

* mv PROKKA_05102019.faa abin_x.gff -- For archaea

* mv PROKKA_05102019.faa bbin_x.gff -- For bacteria

**8. Create soft link**
* ln -s  /home/georg/genome_analysis/analyses/mapping_bwa_results/bam_files bam_files

**9. Bash script for running htseq**


