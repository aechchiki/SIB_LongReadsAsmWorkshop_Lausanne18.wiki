# Visualization of the assembly graph

Both Canu and Miniasm generate genome assembly graphs in `.gfa` format which you can visualize e.g. with [Bandage](https://github.com/rrwick/Bandage/wiki).

You can find .zip containers of binaries for Mac, Linux and Windows in the software folder in your working directory or from the [official download page](http://rrwick.github.io/Bandage/). You can try to download these locally on your computer and execute them.

## Warning

There are a few dependencies which are described in `.txt` files within these containers. If it does not work off straight, don't worry we will visualize a few ones together.

## Example 

Here is the output of Bandage for PacBio assembly using Miniasm for group 1.

![Visualization example](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/bandage_miniasmPB1.png)

## Coverage

    bsub  -q lr_course   'module add UHTS/Analysis/BEDTools/2.26.0; \
    bedtools genomecov -isam PB_chrom4_S${i}.miniasm.remap.sam -bga -g PB_chrom4_S${i}.miniasm.fasta > PB_chrom4_S${i}.miniasm..bedGraph'

 # Navigation

Go to Next section: [[Polishing | polish_main]]

Return to [[Main page | Home ]]