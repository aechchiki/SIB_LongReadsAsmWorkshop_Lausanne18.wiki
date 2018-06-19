For Racon we can use minimap2 again in order to map the reads which is great as it is extremly fast.

```
bsub -q lr_course -n 10 -R "span[hosts=1]" "module add UHTS/Analysis/minimap2/2.8; \
minimap2 -t 10 -ax map-ont ONT_chrom4_S${i}.miniasm.fasta ONT_chrom4_S${i}.reads.fasta > ONT_chrom4_S${i}.miniasm.remap.sam"
```

Here we need to specify a set of nodes as the software needs the chipset features "SSEv4_1 SSEv4_2 AVX" in order to function correctly. Otherwise we get core dumps.

```
bsub -q lr_course -n 5 -R "span[hosts=1]"  -m "cpt129 cpt131 cpt132 cpt133 cpt171 cpt172 cpt181 cpt182 cpt183 cpt184 cpt185 cpt186" " module add UHTS/Assembler/racon/1.0.1; racon ONT_chrom4_S${i}.reads.fasta ONT_chrom4_S${i}.miniasm.remap.sam ONT_chrom4_S${i}.miniasm.fasta -t 5 > ONT_chrom4_S${i}.miniasm.racon.fasta"
```

# Navigation

Go to Next section: 

Return to [[Main page | Home ]]

