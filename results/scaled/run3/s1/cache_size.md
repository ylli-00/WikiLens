# The index cache at, above and below the size of the graph

Generated 2026-11-27T06:55:24+00:00 by `scripts/measure_index_behaviour.py cache` on MariaDB 11.8.9-MariaDB-ubu2404: 132,359 chunks, index M = 16, the 3000 corpus claims, k = 5, `mhnsw_ef_search` 100. `mhnsw_max_cache_size` was 536,870,912 bytes (512 MB) when the run began and is 536,870,912 bytes again after it. Each size is set with `SET GLOBAL` as root, and, except in the row that says otherwise, the table is reopened with `FLUSH TABLES chunk`. Then the claims are searched in 2 passes with the bare statement and with the joined one, through `wikilense.search.search`, which sorts the returned rows by distance and chunk id. "Equal to exact" counts, per pass, the claims whose hit list is NumPy's exact top 5 in order. "Two passes agree" counts, for each pair of passes, the claims with identical lists. The times are of the whole call.

| Cache | Statement | Equal to exact, of 3000, per pass | Article recall@5, of 3000 | Overlap with exact | Short | Two passes agree, of 3000 | p50 ms |
|---|---|---|---|---|---|---|---|
| 512 MB (as configured) | bare | [2911, 2911] | 2933 | 0.993 to 0.993 | 0 | [3000] | 2.18 |
| 512 MB (as configured) | joined | [3000, 3000] | 2943 | 1.000 to 1.000 | 0 | [3000] | 27.18 |
| 16 MB, table not reopened | bare | [2143, 2150] | 2660 to 2662 | 0.864 to 0.866 | 0 | [2147] | 16.69 |
| 16 MB, table not reopened | joined | [2318, 2280] | 2682 to 2687 | 0.880 to 0.880 | 0 | [2072] | 21.46 |
| 256 MB | bare | [2902, 2911] | 2931 to 2933 | 0.992 to 0.993 | 0 | [2990] | 2.14 |
| 256 MB | joined | [3000, 3000] | 2943 | 1.000 to 1.000 | 0 | [3000] | 26.68 |
| 192 MB | bare | [2901, 2910] | 2931 to 2933 | 0.992 to 0.993 | 0 | [2990] | 2.16 |
| 192 MB | joined | [2999, 2999] | 2943 | 1.000 to 1.000 | 0 | [3000] | 27.13 |
| 160 MB | bare | [2825, 2820] | 2911 to 2916 | 0.980 to 0.982 | 0 | [2941] | 24.21 |
| 160 MB | joined | [2709, 2709] | 2840 | 0.952 to 0.952 | 0 | [3000] | 333.31 |
| 128 MB | bare | [2725, 2730] | 2878 to 2879 | 0.966 to 0.967 | 0 | [2855] | 37.51 |
| 128 MB | joined | [2417, 2440] | 2744 to 2750 | 0.900 to 0.904 | 0 | [2393] | 470.71 |
| 64 MB | bare | [2532, 2532] | 2805 to 2806 | 0.930 to 0.930 | 0 | [2988] | 33.69 |
| 64 MB | joined | [2267, 2271] | 2676 to 2678 | 0.872 to 0.872 | 0 | [2996] | 173.45 |
| 16 MB | bare | [2142, 2157] | 2653 to 2671 | 0.865 to 0.866 | 0 | [2110] | 15.99 |
| 16 MB | joined | [2313, 2319] | 2678 to 2692 | 0.880 to 0.883 | 0 | [2167] | 21.17 |
| 512 MB (as configured, after the run) | bare | [2901, 2910] | 2931 to 2933 | 0.992 to 0.993 | 0 | [2990] | 2.18 |
| 512 MB (as configured, after the run) | joined | [3000, 3000] | 2943 | 1.000 to 1.000 | 0 | [3000] | 27.10 |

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
