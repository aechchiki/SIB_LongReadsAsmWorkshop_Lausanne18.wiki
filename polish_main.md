#  Polishing of the assemblies

Assembly is now done. However, we still have a high error rate of > 12% with Miniasm which we need to correct for.
This rate is much lower with Canu (less than 1%?) but it still benefits from polishing.

## Selected software

As a general polishing software suitable for assemblies issue from long-reads, we will use [Racon](https://github.com/isovic/racon). This will allow to keep the workflow similar between the PacBio and Nanopore analysis. 

We will also use technology-specific polishers, much more efficient in cleaning residual errors: 

- [Quiver](https://github.com/PacificBiosciences/GenomicConsensus) for PacBio 
- [Nanopolish](https://github.com/jts/nanopolish) for Nanopore

# Tutorials

According your [group ID](work), follow the tutorial:
 - [Racon: PacBio data](racon_pb)
 - [Racon: Nanopore data](racon_nano)
 - [Quiver: PacBio data](quiver_pb)
 - [Nanopolish: Nanopore data](nanopolish_nano)

# Navigation

Go to Next section: Choose any of the above (Tutorials).

Return to [[Main page | Home ]]


