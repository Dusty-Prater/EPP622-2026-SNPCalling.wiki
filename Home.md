# Lab Notebook Wiki — Template

**Instructions:** Copy each the template to your own github wiki. You are welcome to break into multiple pages if that makes it easier for you, just keep all the sections.

**Every command must be copy-pasteable and complete.** Not `ran fastp on the samples`. The actual command, with the actual arguments, in a formatted code block.

**Each command needs a comment.** What are you running and why? No need to be too long, but something like "Running FastQC to check the quality of the reads."

Your Name: Dusty Prater

Server: Sphinx

Repository URL: https://github.com/Dusty-Prater/EPP622-2026-SNPCalling/wiki

## Setup

Create directory and symbolically link provided files. 

I first made a directory to keep this analysis separate from what we have done in-class, and then mirrored the structure of keeping the raw data separate from the analysis.  

```bash
mkdir test_2/
cd test_2/
mkdir raw_data/ analysis/
```

Now, let's get our data into our `raw_data/` folder. I want to keep the reference files separate from my raw reads. 

```bash
cd raw_data/
mkdir reference_files/ raw_reads/
```

Now, let's make a quick sh file to symbolically link all our files to their appropriate area. 

```bash
cd reference_files/
nano link_data.sh
```

Inside our `link_data.sh` lets use this script. I tested it by just running the `echo` line, and after I saw it worked as I wanted, I just added the `ln -s` line.  

```bash
for filename in /lustre/isaac24/proj/UTK0505/test2/ref/*
do 
echo $filename
ln -s $filename .
done
```
And then we run the file. 

```bash
bash link_data.sh
```
And it worked. We can see all out files in this folder using the `ls` command. 

```bash
link_data.sh  sacCer3.fa.0123  sacCer3.fa.ann          sacCer3.fa.fai
sacCer3.fa    sacCer3.fa.amb   sacCer3.fa.bwt.2bit.64  sacCer3.fa.pac
```

Now, we can use the same logic on our raw reads. 

```bash
cd ../raw_reads/
nano link_data.sh
```

Our script is slightly different since we have the same file type. 

```bash
for filename in /lustre/isaac24/proj/UTK0505/test2/reads/*fastq.gz
do 
echo $filename
ln -s $filename .
done
```
And we just run this file ...  

```bash
bash link_data.sh
ls
```
and it works!

```bash
Sample_A_R1.fastq.gz  Sample_B_R1.fastq.gz  Sample_C_R1.fastq.gz  Sample_D_R1.fastq.gz  link_data.sh
Sample_A_R2.fastq.gz  Sample_B_R2.fastq.gz  Sample_C_R2.fastq.gz  Sample_D_R2.fastq.gz
```

And now I am just going to set up the main folders for our analysis. I may have to come back and add a few more folders later on, but for now, each step in the exam is getting its own folder in `analysis/`. 

```bash
cd ../../analysis/
mkdir 01_FastQC_raw_reads 02_fastp 03_alignment_bwa-mem2_and_samtools 04_variant_calling_bcftools 05_filtering_bcftools
```


## Step 1: Quality Control (FastQC + MultiQC)

Okay our first thing to do is to get some baseline statistics about our raw sample reads. We are going to use FastQC to run the stats and then MultiQC to summarize and visualize the results. To use these softwares, I will be using the `snps` conda environment from class. To activate it, I used the command `conda activate snps`. Now that it is has been activated, let's get into our first folder, link our data, and get a bash script working (starting from the `analysis` folder). 

### Commands

```
cd 01_FastQC_raw_reads/
nano link_data.sh
```
I feel like there is a smoother way to do this, but this is the script I made. 

```bash
for filename in ../../raw_data/raw_reads/*fastq.gz
do
echo $filename
ln -s $filename
done
```
And it worked (use `ls -lh`). 

```bash
total 4.0K
lrwxrwxrwx 1 dprater6 isaac2846 45 Sep 30 11:08 Sample_A_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_A_R1.fastq.gz
lrwxrwxrwx 1 dprater6 isaac2846 45 Sep 30 11:08 Sample_A_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_A_R2.fastq.gz
lrwxrwxrwx 1 dprater6 isaac2846 45 Sep 30 11:08 Sample_B_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_B_R1.fastq.gz
lrwxrwxrwx 1 dprater6 isaac2846 45 Sep 30 11:08 Sample_B_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_B_R2.fastq.gz
lrwxrwxrwx 1 dprater6 isaac2846 45 Sep 30 11:08 Sample_C_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_C_R1.fastq.gz
lrwxrwxrwx 1 dprater6 isaac2846 45 Sep 30 11:08 Sample_C_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_C_R2.fastq.gz
lrwxrwxrwx 1 dprater6 isaac2846 45 Sep 30 11:08 Sample_D_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_D_R1.fastq.gz
lrwxrwxrwx 1 dprater6 isaac2846 45 Sep 30 11:08 Sample_D_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_D_R2.fastq.gz
-rw-r--r-- 1 dprater6 isaac2846 91 Sep 30 11:08 link_data.sh
```



MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `_______`

One sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free. Label each sample below with its quality issues.
For each sample, report R1 + R2.

| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | \- | \- | \- |
| B | \- | \- | \- |
| C | \- | \- | \- |
| D | \- | \- | \- |

## Step 2: Read Trimming and Filtering (fastp)

WARNING: Because these reads are simulated, fastp fails to identify that they need poly-G tail trimming. Turn that on with a flag.

ADVICE: Its easier to compare the reads pre and post trimming if you run multiqc on the results of fastqc of the trimmed files (and do not use the .json files from fastp).

### Commands

Comments 

```
commands
```

MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `_______`

For each sample, report R1 + R2. Use the reference genome size above to calculate coverage.

| Sample | Reads before | Reads after | Mean length before | Mean length after |
| --- | --- | --- | --- | --- |
| A | \- | \- | \- | \- |
| B | \- | \- | \- | \- |
| C | \- | \- | \- | \- |
| D | \- | \- | \- | \- |

## Step 3: Alignment (bwa-mem2 + samtools)

### Commands
Comments 

```
commands
```


### Results

MultiQC report path and name: `_______`

| Sample | % mapped | % properly paired | Mean depth |
| --- | --- | --- | --- |
| A | \- | \- | \- |
| B | \- | \- | \- |
| C | \- | \- | \- |
| D | \- | \- | \- |

## Step 4: Variant Calling (bcftools mpileup + call)

### Commands

Comments 

```
commands
```

### Results

bcftools stats report path and name: `_______`

## Step 5: Filtering (bcftools filter)

### Commands

I am going to try a gentle filtering and more stingent filtering. (WARNING: These are different filters than what we have seen in class.)

Gentle: exclude variants with a QUAL less than 20 or less than 5 total read depth across all samples.

Stringent: exclude variants with a QUAL less than 30 or less than 10 total read depth across all samples or a site level mapping quality (root mean square) of less than 40

```bash
#filtering gentle
#filtering stringent
```

```bash
# bcftools stats on gentle
# bcftools stats on stringent
```

### Results

bcftools stats report path and name for gentle filtering: `_______`

bcftools stats report path and name: for stringent filtering: `_______`

| VCF | number of SNPs |
| --- | --- |
| raw | \- |
| gentle | \- |
| stringent | \- |

## Step 6: Evaluation Against the Truth Set

### Commands

Link to the provided evaluate_snps_v4.py and truth_snps.vcf. Find the precision, recall and F1 for gently filtered and stringently filtered SNP sets.

Example of how to run evaluate_snps_v4.py:

```bash
python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls <yourvcffile> \
    --all-samples --tag strict --outdir outdir
```

```
code
```

## Directory structure

From `this folder` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:
```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | \- | \- | \- | \- | \- | \- |
| A | gentle | \- | \- | \- | \- | \- | \- |
| A | strict | \- | \- | \- | \- | \- | \- |
| B | raw | \- | \- | \- | \- | \- | \- |
| B | gentle | \- | \- | \- | \- | \- | \- |
| B | strict | \- | \- | \- | \- | \- | \- |
| C | raw | \- | \- | \- | \- | \- | \- |
| C | gentle | \- | \- | \- | \- | \- | \- |
| C | strict | \- | \- | \- | \- | \- | \- |
| D | raw | \- | \- | \- | \- | \- | \- |
| D | gentle | \- | \- | \- | \- | \- | \- |
| D | strict | \- | \- | \- | \- | \- | \- |

## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used: UT Verse gpt-5.2 

Date generated: September, 16, 2026

Exact prompt: Write a complete short-read SNP calling pipeline in a pdf for a haploid fungal 
genome, starting from paired FASTQ and ending at a filtered VCF. 


Minimum one paragraph each.

> Three things it got right.

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.
I am surprised at how much of the script I am able to divine information out of, but I still do have a lot of questions and concerns I would want addressed before running it. 

First, in the assumption the model says it is assuming Illumni-like reads, but I don’t know what all that includes or doesn’t. For instance, would this work for data from the DNA Ball sequencing platform or would it work on rad-seq data from a fern with no reference genome. I appreciate the assumption given, but I would be concerned that this code could just be like our flow chart, a very generalized pipeline that might only work on a very specific sequencing type in a specific organism. 

Second, in the fastp section, it is adding a bunch of flags (e.g. `--cut_front --cut_tail `, `--cut_window_size 4 `, `--length_required 50 `) compared to what we did in class. I was able to piece together what some flags might be doing, like `--cut_mean_quality 20 ` is probably looking at phred scores. But I would be worried about running this and it cuts away too much data and we lose a lot of information.   
Third, and perhaps most important, I am looking through and I see a lot of what I am assuming are environmental variables (e.g. ${SAMPLE} , ${REF} ). I really don’t know what they are, how they work in the analysis, or where they come from.


> How specifically would you assess the results of this pipeline for accuracy?

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

> What is the value of learning about a computational genomics task before using AI for it — or is there none?