```bash
## obtain plasmid assemblies
wget https://ndownloader.figshare.com/files/21229998
mv 21229998 plasmids.fa.gz
gunzip plasmids.fa.gz

## obtain information about the plasmid assemblies
wget https://ndownloader.figshare.com/files/21229983
mv 21229983 plasmid_info.tab

egrep -i 'ctx|ges|tem|shv' ./hospital_microbiome/tables/plasmid_info.dat | awk '{ if ($5 >= 0) print $0}' | sort -nrk5 | head -3 | cut -f2 >plasmid.list
## result is 3 plasmids

## Extract plasmids from the plasmid file
mkdir plasmids

samtools faidx plasmids.fa
for i in `cat plasmid.list` 
do 
    faidx plasmids.fa $i >plasmids/$i.fna 
done

cat plasmids/*.fna > plasmids/all.fasta
```
