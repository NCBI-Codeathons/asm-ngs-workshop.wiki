
```bash
mkdir -p ~/project2/step2
cd ~/project2/step2
```

#### First get list of isolates in cluster 6

```bash
    git clone https://github.com/csb5/hospital_microbiome.git
    cd hospital_microbiome/output_tables
    grep s6 strain_cluster_summary.tsv | grep Acinetobacter | cut -f3 >../../s6.nanopore.ids
    cd -
```

#### Get the assemblies in bulk from the figshare site

```bash
    ## genome files are available at figshare, we will grab some of them
    wget https://ndownloader.figshare.com/files/21229971
    tar -xvzf 21229971
```

#### Copy out the assembiles from the s6 cluster

```bash
    ## assembly info file
    wget https://ndownloader.figshare.com/files/21229929
    mv 21229929 hybrid_assembly_genome_info.tab

    # translate "nanopore.ids" to assembly filenames
    fgrep -f s6.nanopore.ids hybrid_assembly_genome_info.tab |  cut -f1 >s6.genome.ids
    # copy out the assemblies of interest
    mkdir s6
    for i in `cat s6.genome.ids`
    do
        mv home/bertrandd/PROJECT_LINK/OPERA_LG/HOSPITAL_MICROBIOME/assembly_db/hybrid_assembly_genomes/$i.fa s6
    done
```

### Copy the assemblies to a bucket and clean up

```bash
    # clean up excess assemblies
    rm -r home
    rm 21229971

# gsutil -m cp -r s6 gs://asm-ngs/project2/step2/

```


