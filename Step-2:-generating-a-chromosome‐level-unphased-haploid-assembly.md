# Overview
The second step of PhaseGrass is to generate a chromosome-level unphased haploid assembly for the next step, reference-based phasing.
* First, redundant haplotigs should be removed from the primary contig assembly generated with either ONT or PacBio HiFi data from step 1. To do this, we use PurgeGrass.
* After haplotig purging, the deduplicated assembly needs to be scaffolded to chromosome-level. We use Tritex pipeline to scaffold contigs to chromosomes.
* Finally, after scaffolding, manual curation based on the Hi-C contact map is necessary to make sure the pseudo-chromosomes are structurally correct. We use JuiceGrass to align Hi-C and build Hi-C contact map.

# Install
* PurgeGrass is a bash wrapper taking all-by-all alignment from Purge Haplotigs, micro-synteny between contigs built by MCScanX and BUSCO genes from BUSCO to generate a deduplicated haploid primary assembly. The wrapper requires several dependencies, including 

# Run