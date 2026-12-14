# Workflow and reproducibility notes

## What is documented

The software/database inventory in `Supplementary_Materials/tables/supplementary_table_1_software_databases.csv` lists the tools, versions, database snapshots where reported, and stated roles. It includes read quality control, assembly, annotation, pangenome analysis, phylogenetic inference, ANI, AMR/virulence screening, serotyping/MLST, recombination analysis, mobile-element/plasmid analysis, read-mapping checks, and statistical/visualisation tools.

## What is not yet supplied

The supplementary archive did not contain:
- executable shell, Python, or R scripts;
- workflow-manager files (for example, Snakemake/Nextflow);
- exact command lines and parameter files;
- Conda/environment lock files or container definitions;
- raw FASTQ reads or assembled genome FASTA files.

These files must be added from the actual analysis workspace if they exist. Do not recreate command lines from memory or infer parameters from software names alone.

## Recommended additions when available

1. Original scripts used for each analysis objective.
2. A workflow diagram or ordered pipeline document based on the executed commands.
3. Environment specifications (for example, `environment.yml`, `requirements.txt`, or container recipes).
4. Input/output manifests with checksums and accession identifiers.
5. A data-availability statement linking public sequence accessions.
6. Exact command-line parameters and database release dates.

Only add files that correspond to the analyses actually performed.
