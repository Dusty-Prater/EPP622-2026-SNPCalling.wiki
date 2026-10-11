## Assignment Analysis - Questions to answer

Minimum one paragraph each.

## Question 1

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

## Question 2

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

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

This is the SNP from **NC_001148.4:31538**. 
<br clear="all">

### False Negatives


| chrom | pos | ref | alt | truth_gt | truth_zyg | hard | cause | called_gt | qual | dp | gq | depth_at_site |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NC_001133.9 | 160949 | G | A | 0/1 | het  | 0 | no_call  | NA | NA | NA | NA | NA |
| NC_001133.9 | 164538 | G | A | 1/1 | hom_alt | 0 | no_call | NA | NA | NA | NA | NA |


<img width="304" height="242" alt="image" src="https://github.com/user-attachments/assets/e2a969f9-a4b8-4f18-b12b-8378af90a775" alt="Description of the meme" width="400" align="right">

This is the SNP from **NC_001133.9:160949**. 
<br clear="all">




<img width="263" height="264" alt="image" src="https://github.com/user-attachments/assets/b780e762-e581-4f7d-b79c-1b89b6971a18" alt="Description of the meme" width="400" align="left">

This is the SNP from **NC_001133.9:164538**. 
<br clear="all">
