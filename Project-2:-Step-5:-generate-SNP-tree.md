## Commands to generate a SNP tree using PARSNP

Parsnp leverages contextual information provided by multi-alignments surrounding SNP sites for filtration/cleaning, in addition to existing tools for recombination detection/filtration and phylogenetic reconstruction.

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

Add the too-small assembly we identified before in [step 4d](https://github.com/NCBI-Codeathons/asm-ngs-workshop/wiki/Project-2#step-4d-look-at-the-distances-of-the-rest-of-the-isolates-to-see-what-we-can-conclude) to the outliers list.

```bash
echo 'g_4719' >> outliers.list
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
![Step 5 Step 3 example output](https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/images/project2/step5step3.png)

### Step 4: Generate SNP list and VCF file from Parsnp output

```bash
dir=`ls -dtr P_2* | tail -1`
harvesttools -i $dir/parsnp.ggr -S output.snps 
harvesttools -i $dir/parsnp.ggr -V output.vcf
cp $dir/parsnp.tree .
```
### Step 5

Check recombination filtering in parsnp by PhiPack

```
cut -f1-8 *vcf | grep REC
```
![Recombination filter shown in VCF of parsnp results](https://github.com/NCBI-Codeathons/asm-ngs-workshop/blob/main/images/project2/parsnp.png)

Recombination filter shown in VCF of parsnp results

### Step 6: (optional) Run a maximum compatiblity tree

This uses the compat tree inference program, available at https://ftp.ncbi.nih.gov/pub/jcherry/compat/compat-0.8.3.tar.gz.

we neglected to install it in the workshop images, so here are the commands to download, compile, and install it first

#### Step 6a: Install compat (skip if it's already installed)
```bash
# Download
curl -O https://ftp.ncbi.nih.gov/pub/jcherry/compat/compat-0.8.3.tar.gz

# unpack
tar xvfz compat-0.8.3.tar.gz
cd compat-0.8.3

# build
python3 setup.py build

# install
sudo python3 setup.py install
```

#### Step 6b: Infer a phylogenetic tree using the maximum compatibility method

```bash
compat output.snps output.compat.tre
```
