# Thesis supplementary files — numbered arrangement guide

Prepared for `Andam_Kofi_P__aeruginosa_revised_HA (1).docx`.

This ZIP contains six supplementary tables, two supplementary figures in PNG/SVG formats, nine supporting datafiles, and a broad-panel tree included separately for reference only. Existing file contents and filenames are preserved. Table S1 is newly exported from the latest thesis appendix; it is not a reanalysis.

The table, figure and datafile numbering sequences are independent. Only Datafile S8 already had an explicit supplementary number; the other datafile assignments below are proposals and have not been inserted into their filenames or the thesis.

## 1. Supplementary tables

| Number | Content | File in `tables/` |
|---|---|---|
| S1 | Software, versions and databases; exported from the latest thesis appendix | `supplementary_table_1_software_databases.csv` |
| S2 | Public comparator and reference-genome metadata | `supplementary_table_2_comparator_genomes.csv` |
| S3 | All 43 differential virulence/biofilm validation calls | `supplementary_table_3_vf_biofilm_tblastn_validation.csv` |
| S4 | Original patient/isolate metadata, identification and reported AST records | `supplementary_table_4_ast_patient_metadata.csv` |
| S5 | DNA extraction and NanoDrop quality-control records | `supplementary_table_5_dna_extraction_qc.csv` |
| S6 | KMA/ResFinder read-level template records, including subthreshold matches | `supplementary_table_6_kma_readlevel_resfinder.csv` |

**Sensitive material:** Table S4 is the original thesis clinical/patient table. It is not the minimal-metadata table created for the separate journal manuscript. Review de-identification, consent and release permissions before public sharing. Inclusion here does not validate the recorded clinical interpretations.

## 2. Supplementary figures

Both PNG and editable SVG versions are included.

| Existing number | Content | Filename stem in `figures/` |
|---|---|---|
| S1 | ST179 recombination-filtered core-genome phylogeny | `figure_S1_filtered_phylogeny_ST179` |
| S2 | ST1816 recombination-filtered core-genome phylogeny; exploratory | `figure_S2_filtered_phylogeny_ST1816` |

### Reference-only broad-panel tree

`figures/reference_only/figure_4_10_core_phylogeny.png` and `.svg` are included to help resolve the numbering discrepancy. They retain their main-text Figure 4.10 filename and are **not assigned a new supplementary number**.

The thesis cites Supplementary Figures S3–S5 for broad/ST179/ST1816 filtered trees, but the existing supplementary files use S1–S2 for the two lineage-specific trees. The existing file package identifies the broad tree as filtered, while the latest thesis caption describes Figure 4.10 as unfiltered. Resolve that caption/provenance discrepancy before deciding whether to cite the broad tree as a main figure or an additional supplementary figure. Do not relabel these files silently.

## 3. Supporting datafiles

| Arrangement number | Status | Content | File in `datafiles/` |
|---|---|---|---|
| S1 | Proposed | AMR gene/allele detection matrix, 46 genomes | `datafile_amr_gene_matrix_46.csv` |
| S2 | Proposed | Virulence-factor detection matrix, 46 genomes | `datafile_vf_gene_matrix_46.csv` |
| S3 | Proposed | Biofilm-associated gene detection matrix, 46 genomes | `datafile_biofilm_gene_matrix_46.csv` |
| S4 | Proposed | Pairwise ANI matrix, 46 genomes | `datafile_ani_matrix_46.csv` |
| S5 | Proposed | LF01–LF04 strict SNP list: 52 substitutions | `datafile_lf01_lf04_snps_52.csv` |
| S6 | Proposed | LF01–LF04 differential recombinant-block details | `datafile_lf01_lf04_recombination_blocks.csv` |
| S7 | Proposed | Read-depth verification of candidate indels | `datafile_lf01_lf04_indel_read_depth_verification.csv` |
| S8 | Existing | Complete lineage-associated cluster list: 250 clusters | `datafile_S8_lineage_defining_genes.csv` |
| S9 | Proposed | Recombination-run reconciliation | `datafile_recombination_run_reconciliation.csv` |

Binary gene-matrix values are threshold-dependent detections, not measured expression, function or clinical susceptibility. Read-verification records describe rejected candidate indels, not confirmed deletions. Recombinant-block tables can contain repeated broad/ST179 runs and TOTAL rows; do not sum these as independent blocks.

## 4. Thesis citation corrections still needed

1. Use Supplementary Table S2 for comparator metadata, and S3 for the full virulence/biofilm validation evidence. Table 2 is currently cited for both topics.
2. Replace the unresolved AST/patient-metadata table placeholder with Supplementary Table S4.
3. Correct the validation note from BLASTp to tBLASTN where it refers to the virulence/biofilm reassessment.
4. Add explicit Table S5/S6 references to the corresponding DNA-QC and read-level screening descriptions.
5. Resolve the figure discrepancy described above instead of assuming S3–S5 and S1–S2 refer to interchangeable numbering schemes.
6. If the proposed datafile scheme is adopted, cite indel verification as Supplementary Datafile S7 and preserve lineage clusters as Supplementary Datafile S8.

The archive is an arrangement package, not a new scientific validation or a public-release clearance. No thesis, source table or existing figure was modified. The earlier journal-manuscript package is separate.
