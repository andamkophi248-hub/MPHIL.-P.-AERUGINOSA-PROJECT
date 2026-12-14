# Genomic Characterisation of *Pseudomonas aeruginosa* from Lymphatic Filariasis-Associated Wounds in Ghana

This repository is intended to hold the supplementary materials, selected analysis outputs, and reproducibility documentation associated with an MPhil research project on *Pseudomonas aeruginosa* isolates obtained from lymphatic filariasis-associated wounds in Ghana.

## Repository contents

- `Supplementary_Materials/tables/` — supplementary tables exported from the thesis project.
- `Supplementary_Materials/figures/` — lineage-specific recombination-filtered phylogenies in PNG and SVG formats.
- `Supplementary_Materials/datafiles/` — supporting gene matrices, ANI values, variant records, and lineage-associated gene-cluster data.
- `Analysis_Outputs/` — convenient copies of selected result files grouped by analysis theme. These are copies of the supplementary datafiles, not independently regenerated results.
- `Workflows/` — workflow documentation and reproducibility notes.
- `Scripts/` — reserved for the original analysis scripts. No executable scripts were present in the supplied supplementary archive.
- `Raw_Data/` — reserved for sequence-read data and other raw inputs. No FASTQ files or raw sequencing reads were present in the supplied archive.
- `Documentation/` — supplementary numbering notes and release limitations.

## Current release scope

The package currently includes the files that were available in the supplied supplementary archive. It does **not** claim to be a complete computational reproduction package.

The following items have intentionally not been included in this public-ready package:

1. **Patient/AST metadata table (proposed Supplementary Table S4):** withheld pending confirmation of de-identification, ethics/consent conditions, and permission for public release. Do not upload a patient-level table until this review is complete.
2. **Broad-panel tree currently named Figure 4.10:** withheld pending reconciliation of the thesis caption and the tree's provenance/filtering status. The source archive described a discrepancy between the caption and the packaged tree.
3. **Executable scripts, raw FASTQ reads, and assembled genome files:** these were not present in the supplied archive. Add the original files only when available and after checking data-sharing permissions.

## Important interpretation notes

- Binary gene-matrix values represent threshold-dependent detections. They should not be interpreted as gene expression, demonstrated gene function, or clinical antimicrobial susceptibility.
- The indel read-depth verification file records candidate indels that were rejected; it does not establish confirmed deletions.
- Recombination outputs may contain repeated broad/ST179 runs and `TOTAL` rows. Do not sum these as if they were independent recombination blocks.
- The ST1816 phylogeny is described in the source index as exploratory.
- Supplementary table, supplementary figure, and supporting datafile numbering are separate sequences. See `Documentation/supplementary_numbering_and_release_notes.md`.

## Reproducibility and data availability

The software/database inventory is provided as Supplementary Table S1. It records tool names, versions, database versions/dates where available, and their stated roles. A software inventory is not a substitute for exact command lines, configuration files, environment specifications, or analysis scripts.

Raw reads and assembled genomes should be deposited in an appropriate public nucleotide archive (for example, NCBI SRA/GenBank) where permitted. Add accession numbers and links here once the deposits have been completed. Do not place large raw sequencing files directly in this GitHub repository unless there is a specific reason and the repository/storage limits have been checked.

## Citation

Please cite the associated thesis and any future publication using their final approved bibliographic details. A DOI or permanent archival record can be added here when one is available.

## Status

This is an organised repository starter package based on the supplied supplementary archive. It is not a claim that all underlying data, scripts, clinical metadata, or raw sequencing inputs have been deposited.
