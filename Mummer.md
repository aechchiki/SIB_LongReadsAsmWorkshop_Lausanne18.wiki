\First, run [Mummer](http://mummer.sourceforge.net/).

    bsub -q lr_course  -n 10 -R "span[hosts=1]" "  module add UHTS/Analysis/mummer/4.0.0beta1; \
        nucmer chrom4.fasta MyAssembly.fasta -p MyPrefix "

Note: you can find the file `chrom4.fasta` in the directory: `/scratch/cluster/monthly/eschmid/workshop_assembly/ATH`

    bsub -q lr_course "module add UHTS/Analysis/mummer/4.0.0beta1; \
        mummerplot --layout --large  --postscript MyPrefix.delta -p MyPrefix"

**Important**: due to an unsolved bug with gnuplot this command does **not** succeed. It generates though the intermediate file which we can plot.

    bsub "gnuplot MyPrefix.gp"

**NOTE** for MacOS users, you can visualize the file locally if the output ps file outcomes zoomed, then re-run the second and third command here above, without the `--large` option:

```
bsub -q lr_course "module add UHTS/Analysis/mummer/4.0.0beta1; \
        mummerplot --layout --postscript MyPrefix.delta -p MyPrefix; \
        gnuplot MyPrefix.gp "
```

Here an example with Canu - first all fragments assembled independently with ONT

 ![test](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/ONT_miniasm_rawNucmer.png)

and similarly with PACBIO

![test](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/PB_miniasm_rawNucmer.png)


another nice way to visualize this, Dot [link](https://github.com/dnanexus/dot):

    python3 ../software/DotPrep.py --delta MyPrefix.delta

![](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/DotCanuFragments.png)


It further contains another piece of the mummer suite `dnadiff` which summarizes the above in quantitative numbers:

    bsub "module add UHTS/Analysis/mummer/4.0.0beta1; \
       dnadiff -d MyPrefix.delta -p MyPrefix"

Which generates a report similar to the below one (again similar example as above for combined Canu assembled fragments):

ONT:


```bash
                                [REF]                [QRY]
[Sequences]
TotalSeqs                          1                  117
AlignedSeqs               1(100.00%)          107(91.45%)
UnalignedSeqs               0(0.00%)            10(8.55%)

[Bases]
TotalBases                  18585056             25685781
AlignedBases        14979608(80.60%)     16630528(64.75%)
UnalignedBases       3605448(19.40%)      9055253(35.25%)

[Alignments]
1-to-1                          2645                 2645
TotalLength                 15307664             14336197
AvgLength                    5787.40              5420.11
AvgIdentity                    85.90                85.90

M-to-M                          3724                 3724
TotalLength                 17922993             16787839
AvgLength                    4812.83              4508.01
AvgIdentity                    85.76                85.76

[Feature Estimates]
Breakpoints                     7448                 7400
Relocations                      100                  105
Translocations                   454                    0
Inversions                         8                   78

Insertions                      2583                 4420
InsertionSum                 3723845             11229937
InsertionAvg                 1441.67              2540.71

TandemIns                          3                    3
TandemInsSum                     342                  565
TandemInsAvg                  114.00               188.33

```
This tells us now, that we have ~20% of unaligned nucleotides in the reference - which cant be found in the new assembly (in a meaningful match). On the other hand we do have additional 35% of unaligned bases in the other direction as well.

It further tells us that we have 26Mbp assembled instead of 18.5Mbp which is not surprising considering the fact that we have 3x 1Mbp overhang in the design. The identity in between 1-1 alignments is 86% which is very low. This shows the biggest problem with miniasm - that we have at the end an error rate close to the original one.

and PacBio:

```bash
[REF]                [QRY]
[Sequences]
TotalSeqs                          1                   55
AlignedSeqs               1(100.00%)           49(89.09%)
UnalignedSeqs               0(0.00%)            6(10.91%)

[Bases]
TotalBases                  18585056             22108612
AlignedBases        16642741(89.55%)     19862098(89.84%)
UnalignedBases       1942315(10.45%)      2246514(10.16%)

[Alignments]
1-to-1                          1478                 1478
TotalLength                 16947488             17038145
AvgLength                   11466.50             11527.84
AvgIdentity                    87.95                87.95

M-to-M                          1895                 1895
TotalLength                 19844080             19950206
AvgLength                   10471.81             10527.81
AvgIdentity                    87.93                87.93

[Feature Estimates]
Breakpoints                     3790                 3742
Relocations                       78                   40
Translocations                   128                    0
Inversions                         5                   28

Insertions                      1316                 2112
InsertionSum                 1984113              5102726
InsertionAvg                 1507.68              2416.06

TandemIns                          5                   11
TandemInsSum                     778                 4777
TandemInsAvg                  155.60               434.27
```

Now here we have less additionally assembled material (not surprising as filtering initially was less stringent) and we have as well less missing unaligned bases in both directions (~10%).

But similarly the identity is very low with < 90%.

# Navigation

Go to Next section: END.

Return to [[Main page | Home]]