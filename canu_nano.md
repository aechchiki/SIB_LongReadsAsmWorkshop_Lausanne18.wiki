# Assemble your Nanopore data: Canu

This section is relevant to [group IDs](work) 5-8. 

Please *only* execute 1 Canu assembly per group!

## Note

In the next steps, we will describe the assembly itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

# Assembly

With the nanopore data we are a bit low in coverage which prevents correct assembly of the fragment 1 and fragment 2 with standard settings.
We will try to overcome this using `correctedErrorRate=0.105` as recommended by the [canu wiki](http://canu.readthedocs.io/en/latest/quick-start.html)

This time, please initiate a `screen` session prior to command execution:

```
screen
module add UHTS/Assembler/canu/1.6;
canu  -nanopore-raw ONT_chrom4_S${i}.reads.fasta  -d CanuONT${i} -p ONT${i} genomeSize=5m correctedErrorRate=0.105
```

This will generate a new directory `CanuONT{i}` and write assembly files in there.

## Note 

We used a [screen](https://www.gnu.org/software/screen/manual/screen.html) to run the assembly. You can leave the session with the combination `Ctrl+a+d` and re-log later `screen -r`.


# Done!

# Navigation

Go to Next section: [[Visualize your assembly | asm_viz]].

Go to Next section: [[Polishing | polish_ont]].

Return to [[Main page | Home ]]
