In this exercise we will examine one of the clades of _Acinetobacter baumannii_ that the text of the paper says is related to another set of isolates sequenced in Kuwait.

### Step 1: Examine Figure 5 in the [paper](https://www.nature.com/articles/s41591-020-0894-4/email/correspondent/c1/)

[Figure 5](https://www.nature.com/articles/s41591-020-0894-4/figures/5) describes several organisms. The phylogenetic trees presented represent clusters of related isolates. The s6 cluster for Acinetobacter baumannii A branch in the [Figure 5c](https://www.nature.com/articles/s41591-020-0894-4/figures/5) tree is described in the paper as being related to isolates from another study.

### Step 2: Obtain the cluster s6 genomes from the hybrid assembly file.

We've done this task for you because it is complex, time consuming, and illustrates a problem with the way data is included from many papers today. To get the dataset to do further analysis, we've created a separate page listing what we did: [[Project 2: Step 2: Get S6 Genomes]].

#### Step 2a: Create working directory

```bash
mkdir -p ~/project2/step2
cd ~/project2/step2
```

#### Step 2b: Copy in cluster s6 genomes

Obtained by the steps listed in [[Project 2: Step 2: Get S6 Genomes]], but we'll just copy them in from a bucket.

```bash
gsutil -m cp -r gs://asm-ngs/project2/step2/s6 .
```



### Step 3: Get the Kuwaiti assemblies from the [NCBI Pathogen Detection Isolates Browser](https://www.ncbi.nlm.nih.gov/pathogens/isolates)

In the text of the paper the s6 genomes are reported to be related to Kuwaiti Ab isolates published in a separate study (PMID: 29674542; PRJNA380997 )

#### Step 3a: Make a working directory

```bash
mkdir ~/project2/step3
cd ~/project2/step3
```

1. Search the [Isolates Browser](https://www.ncbi.nlm.nih.gov/pathogens/isolates) for BioProject PRJNA380997
    - https://www.ncbi.nlm.nih.gov/pathogens/isolates/#PRJNA380997
2. Click Download button
3. Select Assemblies
4. Select Genomic FASTA
5. Click Download

You can upload to your bucket using the web interface (see https://console.cloud.google.com/storage/browser?project=asm-ngs-workshop&prefix= and click on your bucket (`asm-ngs-<username>`)

#### Step 3b: Copy from your bucket (or copy from ours)

```bash
    gsutil cp gs://asm-ngs/project2/step3/genome_assemblies_genome_fasta.tar .
```

#### Step 3c: Unpack the Kuwaiti assemblies
```bash
    tar xvf genome_assemblies_genome_fasta.tar

    # get the directory name
    asmdir=`ls -tr | grep ncbi-genomes-202`

    # rename it to something relevant
    mv $asmdir asm_kuwait

    # uncompress the FASTA files
    gzip -d asm_kuwait/*.fna.gz
```

#### Step 3d: Get a list of the Kuwaiti assemblies

```bash
    # get genome list
    for asm in ncbi-genomes-*/*.fna
    do
        basename $asm _genomic.fna
    done > kuwaiti.genome.ids 
```

### Step 4: Compare Kuwaiti assemblies to s6 cluster assemblies

This step is time consuming since we didn't parallelize it across servers, only across processors. I encourage you to check out what we did in [[Project 3: Step 4: Compare Assemblies]], however w

You can see what we did to run all of them serially in [[Project 3: Step 4: Compare Assemblies]]. I encourage you to check it out because it 

We'll just copy in the SNP counts.

```bash
mkdir ~/project2/step4
cd ~/project2/step4
```

```bash
gsutil cp 
```
    

