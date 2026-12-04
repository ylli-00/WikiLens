# Scaled run: every table

Written 2026-12-04T00:13:29+00:00 by `scripts/scaled_summary.py` from the files in this folder (no database). The 3,000 claims of `data/scaled/claims_3000.jsonl` on two databases: S0 = the gold pages, S1 = S0 plus one distractor page per gold article (`docs/DATA.md`). Settings: 240-word chunks, overlap 1, bge-small-en-v1.5 with the title prefix, M = 16, cosine, `mhnsw_ef_search` 100. Every run on this laptop with the CPU capped at 50% and the GPU at 2,100 MHz, so compare times only within this folder, not with `results/` at the top level.

## 1. Recall and latency of the HNSW search (`wikilense eval`)

All 3,000 claims, ef_search 100, 5 timed passes per claim after one warm-up. S0: runs 1, 2; cells give run 1 / run 2, recall identical in every run; S1: runs 1, 2; cells give run 1 / run 2, recall identical in every run.

| k | S0 article recall | S0 evidence recall | S0 SQL p50 | S0 SQL p95 | S1 article recall | S1 evidence recall | S1 SQL p50 | S1 SQL p95 |
|---|---|---|---|---|---|---|---|---|
| 1 | 0.965 (2,895) | 0.446 (1,337) | 1.28 / 1.27 ms | 1.74 / 1.73 ms | 0.938 (2,814) | 0.434 (1,303) | 1.86 / 1.86 ms | 2.96 / 2.98 ms |
| 3 | 0.979 (2,937) | 0.703 (2,108) | 1.12 / 1.13 ms | 1.57 / 1.56 ms | 0.970 (2,911) | 0.681 (2,042) | 1.52 / 1.52 ms | 2.55 / 2.59 ms |
| 5 | 0.984 (2,951) | 0.780 (2,341) | 1.11 / 1.11 ms | 1.52 / 1.52 ms | 0.978 (2,933) | 0.751 (2,253) | 1.43 / 1.42 ms | 2.32 / 2.30 ms |
| 10 | 0.986 (2,959) | 0.853 (2,558) | 1.21 / 1.22 ms | 1.71 / 1.70 ms | 0.982 (2,947) | 0.826 (2,479) | 1.66 / 1.65 ms | 2.69 / 2.68 ms |
| 20 | 0.990 (2,971) | 0.893 (2,678) | 1.41 / 1.41 ms | 2.06 / 2.06 ms | 0.986 (2,957) | 0.870 (2,609) | 2.17 / 2.17 ms | 3.36 / 3.36 ms |

S0: the SQL p50 and p95 differ between runs by at most 0.9% (largest over every k).

S1: the SQL p50 and p95 differ between runs by at most 1.3% (largest over every k).

Query embedding p50: S0 6.09 / 6.15 ms; S1 6.07 / 6.07 ms.

## 2. Fast against slow statements (`scripts/scaled_timing.py`, k = 5)

3 timed runs per claim and statement after one untimed run; S0: runs 1, 2; cells give run 1 / run 2; S1: runs 1, 2; cells give run 1 / run 2.

| statement | S0 p50 ms | S0 p95 ms | S0 short of 5 rows | S1 p50 ms | S1 p95 ms | S1 short of 5 rows |
|---|---|---|---|---|---|---|
| HNSW index search | 1.43 / 1.45 | 1.95 / 1.97 | 0 / 0 | 1.68 / 1.68 | 2.72 / 2.69 | 0 / 0 |
| exact search (joined statement) | 15.74 / 15.87 | 17.01 / 17.13 | 0 / 0 | 25.81 / 25.79 | 29.70 / 29.66 | 0 / 0 |
| History filter, inline | 16.49 / 16.61 | 18.32 / 18.39 | 0 / 0 | 26.59 / 26.61 | 30.41 / 30.36 | 0 / 0 |
| History filter, overfetch 10 | 1.63 / 1.65 | 2.17 / 2.21 | 2,472 / 2,472 | 1.87 / 1.87 | 2.90 / 2.89 | 2,425 / 2,425 |

S0: p50 and p95 differ between runs by at most 1.5% (largest over the four statements).

S1: p50 and p95 differ between runs by at most 1.0% (largest over the four statements).

HNSW top 5 identical to the exact top 5: S0 2,962 / 2,963; S1 2,911 / 2,911.

## 3. Evidence scores and page coverage

`scripts/scaled_sentence_score.py`: the text units of each claim's top 10 chunks; the best 5 sentences and 25 list items; a claim counts when a complete gold set is among them.

| database | complete set in the top 10 chunks | 5 + 25 by embedding (FEVEROUS-style) | 5 + 25 in chunk order |
|---|---|---|---|
| S0 | 0.853 (2,558) | 0.546 (1,637) | 0.413 (1,239) |
| S1 | 0.825 (2,476) | 0.529 (1,588) | 0.397 (1,190) |

