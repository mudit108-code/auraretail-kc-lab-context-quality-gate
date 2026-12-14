# Stage 7 Rubric

**Completeness gate (`03`)**
- Hard fail: empty payload, or a cryptic column (`cust_tier_cd`, `chnl_src_id`, `rev_adj_flg`) missing or without a description (text heuristic).
- Soft (informational): Net Revenue glossary term, data profile, AutoDQ results, `FIN-POL-2026-04`.

**Regression eval (`04`)**
- A generated query is `match` only if its executed result set equals the golden SQL result set (column names ignored, floats rounded to 2 dp, row order ignored).
- Only read-only `SELECT`/`WITH` is executed, capped at 1 GB billed per query.
- `error:` counts as not matching. Temperature is 0, but LLM output can still vary between runs.
- Interpret deltas as indicative: the shipped eval set is small.
