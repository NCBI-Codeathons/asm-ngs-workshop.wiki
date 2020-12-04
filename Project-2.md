# Examine relationships between a clade in the paper and isolates it claims are related

In this exercise we will examine one of the clades of _Acinetobacter baumannii_ that the text of the paper says is related to another set of isolates sequenced in Kuwait using sequences available at NCBI Pathogen Detection.

** Test TOC 2 **

  + [Step 1](#step-1-examine-figure-5-in-the-paper-https-wwwnaturecom-articles-s41591-020-0894-4-email-correspondent-c1): Examine Figure 5 in the paper
  + [Step 2](#step-2-obtain-the-cluster-s6-genomes-from-the-hybrid-assembly-file): Obtain the cluster s6 genomes from the hybrid assembly file.
    - [Step 2a](#step-2a-create-working-directory): Create working directory
    - [Step 2b](#step-2b-copy-in-cluster-s6-genomes): Copy in cluster s6 genomes
  + [Step 3](#step-3-get-the-kuwaiti-assemblies-from-the-ncbi-pathogen-detection-isolates-browser-https-wwwncbinlmnihgov-pathogens-isolates): Get the Kuwaiti assemblies from the NCBI Pathogen Detection Isolates Browser
    - [Step 3a](#step-3a-make-a-working-directory): Make a working directory
    - [Step 3b](#step-3b-copy-from-your-bucket-or-just-copy-from-ours): Copy from your bucket (or just copy from ours)
    - [Step 3c](#step-3c-unpack-the-kuwaiti-assemblies): Unpack the Kuwaiti assemblies
    - [Step 3d](#step-3d-get-a-list-of-the-kuwaiti-assemblies): Get a list of the Kuwaiti assemblies
  + [Step 4](#step-4-compare-kuwaiti-assemblies-to-s6-cluster-assemblies): Compare Kuwaiti assemblies to s6 cluster assemblies
    - [Step 4a](#step-4a-create-working-directory): Create working directory
    - [Step 4b](#step-4b-copy-in-the-snp-counts): Copy in the SNP counts
    - [Step 4c](#step-4c-look-at-the-distances-to-see-what-we-can-conclude): Look at the distances to see what we can conclude
    - [Step 4d](#step-4d-look-at-the-distances-of-the-rest-of-the-isolates-to-see-what-we-can-conclude): Look at the distances of the rest of the isolates to see what we can conclude
    - [Step 4e](#step-4e-lets-check-on-the-sizes-of-the-assemblies): Lets check on the sizes of the assemblies
    - [Step 4f](#step-4f-alternative-use-samtools-faidx): Alternative, use samtools faidx
    - [Step 4g](#step-4g-check-rest-of-snp-counts): check rest of SNP counts
  + [Step 5](#step-5-generate-phylogenetic-tree). Generate phylogenetic tree.

**Table of contents**

  + [Step 1](#step-1--examine-figure-5-in-the--paper--https---wwwnaturecom-articles-s41591-020-0894-4-email-correspondent-c1--): Examine Figure 5 in the paper
  + [Step 2](#step-2--obtain-the-cluster-s6-genomes-from-the-hybrid-assembly-file): Obtain the cluster s6 genomes from the hybrid assembly file.
    - [Step 2a](#step-2a--create-working-directory): Create working directory
    - [Step 2b](#step-2b--copy-in-cluster-s6-genomes): Copy in cluster s6 genomes
  + [Step 3](#step-3--get-the-kuwaiti-assemblies-from-the--ncbi-pathogen-detection-isolates-browser--https---wwwncbinlmnihgov-pathogens-isolates-): Get the Kuwaiti assemblies from the NCBI Pathogen Detection Isolates Browser
    - [Step 3a](#step-3a--make-a-working-directory): Make a working directory
    - [Step 3b](#step-3b--copy-from-your-bucket--or-just-copy-from-ours-): Copy from your bucket (or just copy from ours)
    - [Step 3c](#step-3c--unpack-the-kuwaiti-assemblies): Unpack the Kuwaiti assemblies
    - [Step 3d](#step-3d--get-a-list-of-the-kuwaiti-assemblies): Get a list of the Kuwaiti assemblies
  + [Step 4](#step-4--compare-kuwaiti-assemblies-to-s6-cluster-assemblies): Compare Kuwaiti assemblies to s6 cluster assemblies
    - [Step 4a](#step-4a--create-working-directory): Create working directory
    - [Step 4b](#step-4b--copy-in-the-snp-counts): Copy in the SNP counts
    - [Step 4c](#step-4c--look-at-the-distances-to-see-what-we-can-conclude): Look at the distances to see what we can conclude
    - [Step 4d](#step-4d--look-at-the-distances-of-the-rest-of-the-isolates-to-see-what-we-can-conclude): Look at the distances of the rest of the isolates to see what we can conclude
    - [Step 4e](#step-4e--lets-check-on-the-sizes-of-the-assemblies): Lets check on the sizes of the assemblies
    - [Step 4f](#step-4f--alternative--use-samtools-faidx): Alternative, use samtools faidx
    - [Step 4g](#step-4g--check-rest-of-snp-counts): check rest of SNP counts
  + [Step 5](#step-5-generate-phylogenetic-tree): Generate phylogenetic tree.

### Step 1: Examine Figure 5 in the [paper](https://www.nature.com/articles/s41591-020-0894-4/email/correspondent/c1/)

[Figure 5](https://www.nature.com/articles/s41591-020-0894-4/figures/5) describes several organisms. The phylogenetic trees presented represent clusters of related isolates. The s6 cluster for Acinetobacter baumannii A branch in the [Figure 5c](https://www.nature.com/articles/s41591-020-0894-4/figures/5) tree is described in the paper as being related to isolates from another study.

__________________
SHOW SLIDES
____________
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

![Step 1a example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project2/step3a1.png)
![Step 1a example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project2/step3a5.png)

You can upload to your bucket using the web interface (see https://console.cloud.google.com/storage/browser?project=asm-ngs-workshop&prefix= and click on your bucket (`asm-ngs-<username>`)

#### Step 3b: Copy from your bucket (or just copy from ours)

```bash
gsutil cp gs://asm-ngs/project2/step3/genome_assemblies_genome_fasta.tar ~/project2/step3/
```
![Step 3b example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project2/step3b.png)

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
![Step 3c example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project2/step3c.png)

Check to make sure the assemblies are all there:
```bash
ls asm_kuwait
```

#### Step 3d: Get a list of the Kuwaiti assemblies

```bash
# get genome list
for asm in asm_kuwait/*.fna
do
    basename $asm _genomic.fna
done > kuwaiti.genome.ids 
```
Check the list looks right
```bash
wc -l kuwaiti.genome.ids
head kuwaiti.genome.ids
```
![Step 3d example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project2/step3d.png)

### Step 4: Compare Kuwaiti assemblies to s6 cluster assemblies

This step is time consuming since we didn't parallelize it across servers, only across processors. I encourage you to check out what we did in [[Project 2: Step 4: Compare Assemblies]] because it's another technique for parallelization across cores on a single machine using xargs. 

#### Step 4a: Create working directory
```bash
mkdir ~/project2/step4
cd ~/project2/step4
```

#### Step 4b: Copy in the SNP counts 

To calculate them (it'll take a little while, so we'll skip it for this workshop) see [[Project 2: Step 4: Compare Assemblies]]

```bash
gsutil cp gs://asm-ngs/project2/step4/s6.kuwaiti.snpcounts ~/project2/step4/
```

#### Step 4c: Look at the distances to see what we can conclude

First lets check out what the SNP distances look like.

```bash
sort -k3,3n s6.kuwaiti.snpcounts | less
```
![Step 4c example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project2/step4c.png)


Hmmm... One isolate in s6 (g_4719) looks close to lots of the Kuwaiti isolates...

But the others do not

#### Step 4d: Look at the distances of the rest of the isolates to see what we can conclude

```bash
sort -k3,3n s6.kuwaiti.snpcounts | grep -v g_4719 | less
```
![Step 4c example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project2/step4c.png)

The next nearest neighbor is hundreds of SNPs away.

#### Step 4e: Lets check on the sizes of the assemblies

```bash
ln -s ../step2/s6 .

# Calculate the lengths of the assemblies
for asm in s6/*.fa
do
    echo -n $asm$'\t'
    fgrep -v '>'  $asm | perl -pe 'tr/\n//d' | wc -c
done | sort -k 2,2n > s6.sizes

cat s6.sizes
```
![Step 4e example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project2/step4e.png)

#### Step 4f: Alternative, use samtools faidx

```bash
ln -s ../step2/s6 .

for asm in `ls s6/*.fa` 
do 
    samtools faidx $asm 
    echo -n $asm$'\t' 
    awk '{ SUM += $2} END { print SUM}' $asm.fai
done > s6.other.sizes

cat s6.other.sizes
```

If we look at g_4719 the size of the assembly is 2.9 Mb instead of ~4 Mb like the others, so there is likely an issue with that assembly that could explain the low SNP count.

#### Step 4g: check rest of SNP counts

Lets look at the rest

```bash
sort -k 3,3n s6.kuwaiti.snpcounts | grep -v g_4719 | less
```
![Step 4g example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project2/step4g.png)

SNP counts for the remaining s6 isolates are in the hundreds to thousands. 

### Step 5: Generate phylogenetic tree

In the interests of time we've pre-computed these results. The commands we followed are in [[Project 2: Step 5: generate SNP tree]]

_____________

SHOW SLIDES
_____________

Next: [[Project 3]]

