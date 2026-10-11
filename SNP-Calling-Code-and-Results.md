

## Lab Notebook Information

* Dusty Prater
* Server: Sphinx
* Repository URL: https://github.com/Dusty-Prater/EPP622-2026-SNPCalling/wiki
* Working Directory: `/lustre/isaac24/proj/UTK0505/dprater6/test_2`


<img width="317" height="206" alt="image" src="https://private-user-images.githubusercontent.com/508122/658997272-6e359f2b-0114-49b7-bd6e-d48c6ffb41f6.jpg?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTE3NDgyNjgsIm5iZiI6MTc5MTc0Nzk2OCwicGF0aCI6Ii81MDgxMjIvNjU4OTk3MjcyLTZlMzU5ZjJiLTAxMTQtNDliNy1iZDZlLWQ0OGM2ZmZiNDFmNi5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMDExJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTAxMVQxOTQ2MDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02NjMwMWFiM2E3OTgyNGY0ZWM2OGIzNzczZjAxZjkwYWZkMzQyOGRiOTkxYTBkZmU5YjIyMWNmNTkwZGQzZDNmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZqcGVnIn0.yGbHNt0ObE001Z6jPlbLnpTystB5EIoYNhvS4jRdhX4" alt="Description of the meme" width="400" align="left">

