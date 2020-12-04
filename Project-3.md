# Project 3: Metagenomes and Plasmids

In this project we're going to examine a set of metagenomes. We're going to look at them in two ways:

1. Look at the results of the "STAT" tool from SRA for taxanomic representation
2. From a set of assembled plasmids we've selected some interesting ones, and
try to identify and assemble them out of a few metagenomes. We'll
pull out reads from the metagenomes that are likely to be from the plasmids
using a tool called ReadFinder then assemble them with the guided assembler
SAUTE, and look at how well those assemblies cover one of the plasmids using
BLAST.

**Table of contents**

  + [Step 1](#step-1-extract-reads-using-readfinder): Extract reads using ReadFinder
    - [Step 1a](#step-1a-get-target-plasmid-sequences): Get target plasmid sequences
    - [Step 1b](#step-1b-extract-reads-likely-aligning-to-the-plasmids-using-readfinder): Extract reads likely aligning to the plasmids using ReadFinder
  + [Step 2](#step-2-examine-resistome-data-from-supplimentary-data-2): Examine Resistome Data from Supplimentary Data 2
  + [Step 3](#step-3-investigate-sra-stat-tool-taxonomic-content-for-some-of-the-runs): Investigate SRA STAT tool taxonomic content for some of the runs
    - [Step 3a](#step-3a-create-working-directory): Create working directory
    - [Step 3b](#step-3b-check-out-the-structure-of-the-stat-tool-data): Check out the structure of the STAT tool data:
    - [Step 3c](#step-3c-run-a-query-against-that-datastore): Run a query against that datastore
    - [Step 3d](#step-3d-run-the-query-against-that-datastore): Run the query against that datastore
    - [Step 3e](#step-3e-look-at-the-results): Look at the results
  + [Step 4](#step-4-assemble-reads-with-saute): Assemble reads with SAUTE
    - [Step 4a](#step-4a-create-working-directories-and-link-in-files-we-need): Create working directories and link in files we need
    - [Step 4b](#step-4b-get-a-list-of-plasmids-to-run-on): Get a list of plasmids to run on
    - [Step 4c](#step-4c-assemble-the-reads-with-saute): Assemble the reads with SAUTE
    - [Step 4d](#step-4d-check-which-read-sets-produced-guided-assemblies-for-each-plasmid): Check which read-sets produced guided assemblies for each plasmid
  + [Step 5](#step-5-how-much-of-p-1687-is-covered-by-assemblies): How much of p_1687 is covered by assemblies?
    - [Step 5a](#step-5a-make-working-directories-and-link-in-files-we-need): Make working directories and link in files we need
    - [Step 5b](#step-5b-blast-assemblies-against-plasmid-references): blast assemblies against plasmid references
  + [Step 6](#step-6-look-at-amr-gene-content-of-the-reference-plasmid-and-the-assemblies-using-amrfinderplus): Look at AMR gene content of the reference plasmid and the assemblies using AMRFinderPlus
    - [Step 6a](#step-6a-make-working-directory-and-link-in-files): Make working directory and link in files
    - [Step 6b](#step-6b-run-amrfinderplus-on-the-plasmids-and-assemblies): Run AMRFinderPlus on the plasmids and assemblies
    - [Step 6c](#step-6c-look-at-amrfinderplus-reports): Look at AMRFinderPlus reports
  + [Discussion](#discussion)
  + [[Step 6 (Optional) ](https://github.com/NCBI-Codeathons/asm-ngs-workshop/wiki/Step-6-(Optional)-Use-Elastic-BLAST-of-Newly-Assembled-Plasmids-Against-NT-to-Identify-Closely-Related-Plasmids)](#-step-6-optional-https-githubcom-ncbi-codeathons-asm-ngs-workshop-wiki-step-6-optional-use-elastic-blast-of-newly-assembled-plasmids-against-nt-to-identify-closely-related-plasmids)

### Step 1: Extract reads using ReadFinder

These are metagenomics datasets, and therefore not appropriate to be assembled using SKESA. Instead we will use a new tool called ReadFinder to extract reads based on particular references and run another new tool, the reference guided assembler SAUTE, to assemble them using the plasmid references as baits.


```bash
mkdir -p ~/project3/step1
cd ~/project3/step1
```

#### Step 1a: Get target plasmid sequences

In order to obtain some interesting references, we will use some plasmid sequences generated during this study. We have done this for you, but see [[Project 3: Step 1a: Get plasmid sequences]] for how we did it

```bash
gsutil cp gs://asm-ngs/project3/step3/plasmid_references.fasta ~/project3/step1
gsutil -m cp -r gs://asm-ngs/project3/step3/plasmids ~/project3/step1
```

#### Step 1b: Extract reads likely aligning to the plasmids using ReadFinder

[NCBI ReadFinder](https://github.com/morgulis/ReadFinder) is a new tool (not yet officially released) that identifies Illumina reads that are likely to align closely to a reference based on shared tiled kmers.

First index the reference plasmids
```bash 
readfinder -A mkdb -i plasmid_references.fasta --mkidx --mkws -o plasmids.ref
```
![Step 1b example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step1b.png)

Now iterate over the 5 metagenomic readsets and generate a file of extracted reads to speed up the assembly

```bash
date
cat > sra.acc <<END
ERR3209766
ERR3209768
ERR3209849
END

for acc in `cat sra.acc`
do 
    echo $acc 
    prefetch $acc  # speeds up access
    readfinder -A search -d plasmids.ref --prescreen --keep-db-loaded -t 8 -F sra -i $acc -o $acc.plasmids.readfinder
    date
done
```
Output will be printed as prefetch and readfinder start running. You should see something like this to start:
![Step 1b example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step1b-2.png)

This should take 5-10 minutes to complete.

_____________
GO TO SLIDES
_____________

### Step 2: Examine Resistome Data from Supplimentary Data 2

[Supplementary File 2](https://github.com/NCBI-Codeathons/asm-ngs-workshop/raw/main/blob/supplementary_file_2.xlsx) has information on the taxonomic content and AMR content of shotgun metagenomic samples.

We're going to be looking more closely at a subset of the runs listed here:

|Date of Collection | Sample ID | Timepoint Hospital | Floor | Ward Type        | Ward/Room Number |   Sample Type  | Bed Number | Surface Material | Illumina Library ID | SRR             |
| ----------------- | --------- | ------------------ | ----- | ---------------- | ---------------- | -------------- | ---------- | ---------------- | ------------------- | --------------- |
|        2017-11-28 | HMBR127_02|         2          |     8 | Isolation room   |                3 | Bed Rail       |            | Plastic          | WEE037              |      ERR3209766 |
|        2017-11-24 | HMBR133   |         1          |    11 | Isolation room   |                5 | Bed Rail       |            | Plastic          | WEE039              |      ERR3209768 |
|        2017-11-23 | HMBL103   |         1          |     7 | Standard         |                3 | Bedside Locker | 5          | Wood             | WEE120              |      ERR3209849 |

### Step 3: Investigate SRA STAT tool taxonomic content for some of the runs

#### Step 3a: Create working directory

```bash
mkdir -p ~/project3/step3
cd ~/project3/step3
```

#### Let's run a query using Google BigQuery to search the stat data

#### Step 3b: Check out the structure of the STAT tool data:

```bash
bq show --format=prettyjson nih-sra-datastore:sra_tax_analysis_tool.tax_analysis
```

#### Step 3c: Run a query against that datastore

```bash
curl -O https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/project3/check_stat.sql
```

Take a look at the query

```bash
cat check_stat.sql
```
![Step 3c example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step3c.png)

#### Step 3d: Run the query against that datastore
```bash
bq query --use_legacy_sql=false < check_stat.sql | tee check_stat.out
```

#### Step 3e: Look at the results

```bash
less -S check_stat.out
```
![Step 3e example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step3e.png)




### Step 4: Assemble reads with SAUTE

SAUTE is a guided assembler developed by the same developer as SKESA that assembles reads that align to a reference, and can extend out from there using similar techniques to SKESA. It has not been publicly release yet, but it should be shortly.

#### Step 4a: Create working directories and link in files we need

```bash
mkdir -p ~/project3/step4
cd ~/project3/step4

ln -s ../step1/plasmid_references.fasta  ./
ln -s ../step1/plasmids  ./
ln -s ../step1/sra.acc   ./
ln -s ../step1/*readfinder  ./
```

#### Step 4b: Get a list of plasmids to run on

```bash
# first get a list of reference plasmids from the reference plasmid FASTA file
fgrep '>' ../step1/plasmid_references.fasta | tr -d '>' > plasmid.list
cat plasmid.list
```
![Step 4b example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step4b.png)


#### Step 4c: Assemble the reads with SAUTE

Run a guided assembly for for each of the reference plasmids on each of the SRA accessions. Note that the reads were already prefetched by the process above. 

```bash
date
for acc in `cat sra.acc`
do 
    for plasmid in `cat plasmid.list`
    do
        saute --targets ./plasmids/$plasmid.fna --reads $acc.plasmids.readfinder --gfa $acc.$plasmid.gfa \
            --all_variants $acc.$plasmid.all.fa --extend_ends  --max_variants 1 \
            --target_coverage 0.1 
    done
    date
done

```
You should start seeing something like the following, SAUTE prints a lot of
status output as it works, so things should go scrolling by at a reasonable
clip.

![Step 4c example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step4c.png)

This step should take 3-7 minutes to complete.

#### Step 4d: Check which read-sets produced guided assemblies for each plasmid

```bash
ls -l *.all.fa
```
![Step 4d example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step4d.png)

It looks like there are plasmid assemblies from ERR3209766 and ERR3209768 to p_1687 and p_83.

We'll take a closer look at p_1687


### Step 5: How much of p_1687 is covered by assemblies?

#### Step 5a: Make working directories and link in files we need

```bash
mkdir -p ~/project3/step5
cd ~/project3/step5

    ln -s ../step4/*.all.fa .
    ln -s ../step1/plasmids .
```

#### Step 5b: blast assemblies against plasmid references

We're just going to use a simple blast to get a quick view on how much of the plasmid is covered.

```bash
blastn -query ERR3209766.p_1687.all.fa -subject plasmids/p_1687.fna -out ERR3209766.p_1687.bls \
           -outfmt '6 std qlen slen' -word_size 256
blastn -query ERR3209768.p_1687.all.fa -subject plasmids/p_1687.fna -out ERR3209768.p_1687.bls \
           -outfmt '6 std qlen slen' -word_size 256
```

If you're not used to the tab-formatted blast output, you can see with `blastn -help` how to control what fields are shown.
To make interpretation easier we add a header line.

```bash
H=`echo 'qaccver saccver pident length mismatch gapopen qstart qend sstart send evalue bitscore qlen slen' | tr ' ' '\t'`
(echo "$H"; sort -nrk4 ERR3209766.p_1687.bls) | d2f | head
```

You should see something like:
```
qaccver             saccver  pident   length  mismatch  gapopen  qstart  qend    sstart  send    evalue     bitscore   qlen    slen
p_1687:1:1:6374884  p_1687   99.050   101865  310       531      86344   188208  78190   179396  0.0        1.821e+05  188208  195980
p_1687:1:1:6374884  p_1687   98.980   78633   221       482      7476    86106   1       78054   0.0        1.402e+05  188208  195980
p_1687:1:1:6374884  p_1687   99.237   7475    17        36       1       7475    188546  195980  0.0        13452      188208  195980
p_1687:1:1:6374884  p_1687   98.970   1359    7         7        176222  177580  153647  154998  0.0        2425       188208  195980
p_1687:1:1:6374884  p_1687   98.896   1359    11        4        162321  163679  167458  168812  0.0        2423       188208  195980
p_1687:1:1:6374884  p_1687   99.394   825     2         3        7963    8786    186387  187209  0.0        1493       188208  195980
p_1687:1:1:6374884  p_1687   99.513   821     2         2        169243  170063  186391  187209  0.0        1493       188208  195980
p_1687:1:1:6374884  p_1687   99.391   821     2         3        7967    8787    182152  182969  0.0        1485       188208  195980
p_1687:1:1:6374884  p_1687   99.391   821     2         3        169244  170064  182152  182969  0.0        1485       188208  195980
```

```bash
(echo "$H"; sort -nrk4 ERR3209768.p_1687.bls) | d2f | head
```
You should see something like: 
```
qaccver              saccver  pident   length  mismatch  gapopen  qstart  qend    sstart  send    evalue     bitscore   qlen    slen
p_1687:1:1:15267183  p_1687   98.798   126859  558       781      82      126924  480     126387  0.0        2.249e+05  161444  195980
p_1687:1:1:15267183  p_1687   98.773   34075   228       154      127172  161246  126649  160533  0.0        60434      161444  195980
p_1687:2:1:6223147   p_1687   99.054   21670   91        96       2       21671   160596  182151  0.0        38777      25176   195980
p_1687:2:1:6223147   p_1687   97.278   2094    54        3        20437   22530   180880  182970  0.0        3548       25176   195980
p_1687:2:1:6223147   p_1687   98.896   1359    8         7        6919    8277    153647  154998  0.0        2420       25176   195980
p_1687:2:1:6223147   p_1687   97.153   1124    32        0        20400   21523   181028  182151  0.0        1899       25176   195980
p_1687:2:1:6223147   p_1687   97.730   1013    23        0        20400   21412   181139  182151  0.0        1744       25176   195980
p_1687:2:1:6223147   p_1687   97.228   902     25        0        20400   21301   181250  182151  0.0        1528       25176   195980
p_1687:2:1:6223147   p_1687   99.269   821     2         4        21709   22529   160536  161352  0.0        1480       25176   195980
```

Two of the assemblies almost completely tile p_1687 (suggesting the same plasmid was present in both environments), but not in the third metagenome since we didn't get an assembly there.

Look back at the metadata for the two metagenome samples.

Note that they come from different floors and isolation wards, but from a similar environment, a bed rail, suggesting spread of a potential ARGS via same plasmid backbone in different parts of the hospital

### Step 6: Look at AMR gene content of the reference plasmid and the assemblies using AMRFinderPlus

#### Step 6a: Make working directory and link in files

```bash
mkdir -p ~/project3/step6
cd ~/project3/step6
    ln -s ../step4/*.all.fa .
    ln -s ../step1/plasmids .
```

#### Step 6b: Run AMRFinderPlus on the plasmids and assemblies

```bash
amrfinder -n ERR3209766.p_1687.all.fa --plus > ERR3209766.p_1687.all.amrfinder
amrfinder -n ERR3209768.p_1687.all.fa --plus > ERR3209768.p_1687.all.amrfinder
amrfinder -n plasmids/p_1687.fna --plus > p_1687.amrfinder
```
![Step 5b example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step5b.png)


#### Step 6c: Look at AMRFinderPlus reports

```bash
d2l p_1687.amrfinder
```
![Step 6c-1 example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step6c-1.png)

```bash
d2l ERR3209766.p_1687.all.amrfinder
```
![Step 6c-2 example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step6c-2.png)

For a quick gene list view: 
```bash
cut -f 6 ERR3209766.p_1687.all.amrfinder  > ERR3209766.p_1687.all.amrfinder.genelist
cut -f 6 ERR3209768.p_1687.all.amrfinder  > ERR3209768.p_1687.all.amrfinder.genelist
cut -f 6 p_1687.amrfinder > p_1687.amrfinder.genelist

diff ERR3209766.p_1687.all.amrfinder.genelist ERR3209768.p_1687.all.amrfinder.genelist
```
![Step 6c-3 example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project3/step6c-3.png)


### Discussion

So the ERR3209766.p_1687 assembly has almost the same content as the
ERR3209768.p_1687 assembly. Missing genes could be due to assembly differences
(assembling from metagenomes is hard) or differences in content. If you look
more closely you'll see that the three missing genes are at the end of
a contig, making the hypothesis that the loss is an assembly artifact more
plausable.


The p_83 plasmid is similar

None of the other metagenomics samples generated assemblies using the individual plasmids

The third plasmid did not generate any assemblies against any of the metagenomes

____________
GO TO SLIDES
____________

### Step 6: Use ElasticBLAST to blast our newly-assembled plasmids against NR

[How we performed Step 6 using ElasticBLAST](https://github.com/NCBI-Codeathons/asm-ngs-workshop/wiki/Step-6-(Optional)-Use-Elastic-BLAST-of-Newly-Assembled-Plasmids-Against-NT-to-Identify-Closely-Related-Plasmids)


