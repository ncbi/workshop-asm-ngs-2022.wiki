# Introduction
## Learning Objectives
* How to Access SRA data in GCP's BigQuery
* How to run common queries against SRA metadata in BigQuery
* Different methods for retrieving SRA data in the Cloud
* One approach to assessing reference genome coverage
* How to query SARS-CoV-2 SRA data using precalculated variant calling results in BigQuery
## Background Knowledge
* General familiarity with writing SQL queries
    * A google search for SQL basics will reveal a number of decent tutorials
* General familiarity with Next-Generation Sequencing (NGS) data
* General familiarty with variant calling and the VCF files format
    * The VCF specification can be found [here](https://samtools.github.io/hts-specs/VCFv4.2.pdf)
## Help Documentation
* General documention on finding and downloading SRA data can be found [here](https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/)
* Documentation on the SRA TAxonomy Analysis Tool (STAT) can be found [here](https://www.ncbi.nlm.nih.gov/sra/docs/sra-taxonomy-analysis-tool/#:~:text=The%20NCBI%20SRA%20Taxonomy%20Analysis,reads%20within%20a%20sequencing%20run.)
* General documentation on SRA cloud resources can be found [here](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud/)
* Documentation on NCBI's SARS-CoV-2 Variant Calling Pipeline can be found [here](https://www.ncbi.nlm.nih.gov/sra/docs/sars-cov-2-variant-calling/)
* GCP BigQuery documentation can be found [here](https://cloud.google.com/bigquery/docs/)
* Documentation on the SRAToolkit can be found at the associated [GitHub page](https://github.com/ncbi/sra-tools/wiki)
* minimap2 documentation can be found [here](https://lh3.github.io/minimap2/minimap2.html)
* samtools documentation can be found [here](http://www.htslib.org/doc/)
* jq documentation can be found [here](https://stedolan.github.io/jq/manual/)
* gnuplot documentation can be found [here](http://www.gnuplot.info/documentation.html)
## Other Resources
* The AWS Open Data Program can be found [here](https://aws.amazon.com/opendata/)
* Documentation on GCP Public Datasets can be found [here](https://cloud.google.com/bigquery/public-data/)
* AWS Athena documentation can be found [here](https://docs.aws.amazon.com/athena/index.html)
* The initial publication on STAT can be found [here](https://pubmed.ncbi.nlm.nih.gov/34544477/)