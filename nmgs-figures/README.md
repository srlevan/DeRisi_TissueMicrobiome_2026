# Tissue nMGS figures and demographics table

These four notebooks reproduce the demographics table and the tissue metagenomics figures. They read the de-identified sample metadata and the outputs of `../microbial-analysis/`, so run `../microbial-analysis/2026-11-23_microbial-mass-analysis.ipynb` first.

| Notebook | Output |
|---|---|
| `2026-11-23_demographics-table.ipynb` | Cohort table by diagnosis: n, age, gender, years since collection, biopsy site. Kruskal–Wallis (continuous) or chi-square (categorical) test per variable. Needs the full (non-public) metadata to re-run; `results/demographics_table.csv` is included. |
| `2026-11-23_fig-microbial-mass-by-diagnosis.ipynb` | Total corrected microbial mass per sample by diagnosis. Kruskal–Wallis, then pairwise Mann–Whitney U with Benjamini–Hochberg correction; significant pairs are bracketed. |
| `2026-11-23_fig-dominant-genus-by-diagnosis.ipynb` | Stacked bars of each sample's dominant bacterial genus (counts and % of group). |
| `2026-11-23_fig-species-heatmap-by-diagnosis.ipynb` | Corrected mass of every bacterium, virus and fungus in every sample, by diagnosis. |

## Cohort

All four notebooks use the same roster: every patient sample with a diagnosis, minus samples with an `exclude_reason`. That gives n = 85, one sample per subject (Healthy 15, IPF 20, COPD 30, CF 20). The one excluded sample is a second extraction of a subject who was already sequenced. Five samples have < 20 M reads; they are flagged `low_reads` in the metadata and kept.

## Shared definitions

- **Microbial mass**: ERCC-calibrated, contamination-corrected mass in pg (see `../microbial-analysis/README.md`).
- **Limit of detection (LOD)**: 0.02 pg. The heatmap drops species that never reach it, and the dominant-genus figure ignores genera below it. The total-mass figure sums all corrected mass without an LOD.
- **Log axes**: on the mass plot, 0.01 pg is added before log scaling so samples with no detected microbes are shown at the bottom of the axis. The statistical tests are rank-based and use the raw values.
- **Years since collection**: measured to the fixed clinical cutoff 2024-04-22 and published as whole years (rounded down). Missing for 5 healthy donors (not recorded) and 1 IPF sample, whose recorded date fell after the cutoff and is treated as an entry error.

## Running

```bash
conda env create -f environment.yml      # same environment as ../microbial-analysis
conda activate lung-nmgs-microbial
for nb in 2026-11-23_*.ipynb; do jupyter nbconvert --to notebook --execute --inplace "$nb"; done
```

Run from this directory, because paths are relative to it. Outputs go to `results/`:

| File | Contents |
|---|---|
| `demographics_table.csv` | Demographics table with p-values |
| `microbialmass_by_diagnosis.pdf`, `_data.csv`, `_stats.csv` | Figure, plotted values, all six pairwise tests |
| `dominant_genus_by_diagnosis_counts.pdf`, `_percent.pdf` | Figure, as counts and as percent |
| `dominant_genus_by_diagnosis_persample.csv`, `_summary.csv` | Dominant genus per sample; counts and % per diagnosis |
| `species_heatmap_by_diagnosis.pdf`, `_data.csv` | Figure and long-format matrix (true zeros) |
