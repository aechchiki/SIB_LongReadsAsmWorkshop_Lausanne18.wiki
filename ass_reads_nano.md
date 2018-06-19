# Quickly analyze your Nanopore reads!

This section is relevant to [group IDs](work) 5-8.

## Note

In the next steps, take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). Make sure you carefully read [Vital-IT setup](setup_vitalit) section! 

# Assess your reads

We will first assess our reads subset, in order to get a feeling for:

 - total bp sum
 - theoretical coverage
 - N50 read length

Emanuel prepared a script for you!

```
bsub -q lr_course "module add R/latest; \ 
    software/assesV4.2.pl -s 1 -t 1 -i PB_chrom4_S${i}.reads.fasta -p > ONT_chrom4_S${i}.reads.txt"
```

Upon execution, you'll get two output files:

 - a text file with some stats
 - a plot visualizing the distribution of sizes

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

# Tutorials

You're now ready to launch the assembly itself!

According your [group ID](work), follow the tutorial:
 - [Miniasm: Nanopore data](miniasm_nano)
 - [Canu: Nanopore data](canu_nano)


# Navigation

Go to Next section: Choose any of the above (Tutorials).

Return to [[Main page | Home ]]