# The same vectors, built into the HNSW graph several times

Generated 2026-11-25T10:48:52+00:00 by `scripts/measure_index_behaviour.py builds` on MariaDB 11.8.9-MariaDB-ubu2404. The 132,359 chunk vectors of the corpus are copied, in `chunk_id` order and in one transaction, into a scratch table with the chunk table's vector column and index, in the test database. That is done 20 times for each `M`, and every build is searched with the 3000 corpus claims, k = 5, the bare statement. "Article recall" counts the claims with a gold page among the pages of the hits; NumPy's exact ranking of the same vectors gives 2943 of 3000. "Equal to exact" counts the claims whose hit list is NumPy's exact top 5 in order. "Two builds agree" counts, for each pair of builds, the claims with identical hit lists. Each cell is the smallest to the largest value over the builds (or pairs), one number when they are all the same.

| M | ef_search | Article recall@5, of 3000 | Equal to exact, of 3000 | Overlap with exact | Two builds agree, of 3000 | Build, s |
|---|---|---|---|---|---|---|
| 16 | 20 | 2843 to 2890 (median 2869.5) | 2640 to 2764 (median 2693) | 0.956 to 0.975 | 2608 to 2746 (median 2667) | 79.2 to 107.7 |
| 16 | 100 | 2922 to 2936 (median 2930.5) | 2864 to 2923 (median 2888.5) | 0.987 to 0.994 | 2834 to 2903 (median 2866) | 79.2 to 107.7 |
| 6 | 20 | 2180 to 2397 (median 2288) | 1489 to 1705 (median 1630.5) | 0.718 to 0.789 | 1330 to 1603 (median 1469.5) | 22.8 to 28.8 |
| 6 | 100 | 2697 to 2768 (median 2733) | 1985 to 2230 (median 2133.5) | 0.879 to 0.911 | 1772 to 2084 (median 1940.5) | 22.8 to 28.8 |

The statements (`M` is part of the table definition; the vector and `k` are bound):

```sql
CREATE TABLE build_probe (chunk_id INT UNSIGNED NOT NULL PRIMARY KEY, embedding VECTOR(384) NOT NULL, VECTOR INDEX (embedding) M=16 DISTANCE=cosine) ENGINE=InnoDB;
CREATE TABLE build_probe (chunk_id INT UNSIGNED NOT NULL PRIMARY KEY, embedding VECTOR(384) NOT NULL, VECTOR INDEX (embedding) M=6 DISTANCE=cosine) ENGINE=InnoDB;
INSERT INTO build_probe (chunk_id, embedding) VALUES (%s, %s);
SELECT chunk_id FROM build_probe ORDER BY VEC_DISTANCE_COSINE(embedding, %s) LIMIT %s;
```
