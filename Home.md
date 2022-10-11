2022 ASM NGS Pre-conference workshop
====================================

## Microbial Pathogen and SARS-CoV-2 Resources in the Cloud

This is the pre-conference workshop wiki where we'll take you through the projects used for the conference.


Workshop organization
----------------------
- [Setup](Setup)
- Part 1: SRA and NCBI Virus
    + [Introduction](Introduction)
    + [Background](Background)
    + [Introductory Exercises](Exercises)
    + Projects
        + [Project A](Project_A): Find SARS-CoV-2 data with paired Illumina and ONT samples, generated using ARTICv3
        + [Project B](Project_B): Find SARS-CoV-2 data with low reference coverage
        + [Project C](Project_C): Find variant calls that are common between paired Illumina and ONT SARS-CoV-2 records
- Part 2: NCBI Pathogen Detection
	+ [Background](pathogen_background.pptx)
	+ Exercises
		+ [Project 1:](Project-1) Use BigQuery to search MicroBIGG-E and Isolates data
        + [Project 2:](Project-2) Build a phylogeny of reference blaKPC alleles
		+ [Project 3:](Project-3) Look for evidence of positively selected sites in blaKPC genes

Workshop goals
---------------
- Demonstrate use of BigQuery in the Google Cloud Console and commandline `bq` 
- Show how BigQuery can be used to do analysis of microbigge, isolates, and isolate_exceptions tables and how they relate to the web interface
- Demonstrate downloading sequences and phylogenetic analysis from the Reference Gene Catalog and visualization using iTOL
- Demonstrate using `gsutil` to download MicroBIGG-E contig sequences from cloud storage buckets
- Demonstrate the use of seqkit to perform some common operations on FASTA files
- Show how to slice out coding sequences from contig sequences and perform simple selection analysis on genes in MicroBIGG-E

