# Welcome!

 This page contains the teaching material for the hands-on session of the course **Long reads applied to plant genome assembling** (SIB/CUSO).

* [SIB/CUSO course program & schedule](https://biologie.cuso.ch/index.php?id=1741&L=0&tx_displaycontroller[showUid]=4089)
* [Course page (feedback, slides)](https://edu.sib.swiss/course/view.php?id=347) -  login to access the content!
* [[Contributors to this tutorial  | contributors ]]


# Hands-on session

This material should provide a first-steps support on how to operate with long reads using command line tools. The goal is to provide a starting point for researchers that are familiar with next generation data and Unix operations but new to long read sequencing and genome assembly.

* [[Learning objectives | learning_objectives]]

# Table of content

* Sergey's [[Hands-on|sergey]]

* Computation platform
  * Vital-IT: 
    * [[Connect to Vital-IT| vitalit_connect]] 
    * [[Setup your environment| vitalit_setup]] 
  * [[UNIX refresh | unix]]
* Pre-assembly
  * [[Data | bio]]
  * [[Working groups | work]]
* [[ Assembly | assembling]]
  * [[Assess your reads | ass_reads]]
    * [[PacBio reads | ass_reads_pb]]
    * [[Nanopore reads | ass_reads_nano]]
  * [[Assembling | ass_main]]
    * [[Miniasm: PacBio data | miniasm_pb]]
    * [[Miniasm: Nanopore data | miniasm_nano]]
    * [[Canu: PacBio data | canu_pb]]
    * [[Canu: Nanopore data | canu_nano]]
  * [[Assembly visualization | asm_viz]]
  * [[Assembly polishing | polish_main]]
    * [[Racon: PacBio data | racon_pb]]
    * [[Racon: Nanopore data | racon_nano]]
    * [[Quiver: PacBio data | quiver_pb]]
    * [[Nanopolish: Nanopore data | nanopolish_nano]]
* [[Post-assembly | postass_main]]
  * [[Telomeric repeats| Telomeric repeats]]
  * [[Gene prediction|Gene prediction]]
  * [[BUSCO| BUSCO]]
  * [[Remapping of raw reads| Remapping of raw reads]]
  * [[Mummer| Mummer]]
* [[Results | Results]]

Your feedback is important to us and greatly appreciated. You can open [an issue](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/issues) for this purpose
[Emanuel Schmid-Siegert](https://www.linkedin.com/in/emanuel-schmid-82496214/)<sup>1</sup>,
[Amina Echchiki](https://www.linkedin.com/in/amina-echchiki-9b829912a/) <sup>2</sup>

1. [Vital-IT](https://www.vital-it.ch/about/team), Swiss Institute of Bioinformatics.

2. [University of Lausanne](https://www.unil.ch/dee/home/menuinst/people/graduate-students/amina-echchiki.html), [Swiss Institute of Bioinformatics](http://www.sib.swiss/robinson-rechavi-marc/members)

# Navigation

Return to [[Main page | Home]]
The aim of this practical session is to get your hands on real genomic data (DNA) generated from two long-reads sequencing platforms:

* Oxford Nanopore (ONT) [MinION](https://nanoporetech.com/products/minion)
* Pacific Biosciences (PacBio) [Sequel](http://www.pacb.com/products-and-services/pacbio-systems/sequel/)


At the end of this hands-on session, the participants are expected to have learned:

- current state of the art technology, approaches and caveat in genome assembly assessment
- the pre-assembly steps (reads extraction, read filtering, reads subset)
- to assemble genomic reads into contigs
- to compare the assembled contigs to the reference for the analyzed species
- to evaluate genome completeness (remapping, coverage analysis, BUSCO)
- to predict coding genes (Augustus)
- the usage and theory behind the used software

# Navigation

Return to [[Main page | Home]]
# Connecting to the Vital-IT cluster

By now, you should have received a username and password to access the high performance computing cluster of the SIB (Vital-IT). You should use this login even though you already have a Vital-IT account, since we requested some privileges for the participants comfort:
 - 8 GB RAM by default
 - 24 h run-time
 - 12 dedicated nodes

In order to connect to the cluster and set up your working directory follow the next steps, depending on your OS:

## For Linux / Mac OSX users

In a terminal, type:

`ssh <username>@prd.vital-it.ch`

You will be prompted to input your user password:

- type in your password
- press "Enter"

You are in!

## For Windows users

You should first install a ssh client (e.g., [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)).

If you already have one, we assume you know how to use it.

If you do not have a ssh client, using PuTTY:
- download PuTTY for your platform (the 1st link is usually the best)
- set up PuTTY on your local machine ("Next")
- when prompted for PuTTY configuration, on the Connextion>SSH tab enter your credentials (e.g. `<username>@prd.vital-it.ch`), then hit "Open"
- when prompted for PuTTY security alert, trust the host to allow connection ("Yes")

You are in!

# Navigation

Go to [Set up & use working directory in Vital-IT](vitalit_setup)

Return to [[Main page | Home]]
# Working on the cluster

You can find [here](https://edu.sib.swiss/course/view.php?name=Vital-IT_Infrastructure_Usage) some documentation describing in detail the usage of the cluster.

A few **important** points:

 - do not execute programs directly on the cluster ! (exceptions are e.g. `wget; mkdir; mv; cp`)
 - running jobs can be checked via `bjobs` and `bjobs -a` to show finished jobs as well
 - unintended jobs can be killed via `bkill jobID`
 - if you want to kill all your jobs `bkill -u userID 0`
 - add `-o output.txt -e error.txt` to capture errors and additional information, but give meaningful names!
 - sending many jobs will decrease your priority, thus verify your commands before you send them

# Setting up your working directory

On Vital-IT, you must read and write files in the "scratch" directory:

```
cd /scratch/beegfs/weekly/
```

Be careful, files in this folder are erased after a month! At the end of the practicals, if you want to keep your results, you need to back-up the data, for example in a compressed tarball that you move to your home or archive folder, or to another computer.

Create your own directory:

```
mkdir <username>; cd <username>
```

You will always be working from this directory. Before launching commands please be sure that you are located in the right directory (`pwd`). The expected output should always be: `/scratch/beegfs/monthly/<username>` or any nested folders.

# Submitting commands to the cluster

It is **NOT** allowed to launch any calculation on the frontal machine where you are connected (`prd.vital-it.ch`), except for very light jobs.

You need to submit each job for batched execution through a job scheduler that will dispatch it on the cluster nodes (LSF).

Use for example:

```
bsub "<command line>"
```

Or, better, write your commands in a script and submit it with:

```
bsub < script.sh
```

## Useful links

Have a look at [this short tutorial](http://bioinfo.unil.ch/tp/SIB_LongReadsWorkshop_Bern16/vital-it-usage.html) to help you write such a script yourself.

To save you some typing, we also provide you a [skeleton](skeleton.sh) for a submission script.

You can specify the BSUB parameters according [LSF BSUB parameters](https://www.ibm.com/support/knowledgecenter/en/SSETD4_9.1.2/lsf_command_ref/bsub.1.html).

You can monitor jobs according [LSF rules](https://www.ibm.com/support/knowledgecenter/en/SSETD4_9.1.2/lsf_kc_cmd_ref.html).

# Navigation

Go to Next section: [Pre-assembly steps](bio)

Get a [Unix refresh](unix)

Return to [[Main page | Home]]
# You'll be logging to a UNIX-based OS

The server you are using as working platform is based on [CentOS](https://en.wikipedia.org/wiki/CentOS): you can use [Unix](https://en.wikipedia.org/wiki/Unix) to communicate with it.

We assume that you have some sort of familiarity with Unix, since you had the opportunity to take the [SIBWeb Unix Fundamentals](https://edu.isb-sib.ch/course/view.php?id=82) e-learning module.

In case you would like a refresh, we provide you a [Unix cheat sheet](http://cheatsheetworld.com/programming/unix-linux-cheat-sheet/): the section *File system* should be enough to satisfy the purposes of this tutorial.

We try to be as clear as possible, but in case we use technical concepts you don't fully understand, we provide you a [Unix vocabulary](https://www.cs.bu.edu/teaching/unix/reference/vocab.html). You can of course also ask us directly (we don't bite ☺ ).

# Some basic commands

Once you're logged to the server, you should find yourself at home.

To check your location, you can use the command `pwd`: this will return the absolute path to your current folder.

```
$ pwd
/home/<username>
```

To create a new directory, you can use the command `mkdir`: this will create a new folder from within your current folder, unless otherwise specified.

```
mkdir <foldername>            # will create <foldername> with absolute path: /home/<username>/<foldername>
mkdir /path/to/<foldername>   # will create <foldername> with absolute path: /path/to/<foldername>
```

To move to a directory, you can use the command `cd`: this will move to a new folder from within your current folder, unless otherwise specified. You can thus use `cd` command to browse through directories, just like you would do with your favorite file manager.

```
cd <foldername>               # will move to <foldername> with absolute path: /home/<username>/<foldername>
cd /path/to/<foldername>      # will move to <foldername> with absolute path: /path/to/<foldername>
cd ~                          # will move you to your home directory, equivalent of: cd /home/<username>
```

To remove a file or a directory, you can use the command `rm`. Please be aware that once you remove a file/directory, this one cannot be recovered anymore (it's not like a bin in GUI).

```
rm file                       # will remove the selected file
rm -r folder/                 # will remove the selected folder
```

To rename a file or a directory, you can use the command `mv`. This command can also be used to move a file through directories.

```
mv file new_file              # will rename file to new_file
mv file ../                   # will move file to the higher level directory
```

To list the files in a given directory, you can use the command `ls`: this will print a simple list of files and folder names present in the directory from which you execute the command. For a more detailed list, also including e.g., size and permissions, you might want to try `ls -lh`.

```
cd ~
ls -lh
```

To download data from the internet given the location on a web server, you can use the command `wget`: this will allow you to retrieve the content via HTTP(/S) and FTP. You can follow the download status checking the standard output flow (aka, your terminal).

```
wget <url>
```

To copy some files from a remote host (e.g., the Amazon machine) to the local host (e.g., your PC), you can use the the command `scp` - it uses ssh for data transfer and provides the same authentication as `ssh`.

```
scp username@remotehost:/path/to/file.txt /path/to/local/folder
```

# A very cool feature: manual pages

Manual pages (aka, man pages) are useful to access the documentation for a program you're interested in, ideally covering all the features that the program offers. For example, try it on one of the commands you just used. Note that if the command you are looking for is a bash builtin, `man` will redirect to the builtin man page:

```
man ls
man cd
```

By default, this will open a terminal pager program (e.g., `less`), so:
* to scroll the manual you just use the up/down arrows
* to quit it you need to hit the letter `q`
* to perform a full-text search you type your keyword with `/<keyword>`
* to navigate to the next highlighted instance with the letter `n`


Don't hesitate to learn more about Unix commands using man pages!

# Navigation

Go to Next section: [Pre-assembly steps](bio)

Return to [[Main page | Home]]
# Assembling a model plant genome

The oak genome is difficult to assemble in this session because of issues of biological (high level of heterozygosity >1%) and technical (PacBio coverage 20x) nature.

Instead, we will assemble another diploid plant: the model species *Arabidopsis thaliana*.
The raw data and the assembly are available from a very recent publication:

**High contiguity Arabidopsis thaliana genome assembly with a single nanopore flow cell** [(Michael et al., 2018, Nat. Comm)](https://www.nature.com/articles/s41467-018-03016-2#Sec9)

# Raw data

From this publication, we have the following data available from ENA:

 - [1 raw PacBio Sequel cell (`.bam`)](ftp://ftp.sra.ebi.ac.uk/vol1/ERA111/ERA1116568/bam/pb.bam)
 - [1 Nanopore run in (`.fq`)](ftp://ftp.sra.ebi.ac.uk/vol1/ERA111/ERA1116595/fastq/ont.fq.gz)


# Working data

We will try to assemble the chromosome 4 from *Arabidopsis* ( ~20 Mbp: the smallest chromosome).

We reported [here](preAssembly.md) the steps to subset reads from chromosome 4 from the whole raw dataset. If time allows, we will repeat the sub-setting of chromosomal reads together.

In short, the following steps have been executed:

 - raw data download and conversion
 - reads mapping onto chromosome 4
 - reads splitting for groups
 - reads filtering according to mapping
 - raw data subset to the reads of interest

 # Navigation

Go to Next section: [Setting up working groups](work)

Return to [[Main page | Home]]
# Setting up working groups

You should have now your group ID assigned.

Groups 1-4 will work on PacBio data.

Groups 5-8 will work on Nanopore data.


# Navigation

Go to Next section: [Genome Assembly](ass_main)

Return to [[Main page | Home]]
# Getting ready for assembly

Remember from [Previous section](ass_main) that, for each group:

 - all of you can go through the Miniasm assembly
 - only one of you may proceed to the Canu assembly

Before we start with the assembly process we have to provide some kind of structure to our data.

# Initial setup

1. Navigate to your working directory:  

```
cd scratch/cluster/weekly/
```

2. Generate a folder with the name of your userID: 

```
mkdir <username>
```

3. Navigate into that new directory: 

```
cd <username>
```

4. According your [group ID](work), thus whether you'll be using PacBio or nanopore data, copy the long reads for your group into that folder from:  

```
/scratch/beegfs/monthly/eschmid/workshop_assembly/ATH/PACBIO
```
or 

```
/scratch/beegfs/monthly/eschmid/workshop_assembly/ATH/ONT
```

5. You'll need also to copy some working scripts from: 

```
/scratch/beegfs/monthly/eschmid/workshop_assembly/ATH/software
```

## Working example

We will describe here two working examples to fetch data for PacBio or Nanopore to your current working directory (point 4 here above):

- Group 3 (PacBio, fragment 3): 

```
cp /scratch/beegfs/monthly/eschmid/workshop_assembly/ATH/PACBIO/PB_chrom4_S3.reads.fasta .
```

- Group 5 (ONT, fragment 1): 

```
cp /scratch/beegfs/monthly/eschmid/workshop_assembly/ATH/ONT/ONT_chrom4_S1.reads.fasta .
```


# Tutorials

According your [group ID](work), follow the tutorial:
 - [Miniasm: PacBio data](miniasm_pb)
 - [Miniasm: Nanopore data](miniasm_nano)
 - [Canu: PacBio data](canu_pb)
 - [Canu: Nanopore data](canu_nano)


 # Navigation

Go to Next section: Choose any of the above (Tutorials).

Return to [[Main page | Home ]]
Before launching the assembly, let's take a look at some stats on our data!

# Tutorials

According your [group ID](work), follow the tutorial:
 - [PacBio data assessment](ass_reads_pb)
 - [Nanopore data assessment](ass_reads_nano)

# Navigation

Go to Next section: Choose any of the above (Tutorials)

Return to [[Main page | Home]]# Quickly analyze your PacBio reads!

This section is relevant to [group IDs](work) 1-4.

## Note

In the next steps, take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). Make sure you carefully read [Vital-IT setup](setup_vitalit) section! 

# Assess your reads

We will first assess our reads subset, in order to get a feeling for:

 - total bp sum
 - theoretical coverage
 - N50 read length

Emanuel prepared a script for you!

```
bsub -q lr_course "module add R/latest; \ 
    software/assesV4.2.pl -s 1 -t 1 -i PB_chrom4_S${i}.reads.fasta -p > PB_chrom4_S${i}.reads.txt"
```

Upon execution, you'll get two output files:

 - a text file with some stats
 - a plot visualizing the distribution of sizes

For example:

    overall stats

    GC ratio (in %):                            38.13
    Shortest sequence length:                      50
    Longest sequence length:                    66714
    bp-sum of all sequences :               123707632
    Number of sequences >1:                      9620
    N50 sequence length :                       20547
    NG50 sequence length :                      58999
    ....

Which tells us that we have ~10'000 raw reads with a total length of ~124 Mbp and a N50 of 20kbp.
It was from fragment 4 which is ~5Mbp large. This means we have a theoretical coverage of 124/5= 25x coverage.

![](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/pbS4_reads.png)

Now let's setup the assembly directory.

# Navigation

Go to Next section: [[Assembling| assembling]]

Return to [[Main page | Home ]]# Quickly analyze your Nanopore reads!

This section is relevant to [group IDs](work) 5-8.

## Note

In the next steps, take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). Make sure you carefully read [Vital-IT setup](setup_vitalit) section! 

# Assess your reads

We will first assess our reads subset, in order to get a feeling for:

 - total bp sum
 - theoretical coverage
 - N50 read length

Emanuel prepared a script for you!

```
bsub -q lr_course "module add R/latest; \ 
    software/assesV4.2.pl -s 1 -t 1 -i ONT_chrom4_S${i}.reads.fasta -p > ONT_chrom4_S${i}.reads.txt"
```

Upon execution, you'll get two output files:

 - a text file with some stats
 - a plot visualizing the distribution of sizes

For example:

    overall stats

    GC ratio (in %):                            38.13
    Shortest sequence length:                      50
    Longest sequence length:                    66714
    bp-sum of all sequences :               123707632
    Number of sequences >1:                      9620
    N50 sequence length :                       20547
    NG50 sequence length :                      58999
    ....

Which tells us that we have ~10'000 raw reads with a total length of ~124 Mbp and a N50 of 20kbp.
It was from fragment 4 which is ~5Mbp large. This means we have a theoretical coverage of 124/5= 25x coverage.

![](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/pbS4_reads.png)

Now let's setup the assembly directory.

# Navigation

Go to Next section: [[Assembling| assembling]]

Return to [[Main page | Home ]]# Assembly

## Selected software

We will use two approaches for genome assembly from long reads:

- Minimap2 + Miniasm
- Canu

### Minimap2 + Miniasm

The [Minimap2](https://github.com/lh3/minimap2)+ [Miniasm](https://github.com/lh3/miniasm) approach is extremely rapid and allows us to obtain within short time the assembly of chromosome 4. It manages such an advantage in speed by assembling directly the raw reads without an hierarchical approach & correcting the reads.

There are limitations though:

- large repeats and repeats with very high similarity are much more difficult to resolve
- the assembly has the original long read error rate
- often many non-assembled fragments remain in the assembly

It is separated into 2 steps:

 1. overlapping of all reads with each other
 2. overlap-graph and steps to simplify it further (bubble popping, removing dead ends)

Suggested read:

- [Minimap + Miniasm](https://arxiv.org/pdf/1512.01801.pdf)
- [Minimap2 (major update)](https://arxiv.org/pdf/1708.01492v5.pdf)

### Canu

You had a pretty good introduction to [Canu](https://canu.readthedocs.io/en/latest/) by Sergey Koren himself this morning :)

Suggested read:

- [Canu](https://genome.cshlp.org/content/27/5/722)

# Navigation

Go to the Next section [[Assess your reads| ass_reads]]

Return to [[Main page | Home]]
# Assemble your PacBio data: Miniasm

This section is relevant to [group IDs](work) 1-4.

## Note

In the next steps, we will describe the assembly itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). 

Make sure you carefully read [Vital-IT setup](vitalit_setup) section! 

# Overlapping

```
bsub -q lr_course -n 5 -R "span[hosts=1]" "module add UHTS/Analysis/minimap2/2.8; 
    minimap2 -x ava-pb -t 5 PB_chrom4_S${i}.reads.fasta PB_chrom4_S${i}.reads.fasta > PB_chrom4_S${i}.overlap.paf"
```

# Assembly

```
bsub -q lr_course "module add UHTS/Analysis/miniasm/0.2.r159.dirty; \
    miniasm -f PB_chrom4_S${i}.reads.fasta PB_chrom4_S${i}.overlap.paf -R  > PB_chrom4_S${i}.miniasm.gfa"
```

# Format conversion

The `gfa` format is very useful as it keeps the assembly path and how elements are connected. Unfortunately most down-stream tools dont accept it yet and we need to convert the `gfa` -format to `fasta`-format.

### Note

The next script are very lightweight and can quickly be executed without bsub!

```
awk '/^S/{print ">"$2"\n"$3}' PB_chrom4_S${i}.miniasm.gfa | fold > PB_chrom4_S${i}.miniasm.fasta
```

```
module add R/latest; software/assesV4.2.pl -t 1 -s 1 -i PB_chrom4_S${i}.miniasm.fasta -l -p > PB_chrom4_S${i}.miniasm.assess.txt
```


# Done!

Now importantly, these assembled sequences still have the average PacBio error rate (>12%). In order to make it more usable, we have to go through polishing. In general, polishing takes a lot of time - often more time than the assembly itself (especially with miniasm).

# Navigation

Go to Next section: [[Visualize your assembly | asm_viz]].

Return to [[Main page | Home ]]
# Assemble your Nanopore data: Miniasm

This section is relevant to [group IDs](work) 5-8.

## Note

In the next steps, we will describe the assembly itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). 

Make sure you carefully read [Vital-IT setup](vitalit_setup) section! 

# Overlapping

```
bsub -q lr_course -n 5 -R "span[hosts=1]" "module add UHTS/Analysis/minimap2/2.8; \
  minimap2 -x ava-ont -t 5 ONT_chrom4_S${i}.reads.fasta ONT_chrom4_S${i}.reads.fasta > ONT_chrom4_S${i}.overlap.paf "
```

# Assembly

```
bsub -q lr_course "module add UHTS/Analysis/miniasm/0.2.r159.dirty; \
  miniasm -f ONT_chrom4_S${i}.reads.fasta ONT_chrom4_S${i}.overlap.paf -R > ONT_chrom4_S${i}.miniasm.gfa"
```

# Format conversion

The `gfa` format is very useful as it keeps the assembly path and how elements are connected. Unfortunately most down-stream tools dont accept it yet and we need to convert the `gfa` -format to `fasta`-format.

### Note

The next script are very lightweight and can quickly be executed without bsub!

```
awk '/^S/{print ">"$2"\n"$3}' ONT_chrom4_S${i}.miniasm.gfa | fold > ONT_chrom4_S${i}.miniasm.fasta
```

```
module add R/latest; software/assesV4.2.pl -t 1 -s 1 -i ONT_chrom4_S${i}.miniasm.fasta -l -p > ONT_chrom4_S${i}.miniasm.assess.txt
```

# Done!

Now importantly, these assembled sequences still have the average technology (ONT) error rate. In order to make it more usable, we have to go through polishing. In general, polishing takes a lot of time - often more time than the assembly itself (especially with miniasm).

# Navigation

Go to Next section: [[Visualize your assembly | asm_viz]]

Return to [[Main page | Home ]]
# Assemble your PacBio data: Canu

This section is relevant to [group IDs](work) 1-4. 

Please *only* execute 1 Canu assembly per group!

## Note

In the next steps, we will describe the assembly itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

# Assembly

This time, please initiate a `screen` session prior to command execution:

```
screen
module add UHTS/Assembler/canu/1.6;
canu  -pacbio-raw PB_chrom4_S${i}.reads.fasta  -d CanuPB${i} -p PB${i} genomeSize=5m gridOptions="-q lr_course"
```

This will generate a new directory `CanuPB{i}` and write assembly files in there.

## Note 

We used a [screen](https://www.gnu.org/software/screen/manual/screen.html) to run the assembly. You can leave the session with the combination `Ctrl+a+d` and re-log later `screen -r`.


# Done!

# Navigation

Go to Next section: [[Visualize your assembly | asm_viz]]

Return to [[Main page | Home ]]
# Assemble your Nanopore data: Canu

This section is relevant to [group IDs](work) 5-8. 

Please *only* execute 1 Canu assembly per group!

## Note

In the next steps, we will describe the assembly itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

# Assembly

With the nanopore data we are a bit low in coverage which prevents correct assembly of the fragment 1 and fragment 2 with standard settings.
We will try to overcome this using `correctedErrorRate=0.105` as recommended by the [canu wiki](http://canu.readthedocs.io/en/latest/quick-start.html)

This time, please initiate a `screen` session prior to command execution:

```
screen
module add UHTS/Assembler/canu/1.6;
canu  -nanopore-raw ONT_chrom4_S${i}.reads.fasta  -d CanuONT${i} -p ONT${i} genomeSize=5m correctedErrorRate=0.105 gridOptions="-q lr_course"
```

This will generate a new directory `CanuONT{i}` and write assembly files in there.

## Note 

We used a [screen](https://www.gnu.org/software/screen/manual/screen.html) to run the assembly. You can leave the session with the combination `Ctrl+a+d` and re-log later `screen -r`.


# Done!

# Navigation

Go to Next section: [[Visualize your assembly | asm_viz]]

Return to [[Main page | Home ]]
# Visualization of the assembly graph

Both Canu and Miniasm generate genome assembly graphs in `.gfa` format which you can visualize e.g. with [Bandage](https://github.com/rrwick/Bandage/wiki).

You can find .zip containers of binaries for Mac, Linux and Windows in the software folder in your working directory or from the [official download page](http://rrwick.github.io/Bandage/). You can try to download these locally on your computer and execute them.

## Warning

There are a few dependencies which are described in `.txt` files within these containers. If it does not work off straight, don't worry we will visualize a few ones together.

## Example 

Here is the output of Bandage for PacBio assembly using Miniasm for group 1.

![Visualization example](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/bandage_miniasmPB1.png)

## Coverage

Convert sam to  binary 

    bsub  -q lr_course  "module add UHTS/Analysis/samtools/1.4; samtools view -h ONT_chrom4_S1.miniasm.remap.sam | samtools sort -o ONT_chrom4_S1.miniasm.remap.bam"

Index the bam file

    bsub -q lr_course  "module add UHTS/Analysis/samtools/1.4; samtools index ONT_chrom4_S1.miniasm.remap.bam"

calculate the coverage over the assembled pieces

    bsub  -q lr_course   "module add UHTS/Analysis/BEDTools/2.26.0; \
    bedtools genomecov -ibam ONT_chrom4_S${i}.miniasm.remap.bam -bga -g ONT_chrom4_S${i}.miniasm.fasta > ONT_chrom4_S${i}.miniasm..bedGraph"

 # Navigation

Go to Next section: [[Polishing | polish_main]]

Return to [[Main page | Home ]]#  Polishing of the assemblies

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


# Polish your PacBio assembly : Racon

This section is relevant to [group IDs](work) 1-4.

## Note

In the next steps, we will describe the assembly itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). 

Make sure you carefully read [Vital-IT setup](setup_vitalit) section! 

# Map reads 

We can use [minimap2](https://github.com/lh3/minimap2) again in order to map the reads:

```
bsub -q lr_course -n 10 -R "span[hosts=1]" "module add UHTS/Analysis/minimap2/2.8; \
minimap2 -t 10 -ax map-pb PB_chrom4_S${i}.miniasm.fasta PB_chrom4_S${i}.reads.fasta > PB_chrom4_S${i}.miniasm.remap.sam"
```

# Polish

Here, we need to specify a set of nodes as the software needs the chipset features "SSEv4_1 SSEv4_2 AVX" in order to function correctly. Otherwise we get core dumps.

```
bsub -q lr_course -n 5 -R "span[hosts=1]" -m "cpt129 cpt131 cpt132 cpt133 cpt171 cpt172 cpt181 cpt182 cpt183 cpt184 cpt185 cpt186" " module add UHTS/Assembler/racon/1.0.1; \
  racon PB_chrom4_S${i}.reads.fasta PB_chrom4_S${i}.miniasm.remap.sam PB_chrom4_S${i}.miniasm.fasta -t 5 > PB_chrom4_S${i}.miniasm.racon.fasta"
```

# Done!

# Navigation

Go to Next section: [Post-Assembly](postass_main)

Return to [[Main page | Home ]]

# Polish your Nanopore assembly : Racon

This section is relevant to [group IDs](work) 5-8.

## Note

In the next steps, we will describe the assembly itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). 

Make sure you carefully read [Vital-IT setup](setup_vitalit) section! 

# Map reads 

We can use [minimap2](https://github.com/lh3/minimap2)  again in order to map the reads:

```
bsub -q lr_course -n 10 -R "span[hosts=1]" "module add UHTS/Analysis/minimap2/2.8; \
minimap2 -t 10 -ax map-ont ONT_chrom4_S${i}.miniasm.fasta ONT_chrom4_S${i}.reads.fasta > ONT_chrom4_S${i}.miniasm.remap.sam"
```

# Polish

Here, we need to specify a set of nodes as the software needs the chipset features "SSEv4_1 SSEv4_2 AVX" in order to function correctly. Otherwise we get core dumps.

```
bsub -q lr_course -n 5 -R "span[hosts=1]"  -m "cpt129 cpt131 cpt132 cpt133 cpt171 cpt172 cpt181 cpt182 cpt183 cpt184 cpt185 cpt186" " module add UHTS/Assembler/racon/1.0.1; \
    racon ONT_chrom4_S${i}.reads.fasta ONT_chrom4_S${i}.miniasm.remap.sam ONT_chrom4_S${i}.miniasm.fasta -t 5 > ONT_chrom4_S${i}.miniasm.racon.fasta"
```

# Done!

# Navigation

Go to Next section: [Post-Assembly](postass_main)

Return to [[Main page | Home ]]
# Polish your PacBio assembly: Quiver 

This section is relevant to [group IDs](work) 1-4.

## Note

In the next steps, we will describe the polishing itself.
Take note that the variable `$i` represents the fragment on which you are working. Thus, you need to:
 - replace `${i}` by your group number
 - define globally i to your group number (e.g. `i=3`)

## Reminder

*NEVER* launch jobs on front-end, always submit jobs through LSF bsub (script or command-line). 

Make sure you carefully read [Vital-IT setup](setup_vitalit) section! 

# Map

Importantly, quiver is not only piling up a consensus sequence but it does local re-assembly of the regions.

Fisrt, we still have to map again the BAM files onto the assembly. This does not work with the extracted FASTA files but the original BAM files only. And it only works with the PacBio in-house tool [Blasr](https://github.com/PacificBiosciences/blasr) which is more sensitive than [minimap2](https://github.com/lh3/minimap2) but slower. We use here [pbalign](https://github.com/PacificBiosciences/pbalign), which is essentially a wrapper from PacBio which maps and indexes the alignments:

```
bsub -q lr_course -n 8 -R "span[hosts=1]" "/scratch/beegfs/monthly/eschmid/smrtlink/smrtcmds/bin/pbalign \
    PB_chrom4_S${i}.bam PB_chrom4_S${i}.miniasm.fasta PB_chrom4_S${i}.miniasm.pbalign.bam"
```

# Index

For [Quiver](https://github.com/PacificBiosciences/GenomicConsensus) to run, we need to index the assemblies with [samtools](https://github.com/samtools/samtools):

```
bsub -q lr_course "module add UHTS/Analysis/samtools/1.4; \
    samtools faidx PB_chrom4_S${i}.miniasm.fasta "
```

# Polish

Next, we can run the consensus algorithm "arrow" on it:

```
bsub -q lr_course -n 8 -R "span[hosts=1]"  "/scratch/beegfs/monthly/eschmid/smrtlink/smrtcmds/bin/quiver \
    PB_chrom4_S${i}.miniasm.pbalign.bam --referenceFilename PB_chrom4_S${i}.miniasm.fasta -o PB_chrom4_S${i}.miniasm.arrow.fasta --diploid -j 8 --algorithm arrow --fast"
```

Note: here we chose here the option `--fast` which is not ideal for your genome of interest and was only picked due to time constraints.

# Navigation

Go to Next section: [Post-Assembly](postass_main)

Return to [[Main page | Home ]]
# Polish your Nanopore assembly: Nanopolish 

This section is relevant to [group IDs](work) 5-8.

# Oh no!

Unfortunately we don't have the raw data available to do native ONT polishing with Nanopolish. If you have any data though, the software is available on the cluster for the future (kudos Emanuel).

# Navigation

Go to Next section: [Post-Assembly](postass_main)

Return to [[Main page | Home ]]
# IMPORTANT

From now on, commands will not be explicit anymore but general and you have to adapt them for your need!

Now each group assembled their pieces and we will combine them for the further analysis.

Again we will split this exercise into 8 groups who will analyze different assemblies:

PacBio 

 1. miniasm raw
 2. miniasm racon
 3. miniasm quiver
 4. canu raw


ONT

 5. miniasm raw
 6. miniasm racon
 8. canu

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



An easy first thing to check is whether any telomeric regions have been assembled.
We would obviously only expect them in group 1 and 4 but lets check nevertheless as centromeric repeats can often be very similar.

The telomeric repeat in *Arabidopsis thaliana* is `TTTAGGG` and should appear at the end or beginning of a contig. 

Open your assembly file with `less` and search for such a repeat by pressing first `/` and then entering the sequence (1x or multiple times).

# Navigation

Go to Next section: [[Gene Prediction]]

Return to [[Main page | Home]][Augustus](http://bioinf.uni-greifswald.de/augustus/) needs a model in order to predict correctly genes in an organism.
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

Return to [[Main page | Home]]We can fetch the entire CHR4 as present in TAIR10, so that we can later compare our results to what we expect to find from the reference.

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

As already done for the polishing step, one can map back the original reads to the assembled pieces and then visualize the
coverage. Ideally this should be rather uniform over the contig often with a decreasing slope towards the edges.

```
bsub  -q lr_course    'module add UHTS/Analysis/BEDTools/2.26.0;\
bedtools genomecov -ibam My.bam -bga -g MyAssembly.fasta > MyMapping.bedGraph '
```

In this case the option `bga` specifies that as well uncovered regions will be analyzed, resulting in a `0` coverage in these regions.

These graphs are best visualized with a genome viewer, e.g. IGV. [You can find IGV here](http://software.broadinstitute.org/software/igv/download) for different OS installation-free.

If we have enough time, download it, install it and load your genome alongside with the bedGraph file to visualize the coverage.

# Navigation

Go to Next section: [[Mummer]]

Return to [[Main page | Home]]\First, run [Mummer](http://mummer.sourceforge.net/).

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

Return to [[Main page | Home]]Just a very brief page summarizing a view obtained results.

This was the finally used strategy:

![](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/assemblyStrategy.png)

which gave us the following results.

**Important**: keep in mind that we assembled 1 Mbp overlapping regions and therefore except many duplicated predicted proteins. So the absolute number of predicted proteins is less telling than the number of globally similar ones from the reference obtained.

The gene prediction on ATH chromosome 4 resulted with Augustus in 4341 proteins.
BUSCO on chroomosome 4 from ATH lead to 1181 missing BUSCOs.


| assembly                          	| augustus predicted genes # 	|  globally similar to reference #  	| BUSCO missing 	| Mummer % bp mapped from Ref 	| Mummer % identity of 1-1 matches 	|
|------------------------------------	|----------------------------	|-----------------------------------	|---------------	|-----------------------------	|----------------------------------	|
| PB  miniasm raw                   	| 3588                       	| 213                               	| 1437          	| 89.6 %                      	| 87.95 %                          	|
| PB  miniasm racon                 	| 4723                       	| 2460                              	| 1272          	| 94.6 %                      	| 97.8 %                           	|
| PB  miniasm quiver                	| 4960                       	| 3600                              	| 1193          	| 94.6 %                      	| 98.78 %                          	|
| PB  canu raw                      	| 5086                       	| 3420                              	| 1239          	| 96.82%                      	| 98.64 %                          	|
| ONT  miniasm raw                  	| 4317                       	| 192                               	| 1438          	| 80.6 %                      	| 85.9 %                           	|
| ONT  miniasm racon                	| 5462                       	| 2028                              	| 1366          	| 94 %                        	| 96.3 %                           	|
| ONT  canu raw  ( not fragmented!) 	| 3609                       	| 997                               	| 1386          	| 94 %                        	| 95.4 %                           	|

Importantly,  the Canu raw of ONT did not work for the fragments which we generated and only produces results when the entire genome was assembled and then subset to the chromosome 4. Therefore it is the **only one with no overlapping regions**.

Obviously there were time wise restrictions during this course, but the following strategy is recommended for a general *de novo* assembly strategy:

![](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/assemblyStrategy_optimal.png)