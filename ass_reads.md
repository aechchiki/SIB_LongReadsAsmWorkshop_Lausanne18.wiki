

## Assess your reads

We will first assess the reads which we have in order to get a feeling for

 - total bp sum
 - theoretical coverage
 - N50 read length

E.g.

    bsub -q lr_course "module add R/latest; software/assesV4.2.pl -s 1 -t 1 -i PB_chrom4_S${i}.reads.fasta -p > PB_chrom4_S${i}.reads.txt"

and similar with ONT

    bsub -q lr_course "module add R/latest; software/assesV4.2.pl -s 1 -t 1 -i PB_chrom4_S${i}.reads.fasta -p > ONT_chrom4_S${i}.reads.txt"

This gives you 2 things:

 1. a text file with some stats
 2. a plot visualizing the distribution of sizes

For example:

    overall stats

    GC ratio (in %):                            38.13
    Shortest sequence length:                      50
    Longest sequence length:                    66714
    bp-sum of all sequences :               123707632
    Number of sequences >1:                      9620
    N50 sequence length :                       20547
    NG50 sequence length :                      58999
    ....

Which tells us that we have ~10'000 raw reads with a total length of ~124 Mbp and a N50 of 20kbp.
It was from fragment 4 which is ~5Mbp large. This means we have a theoretical coverage of 124/5= 25x coverage.

![](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/pbS4_reads.png)
