# Genomic Characterisation of *Pseudomonas aeruginosa* from Lymphatic Filariasis-Associated Wounds in Ghana

This repository contains supplementary materials, selected analysis outputs, and reproducibility documentation associated with an MPhil research project on *Pseudomonas aeruginosa* isolates obtained from lymphatic filariasis-associated wounds in Ghana.

## Repository contents

- `Supplementary_Materials/tables/` — public supplementary tables S1–S3, S5 and S6. Table S4 is intentionally not included in the public repository.
- `Supplementary_Materials/figures/` — lineage-specific recombination-filtered phylogenies in PNG and SVG formats (Figures S1 and S2).
- `Supplementary_Materials/datafiles/` — supporting datafiles S1–S9: gene matrices, ANI values, SNPs, recombination records, candidate-indel read-depth verification, and lineage-associated gene clusters.
- `Analysis_Outputs/` — convenient copies of selected result files grouped by analysis theme. These are copies of the supplementary datafiles, not independently regenerated results.
- `Workflows/` — workflow documentation and reproducibility notes.
- `Scripts/` — reserved for original analysis scripts. No executable scripts were present in the supplied supplementary archive.
- `Raw_Data/` — reserved for sequence-read data and other raw inputs. No FASTQ files or raw sequencing reads were present in the supplied archive.
- `Documentation/` — supplementary numbering notes and release limitations.

## Supplementary numbering

The thesis uses independent numbering sequences for supplementary tables, supplementary figures, and supplementary datafiles.

### Supplementary tables
- **Table S1:** Software, versions and databases.
- **Table S2:** Public comparator and reference-genome metadata.
- **Table S3:** Virulence/biofilm sequence-level validation calls.
- **Table S4:** De-identified isolate-level clinical and laboratory metadata. This table is reproduced in a de-identified form in the thesis appendix only and is not part of this public repository.
- **Table S5:** DNA extraction and NanoDrop quality-control records. Sample-linked extraction identifiers have been omitted from the public CSV.
- **Table S6:** KMA/ResFinder read-level template screening records.
- **Table S7:** Pangenome clustering-threshold sensitivity analysis, presented in the thesis appendix.

### Supplementary figures
- **Figure S1:** ST179 recombination-filtered core-genome phylogeny.
- **Figure S2:** ST1816 recombination-filtered core-genome phylogeny (exploratory).

The broad-panel tree associated with main-text Figure 4.10 remains a provenance issue: the thesis caption and the supplied package documentation do not agree on whether the tree is filtered or unfiltered. It has not been silently relabelled or assigned a supplementary figure number.

### Supplementary datafiles
- **Datafile S1:** AMR gene/allele detection matrix (46 genomes).
- **Datafile S2:** Virulence-factor detection matrix (46 genomes).
- **Datafile S3:** Biofilm-associated gene detection matrix (46 genomes).
- **Datafile S4:** Pairwise ANI matrix (46 genomes).
- **Datafile S5:** LF01–LF04 strict SNP list.
- **Datafile S6:** LF01–LF04 differential recombinant-block details.
- **Datafile S7:** Read-depth verification of candidate indels.
- **Datafile S8:** Operational lineage-associated gene clusters.
- **Datafile S9:** Reconciliation of broad and lineage-restricted recombination runs.

## Patient confidentiality and data release

The source patient/AST metadata table is not included in this public repository. A de-identified summary is provided in the thesis appendix for examination, subject to the parent study's ethics approval, consent conditions, institutional policy, and any applicable data-sharing restrictions. The thesis appendix version omits participant/sample identifiers, exact ages, community names, field identifiers, exact wound laterality, and detailed wound descriptors. Because small clinical datasets may remain indirectly identifiable, its presence in a thesis does not itself establish permission for unrestricted public release.

The original archive ZIP was removed from the public repository because it contained the source patient-level metadata table. Do not re-upload that archive or the unredacted Table S4 CSV.

## Important interpretation notes

- Binary gene-matrix values represent threshold-dependent detections. They should not be interpreted as gene expression, demonstrated gene function, or clinical antimicrobial susceptibility.
- The indel read-depth verification file records candidate indels that were rejected; it does not establish confirmed deletions.
- Recombination outputs may contain repeated broad/ST179 runs and `TOTAL` rows. Do not sum these as if they were independent recombination blocks.
- The ST1816 phylogeny is exploratory.
- Supplementary tables, figures, and datafiles have independent numbering sequences.

## Reproducibility and data availability

The software/database inventory is provided as Supplementary Table S1. It records tool names, versions, database versions/dates where available, and their stated roles. A software inventory is not a substitute for exact command lines, configuration files, environment specifications, or analysis scripts.

Raw reads and assembled genomes should be deposited in an appropriate public nucleotide archive (for example, NCBI SRA/GenBank) where permitted. Add accession numbers and links here once deposits have been completed. Do not place large raw sequencing files directly in this GitHub repository unless there is a specific reason and repository/storage limits have been checked.

## Citation

Please cite the associated thesis and any future publication using their final approved bibliographic details. A DOI or permanent archival record can be added here when one is available.

## Status

This is an organised supplementary repository based on the files supplied for thesis preparation. It is not a complete computational reproduction package: executable scripts, raw sequencing reads, assembled genome files, exact command lines, and unrestricted patient-level metadata have not been deposited.
