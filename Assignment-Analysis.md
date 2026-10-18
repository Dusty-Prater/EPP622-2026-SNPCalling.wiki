## Assignment Analysis - Questions to answer

Minimum one paragraph each.

## Question 1

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?


Samples A, B, and D all had similar read counts, more than 1.5 million after filtering, while sample B had around 300 thousand after filtering. Read quality in samples A, B, and C had mean quality phred scores of 35. Sample D was flagged for low quality, and had an average phred score of 33 for the first ten base pairs then drops in quality at a rate of roughly 5 phred points per 5 base pairs, ending with an average score of ~13. 

For SNP calling, we are interested in finding SNPs, and our ability to find them is tied to the amount of evidence we can pull from the genome and how trustworthy that evidence is. 

Read Count is one aspect of evidence.  It broadly tells us how many times we have sampled the genome for information. The more reads we have, the more we have sampled the genome 
* either at new sites (coverage of the genome) 
* or at sampled sites (read depth, makes us feel confident in what nucleotides are actually present) 
If we have a high read count, we can feel pretty okay about our sampling effort (although it is worth checking on coverage and depth specifically. If it is low, like in our Sample B, then we might feel concerned about our sampling effort (we could be less likely to find SNPs). 

Read quality is a measure of how trustworthy that evidence is. If the read quality is high, then we can feel pretty good about the read (the sequencing machine correctly ID’d the base). However, if the read quality is low, then we would be suspicious if our read reports the presence or absence of a SNP (could be a sequencing error). For example, Sample D has low quality issues, even though it sampled a lot of the genome, we might be more skeptical of what those reads say. 

In sum, to feel good about our SNP calling analysis, we want to have good sampling of the genome (read count) and to feel good about the quality of our sampling (read quality). 


## Question 2

> What are the relative merits and drawbacks of filtering? Interpret the [above chart](https://github.com/Dusty-Prater/EPP622-2026-SNPCalling/wiki/SNP-Calling-Code-and-Results#results-4) in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

From the table, it looks like all our filtering removed the false positives (got rid of SNPs that weren't "real" SNPs relative to the truth data set). Specifically, the gentle filtering seemed to get rid of all the False Positives with the exception of Sample D, which had one remaining. Filtering also threw out some useful SNPs (the True Positives); the strict filtering seemed to throw out the most (~100 SNPs). 

With this in mind, it seems like filtering is a good idea if you have low quality reads; just get rid out the reads that don't pass a certain quality filter, so you can feel pretty good about your down stream analysis. Filtering might want to be reconsidered (or at the very least relaxed) if you have low coverage; if you have few reads to begin with, then you could throw out the little useful information you have.  

## Question 3

> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

To get started, I downloaded the following files and uploaded them to the track viewer in `JBrowse`. For all images of JBrowse, the first track shows both strands of DNA and the three potential reading frames for each strand, the second tract shows data from the VCF file, and the third track show the reads (via BAM files) for Sample B. 

```bash
scp sphinx:/lustre/isaac24/proj/UTK0505/dprater6/test_2/raw_data/reference_files/sacCer3.fa .
scp sphinx:/lustre/isaac24/proj/UTK0505/dprater6/test_2/raw_data/reference_files/sacCer3.fa.fai .
scp sphinx:/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/06_evaluation/test_2_data.raw.vcf.gz .
scp sphinx:/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/04_variant_calling_bcftools/Sample_B.sorted* .
```

### False Positives

For my False Positives, I picked the first and second to-last records of **Sample B** using `nano Sample_B_raw_false_positives.tsv`. This is the raw vcf before any filtering. I picked this sample as it had the most false positives. 

| **chrom** | **pos** | **ref** | **alt** | **called_gt** | **qual** | **dp** | **gq** | **filter** |
|---|---|---|---|---|---|---|---|---|
| NC_001136.10 | 139214 | T | A | 0/1 | 3.4 | 6 | NA | . |
| NC_001148.4 | 31538 | A | C | 0/1 | 4.2  | 1 | NA | . |



<img src="https://github.com/user-attachments/assets/eafb8e79-97c1-46f0-a878-20f3603991f9" alt="Description of the meme" width="400" align="right">

This is the SNP from **NC_001136.10:139,214**. From the table, it looks like we called it as a heterozygote, since it is a false positive, that means it is likely a homozygote at this SNP location (in reality). From the table and visualized in Jbrowse, we can see that there were only six reads covered at this site, with 4 of them reporting a T and 2 reporting an A. We can also see a low quality call of 3.4. If you click on each of the reads at this site, it shows that all the reads with T's had a "match" while the reads with A's showed a "mismatch".  

With this, I think we called it as a heterozygote due to the presence of A's and T's, but there were very few reads at this site and had very low quality. Even with our **gentle** filtering, we removed this SNP from the data set. 

<br clear="all">


<img width="317" height="206" alt="image" src="https://github.com/user-attachments/assets/a7eee3bb-f92a-473b-9902-c05111f9d3ec" alt="Description of the meme" width="400" align="left">

This is the SNP from **NC_001148.4:31538**. From the table, it looks like we called it as a heterozygote, since it is a false positive, that means it is likely a homozygote at this SNP location (in reality). From the table and visualized in Jbrowse, we can see that there was only **one** read from this locus, and this read reported a C with a low quality score too. 

I am not sure how it came to the conclusion it was a heterozygote (maybe just a quirk of the software and the bad quality and single read?), but our gentle filtering was able to remove it. 


<br clear="all">

### False Negatives


| chrom | pos | ref | alt | truth_gt | truth_zyg | hard | cause | called_gt | qual | dp | gq | depth_at_site |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NC_001133.9 | 160949 | G | A | 0/1 | het  | 0 | no_call  | NA | NA | NA | NA | NA |
| NC_001133.9 | 164538 | G | A | 1/1 | hom_alt | 0 | no_call | NA | NA | NA | NA | NA |


<img width="304" height="242" alt="image" src="https://github.com/user-attachments/assets/e2a969f9-a4b8-4f18-b12b-8378af90a775" alt="Description of the meme" width="400" align="right">

This is the SNP from **NC_001133.9:160949**. From the Jbrowse, it looks like we got four reads and all of them reported a G. So we called this a Homozygous G SNP. From the table output, it looks like this was actually a heterozygous GA SNP, so our false negative makes sense. 

I wasn’t able to find the quality values for these reads, so I can’t say if that impacted out incorrect SNP calling. However, the low read count isn’t helping us out here. 

<br clear="all">




<img width="263" height="264" alt="image" src="https://github.com/user-attachments/assets/b780e762-e581-4f7d-b79c-1b89b6971a18" alt="Description of the meme" width="400" align="left">

This is the SNP from **NC_001133.9:164538**. From Jbrowse, we only got one read and it had a G at this locus. The table says that this was supposed to be homozygous AA, so I am guessing I called it something other than that. Based on my other result that had one read reported it as homozygous, maybe I called it as homozygous GG. 

I still can’t find any quality values for this read, so I can only really say that the single read was detrimental to our SNP finding ability. 


<br clear="all">
