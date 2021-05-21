This is an optional step to showcase how to use ElasticBLAST. We will take the three plasmids we generated and blast them against the NR database to observe similarities. **This currently does not work in the workshop project.**


### Step 6a

Copy the plasmids to your bucket

```
cat *.fa >all.plasmids.fna
gsutil -m cp all.plasmids.fna gs://asm-ngs-$USER
```

### Step 6b
Create blast configuration file for ElasticBLAST

```
cat > blast.cfg <<'END'
[cloud-provider]
gcp-project = asm-ngs-workshop
gcp-region = us-cental1
gcp-zone = us-cental1-a

[cluster]
num-nodes = 3

[blast]
program = blastn
db = nr
queries = gs://asm-ngs-$USER/all.plasmids.fna
results-bucket = gs://asm-ngs-$USER
options = -word_size 256 -evalue 0.01 -outfmt 6
END
```

### Step 6c
Execute ElasticBLAST

```
elastic-blast submit --cfg blast.cfg --loglevel DEBUG
```

**This does not work in asm-ngs-workshop, but did work in a different project.**