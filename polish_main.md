#  Polishing of the assemblies

Assembly is now done. However, we still have a high error rate of > 12% with miniasm which we need to correct for.
This rate is much lower with canu ( less than 1%?) but it still benefits from polishing.

We will primarily use Racon for polishing to keep the work-flow similar between the PacBio and Nanopore analysis.
In general, the tool quiver from PacBio is much more efficient in cleaning residual errors as well as nanopolish for ONT.

For all polishing tools, we 1st have to map reads onto the assembly which is then used to generate consensus sequences.

![test](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/tree/master/media/ONT_miniasm_rawNucmer.png)