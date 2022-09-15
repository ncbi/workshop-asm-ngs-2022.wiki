# Project 4: Selection analysis on 293-aa blaKPC genes

## Background

BlaKPC is an important resistance gene to carbapenemases which are a family of beta-lactamases that are usually used as the last-line of defense to highly resistant organisms.  
The most common blaKPC allele is blaKPC-2, which is a 293 amino acid protein that we find in about 17,000 isolates in the Pathogen Detection system.
Insertions near the Omega loop are known to affect substrate binding and phenotype, but to our knowledge publications have not come out investigating positive selection on amino-acid substitutions in blaKPC.
Here we look at all the 293-aa blaKPC genes in MicroBIGG-E to see if we can find sites under positive selection in this enzyme.


## Step 1: Get a list of contigs with sequences of interest

### Step 1a: Create a working directory for this project

```shell
mkdir -p ~/project4
cd ~/project4
```

### Step 1b: Use BigQuery to get a list of contigs with KPC genes

```shell
bq query --use_legacy_sql=false --max_rows 50000 '
SELECT contig_acc, contig_url, start_on_contig, end_on_contig, strand, element_symbol
FROM `ncbi-pathogen-detect.pdbrowser.microbigge`
WHERE element_symbol LIKE "blaKPC%"
AND element_length = 293
AND amr_method IN ("EXACTX", "EXACTP", "ALLELEX", "ALLELEP", "BLASTX", "BLASTP")
' > 293aa_kpc_contigs.out
```

Lets take a look at the results

```shell
head 293aa_kpc_contigs.out
```

```
+----------------------+----------------------------------------------------------------------------------------------+-----------------+---------------+--------+----------------+
|      contig_acc      |                                          contig_url                                          | start_on_contig | end_on_contig | strand | element_symbol |
+----------------------+----------------------------------------------------------------------------------------------+-----------------+---------------+--------+----------------+
| DAGJCA010000251.1    | gs://ncbi-pathogen-assemblies/Klebsiella/858/709/DAGJCA010000251.1.fna.gz                    |             152 |          1033 | +      | blaKPC         |
| DAGFMJ010000187.1    | gs://ncbi-pathogen-assemblies/Klebsiella/874/735/DAGFMJ010000187.1.fna.gz                    |             308 |          1189 | +      | blaKPC         |
| DAGAHK010000102.1    | gs://ncbi-pathogen-assemblies/Klebsiella/1019/705/DAGAHK010000102.1.fna.gz                   |           10658 |         11539 | +      | blaKPC         |
| DAFWJT010000348.1    | gs://ncbi-pathogen-assemblies/Klebsiella/1141/057/DAFWJT010000348.1.fna.gz                   |             165 |          1046 | +      | blaKPC         |
| DAJACB010000057.1    | gs://ncbi-pathogen-assemblies/Escherichia_coli_Shigella/1386/299/DAJACB010000057.1.fna.gz    |            7204 |          8085 | +      | blaKPC-3       |
| NZ_KL407350.1        | gs://ncbi-pathogen-assemblies/Klebsiella/33/733/NZ_KL407350.1.fna.gz                         |           26561 |         27442 | +      | blaKPC-3       |
| NZ_LAKK01000012.1    | gs://ncbi-pathogen-assemblies/Klebsiella/66/427/NZ_LAKK01000012.1.fna.gz                     |         3087593 |       3088474 | +      | blaKPC-3       |
```

We'll use the fact that the `contig_acc` matches the filename in the contig_url in [Step 3](#step-3-cut-out-coding-sequences) below.

### Step 1c: How many contigs are we looking at?

```shell
wc -l 293aa_kpc_contigs.out
```

```
25849 293aa_kpc_contigs.out
```

Number of lines minus the header and footer 
25,849 - 4 = 25,845 contigs

It's not too large a number so we don't have to worry that much about performance, though we will cut down one of the steps for the purposes of this course. Other parallelized approaches can be used for much larger datasets.

## Step 2: Prepare a Google Batch job to extract the coding sequences

We're using [Google Batch](https://cloud.google.com/batch/docs/get-started) to do this in parallel because it takes about 25 minutes to copy and extract all ~25,000 files onto the VM just using normal `gsutil` commands. If I were doing this normally I would probably just do that, but we're using Google Batch because as the number of sequences gets larger that time can get prohibitive. 

### Step 2a: Prepare lists of extraction jobs split into 20 jobs

