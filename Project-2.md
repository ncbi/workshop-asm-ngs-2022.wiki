Project 2: Generate tree of KPC alleles to examine evolution of size variants
=============================================================================
<!-- TOC generated with https://ecotrust-canada.github.io/markdown-toc/ -->

- [Project 2: Generate tree of KPC alleles to examine evolution of size variants](#project-2--generate-tree-of-kpc-alleles-to-examine-evolution-of-size-variants)
  * [Some background](#some-background)
  * [Step 1: Download FASTA file of all blaKPC alleles from the Reference Gene Catalog](#step-1--download-fasta-file-of-all-blakpc-alleles-from-the-reference-gene-catalog)
    + [Step 1a: Make a working directory](#step-1a--make-a-working-directory)
    + [Step 1b: Use your web browser to search for KPC alleles in the Reference Gene Catalog](#step-1b--use-your-web-browser-to-search-for-kpc-alleles-in-the-reference-gene-catalog)
    + [Step 1c: Download FASTA file of reference coding sequences](#step-1c--download-fasta-file-of-reference-coding-sequences)
    + [Step 1d: Upload the datasets file to the VM](#step-1d--upload-the-datasets-file-to-the-vm)
    + [Step 1e: Move the datasets package and extract the FASTA file](#step-1e--move-the-datasets-package-and-extract-the-fasta-file)
  * [Step 2: Filter for sequences less than 297 amino-acids in length](#step-2--filter-for-sequences-less-than-297-amino-acids-in-length)
    + [Step 2a: Download the Reference Gene Catalog table](#step-2a--download-the-reference-gene-catalog-table)
    + [Step 2b: Get a list of blaKPC genes < 297 amino-acids in length](#step-2b--get-a-list-of-blakpc-genes---297-amino-acids-in-length)
    + [Step 2c: Filter and reformat the FASTA file](#step-2c--filter-and-reformat-the-fasta-file)
  * [Step 3: Align the sequences with Muscle](#step-3--align-the-sequences-with-muscle)
  * [Step 4: Infer the tree using RAxML](#step-4--infer-the-tree-using-raxml)
  * [Step 5: Visualize the tree in iTOL](#step-5--visualize-the-tree-in-itol)
    + [Step 5a: Copy and paste into iTOL](#step-5a--copy-and-paste-into-itol)
    + [Step 5b: Generate iTOL annotation file](#step-5b--generate-itol-annotation-file)
    + [Step 5c: Run `generate_itol_annotation.pl` to get an annotation file for iTOL](#step-5c--run--generate-itol-annotationpl--to-get-an-annotation-file-for-itol)
    + [Step 5d: Download the iTOL file](#step-5d--download-the-itol-file)
    + [Step 5e: Upload the annotation file to color the taxon names](#step-5e--upload-the-annotation-file-to-color-the-taxon-names)
  * [Discussion](#discussion)

## Some background

blaKPC genes are beta-lactamases that can hydrolize cabapenems, which are
last-line beta-lactam drugs. Though very closely related there are functional
differences in substrate specificity and inhibitor resistance.

![KPC structure/function](kpc_structure.png)

<!-- Adapted from https://confluence.ncbi.nlm.nih.gov/display/PD/KPC+family+phylogeny -->

## Step 1: Download FASTA file of all blaKPC alleles from the Reference Gene Catalog

For this project we're going to be working in the web console we already opened. If you have closed it you need to click the '__SSH__' link next to the listing for your VM in the [Compute Engine VM instances](https://console.cloud.google.com/compute/instances?project=ncbi-asm-ngs-workshop) list.


### Step 1a: Make a working directory
```shell
mkdir -p ~/project2
cd ~/project2
```

### Step 1b: Use your web browser to search for KPC alleles in the Reference Gene Catalog

Go to https://www.ncbi.nlm.nih.gov/pathogens/refgene/ and search for `blaKPC*`.

![](Project-2-1_rgc_search.png)

[Direct link](https://www.ncbi.nlm.nih.gov/pathogens/refgene/#blaKPC*)

### Step 1c: Download FASTA file of reference coding sequences

Click "Download" and select "__File type: Dataset__".

![Click Download and select File type: Dataset](Project-2-2_download1.png)

Then make sure "__Reference nucleotide__" is selected and click Download.

![Click Download](Project-2-3_download2.png)

### Step 1d: Upload the datasets file to the VM

Click the upload button to upload the .zip file to the VM

![Click Upload button](Project-2-4_upload_button.png)

Then click "__Select files__" and upload the `refgene_catalog.zip` file you downloaded from the Reference Gene Catalog.

![Select files](Project-2-5_choose_files.png)

__If the above didn't work, run the following to copy the refgene_catalog.zip file from a google bucket__

```shell
gsutil cp gs://asm-ngs-2022/project2/refgene_catalog.zip .
```

### Step 1e: Move the datasets package and extract the FASTA file

```shell
mv ~/refgene_catalog.zip ./
unzip refgene_catalog.zip
mv ncbi_dataset/data/nucleotide.fna ./kpc_cds.fna
```

## Step 2: Filter for sequences less than 297 amino-acids in length

There are a few KPC alleles with large insertions that we will exclude in this analysis to simplify demonstrationa and analysis.

### Step 2a: Download the Reference Gene Catalog table

The data behind the [Reference Gene Catalog](https://www.ncbi.nlm.nih.gov/pathogens/refgene/) is available on our FTP site at <https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/AMRFinderPlus/database/latest/ReferenceGeneCatalog.txt>. 

```shell
wget https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/AMRFinderPlus/database/latest/ReferenceGeneCatalog.txt
```

### Step 2b: Get a list of blaKPC genes < 297 amino-acids in length

We'll use `awk` to calculate the length of each element in nucleotide space and filter for those less than 297 amino acids (`genbank_stop` - `genbank_start` + 1 < 297).  For those lines that match we'll print out the `refseq_accession`, `allele`, and the length in amino-acids.

```shell
awk -F'\t' '$2 == "blaKPC" && ($17-$16+1)/3 < 297 { print $11"\t"$1"\t"($20-$19+1)/3 }' ReferenceGeneCatalog.txt > kpc_to_analyze.tab
```

`kpc_to_analyze.tab` is in the format `accession` \<tab\> `allele` \<tab\> `length`

### Step 2c: Filter and reformat the FASTA file

Filter the FASTA file for the sequences we're interested in and make convenient phylip-compatible names for visualizing on a phylogenetic tree.

```shell
while read -u 10 accession allele length
do
    seqkit grep -r -p "$accession" kpc_cds.fna | 
        sed "s/^>.*/>${accession}_${allele}_${length}/"
done 10< kpc_to_analyze.tab > kpc_to_analyze.fna
```

## Step 3: Align the sequences with Muscle

```shell
muscle -align kpc_to_analyze.fna -output kpc_to_analyze.aln.fna
```

This step should take a couple of minutes.

```
muscle -align kpc_to_analyze.fna -output kpc_to_analyze.aln.fna

muscle 5.1.linux64 [12f0e2]  32.9Gb RAM, 8 cores
Built Jan 13 2022 23:17:13
(C) Copyright 2004-2021 Robert C. Edgar.
https://drive5.com

Input: 100 seqs, avg length 882, max 888

00:00 4.6Mb  CPU has 8 cores, running 8 threads
01:57 541Mb   100.0% Calc posteriors
01:59 554Mb   100.0% Consistency (1/2)
02:01 554Mb   100.0% Consistency (2/2)
02:01 554Mb   100.0% UPGMA5
02:03 565Mb   100.0% Refining
```

## Step 4: Infer the tree using RAxML

```shell
raxml-ng --search --msa kpc_to_analyze.aln.fna --model GTR+I+G --seed 1 --redo
```

The end of the output from RAxML-NG run should look something like this:

```
Best ML tree with collapsed near-zero branches saved to: /home/aprasad/project2/kpc_to_analyze.aln.fna.raxml.bestTreeCollapsed
Best ML tree saved to: /home/aprasad/project2/kpc_to_analyze.aln.fna.raxml.bestTree
All ML trees saved to: /home/aprasad/project2/kpc_to_analyze.aln.fna.raxml.mlTrees
Optimized model saved to: /home/aprasad/project2/kpc_to_analyze.aln.fna.raxml.bestModel

Execution log saved to: /home/aprasad/project2/kpc_to_analyze.aln.fna.raxml.log

Analysis started: 21-Sep-2022 18:02:17 / finished: 21-Sep-2022 18:02:56

Elapsed time: 39.329 seconds
```

## Step 5: Visualize the tree in iTOL

### Step 5a: Copy and paste into iTOL

```shell
cat kpc_to_analyze.aln.fna.raxml.bestTree
```
Copy the text of the tree.


Your tree should look like, if you don't use or change the `--seed` option above the tree might vary because of differences in the random numbers used by RAxML-NG:

```
((((NG_073466.1_blaKPC-63_294:0.001298,NG_049261.1_blaKPC-7_294:0.001286):0.000001,(((NG_076667.1_blaKPC-91_294:0.000001,NG_079893.1_blaKPC-118_294:0.001293):0.001334,(((NG_081699.1_blaKPC-130_294:0.001298,(NG_071204.1_blaKPC-78_294:0.001311,NG_080778.1_blaKPC-125_294:0.000001):0.001309):0.000001,(NG_049252.1_blaKPC-19_294:0.002706,(NG_065878.1_blaKPC-46_294:0.001300,(((NG_073465.1_blaKPC-62_294:0.001304,(NG_079890.1_blaKPC-115_292:0.002847,NG_079233.1_blaKPC-92_292:0.000001):0.001353):0.000001,NG_076680.1_blaKPC-94_293:0.000001):0.000001,NG_070739.1_blaKPC-66_292:0.000001):0.000001):0.000001):0.000001):0.000001,(NG_078032.1_blaKPC-98_294:0.001285,(NG_049254.1_blaKPC-21_294:0.001310,NG_052862.1_blaKPC-27_294:0.000001):0.001300):0.000001):0.000001):0.000001,NG_049257.1_blaKPC-3_294:0.000001):0.000001):0.000001,((((NG_074718.1_blaKPC-69_296:0.001284,(((NG_074715.1_blaKPC-48_294:0.001289,NG_074714.1_blaKPC-47_294:0.001287):0.000001,NG_063841.1_blaKPC-39_294:0.000001):0.000001,NG_081071.1_blaKPC-127_296:0.001282):0.001277):0.000001,(NG_064726.1_blaKPC-40_296:0.001286,NG_052581.1_blaKPC-28_292:0.000001):0.000001):0.000001,(NG_068176.1_blaKPC-53_296:0.000001,(((NG_079897.1_blaKPC-122_294:0.001285,NG_070180.1_blaKPC-61_294:0.001296):0.000001,NG_049246.1_blaKPC-13_294:0.002597):0.000001,(NG_068016.1_blaKPC-56_294:0.001286,NG_071203.1_blaKPC-49_294:0.001295):0.000001):0.000001):0.000001):0.000001,((NG_076666.1_blaKPC-90_296:0.000001,(NG_051167.1_blaKPC-25_296:0.000001,(NG_079894.1_blaKPC-119_294:0.001310,(NG_068177.1_blaKPC-55_294:0.001325,(NG_079231.1_blaKPC-83_294:0.001311,(((((((((((NG_070743.1_blaKPC-75_294:0.001308,(((((((((NG_073471.1_blaKPC-82_296:0.000001,(NG_079891.1_blaKPC-116_294:0.001308,((((NG_065877.1_blaKPC-45_294:0.001320,((((((NG_080779.1_blaKPC-126_294:0.000001,NG_074721.1_blaKPC-85_294:0.001284):0.000001,NG_070740.1_blaKPC-72_294:0.001311):0.001257,(NG_070895.1_blaKPC-71_295:0.000001,((NG_073467.1_blaKPC-64_295:0.002546,(NG_079896.1_blaKPC-121_295:0.000001,NG_074717.1_blaKPC-68_296:0.000001):0.000001):0.001225,NG_079889.1_blaKPC-114_296:0.000001):0.000001):0.001879):0.001985,NG_067226.1_blaKPC-54_294:0.001310):0.000001,NG_064728.1_blaKPC-43_294:0.001318):0.000001,NG_064727.1_blaKPC-42_294:0.001318):0.000001):0.000001,NG_074723.1_blaKPC-87_293:0.000001):0.000001,NG_049251.1_blaKPC-18_294:0.001310):0.000001,(((NG_049255.1_blaKPC-22_294:0.001336,NG_049249.1_blaKPC-16_294:0.002643):0.000001,NG_049250.1_blaKPC-17_294:0.000001):0.000001,NG_061612.1_blaKPC-37_294:0.001329):0.001318):0.000001):0.000001):0.000001,(NG_054685.1_blaKPC-30_294:0.000001,NG_049256.1_blaKPC-24_294:0.001319):0.001309):0.000001,NG_073470.1_blaKPC-81_293:0.000001):0.000001,NG_081700.1_blaKPC-131_294:0.001318):0.000001,NG_070178.1_blaKPC-59_294:0.001311):0.000001,NG_074720.1_blaKPC-84_294:0.001335):0.000001,NG_070897.1_blaKPC-77_294:0.001380):0.000001,(NG_074722.1_blaKPC-86_294:0.001028,NG_068508.1_blaKPC-57_294:0.001088):0.000518):0.000001,NG_051469.1_blaKPC-26_294:0.001310):0.000001):0.000001,(NG_079230.1_blaKPC-112_290:0.000001,(NG_049247.1_blaKPC-14_292:0.000001,(NG_079232.1_blaKPC-89_294:0.001285,NG_081070.1_blaKPC-100_294:0.000001):0.001303):0.000001):0.000001):0.000001,((NG_049243.1_blaKPC-10_294:0.001307,(((NG_049248.1_blaKPC-15_294:0.009645,NG_049258.1_blaKPC-4_294:0.000001):0.001337,NG_079895.1_blaKPC-120_294:0.001313):0.000001,NG_049259.1_blaKPC-5_294:0.000001):0.000001):0.001314,NG_049244.1_blaKPC-11_294:0.000001):0.001305):0.000001,NG_074724.1_blaKPC-88_294:0.001310):0.000001,((NG_049260.1_blaKPC-6_294:0.000001,NG_049262.1_blaKPC-8_294:0.001326):0.001332,NG_070742.1_blaKPC-74_292:0.000001):0.000001):0.000001,NG_060524.1_blaKPC-35_294:0.001326):0.000001,NG_049245.1_blaKPC-12_294:0.001320):0.000001,NG_049253.1_blaKPC-2_294:0.000001):0.000001,NG_070179.1_blaKPC-60_294:0.001310):0.000001,NG_079888.1_blaKPC-113_295:0.000001):0.000001,NG_078037.1_blaKPC-96_294:0.001330):0.000001):0.000001):0.000001):0.000001):0.000001):0.001211,NG_073468.1_blaKPC-65_296:0.000001):0.000001):0.000001):0.000001,((NG_067224.1_blaKPC-51_294:0.003867,((NG_055494.1_blaKPC-31_294:0.000001,(NG_076681.1_blaKPC-95_294:0.001259,((NG_056170.1_blaKPC-33_294:0.000001,NG_067225.1_blaKPC-52_295:0.000001):0.000001,NG_078063.1_blaKPC-102_294:0.001304):0.001275):0.000001):0.000001,(NG_074719.1_blaKPC-70_294:0.001267,(NG_055495.1_blaKPC-32_294:0.000001,NG_081072.1_blaKPC-128_294:0.001258):0.001255):0.000001):0.000954):0.000458,NG_062357.1_blaKPC-38_294:0.001293):0.000001,(NG_060569.1_blaKPC-23_294:0.001299,NG_061389.1_blaKPC-36_294:0.001295):0.000001);
```

Go go iTOL at __<https://itol.embl.de/upload.cgi>__ and copy and paste your tree into the upload box.

You can see your tree, but we'll add an annotation file to color branches so we can see the length variation more easily.

### Step 5b: Generate iTOL annotation file

Download a short perl script to generate the annotation file.

```shell
wget https://raw.githubusercontent.com/wiki/ncbi/workshop-asm-ngs-2022/generate_itol_annotation.pl
```
Check out the [script contents](https://raw.githubusercontent.com/wiki/ncbi/workshop-asm-ngs-2022/generate_itol_annotation.pl).

### Step 5c: Run `generate_itol_annotation.pl` to get an annotation file for iTOL

```shell
perl generate_itol_annotation.pl kpc_to_analyze.tab > kpc_itol_annotation.txt
```
Running this script produces a warning that can be ignored.

### Step 5d: Download the iTOL file

First get the path

```shell
echo $HOME/project2/kpc_itol_annotation.txt
```

Copy the output of that command (e.g.,: `/home/aprasad/project2/kpc_itol_annotation.txt`)

Click the download icon in the upper right of the terminal window and paste in the path you copied above.

If that's not working download it directly from here: [kpc_itol_annotation.txt](kpc_itol_annotation.txt)

### Step 5e: Upload the annotation file to color the taxon names

Click the "__Datasets__" tab in iTOL and then the "__Upload annotation files__" button.
![Datasets - Upload annotation files](Project-2-6_itol_upload_annotation.png)

Select the [`kpc_itol_annotation.txt`](kpc_itol_annotation.txt) file and upload.

## Discussion

![KPC tree](Project-2-7_itol_tree.svg)

Two conclusions:

1. "Star topology" indicates a recent radiation from ancestor sequence with little resolution in the tree. Little data to verify exact branching pattern.
2. Likely multiple independent mutational events leading to size differences.

---------------------------------------------
## End of Project 2

Continue on to [Project 3](Project-3)