The goal of this pipeline is to take our raw sequence files (4 sets of simulated, Illumina reads from the *Saccharomyces cerevisiae* genome- treated as a [diploid](https://en.wikipedia.org/wiki/Saccharomyces_cerevisiae#Life_cycle)) and end up with a VCF file (a raw, gently, and stringently filtered versions). We are using the pipeline illustrated to the left. Once we have our VCF files, we will use a python script to compare our results to the simulated truth. We know that our samples vary in quality: one sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free.

> *"The warnings come after the spells."*
I found this pipeline to be quite easy to work with and had very few problems getting it to run. It does have it's limitations though. If you are dealing with an organism with a big reference genome (i.e. anything in the fern or salamander range or anything with chromosomes longer than 2GB) or an organism without a reference genome, then this won't work (specifically bwa-mem2). However, the other tools should work just fine. 

<br clear="all">


## Setup
### Directories and Files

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
And it worked. We can see all out files in this folder using the `ls` command. Note: the reference genome is `sacCer3.fa`, which originated from [here](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000146045.2/).  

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

And now I am just going to set up the main folders for our analysis. Each step in the exam is getting its own folder in `analysis/`. 

```bash
cd ../../analysis/
mkdir 01_FastQC_raw_reads 02_fastp 03_alignment_bwa-mem2_and_samtools 04_variant_calling_bcftools 05_filtering_bcftools 06_evaluation/
```


### Conda Environment

For this analysis, I will be using the `snps` conda environment from class. To activate it, I used the command `conda activate snps`. It was created using [this tutorial](https://github.com/mestato/EPP622_2026/wiki/Module-2.1---project-set-up%2C-conda%2C-fastqc%2C-multiqc#miniconda-set-up) and [this step](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000146045.2/) for installing `bcftools`. Make sure you are installing `bcftools`, while in your snps environment. 

Here are all the software versions for this conda environment. 

```bash
# packages in environment at /lustre/isaac24/scratch/dprater6/miniconda3/envs/snps:
#
# Name                       Version          Build                 Channel
_openmp_mutex                4.5              20_gnu                conda-forge
_python_abi3_support         1.0              hd8ed1ab_3            conda-forge
alsa-lib                     1.2.16.1         h7cc23a3_1            conda-forge
annotated-types              0.8.0            pyhd8ed1ab_0          conda-forge
attrs                        26.1.0           pyhcf101f3_0          conda-forge
backports.zstd               1.7.0            py314h680f03e_1       conda-forge
bcftools                     1.24             h118bc1c_2            bioconda
brotli-python                1.2.0            py314hcd2bdb6_4       conda-forge
bwa-mem2                     2.3              he70b90d_0            bioconda
bzip2                        1.0.8            hda65f42_10           conda-forge
c-ares                       1.34.8           hebe6cf0_2            conda-forge
ca-certificates              2026.7.22        hbd8a1cb_0            conda-forge
cairo                        1.18.4           h3c89d7e_3            conda-forge
certifi                      2026.7.22        pyhd8ed1ab_0          conda-forge
charset-normalizer           3.5.1            pyhd8ed1ab_0          conda-forge
click                        8.5.0            pyh5ded981_0          conda-forge
coloredlogs                  15.0.1           pyhd8ed1ab_4          conda-forge
colormath                    3.0.0            pyhd8ed1ab_4          conda-forge
cpython                      3.14.7           py314hd8ed1ab_106     conda-forge
expat                        2.8.1            hecca717_1            conda-forge
fastp                        1.3.7            h43da1c4_0            bioconda
fastqc                       0.12.1           hdfd78af_0            bioconda
font-ttf-dejavu-sans-mono    2.37             hab24e00_0            conda-forge
font-ttf-inconsolata         3.000            h77eed37_0            conda-forge
font-ttf-source-code-pro     2.038            h77eed37_0            conda-forge
font-ttf-ubuntu              0.83             h77eed37_3            conda-forge
fontconfig                   2.18.3           h4db4eae_1            conda-forge
fonts-conda-ecosystem        1                0                     conda-forge
fonts-conda-forge            1                hc364b38_1            conda-forge
giflib                       6.1.3            hebe6cf0_2            conda-forge
graphite2                    1.3.15           h54a6638_1            conda-forge
gsl                          2.6              he838d99_2            conda-forge
h2                           4.4.1            pyhcf101f3_0          conda-forge
hpack                        4.2.0            pyhd8ed1ab_0          conda-forge
htslib                       1.24             ha79157c_0            bioconda
humanfriendly                10.0             pyh707e725_8          conda-forge
humanize                     4.16.0           pyhd8ed1ab_0          conda-forge
hyperframe                   6.1.0            pyhd8ed1ab_0          conda-forge
icu                          78.3             py310h44b86e0_2       conda-forge
idna                         3.19             pyhcf101f3_0          conda-forge
importlib-metadata           9.0.1            pyhcf101f3_0          conda-forge
isa-l                        2.32.1           hb03c661_0            conda-forge
jinja2                       3.1.6            pyhcf101f3_1          conda-forge
jsonschema                   4.26.0           pyhcf101f3_1          conda-forge
jsonschema-specifications    2025.9.1         pyhcf101f3_0          conda-forge
kaleido-core                 0.2.1            h3644ca4_0            conda-forge
keyutils                     1.6.3            h7cc23a3_1            conda-forge
krb5                         1.22.2           hbc21106_2            conda-forge
lcms2                        2.19.1           h9073bf1_3            conda-forge
ld_impl_linux-64             2.46.1           default_hbd61a6d_102  conda-forge
lerc                         4.2.0            hdb68285_0            conda-forge
libblas                      3.11.0           11_h4a7cf45_openblas  conda-forge
libcblas                     3.11.0           11_h0358290_openblas  conda-forge
libcups                      2.3.3            h7a8fb5f_6            conda-forge
libcurl                      8.22.0           ha042cf0_0            conda-forge
libdeflate                   1.25             hd45a770_1            conda-forge
libedit                      3.1.20250104     pl5321h373387f_1      conda-forge
libev                        4.33             h280c20c_3            conda-forge
libexpat                     2.8.1            hecca717_1            conda-forge
libffi                       3.7.0            h81df57d_1            conda-forge
libfreetype                  2.14.3           ha770c72_2            conda-forge
libfreetype6                 2.14.3           h5e6c136_2            conda-forge
libgcc                       16.2.0           ha9f2e26_4            conda-forge
libgcc-ng                    16.2.0           h69a702a_4            conda-forge
libgfortran                  16.2.0           h69a702a_4            conda-forge
libgfortran5                 16.2.0           h6b99dfc_4            conda-forge
libglib                      2.88.3           h569388d_4            conda-forge
libgomp                      16.2.0           he0feb66_4            conda-forge
libharfbuzz                  14.4.0           h23af247_1            conda-forge
libhwy                       1.3.0            h4c17acf_1            conda-forge
libiconv                     1.18             h0cb94f2_3            conda-forge
libjpeg-turbo                3.2.0            hb03c661_1            conda-forge
liblapack                    3.11.0           11_h47877c9_openblas  conda-forge
liblzma                      5.8.3            hb03c661_1            conda-forge
libmpdec                     4.0.0            hb03c661_2            conda-forge
libnghttp2                   1.68.1           h74cf4be_1            conda-forge
libopenblas                  0.3.34           pthreads_hcf972fe_1   conda-forge
libpng                       1.6.58           h922cc85_1            conda-forge
libpsl                       0.23.1           hd9e3e90_1            conda-forge
libpython                    3.14.7           hdc7f604_106_cp314    conda-forge
libsqlite                    3.53.4           h13e7031_1            conda-forge
libssh2                      1.11.1           h6154650_1            conda-forge
libstdcxx                    16.2.0           h934c35e_4            conda-forge
libstdcxx-ng                 16.2.0           hdf11a46_4            conda-forge
libtiff                      4.7.2            hcc2c06a_1            conda-forge
libuuid                      2.42.3           hcfc3c73_0            conda-forge
libwebp-base                 1.6.0            hd42ef1d_1            conda-forge
libxcb                       1.17.0           hb83e432_2            conda-forge
libxcrypt                    4.4.38           h280c20c_0            conda-forge
libzlib                      1.3.2            h25fd6f3_3            conda-forge
markdown                     3.10.3           pyhcf101f3_0          conda-forge
markdown-it-py               4.2.0            pyhd8ed1ab_0          conda-forge
markupsafe                   3.0.3            py314h67df5f8_1       conda-forge
mathjax                      2.7.7            ha770c72_3            conda-forge
mdurl                        0.1.2            pyhd8ed1ab_1          conda-forge
multiqc                      1.35             pyhdfd78af_1          bioconda
narwhals                     2.26.0           pyh5ded981_0          conda-forge
natsort                      8.4.0            pyhcf101f3_2          conda-forge
ncurses                      6.6              hdb14827_1            conda-forge
networkx                     3.6.1            pyhcf101f3_0          conda-forge
nspr                         4.40             h29cc59b_0            conda-forge
nss                          3.118            h445c969_0            conda-forge
numpy                        2.5.3            py314hd3a7d6b_0       conda-forge
openjdk                      25.0.2           h1602c4f_26           conda-forge
openjpeg                     2.5.4            heb1ab33_2            conda-forge
openssl                      3.6.4            h781a0a9_0            conda-forge
packaging                    26.3             pyhc364b38_0          conda-forge
pcre2                        10.47            h8b3dc9c_1            conda-forge
perl                         5.32.1           7_hd590300_perl5      conda-forge
pillow                       12.3.0           py314h50bfbbb_3       conda-forge
pip                          26.2.1           pyh145f28c_0          conda-forge
pixman                       0.46.4           h54a6638_3            conda-forge
plotly                       7.0.0            pyhd8ed1ab_0          conda-forge
polars                       1.44.2           pyh3138b34_0          conda-forge
polars-runtime-32            1.44.2           py311hb519a9e_0       conda-forge
polars-runtime-compat        1.44.2           py311haeeaf9e_0       conda-forge
pthread-stubs                0.4              h7cc23a3_1004         conda-forge
pyaml-env                    1.2.2            pyh5ded981_1          conda-forge
pydantic                     2.13.5           pyhcf101f3_0          conda-forge
pydantic-core                2.46.5           py314h7e8cd81_1       conda-forge
pygments                     2.21.0           pyhcf101f3_0          conda-forge
pysocks                      1.7.1            pyha55dd90_7          conda-forge
python                       3.14.7           hcd007b5_106_cp314    conda-forge
python-dotenv                1.2.3            pyhcf101f3_0          conda-forge
python-gil                   3.14.7           h4df99d1_106          conda-forge
python-kaleido               0.2.1            pyhd8ed1ab_0          conda-forge
python_abi                   3.14             9_cp314               conda-forge
pyyaml                       6.0.3            py314h67df5f8_1       conda-forge
readline                     8.3              hd6e31c0_1            conda-forge
referencing                  0.37.0           pyhcf101f3_0          conda-forge
regex                        2026.9.10        py314h89acca1_0       conda-forge
requests                     2.34.2           pyhcf101f3_0          conda-forge
rich                         15.0.0           pyhcf101f3_0          conda-forge
rich-click                   1.9.9            pyhfa0c392_0          conda-forge
rpds-py                      2026.6.3         py314h7e8cd81_2       conda-forge
samtools                     1.24             h9dcdb79_1            bioconda
spectra                      0.0.11           pyhd8ed1ab_2          conda-forge
sqlite                       3.53.4           h9ffa6c4_1            conda-forge
tiktoken                     0.14.0           py314h0f72434_1       conda-forge
tk                           8.6.13           noxft_h1df4ec4_4      conda-forge
tqdm                         4.70.0           pyh8f84b5b_0          conda-forge
typeguard                    4.6.0            pyhcf101f3_0          conda-forge
typing-extensions            4.16.0           h69aa097_0            conda-forge
typing-inspection            0.4.4            pyhcf101f3_0          conda-forge
typing_extensions            4.16.0           pyhcf101f3_0          conda-forge
tzdata                       2026c            h151e31d_0            conda-forge
urllib3                      2.7.0            pyhd8ed1ab_0          conda-forge
xorg-libice                  1.1.2            h280c20c_0            conda-forge
xorg-libsm                   1.2.6            h0d788c3_1            conda-forge
xorg-libx11                  1.8.13           he1eb515_1            conda-forge
xorg-libxau                  1.0.12           h7cc23a3_2            conda-forge
xorg-libxdmcp                1.1.5            hb03c661_2            conda-forge
xorg-libxext                 1.3.7            h7cc23a3_1            conda-forge
xorg-libxfixes               6.0.2            h7cc23a3_1            conda-forge
xorg-libxi                   1.8.3            h7cc23a3_1            conda-forge
xorg-libxrandr               1.5.5            h7cc23a3_1            conda-forge
xorg-libxrender              0.9.12           hb03c661_1            conda-forge
xorg-libxt                   1.3.1            h7cc23a3_1            conda-forge
xorg-libxtst                 1.2.5            h7cc23a3_4            conda-forge
yaml                         0.2.5            hebe6cf0_3            conda-forge
zipp                         4.1.0            pyhcf101f3_0          conda-forge
zlib-ng                      2.3.3            hce19668_1            conda-forge
zstd                         1.5.7            hb78ec9c_7            conda-forge
```

## Step 1: Quality Control (FastQC + MultiQC)

Okay our first thing to do is to get some baseline statistics about our raw sample reads. We are going to use `FastQC` to run the stats and then `MultiQC` to summarize and visualize the results. With our conda environment activated, let's get into our first folder, link our data, and get a bash script working (starting from the `analysis` folder). 

### Commands

#### Linking Data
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
Now we are going to run `FastQC`. I started with a simple shell script that would just echo the file name for every `fastq.qz` file in our folder, and once that was working, I added the command to run `FastQC` on all files using two threads to speed things up (it took around 7 minutes). 

#### FastQC

Make the file

```bash
nano fastqc.sh
```
The script. **Note**: we are using two threads to speed things up, even though it probably doesn't make a difference here.  

```bash 
for file in *fastq.gz
do
    echo $file
fastqc -t 2 $file
done
```
And then run. (Note, you will get some output on the screen showing the status of each sample). 

```bash
bash fastqc.sh 
```
And we can see it worked!

```bash
ls -lh *html
```

```bash
-rw-r--r-- 1 dprater6 isaac2846 523K Sep 30 14:03 Sample_A_R1_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 522K Sep 30 14:03 Sample_A_R2_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 526K Sep 30 14:03 Sample_B_R1_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 525K Sep 30 14:03 Sample_B_R2_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 550K Sep 30 14:03 Sample_C_R1_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 552K Sep 30 14:03 Sample_C_R2_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 510K Sep 30 14:03 Sample_D_R1_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 510K Sep 30 14:03 Sample_D_R2_fastqc.html
```
#### MultiQC

I am going to run Multiqc, just like we did in lab (but with the `-n` flag to name it something unique). 

```bash 
multiqc . -n multiqc_report_raw_reads.html
```
And we can see with `ls -lh *html` that it worked! 

```bash
-rw-r--r-- 1 dprater6 isaac2846 523K Sep 30 14:03 Sample_A_R1_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 522K Sep 30 14:03 Sample_A_R2_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 526K Sep 30 14:03 Sample_B_R1_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 525K Sep 30 14:03 Sample_B_R2_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 550K Sep 30 14:03 Sample_C_R1_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 552K Sep 30 14:03 Sample_C_R2_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 510K Sep 30 14:03 Sample_D_R1_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 510K Sep 30 14:03 Sample_D_R2_fastqc.html
-rw-r--r-- 1 dprater6 isaac2846 2.4M Sep 30 14:24 multiqc_report_raw_reads.html
```


MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

First, make a new file with `nano megs_multiqc_script.sh`. Then, copy the code below into that script. Lastly, run the code with `bash megs_multiqc_script`.  

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file. 

```bash 
Sample_A_R1.fastq.gz  804650  120697500  150.0
Sample_A_R2.fastq.gz  804650  120697500  150.0
Sample_B_R1.fastq.gz  160930  24139500   150.0
Sample_B_R2.fastq.gz  160930  24139500   150.0
Sample_C_R1.fastq.gz  804650  120697500  150.0
Sample_C_R2.fastq.gz  804650  120697500  150.0
Sample_D_R1.fastq.gz  804650  120697500  150.0
Sample_D_R2.fastq.gz  804650  120697500  150.0
```



### Results

MultiQC report path and name:  `/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/01_FastQC_raw_reads/multiqc_report_raw_reads.html`. 

I then used `scp sphinx:/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/01_FastQC
_raw_reads/multiqc_report_raw_reads.html .` on my local terminal to get a copy of it to my `Downloads/` directory on my local machine.

We know from Meg that one sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free. 

Once I opened the MultiQC file, I first looked at the **FastQC Quality Score** Panel to see who has some quality issues; A,B, and C were all really good with Phred Scores above 30 throughout the entire segment. D, on the other hand, started off fine, but dropped in quality around 25 base pairs in and stayed that way for both reads. I then looked for the sample with Adaptor and Poly G Issues. The panel for **Adaptor Content** and it showed that most samples were great on this metric, but sample C had high adaptor content and poly g tail issues (once you mouse over each one).  Next I looked for Low Coverage. I wasn't too sure what to look for exactly, but I looked at the Sequence Counts Panel of the General Stats and that one column from Meg's script, and it looks like B had low reads overall, but i am not sure if that is right... . If that is right, then process of elimination says A has no issues (and it looks pretty good on all the other metrics). I also include a visual I made on our lab whiteboard to help explain the process graphically. 

<img 
  src="https://github.com/user-attachments/assets/0bb98069-c603-4be8-957e-4eddf90364fd"
  alt="Hand-drawn MultiQC assessment"
  width="900">

Note: For each sample, I added the values for R1 + R2 together. 
| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | 1,609,300 | 241,395,000 | **None** |
| B | 321,860 | 48,279,000 | **Low Coverage** |
| C | 1,609,300 | 241,395,000 | **Adaptor and Poly G** |
| D | 1,609,300 | 241,395,000 | **Low Quality** |

## Step 2: Read Trimming and Filtering (fastp)

Okay, now lets `cd ../02_fastp`. 

### Commands

#### Linking Data

Okay, so we first need to get our data into the `02_fastp` directory. Since we have done this before, I am going to be brave and try copying our sh script from the previous directory here and run it. 

```bash
cp ../01_FastQC_raw_reads/link_data.sh ./
```
And it worked! Now we can run this with the `bash` command, and it should link our data. We can check to see if with worked with the `ls` command. 

```bash
Sample_A_R1.fastq.gz  Sample_B_R1.fastq.gz  Sample_C_R1.fastq.gz  Sample_D_R1.fastq.gz  link_data.sh
Sample_A_R2.fastq.gz  Sample_B_R2.fastq.gz  Sample_C_R2.fastq.gz  Sample_D_R2.fastq.gz
```

#### FastP
So now that we have our data here, we can run Fastp. We are going to copy's Meg's style and make a simple `echo` script, so we can extract the "base name" for each sample, so our loop will be easy to work with. Let's use this command ` nano fastp.sh ` to get started. 

Since our data is weird, we need to specify it to remove poly g tails. I did some googling and it seems like you can just add the `-g` flag to the `fastp` command to allow for removal of poly g tails from any type of data, as per [this tutorial](https://speciationgenomics.github.io/fastp/). I also double-checked the website by doing `fastp -help`.  This is what our final script for fastp should look like. 

```bash
## Run all files through fastp
for R1 in *_R1.fastq.gz
do
## This part just takes the first part of our file name (i.e.the sample name) and stores it as a vairable which we can then pass into fastp.
    basename=$(echo "$R1" | sed 's/_R1.fastq.gz//')
    echo $R1
    echo $basename
## Once you make sure that works as expected, then we can runthis part. Note: I added the -g command to detect poly g tails in our simulated data.

fastp   --in1 ${basename}_R1.fastq.gz \
        --out1 ${basename}_R1.trimmed.fastq.gz \
        --in2 ${basename}_R2.fastq.gz \
        --out2 ${basename}_R2.trimmed.fastq.gz \
        --detect_adapter_for_pe \
        -g \
        --thread 2 \
        --json ${basename}.fastp.json \
        --html ${basename}.fastp.html



done
```

And then we can run this with the `bash fastp.sh` command. It took around 5 minutes on my machine. 


Okay, I got some output on the command line when I ran it. It didn't detect any adaptors on samples A, B, or D. But this matches our previous conclusion of Sample C having Adaptor contamination issues. 

```bash
Sample_A
Detecting adapter sequence for read1...
No adapter detected for read1

Detecting adapter sequence for read2...
No adapter detected for read2

...

Sample_B
Detecting adapter sequence for read1...
No adapter detected for read1

Detecting adapter sequence for read2...
No adapter detected for read2

... 

Sample_C
Detecting adapter sequence for read1...
>Illumina TruSeq Adapter Read 1
AGATCGGAAGAGCACACGTCTGAACTCCAGTCA

Detecting adapter sequence for read2...
>Illumina TruSeq Adapter Read 2
AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT

...

Sample_D
Detecting adapter sequence for read1...
No adapter detected for read1

Detecting adapter sequence for read2...
No adapter detected for read2
```

Use the `ls` command and if it worked you should see the raw linked data, the trimmed version, and some quality control/stats files listed under `.html` and `.json`.  

```bash
Sample_A.fastp.html           Sample_C.fastp.json
Sample_A.fastp.json           Sample_C_R1.fastq.gz
Sample_A_R1.fastq.gz          Sample_C_R1.trimmed.fastq.gz
Sample_A_R1.trimmed.fastq.gz  Sample_C_R2.fastq.gz
Sample_A_R2.fastq.gz          Sample_C_R2.trimmed.fastq.gz
Sample_A_R2.trimmed.fastq.gz  Sample_D.fastp.html
Sample_B.fastp.html           Sample_D.fastp.json
Sample_B.fastp.json           Sample_D_R1.fastq.gz
Sample_B_R1.fastq.gz          Sample_D_R1.trimmed.fastq.gz
Sample_B_R1.trimmed.fastq.gz  Sample_D_R2.fastq.gz
Sample_B_R2.fastq.gz          Sample_D_R2.trimmed.fastq.gz
Sample_B_R2.trimmed.fastq.gz  fastp.sh
Sample_C.fastp.html           link_data.sh
```


#### FastQC

Given the advice from Meg, I will run `fastqc` on our `*.trimmed.fastqc.gz` files. Since we already did this, we are just going to copy over our `fastqc.sh` file from the previous directory with the `cp ../01_FastQC_raw_reads/fastqc.sh ./fastqc_trimmed.sh` command. This will copy it over to our new directory and rename it (so we won't get confused in the future). 

Now, we just need to edit it with `nano fastqc_trimmed.sh`. Specifically, we want to change it so it only works on the trimmed files. 

```bash
## Run FastQC on FastP output, note change in our for loop
for file in *trimmed.fastq.gz
do
    echo $file
fastqc -t 2 $file
done

``` 
Once that is done we can use the `bash fastqc_trimmed.sh` command and wait. When it is done, we can look for our output with the `ls *trimmed_fastqc.html` command. 

```bash
Sample_A_R1.trimmed_fastqc.html  Sample_B_R1.trimmed_fastqc.html  Sample_C_R1.trimmed_fastqc.html  Sample_D_R1.trimmed_fastqc.html
Sample_A_R2.trimmed_fastqc.html  Sample_B_R2.trimmed_fastqc.html  Sample_C_R2.trimmed_fastqc.html  Sample_D_R2.trimmed_fastqc.html
```
Now that we have this, we want to run MultiQC on these files specifically. Let's pick up with this in the next section. 

#### MultiQC

Okay so to run MultiQC, I tried a lot of things and they didn't work. Turns out, it wants the `*trimmed_fastqc.zip` not the `*trimmed_fastqc.html`. It has been a **long** week, lol. 

So from this directory we can just run `multiqc ./*trimmed_fastqc.zip -n multiqc_report_trimmed_reads.html` to get our file.

Once it finishes, I used `scp sphinx:/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/02_fastp/multiqc_report_trimmed_reads.html ./` to get it on my local machine. 


MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.trimmed_fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file. And this is our output. 

```
Sample_A_R1.trimmed.fastq.gz  804650  120685966  150.0
Sample_A_R2.trimmed.fastq.gz  804650  120685945  150.0
Sample_B_R1.trimmed.fastq.gz  160930  24138101   150.0
Sample_B_R2.trimmed.fastq.gz  160930  24138092   150.0
Sample_C_R1.trimmed.fastq.gz  788629  99262858   125.9
Sample_C_R2.trimmed.fastq.gz  788629  99240549   125.8
Sample_D_R1.trimmed.fastq.gz  804650  120667096  150.0
Sample_D_R2.trimmed.fastq.gz  804650  120667024  150.0
```





### Results

MultiQC report path `/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/02_fastp/` and name: `multiqc_report_trimmed_reads.html`

For each sample, I added R1 + R2 values and then took the average for the appropriate columns. 

| Sample | Reads before | Reads after | Mean length before | Mean length after |
| --- | --- | --- | --- | --- |
| A | 1,609,300 | 1,609,300  | 150 | 150 |
| B | 321,860 | 321,860  | 150 | ~125.9 |
| C | 1,609,300  | 1,577,258 | 150 | 150 |
| D | 1,609,300  | 1,609,300  | 150 | 150 |

## Step 3: Alignment (bwa-mem2 + samtools)

Okay, Now that we have cleaned reads, let's align them to our reference genome.

### Linking Data

 We can start by getting into this `analysis/03_alignment_bwa-mem2_and_samtools/` directory. To properly align our reads, we will need our reference genome and our cleaned reads. Let's symbolically link them like this. 

```bash
ln -s ../../raw_data/reference_files/sacCer3.fa .
ln -s ../02_fastp/*trimmed.fastq.gz .
ls
```

And it looks like it worked. 

```bash
Sample_A_R1.trimmed.fastq.gz  Sample_B_R1.trimmed.fastq.gz  Sample_C_R1.trimmed.fastq.gz  Sample_D_R1.trimmed.fastq.gz  sacCer3.fa
Sample_A_R2.trimmed.fastq.gz  Sample_B_R2.trimmed.fastq.gz  Sample_C_R2.trimmed.fastq.gz  Sample_D_R2.trimmed.fastq.gz
```

### Indexing and Aligning

The first step here is to index our genome. This makes it so `bwa-mem2` can read through the genome easier. This step took just a few seconds to run. 

```bash
bwa-mem2 index sacCer3.fa
```
If you get a bunch of files in your direcotry, then it worked! Now we can actually run the script. It is probably a good idea to run this as a screen (it took mine about 10 minutes) `screen -S bam_script`. 

Once inside our screen, we can make a script `nano bwa_mem2_alignment_script.sh`, and we can input the following. 

```bash
# Loop over every trimmed R1 file.
for R1 in *_R1.trimmed.fastq.gz
do
    # Get R2 name by switching R1 with R2, retaining the full path. Note, start with this (until the echo $SAMPLE) to make sure your files are being read correctly
    R2="${R1/_R1/_R2}"

    # Find the short sample name - no path
    # first, extract the filename from a full file path.
    # The ## tells Bash to find the longest possible match from
    # the beginning of the string and delete it.
    # The */ matches any text ending with a forward slash.
    SAMPLE="${R1##*/}"
    # second, remove _R1.trimmed.fastq.gz from the file name
    SAMPLE="${SAMPLE%_R1.trimmed.fastq.gz}"

    echo "$R1"
    echo "$R2"
    echo "$SAMPLE"

bwa-mem2 mem \
        sacCer3.fa \
        -t 2 \
        $R1 \
        $R2 \
      | samtools sort \
        -@ 2 \
        -o $SAMPLE.sorted.bam \
        -
## Build an index
    samtools index "$SAMPLE.sorted.bam"



done
```
Then we just run it `bash bwa_mem2_alignment_script.sh`. If it works, you should see `sorted.bam` and `*sorted.bam.bai` files for each of your samples. 

### Stats


Now, let's get some stats on how good our alignment did. We can make a script with `nano bwa_mem2_stats_script.sh`.


```bash 
for bamfile in *bam
do
        # The ${VAR%pattern} syntax removes "pattern" from the END of the value.
        SAMPLE=${bamfile%.sorted.bam}
        echo $SAMPLE
        samtools stats -@ 2 $bamfile > $SAMPLE.stats.txt
        samtools flagstat -@ 2 $bamfile > $SAMPLE.flagstat.txt
        samtools coverage $bamfile > $SAMPLE.coverage.txt

done
```
From this we are getting three different text files per sample. We can aggregate our results with our friend `multiqc`. To help keep things orderly, let's name our report something unique. 

```bash
multiqc ./*txt -n multiqc_report_alignments.html
```
Once that is done, we can scp it to our local machine. 


```bash
scp sphinx:/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/03_alignment_bwa-mem2_and_samtools/*.html ./
```
### Results

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/03_alignment_bwa-mem2_and_samtools/multiqc_report_alignments.html`

| Sample | % mapped | % properly paired | Mean depth |
| --- | --- | --- | --- |
| A | 100% | 100% | 20.0 x |
| B | 100% | 100% | 4.0 x |
| C | 100% | 100% | 20.0 x |
| D | 100% | 100% | 20.0 x |

Okay it looks like we did a good job at aligning our reads. All samples mapped and were properly paired, since our Sample C (with a lot of adaptor contamination and poly g tails) came out clean, our previous work did a good job getting rid of the contamination. We have pretty good read depth for all but Sample B, which makes since as we flagged it for coverage issues. 

## Step 4: Variant Calling (bcftools mpileup + call)

Okay. Now, we want to compile our results into a vcf file with `bcftools`. Let's start inside `04_variant_calling_bcftools`. 

### Conda Environment

 Make sure you are in the `snps` conda environment when you are running this. 

```
cd analysis/04_variant_calling_bcftools/
conda install bioconda::bcftools
conda activate bcftools
```
Now, let's get our aligned reads. 

### Linking Data

Let's link our data from our last step here. 

```bash
ln -s .cd ../03_alignment_bwa-mem2_and_samtools/*sorted.bam .
ln -s ../03_alignment_bwa-mem2_and_samtools/*.sorted.bam.bai .

```
And we can see that this worked `ls -lh`. 

```bash
lrwxrwxrwx 1 dprater6 isaac2846 57 Oct  8 11:45 Sample_A.sorted.bam -> ../03_alignment_bwa-mem2_and_samtools/Sample_A.sorted.bam
lrwxrwxrwx 1 dprater6 isaac2846 61 Oct  8 11:46 Sample_A.sorted.bam.bai -> ../03_alignment_bwa-mem2_and_samtools/Sample_A.sorted.bam.bai
lrwxrwxrwx 1 dprater6 isaac2846 57 Oct  8 11:45 Sample_B.sorted.bam -> ../03_alignment_bwa-mem2_and_samtools/Sample_B.sorted.bam
lrwxrwxrwx 1 dprater6 isaac2846 61 Oct  8 11:46 Sample_B.sorted.bam.bai -> ../03_alignment_bwa-mem2_and_samtools/Sample_B.sorted.bam.bai
lrwxrwxrwx 1 dprater6 isaac2846 57 Oct  8 11:45 Sample_C.sorted.bam -> ../03_alignment_bwa-mem2_and_samtools/Sample_C.sorted.bam
lrwxrwxrwx 1 dprater6 isaac2846 61 Oct  8 11:46 Sample_C.sorted.bam.bai -> ../03_alignment_bwa-mem2_and_samtools/Sample_C.sorted.bam.bai
lrwxrwxrwx 1 dprater6 isaac2846 57 Oct  8 11:45 Sample_D.sorted.bam -> ../03_alignment_bwa-mem2_and_samtools/Sample_D.sorted.bam
lrwxrwxrwx 1 dprater6 isaac2846 61 Oct  8 11:46 Sample_D.sorted.bam.bai -> ../03_alignment_bwa-mem2_and_samtools/Sample_D.sorted.bam.bai
```

### Commands

Now that we have our data here, we are going to run `bcftools` on all our bam files. To do this, let's make a list of all our files. 

```bash
ls ../03_alignment_bwa-mem2_and_samtools/*bam > bam_list.txt
```
Now that we have that, let's make our script. 

```bash
nano varient_calling_script.sh
```
And now we can do ...

```bash
## Script for making vcf file
## mpileup goes along all the genome and finds areas where there is a polymorphism, then call turns that information into our vcf file
## ourt last line gives us the stats of our vcf
## Note: Since we have a diploid genome I did not add any extra flags since this assumes diploid organism. 

bcftools mpileup \
  -Ou \
  -q 5 \
  -b bam_list.txt \
  -f ../../raw_data/reference_files/sacCer3.fa \
  -a AD,ADF,ADR,DP,SP | \
bcftools call \
  -m \
  -v \
  -Oz \
  -o test_2_data.raw.vcf.gz 

bcftools stats  test_2_data.raw.vcf.gz > test_2_data.raw.stats.txt
```

Once that has been made, we can run it. It only took a few minutes on my machine, but `screen` is always an option. We can see our results with `ls`. 

```bash
Sample_A.sorted.bam      Sample_B.sorted.bam.bai  Sample_D.sorted.bam      test_2_data.raw.stats.txt
Sample_A.sorted.bam.bai  Sample_C.sorted.bam      Sample_D.sorted.bam.bai  test_2_data.raw.vcf.gz
Sample_B.sorted.bam      Sample_C.sorted.bam.bai  bam_list.txt             varient_calling_script.sh
```


bcftools stats report path and name: ``/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/04_variant_calling_bcftools/test_2_data.raw.stats.txt``

## Step 5: Filtering (bcftools filter)

Now, we are going to filter our vcf file. Let's start in the `05_filtering_bcftools` directory.

### Commands

#### Linking Data

Let's link our raw vcf file from step 4. 

```bash
ln -s ../04_variant_calling_bcftools/*vcf.gz .
```

#### Filtering

Now, we can filter our SNPs. We have two different thresholds for filtering a **Gentle** and a **Stringent** filter. 

-   **Gentle**: exclude variants with a QUAL less than 20 or less than 5 total read depth across all samples.

-   **Stringent**: exclude variants with a QUAL less than 30 or less than 10 total read depth across all samples or a site level mapping quality (root mean square) of less than 40


##### Gentle Filtering

Let's start with our **Gentle** filtering. We want to exclude varients that don't match our criteria, so we will use the `-e` flag in `bcftools filter`. For our logic terms of filtering, since we have an **or** statement, we will use `|`. It took me a bit of trial and error, but I got this command to finally work. [This](https://samtools.github.io/bcftools/howtos/filtering.html) website was pretty helpful with some examples.  It only took a few minutes, so you probably don't need `screen`. 

```bash
bcftools filter -e 'TYPE="snp" & QUAL<20 | INFO/DP <5'\
 -o test_2.gentle_filtered.vcf.gz test_2_data.raw.vcf.gz
```

Once we have our new vcf file `test_2.gentle_filtered.vcf.gz`, we need to look at the stats of it. 

```bash
bcftools stats test_2.gentle_filtered.vcf.gz > test_2.gentle_filtered.filteredMQ40DP10.stats.txt
```

##### Stringent Filtering


For this step, I used the same logic as above, but traded out the specific parameters. Be sure to include the site level mapping step. 


```bash
bcftools filter -e 'TYPE="snp" & QUAL<30 | INFO/DP <10 | INFO/MQ<40'\
 -o test_2.stringent_filtered.vcf.gz test_2_data.raw.vcf.gz

bcftools stats test_2.stringent_filtered.vcf.gz > test_2.stringent_filtered.filtered.stats.txt
```

### Results

bcftools stats report path and name for gentle filtering: `/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/05_filtering_bcftools/test_2.gentle_filtered.filteredMQ40DP10.stats.txt`


bcftools stats report path and name: for stringent filtering: `/lustre/isaac24/proj/UTK0505/dprater6/test_2/analysis/05_filtering_bcftools/test_2.stringent_filtered.filtered.stats.txt`

To get these values, I just did `nano` for each of the files. 


| VCF | number of SNPs |
| --- | --- |
| raw | 4,920 |
| gentle | 4,869 |
| stringent | 4,774 |

## Step 6: Evaluation Against the Truth Set

Okay so now, we are going to see how many SNPs we actually got out of the 5,000 simulated SNPs we were given. Let's start in `06_evaluation`.


### Linking Data

This step gets us our python script and our "truth" vcf. 

```bash
ln -s /lustre/isaac24/proj/UTK0505/test2/check/* .
```

This gets us our three vcf files we made including the raw, the gently filtered, and the stringently filtered. 

```bash
ln -s ../05_filtering_bcftools/*vcf.gz .
```

With `ls`, we should have all of these files. 

```bash
evaluate_snps_v4.py  test_2.gentle_filtered.vcf.gz  test_2.stringent_filtered.vcf.gz  test_2_data.raw.vcf.gz  truth_snps.vcf
```

### Commands

Okay this section is very modular. For each section, Truth vs Raw, Truth vs Gentle, and Truth vs Stringent, we are going to need to create a shell script, edit our python code, and then run it. I did this one at a time then manually copied the output from the command line to a text file just to see it better for tabulating the final results. 

#### Truth vs Raw 

Let's make our shell script.

```bash
nano evaluate_snps_truth_v_raw.sh
```

Here is what we need for our script. Note: you will have to change the `--calls`, `--tag`, and `--outdir` flags each time, so you don't overwrite things or get confused with naming later on. 

```bash
python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls test_2_data.raw.vcf.gz \
    --all-samples --tag strict --outdir truth_v_raw
```

And then, evaluate. 

```bash
bash evaluate_snps_truth_v_raw.sh
```
And we just repeat the same process for the remaining sections. 

#### Truth vs Gentle 

Make a script. 

```bash
nano evaluate_snps_truth_v_gentle.sh
```

Edit our python code inside of the script. 

```bash
python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls test_2.gentle_filtered.vcf.gz \
    --all-samples --tag gentle --outdir truth_v_gentle
```

And run our script. 

```bash
bash evaluate_snps_truth_v_gentle.sh
```


#### Truth vs Gentle 
One more time! 

Make a script. 

```bash
nano evaluate_snps_truth_v_stringent.sh
```

Edit our python code inside of the script. 

```bash
python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls test_2.stringent_filtered.vcf.gz \
    --all-samples --tag stringent --outdir truth_v_strigngent
```

And run the script. 

```bash
bash evaluate_snps_truth_v_stringent.sh
```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | 4,875 | 0 | 125 | 1 | 0.9750 | 0.9873 |
| A | gentle | 4,864 | 0 | 136 | 1 | 0.9728 | 0.9862 |
| A | strict | 4,772 | 0 | 228 | 1 | 0.9544 | 0.9767 |
| B | raw | 4,422 | 23 | 578 | 0.9948 | 0.8844 | 0.9364 |
| B | gentle | 4,419 | 0 | 581 | 1 | 0.8838 | 0.9383 |
| B | strict | 4,347 | 0 | 653 | 1 | 0.8694 | 0.9301 |
| C | raw | 4,871 | 2 | 129 | 0.9996 | 0.9742 | 0.9867 |
| C | gentle | 4,865 | 0 | 135 | 1 | 0.9730 | 0.9863 |
| C | strict | 4,772 | 0 | 228 | 1 | 0.9544 | 0.9767 |
| D | raw | 4,859 | 15 | 141 | 0.9996 | 0.9718 | 0.9842 |
| D | gentle | 4,851 | 1 | 149 | 0.9998 | 0.9702 | 0.9848 |
| D | strict | 4,761 | 0 | 239 | 1 | 0.9522 | 0.9755 |

## Directory structure

The `analysis` folder that holds all my analysis, here is the directory structure at the end of the pipeline:


```
.
├── 01_FastQC_raw_reads
│   ├── Sample_A_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_A_R1.fastq.gz
│   ├── Sample_A_R1_fastqc.html
│   ├── Sample_A_R1_fastqc.zip
│   ├── Sample_A_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_A_R2.fastq.gz
│   ├── Sample_A_R2_fastqc.html
│   ├── Sample_A_R2_fastqc.zip
│   ├── Sample_B_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_B_R1.fastq.gz
│   ├── Sample_B_R1_fastqc.html
│   ├── Sample_B_R1_fastqc.zip
│   ├── Sample_B_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_B_R2.fastq.gz
│   ├── Sample_B_R2_fastqc.html
│   ├── Sample_B_R2_fastqc.zip
│   ├── Sample_C_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_C_R1.fastq.gz
│   ├── Sample_C_R1_fastqc.html
│   ├── Sample_C_R1_fastqc.zip
│   ├── Sample_C_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_C_R2.fastq.gz
│   ├── Sample_C_R2_fastqc.html
│   ├── Sample_C_R2_fastqc.zip
│   ├── Sample_D_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_D_R1.fastq.gz
│   ├── Sample_D_R1_fastqc.html
│   ├── Sample_D_R1_fastqc.zip
│   ├── Sample_D_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_D_R2.fastq.gz
│   ├── Sample_D_R2_fastqc.html
│   ├── Sample_D_R2_fastqc.zip
│   ├── fastqc.sh
│   ├── link_data.sh
│   ├── megs_multiqc_script.sh
│   ├── multiqc_report_raw_reads.html
│   └── multiqc_report_raw_reads_data
│       ├── fastqc-status-check-heatmap.txt
│       ├── fastqc_adapter_content_plot.txt
│       ├── fastqc_overrepresented_sequences_plot.txt
│       ├── fastqc_per_base_n_content_plot.txt
│       ├── fastqc_per_base_sequence_quality_plot.txt
│       ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│       ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│       ├── fastqc_per_sequence_quality_scores_plot.txt
│       ├── fastqc_sequence_counts_plot.txt
│       ├── fastqc_sequence_duplication_levels_plot.txt
│       ├── fastqc_top_overrepresented_sequences_table.txt
│       ├── llms-full.txt
│       ├── multiqc.log
│       ├── multiqc.parquet
│       ├── multiqc_citations.txt
│       ├── multiqc_data.json
│       ├── multiqc_fastqc.txt
│       ├── multiqc_general_stats.txt
│       ├── multiqc_software_versions.txt
│       └── multiqc_sources.txt
├── 02_fastp
│   ├── Sample_A.fastp.html
│   ├── Sample_A.fastp.json
│   ├── Sample_A_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_A_R1.fastq.gz
│   ├── Sample_A_R1.trimmed.fastq.gz
│   ├── Sample_A_R1.trimmed_fastqc.html
│   ├── Sample_A_R1.trimmed_fastqc.zip
│   ├── Sample_A_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_A_R2.fastq.gz
│   ├── Sample_A_R2.trimmed.fastq.gz
│   ├── Sample_A_R2.trimmed_fastqc.html
│   ├── Sample_A_R2.trimmed_fastqc.zip
│   ├── Sample_B.fastp.html
│   ├── Sample_B.fastp.json
│   ├── Sample_B_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_B_R1.fastq.gz
│   ├── Sample_B_R1.trimmed.fastq.gz
│   ├── Sample_B_R1.trimmed_fastqc.html
│   ├── Sample_B_R1.trimmed_fastqc.zip
│   ├── Sample_B_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_B_R2.fastq.gz
│   ├── Sample_B_R2.trimmed.fastq.gz
│   ├── Sample_B_R2.trimmed_fastqc.html
│   ├── Sample_B_R2.trimmed_fastqc.zip
│   ├── Sample_C.fastp.html
│   ├── Sample_C.fastp.json
│   ├── Sample_C_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_C_R1.fastq.gz
│   ├── Sample_C_R1.trimmed.fastq.gz
│   ├── Sample_C_R1.trimmed_fastqc.html
│   ├── Sample_C_R1.trimmed_fastqc.zip
│   ├── Sample_C_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_C_R2.fastq.gz
│   ├── Sample_C_R2.trimmed.fastq.gz
│   ├── Sample_C_R2.trimmed_fastqc.html
│   ├── Sample_C_R2.trimmed_fastqc.zip
│   ├── Sample_D.fastp.html
│   ├── Sample_D.fastp.json
│   ├── Sample_D_R1.fastq.gz -> ../../raw_data/raw_reads/Sample_D_R1.fastq.gz
│   ├── Sample_D_R1.trimmed.fastq.gz
│   ├── Sample_D_R1.trimmed_fastqc.html
│   ├── Sample_D_R1.trimmed_fastqc.zip
│   ├── Sample_D_R2.fastq.gz -> ../../raw_data/raw_reads/Sample_D_R2.fastq.gz
│   ├── Sample_D_R2.trimmed.fastq.gz
│   ├── Sample_D_R2.trimmed_fastqc.html
│   ├── Sample_D_R2.trimmed_fastqc.zip
│   ├── fastp.sh
│   ├── fastqc_trimmed.sh
│   ├── link_data.sh
│   ├── multiqc_report_trimmed_reads.html
│   ├── multiqc_report_trimmed_reads_data
│   │   ├── fastqc-status-check-heatmap.txt
│   │   ├── fastqc_adapter_content_plot.txt
│   │   ├── fastqc_per_base_n_content_plot.txt
│   │   ├── fastqc_per_base_sequence_quality_plot.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│   │   ├── fastqc_per_sequence_quality_scores_plot.txt
│   │   ├── fastqc_sequence_counts_plot.txt
│   │   ├── fastqc_sequence_duplication_levels_plot.txt
│   │   ├── fastqc_sequence_length_distribution_plot.txt
│   │   ├── llms-full.txt
│   │   ├── multiqc.log
│   │   ├── multiqc.parquet
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_fastqc.txt
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc_software_versions.txt
│   │   └── multiqc_sources.txt
│   └── multiqc_trimmed_html.sh
├── 03_alignment_bwa-mem2_and_samtools
│   ├── Sample_A.coverage.txt
│   ├── Sample_A.flagstat.txt
│   ├── Sample_A.sorted.bam
│   ├── Sample_A.sorted.bam.bai
│   ├── Sample_A.stats.txt
│   ├── Sample_A_R1.trimmed.fastq.gz -> ../02_fastp/Sample_A_R1.trimmed.fastq.gz
│   ├── Sample_A_R2.trimmed.fastq.gz -> ../02_fastp/Sample_A_R2.trimmed.fastq.gz
│   ├── Sample_B.coverage.txt
│   ├── Sample_B.flagstat.txt
│   ├── Sample_B.sorted.bam
│   ├── Sample_B.sorted.bam.bai
│   ├── Sample_B.stats.txt
│   ├── Sample_B_R1.trimmed.fastq.gz -> ../02_fastp/Sample_B_R1.trimmed.fastq.gz
│   ├── Sample_B_R2.trimmed.fastq.gz -> ../02_fastp/Sample_B_R2.trimmed.fastq.gz
│   ├── Sample_C.coverage.txt
│   ├── Sample_C.flagstat.txt
│   ├── Sample_C.sorted.bam
│   ├── Sample_C.sorted.bam.bai
│   ├── Sample_C.stats.txt
│   ├── Sample_C_R1.trimmed.fastq.gz -> ../02_fastp/Sample_C_R1.trimmed.fastq.gz
│   ├── Sample_C_R2.trimmed.fastq.gz -> ../02_fastp/Sample_C_R2.trimmed.fastq.gz
│   ├── Sample_D.coverage.txt
│   ├── Sample_D.flagstat.txt
│   ├── Sample_D.sorted.bam
│   ├── Sample_D.sorted.bam.bai
│   ├── Sample_D.stats.txt
│   ├── Sample_D_R1.trimmed.fastq.gz -> ../02_fastp/Sample_D_R1.trimmed.fastq.gz
│   ├── Sample_D_R2.trimmed.fastq.gz -> ../02_fastp/Sample_D_R2.trimmed.fastq.gz
│   ├── bwa_mem2_alignment_script.sh
│   ├── bwa_mem2_stats_script.sh
│   ├── multiqc_report_alignments.html
│   ├── multiqc_report_alignments_data
│   │   ├── llms-full.txt
│   │   ├── multiqc.log
│   │   ├── multiqc.parquet
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc_samtools_coverage.txt
│   │   ├── multiqc_samtools_flagstat.txt
│   │   ├── multiqc_samtools_stats.txt
│   │   ├── multiqc_software_versions.txt
│   │   ├── multiqc_sources.txt
│   │   ├── samtools-coverage-table.txt
│   │   ├── samtools-coverage_BQ.txt
│   │   ├── samtools-coverage_Bases.txt
│   │   ├── samtools-coverage_Coverage.txt
│   │   ├── samtools-coverage_MQ.txt
│   │   ├── samtools-coverage_Mean_depth.txt
│   │   ├── samtools-coverage_Reads.txt
│   │   ├── samtools-flagstat-pct-table.txt
│   │   ├── samtools-flagstat-table.txt
│   │   ├── samtools-stats-dp.txt
│   │   ├── samtools_alignment_plot.txt
│   │   └── samtools_insert_size.txt
│   ├── sacCer3.fa -> ../../raw_data/reference_files/sacCer3.fa
│   ├── sacCer3.fa.0123
│   ├── sacCer3.fa.amb
│   ├── sacCer3.fa.ann
│   ├── sacCer3.fa.bwt.2bit.64
│   └── sacCer3.fa.pac
├── 04_variant_calling_bcftools
│   ├── Sample_A.sorted.bam -> ../03_alignment_bwa-mem2_and_samtools/Sample_A.sorted.bam
│   ├── Sample_A.sorted.bam.bai -> ../03_alignment_bwa-mem2_and_samtools/Sample_A.sorted.bam.bai
│   ├── Sample_B.sorted.bam -> ../03_alignment_bwa-mem2_and_samtools/Sample_B.sorted.bam
│   ├── Sample_B.sorted.bam.bai -> ../03_alignment_bwa-mem2_and_samtools/Sample_B.sorted.bam.bai
│   ├── Sample_C.sorted.bam -> ../03_alignment_bwa-mem2_and_samtools/Sample_C.sorted.bam
│   ├── Sample_C.sorted.bam.bai -> ../03_alignment_bwa-mem2_and_samtools/Sample_C.sorted.bam.bai
│   ├── Sample_D.sorted.bam -> ../03_alignment_bwa-mem2_and_samtools/Sample_D.sorted.bam
│   ├── Sample_D.sorted.bam.bai -> ../03_alignment_bwa-mem2_and_samtools/Sample_D.sorted.bam.bai
│   ├── bam_list.txt
│   ├── test_2_data.raw.stats.txt
│   ├── test_2_data.raw.vcf.gz
│   └── varient_calling_script.sh
├── 05_filtering_bcftools
│   ├── test_2.gentle_filtered.filteredMQ40DP10.stats.txt
│   ├── test_2.gentle_filtered.vcf.gz
│   ├── test_2.stringent_filtered.filtered.stats.txt
│   ├── test_2.stringent_filtered.vcf.gz
│   └── test_2_data.raw.vcf.gz -> ../04_variant_calling_bcftools/test_2_data.raw.vcf.gz
└── 06_evaluation
    ├── evaluate_snps_truth_v_gentle.sh
    ├── evaluate_snps_truth_v_raw.sh
    ├── evaluate_snps_truth_v_stringent.sh
    ├── evaluate_snps_v4.py -> /lustre/isaac24/proj/UTK0505/test2/check/evaluate_snps_v4.py
    ├── test_2.gentle_filtered.vcf.gz -> ../05_filtering_bcftools/test_2.gentle_filtered.vcf.gz
    ├── test_2.stringent_filtered.vcf.gz -> ../05_filtering_bcftools/test_2.stringent_filtered.vcf.gz
    ├── test_2_data.raw.vcf.gz -> ../05_filtering_bcftools/test_2_data.raw.vcf.gz
    ├── truth_snps.vcf -> /lustre/isaac24/proj/UTK0505/test2/check/truth_snps.vcf
    ├── truth_v_gentle
    │   ├── Sample_A_gentle_false_negatives.tsv
    │   ├── Sample_A_gentle_false_positives.tsv
    │   ├── Sample_A_gentle_genotype_confusion.tsv
    │   ├── Sample_B_gentle_false_negatives.tsv
    │   ├── Sample_B_gentle_false_positives.tsv
    │   ├── Sample_B_gentle_genotype_confusion.tsv
    │   ├── Sample_C_gentle_false_negatives.tsv
    │   ├── Sample_C_gentle_false_positives.tsv
    │   ├── Sample_C_gentle_genotype_confusion.tsv
    │   ├── Sample_D_gentle_false_negatives.tsv
    │   ├── Sample_D_gentle_false_positives.tsv
    │   ├── Sample_D_gentle_genotype_confusion.tsv
    │   └── summary_all_runs.tsv
    ├── truth_v_raw
    │   ├── Sample_A_raw_false_negatives.tsv
    │   ├── Sample_A_raw_false_positives.tsv
    │   ├── Sample_A_raw_genotype_confusion.tsv
    │   ├── Sample_B_raw_false_negatives.tsv
    │   ├── Sample_B_raw_false_positives.tsv
    │   ├── Sample_B_raw_genotype_confusion.tsv
    │   ├── Sample_C_raw_false_negatives.tsv
    │   ├── Sample_C_raw_false_positives.tsv
    │   ├── Sample_C_raw_genotype_confusion.tsv
    │   ├── Sample_D_raw_false_negatives.tsv
    │   ├── Sample_D_raw_false_positives.tsv
    │   ├── Sample_D_raw_genotype_confusion.tsv
    │   └── summary_all_runs.tsv
    └── truth_v_strigngent
        ├── Sample_A_stringent_false_negatives.tsv
        ├── Sample_A_stringent_false_positives.tsv
        ├── Sample_A_stringent_genotype_confusion.tsv
        ├── Sample_B_stringent_false_negatives.tsv
        ├── Sample_B_stringent_false_positives.tsv
        ├── Sample_B_stringent_genotype_confusion.tsv
        ├── Sample_C_stringent_false_negatives.tsv
        ├── Sample_C_stringent_false_positives.tsv
        ├── Sample_C_stringent_genotype_confusion.tsv
        ├── Sample_D_stringent_false_negatives.tsv
        ├── Sample_D_stringent_false_positives.tsv
        ├── Sample_D_stringent_genotype_confusion.tsv
        └── summary_all_runs.tsv
```