In the [Setup](Setup) you should have created a bucket named `asmngs-$USER`. If not you can run `gsutil mb gs://asmngs-$USER` to create one.

```shell
mkdir joblist
# get the list of contigs to copy
fgrep 'gs://' 293aa_kpc_contigs.out | awk '{print $4}' | sort -u > contig_urls
# split them into 20 smaller lists
split -n 20 -d contig_urls joblist/contig_urls_
# copy the contig URL files to your bucket
gsutil -m cp -r joblist gs://asmngs-$USER/project4/joblist
gsutil cp 293aa_kpc_contigs.out gs://asmngs-$USER/project4/
```

### Step 2b: Create a script to extract a set of proteins from their contig files

This is the script that we will be running in parallel using Google Batch
```shell
#!/bin/bash

export PATH="$PATH:/snap/bin"

# get the job number
jobnum=$1
jobnum=$(( $jobnum + 1 ))
echo -n "Extracting CDS job number $jobnum"
echo "Running in $PWD"

# Get the path to the file containing the URLs for this job
contig_file_url=`gsutil ls gs://asmngs-USERNAMEHERE/project4/joblist | awk "NR==$jobnum{print}"`

# Copy that file to the current directory
gsutil cp $contig_file_url .

# Get the name of the file from the URL
contig_base=`basename $contig_file_url`

mkdir contigs

# first copy the files locally to process
cat $contig_base | gsutil -m cp -I contigs

for file in contigs/*
do
    contig=`basename $file .fna.gz`
    zcat $file | sed "s/^>.*/>$contig/"
done > contigs.fna

# Copy the SQL results and use them to create bed file of coordinates we want
# to cut out
gsutil cp gs://asmngs-USERNAMEHERE/project4/293aa_kpc_contigs.out .
fgrep -f $contig_base 293aa_kpc_contigs.out \
    | awk '{print $2"\t"$6-1"\t"$8"\t"$12"\t1\t"$10}' > kpc_cds.bed

# Extract the coding sequences
cat contigs.fna | seqkit subseq --bed kpc_cds.bed > kpc_cds.$contig_base.fna

# Copy the resulting file to the storage bucket
gsutil cp kpc_cds.$contig_base.fna gs://asmngs-USERNAMEHERE/project4
END

# change the script above to put in our username
perl -pi.bak -e "s/USERNAMEHERE/$USER/g" extract_cds.sh
```

To give Google batch access to this file we'll copy it to the bucket

```shell
chmod 755 extract_cds.sh
gsutil cp extract_cds.sh gs://asmngs-$USER/project4
```


### Step 2c: Prepare the Google Batch job .json file

#### Background

First some background on [Google Batch](https://cloud.google.com/batch/docs/get-started). Google Batch is a new product from Google Cloud designed to run batch-processing jobs in parallel. The model more closely matches the kinds of analysis pipelines often run in bioinformatics on Beowulf clusters. Unlike most of the other ways of running things in parallel it doesn't require you to program your job in a specific language, put the software in a Docker container, or manage a kubernetes cluster. I'm not sure, but it seems designed to fill the need of bioinformatic analysis pipelines. 

That said it is still a cloud product and there is some overhead to using it. To use Google Batch for our scientific pipelines we will need:

- A disk image with the software we need installed
    - For this project we'll just use the same one that we are using to work with since it has all the software we need already installed. To optimize for cost efficiency you can create a smaller more specialized image with just what you need on it, but this whole thing will only cost a couple of dollars at most so we're going for the simple solution of using an image we already know has the software we need and works.
- An "Instance template" that designates the virtual machine characteristics and the disk image to use to run the job
    - I've already created one for us to work from, but [here are instructions](Create-instance-template) to create your own.
- A Google Storage bucket for job inputs and outputs
    - Here we're using our `asmngs-$USER` bucket we created in the [Setup](Setup).
- A .json file with instructions of how to run the job

Here is an example .json file. Create it using the following command:

```shell
cat <<END > extract_cds.json
{
    "taskGroups":[
        {
        "taskSpec":{
            "runnables": [
            {
                "script": {
                "text": "bash /mnt/share/project4/extract_cds.sh \${BATCH_TASK_INDEX} 2>&1 > /mnt/share/project4/extract_cds.\${BATCH_TASK_INDEX}.out; echo Job \${BATCH_TASK_INDEX} Complete"
                }
            }
            ],
            "volumes": [
            {
                "gcs": {
                "remotePath": "asmngs-$USER"
                },
                "mountPath": "/mnt/share"
            }
            ]
        },
        "taskCount": 20
        }
    ],
    "allocationPolicy": {
        "instances": [
            {
                "instanceTemplate": "project4"
            }
        ]
    },
        "logsPolicy": {
        "destination": "CLOUD_LOGGING"
    }
}
END
```

##### A few notes on the values in this file

This block points to the script to run:
```json
            "runnables": [
            {
                "script": {
                "text": "bash /mnt/share/project4/extract_cds.sh"
                }
            }
            ],
