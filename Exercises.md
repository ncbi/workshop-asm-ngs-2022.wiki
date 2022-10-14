# Exercise 1: Review metadata table contents and help docs

## Add nih-sra-datastore to your datasets

You will want to pin the SRA dataset to your BigQuery Console to make it easier to access and explore the available metadata. Click the “Add Data” button on the upper left side of the screen, in the Explorer panel.

![bigquery-pin](https://user-images.githubusercontent.com/33350988/195165914-3437fd5a-565f-4861-9d75-3c5aa330d19a.PNG)

Next, select “Pin a project by name”, paste “nih-sra-datastore” into the Project name box and click Pin. It will now appear on the left side of the 	page in the Explorer panel.

## Inspect table schema, details, and preview

Click the triangle ‘expand node’ next to the pinned ‘nih-sra-datastore’ entry in the left-hand Explorer panel to see the contents of the project. Then click the triangle ‘expand node’ next to the ‘sra’ entry to reveal the metadata table. Click on the metadata table to open it in the main window. 

![bq_metadata_details](https://user-images.githubusercontent.com/33350988/195166377-f680179b-397e-4212-8aaa-e43ef1ec22fb.PNG)

You may then click on the ‘Schema’, ‘Details’, and ‘Preview’ tabs to further explore the contents of the table. The Schema tab gives information about the name of each field in the table and how that field is encoded (timestamp, string, integer, etc.). The Details tab provides information about the data underlying the table, such as the last time it was updated and how many rows the table contains. Finally, the Preview tab shows the first few rows of the table so you can get a firsthand understanding of the organization and contents of the table.

## Compare BigQuery table contents to run selector

The SRA Run Selector allows users to search for SRA records via accession of Studies, Samples, Experiments, or Runs. Multiple query terms can be included by using a comma separated list of accessions. The requested records are displayed in a table format with 1 Run per row. Information common to all records in the query is displayed at the top under the 'Common Fields' section, while remaining metadata fields that vary between runs are included in the table underneath. 

Some metadata fields can be used as filters to limit your output to a subset of the full query result and once filtering and selection of your Runs of interest is complete, the dataset can be downloaded as a list of Run accessions or a table of Runs including the metadata fields. Note that this BigQuery table includes information from the SRA record as well as associated BioSample and Bioproject Records. 

Compare what you see in the BigQuery table to what is available in run selector, such as for [PRJNA839090](https://trace.ncbi.nlm.nih.gov/Traces/study/?acc=PRJNA839090&f=ww_sample_matrix_sam_s%3An%3Apost%2520grit%2520removal%3Ac&o=acc_s%3Aa). Note that there are more fields available in BigQuery than in run selector.

![run_selector](https://user-images.githubusercontent.com/33350988/195166432-99975a2a-1bc4-4058-945f-60a66777a5aa.PNG)

## Reference existing help documentation and ask any questions you might have

Looking at what is available in BigQuery, noting differences between what is available in run selector and in BigQuery, and referencing our [help documentation](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-metadata-table/), do you still have any questions?

----------------------------------------------------
# Exercise 2: Review taxonomy table and help docs

## Intro to nested interval indexing

For reference, see [Tropashko, 2004](https://arxiv.org/abs/cs/0402051). Briefly, for tree-like hierarchical structures, each node in the tree can be encode as a tuple, T1: (a, b), such that a < b. If we ensure that each child tuple, T2: (c, d), falls within the range of T1, such that a<=c<b and a<=d<b; we can use these indices to quickly and easily identify all nodes above and below a given node.

## Inspect table schema, details, and preview

Click the triangle ‘expand node’ next to the pinned ‘nih-sra-datastore’ entry in the left-hand Explorer panel to see the contents of the project. Then click the triangle ‘expand node’ next to the ‘sra_tax_analysis_tool’ entry to reveal the constituent tables. Click on the taxonomy table to open it in the main window. 

![bq_tax_schema](https://user-images.githubusercontent.com/33350988/195206582-8da58eb9-5ed2-4e8e-8cbf-d47a6052b11b.PNG)

You may then click on the ‘Schema’, ‘Details’, and ‘Preview’ tabs to further explore the contents of the table. The Schema tab gives information about the name of each field in the table and how that field is encoded (timestamp, string, integer, etc.). The Details tab provides information about the data underlying the table, such as the last time it was updated and how many rows the table contains. Finally, the Preview tab shows the first few rows of the table so you can get a firsthand understanding of the organization and contents of the table.

## Compare BigQuery table contents to the taxonomy web page

Compare what you see in the BigQuery table, to what is available in [NCBI Taxonomy](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi). Note that there is more information available on the website than in BigQuery.

![taxonomy1](https://user-images.githubusercontent.com/33350988/195207469-75721fd2-27d9-46ae-ae34-3760dc06d980.PNG)

![taxonomy2](https://user-images.githubusercontent.com/33350988/195207493-83072f6f-4a4c-494b-987f-4c5c5072653c.PNG)

## Reference existing help documentation and ask any questions you might have

Looking at what is available in BigQuery, noting differences between what is available in Taxonomy and in BigQuery, and referencing our [help documentation](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-taxonomy-table/), do you still have any questions?

----------------------------------------------------
# Exercise 3: Review STAT results table and help docs

## Inspect table schema, details, and preview 

Click the triangle ‘expand node’ next to the pinned ‘nih-sra-datastore’ entry in the left-hand Explorer panel to see the contents of the project. Then click the triangle ‘expand node’ next to the ‘sra_tax_analysis_tool’ entry to reveal the constituent tables. Click on the taxonomy table to open it in the main window. 

![bq_stat_preview](https://user-images.githubusercontent.com/33350988/195207922-5fc44f5d-fbb1-4855-948d-ffcce6b325b1.PNG)

You may then click on the ‘Schema’, ‘Details’, and ‘Preview’ tabs to further explore the contents of the table. The Schema tab gives information about the name of each field in the table and how that field is encoded (timestamp, string, integer, etc.). The Details tab provides information about the data underlying the table, such as the last time it was updated and how many rows the table contains. Finally, the Preview tab shows the first few rows of the table so you can get a firsthand understanding of the organization and contents of the table. Note that the ileft and iright values as unique per SRA record and that each record may have multiple rows, one for each taxa detected.

## Compare BigQuery table contents to the run analysis web page 

The SRA Run Analysis page allows users to see a representation of the results of STAT for each record in SRA, to assess what taxa might be present in the record. 

![analysis_tab](https://user-images.githubusercontent.com/33350988/195212521-35f55bd0-79da-4cfe-8ca5-f7022a730310.PNG)

Compare what you see in the BigQuery table, to what is exailable on the run analysis page, such as for [SRR21803617](https://trace.ncbi.nlm.nih.gov/Traces/?view=run_browser&acc=SRR21803617&display=analysis ). Note that there are more fields available in BigQuery than on the run analysis page.

## Reference existing help documentation and ask any questions you might have

Looking at what is available in BigQuery, noting differences between what is available on the run analysis web page and in BigQuery, and referencing our [help documentation](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-taxonomy-analysis-table/), do you still have any questions?

----------------------------------------------------
# Exercise 4: Review VCF results table and help docs

## Find nih-sequence-read in the bigquery-open-data dataset

As done previously, you will want to pin the the bigquery-public-data dataset to your BigQuery Console to make it easier to access and explore the available metadata. Click the “Add Data” button on the upper left side of the screen, in the Explorer panel, select “Pin a project by name”, paste “bigquery-public-data” into the Project name box and click Pin. It will now appear on the left side of the page in the Explorer panel. Scroll until you find the "nih-sequence-read."

![variations](https://user-images.githubusercontent.com/33350988/195727118-2d695dc4-dbe0-4220-9db3-e319c47e2a5b.PNG)

## Inspect table schema, details, and preview 

Click the triangle ‘expand node’ next to the ‘sra’ entry to reveal the metadata table. Click on the metadata table to open it in the main window. 

![variations_schema](https://user-images.githubusercontent.com/33350988/195727583-1b60402b-9a17-4211-ba69-38c63ffb762d.PNG)

You may then click on the ‘Schema’, ‘Details’, and ‘Preview’ tabs to further explore the contents of the table. The Schema tab gives information about the name of each field in the table and how that field is encoded (timestamp, string, integer, etc.). The Details tab provides information about the data underlying the table, such as the last time it was updated and how many rows the table contains. Finally, the Preview tab shows the first few rows of the table so you can get a firsthand understanding of the organization and contents of the table.

## Reference existing help documentation and ask any questions you might have

Looking at what is available in BigQuery, and referencing our [help documentation](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-annotated-variations-table/), do you still have any questions?
