# Aligning tissue nMGS reads to patient-matched *P. aeruginosa* genomes

Code and inputs for the nMGS-to-WGS alignment and the genome coverage figure.
Each tissue metagenomic (nMGS) sample is aligned with bowtie2 to the
whole-genome assembly of the *P. aeruginosa* isolate cultured from the same
patient (isolates 2122, 2123 and 2126). Reference genomes are deposited under NCBI
BioProject [PRJNA1539927](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1539927).

## Contents
| Path | Description |
|---|---|
| `2026-11-05_align-nmgs-to-wgs.ipynb` | Full pipeline: index → align → summary → coverage figure |
| `environment.yml` | Conda environment with the exact tool versions used |
| `references/PsA_{isolate}.fasta` | Assembled isolate genomes |
| `data/{isolate}_nonhost.fasta` | nMGS host-filtered reads from CZ ID (CZ ID contigs and unidentified reads are not distributed; raw reads are in SRA) |
| `coverage/coverage_{isolate}.csv.gz` | Per-position coverage exported from Geneious Prime |
| `results/alignment_summary.csv`, `results/figures/` | Outputs (BAMs and indexes are regenerated, not tracked) |

## Running
```bash
conda env create -f environment.yml
conda activate nmgs-wgs-align
jupyter lab   # open the notebook and Run All
```
Alignment of all three read sets takes a few minutes on 12 threads.
The coverage CSVs come from a manual Geneious step that is described in the notebook.
