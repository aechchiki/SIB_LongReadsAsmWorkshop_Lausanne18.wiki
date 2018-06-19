# Assemble your PacBio data: Canu

This section is relevant to [group IDs](work) 1-4. 

Please *only* execute 1 Canu assembly per group!

## Note

In the next steps, we will describe the assembly itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

# Assembly

This time, please initiate a `screen` session prior to command execution:

```
screen
module add UHTS/Assembler/canu/1.6;
canu  -pacbio-raw PB_chrom4_S${i}.reads.fasta  -d CanuPB${i} -p PB${i} genomeSize=5m &
```

This will generate a new directory `CanuPB{i}` and write assembly files in there.

## Note 

We used a [screen](https://www.gnu.org/software/screen/manual/screen.html) to run the assembly. You can leave the session with the combination `Ctrl+a+d` and re-log later `screen -r`.


# Done!

# Navigation

Go to Next section: [[Visualize your assembly | asm_viz]].

Go to Next section: [[Polishing | polish_pb]].

Return to [[Main page | Home ]]
