The Infernal programs `cmalign`, `cmcalibrate`, `cmsearch` and
`cmscan` support multicore parallelization using POSIX threads.  You
can control how many threads are used with the `--cpu <n>`
command-line option.  By default, `<n>` is set to 4.  There is also a
master thread, so the actual number of threads that Infernal spawns is
`<n>+1`.

The tables below summarize multi-threading performance on experiments
run on NCBI hosts for the four multi-threaded infernal programs. This
information is provided to give you an idea for how well these
programs scale to up to 16 threads. Your mileage may vary. 

###  `cmalign` multi-threading performance

| Rfam accession | Rfam name | consensus length | `--cpu <n>` |   seconds | speedup vs `--cpu 1` || efficiency |
|---|---|---|---|---|---|---|
| RF00174 | Cobalamin            |   190 |  1 |      332.2 |  1.0 | 1.000 |
| RF00174 | Cobalamin            |   190 |  2 |      166.6 |  2.0 | 0.997 |
| RF00174 | Cobalamin            |   190 |  4 |       84.5 |  3.9 | 0.983 |
| RF00174 | Cobalamin            |   190 |  8 |       45.8 |  7.3 | 0.907 |
|         |                      |       |    |            |      |       |
| RF00504 | Glycine              |    94 |  1 |     1559.5 |  1.0 | 1.000 |
| RF00504 | Glycine              |    94 |  2 |      787.9 |  2.0 | 0.990 |
| RF00504 | Glycine              |    94 |  4 |      397.1 |  3.9 | 0.982 |
| RF00504 | Glycine              |    94 |  8 |      209.4 |  7.4 | 0.931 |
|         |                      |       |    |            |      |       |
| RF01959 | SSU_rRNA_archaea     |  1477 |  1 |     7392.7 |  1.0 | 1.000 |
| RF01959 | SSU_rRNA_archaea     |  1477 |  2 |     3776.7 |  2.0 | 0.979 |
| RF01959 | SSU_rRNA_archaea     |  1477 |  4 |     1918.1 |  3.9 | 0.964 |
| RF01959 | SSU_rRNA_archaea     |  1477 |  8 |     1174.5 |  6.3 | 0.787 |


