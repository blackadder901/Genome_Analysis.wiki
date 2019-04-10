# 1/4 - 5/4

* Lab 1

Today we started by creating a folder, with the name "genome_analysis", in which we will place all our data from the analyses. Our first analysis is to read the quality of our data by running the fastqc module. In order to do that, we created 2 soft links, connecting our home directory to our raw DNA and RNA data. Then we executed the fastqc command and got our results (The DNA is already trimmed, RNA isn't). Due to some missing RNA files we couldn't continue, so it was time to call it a day.

* Lab 2

Today we had to continue our RNA quality control check from previous lab. So, we ran the trimmomatic module for the untrimmed RNA files. In order to do so, we created a bash script, which we executed twice. We checked the quality with fastqc module again and we saw the quality improvement in our RNA trimmed files. Next step is the assembly. For that step we create and a new folder 

