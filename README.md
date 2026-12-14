# Genomic Characterisation of *Pseudomonas aeruginosa* from Lymphatic Filariasis-Associated Wounds in Ghana

This repository contains supplementary materials, selected analysis outputs, and reproducibility documentation for an MPhil research project on *Pseudomonas aeruginosa* isolates from lymphatic filariasis-associated wounds in Ghana.

## Repository contents

- `Supplementary_Materials/` — supplementary tables, figures, and datafiles.
- `Analysis_Outputs/` — organised copies of selected outputs, grouped by analysis theme.
- `Workflows/`, `Scripts/`, and `Raw_Data/` — workflow documentation and locations reserved for original scripts and raw sequencing inputs when available.
- `Documentation/` — supplementary numbering notes and release limitations.

## Release limitations

This is an organised supplementary-data release, not a complete computational reproduction package. The patient/AST metadata table has been withheld pending confirmation of de-identification, ethics/consent conditions, and public-release permission. The broad-panel tree labelled Figure 4.10 has also been withheld pending reconciliation of its caption and provenance/filtering status. Executable scripts, raw FASTQ reads, and assembled genome files were not present in the supplied archive.

## Interpretation and provenance notes

Binary gene-matrix values are threshold-dependent detections, not evidence of gene expression, demonstrated function, or clinical antimicrobial susceptibility. The indel read-depth verification file records candidate indels that were rejected; it does not establish confirmed deletions. Recombination outputs may repeat broad/ST179 runs and `TOTAL` rows; these must not be summed as independent blocks. The ST1816 phylogeny is exploratory. Supplementary table, figure, and datafile numbering are separate sequences; consult `Documentation/supplementary_numbering_and_release_notes.md`.

The supplied software/database inventory does not replace exact command lines, configurations, environment specifications, or scripts. Raw reads and assembled genomes should be deposited in an appropriate public nucleotide archive where permitted, with accession numbers added here after deposit.

Please cite the associated thesis and any future publication using their final approved bibliographic details.