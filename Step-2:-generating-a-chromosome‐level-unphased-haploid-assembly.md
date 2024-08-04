# Overview
The second step of PhaseGrass is to generate a chromosome-level unphased haploid assembly for the next step, reference-based phasing.
* First, redundant haplotigs should be removed from the primary contig assembly generated with either ONT or PacBio HiFi data from step 1
* After haplotig purging, the deduplicated assembly needs to be scaffolded to chromosome-level
* Finally, after scaffolding, manual curation based on the Hi-C contact map is necessary to make sure the pseudo-chromosomes are structurally correct

# Install

# Run