# Outline 

This is a temporary page for participants to copy-paste the code shown by S. Koren during his tutorial/demo.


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

bsub -q lr_course "trioCanu -p asm -d asmTrio			\
	genomeSize=5m 			\
	-haplotypeK12 K12.parental.fasta   	\
	-haplotypeO157 O157.parental.fasta 	\
	-pacbio-raw F1.fasta  -s spec.file	\
	> trio.out 2>&1"

```

### Het params

```
bsub -q lr_course "canu -p asm -d asm 			\
	genomeSize=5m 			\
	corOutCoverage=all 		\
	corMhapSensitivity=high		\
	-pacbio-raw F1.fasta  -s spec.file	\
	> asm.out 2>&1"
```


## Mash screen for QC & Nucmer for comparison

Run mash

```
bsub -q lr_course "./mash-Linux64-v2.0/mash screen 				\
	refseq.genomes+plasmid.k21s1000.msh F1.fasta > mash.out"
```

And a bit of postprocessing...

```
cat mash.out | awk '{if ($1 >= 0.995) print $0}' | sort -gk1 | tail > file.out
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

### What is different


```
--
--  22-mers                                                                                           Fraction
--    Occurrences   NumMers                                                                         Unique Total
--       1-     1  17649000 *******************************************************************--> 0.6422 0.0498
--       2-     2   1776755 ********************************************************************** 0.7068 0.0598
--       3-     4    875413 **********************************                                     0.7284 0.0648
--       5-     7    357034 **************                                                         0.7447 0.0703
--       8-    11    215158 ********                                                               0.7541 0.0753
--      12-    16    212717 ********                                                               0.7610 0.0809
--      17-    22    355947 **************                                                         0.7690 0.0902
--      23-    29    732144 ****************************                                           0.7832 0.1131
--      30-    37   1077231 ******************************************                             0.8116 0.1730
--      38-    46    738494 *****************************                                          0.8501 0.2756
--      47-    56    693521 ***************************                                            0.8748 0.3565
--      57-    67   1649543 ****************************************************************       0.9022 0.4698
--      68-    79    976063 **************************************                                 0.9634 0.7690
--      80-    92     99811 ***                                                                    0.9944 0.9440
--      93-   106     16180                                                                        0.9974 0.9631
--     107-   121     11070                                                                        0.9979 0.9673

```
...and
 

```
--  22-mers                                                                                           Fraction
--    Occurrences   NumMers                                                                         Unique Total
--       1-     1   6803921 *******************************************************************--> 0.5334 0.0378
--       2-     2    430558 **************                                                         0.5672 0.0426
--       3-     4    165330 *****                                                                  0.5763 0.0445
--       5-     7     51018 *                                                                      0.5821 0.0463
--       8-    11     25100                                                                        0.5848 0.0475
--      12-    16     66727 **                                                                     0.5867 0.0490
--      17-    22    477479 ***************                                                        0.5940 0.0572
--      23-    29   1737281 **********************************************************             0.6419 0.1290
--      30-    37   2096401 ********************************************************************** 0.7893 0.4137
--      38-    46    657230 *********************                                                  0.9414 0.7799
--      47-    56    105009 ***                                                                    0.9823 0.9002
--      57-    67     65720 **                                                                     0.9897 0.9273
--      68-    79     18301                                                                        0.9945 0.9486
--      80-    92      9858                                                                        0.9958 0.9551
--      93-   106     10690                                                                        0.9966 0.9600
--     107-   121      8705                                                                        0.9974 0.9658
```

## Compare to the reference 

```
bsub -q lr_course "module load UHTS/Analysis/mummer/4.0.0beta1; \ 
   dnadiff -p k12 references/k12.fasta asmTrio/haplotypeK12/asm.contigs.fasta"
bsub -q lr_course "module load UHTS/Analysis/mummer/4.0.0beta1; \ 
    dnadiff -p o157 references/o157.fasta asmTrio/haplotypeO157/asm.contigs.fasta"
bsub -q lr_course "module load UHTS/Analysis/mummer/4.0.0beta1; \ 
    dnadiff -p combined references/combined.fasta asm/asm.contigs.fasta"
```


```
less combined.report

NUCMER                               
			[REF]              [QRY]
[Sequences]
TotalSeqs                          4                  287
AlignedSeqs                3(75.00%)         287(100.00%)
UnalignedSeqs              1(25.00%)             0(0.00%)
[Bases]
TotalBases                  10238036              9045426
AlignedBases        10099531(98.65%)      8927944(98.70%)
UnalignedBases         138505(1.35%)        117482(1.30%)
[Alignments]
1-to-1                           315                  315
TotalLength                  8864037              8862940
AvgLength                   28139.80             28136.32
AvgIdentity                    99.57                99.57

```

```
diff -bwiy k12.report o157.report

NUCMER				     NUCMER                               
		   [REF]                [QRY]	  	                 [REF]                [QRY]
[Sequences]				     [Sequences]
TotalSeqs                          1                    5     |	TotalSeqs                          3                   33
AlignedSeqs               1(100.00%)            1(20.00%)     |	AlignedSeqs                2(66.67%)          33(100.00%)
UnalignedSeqs               0(0.00%)            4(80.00%)     |	UnalignedSeqs              1(33.33%)             0(0.00%)
[Bases]				     [Bases]
TotalBases                   4643559              4663994     |	TotalBases                   5594477              5739128
AlignedBases         4630802(99.73%)      4640291(99.49%)     |	AlignedBases         5449625(97.41%)      5605844(97.68%)
UnalignedBases          12757(0.27%)         23703(0.51%)     |	UnalignedBases         144852(2.59%)        133284(2.32%)
[Alignments]				     [Alignments]
1-to-1                            18                   18     |	1-to-1                            99                   99
TotalLength                  4637745              4637699     |	TotalLength                  5452143              5452096
AvgLength                  257652.50            257649.94     |	AvgLength                   55072.15             55071.68
AvgIdentity                    99.98                99.98     |	AvgIdentity                    99.91                99.91

```

### Compare to the reference

```
bsub -q lr_course "module load UHTS/Analysis/mummer/4.0.0beta1; \
    mummerplot -p k12 --large --fat --png k12.1delta"
bsub -q lr_course "module load UHTS/Analysis/mummer/4.0.0beta1; \
    mummerplot -p o157 --large --fat --png o157.1delta"
bsub -q lr_course "module load UHTS/Analysis/mummer/4.0.0beta1; \
    mummerplot -p combined --large --fat --png combined.1delta"

```
