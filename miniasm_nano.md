# Assemble your Nanopore data: Miniasm

This section is relevant to [group IDs](work) 5-8.

## Note

In the next steps, we will describe the assembly itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). 

Make sure you carefully read [Vital-IT setup](setup_vitalit) section! 

# Overlapping

```
bsub -q lr_course -n 5 -R "span[hosts=1]" "module add UHTS/Analysis/minimap2/2.8; \
  minimap2 -x ava-ont -t 5 ONT_chrom4_S${i}.reads.fasta ONT_chrom4_S${i}.reads.fasta > ONT_chrom4_S${i}.overlap.paf "
```

# Assembly

```
bsub -q lr_course "module add UHTS/Analysis/miniasm/0.2.r159.dirty; \
  miniasm -f ONT_chrom4_S${i}.reads.fasta ONT_chrom4_S${i}.overlap.paf -R > ONT_chrom4_S${i}.miniasm.gfa"
```

# Format conversion

The `gfa` format is very useful as it keeps the assembly path and how elements are connected. Unfortunately most down-stream tools dont accept it yet and we need to convert the `gfa` -format to `fasta`-format.

### Note

The next script are very lightweight and can quickly be executed without bsub!

```
awk '/^S/{print ">"$2"\n"$3}' ONT_chrom4_S${i}.miniasm.gfa | fold > ONT_chrom4_S${i}.miniasm.fasta
```

```
software/assesV4.2.pl -t 1 -s 1 -i ONT_chrom4_S${i}.miniasm.fasta -l -p > ONT_chrom4_S${i}.miniasm.assess.txt
```

# Done!

Now importantly, these assembled sequences still have the average technology (ONT) error rate. In order to make it more usable, we have to go through polishing. In general, polishing takes a lot of time - often more time than the assembly itself (especially with miniasm).

# Navigation

Go to Next section: [[Visualize your assembly | asm_viz]].

Go to Next section: [[Polishing | polish_nano]] .

Return to [[Main page | Home ]]
