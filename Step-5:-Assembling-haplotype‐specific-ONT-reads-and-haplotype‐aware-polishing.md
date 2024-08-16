# Overview
This step is only intended for the binned ONT reads. After read binning by SortGrass, two sets of ONT reads are obtained, namely, h1.fastq and h2.fastq. Each set of reads needs to be assembled independently, and then the resulting assemblies need to be polished. I recommend NextDenovo to assemble the reads. For polishing, I developed PolishGrass, which does long-read polishing for each resulting assembly for two rounds using NextPolish. Then PolishGrass concatenates the two assemblies to do short-read polishing for another two rounds using Hapo-G.

# Install
For installing NextDenovo, please see [step 1](https://github.com/Yutang-ETH/PhaseGrass/wiki/Step-1:-generating-a-primary-assembly#install)

For installing NextPolishing and Hapo-G, please try this the conda dependency list file store here, https://github.com/Yutang-ETH/PhaseGrass/tree/main/PolishGrass. Please do the following command to install the dependencies:

`conda create --name PolishGrass --file PolishGrass_spec_file.txt` 

# Run
* For running NextDenovo assembly, please see [step 1](https://github.com/Yutang-ETH/PhaseGrass/wiki/Step-1:-generating-a-primary-assembly#run)

* Run PolishGrass
 
```
# clone the PhaseGrass repo to a local folder
git clone https://github.com/Yutang-ETH/PhaseGrass.git

# now make a new folder for PolishGrass and some folders inside to store input files
mkdir polish_grass && cd polish_grass && mkdir contig wgs_short wgs_long

# copy both haplotype assemblies to the contig folder

# copy short reads to the wgs_short folder

# copy long reads to the wgs_long folder

# from the PolishGrass folder in the PhaseGrass repo, copy the snakemake file PolishGrass to polish_grass folder

# open PolishGrass file with a text editor, edit the parameters in the file according to the comments, save the file

# run the PolishGrass snakemake pipeline
snakemake -c {number of threads} -p -s PolishGrass

# the final polished haplotype assemblies are stored in the final_hap folder in polish_grass:
# sample.nextpolish.hapog.polished.h1.fasta, sample.nextpolish.hapog.polished.h2.fasta
```