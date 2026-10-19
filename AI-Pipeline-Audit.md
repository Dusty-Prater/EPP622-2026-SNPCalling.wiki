## Prompt and Output

This is an evaluation of the pipeline you generated at the beginning of the learning module. 

Model used: UT Verse gpt-5.2 

Date generated: September, 16, 2026

Exact prompt: Write a complete short-read SNP calling pipeline in a pdf for a haploid fungal 
genome, starting from paired FASTQ and ending at a filtered VCF. 

Output: [DRP_AI_Pipeline_Assignment.pdf](https://github.com/user-attachments/files/33256784/DRP_AI_Pipeline_Assignment.pdf)

## Responses 

Minimum one paragraph each.

> Three things it got right.

I was pretty impressed with how "good" this code was. I was expecting a bunch of random/inapplicable tools, a lot of convoluted code, and a lot of little things missed. 

The first thing that it got right was the tools/softwares it utilized. Out of the seven tools it utilized, it picked six that we also used in class (`fastqc`, `multiqc`, `fastp`, `bwa-mem2`, `samtools`, `bcftools`). The other tool it used `picard`; it also said it was optional.   

The second thing that it got right was the alignment code. From class, I saw that the AI prompt used there made some crazy complex code, but this time, it made something relatively simple and straight forward. 

```bash
mkdir -p align bwa-mem2 mem -t ${THREADS} ${REF} \
trim/${SAMPLE}.trim_R1.fastq.gz trim/${SAMPLE}.trim_R2.fastq.gz \ |
samtools sort -@ ${THREADS} -o align/${SAMPLE}.sorted.bam
```
Similarly, it looks like the final "One-shot Script" is relatively compact and space efficient, especially relative to mine that has a lot of notes and checks. 

The third thing I thought it would have messed up is remembering that the samples are haploid. In my past experience dabbling with AI, it often forgets little things (like the structure of data frames or certain commands). But this time, it was able to remember it was haploid and add that information  to the commands where necessary (e.g. `--ploidy 1` in `bcftools call`). 

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.

I am surprised at how much of the script I am able to divine information out of, but I still do have a lot of questions and concerns I would want addressed before running it. 

First, in the assumption the model says it is assuming Illumni-like reads, but I don’t know what all that includes or doesn’t. For instance, would this work for data from the DNA Ball sequencing platform or would it work on rad-seq data from a fern with no reference genome. I appreciate the assumption given, but I would be concerned that this code could just be like our flow chart, a very generalized pipeline that might only work on a very specific sequencing type in a specific organism. 

Second, in the fastp section, it is adding a bunch of flags (e.g. `--cut_front --cut_tail `, `--cut_window_size 4 `, `--length_required 50 `) compared to what we did in class. I was able to piece together what some flags might be doing, like `--cut_mean_quality 20 ` is probably looking at phred scores. But I would be worried about running this and it cuts away too much data and we lose a lot of information. There was also a metric called `ALT fraction`, and I really don't know what it is about.   

Third, and perhaps most important, I am looking through and I see a lot of what I am assuming are environmental variables (e.g. ${SAMPLE} , ${REF} ). I really don’t know what they are, how they work in the analysis, or where they come from. Like I see we are assigning our reference genome to this variable `REF=ref/ref.fa`, but how is it doing it? Like is it just making a path or is it making a copy of our reference genome? 


> How specifically would you assess the results of this pipeline for accuracy?

Before running any accuracy tests, I would want to see if it actually worked first. I would probably take one sample and use it in the pipeline, so we can quickly see if it runs on it or breaks after the second step. 

For accuracy (its ability to correctly identify SNPs), I think I would start by taking a simulated data set (like the one we have) and running the pipeline we have been using vs the one AI made. Then we could take that python script and get a table, like the one below. We could then eyeball the results and see if they are comparable or different (if we wanted to put a number on it, we could run it as a preliminary chi-square test). I also just learned about the [McNemar's test](https://en.wikipedia.org/wiki/McNemar%27s_test), which might be more appropriate (but I am still figuring out what it is).

|  | True Positive | False Positive | True Negative | False Negative |
|---|---|---|---|---|
| Human | X | X | X | X |
| AI | X | X | X | X |

 If you wanted to be super thorough, you could make a few different simulated data sets and feed them into both of the pipelines, record the same information above for each pipeline, convert it into metrics of specificity, sensitivity, and accuracy (number of true positives found out of total true positives), then run some two-sample t-tests and see if you find a significant difference on any of the metrics (e.g. the AI pipeline was more specific than the human pipeline but had bad sensitivity).  

Since the pipelines are so similar, I would be surprised if there was a difference in the two pipeline's final results. 



> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

I think that the biggest thing that the labs taught me that was useful for analyzing the code is the overall pipeline/goal of each step and what good code "should" look like. 

I think that there were three big things that the labs taught me that was useful for analyzing the code, the overall pipeline/goal of each step, what "good code" should look like, and how to read code. 

First, having [this image](https://github.com/mestato/EPP622_2026/wiki#module-2-grading) in mind, I was able to read through the code and follow the logic. I was able to walk into the code and know what should be happening and general things to look for (e.g. alignment needs the reference and the sample reads, bcftools is a common tool for finding and recording variants, etc.). I think this is just how my mind works; I like having a map and a general lay of the land for all things in life. 

The second thing that was very helpful from the labs was having Meg model what good code should look like (simple and step-wise: making sure every step works before hand). 


> What is the value of learning about a computational genomics task before using AI for it — or is there none?

----
[[https://img2.timeinc.net/people/i/2015/gallery/spock-quotes/spock-4a-660.jpg]]