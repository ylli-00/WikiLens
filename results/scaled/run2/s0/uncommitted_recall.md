# uncommitted_recall

Created 2026-11-25T01:48:30+00:00 by `scripts/scaled_uncommitted.py` on MariaDB 11.8.9-MariaDB-ubu2404. A scratch table with the chunk table's vector column and index (VECTOR(384), M=16, cosine) is filled inside one transaction and searched with `ORDER BY VEC_DISTANCE_COSINE(embedding, ?) LIMIT 5` before COMMIT; the transaction is rolled back, the table filled again, committed and searched again. Overlap is the share of the exact top 5 (NumPy, all rows) among the ids the index returns; mean over the queries, then mean (min..max) over 3 fresh builds. p50 is the statement time in ms, averaged over the builds.

- `chunks`: the 43134 chunk embeddings of wikilense_s0, queried with its 3000 claim embeddings.
- `random`: 1000 random normal vectors (seed 1), queried with 3000 random vectors.

| data | state | ef | mean overlap@5 (builds) | worst query | p50 ms |
|---|---|---|---|---|---|
| chunks | uncommitted | 20 | 0.881 (0.877..0.890) | 0.0 | 0.32 |
| chunks | uncommitted | 100 | 0.882 (0.877..0.890) | 0.0 | 0.34 |
| chunks | uncommitted | 400 | 0.882 (0.877..0.890) | 0.0 | 0.44 |
| chunks | committed | 20 | 0.980 (0.979..0.982) | 0.0 | 0.41 |
| chunks | committed | 100 | 0.994 (0.993..0.995) | 0.4 | 0.79 |
| chunks | committed | 400 | 0.998 (0.998..0.998) | 0.6 | 2.00 |
| random | uncommitted | 20 | 0.618 (0.615..0.621) | 0.0 | 0.16 |
| random | uncommitted | 100 | 0.653 (0.649..0.656) | 0.0 | 0.22 |
| random | uncommitted | 400 | 0.654 (0.650..0.656) | 0.0 | 0.32 |
| random | committed | 20 | 0.809 (0.800..0.814) | 0.0 | 0.19 |
| random | committed | 100 | 0.993 (0.992..0.993) | 0.6 | 0.32 |
| random | committed | 400 | 0.996 (0.995..0.996) | 0.6 | 0.47 |

- `chunks`: rows left after ROLLBACK [0]; insert seconds uncommitted / committed 24.051 / 22.499, 22.339 / 22.053, 22.133 / 21.793.
- `random`: rows left after ROLLBACK [0]; insert seconds uncommitted / committed 0.685 / 0.604, 0.652 / 0.595, 0.645 / 0.596.
