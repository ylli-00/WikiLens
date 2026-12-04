# The index cache at, above and below the size of the graph

Generated 2026-11-25T06:48:59+00:00 by `scripts/measure_index_behaviour.py cache` on MariaDB 11.8.9-MariaDB-ubu2404: 132,359 chunks, index M = 16, the 3000 corpus claims, k = 5, `mhnsw_ef_search` 100. `mhnsw_max_cache_size` was 536,870,912 bytes (512 MB) when the run began and is 536,870,912 bytes again after it. Each size is set with `SET GLOBAL` as root, and, except in the row that says otherwise, the table is reopened with `FLUSH TABLES chunk`. Then the claims are searched in 2 passes with the bare statement and with the joined one, through `wikilense.search.search`, which sorts the returned rows by distance and chunk id. "Equal to exact" counts, per pass, the claims whose hit list is NumPy's exact top 5 in order. "Two passes agree" counts, for each pair of passes, the claims with identical lists. The times are of the whole call.

| Cache | Statement | Equal to exact, of 3000, per pass | Article recall@5, of 3000 | Overlap with exact | Short | Two passes agree, of 3000 | p50 ms |
|---|---|---|---|---|---|---|---|
| 512 MB (as configured) | bare | [2911, 2911] | 2933 | 0.993 to 0.993 | 0 | [3000] | 2.23 |
| 512 MB (as configured) | joined | [3000, 3000] | 2943 | 1.000 to 1.000 | 0 | [3000] | 26.97 |
| 16 MB, table not reopened | bare | [2152, 2156] | 2643 to 2679 | 0.863 to 0.867 | 0 | [2130] | 16.91 |
| 16 MB, table not reopened | joined | [2311, 2308] | 2694 to 2701 | 0.881 to 0.881 | 0 | [2247] | 21.41 |
| 256 MB | bare | [2902, 2911] | 2931 to 2933 | 0.992 to 0.993 | 0 | [2990] | 2.15 |
| 256 MB | joined | [3000, 3000] | 2943 | 1.000 to 1.000 | 0 | [3000] | 27.01 |
| 192 MB | bare | [2901, 2910] | 2931 to 2933 | 0.992 to 0.993 | 0 | [2990] | 2.15 |
| 192 MB | joined | [3000, 3000] | 2943 | 1.000 to 1.000 | 0 | [3000] | 26.97 |
| 160 MB | bare | [2814, 2823] | 2911 to 2913 | 0.981 to 0.981 | 0 | [2927] | 24.52 |
| 160 MB | joined | [2723, 2725] | 2841 to 2842 | 0.953 to 0.954 | 0 | [2998] | 335.28 |
| 128 MB | bare | [2722, 2729] | 2876 to 2882 | 0.966 to 0.966 | 0 | [2880] | 37.96 |
| 128 MB | joined | [2452, 2434] | 2745 to 2755 | 0.902 to 0.904 | 0 | [2365] | 474.26 |
| 64 MB | bare | [2550, 2552] | 2792 to 2796 | 0.932 to 0.933 | 0 | [2987] | 34.24 |
| 64 MB | joined | [2280, 2278] | 2680 | 0.871 to 0.871 | 0 | [2994] | 171.46 |
| 16 MB | bare | [2153, 2150] | 2654 to 2680 | 0.865 to 0.868 | 0 | [2133] | 16.55 |
| 16 MB | joined | [2311, 2300] | 2694 to 2696 | 0.880 to 0.882 | 0 | [2268] | 21.29 |
| 512 MB (as configured, after the run) | bare | [2902, 2911] | 2931 to 2933 | 0.992 to 0.993 | 0 | [2990] | 2.11 |
| 512 MB (as configured, after the run) | joined | [3000, 3000] | 2943 | 1.000 to 1.000 | 0 | [3000] | 26.89 |

NumPy's exact ranking finds a gold page for 2943 of 3000 claims. The statements are those of strategy `none` and strategy `inline` in `wikilense/search.py`; the settings statements are:

```sql
SET GLOBAL mhnsw_max_cache_size = 268435456;
SET GLOBAL mhnsw_max_cache_size = 201326592;
SET GLOBAL mhnsw_max_cache_size = 167772160;
SET GLOBAL mhnsw_max_cache_size = 134217728;
SET GLOBAL mhnsw_max_cache_size = 67108864;
SET GLOBAL mhnsw_max_cache_size = 16777216;
FLUSH TABLES chunk;
```
