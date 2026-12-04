# uncommitted_recall

Created 2026-11-27T01:57:12+00:00 by `scripts/scaled_uncommitted.py` on MariaDB 11.8.9-MariaDB-ubu2404. A scratch table with the chunk table's vector column and index (VECTOR(384), M=16, cosine) is filled inside one transaction and searched with `ORDER BY VEC_DISTANCE_COSINE(embedding, ?) LIMIT 5` before COMMIT; the transaction is rolled back, the table filled again, committed and searched again. Overlap is the share of the exact top 5 (NumPy, all rows) among the ids the index returns; mean over the queries, then mean (min..max) over 3 fresh builds. p50 is the statement time in ms, averaged over the builds.

- `chunks`: the 43134 chunk embeddings of wikilense_s0, queried with its 3000 claim embeddings.
- `random`: 1000 random normal vectors (seed 1), queried with 3000 random vectors.

| data | state | ef | mean overlap@5 (builds) | worst query | p50 ms |
|---|---|---|---|---|---|
| chunks | uncommitted | 20 | 0.874 (0.869..0.879) | 0.0 | 0.34 |
| chunks | uncommitted | 100 | 0.875 (0.869..0.881) | 0.0 | 0.34 |
| chunks | uncommitted | 400 | 0.875 (0.869..0.882) | 0.0 | 0.45 |
| chunks | committed | 20 | 0.978 (0.976..0.982) | 0.0 | 0.36 |
| chunks | committed | 100 | 0.994 (0.993..0.995) | 0.2 | 0.75 |
| chunks | committed | 400 | 0.998 (0.998..0.998) | 0.6 | 1.89 |
| random | uncommitted | 20 | 0.613 (0.612..0.614) | 0.0 | 0.17 |
| random | uncommitted | 100 | 0.647 (0.642..0.650) | 0.0 | 0.23 |
| random | uncommitted | 400 | 0.647 (0.643..0.650) | 0.0 | 0.30 |
| random | committed | 20 | 0.812 (0.803..0.823) | 0.0 | 0.17 |
| random | committed | 100 | 0.990 (0.989..0.991) | 0.6 | 0.28 |
| random | committed | 400 | 0.994 (0.993..0.995) | 0.6 | 0.46 |

- `chunks`: rows left after ROLLBACK [0]; insert seconds uncommitted / committed 21.835 / 21.483, 21.991 / 21.748, 21.832 / 21.663.
- `random`: rows left after ROLLBACK [0]; insert seconds uncommitted / committed 0.691 / 0.594, 0.662 / 0.595, 0.654 / 0.591.
