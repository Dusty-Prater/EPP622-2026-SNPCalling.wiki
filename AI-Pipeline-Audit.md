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

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.
I am surprised at how much of the script I am able to divine information out of, but I still do have a lot of questions and concerns I would want addressed before running it. 

First, in the assumption the model says it is assuming Illumni-like reads, but I don’t know what all that includes or doesn’t. For instance, would this work for data from the DNA Ball sequencing platform or would it work on rad-seq data from a fern with no reference genome. I appreciate the assumption given, but I would be concerned that this code could just be like our flow chart, a very generalized pipeline that might only work on a very specific sequencing type in a specific organism. 

Second, in the fastp section, it is adding a bunch of flags (e.g. `--cut_front --cut_tail `, `--cut_window_size 4 `, `--length_required 50 `) compared to what we did in class. I was able to piece together what some flags might be doing, like `--cut_mean_quality 20 ` is probably looking at phred scores. But I would be worried about running this and it cuts away too much data and we lose a lot of information.   
Third, and perhaps most important, I am looking through and I see a lot of what I am assuming are environmental variables (e.g. ${SAMPLE} , ${REF} ). I really don’t know what they are, how they work in the analysis, or where they come from.


> How specifically would you assess the results of this pipeline for accuracy?

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

> What is the value of learning about a computational genomics task before using AI for it — or is there none?