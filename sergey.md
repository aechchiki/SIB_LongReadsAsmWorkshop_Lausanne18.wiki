# Outline 

## Setup

```
tar xvzf /scratch/beegfs/monthly/aechchik/LR_koren/inputsAndResults.tar.gz –C ./



wget https://github.com/marbl/Mash/releases/download/v2.0/mash-Linux64-v2.0.tar
wget https://gembox.cbcb.umd.edu/mash/refseq.genomes%2Bplasmid.k21s1000.msh
tar xvf mash-Linux64-v2.0.tar



module load UHTS/Analysis/mummer/4.0.0beta1

```

## Assemble with and without binning



## Mash screen for QC




## Nucmer for comparison

```

tar xvzf /scratch/beegfs/monthly/aechchik/LR_koren/inputsAndResults.tar.gz –C ./



wget https://github.com/marbl/Mash/releases/download/v2.0/mash-Linux64-v2.0.tar
wget https://gembox.cbcb.umd.edu/mash/refseq.genomes%2Bplasmid.k21s1000.msh
tar xvf mash-Linux64-v2.0.tar



module load UHTS/Analysis/mummer/4.0.0beta1

trioCanu -p asm -d asmTrio			\
	genomeSize=5m 			\
	-haplotypeK12 K12.parental.fasta   	\
	-haplotypeO157 O157.parental.fasta 	\
	-pacbio-raw F1.fasta  -s spec.file	\
	> trio.out 2>&1

canu -p asm -d asm 			\
	genomeSize=5m 			\
	corOutCoverage=all 		\
	corMhapSensitivity=high		\
	-pacbio-raw F1.fasta  -s spec.file	\
	> asm.out 2>&1


./mash-Linux64-v2.0/mash screen 				\
	refseq.genomes+plasmid.k21s1000.msh F1.fasta 	\
	| awk '{if ($1 >= 0.995) print $0}' |sort -gk1 |tail





```
