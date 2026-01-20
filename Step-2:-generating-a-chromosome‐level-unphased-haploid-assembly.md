# Overview
The second step of PhaseGrass is to generate a chromosome-level unphased haploid assembly for the next step, reference-based phasing.
* First, redundant haplotigs should be removed from the primary contig assembly generated with either ONT or PacBio HiFi data from step 1. To do this, we use PurgeGrass.

* After haplotig purging, the deduplicated assembly needs to be scaffolded to chromosome-level. We use Tritex pipeline to scaffold contigs to chromosomes because we found Tritex worked well for large chromosomes in our grasses. We have tried SALSA2 and AllHiC, but they did not return good results for our grasses (no offense here). For smaller chromosomes or based on your own experience, you can use any scaffolding pipelines you found helpful. You could also try our [ScaffoldGrass](https://github.com/Yutang-ETH/PhaseGrass/wiki/Step-6:-final-scaffolding-and-manual-curation) pipeline if you have a chromosome-level reference genome. The goal here is just to generate a chromosome-level assembly. 

* Finally, after scaffolding, manual curation based on the Hi-C contact map is necessary to make sure the pseudo-chromosomes are structurally correct. We use JuiceGrass to align Hi-C and build Hi-C contact map.

# Install
* PurgeGrass is a bash wrapper taking all-by-all alignment from Purge Haplotigs, micro-synteny between contigs built by MCScanX and BUSCO genes from BUSCO to generate a deduplicated haploid primary assembly. The wrapper requires several dependencies, including GMAP, gffread, python3, biopython, Diamond, MCScanX, GNU parallel, seqtk, NUCMER and R. You could install each dependency manually, or you could build an identical conda environment with all the dependencies using PurgeGrass_spec_file.txt stored here, https://github.com/Yutang-ETH/PhaseGrass/tree/main/PurgeGrass. Please try the following command:

    ```
    # Create a new environment with the dependencies
    conda create --name PurgeGrass --file PurgeGrass_spec_file.txt
    ```

The PurgeGrass_spec_file.txt does not install MCScanX. To install MCScanX you need to follow the instruction described here, https://github.com/wyp1125/MCScanX

* Tritex is also a pipeline involving many dependencies, please see here, https://tritexassembly.bitbucket.io/. You might be able to create an identical conda environment as mine with the tritex_spec_file.txt provided here, https://github.com/Yutang-ETH/Kyuss-v2.0/tree/main/tritex. However, you still need to manually install Novosort. An alternative to Novosort is SAMTools, please see here, https://bitbucket.org/tritexassembly/tritexassembly.bitbucket.io/src/master/shell/

* JuiceGrass runs juicer pipeline, so BWA aligner and SAMTools need to be installed. You can create a new conda environment and install BWA and SAMTools using conda. In addition, you also need to specify the path to the juicer.sh and 3d-DNA scripts. These files can be found in the PhaseGrass/juicer folder in PhaseGrass repo, if you have cloned the repo to your local folder.

# Run
* To run PurgeGrass, please try following steps:

    First run purge haplotigs, please see here an example, https://github.com/Yutang-ETH/PhaseGrass/blob/main/PurgeGrass/PURGEHAP.sh

    For more instructions on purge haplotigs, please see, https://bitbucket.org/mroachawri/purge_haplotigs/src/master/

    Second, run BUSCO, please see here an example, https://github.com/Yutang-ETH/PhaseGrass/blob/main/PurgeGrass/BUSCO.sh

    Third, run PurgeGrass with the results from purge haplotigs and BUSCO

    ```
    # clone the PhaseGrass repo to a local folder
    git clone https://github.com/Yutang-ETH/PhaseGrass.git

    # make a new folder, for example purge_grass
    mkdir purge_grass && cd purge_grass

    # copy the PurgeGrass wrapper to purge_grass
    cp path/PhaseGrass/PurgeGrass/PurgeGrass.sh ./

    # now run PurgeGrass.sh
    ./PurgeGrass.sh -a path/asm.fasta -b path/busco.table -f path/asm.fasta.fai -g path/transcript.fasta -m path/MCScanX -p path/curated.contig_associations.log -s path/PhaseGrass/PurgeGrass/scripts -t 24

    # for more details of PurgeGrass.sh, please see the help page, ./PurgeGrass.sh -h
    options:
   [ -a | --assembly          required, path to the fasta assembly you want to purge ]
   [ -b | --busco             required, path to the busco table ]
   [ -f | --fai               required, path to the fai index of the assembly ]
   [ -g | --gene              required, path to a fasta transcript/cds input, the genes used to construct micro-synteny ]
   [ -m | --mcscanx           required, path to mcscanx program ] 
   [ -p | --PurgeHaplotig]    required, path to the Purge Haplotig curated.contig_associations.log ]
   [ -s | --scripts           required, path to the folder with scripts of the PurgeGrass pipeline ]
   [ -t | --thread            optional, number of threads, default 4, for each multi-thread step in the PurgeGrass pipeline ]
   [ -h | --help              show usage and exit ]
    ```
   
The final output of PurgeGrass.sh is final_primary_with_trim.fa, which is deduplicated haploid primary assembly.

* To run Tritex pipeline, please see the code here, https://github.com/Yutang-ETH/Kyuss-v2.0/tree/main/tritex. For more details, please see Tritex's tutorial, https://tritexassembly.bitbucket.io/    

* It is definitely OK to try other scaffolding pipelines, such as HapHic, https://github.com/zengxiaofei/HapHiC, and yahs, https://github.com/c-zhou/yahs    

* To build the Hi-C contact map with JuiceGrass, please follow the below steps:

    ```    
    # clone the PhaseGrass repo to a local folder
    git clone https://github.com/Yutang-ETH/PhaseGrass.git

    # now make a new folder for mapping Hi-C data, and make three folders in this new folder
    mkdir juice_unphased && cd juice_unphased && mkdir fastq reference restriction_sites

    # copy pair-end Hi-C data to the fastq folder, and copy assembly to the reference folder

    # The Hi-C data file should be named exactly as Hic_reads_R1.fastq.gz and Hic_reads_R2.fastq.gz

    # from the JuiceGrass folder in the PhaseGrass repo, copy the snakemake file JuiceGrass_hap to juice_unphased folder

    # open the JuiceGrass_hap file with a text editor, edit the parameters in the file according to the comments, save the file

    # run the snakemake pipeline
    snakemake -c {number of threads} -p -s JuiceGrass_hap
    ```

The output is the *.hic and *.assembly file in the juice_unphased folder. Load these two files to JuiceBox 1.11.08 for manual curation

After manual curation, copy the edited *.assembly file to juice_unphased. From the JuiceGrass folder in the PhaseGrass repo, copy the snakemake file post_JBT_hap to juice_unphased. Open this snakemake file and edit the parameters, then save, close and run.

    snakemake -c {number of threads} -p -s post_JBT_hap
    
You will see the final assembly in the juice_unphased folder, with the name you specified in the post_JBT_hap file