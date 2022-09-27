[2022 ASM NGS workshop](Home)
- [Setup](Setup)
- [Project 1](Project-1)
    - [Introduction](Project-1#introduction)
    - [Background](Project-1#background)
        - [Isolates browser](Project-1#isolates-browser)
        - [MicroBIGG-E](Project-1#microbigg-e-microbial-browser-for-identification-of-genetic-and-genomic-elements)
        - [BigQuery Cloud Console](Project-1#bigquery-cloud-console)
    - Exercises
        - [Exercise 1](Project-1#exercise-1-connect-to-bigquery-and-examine-tables)
        - [Exercise 2](Project-1#exercise-2-examine-tables-and-compare-to-web-interface)
- [Project 2](Project-2) Generate tree of KPC alleles to examine evolution of size variants
    - [Background](Project-2#some-background)
    - [Step 1](Project-2#step-1-download-fasta-file-of-all-blakpc-alleles-from-the-reference-gene-catalog) Download FASTA file of all blaKPC alleles from the Reference Gene Catalog
        - [Step 1a](Project-2#step-1a-make-a-working-directory) Make a working directory
        - [Step 1b](Project-2#step-1b-use-your-web-browser-to-search-for-kpc-alleles-in-the-reference-gene-catalog) Use your web browser to search for KPC alleles in the Reference Gene Catalog
        - [Step 1c](Project-2#step-1c-download-fasta-file-of-reference-coding-sequences) Download FASTA file of reference coding sequences
        - [Step 1d](Project-2#step-1d-upload-the-datasets-file-to-the-vm) Upload the datasets file to the VM
        - [Step 1e](Project-2#step-1e-move-the-datasets-package-and-extract-the-fasta-file) Move the datasets package and extract the FASTA file
    - [Step 2](Project-2#step-2-filter-for-sequences-less-than-297-amino-acids-in-length) Filter for sequences less than 297 amino-acids in length
        - [Step 2a](Project-2#step-2a-download-the-reference-gene-catalog-table) Download the Reference Gene Catalog table
        - [Step 2b](Project-2#step-2b-get-a-list-of-blakpc-genes--297-amino-acids-in-length) Get a list of blaKPC genes < 297 amino-acids in length
        - [Step 2c](Project-2#step-2c-filter-and-reformat-the-fasta-file) Filter and reformat the FASTA file
    - [Step 3](Project-2#step-3-align-the-sequences-with-muscle) Align the sequences with Muscle
muscle
    - [Step 4](Project-2#step-4-infer-the-tree-using-raxml) Infer the tree using RAxML
raxml
    - [Step 5](Project-2#step-5-visualize-the-tree-in-itol) Visualize the tree in iTOL
        - [Step 5a](Project-2#step-5a-copy-and-paste-into-itol) Copy and paste into iTOL
        - [Step 5b](Project-2#step-5b-generate-itol-annotation-file) Generate iTOL annotation file
        - [Step 5c](Project-2#step-5c-run-generate_itol_annotationpl-to-get-an-annotation-file-for-itol) Run generate_itol_annotation.pl to get an annotation file for iTOL
        - [Step 5d](Project-2#step-5d-download-the-itol-file) Download the iTOL file
        - [Step 5e](Project-2#step-5e-upload-the-annotation-file-to-color-the-taxon-names) Upload the annotation file to color the taxon names
    - [Discussion](Project-2#discussion)
- [Project 3](Project-3) Selection analysis on 293-aa blaKPC genes
    - [Background](Project-3#background)
    - [Step 1](Project-3#step-1-get-a-list-of-contigs-with-sequences-of-interest) Get a list of contigs with sequences of interest
        - [Step 1a](Project-3#step-1a-create-a-working-directory-for-this-project) Create a working directory for this project
        - [Step 1b](Project-3#step-1b-use-bigquery-to-get-a-list-of-contigs-with-kpc-genes) Use BigQuery to get a list of contigs with KPC genes
        - [Step 1c](Project-3#step-1c-how-many-contigs-are-we-looking-at) How many contigs are we looking at?
    - [Step 2](Project-3#step-2-download-contig-sequences) Download contig sequences
        - [Step 2a](Project-3#step-2a-download-a-subset-of-the-sequences) Download a subset of the sequences
        - [Step 2b](Project-3#step-2b-copy-in-tarball-of-all-contigs) Copy in tarball of all contigs
    - [Step 3](Project-3#step-3-cut-out-coding-sequences) Cut out coding sequences
        - [Step 3a](Project-3#step-3a-reformat-fasta-contig-identifiers-and-combine-to-one-file) Reformat FASTA contig identifiers and combine to one file
        - [Step 3b](Project-3#step-3b-create-bed-file-of-coordinates-we-want-to-cut-out) Create BED file of coordinates we want to cut out
        - [Step 3c](Project-3#step-3c-cut-out-coding-sequence) Cut out coding sequence
    - [Step 4](Project-3#step-4-prepare-sequences-for-selection-analysis) Prepare sequences for selection analysis
    - [Step 5](Project-3#step-5-use-raxml-to-infer-a-tree) Use RAxML to infer a tree
    - [Step 6](Project-3#step-6-run-fubar-test-with-hyphy) Run FUBAR test with HyPhy
    - [Discussion](Project-3#discussion)



