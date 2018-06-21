[Augustus](http://bioinf.uni-greifswald.de/augustus/) needs a model in order to predict correctly genes in an organism.
Even then, the number of 100% correctly predicted genes will likely never exceed 50-60% currently.

If one does not have a model, one has to provide external data and build one (verify as well). This is a long and tedious process.

    bsub -q lr_course "module add SequenceAnalysis/GenePrediction/augustus/3.2.3; \
    augustus --species=arabidopsis MyAssembly.fasta --genemodel=complete --gff3=on  > MyAssembly.Augustus.gff"

Here we only predict complete genes and not fragmented ones, to get a better feeling how many are not predicted due to incomplete assembled genes. Emanuel did a similar prediction on the chromosome4 from [TAIR](https://www.arabidopsis.org/), allowing us to compare the number of predicted genes with a reference.

We get 4341 predicted genes and proteins for the reference chromosome 4. Now we can actually address the question how many of the proteins which are supposed to be there - are actually there.

Let's first split the Augustus output into `.gff` annotation & protein `.fasta` file first:

    bsub -q lr_course "software/parse_Augustus_outV2.pl MyAssembly.Augustus.gff MyAssembly.Augustus.fasta MyAssembly.Augustus.Annotation.gff"

We are mostly interested in proteins which are similar on the global-global level. Therefore we use [ggsearch](http://nebc.nox.ac.uk/bioinformatics/docs/ggsearch.html) from the [fasta-suite](https://www.ebi.ac.uk/Tools/sss/fasta/?).

    bsub -q lr_course -n 5 -R "span[hosts=1]" "module add SequenceAnalysis/SequenceAlignment/fasta/36.3.8f;  ggsearch36  -b 1 -d 0 -E 1e-5 -m 8 -T 5 MyAssembly.Augustus.fasta chrom4.Augustus.fasta > MyAssembly.Augustus.ggsearch.out"

Note: take the `chrom4.Augustus.fasta` from: 
```
/scratch/cluster/monthly/eschmid/workshop_assembly/ATH
```

Here, we used parameters:

  - `-b 1` reports only the best hit
  - `-d 0` suppress reporting of alignments
  - `-E 1e-5` limits results to an E-score lower than this one
  - `-m 8` reports in a blast-similar format which looks similar than this one:

> PB_chrom41_g10  NC_003075.7_g9  40.60   699     278     231     1       605     1       562     1.3e-17 36.3    
> PB_chrom41_g22  NC_003075.7_g21 47.56   374     129     128     1       302     1       318     5.3e-20 35.6     
> PB_chrom41_g60  NC_003075.7_g67 49.09   371     112     151     1       292     1       299     1.6e-09 30.2     

With the following meaning of the columns

>   1. qseqid 	 query (e.g., gene) sequence id
>   2. sseqid 	 subject (e.g., reference genome) sequence id
>   3. pident 	 percentage of identical matches
>   4. length 	 alignment length
>   5. mismatch 	 number of mismatches
>   6. gapopen 	 number of gap openings
>   7. qstart 	 start of alignment in query
>   8. qend 	 end of alignment in query
>   9. sstart 	 start of alignment in subject
>   10. send 	 end of alignment in subject
>   11. evalue 	 expect value
>   12. bitscore 	 bit score

We can then assess how many of our query proteins got a global match: 

    awk '{print $1}' MyAssembly.Augustus.ggsearch.out | sort | uniq  | wc -l

And similarly the other way around how many unique ones from the reference had a global match:

    awk '{print $2}' MyAssembly.Augustus.ggsearch.out | sort | uniq  | wc -l

# Navigation

Go to Next section: [[BUSCO]]

Return to [[Main page | Home]]