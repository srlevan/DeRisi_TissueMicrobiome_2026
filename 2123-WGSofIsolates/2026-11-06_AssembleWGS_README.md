# WGS assembly of bacterial isolates

`2026-11-06_AssembleWGS.ipynb` assembles complete genomes from PacBio HiFi reads and computes the assembly statistics
reported in the paper for three *Pseudomonas aeruginosa* isolates (2122, 2123 and 2126):

- **Reads**: HiFi reads from all sequencing runs are combined per isolate and used without filtering.
- **Assembly**: hifiasm v0.25.0 in haploid mode (`--n-hap 1 --hg-size 7m`). Primary contigs are used.
- **Contiguity**: QUAST v5.3.0 (contigs, length, largest contig, N50, GC).
- **Completeness**: BUSCO v5.8.3, `bacteria_odb10`.
- **Read depth**: reads mapped back to each assembly with minimap2 v2.31 (`map-hifi`). Mean ± SD per-base depth from samtools.

## Expected layout

```
.
├── 2026-11-06_AssembleWGS.ipynb
├── environment.yml
└── reads/                       # HiFi FASTQ (plain or .gz), one or more files per isolate
```

Raw reads are not stored in this repository. Download them from SRA (NCBI BioProject [PRJNA1539927](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1539927)) into `reads/`
using the file names in the **Configuration** cell.

## Running

```bash
conda env create -f environment.yml
conda activate wgs-assembly
jupyter nbconvert --to notebook --execute --inplace 2026-11-06_AssembleWGS.ipynb
```

Run the notebook from the directory that contains it, because all paths are relative to that directory. With 32 threads the
full run for three isolates took about 4 minutes, with a peak memory use of about 17 GB and about 2 GB of disk in `results/`. Outputs are
written to `results/`:

| File | Contents |
|---|---|
| `assembly_summary.csv` | Per isolate: reads, read length, contigs, length, largest contig, N50, GC, mean depth ± SD, % reads mapped, BUSCO |
| `read_summary.csv` | Reads, total bases, mean read length and read N50 per isolate |
| `WGS_assembly_statistics.md` | Formatted assembly table with footnote |
| `read_length_histogram.png` | Read-length distribution per isolate |
| `assemblies/<isolate>.fasta` | hifiasm primary contigs |

Tool outputs are cached in `results/hifiasm/`, `results/quast/`, `results/busco/` and
`results/mapping/`. Delete `results/` to recompute everything.

## Using your own data

Edit the **Configuration** cell:

1. `SAMPLES`: isolate label → list of FASTQ files to combine.
2. `GENOME_SIZE` (expected genome size for hifiasm and the length check) and `BUSCO_LINEAGE`
   (for example `pseudomonadales_odb10` for a more specific lineage).
3. `THREADS`, and the tool paths if the tools are not on `PATH`.

The circularization, annotation and genome comparison steps that follow assembly are not run here. In this study,
the assemblies were circularized and annotated in Geneious, and they were compared in `1125-AlignWGS`.
