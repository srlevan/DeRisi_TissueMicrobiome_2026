# Microbial mass in lung tissue nMGS

`2026-11-23_microbial-mass-analysis.ipynb` turns per-sample CZ ID taxon reports from lung tissue RNA metagenomic sequencing (nMGS) into a contamination-corrected mass (pg) for each species in each sample. Its outputs feed every tissue nMGS figure in `../nmgs-figures/`.

- **Hit filtering**: species-level (`tax_level == 1`), non-phage hits that pass category-specific NT alignment thresholds:

  | CZ ID category | NT contigs | NT % identity | NT alignment (bp) | NT rPM | NT reads | NR reads |
  |---|---|---|---|---|---|---|
  | Bacteria, archaea | ≥1 | ≥99 | ≥300 | ≥1 | ≥1 | ≥1 |
  | Viruses | ≥0 | ≥85 | ≥100 | ≥1 | ≥1 | ≥0 |
  | Eukaryota | ≥3 | ≥95 | ≥300 | ≥1 | ≥1 | ≥1 |

- **Kingdom**: hits are kept if their NCBI lineage is Viruses, Bacteria or Fungi (`data/taxid_lineage.csv`, NCBI taxonomy dump of October 2024).
- **Mass**: each library received 25 pg of ERCC RNA. Species mass = 25 pg × species NT reads / ERCC reads.
- **Contamination correction**: for each species found in the 22 negative controls (water and extraction-buffer blanks), the contaminome is mean + 3 SD of its mass across those controls, or the mean if it was seen once. It is subtracted from every sample's mass for that species, with a floor of 0.
- **Per-sample mass**: the sum of corrected species masses. It is 0 for samples with no passing hits.

`2026-11-23_qc-figures.ipynb` makes the supplementary QC plots from the same data:
- total reads by sample group and by diagnosis
- host reads by diagnosis
- mock-community composition for the two positive-control types
- microbial mass by time since collection and by biopsy site

## Expected layout

```
.
├── 2026-11-23_microbial-mass-analysis.ipynb
├── 2026-11-23_qc-figures.ipynb
├── environment.yml
└── data/
    ├── sample_metadata.csv      # one row per sequenced sample (de-identified)
    ├── taxid_lineage.csv        # tax_id → Kingdom / Superkingdom / Phylum
    └── taxon_reports/           # CZ ID taxon report per sample, <sample_id>.csv
```

All data are de-identified. Patients are coded `P##` (subject) and `S###` (sample). Negative and positive controls are `NC##` and `PC##`. Collection dates are given only as whole years before the 2024-04-22 cutoff (rounded down). Age and gender are not included in the public file (see the top-level README). One IPF sample's recorded date fell after the cutoff; it is treated as an entry error and set to missing. Raw reads are deposited in SRA (NCBI BioProject [PRJNA1539927](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1539927)).

### `sample_metadata.csv`

| Column | Contents |
|---|---|
| `sample_id`, `subject_id` | Study codes |
| `plot_order` | Sample-sheet order (batch, then plate position); sets the column order in the species heatmap |
| `Group` | `Patient`, `NC` (negative control), `PC` (positive control) |
| `Diagnosis` | Patients: `Healthy`, `IPF`, `COPD`, `CF` |
| `control_type` | Controls: `WC` (water), `Shield` (Zymo DNA/RNA Shield blank), `HUHMock1to1000` / `HealthyMock1to1000` (ZymoBIOMICS community diluted 1:1000 into HUH-7 cell RNA or healthy lung tissue RNA) |
| `Batch` | Extraction/library batch (1–6) |
| `Tissue_mg`, `RINe`, `RNA_ngul`, `cDNA_100ng_uL` | Input and RNA QC |
| `Biopsy_Site`, `Years_Since_Collection` | Patient clinical data (missing for healthy donors where not recorded). Years are whole years, rounded down. `Age` and `Gender` are withheld from the public file. |
| `total_reads`, `passed_filters`, `passed_filters_percent`, `host_reads`, `total_ercc_reads` | CZ ID read counts |
| `low_reads` | Patient sample with < 20 M reads. Flagged only, kept in all analyses |
| `exclude_reason` | Non-empty means the sample is excluded everywhere. The only one is a re-extraction of a subject already sequenced |

## Running

```bash
conda env create -f environment.yml
conda activate lung-nmgs-microbial
jupyter nbconvert --to notebook --execute --inplace 2026-11-23_microbial-mass-analysis.ipynb
jupyter nbconvert --to notebook --execute --inplace 2026-11-23_qc-figures.ipynb
```

Run the notebooks from this directory, because all paths are relative to it. Both run in under a minute. Figures use Arial; if it is not installed, matplotlib substitutes a default font and prints a warning.

Outputs are written to `results/`:

| File | Contents |
|---|---|
| `taxon_by_species_corrected.csv` | One row per kept hit: sample, species, kingdom, genus, alignment metrics, raw mass, contaminome correction, corrected mass |
| `sample_microbial_mass.csv` | Per sample: total corrected microbial mass (pg) and number of species with corrected mass > 0 |
| `contaminome_mass.csv` | Per species seen in negative controls: mean, SD and correction (pg) |
| `qc/*.pdf`, `qc/*_data.csv` | The seven QC figures and the data plotted in each |
| `qc/qc_stats.csv` | Kruskal–Wallis and pairwise Mann–Whitney U (BH-adjusted) tests for each QC plot |

## Using your own data

Export a taxon report (CSV) and the sample overview for each sample from CZ ID. Then:

1. Save each report as `data/taxon_reports/<sample_id>.csv`.
2. Build `data/sample_metadata.csv` with at least the columns `sample_id`, `Group`, `Diagnosis`, `total_ercc_reads` and `exclude_reason`. Mark negative controls with `Group == "NC"`.
3. Extend `data/taxid_lineage.csv` to cover any new tax_ids. The table was built with `ete3.NCBITaxa().get_lineage()`, taking `Kingdom`, `Superkingdom` and `Phylum` as lineage positions 1, 2 and 4.
4. Adjust `ERCC_INPUT_PG`, `CONTAMINOME_SD_MULTIPLIER` and `FILTERS` in the **Configuration** cell as needed.
