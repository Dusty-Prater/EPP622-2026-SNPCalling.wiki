## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

## Question 3

> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

For my False Positives, I picked the first two records of `nano Sample_B_raw_false_positives.tsv`. This is the raw vcf before any filtering. I picked it as it had the most false positives. 

| **chrom** | **pos** | **ref** | **alt** | **called_gt** | **qual** | **dp** | **gq** | **filter** |
|---|---|---|---|---|---|---|---|---|
| NC_001136.10 | 139214 | T | A | 0/1 | 3.4 | 6 | NA | . |
| NC_001136.10 | 801924 | T | C | 0/1 | 7.1  | 5 | NA | . |



<img src="https://github.com/user-attachments/assets/eafb8e79-97c1-46f0-a878-20f3603991f9" alt="Description of the meme" width="400" align="right">

Your text goes here. The meme will appear on the right,
and this text will wrap alongside it.

You can include additional paragraphs here, too.

<br clear="all">

## Next section

This content will start below the image.