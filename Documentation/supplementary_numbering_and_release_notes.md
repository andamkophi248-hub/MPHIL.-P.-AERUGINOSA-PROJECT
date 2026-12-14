# Thesis supplementary files — numbering and release notes

This guide describes the supplementary items linked from the revised MPhil thesis and their locations in this repository. Table, figure and datafile numbering are independent sequences.

## 1. Supplementary tables

| Number | Content | Public location / status |
|---|---|---|
| S1 | Software, versions and databases | `Supplementary_Materials/tables/supplementary_table_1_software_databases.csv` |
| S2 | Public comparator and reference-genome metadata | `Supplementary_Materials/tables/supplementary_table_2_comparator_genomes.csv` |
| S3 | Virulence/biofilm sequence-level validation calls | `Supplementary_Materials/tables/supplementary_table_3_vf_biofilm_tblastn_validation.csv` |
| S4 | De-identified isolate-level clinical and laboratory metadata | Thesis appendix only; not in this public repository |
| S5 | DNA extraction and NanoDrop quality-control records | `Supplementary_Materials/tables/supplementary_table_5_dna_extraction_qc.csv` |
| S6 | KMA/ResFinder read-level template screening records, including subthreshold matches | `Supplementary_Materials/tables/supplementary_table_6_kma_readlevel_resfinder.csv` |
| S7 | Pangenome clustering-threshold sensitivity analysis | Embedded in the thesis appendix; not a separate public CSV |

**Privacy and release restriction:** The original Table S4 contains patient-linked clinical and laboratory information. It is intentionally excluded from the public repository. The thesis examination copy uses a reduced, de-identified summary, but the small sample and isolate-level linkage may still permit re-identification. Do not publish or redistribute the thesis appendix table outside approved channels without confirmation from the study ethics/data-governance authority and the applicable consent terms.

The public DNA-QC table has had extraction/sample identifiers removed. Its values and outcomes are otherwise retained.

## 2. Supplementary figures

Both PNG and editable SVG versions are included.

| Number | Content | Location |
|---|---|---|
| Figure S1 | ST179 recombination-filtered core-genome phylogeny | `Supplementary_Materials/figures/figure_S1_filtered_phylogeny_ST179.png` and `.svg` |
| Figure S2 | ST1816 recombination-filtered core-genome phylogeny (exploratory) | `Supplementary_Materials/figures/figure_S2_filtered_phylogeny_ST1816.png` and `.svg` |

### Broad-panel Figure 4.10 — provenance remains to be confirmed

The thesis main-text Figure 4.10 caption and the supplementary package documentation disagree about whether the broad-panel core-genome tree is filtered or unfiltered. The broad-panel tree is therefore not assigned a supplementary number and is not included in the public release pending confirmation of the generating alignment and IQ-TREE input. The thesis caption has not been silently changed.

## 3. Supplementary datafiles

| Number | Content | Public location |
|---|---|---|
| S1 | AMR gene/allele detection matrix (46 genomes) | `Supplementary_Materials/datafiles/datafile_amr_gene_matrix_46.csv` |
| S2 | Virulence-factor detection matrix (46 genomes) | `Supplementary_Materials/datafiles/datafile_vf_gene_matrix_46.csv` |
| S3 | Biofilm-associated gene detection matrix (46 genomes) | `Supplementary_Materials/datafiles/datafile_biofilm_gene_matrix_46.csv` |
| S4 | Pairwise ANI matrix (46 genomes) | `Supplementary_Materials/datafiles/datafile_ani_matrix_46.csv` |
| S5 | LF01–LF04 strict SNP list (52 substitutions) | `Supplementary_Materials/datafiles/datafile_lf01_lf04_snps_52.csv` |
| S6 | LF01–LF04 differential recombinant-block details | `Supplementary_Materials/datafiles/datafile_lf01_lf04_recombination_blocks.csv` |
| S7 | Read-depth verification of candidate indels | `Supplementary_Materials/datafiles/datafile_lf01_lf04_indel_read_depth_verification.csv` |
| S8 | Complete list of operational lineage-associated clusters (250 clusters) | `Supplementary_Materials/datafiles/datafile_S8_lineage_defining_genes.csv` |
| S9 | Reconciliation of broad and lineage-restricted recombination runs | `Supplementary_Materials/datafiles/datafile_recombination_run_reconciliation.csv` |

Binary gene-matrix values are threshold-dependent detections, not measured expression, biological function or clinical susceptibility. Read-verification records describe candidate indels rejected after read-based assessment; they are not confirmed deletions. Recombination outputs can repeat broad/ST179 runs and include TOTAL rows; do not sum these as independent blocks.

## 4. Interpretation and reproducibility limits

- The public repository contains selected supplementary materials and analysis outputs, not a complete reproducibility package.
- Raw FASTQ reads, assembled genome FASTA files, executable analysis scripts and complete software parameter files were not present in the supplied release archive. Their absence must not be filled by inferred or reconstructed parameters.
- The ST1816 filtered tree is exploratory because its lineage panel contains six genomes.
- Comparator metadata and supplementary table numbering are distinct from the thesis's embedded panel-composition table.
- Patient-level metadata remains outside the public release pending review of ethics, consent and data-sharing permissions.

