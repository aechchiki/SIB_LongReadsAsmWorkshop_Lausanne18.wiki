# Polish your Nanopore assembly : Racon

This section is relevant to [group IDs](work) 5-8.

## Note

In the next steps, we will describe the assembly itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). 

Make sure you carefully read [Vital-IT setup](setup_vitalit) section! 

# Map reads 

We can use [minimap2](https://github.com/lh3/minimap2)  again in order to map the reads:

```
bsub -q lr_course -n 10 -R "span[hosts=1]" "module add UHTS/Analysis/minimap2/2.8; \
minimap2 -t 10 -ax map-ont ONT_chrom4_S${i}.miniasm.fasta ONT_chrom4_S${i}.reads.fasta > ONT_chrom4_S${i}.miniasm.remap.sam"
```

# Polish

Here, we need to specify a set of nodes as the software needs the chipset features "SSEv4_1 SSEv4_2 AVX" in order to function correctly. Otherwise we get core dumps.

```
bsub -q lr_course -n 5 -R "span[hosts=1]"  -m "cpt129 cpt131 cpt132 cpt133 cpt171 cpt172 cpt181 cpt182 cpt183 cpt184 cpt185 cpt186" " module add UHTS/Assembler/racon/1.0.1; \
    racon ONT_chrom4_S${i}.reads.fasta ONT_chrom4_S${i}.miniasm.remap.sam ONT_chrom4_S${i}.miniasm.fasta -t 5 > ONT_chrom4_S${i}.miniasm.racon.fasta"
```

# Done!

# Navigation

Go to Next section: [Post-Assembly](postass_main)

Return to [[Main page | Home ]]
