Project 3: Metagenomes and Plasmids

### Step 1: Examine Resistome Data from Supplimentary Data 2

[Supplimentary File 2](https://static-content.springer.com/esm/art%3A10.1038%2Fs41591-020-0894-4/MediaObjects/41591_2020_894_MOESM4_ESM.xlsx) has information on the taxonomic content and AMR content of shotgun metagenomic samples.

### Step 2: Investigate SRA STAT tool taxonomic content for some of the runs

We're going to be looking more closely at a subset of the runs listed here:

|Date of Collection | Sample ID | Timepoint Hospital | Floor | Ward Type        | Ward/Room Number |   Sample Type  | Bed Number | Surface Material | Illumina Library ID | SRR             |
| ----------------- | --------- | ------------------ | ----- | ---------------- | ---------------- | -------------- | ---------- | ---------------- | ------------------- | --------------- |
|        2017-11-24 | HMBR133   |         1          |    11 | Isolation room   |                5 | Bed Rail       |            | Plastic          | WEE039              |      ERR3209768 |
|        2017-11-23 | HMBL103   |         1          |     7 | Standard         |                3 | Bedside Locker | 5          | Wood             | WEE120              |      ERR3209849 |
|        2017-11-24 | HMST007   |         1          |     9 | MDRO             |                3 | Sink Trap      |            | Metal            | WEE237              |      ERR3209966 |
|        2017-11-28 | HMBR127_02|         2          |     8 | Isolation room   |                3 | Bed Rail       |            | Plastic          | WEE037              |      ERR3209766 |
|        2017-11-28 | HMA001_02 |         2          |     7 | MDRO             |                1 | Aerator        |            | Metal            | WEE125              |      ERR3209854 |

#### Let's run a query using Google BigQuery to search the stat data

#### Step 2a: Check out the structure of the STAT tool data:

```bash
bq show --format=prettyjson nih-sra-datastore:sra_tax_analysis_tool.tax_analysis
```

#### Step 2b: Run a query against that datastore

```bash
wget https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/project3/check_stat.sql
bq query --use_legacy_sql=false < check_stat.sql | tee check_stat.out
```

### Step 3: Assemble plasmids

These are metagenomics datasets, and therefore not appropriate to be assembled using SKESA. Instead we will use a new tool called readfinder to extract reads based on particular references and run another new tool, the reference guided assembler SAUTE, to assemble them using the plasmid references as baits.



```bash
mkdir ~/project3/step3
cd ~/project3/step3
```

#### Step 3a: Get target plasmid sequences

In order to obtain some interesting references, we will use some plasmid sequences generated during this study. We have done this for you, but see [[Project 3: Step 3a: Get plasmid sequences]] for how we did it

```bash
gsutil cp gs://asm-ngs/project2/step3/plasmid_references.fasta .
```

#### Step 3b: Extract reads likely aligning to the plasmids using readfinder

[NCBI ReadFinder](https://github.com/ncbi/ReadFinder) is a new (not yet released, but soon) tool that identifies Illumina reads that are likely to align closely to a reference based on shared tiled kmers.

First index the reference plasmids
```bash 
readfinder -A mkdb -i plasmid_references.fasta -o plasmids.ref
```

Now iterate over the 5 metagenomic readsets and generate a file of extracted reads to speed up the assembly

```bash
cat > sra.acc <<END
ERR3209766
ERR3209768
ERR3209849
END

for acc in `cat sra.acc`
do 
    echo $acc 
    prefetch $acc  # speeds up access
    readfinder -A search -d plasmids.ref -F sra -i $acc -o $acc.plasmids.readfinder 
done
```

#### Step 3c: Assemble the reads with SAUTE

SAUTE is a guided assembler developed by the same developer as SKESA that assembles reads that align to a reference, and can extend out from there using similar techniques to SKESA. It has not been publicly release yet, but it should be shortly.

```bash

for acc in `cat sra.acc`
do 
    for plasmid in `cat plasmid.list`
    do
        saute --targets ./plasmids/$plasmid.fna --reads $acc.plasmids.readfinder --gfa $acc.$plasmid.gfa \
            --all_variants $acc.plasmids.all.fa --extend_ends  --max_variants 1 \
            --target_coverage 0.1 
    done
done
```

#### Step 4: Check which readsets produced guided assemblies for each plasmid

```bash


```

#### Step 5: Check how well the assemblies cover plasmid p_1687

```bash
mkdir ~/project3/step5
cd ~/project3/step5

    # link in the plasmids directory
    ln -s ../step3/plasmids .

    # link in the assemblies from p_1687
    ln -s ../step3/#########

    makeblastdb -in plasmids/p_1687.fna -dbtype nucl
    blastn -query
