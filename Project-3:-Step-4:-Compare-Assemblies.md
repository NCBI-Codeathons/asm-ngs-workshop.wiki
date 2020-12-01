 ```
mkdir ~/project2/step4
cd ~/project2/step4
    ## this is a simple serial comparison, these should be pre-computed
    ## use nucmer to generate delta file, then show-snps for the SNPs file, then coarse-grain parse the SNPs file
    ln -s ../step2/s6 .
    ln -s ../step3/asm_kuwait ./kuwaiti

    # get a script to calculate a quick-n-dirty SNP number from mummer alignment
    wget https://raw.githubusercontent.com/NCBI-Codeathons/asm-ngs-workshop/main/project2/calc_snpcounts.sh
    chmod 755 calc_snpcounts.sh

    # Compare all s6 genomes to all Kuwaiti genomes
    NUM_PROCS=5 # Num to run in parallel. Threads for Mummer are set to 2 in calc_snpcounts.sh
    date
    for s6 in s6/*
    do
        for kuwaiti in kuwaiti/*.fna
        do
            echo ./calc_snpcounts.sh "$s6" "$kuwaiti"
        done
    done | xargs -P $NUM_PROCS -n 1 -d'\n' bash -c | tee s6.kuwaiti.snpcounts
    date
```