# IMPORTANT

From now on, commands will not be explicit anymore but general and you have to adapt them for your need!

Now each group assembled their pieces and we will combine them for the further analysis.

Again we will split this exercise into 8 groups who will analyze different assemblies:

PacBio 

 1. miniasm raw
 2. miniasm racon
 3. miniasm quiver
 4. canu raw
 5. canu quiver

ONT

 6. miniasm raw
 7. miniasm racon
 8. canu raw

Get those from:

```
/scratch/beegfs/weekly/teacher
```


For each assembly, we need to concatenate the assemblies (4 in total each):

    bsub -q lr_course "cat assembly1.fasta assembly2.fasta assembly3.fasta assembly4.fasta > MyCombined.assembly.fasta"

The problem now is that we get many sequences which are having the same name - crashing many programs.
Let's fix this:

    bsub -q lr_course "../software/correct_fasta_format.pl -i MyCombined.assembly.fasta -r -p MyPrefix > MyCombined.assembly.corrected.fasta"


# Navigation

Go to Next section: [[Telomeric repeats]]

Return to [[Main page | Home]]


