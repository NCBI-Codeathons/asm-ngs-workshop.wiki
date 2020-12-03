This is an optional step to showcase how to use ElastBLAST. We will take the three plasmids we generated and blast them at NT database to observe similarities.

```
[cloud-provider]
gcp-project = ${YOUR_GCP_PROJECT_ID}
gcp-region = us-east4
gcp-zone = us-east4-b

[cluster]
num-nodes = 3

[blast]
program = blastp
db = nr
queries = gs://elastic-blast-samples/queries/protein/BDQE01.1.fsa_aa
results-bucket = ${YOUR_RESULTS_BUCKET}
options = -task blastp-fast -evalue 0.01 -outfmt 7
```