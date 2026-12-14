# AuraRetail KC Lab: Context Quality Gate

**Agent-Ready Data Prep: Semantic Enrichment, Unstructured Grounding & Context Sets in Google Cloud Knowledge Catalog**

An independent extension of
[project-02-knowledge-catalog-semantics](https://github.com/AbiramiSukumaran/project-02-knowledge-catalog-semantics)
by Abirami Sukumaran (original lab, data, infra and skill reused under its license).
Extension by Mudit (Team UNIT-108). The original README is kept in `docs/ORIGINAL_README.md`.

## The gap this closes
The original lab builds and publishes the `auraretail-churn-context` Context Set and proves it with one
before/after revenue query. It never answers: **is the context complete, and does it measurably make an
agent more accurate across the lab's own eval questions?** The eval set it ships
(`eval/enrichment_eval_set.template.jsonl`, golden SQL included) is only an "optional benchmark reference".
This extension puts it to work.

## What's new: Stage 7 of the `auraretail-kc-lab` Agent Skill
| Step | Script | Output |
|---|---|---|
| Completeness gate (no LLM) | `scripts/03_context_completeness_check.py` | `reports/context_completeness.md`, exit code 1 on failure |
| Grounded vs. ungrounded regression eval | `scripts/04_grounding_regression_eval.py` | `reports/grounding_eval.md` |

- **Gate:** calls `LookupContext` and verifies `cust_tier_cd`, `chnl_src_id`, `rev_adj_flg` are present with descriptions; reports glossary, profile, AutoDQ and `FIN-POL-2026-04` signals.
- **Eval:** for each eval question Gemini writes BigQuery SQL (a) from the schema only and (b) from schema + `LookupContext` YAML. Both are executed (read-only, 1 GB cap) and compared to the golden SQL result. Scoring is execution-based, with no LLM judge.

## Architecture
```
Stages 1-6 (original): IAM -> PDFs + Object Table -> Profiling/DQ/Glossary
   -> Context Set (Path A / B) -> LookupContext + Remote MCP -> Colab before/after
Stage 7 (new):  LookupContext -> Completeness gate -> Text-to-SQL eval (ungrounded vs grounded) -> reports/
```

## Quickstart
1. Complete the original Stages 1-6 (open the repo in Gemini CLI / Antigravity / Claude Code and say "Start the AuraRetail lab").
2. `pip install -r requirements.txt` (no new dependencies)
3. `source .env` (see `.env.example`; new variable `GEMINI_MODEL`)
4. `python3 scripts/03_context_completeness_check.py`
5. `python3 scripts/04_grounding_regression_eval.py --dry-run` then without `--dry-run`

Offline self-test (no Google Cloud needed): `python3 tests/validate_stage7.py`

## Required IAM for Stage 7
`roles/dataplex.catalogViewer`, `roles/bigquery.jobUser` + dataset read, `roles/aiplatform.user`.

## Limitations
Small eval set, so deltas are indicative. The description check in the gate is a text heuristic. LLM output can vary run to run.

## Security
No secrets in the repo; `.env` is gitignored.

## What was added to what
| File | Change |
|---|---|
| `.agents/skills/auraretail-kc-lab/SKILL.md` | Frontmatter description mentions Stage 7; new Tutor Rule 7; Stage 6 now ends with a gate into Stage 7; new **Stage 7** section; original Cleanup Gate moved to the end of Stage 7 |
| `.agents/skills/auraretail-kc-lab/references/troubleshooting.md` | Items 10-12 appended (Stage 7 errors) |
| `.agents/skills/auraretail-kc-lab/references/stage7_rubric.md` | New: scoring rules for the gate and the eval |
| `scripts/03_context_completeness_check.py`, `scripts/04_grounding_regression_eval.py`, `scripts/_kc_common.py` | New scripts that Stage 7 runs (add to the repo root `scripts/` folder) |