```

This block tells Batch to mount the GS bucket `ncbi-$USER` to `/mnt/share`:
```json
            "volumes": [
            {
                "gcs": {
                "remotePath": "ncbi-$USER"
                },
                "mountPath": "/mnt/share"
            }
            ]
```

This directive says to run 20 jobs
```json
        "taskCount": 20
```

This directive says for Google batch to use the project4 Instance template to run the jobs.

```json
                "instanceTemplate": "project4"
```

### Step 3: Execute the batch job and collect the sequences

#### Step 3a: Execute the Google Batch job

```shell
gcloud beta batch jobs submit project4-$USER --location us-central1 --config extract_cds.json
```

#### Step 3b: Check the status of the jobs

To list the batch jobs in the project use the following command. You will see an entry for all the jobs in the project including all of the other students. For the list below I'm just showing a single job, you will see more.

```shell
gcloud beta batch jobs list
```
```
NAME                                                                        LOCATION     STATE
projects/ncbi-asm-ngs-workshop/locations/us-central1/jobs/project4-aprasad  us-central1  SCHEDULED
```

The state 'SCHEDULED' means there are jobs currently being scheduled to run. If you go to the [VM instances](https://console.cloud.google.com/compute/instances?project=ncbi-asm-ngs-workshop) in the console you should see lots and lots of VMs with semi-random names like `j-eeb41d68-9089-4cfc-a6e5-3229a1254139-group0-0-0zwt`. 


### Step 2a: Download a subset of the sequences

In the interests of exercise time we'll just grab 10% of the contigs using the `head -n 250` to select the first 250. To get all 25,845 you would remove `| head -250` from the commandline. Copying all 25,800 sequences from the Google Storage bucket took about 24 minutes.

```shell
mkdir contigs
# copy the contig sequences from GS bucket
time fgrep 'gs://' 293aa_kpc_contigs.out | awk '{print $4}' | head -n 250 | gsutil -m cp -I contigs
```

This should take under 20 seconds, but if you remove the `shuf -n 250` to get all 25,800 it should take about 25 minutes. For even larger numbers of contigs an approach using [Cloud Dataproc](https://cloud.google.com/dataproc/), [Google Batch](https://cloud.google.com/batch/), or [Kubernetes](https://cloud.google.com/kubernetes-engine/) clusters could speed things up.

```
...
| [25.8k/25.8k files][329.7 MiB/329.8 MiB]  99% Done 108.2 KiB/s ETA 00:00:01
real		23m16.870s
user		7m57.187s
sys		1m15.007s
```

### Step 2b: 

To save time we've already performed the above step and put it into the bucket `gs://pd-asm-ngs-2022`. The commands below will copy the tarball from that google storage bucket and untar the files

```shell
gsutil cp gs://pd-asm-ngs-2022/project4/contigs.tar .
tar xf contigs.tar
```

Double check that you got all 25778 files
```shell
ls contigs | wc -l
```
```
25778
```

## Step 3: Cut out coding sequences

### Step 3a: Reformat FASTA contig identifiers and combine to one file

