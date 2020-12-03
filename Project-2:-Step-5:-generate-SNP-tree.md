## Commands to generate a SNP tree using PARSNP

### Step 1: Set up directories and link in necessary files

```bash
mkdir ~/project2/step5
cd ~/project2/step5

ln -s ../step2/s6 ../step3/asm_kuwait ./
ln -s ../step4/s6.kuwaiti.snpcounts ./
```

### Step 2: Collect assemblies for analysis

We'll put all the assemblies in one directory, then remove some outliers.

#### Step 2a: Link in all assemblies


```bash
mkdir asm
cd asm
    ln -s ../s6/*.fa .
    ln -s ../asm_kuwait/*.fna .
cd ~/project2/step5
```

#### Step 2b: Identify outliers

This analysis won't work well if the isolates are too distant from each-other.
We'll use the distances we collected in the previous step to identify and
remove some outliers.

In this case we'll just use our previously computed MUMMER SNP distance from
the s6 isolate _g_186_ to avoid the Kuwaiti isolates more than 1,000 SNPs away.

```bash
grep -P '^g_186\t' s6.kuwaiti.snpcounts | sort -k3nr | awk '$3 > 1000 { print $2 }' > outliers.list
```

#### Step 2c: Remove outliers from assembly directory

```bash
for assembly in `cat outliers.list`
do
    rm -v asm/$assembly*
done
```

### Step 3: Run parsnp

```bash
parsnp -p 8 -d asm -r asm/g_186.fa -x -c -P 30000000
```

### Step 4: Generate SNP list and VCF file from Parsnp output

```bash
harvesttools -i parsnp.ggr -S output.snps 
harvesttools -i parsnp.ggr -V output.vcf
```

### Step 5: Run a maximum compatiblity tree

```bash
compat output.snps output.compat.tre
```
