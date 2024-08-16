# Overview
This step is only intended for the binned ONT reads. After read binning by SortGrass, two sets of ONT reads are obtained, namely, h1.fastq and h2.fastq. Each set of reads needs to be assembled independently, and then the resulting assemblies need to be polished. I recommend NextDenovo to assemble the reads. For polishing, I developed PolishGrass, which does long-read polishing for each resulting assembly for two rounds using NextPolish. Then PolishGrass concatenates the two assemblies to do short-read polishing for another two rounds using Hapo-G.

# Install


# Run