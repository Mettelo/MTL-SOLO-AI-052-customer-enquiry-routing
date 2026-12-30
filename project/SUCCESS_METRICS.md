# Success outcomes and measurement contract

**Business decision:** Retain manual triage, pilot limited automatic routing to selected queues, or revise the classifier. Low-confidence and out-of-scope queries must route to human review.

**Tested scope:** 8–12 declared intents from BANKING77, published train/test splits; create validation from training only; target ≥10 held-out examples per selected class if available; 10 separate authored unknown/ambiguous examples clearly labelled test fixtures.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Macro-F1 | Mean per-intent F1 over declared test classes, scored before abstention; absent class noted. | Report both baseline and model; ≥0.75 proposed target. |
| K2 — Automatic coverage | Accepted (not manual review) / all valid in-scope test queries. | Report; propose ≥70% only if K3 passes. |
| K3 — Routed accuracy | Correct automatically routed queries / automatically routed queries; undefined if none. | ≥90% proposed pilot target; show denominator. |
| K4 — Unknown handling | Unknown/ambiguous authored examples directed to review / 10. | Report ≥8/10 target; not estimate of live banking performance. |

## Worked calculation (illustrative only)
If 80/100 queries are automatically routed and 74 are correct, coverage=80%, routed accuracy=92.5%; 20 go to review. Report accuracy before abstention separately.

## Completion versus usefulness
Hard gates: source rights/provenance, required outputs, no fabricated results, test integrity, correct calculations, reproducibility and business recommendation. Proposed prototype performance targets (accuracy, coverage, forecast improvement) test a hypothesis; a miss requires a candid documented outcome, not a manipulated result. No claim of production performance or savings without measured evidence.

Record each K1–K4 in `outputs/metrics.csv` or equivalent with metric_id, scope, method, numerator, denominator, value, unit, target, status, evidence_path. Use blank/NA only where a ratio is undefined or a metric unsupported; state reason. Do not count unavailable data as zero.