Here we change the FASTA identifiers to match the `contig_acc` field in the results of the query instead of the complex FASTA identifiers used by NCBI FASTA files. This will facilitate downstream processing. Remember in [Step 1b](#step-1b-use-bigquery-to-get-a-list-of-contigs-with-kpc-genes) we noticed that contig names match the filenames. We'll use that fact below.

```shell
time for file in contigs/*
do
    contig=`basename $file .fna.gz`
    zcat $file | sed "s/^>.*/>$contig/"
done > contigs.fna
```
```
real		1m49.022s
user		1m27.560s
sys		0m48.109s
```

### Step 3b: Create BED file of coordinates we want to cut out



In the commands below we're converting our SQL output to BED format. [BED files](https://en.wikipedia.org/wiki/BED_(file_format)) are in the tab-delimited format <contig> <start> <stop> <score> <orientation>... There are more optional fields, but we don't need them so we won't create them. Note that the BED files use the "half-open zero-based" coordinate system popularized by the [UCSC genome browsers](https://genome.ucsc.edu/) so we need to get the coordinates in that format by subtracting 1 from the start coordinate.

```shell
fgrep 'gs://' 293aa_kpc_contigs.out | awk '{print $2"\t"$6-1"\t"$8"\t"$12"\t1\t"$10}' > kpc_cds.bed
```

### Step 3c: Cut out coding sequence

```shell
time cat contigs.fna | seqkit subseq --bed kpc_cds.bed > kpc_cds_all.fna
```

```
[INFO] read BED file ...
[INFO] 25845 BED features loaded

real		0m0.923s
user		0m0.495s
sys		0m0.559s
```

## Step 4: Prepare sequences for selection analysis

Trim stop codon and remove duplicate sequences for FUBAR analysis, then rename sequences to format suitable for downstream analysis

```shell
cat kpc_cds_all.fna \
    | seqkit subseq -r 1:879 \
    | seqkit rmdup -s -D kpc.duplicate_list \
    | perl -pe 's/>(.*)_.*(blaKPC.*)/>$2_$1/' \
    > kpc_cds.fna
```

How many unique CDS sequences do we have from the starting 25,162?

```shell
fgrep -c '>' kpc_cds.fna
```

```
141
```

## Step 5: Use RAxML to infer a tree

Note that all sequences are closely related and the same length so we will treat the FASTA file as an alignment. We need a tree to perform the FUBAR selection test below with HyPhy.

```shell
raxml-ng --search --msa-format FASTA --msa kpc_cds.fna --model GTR+I+G --redo
```

### Step 6: Run FUBAR test with HyPhy

We're going to use [HyPhy](http://hyphy.org/) to perform the [FUBAR](http://www.hyphy.org/w/index.php/FUBAR) (Fast, Unconstrained Bayesian AppRoximation for Inferring Selection) test of [Murrell et al. 2013](http://dx.doi.org/10.1093/molbev/mst030). In addition to running from the command-line as seen below there is a web server for HyPhy at <https://datamonkey.org> and a [GUI interface](http://hyphy.org) to run HyPhy on your own machine. 

__Need some additional background on FUBAR test__


```shell
hyphy fubar --alignment kpc_cds.fna --tree kpc_cds.fna.raxml.bestTree | tee kpc_cds.fubar
```

```
...
### Running an iterative zeroth order variational Bayes procedure to estimate the posterior mean of rate weights
* Using the following settings
	* Dirichlet alpha  : 0.5

### Tabulating site-level results
|     Codon      |   Partition    |     alpha      |      beta      |Posterior prob for positive selection|
|:--------------:|:--------------:|:--------------:|:--------------:|:-----------------------------------:|
|      212       |       1        |        0.708   |        6.537   |       Pos. posterior = 0.9126       |
|      239       |       1        |        1.100   |        7.172   |       Pos. posterior = 0.9228       |
----
## FUBAR inferred 2 sites subject to diversifying positive selection at posterior probability >= 0.9
Of these,  0.16 are expected to be false positives (95% confidence interval of 0-1 )

```

For a more expansive and prettier view of the results of the FUBAR tests you can upload the `kpc_cds.fna.FUBAR.json` created by our run of `hyphy` to <http://vision.hyphy.org/FUBAR>. There are, of course, other tests you might also try such as the Fixed Effects Likelihood test (FEL) e.g.:

```shell
hyphy fel --alignment kpc_cds.fna --tree kpc_cds.fna.raxml.bestTree | tee kpc_cds.fel
```

## Discussion

[Galdadas et al. 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6110804/) investigates the structure of blaKPC-2 blaKPC-2 and look at important residues, we see that position 239 occurs immediately next to the conserved disulfide bond position 238 and is close to the binding pocket.  

We ran this analysis with all 25,000 contigs containing 293-aa blaKPC genes and the slowest step is grabbing and copying the sequences from the google storage bucket which took about 22 minutes for 25,000 sequences. If we wanted to do something similar with a larger set of contigs, say those that contain blaTEM genes (~193,000 contigs) you might want to use a Kubernetes cluster or Google Cloud Dataproc to extract the coding sequences in parallel and deduplicate them. 
