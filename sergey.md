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


Mash result

```
IDY	#Match	MedianCount Significance p-value	Genome Name

0.999952	999/1000 	10 	0 NZ-511145-Escherichia_coli_str._K_12_substr._MG1655.fna 
0.999952 	999/1000 	10 	0 GCF_000952955.1-Escherichia_coli.fna 
0.999952 	999/1000 	10 	0 GCF_000750555.1-Escherichia_coli_BW25113.fna 
0.999952 	999/1000 	10 	0 GCF_000146735.1-Escherichia_coli_str._K_12_substr._MG1655star
0.999952 	999/1000 	11 	0 NG-562-Escherichia_coli.fna 
0.999952 	999/1000 	 9 	0 NZ-1343836-Escherichia_coli_O157_H7_str._F8092B.fna 
1 	1000/1000 	10 	0 NZ-1343836-Escherichia_coli_O157_H7_str._F8092B.fna 
1 	1000/1000 	11	 0 NC-562-pCM959-Escherichia_coli.fna 
1 	1000/1000 	13 	0 NG-562-pSH2-Escherichia_coli.fna 
1 	532/532 	10 	0 NG-562-pCB1-Escherichia_coli.fna 
```

Commonly varied parameters

```
corMhapSensitivity=high/normal/low
	- auto-set based on coverage, increase for heterozygous genomes (1.5+% divergence)

corOutCoverage=40/all
	- increase for heterozygous genomes

corMinCoverage=0/2/4
	- decrease for low coverage (<=30x) or very heterozygous higher coverage genome

correctedErrorRate=0.045/0.105
	- Sequel data/nanopore data use 0.105

batOptions="-dg 3 -db 3 -dr 1 -ca 500 -cp 50”
	- set if heterozygous genomes, separates haplotypes
-fast
	- experimental parameters to maximize speed, recommended for smaller nanopore genomes

```

## Compare reports 

```
diff -bwiy -W 200 asmTrio/haplotype*/asm.report |less
[CORRECTION/READS] 			       [CORRECTION/READS]
--                                                          --
-- In gatekeeper store './asm.gkpStore':                    -- In gatekeeper store './asm.gkpStore’:
--   Found 72166 reads. 			      | --   Found 76561 reads.
--   Found 226368430 bases (45.27 times coverage).	      | --   Found 256991726 bases (51.39 times coverage)
…


diff -bwiy -W 200 asm/asm.report asmTrio/haplotypeK12/asm.report | less
[CORRECTION/READS]                                    [CORRECTION/READS]
--                                                     --
-- In gatekeeper store './asm.gkpStore':               -- In gatekeeper store './asm.gkpStore’:
--   Found 150464 reads.                             | --   Found 72166 reads.
--   Found 486141309 bases (97.22 times coverage).   | --   Found 226368430 bases (45.27 times coverage).
…


```


## Nucmer for comparison

```
./mash-Linux64-v2.0/mash screen 				\
	refseq.genomes+plasmid.k21s1000.msh F1.fasta 	\
	| awk '{if ($1 >= 0.995) print $0}' |sort -gk1 |tail





```
