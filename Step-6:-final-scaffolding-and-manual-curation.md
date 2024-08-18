# Overview
Step 6 includes two parts: 1) scaffolding, 2) manual curation. To scaffold each haplotype assembly (haplome) from the last step (for binned ONT reads, the last step is step 5, and for HiFi reads, the last step is step 4). I developed ScaffoldGrass snakemake pipeline, which first conducts Hi-C scaffolding using YaHS for each haplome, then anchor the resulting scaffolds to chromosomes using RagTag2 with the unphased haploid assembly as the backbone. Once pseudo-chromosomes constructed, the two haplomes are concatenated to a diploid assembly to build a diploid Hi-C contact map for manual curation. The advantage of this diploid Hi-C contact map is that phase switches between haplomes could be observed and corrected. Meanwhile, haplotype-specific variations (inversions) could also be observed. However, if the sequence divergence is not high enough between haplotypes, then a Hi-C contact map should be built for each haplome, and manual curation should be done separately.  

ScaffoldGrass first applies Hi-C scaffolding and then applies reference-assisted scaffolding instead of just applying reference-assisted scaffolding because I would like to link more small segments first and then ensure that they could be better mapped to the reference. However, if your contig/unitig assembly is already quite contiguous, let's say, contig/unitig n90 > 1 Mb, probably, you could just do reference-assisted scaffolding. The more scaffolding you do, the more error you might introduce to the resulting scaffolds!!! We should always do manual check with a Hi-C contact map in the end. 

# Install
* ScaffoldGrass requries following dependencies:

Hi-C mapping: BWA MEM

Hi-C alignment deduplicate and sort: SAMTools, samblaster

Hi-C scaffolding: YaHs

Fasta file manipulation: SeqKit

Reference-assisted scaffolding: RagTag

Other: snakeMake

You can make a new conda environment to manually install all the dependencies, you could also build an identical environment as mine with the dependency list file stored here, https://github.com/Yutang-ETH/PhaseGrass/tree/main/ScaffoldGrass. Please do the following command:

```
# Create a new environment with the dependencies
conda create --name ScaffoldGrass --file ScaffoldGrass_spec_file.txt
```

* JuiceGrass requries BWA, SAMTools and SeqKit, simply you could run JuiceGrass within the ScaffoldGrass environment as these dependencies are installed there. In addition, you also need to specify the path to the juicer.sh and 3d-DNA scripts. These files can be found in the PhaseGrass/juicer folder in PhaseGrass repo, if you have cloned the repo to your local folder. 

# Run
* To run ScaffoldGrass, please so the following:

    ```
    # clone the PhaseGrass repo to a local folder
    git clone https://github.com/Yutang-ETH/PhaseGrass.git

    # now make a new folder for DipGrass and some folders inside to store input files
    mkdir scaffold_grass && cd scaffold_grass && mkdir asm hap hic

    # copy the unphased haploid assembly (or the reference) to the asm folder

    # copy haplotype assemblies to the hap folder
    # for ONT reads, copy the assemblies from path/PolishGrass/final_hap/*.h?.fasta to hap/, name them as sample_h1.fasta or sample_h2.fasta
    # for HiFi reads, copy the assemblies from path/SortGrass/hap/*_h?.fasta to hap/, name them as sample_h1.fasta or sample_h2.fasta
    # the sample name should be consistent to the sample name specified in the ScaffoldGrass snakemake file

    # copy pair-end Hi-C data to the hic folder
    # The Hi-C data file should be named exactly as Hic_reads_R1.fastq.gz and Hic_reads_R2.fastq.gz

    # from the ScaffoldGrass folder in the PhaseGrass repo, copy the snakemake file ScaffoldGrass and to scaffold_grass folder

    # open the ScaffoldGrass file with a text editor, edit the parameters in the file according to the comments, save the file

    # run the ScaffoldGrass snakemake pipeline
    snakemake -c {number of threads} -p -s ScaffoldGrass
    
    # the final chromosome-level haplotype assemblies can be found here, scaffold_grass/ragtag_h?/ragtag.scaffold.renamed.fasta
    # a diploid assembly which is the concatenation of the two chromosome-level haplomes can be found here, scaffold_grass/dip/sample_dip.fasta 
    ```

* To build the diploid Hi-C contact map with JuiceGrass, please follow the below steps:

    ```    
    # clone the PhaseGrass repo to a local folder
    git clone https://github.com/Yutang-ETH/PhaseGrass.git

    # now make a new folder for mapping Hi-C data, and make three folders in this new folder
    mkdir juice_dip && cd juice_dip && mkdir fastq reference restriction_sites

    # copy pair-end Hi-C data to the fastq folder, and copy assembly to the reference folder
    # The Hi-C data file should be named exactly as Hic_reads_R1.fastq.gz and Hic_reads_R2.fastq.gz

    # from the JuiceGrass folder in the PhaseGrass repo, copy the snakemake file JuiceGrass_dip to juice_dip folder

    # open the JuiceGrass_dip file with a text editor, edit the parameters in the file according to the comments, save the file

    # run the snakemake pipeline
    snakemake -c {number of threads} -p -s JuiceGrass_dip
    ```

The output is the *.hic and *.assembly file in the juice_dip folder. Load these two files to JuiceBox 1.11.08 for manual curation

After manual curation, copy the edited *.assembly file to juice_dip. From the JuiceGrass folder in the PhaseGrass repo, copy the snakemake file post_JBT_dip to juice_dip. Open this snakemake file and edit the parameters, then save, close and run.

    snakemake -c {number of threads} -p -s post_JBT_dip
    
You will see the final assemblies, h1.FINAL.fasta and h2.FINAL.fasta in the juice_dip folder. 