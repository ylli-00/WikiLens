# The same vectors, built into the HNSW graph several times

Generated 2026-11-27T10:54:56+00:00 by `scripts/measure_index_behaviour.py builds` on MariaDB 11.8.9-MariaDB-ubu2404. The 132,359 chunk vectors of the corpus are copied, in `chunk_id` order and in one transaction, into a scratch table with the chunk table's vector column and index, in the test database. That is done 20 times for each `M`, and every build is searched with the 3000 corpus claims, k = 5, the bare statement. "Article recall" counts the claims with a gold page among the pages of the hits; NumPy's exact ranking of the same vectors gives 2943 of 3000. "Equal to exact" counts the claims whose hit list is NumPy's exact top 5 in order. "Two builds agree" counts, for each pair of builds, the claims with identical hit lists. Each cell is the smallest to the largest value over the builds (or pairs), one number when they are all the same.

| M | ef_search | Article recall@5, of 3000 | Equal to exact, of 3000 | Overlap with exact | Two builds agree, of 3000 | Build, s |
|---|---|---|---|---|---|---|
| 16 | 20 | 2846 to 2896 (median 2871) | 2642 to 2777 (median 2710) | 0.958 to 0.978 | 2618 to 2766 (median 2684) | 85.7 to 99.2 |
| 16 | 100 | 2917 to 2935 (median 2929.5) | 2858 to 2921 (median 2890) | 0.988 to 0.994 | 2838 to 2913 (median 2867) | 85.7 to 99.2 |
| 6 | 20 | 2195 to 2418 (median 2283) | 1504 to 1758 (median 1615) | 0.722 to 0.798 | 1381 to 1610 (median 1483.5) | 23.1 to 30.3 |
| 6 | 100 | 2698 to 2770 (median 2729) | 2026 to 2244 (median 2130) | 0.883 to 0.914 | 1838 to 2073 (median 1957) | 23.1 to 30.3 |

The statements (`M` is part of the table definition; the vector and `k` are bound):

```sql
CREATE TABLE build_probe (chunk_id INT UNSIGNED NOT NULL PRIMARY KEY, embedding VECTOR(384) NOT NULL, VECTOR INDEX (embedding) M=16 DISTANCE=cosine) ENGINE=InnoDB;
CREATE TABLE build_probe (chunk_id INT UNSIGNED NOT NULL PRIMARY KEY, embedding VECTOR(384) NOT NULL, VECTOR INDEX (embedding) M=6 DISTANCE=cosine) ENGINE=InnoDB;
INSERT INTO build_probe (chunk_id, embedding) VALUES (%s, %s);
SELECT chunk_id FROM build_probe ORDER BY VEC_DISTANCE_COSINE(embedding, %s) LIMIT %s;
```
