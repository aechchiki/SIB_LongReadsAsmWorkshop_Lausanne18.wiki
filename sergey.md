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

### With binning 

```

trioCanu -p asm -d asmTrio			\
	genomeSize=5m 			\
	-haplotypeK12 K12.parental.fasta   	\
	-haplotypeO157 O157.parental.fasta 	\
	-pacbio-raw F1.fasta  -s spec.file	\
	> trio.out 2>&1

```

### Het params

```
canu -p asm -d asm 			\
	genomeSize=5m 			\
	corOutCoverage=all 		\
	corMhapSensitivity=high		\
	-pacbio-raw F1.fasta  -s spec.file	\
	> asm.out 2>&1
```


## Mash screen for QC

Run mash

```
./mash-Linux64-v2.0/mash screen 				\
	refseq.genomes+plasmid.k21s1000.msh F1.fasta 	\
	| awk '{if ($1 >= 0.995) print $0}' |sort -gk1 |tail
```

* Default Mash score uses union of sketches to estimate Jaccard
* Screen keeps reference sketches in memory and marks k-mers appearing in stream
  * Score based on smaller sequence, not union
  * Support protein searches (6-frame translation)

* Low memory footprint (<5gb) for RefSeq
* Rapid screen, real-time selection, resistance profiling


## Nucmer for comparison

```
./mash-Linux64-v2.0/mash screen 				\
	refseq.genomes+plasmid.k21s1000.msh F1.fasta 	\
	| awk '{if ($1 >= 0.995) print $0}' |sort -gk1 |tail





```
