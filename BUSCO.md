We can fetch the entire CHR4 as present in TAIR10, so that we can later compare our results to what we expect to find from the reference.

First, we import the module for BUSCO:

      module add UHTS/Analysis/busco/3.0.2;

This will automatically load the package [Augustus](http://bioinf.uni-greifswald.de/augustus/) for gene prediction. Unfortunately it needs though the permission to write in the config folder of Augustus where species specific models are kept.

Therefore, you can find as well an Augustus installation in the local `software` folder.
So, we need to make BUSCO aware of this updated config directory:


    bsub -q lr_course -n 5 -R "span[hosts=1]" "module add UHTS/Analysis/busco/3.0.2; \
     export AUGUSTUS_CONFIG_PATH=$PWD/software/augustus-3.2.3/config/; \
     python /software/UHTS/Analysis/busco/3.0.2/scripts/run_BUSCO.py -i MyAssembly.fasta -o MyPrefix -l software/embryophyta_odb9 -m geno -c 5 -sp arabidopsis"

This should give us a result similar to the one below which was on the chromosome 4 reference:

     INFO    Results:
     INFO    C:17.9%[S:17.8%,D:0.1%],F:0.1%,M:82.0%,n:1440
     INFO    258 Complete BUSCOs (C)
     INFO    257 Complete and single-copy BUSCOs (S)
     INFO    1 Complete and duplicated BUSCOs (D)
     INFO    1 Fragmented BUSCOs (F)
     INFO    1181 Missing BUSCOs (M)
     INFO    1440 Total BUSCO groups searched

Obviously it is not surprising to find many missing as we have only 1 chromosome analyzed.

# Navigation

Go to Next section: [[Remapping of raw reads]]

Return to [[Main page | Home]]

