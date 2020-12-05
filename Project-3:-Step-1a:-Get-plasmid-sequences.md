```bash
mkdir ~/project3/step1
cd ~/project3/step1

## obtain plasmid assemblies
wget https://ndownloader.figshare.com/files/21229998
mv 21229998 contigs.fa.gz
gunzip contigs.fa.gz

## obtain information about the plasmid assemblies
wget https://ndownloader.figshare.com/files/21229983
mv 21229983 plasmid_info.tab

## get list of contigs with AMR genes
git clone https://github.com/csb5/hospital_microbiome.git

egrep -i 'ctx|ges|tem|shv' ./hospital_microbiome/tables/plasmid_info.dat | awk '{ if ($5 >= 0) print $0}' | sort -nrk5 | head -3 | cut -f2 >plasmid.list
## result is 3 plasmids

## Extract plasmids from the plasmid file
mkdir plasmids

samtools faidx contigs.fa
for i in `cat plasmid.list` 
do 
    faidx contigs.fa $i >plasmids/$i.fna 
done

cat plasmids/*.fna > plasmid_references.fasta
```
