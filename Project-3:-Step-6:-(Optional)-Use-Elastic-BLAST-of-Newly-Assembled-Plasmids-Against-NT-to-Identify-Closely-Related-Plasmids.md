This is an optional step to showcase how to use ElasticBLAST. We will take the three plasmids we generated and blast them at NT database to observe similarities.


### Step 1

Copy the plasmids to your bucket

```
cat *.fa >all.plasmids.fna
gsutil -m cp all.plasmids.fna gs://asm-ngs-$USER
```

### Step 2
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

### Step 3
Execute ElasticBLAST

```
./elastic-blast submit --cfg blast.cfg --loglevel DEBUG
```