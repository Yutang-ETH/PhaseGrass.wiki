# Overview
DipGrass is the step which does reference-based phasing in PhaseGrass workflow. DipGrass takes the chromosome-level unphased haploid assembly generated in step2 together with long reads, Hi-C reads and short reads to complete phasing SNPs through chromosomes. The output is a VCF file with phased SNPs. 

# Install
Many dependencies are used in DipGrass:

Short-read mapping: BWA MEM, SAMTools

SNP calling: freebayes-parallel, BCFTools

Long-read mapping: Winnowmap2, SAMTools

Hi-C read mapping: BWA MEM, SAMTools, PICARD

Hi-C long-range phasing: HapCUT2

Haplotype phasing: WhatsHap

Fasta file manipulation: SeqKit

VCF file manipulation: BCFTools

Others: Python3

The worst case is that you install all the dependencies manually using conda. Or you could build an identical conda environment as mine using the conda environment dependency list file stored here, https://github.com/Yutang-ETH/PhaseGrass/tree/main/DipGrass. Please do the below command:


    # Create a new environment with the dependencies
    conda create --name DipGrass --file DipGrass_spec_file.txt


# Run
To run DipGrass, please do the following:
   
    # clone the PhaseGrass repo to a local folder
    git clone https://github.com/Yutang-ETH/PhaseGrass.git

    # now make a new folder for DipGrass and some folders inside to store input files
    mkdir dip_grass && cd dip_grass && mkdir asm wgs_long wgs_short hic

    # copy assembly to the asm folder

    # copy WGS long reads to the wgs_long folder

    # copy WGS short reads to the wgs_short folder

    # copy pair-end Hi-C data to the hic folder

    # The Hi-C data file should be named exactly as Hic_reads_R1.fastq.gz and Hic_reads_R2.fastq.gz

    # from the DipGrass folder in the PhaseGrass repo, copy the snakemake file DipGrass and the python script Find_unmapped_read.py to dip_grass folder

    # open the DipGrass file with a text editor, edit the parameters in the file according to the comments, save the file

    # run the DipGrass snakemake pipeline
    snakemake -c {number of threads} -p -s DipGrass
    
    # the final VCF with phased SNPs could be found in the whatshap_phase folder in your working directory dip_grass, with the name whatshap_long_read_hic_phased.vcf.gz