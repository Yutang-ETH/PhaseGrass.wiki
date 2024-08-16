# Overview
This step is only intended for the binned ONT reads. After read binning by SortGrass, two sets of ONT reads are obtained, namely, h1.fastq and h2.fastq. Each set of reads needs to be assembled independently, and then the resulting assemblies need to be polished. I recommend NextDenovo to assemble the reads. For polishing, I developed PolishGrass, which does long-read polishing for each resulting assembly for two rounds using NextPolish. Then PolishGrass concatenates the two assemblies to do short-read polishing for another two rounds using Hapo-G.

# Install
For installing NextDenovo, please see [step 1](https://github.com/Yutang-ETH/PhaseGrass/wiki/Step-1:-generating-a-primary-assembly#install)

For installing NextPolishing and Hapo-G, please try this the conda dependency list file store here, https://github.com/Yutang-ETH/PhaseGrass/tree/main/PolishGrass. Please do the following command to install the dependencies:

`conda create --name PolishGrass --file PolishGrass_spec_file.txt` 

# Run