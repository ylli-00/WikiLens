# One nearest-neighbour statement in three shapes

Generated 2026-11-25T02:56:45+00:00 by `scripts/measure_index_behaviour.py forms` on MariaDB 11.8.9-MariaDB-ubu2404: 132,359 chunks, index M = 16, the 3000 corpus claims as queries, k = 5, 1 timed passes after one untimed pass, the forms taking turns query by query. "Equal to exact" counts the claims whose hit list is, in order, NumPy's exact top 5 of the chunks that pass the predicate. "Rows read" is the median over the claims of `r_rows` for `chunk` in `ANALYZE`. "Chunk access" is the type and key of `chunk` in `EXPLAIN`. The `mhnsw_ef_search` values were run one after the other, so compare times inside one value.

| Statement | Chunks passing | ef_search | p50 ms | p95 ms | Equal to exact | Short | Rows read | Chunk access |
|---|---|---|---|---|---|---|---|---|
| the bare statement on chunk | 132,359 | 20 | 1.06 | 2.77 | 2770/3000 | 0/3000 | 5 | index embedding |
| the same, joined to page | 132,359 | 20 | 25.83 | 30.08 | 3000/3000 | 0/3000 | 5 | index embedding |
| WHERE chunk.n_words < 60 | 26,935 | 20 | 4.43 | 17.59 | 2367/3000 | 0/3000 | 35 | index embedding |
| WHERE chunk.n_words < 60, joined to page | 26,935 | 20 | 25.99 | 31.95 | 2995/3000 | 0/3000 | 34 | index embedding |
| WHERE chunk.n_words < 30 | 12,341 | 20 | 18.91 | 159.07 | 2181/3000 | 0/3000 | 120 | index embedding |
| WHERE chunk.n_words < 30, joined to page | 12,341 | 20 | 26.60 | 41.17 | 2983/3000 | 0/3000 | 114 | index embedding |
| the bare statement on chunk | 132,359 | 100 | 1.97 | 4.10 | 2911/3000 | 0/3000 | 5 | index embedding |
| the same, joined to page | 132,359 | 100 | 25.61 | 30.01 | 3000/3000 | 0/3000 | 5 | index embedding |
| WHERE chunk.n_words < 60 | 26,935 | 100 | 8.71 | 29.98 | 2688/3000 | 0/3000 | 34 | index embedding |
| WHERE chunk.n_words < 60, joined to page | 26,935 | 100 | 25.81 | 32.03 | 2995/3000 | 0/3000 | 34 | index embedding |
| WHERE chunk.n_words < 30 | 12,341 | 100 | 30.86 | 218.79 | 2493/3000 | 0/3000 | 118 | index embedding |
| WHERE chunk.n_words < 30, joined to page | 12,341 | 100 | 26.41 | 41.78 | 2983/3000 | 0/3000 | 114 | index embedding |

How to read it:

- The bare statement is the HNSW search: it reads `LIMIT` rows. On the graph now in the database its list was the exact one for 2770 at `mhnsw_ef_search` 20, 2911 at `mhnsw_ef_search` 100 of 3000 claims. Other builds of the graph differ (the `builds` part measures by how much).
- A predicate on the indexed table itself does not stop that search at `LIMIT`: the server keeps taking rows from the index until `k` of them pass. 0 of the 12000 answers were short (with 26,935 and 12,341 chunks passing; nothing more selective was run). The list was the exact one for 2367 and 2181 at `mhnsw_ef_search` 20, 2688 and 2493 at `mhnsw_ef_search` 100 of 3000 claims, in the order of the table.
- With a join in the statement the list was the exact one for 3000 and 2995 and 2983 at `mhnsw_ef_search` 20, 3000 and 2995 and 2983 at `mhnsw_ef_search` 100 of 3000 claims, in the order of the table.

The statements (the word limit, the query vector and `k` are bound parameters):

```sql
SELECT chunk_id FROM chunk ORDER BY VEC_DISTANCE_COSINE(embedding, %s) LIMIT %s;
SELECT chunk.chunk_id FROM chunk STRAIGHT_JOIN page ON page.page_id = chunk.page_id ORDER BY VEC_DISTANCE_COSINE(chunk.embedding, %s) LIMIT %s;
SELECT chunk_id FROM chunk WHERE n_words < %s ORDER BY VEC_DISTANCE_COSINE(embedding, %s) LIMIT %s;
SELECT chunk.chunk_id FROM chunk STRAIGHT_JOIN page ON page.page_id = chunk.page_id WHERE chunk.n_words < %s ORDER BY VEC_DISTANCE_COSINE(chunk.embedding, %s) LIMIT %s;
```
