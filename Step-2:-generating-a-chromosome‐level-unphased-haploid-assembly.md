# Overview
The second step of PhaseGrass is to generate a chromosome-level unphased haploid assembly for the next step, reference-based phasing.
* First, redundant haplotigs should be removed from the primary contig assembly generated with either ONT or PacBio HiFi data from step 1. To do this, we use PurgeGrass.

* After haplotig purging, the deduplicated assembly needs to be scaffolded to chromosome-level. We use Tritex pipeline to scaffold contigs to chromosomes.

* Finally, after scaffolding, manual curation based on the Hi-C contact map is necessary to make sure the pseudo-chromosomes are structurally correct. We use JuiceGrass to align Hi-C and build Hi-C contact map.

# Install
* PurgeGrass is a bash wrapper taking all-by-all alignment from Purge Haplotigs, micro-synteny between contigs built by MCScanX and BUSCO genes from BUSCO to generate a deduplicated haploid primary assembly. The wrapper requires several dependencies, including GMAP, gffread, python3, biopython, Diamond, MCScanX, GNU parallel, seqtk, NUCMER and R. You could install each dependency manually, or you could build an identical conda environment with all the dependencies using PurgeGrass_spec_file.txt stored here, https://github.com/Yutang-ETH/PhaseGrass/tree/main/PurgeGrass. Please try one of the two following commands:

    `# Create a new environment with the dependencies`

    `conda create --name PurgeGrass --file spec-file.txt`

    `# Install dependencies in an existing environment if you already created the environment`

    `conda install --name PurgeGrass --file spec-file.txt`

# Run