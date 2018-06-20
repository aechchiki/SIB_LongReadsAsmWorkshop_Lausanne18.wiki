# Polish your PacBio assembly: Quiver 

This section is relevant to [group IDs](work) 1-4.

## Note

In the next steps, we will describe the polishing itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). 

Make sure you carefully read [Vital-IT setup](setup_vitalit) section! 

# Map

Importantly, quiver is not only piling up a consensus sequence but it does local re-assembly of the regions.

Fisrt, we still have to map again the BAM files onto the assembly. This does not work with the extracted FASTA files but the original BAM files only. And it only works with the PacBio in-house tool [Blasr](https://github.com/PacificBiosciences/blasr) which is more sensitive than [minimap2](https://github.com/lh3/minimap2) but slower. We use here [pbalign](https://github.com/PacificBiosciences/pbalign), which is essentially a wrapper from PacBio which maps and indexes the alignments:

```
bsub -q lr_course -n 8 -R "span[hosts=1]" "/scratch/beegfs/monthly/eschmid/smrtlink/smrtcmds/bin/pbalign \
    PB_chrom4_S${i}.bam PB_chrom4_S${i}.miniasm.fasta PB_chrom4_S${i}.miniasm.pbalign.bam"
```

# Index

For [Quiver](https://github.com/PacificBiosciences/GenomicConsensus) to run, we need to index the assemblies with [samtools](https://github.com/samtools/samtools):

```
bsub -q lr_course "module add UHTS/Analysis/samtools/1.4; \
    samtools faidx PB_chrom4_S${i}.miniasm.fasta "
```

# Polish

Next, we can run the consensus algorithm "arrow" on it:

```
bsub -q lr_course -n 8 -R "span[hosts=1]"  "/scratch/beegfs/monthly/eschmid/smrtlink/smrtcmds/bin/quiver \
    PB_chrom4_S${i}.miniasm.pbalign.bam --referenceFilename PB_chrom4_S${i}.miniasm.fasta -o PB_chrom4_S${i}.miniasm.arrow.fasta --diploid -j 8 --algorithm arrow --fast"
```

Note: here we chose here the option `--fast` which is not ideal for your genome of interest and was only picked due to time constraints.

# Navigation

Go to Next section: [Post-Assembly](postass_main)

Return to [[Main page | Home ]]
