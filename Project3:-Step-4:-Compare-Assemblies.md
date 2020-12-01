 ```
mkdir ~/project2/step4
cd ~/project2/step4
    ## this is a simple serial comparison, these should be pre-computed
    ## use nucmer to generate delta file, then show-snps for the SNPs file, then coarse-grain parse the SNPs file
    ln -s ../step2/s6 .
    ln -s ../step3/asm_kuwait ./kuwaiti

    # Compare all s6 genomes to all Kuwaiti genomes
    > s62kuwaiti.snpcounts
    for s6 in s6/*
    do
        s6base=`basename $s6 .fa`
        for kuwaiti in kuwaiti/*.fna
        do
            kbase=`basename $kuwaiti _genomic.fna`
            echo S6 = $s6  kuwaiti = $kuwaiti
            dir=nucmer/$s6base/$kbase
            filebase=$dir/$s6base.$kbase
            mkdir -p $dir
            nucmer  --delta $filebase $s6 $kuwaiti
            show-snps -I -T -q -C $filebase > $filebase.snps
            # now summarize
            echo -n $s6base$'\t'$kbase$'\t' >> s6.kuwaiti.snpcounts
            awk '{ if ($5 >=20) print $0}' $filebase.snps \
                | awk '{ if ($6 >= 25) print $0}' | wc -l >> s6.kuwaiti.snpcounts
        done
    done
```