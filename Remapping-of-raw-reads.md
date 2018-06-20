As already done for the polishing step, one can map back the original reads to the assembled pieces and then visualize the
coverage. Ideally this should be rather uniform over the contig often with a decreasing slope towards the edges.

```
bsub  -q lr_course    'module add UHTS/Analysis/BEDTools/2.26.0;\
bedtools genomecov -ibam My.bam -bga -g MyAssembly.fasta > MyMapping.bedGraph '
```

In this case the option `bga` specifies that as well uncovered regions will be analyzed, resulting in a `0` coverage in these regions.

These graphs are best visualized with a genome viewer, e.g. IGV. [You can find IGV here](http://software.broadinstitute.org/software/igv/download) for different OS installation-free.

If we have enough time, download it, install it and load your genome alongside with the bedGraph file to visualize the coverage.

# Navigation

Go to Next section: [[Mummer]]

Return to [[Main page | Home]]