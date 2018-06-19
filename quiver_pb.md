Importantly, quiver is not only piling up a consensus sequence but it does local re-assembly of the regions.

1st we have to map again the BAM files onto the assembly. 

This does not work with the extracted FASTA files but the original BAM files only. And it only works with the PacBio in-house tool blasr which is more sensitive than minimap2 but slower. The below used pbalign is essentially a wrapper from PacBio which maps and indexes the alignments.

```
bsub -q lr_course -n 8 -R "span[hosts=1]" "/scratch/beegfs/monthly/eschmid/smrtlink/smrtcmds/bin/pbalign PB_chrom4_S${i}.bam PB_chrom4_S${i}.miniasm.fasta  PB_chrom4_S${i}.miniasm.pbalign.bam"

```
We need for quiver to index the assemblies with samtools

     bsub -q lr_course "module add UHTS/Analysis/samtools/1.4; samtools faidx PB_chrom4_S${i}.miniasm.fasta "

Next we can run the consensus algorithm "arrow" on it:

```
bsub -q lr_course -n 8 -R "span[hosts=1]"  "/scratch/beegfs/monthly/eschmid/smrtlink/smrtcmds/bin/quiver PB_chrom4_S${i}.miniasm.pbalign.bam --referenceFilename PB_chrom4_S${i}.miniasm.fasta -o PB_chrom4_S${i}.miniasm.arrow.fasta --diploid -j 8 --algorithm arrow --fast"
```

Note: we chose here the option `--fast` which is not ideal for your genome of interest and was only picked due to time reasons.

# Navigation

Go to Next section: 

Return to [[Main page | Home ]]
