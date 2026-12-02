# WGS alignment statistics

`2026-11-05_fig_WGS_alignment_statistics.ipynb` computes the whole-genome comparison statistics reported in the paper
for three complete genomes (isolates 2122, 2123 and 2126):

- **Average nucleotide identity (ANI)**: FastANI v1.32, mean of reciprocal comparisons.
- **Pairwise whole-genome alignment**: MUMmer v3.1 `nucmer` + `dnadiff`. Reports the aligned fraction of each genome and the mean identity of the 1-to-1 alignments.
- **Genome structure**: progressiveMauve v1.1.3. Reports the locally collinear blocks (LCBs) shared by all genomes, the number of those LCBs inverted between each pair, and core and genome-specific sequence from the backbone file.

## Expected layout

```
.
├── 2026-11-05_fig_WGS_alignment_statistics.ipynb
├── environment.yml
├── genomes/                     # one FASTA per genome
└── mauve/                       # progressiveMauve output: <prefix>.xmfa, <prefix>.backbone
```

## Running

```bash
conda env create -f environment.yml
conda activate wgs-alignment-stats
jupyter nbconvert --to notebook --execute --inplace 2026-11-05_fig_WGS_alignment_statistics.ipynb
```

Run the notebook from the directory that contains it, because all paths are relative to that directory. Outputs are written to `results/`:

| File | Contents |
|---|---|
| `pairwise_summary.csv` | ANI (both directions and mean), aligned bp and %, 1-to-1 identity, inverted core LCBs, per pair |
| `genome_content.csv` | Genome length, core and genome-specific bp and %, per genome |
| `fastani_directional.csv` | Raw FastANI results for every direction |
| `WGS_alignment_statistics.md` | Formatted Tables 1 and 2 with footnote |

FastANI and MUMmer outputs are cached in `results/fastani/` and `results/mummer/`. Delete `results/` to recompute everything.

## Using your own genomes

Edit the **Configuration** cell:

1. `GENOMES`: label → FASTA path. Each label must appear in the corresponding Mauve input file name, and the order
   must match the order in which sequences were given to progressiveMauve. The notebook checks this against the `.xmfa` header.
2. `MAUVE_PREFIX` and `MAUVE_VERSION`.
3. Tool paths, if `fastANI`, `nucmer` and `dnadiff` are not on `PATH`.

progressiveMauve is not run by the notebook. Run it separately on the same sequences. In this study, it was run from within Geneious with seed weight 15, minimum LCB score 30,000, and MUSCLE v3.6 as the gap aligner. Any number of
genomes (≥2) is supported. "Core" means present in all genomes.

## Definitions

- **Core LCB**: an XMFA block that contains every genome.
- **Inverted core LCB** (per pair): a core LCB whose strand differs between the two genomes.
- **Core sequence**: bases in backbone segments present in all genomes.
- **Genome-specific sequence**: bases not in any backbone segment shared with at least one other genome.
