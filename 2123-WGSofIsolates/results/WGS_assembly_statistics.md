### Assembly statistics

|   Isolate |   Reads |   Mean read length (bp) |   Contigs |   Length (bp) |   N50 (bp) |   GC (%) | BUSCO summary                                | Mean depth (x)   |
|----------:|--------:|------------------------:|----------:|--------------:|-----------:|---------:|:---------------------------------------------|:-----------------|
|      2122 |  23,522 |                  11,507 |         1 |     6,367,706 |  6,367,706 |    66.48 | C:100.0%[S:99.2%,D:0.8%],F:0.0%,M:0.0%,n:124 | 42.5 ± 8.4       |
|      2123 |  22,338 |                   9,932 |         1 |     6,587,226 |  6,587,226 |    66.01 | C:100.0%[S:99.2%,D:0.8%],F:0.0%,M:0.0%,n:124 | 33.7 ± 10.0      |
|      2126 |  21,678 |                  10,484 |         1 |     6,671,906 |  6,671,906 |    66.22 | C:100.0%[S:99.2%,D:0.8%],F:0.0%,M:0.0%,n:124 | 34.1 ± 11.0      |

Reads: PacBio HiFi, all sequencing runs combined, unfiltered. Assembly: hifiasm v0.25.0-r726 (--n-hap 1, --hg-size 7m), primary contigs. Contiguity: QUAST v5.3.0. Depth: reads mapped to the assembly with minimap2 v2.31-r1302 (map-hifi), mean ± SD over all positions (samtools v1.23). Completeness: BUSCO v5.8.3, bacteria_odb10 (C, complete [S, single-copy; D, duplicated]; F, fragmented; M, missing; n, markers searched).
