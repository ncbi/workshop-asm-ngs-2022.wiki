# Project A: Find variant calls that are common between paired Illumina and ONT SARS-CoV-2 records

## Step 1: Different approaches to filtering by mutation

TEXT

### Query 1: Filtering by genomic position in nucleotide space 

TEXT

        select * 
        from `bigquery-public-data`.nih_sequence_read.annotated_variations
        where POS > 1000 and POS < 2000 

### Query 2: Filtering by mutation types

TEXT

        select * 
        from `bigquery-public-data`.nih_sequence_read.annotated_variations
        where EFFECT like "NON_SYNONYMOUS%" 

### Query 3: Filtering by associated protein

TEXT

        select * 
        from `bigquery-public-data`.nih_sequence_read.annotated_variations
        where protein_name = "S" 

### Query 4: Filtering by read support

TEXT

        select * 
        from `bigquery-public-data`.nih_sequence_read.annotated_variations
        where DP >= 100 and G_AD_2 >49 AND G_AD_2/DP >=0.15 

## Step 2: Combine what's been learned in Projects A, B and C thus far

TEXT

### Query 5: Putting it all together

TEXT

    with pairs as (  
        select *   
        from nih-sra-datastore.sra.metadata   
        where lower(organism) = "severe acute respiratory syndrome coronavirus 2"  
            and biosample in (select distinct biosample from nih-sra-datastore.sra.metadata where lower(platform) = "illumina")  
            and biosample in (select distinct biosample from nih-sra-datastore.sra.metadata where lower(platform) = "oxford_nanopore") 
            and acc not in ("") 
        ), 
    runs as ( 
        select *  
        from pairs,  
        unnest(attributes) a  
        where lower(a.k) in ("artic_primer_version_exp", "primers_sam", "amplicon__pcr_primer_protocol_run", "primer_design_sam", "artic_primers_sam", 
        "artic_protocol_version_exp", "artic_barcode_identifiers_sam", "amplification_method_sam", "sequencing_protocol_name_run", 
        "amplicon_pcr_primer_scheme_run") and lower(a.v) like "%3"  
    ), 
    vars as ( 
        select run as acc, concat(REF, POS, ALT) as nt_var, concat(protein_name, ':', variation) as aa_var   
        from `bigquery-public-data`.nih_sequence_read.annotated_variations
        where DP >= 100 and G_AD_2 >49 AND G_AD_2/DP >=0.15 and run in (select distinct acc from runs) 
    ), 
    paired_vars as ( 
        select biosample, nt_var, aa_var, string_agg(distinct platform, " & " order by platform) as platforms 
        from runs 
        join vars using (acc) 
        group by biosample, nt_var, aa_var 
    ) 
    select count(distinct biosample) as samples, nt_var, aa_var, paired_vars.platforms 
    from paired_vars 
    group by nt_var, aa_var, paired_vars.platforms 
    order by aa_var desc, samples desc 

## Step 3: Describe our resulting dataset

TEXT

## Query 6: Finding average read support per group

TEXT

    with pairs as (  
        select *   
        from nih-sra-datastore.sra.metadata   
        where lower(organism) = "severe acute respiratory syndrome coronavirus 2"  
            and biosample in (select distinct biosample from nih-sra-datastore.sra.metadata where lower(platform) = "illumina")  
            and biosample in (select distinct biosample from nih-sra-datastore.sra.metadata where lower(platform) = "oxford_nanopore") 
            and acc not in ("") 
        ), 
    runs as ( 
        select *  
        from pairs,  
        unnest(attributes) a  
        where lower(a.k) in ("artic_primer_version_exp", "primers_sam", "amplicon__pcr_primer_protocol_run", "primer_design_sam", "artic_primers_sam", 
        "artic_protocol_version_exp", "artic_barcode_identifiers_sam", "amplification_method_sam", "sequencing_protocol_name_run", 
        "amplicon_pcr_primer_scheme_run") and lower(a.v) like "%3"  
    ), 
    vars as ( 
        select run as acc, concat(REF, POS, ALT) as nt_var, concat(protein_name, ':', variation) as aa_var   
        from `bigquery-public-data`.nih_sequence_read.annotated_variations
        where DP >= 100 and G_AD_2 >49 AND G_AD_2/DP >=0.15 and run in (select distinct acc from runs) 
    ), 
    paired_vars as ( 
        select biosample, nt_var, aa_var, string_agg(distinct platform, " & " order by platform) as platforms 
        from runs 
        join vars using (acc) 
        group by biosample, nt_var, aa_var 
    ) 
    select count(distinct acc) as runs, avg(DP) as avg_dp, min(DP) as min_dp, max(DP) as max_dp, avg(G_AD_2) as avg_altdp, min(G_AD_2) as min_altdp, 
    max(DP) as max_altdp, avg(G_AD_2/DP) as avg_af, min(G_AD_2/DP) as min_af, max(G_AD_2/DP) as max_af, paired_vars.platforms 
    from paired_vars 
    join ( 
        select * 
        from vars 
        join runs using (acc) 
    ) using(biosample) 
    group by paired_vars.platforms 
    order by runs desc 
