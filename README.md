# Lung tissue microbiome: analysis code

Code and processed data for the analyses in the manuscript. Each folder is self-contained, with its own README, conda `environment.yml` and notebook(s), and all paths are relative to the folder. Claude Code was used to annotate the code and notebooks, and the annotations are included in the notebooks as comments.

| Analysis | Folder | Run order |
|---|---|---|
| Tissue nMGS: taxon filtering, ERCC-based mass, contamination correction | [`microbial-analysis/`](microbial-analysis/) | 1 |
| Tissue nMGS: sequencing and control QC (supplementary) | [`microbial-analysis/`](microbial-analysis/) (`*_qc-figures.ipynb`) | 2 |
| Demographics table | [`nmgs-figures/`](nmgs-figures/) | 2 |
| Microbial mass by diagnosis | [`nmgs-figures/`](nmgs-figures/) | 2 |
| Dominant bacterial genus by diagnosis | [`nmgs-figures/`](nmgs-figures/) | 2 |
| Species heatmap by diagnosis | [`nmgs-figures/`](nmgs-figures/) | 2 |
| *P. aeruginosa* isolate genome assembly (PacBio HiFi) | [`2123-WGSofIsolates/`](2123-WGSofIsolates/) | independent |
| Isolate genome comparison (ANI, MUMmer, Mauve) | [`1125-AlignWGS/`](1125-AlignWGS/) | after assembly |
| Mapping tissue nMGS reads to isolate genomes | [`nmgs-alignment/`](nmgs-alignment/) | after assembly |

## Data availability

Pseudomonas genomes are available at NCBI BioProject [PRJNA1539927](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1539927). All sample metadata in this repository are de-identified:
- Subjects and samples carry study codes only.
- Collection dates are given only as whole years before 2024-04-22 (rounded down).
- Per-patient age and gender are not in the public repository; `nmgs-figures/2026-11-23_demographics-table.ipynb` needs them and therefore cannot be re-run from this repository (its output, `nmgs-figures/results/demographics_table.csv`, is included). The full metadata are available from the authors on reasonable request, subject to IRB approval.