`scripts/scaled_page_coverage.py`: page coverage as in the FEVEROUS baseline code (share of a claim's gold pages among the first p distinct retrieved pages, mean over claims).

| claims | p = 1 | p = 2 | p = 3 | p = 5 | p = 10 |
|---|---|---|---|---|---|
| S0, all claims | 0.811 | 0.923 | 0.948 | 0.960 | 0.967 |
| S0, SUPPORTS + REFUTES | 0.830 | 0.936 | 0.958 | 0.968 | 0.975 |
| S1, all claims | 0.789 | 0.895 | 0.924 | 0.943 | 0.955 |
| S1, SUPPORTS + REFUTES | 0.814 | 0.911 | 0.937 | 0.954 | 0.965 |

## 4. Six groups, challenge tags, FEVEROUS's mix

Full tables: [breakdown/breakdown.md](breakdown/breakdown.md). At k = 5:

| database | overall | article@5 | evidence@5 | FEVEROUS-style |
|---|---|---|---|---|
| S0 | as measured | 0.984 | 0.780 | 0.546 |
| S0 | reweighted, all | 0.993 | 0.891 | 0.667 |
| S0 | reweighted, text | 0.993 | 0.901 | 0.682 |
| S1 | as measured | 0.978 | 0.751 | 0.529 |
| S1 | reweighted, all | 0.990 | 0.870 | 0.650 |
| S1 | reweighted, text | 0.989 | 0.881 | 0.665 |

## 5. Filter values (`scripts/scaled_filters.py`)

S0 (43,134 chunks): [filters_s0.md](filters/filters_s0.md).
S1 (132,359 chunks): [filters_s1.md](filters/filters_s1.md).

## 6. Filtered searches: the join order fixed and free (`join_order`)

### S0: 43,134 chunks, a random sample of 200 of 3,000 claims (seed 20261119), k = 5, 1 timed pass after one untimed pass, runs 1, 2, 3; cells give run 1 / run 2 / run 3

| filter | chunks passing | as written: plan | rows read | p50 ms | same rows as scan | free: plan | rows read | p50 ms | same rows as scan |
|---|---|---|---|---|---|---|---|---|---|
| none | 43,134 | vector index | 5 | 16.16 / 15.73 / 15.91 | 200/200 / 200/200 / 200/200 | vector index | 5 | 16.11 / 15.80 / 16.23 | 200/200 / 200/200 / 200/200 |
| length_50pct | 21,570 | vector index | 16 | 16.50 / 15.92 / 16.04 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 21,570 | 98.72 / 98.38 / 97.32 | 200/200 / 200/200 / 200/200 |
| length_5pct | 2,166 | vector index | 168 | 16.94 / 16.66 / 17.57 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 2,166 | 8.46 / 8.19 / 8.00 | 200/200 / 200/200 / 200/200 |
| length_0.5pct | 256 | chunk first; chunk ALL no key | 43,134 | 307.35 / 299.46 / 293.40 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 256 | 1.51 / 1.45 / 1.50 | 200/200 / 200/200 / 200/200 |
| length_0.05pct | 139 | chunk first; chunk ALL no key | 43,134 | 296.55 / 292.05 / 288.82 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 139 | 1.07 / 1.03 / 1.15 | 200/200 / 200/200 / 200/200 |
| edited_50pct | 21,578 | vector index | 13 | 16.33 / 15.66 / 15.85 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 21,578 | 91.69 / 90.38 / 91.67 | 200/200 / 200/200 / 200/200 |
| edited_5pct | 2,124 | vector index | 130 | 16.96 / 16.38 / 16.42 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 2,124 | 8.20 / 8.23 / 8.20 | 200/200 / 200/200 / 200/200 |
| edited_0.5pct | 219 | vector index | 1,552 | 24.97 / 23.85 / 24.18 | 198/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 219 | 1.42 / 1.42 / 1.36 | 200/200 / 200/200 / 200/200 |
| edited_0.05pct | 34 | chunk first; chunk ALL no key | 43,134 | 275.00 / 286.63 / 285.96 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 34 | 0.72 / 0.71 / 0.73 | 200/200 / 200/200 / 200/200 |
| category_50pct | 5,081 | vector index | 84 | 17.21 / 17.19 / 16.70 | 199/200 / 199/200 / 199/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 5,081 | 19.83 / 19.70 / 19.72 | 200/200 / 200/200 / 200/200 |
| category_5pct | 1,857 | vector index | 174 | 18.01 / 17.59 / 17.61 | 200/200 / 200/200 / 199/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 1,857 | 7.00 / 7.14 / 7.28 | 200/200 / 200/200 / 200/200 |
| category_0.5pct | 215 | vector index | 4,482 | 52.76 / 51.83 / 52.90 | 192/200 / 193/200 / 194/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 215 | 1.39 / 1.39 / 1.45 | 200/200 / 200/200 / 200/200 |
| category_0.05pct | 22 | vector index | 12,133 | 145.22 / 143.01 / 143.38 | 200/200 / 200/200 / 196/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 22 | 0.82 / 0.75 / 0.77 | 200/200 / 200/200 / 200/200 |
| linked_50pct | 1,629 | vector index | 212 | 19.34 / 18.67 / 18.31 | 199/200 / 200/200 / 200/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 1,629 | 6.57 / 6.54 / 6.61 | 200/200 / 200/200 / 200/200 |
| linked_0.5pct | 216 | vector index | 2,098 | 36.33 / 34.68 / 32.73 | 198/200 / 198/200 / 198/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 216 | 1.51 / 1.57 / 1.53 | 200/200 / 200/200 / 200/200 |
| linked_0.05pct | 22 | vector index | 13,358 | 164.88 / 155.75 / 151.70 | 200/200 / 200/200 / 200/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 22 | 0.91 / 0.89 / 0.90 | 200/200 / 200/200 / 200/200 |
| four_filters | 824 | vector index | 446 | 21.45 / 21.05 / 20.29 | 199/200 / 200/200 / 200/200 | <derived3> first; chunk ref uq_chunk_page_ordinal | 824 | 3.94 / 3.97 / 4.02 | 200/200 / 200/200 / 200/200 |

### S1: 132,359 chunks, a random sample of 200 of 3,000 claims (seed 20261119), k = 5, 1 timed pass after one untimed pass, runs 1, 2, 3; cells give run 1 / run 2 / run 3

| filter | chunks passing | as written: plan | rows read | p50 ms | same rows as scan | free: plan | rows read | p50 ms | same rows as scan |
|---|---|---|---|---|---|---|---|---|---|
| none | 132,359 | vector index | 5 | 26.77 / 25.85 / 25.81 | 200/200 / 200/200 / 200/200 | vector index | 5 | 26.65 / 26.25 / 25.93 | 200/200 / 200/200 / 200/200 |
| length_50pct | 66,171 | vector index | 17 | 26.68 / 26.45 / 25.77 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 66,171 | 1566.76 / 1516.10 / 1516.21 | 200/200 / 200/200 / 200/200 |
| length_5pct | 6,616 | vector index | 158 | 37.09 / 36.71 / 36.53 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 6,616 | 26.39 / 26.10 / 26.10 | 200/200 / 200/200 / 200/200 |
| length_0.5pct | 626 | chunk first; chunk ALL no key | 132,359 | 359.63 / 349.84 / 336.59 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 626 | 2.82 / 2.78 / 2.89 | 200/200 / 200/200 / 200/200 |
| length_0.05pct | 139 | chunk first; chunk ALL no key | 132,359 | 335.33 / 318.12 / 308.53 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 139 | 1.06 / 1.15 / 1.03 | 200/200 / 200/200 / 200/200 |
| edited_50pct | 66,208 | vector index | 13 | 26.40 / 26.23 / 26.24 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 66,208 | 1689.04 / 1617.79 / 1610.18 | 200/200 / 200/200 / 200/200 |
| edited_5pct | 6,599 | vector index | 132 | 34.41 / 34.24 / 33.86 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 6,599 | 25.84 / 25.61 / 25.61 | 200/200 / 200/200 / 200/200 |
| edited_0.5pct | 660 | vector index | 1,924 | 129.95 / 128.53 / 124.15 | 200/200 / 200/200 / 198/200 | page first; chunk ref uq_chunk_page_ordinal | 660 | 3.04 / 2.90 / 3.00 | 200/200 / 200/200 / 200/200 |
| edited_0.05pct | 77 | chunk first; chunk ALL no key | 132,359 | 336.89 / 319.86 / 321.73 | 200/200 / 200/200 / 200/200 | page first; chunk ref uq_chunk_page_ordinal | 77 | 0.86 / 0.85 / 0.87 | 200/200 / 200/200 / 200/200 |
| category_50pct | 9,267 | vector index | 154 | 38.78 / 38.41 / 37.96 | 197/200 / 197/200 / 197/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 9,267 | 36.12 / 36.35 / 36.50 | 200/200 / 200/200 / 200/200 |
| category_5pct | 7,313 | vector index | 202 | 40.27 / 39.02 / 39.13 | 200/200 / 199/200 / 200/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 7,313 | 29.64 / 29.43 / 29.71 | 200/200 / 200/200 / 200/200 |
| category_0.5pct | 660 | vector index | 6,148 | 323.29 / 318.44 / 319.33 | 175/200 / 173/200 / 173/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 660 | 2.95 / 3.09 / 3.03 | 200/200 / 200/200 / 200/200 |
| category_0.05pct | 66 | vector index | 19,656 | 1387.73 / 1356.17 / 1333.26 | 198/200 / 198/200 / 198/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 66 | 0.99 / 0.90 / 0.97 | 200/200 / 200/200 / 200/200 |
| linked_50pct | 8,203 | vector index | 170 | 40.06 / 38.67 / 38.43 | 200/200 / 199/200 / 200/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 8,203 | 34.13 / 34.10 / 34.23 | 200/200 / 200/200 / 200/200 |
| linked_5pct | 6,698 | vector index | 121 | 38.15 / 37.16 / 36.44 | 200/200 / 200/200 / 200/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 6,698 | 27.97 / 27.87 / 28.04 | 200/200 / 200/200 / 200/200 |
| linked_0.5pct | 662 | vector index | 1,888 | 142.39 / 139.23 / 137.51 | 193/200 / 193/200 / 193/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 662 | 3.13 / 3.37 / 3.31 | 200/200 / 200/200 / 200/200 |
| linked_0.05pct | 66 | vector index | 19,656 | 1385.72 / 1363.15 / 1339.36 | 198/200 / 198/200 / 198/200 | <derived2> first; chunk ref uq_chunk_page_ordinal | 66 | 0.96 / 1.02 / 0.92 | 200/200 / 200/200 / 200/200 |
| four_filters | 3,107 | vector index | 440 | 54.47 / 54.23 / 53.13 | 197/200 / 195/200 / 197/200 | <derived3> first; chunk ref uq_chunk_page_ordinal | 3,107 | 12.69 / 12.79 / 12.64 | 200/200 / 200/200 / 200/200 |

## 7. Three regimes of one statement (`forms`)

### S1: 132,359 chunks, 3,000 claims, k = 5, runs 1, 2, 3; cells give run 1 / run 2 / run 3

| statement | chunks passing | ef_search | p50 ms | equal to exact | short | rows read | chunk access |
|---|---|---|---|---|---|---|---|
| the bare statement on chunk | 132,359 | 20 | 1.13 / 1.06 / 1.06 | 2,776/3,000 / 2,770/3,000 / 2,770/3,000 | 0 / 0 / 0 | 5 | index embedding |
| the same, joined to page | 132,359 | 20 | 26.97 / 25.83 / 25.89 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0 / 0 / 0 | 5 | index embedding |
| WHERE chunk.n_words < 60 | 26,935 | 20 | 4.79 / 4.43 / 4.49 | 2,389/3,000 / 2,367/3,000 / 2,367/3,000 | 0 / 0 / 0 | 35 | index embedding |
| WHERE chunk.n_words < 60, joined to page | 26,935 | 20 | 27.14 / 25.99 / 26.02 | 2,995/3,000 / 2,995/3,000 / 2,995/3,000 | 0 / 0 / 0 | 34 | index embedding |
| WHERE chunk.n_words < 30 | 12,341 | 20 | 20.82 / 18.91 / 19.03 | 2,209/3,000 / 2,181/3,000 / 2,181/3,000 | 0 / 0 / 0 | 120 | index embedding |
| WHERE chunk.n_words < 30, joined to page | 12,341 | 20 | 27.59 / 26.60 / 26.60 | 2,984/3,000 / 2,983/3,000 / 2,982/3,000 | 0 / 0 / 0 | 114 | index embedding |
| the bare statement on chunk | 132,359 | 100 | 2.16 / 1.97 / 1.99 | 2,917/3,000 / 2,911/3,000 / 2,911/3,000 | 0 / 0 / 0 | 5 | index embedding |
| the same, joined to page | 132,359 | 100 | 26.68 / 25.61 / 25.73 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0 / 0 / 0 | 5 | index embedding |
| WHERE chunk.n_words < 60 | 26,935 | 100 | 9.40 / 8.71 / 8.68 | 2,707/3,000 / 2,688/3,000 / 2,688/3,000 | 0 / 0 / 0 | 34 | index embedding |
| WHERE chunk.n_words < 60, joined to page | 26,935 | 100 | 26.75 / 25.81 / 25.83 | 2,995/3,000 / 2,995/3,000 / 2,995/3,000 | 0 / 0 / 0 | 34 | index embedding |
| WHERE chunk.n_words < 30 | 12,341 | 100 | 33.30 / 30.86 / 30.78 | 2,514/3,000 / 2,493/3,000 / 2,492/3,000 | 0 / 0 / 0 | 118 | index embedding |
| WHERE chunk.n_words < 30, joined to page | 12,341 | 100 | 27.30 / 26.41 / 26.39 | 2,984/3,000 / 2,983/3,000 / 2,982/3,000 | 0 / 0 / 0 | 114 | index embedding |

## 8. MariaDB against a copy of the vectors (`scripts/compare_separate_index.py`)

### S0: 43,134 chunks, 3,000 claims, k = 5, 1 timed pass after one untimed pass, runs 1, 2, 3; cells give run 1 / run 2 / run 3

The copy: 66,253,824 bytes of float32 vectors, exported in 0.69 / 0.66 / 0.68 s; the process grew by 214,454,272 bytes during the export; the hnswlib graph is 72,655,480 bytes saved, built in 1.4 s.

| method | kind | p50 ms | p95 ms | overlap with exact | same order as exact | short |
|---|---|---|---|---|---|---|
| MariaDB, bare k-NN statement (HNSW, M=16, ef_search 100) | approximate | 1.92 / 1.91 / 1.86 | 2.70 / 2.90 / 2.73 | 0.998 | 2,970/3,000 / 2,964/3,000 / 2,964/3,000 | 0/3,000 |
| MariaDB, joined statement (strategy inline) | exact | 16.17 / 16.20 / 15.76 | 17.71 / 17.68 / 17.37 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| NumPy scan of the copy, ids only | exact | 3.27 / 3.28 / 3.28 | 3.32 / 3.34 / 3.35 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| NumPy scan of the copy, then the hit rows from MariaDB by primary key | exact | 3.95 / 4.02 / 3.99 | 4.23 / 4.43 / 4.38 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| hnswlib graph over the copy (M=16, ef 100), ids only | approximate | 0.31 / 0.31 / 0.31 | 0.37 / 0.37 / 0.37 | 0.977 | 2,710/3,000 / 2,720/3,000 / 2,733/3,000 | 0/3,000 |

section heading LIKE '%History%': 1,588 chunks pass.

| method | kind | p50 ms | p95 ms | overlap with exact | same order as exact | short |
|---|---|---|---|---|---|---|
| MariaDB, strategy inline (the default) | exact | 20.46 / 20.03 / 19.42 | 24.78 / 24.32 / 23.80 | 1.000 | 2,998/3,000 / 2,998/3,000 / 2,998/3,000 | 0/3,000 |
| MariaDB, strategy overfetch 10 | approximate | 2.35 / 2.26 / 2.25 | 3.92 / 3.81 / 3.84 | 0.391 | 524/3,000 / 524/3,000 / 524/3,000 | 2,471/3,000 |
| NumPy pre-filter and scan of the copy, ids only | exact | 5.44 / 5.37 / 5.32 | 5.60 / 5.63 / 5.56 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| NumPy pre-filter and scan, then the hit rows from MariaDB by primary key | exact | 6.11 / 6.06 / 6.01 | 6.66 / 6.63 / 6.64 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| hnswlib graph with its filter callback (ef 100), ids only | approximate | 8.69 / 8.63 / 8.61 | 11.47 / 11.39 / 11.41 | 1.000 | 2,993/3,000 / 2,995/3,000 / 2,995/3,000 | 0/3,000 |

the four filters: category 'Member states of the United Nations', at least 3,359 words, edited since 2020-12-18T02:38:12, linked from 'List of countries by maternal mortality ratio': 824 chunks pass.

| method | kind | p50 ms | p95 ms | overlap with exact | same order as exact | short |
|---|---|---|---|---|---|---|
| MariaDB, strategy inline (the default) | exact | 23.21 / 22.72 / 22.43 | 38.50 / 37.78 / 37.35 | 1.000 | 2,993/3,000 / 2,995/3,000 / 2,993/3,000 | 0/3,000 |
| MariaDB, strategy overfetch 10 | approximate | 4.43 / 4.25 / 4.26 | 5.83 / 5.59 / 5.64 | 0.142 | 166/3,000 / 164/3,000 / 165/3,000 | 2,834/3,000 |
| NumPy pre-filter and scan of the copy, ids only | exact | 0.62 / 0.64 / 0.62 | 0.68 / 0.69 / 0.67 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| NumPy pre-filter and scan, then the hit rows from MariaDB by primary key | exact | 1.18 / 1.20 / 1.18 | 1.43 / 1.47 / 1.44 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| hnswlib graph with its filter callback (ef 100), ids only | approximate | 8.31 / 8.23 / 8.19 | 14.96 / 14.87 / 14.80 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |

### S1: 132,359 chunks, 3,000 claims, k = 5, 1 timed pass after one untimed pass, runs 1, 2, 3; cells give run 1 / run 2 / run 3

The copy: 203,303,424 bytes of float32 vectors, exported in 2.42 / 2.24 / 2.19 s; the process grew by 701,804,544 bytes during the export; the hnswlib graph is 222,955,496 bytes saved, built in 5.9 s.

| method | kind | p50 ms | p95 ms | overlap with exact | same order as exact | short |
|---|---|---|---|---|---|---|
| MariaDB, bare k-NN statement (HNSW, M=16, ef_search 100) | approximate | 2.87 / 2.60 / 2.68 | 4.84 / 4.51 / 4.67 | 0.993 | 2,917/3,000 / 2,911/3,000 / 2,911/3,000 | 0/3,000 |
| MariaDB, joined statement (strategy inline) | exact | 27.30 / 26.30 / 26.13 | 32.02 / 30.61 / 30.34 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| NumPy scan of the copy, ids only | exact | 10.19 / 9.78 / 9.78 | 10.53 / 9.92 / 9.89 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| NumPy scan of the copy, then the hit rows from MariaDB by primary key | exact | 11.06 / 10.53 / 10.58 | 13.04 / 12.49 / 12.63 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| hnswlib graph over the copy (M=16, ef 100), ids only | approximate | 0.36 / 0.35 / 0.35 | 0.42 / 0.41 / 0.41 | 0.961 | 2,544/3,000 / 2,526/3,000 / 2,544/3,000 | 0/3,000 |

section heading LIKE '%History%': 5,363 chunks pass.

| method | kind | p50 ms | p95 ms | overlap with exact | same order as exact | short |
|---|---|---|---|---|---|---|
| MariaDB, strategy inline (the default) | exact | 37.36 / 36.72 / 36.45 | 56.43 / 55.14 / 54.81 | 1.000 | 2,996/3,000 / 2,996/3,000 / 2,996/3,000 | 0/3,000 |
| MariaDB, strategy overfetch 10 | approximate | 3.27 / 3.11 / 3.10 | 8.72 / 8.64 / 8.69 | 0.405 | 568/3,000 / 566/3,000 / 566/3,000 | 2,424/3,000 |
| NumPy pre-filter and scan of the copy, ids only | exact | 16.01 / 15.97 / 15.91 | 16.85 / 16.70 / 16.57 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| NumPy pre-filter and scan, then the hit rows from MariaDB by primary key | exact | 16.94 / 16.81 / 16.78 | 18.91 / 18.69 / 18.61 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| hnswlib graph with its filter callback (ef 100), ids only | approximate | 19.01 / 18.92 / 18.83 | 23.59 / 23.55 / 23.58 | 0.999 | 2,981/3,000 / 2,968/3,000 / 2,972/3,000 | 0/3,000 |

the four filters: category 'Member states of the United Nations', at least 5,214 words, edited since 2020-12-21T15:34:08, linked from 'Legality of cannabis': 3,107 chunks pass.

| method | kind | p50 ms | p95 ms | overlap with exact | same order as exact | short |
|---|---|---|---|---|---|---|
| MariaDB, strategy inline (the default) | exact | 58.69 / 57.61 / 57.09 | 189.01 / 185.41 / 184.21 | 0.998 | 2,962/3,000 / 2,961/3,000 / 2,959/3,000 | 0/3,000 |
| MariaDB, strategy overfetch 10 | approximate | 3.94 / 3.74 / 3.67 | 8.65 / 8.54 / 8.57 | 0.151 | 198/3,000 / 198/3,000 / 198/3,000 | 2,801/3,000 |
| NumPy pre-filter and scan of the copy, ids only | exact | 1.69 / 1.67 / 1.65 | 2.00 / 1.88 / 1.79 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| NumPy pre-filter and scan, then the hit rows from MariaDB by primary key | exact | 2.44 / 2.42 / 2.39 | 3.38 / 3.32 / 3.17 | 1.000 | 3,000/3,000 / 3,000/3,000 / 3,000/3,000 | 0/3,000 |
| hnswlib graph with its filter callback (ef 100), ids only | approximate | 11.73 / 11.74 / 11.61 | 27.74 / 27.77 / 27.39 | 0.999 | 2,990/3,000 / 2,990/3,000 / 2,988/3,000 | 0/3,000 |

## 9. The index cache below and above the graph (`cache`)

### S1: 132,359 chunks, 3,000 claims, k = 5, 2 passes per size, configured 512 MB, restored 512 MB, runs 1, 2, 3; cells give run 1 / run 2 / run 3

| cache | statement | equal to exact (of 3,000), per pass | article recall, per pass | two passes agree | p50 ms |
|---|---|---|---|---|---|
| 512 MB (as configured) | bare | 2,917, 2,917 / 2,911, 2,911 / 2,911, 2,911 | 2,933, 2,933 / 2,933, 2,933 / 2,933, 2,933 | 3,000 / 3,000 / 3,000 | 2.56 / 2.23 / 2.18 |
| 512 MB (as configured) | joined | 3,000, 3,000 / 3,000, 3,000 / 3,000, 3,000 | 2,943, 2,943 / 2,943, 2,943 / 2,943, 2,943 | 3,000 / 3,000 / 3,000 | 28.43 / 26.97 / 27.18 |
| 16 MB, table not reopened | bare | 2,151, 2,162 / 2,152, 2,156 / 2,143, 2,150 | 2,657, 2,658 / 2,643, 2,679 / 2,662, 2,660 | 2,487 / 2,130 / 2,147 | 17.71 / 16.91 / 16.69 |
| 16 MB, table not reopened | joined | 2,314, 2,311 / 2,311, 2,308 / 2,318, 2,280 | 2,694, 2,691 / 2,694, 2,701 / 2,682, 2,687 | 2,867 / 2,247 / 2,072 | 22.00 / 21.41 / 21.46 |
| 256 MB | bare | 2,902, 2,911 / 2,902, 2,911 / 2,902, 2,911 | 2,931, 2,933 / 2,931, 2,933 / 2,931, 2,933 | 2,990 / 2,990 / 2,990 | 2.37 / 2.15 / 2.14 |
| 256 MB | joined | 3,000, 3,000 / 3,000, 3,000 / 3,000, 3,000 | 2,943, 2,943 / 2,943, 2,943 / 2,943, 2,943 | 3,000 / 3,000 / 3,000 | 27.20 / 27.01 / 26.68 |
| 192 MB | bare | 2,902, 2,911 / 2,901, 2,910 / 2,901, 2,910 | 2,931, 2,933 / 2,931, 2,933 / 2,931, 2,933 | 2,990 / 2,990 / 2,990 | 2.27 / 2.15 / 2.16 |
| 192 MB | joined | 3,000, 3,000 / 3,000, 3,000 / 2,999, 2,999 | 2,943, 2,943 / 2,943, 2,943 / 2,943, 2,943 | 3,000 / 3,000 / 3,000 | 27.53 / 26.97 / 27.13 |
| 160 MB | bare | 2,819, 2,823 / 2,814, 2,823 / 2,825, 2,820 | 2,910, 2,911 / 2,913, 2,911 / 2,916, 2,911 | 2,932 / 2,927 / 2,941 | 25.21 / 24.52 / 24.21 |
| 160 MB | joined | 2,734, 2,725 / 2,723, 2,725 / 2,709, 2,709 | 2,840, 2,840 / 2,841, 2,842 / 2,840, 2,840 | 2,729 / 2,998 / 3,000 | 351.45 / 335.28 / 333.31 |
| 128 MB | bare | 2,722, 2,724 / 2,722, 2,729 / 2,725, 2,730 | 2,874, 2,875 / 2,882, 2,876 / 2,878, 2,879 | 2,990 / 2,880 / 2,855 | 39.40 / 37.96 / 37.51 |
| 128 MB | joined | 2,440, 2,436 / 2,452, 2,434 / 2,417, 2,440 | 2,750, 2,743 / 2,745, 2,755 / 2,744, 2,750 | 2,971 / 2,365 / 2,393 | 493.34 / 474.26 / 470.71 |
| 64 MB | bare | 2,561, 2,548 / 2,550, 2,552 / 2,532, 2,532 | 2,798, 2,807 / 2,792, 2,796 / 2,805, 2,806 | 2,650 / 2,987 / 2,988 | 35.20 / 34.24 / 33.69 |
| 64 MB | joined | 2,283, 2,275 / 2,280, 2,278 / 2,267, 2,271 | 2,685, 2,690 / 2,680, 2,680 / 2,676, 2,678 | 2,291 / 2,994 / 2,996 | 166.27 / 171.46 / 173.45 |
| 16 MB | bare | 2,163, 2,162 / 2,153, 2,150 / 2,142, 2,157 | 2,658, 2,658 / 2,654, 2,680 / 2,671, 2,653 | 2,999 / 2,133 / 2,110 | 16.54 / 16.55 / 15.99 |
| 16 MB | joined | 2,314, 2,312 / 2,311, 2,300 / 2,313, 2,319 | 2,695, 2,690 / 2,696, 2,694 / 2,692, 2,678 | 2,824 / 2,268 / 2,167 | 21.92 / 21.29 / 21.17 |
| 512 MB (as configured, again) | bare | 2,902, 2,911 / 2,902, 2,911 / 2,901, 2,910 | 2,931, 2,933 / 2,931, 2,933 / 2,931, 2,933 | 2,990 / 2,990 / 2,990 | 2.14 / 2.11 / 2.18 |
| 512 MB (as configured, again) | joined | 3,000, 3,000 / 3,000, 3,000 / 3,000, 3,000 | 2,943, 2,943 / 2,943, 2,943 / 2,943, 2,943 | 3,000 / 3,000 / 3,000 | 27.31 / 26.89 / 27.10 |

## 10. The same vectors built several times (`builds`)

### S1, single timed build: 132,359 chunks, 1 build(s) per M, 3,000 claims, k = 5; exact ranking finds a gold page for 2,943

| M | ef_search | article recall | equal to exact (of 3,000) | overlap with exact | two builds agree | build s |
|---|---|---|---|---|---|---|
| 16 | 20 | 2,866 | 2,699 | 0.966 | - | 85.6 |
| 16 | 100 | 2,928 | 2,869 | 0.990 | - | 85.6 |

### S1, build series (run 1): 132,359 chunks, 20 build(s) per M, 3,000 claims, k = 5; exact ranking finds a gold page for 2,943

| M | ef_search | article recall | equal to exact (of 3,000) | overlap with exact | two builds agree | build s |
|---|---|---|---|---|---|---|
| 16 | 20 | 2,838 to 2,887 | 2,628 to 2,743 | 0.955 to 0.972 | 2,608 to 2,752 | 86.5 to 102.3 |
| 16 | 100 | 2,922 to 2,937 | 2,862 to 2,918 | 0.988 to 0.993 | 2,838 to 2,907 | 86.5 to 102.3 |
| 6 | 20 | 2,218 to 2,433 | 1,553 to 1,794 | 0.738 to 0.807 | 1,404 to 1,676 | 24.5 to 29.4 |
| 6 | 100 | 2,709 to 2,786 | 2,041 to 2,281 | 0.888 to 0.921 | 1,837 to 2,112 | 24.5 to 29.4 |

### S1, build series (run 2): 132,359 chunks, 20 build(s) per M, 3,000 claims, k = 5; exact ranking finds a gold page for 2,943

| M | ef_search | article recall | equal to exact (of 3,000) | overlap with exact | two builds agree | build s |
|---|---|---|---|---|---|---|
| 16 | 20 | 2,843 to 2,890 | 2,640 to 2,764 | 0.956 to 0.975 | 2,608 to 2,746 | 79.2 to 107.7 |
| 16 | 100 | 2,922 to 2,936 | 2,864 to 2,923 | 0.987 to 0.994 | 2,834 to 2,903 | 79.2 to 107.7 |
| 6 | 20 | 2,180 to 2,397 | 1,489 to 1,705 | 0.718 to 0.789 | 1,330 to 1,603 | 22.8 to 28.8 |
| 6 | 100 | 2,697 to 2,768 | 1,985 to 2,230 | 0.879 to 0.911 | 1,772 to 2,084 | 22.8 to 28.8 |

### S1, build series (run 3): 132,359 chunks, 20 build(s) per M, 3,000 claims, k = 5; exact ranking finds a gold page for 2,943

| M | ef_search | article recall | equal to exact (of 3,000) | overlap with exact | two builds agree | build s |
|---|---|---|---|---|---|---|
| 16 | 20 | 2,846 to 2,896 | 2,642 to 2,777 | 0.958 to 0.978 | 2,618 to 2,766 | 85.7 to 99.2 |
| 16 | 100 | 2,917 to 2,935 | 2,858 to 2,921 | 0.988 to 0.994 | 2,838 to 2,913 | 85.7 to 99.2 |
| 6 | 20 | 2,195 to 2,418 | 1,504 to 1,758 | 0.722 to 0.798 | 1,381 to 1,610 | 23.1 to 30.3 |
| 6 | 100 | 2,698 to 2,770 | 2,026 to 2,244 | 0.883 to 0.914 | 1,838 to 2,073 | 23.1 to 30.3 |

## 11. Search over a transaction's own uncommitted rows

### S0: k = 5, 3 builds per dataset, runs 1, 2, 3; cells give run 1 / run 2 / run 3; mean overlap with the exact top k, the smallest and largest build mean

| data | state | ef_search | mean overlap | p50 ms |
|---|---|---|---|---|
| chunks | uncommitted | 20 | 0.872 to 0.881 / 0.877 to 0.890 / 0.869 to 0.879 | 0.326 to 0.366 / 0.315 to 0.328 / 0.313 to 0.354 |
| chunks | uncommitted | 100 | 0.875 to 0.881 / 0.877 to 0.890 / 0.869 to 0.881 | 0.306 to 0.345 / 0.299 to 0.373 / 0.294 to 0.367 |
| chunks | uncommitted | 400 | 0.875 to 0.881 / 0.877 to 0.890 / 0.869 to 0.882 | 0.447 to 0.460 / 0.426 to 0.454 / 0.439 to 0.461 |
| chunks | committed | 20 | 0.973 to 0.983 / 0.979 to 0.982 / 0.976 to 0.982 | 0.365 to 0.428 / 0.402 to 0.421 / 0.324 to 0.380 |
| chunks | committed | 100 | 0.993 to 0.996 / 0.993 to 0.995 / 0.993 to 0.995 | 0.751 to 0.928 / 0.784 to 0.803 / 0.711 to 0.804 |
| chunks | committed | 400 | 0.998 to 0.999 / 0.998 to 0.998 / 0.998 to 0.998 | 2.011 to 2.194 / 1.959 to 2.036 / 1.793 to 2.060 |
| random | uncommitted | 20 | 0.611 to 0.622 / 0.615 to 0.621 / 0.612 to 0.614 | 0.161 to 0.219 / 0.160 to 0.170 / 0.162 to 0.167 |
| random | uncommitted | 100 | 0.649 to 0.654 / 0.649 to 0.656 / 0.642 to 0.650 | 0.218 to 0.285 / 0.211 to 0.222 / 0.215 to 0.267 |
| random | uncommitted | 400 | 0.649 to 0.655 / 0.650 to 0.656 / 0.643 to 0.650 | 0.299 to 0.315 / 0.303 to 0.358 / 0.300 to 0.307 |
| random | committed | 20 | 0.802 to 0.815 / 0.800 to 0.814 / 0.803 to 0.823 | 0.168 to 0.221 / 0.172 to 0.232 / 0.170 to 0.173 |
| random | committed | 100 | 0.991 to 0.993 / 0.992 to 0.993 / 0.989 to 0.991 | 0.258 to 0.348 / 0.274 to 0.337 / 0.251 to 0.336 |
| random | committed | 400 | 0.995 to 0.997 / 0.995 to 0.996 / 0.993 to 0.995 | 0.455 to 0.520 / 0.448 to 0.487 / 0.447 to 0.474 |

Datasets: `chunks`: the 43134 chunk embeddings of wikilense_s0, queried with its 3000 claim embeddings; `random`: 1000 random normal vectors (seed 1), queried with 3000 random vectors.
