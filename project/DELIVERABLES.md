# Required Deliverables — D1–D6

## Mandatory data readiness gate (part of acquisition/discovery deliverable)

Before analysis, include the actual file name(s), source URL/edition, access date, byte size/hash, field mapping, five-row/cell inspection and scope/filter counts in `data/metadata/SOURCE_MANIFEST.md`. Demonstrate the approved source was opened and the required fields exist. Follow [download and access guide](../data/DOWNLOAD_GUIDE.md). If blocked, log the URL, problem and attempted equivalent route and obtain reviewer approval before using a different dataset. No screenshot-only deliverable or fabricated result.


Every output must have an executable or editable artefact where relevant, evidence of the result, date and status. Equivalent formats/paths are accepted only with an explicit mapping in the final evidence index. This is a solo assignment; do not add enterprise or team-sized requirements. No completed values in this master are claimed.

| ID | Required output and minimum contents | Requirement / gate |
|---|---|---|
| D1 | `config/intent_map.csv`, `config/splits.csv` — intent IDs and names, queue mapping, frozen split membership. | R1, AC1 |
| D2 | `src/train.py`, `src/route.py` or equivalent — runnable classifier baseline/model, threshold, demo. | R2–R3, AC2 |
| D3 | `evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — matched per-query evaluation, coverage/routed accuracy, per-class metrics. | R3–R4, AC3 |
| D4 | `docs/03-validation/test_results.csv` — executed T1–T5, separate unknown case results. | R4, AC4 |
| D5 | `docs/04-handover/recommendation.md` — 5 reviewed errors, route policy, decision and limitations. | R5, AC5 |
| D6 | `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration. | AC6 |

## D1 — Discovery and source freeze
Before implementing, record the problem, R1–R5, decision, exact source/file/version, licence/credit, rights exceptions, scope, grain, data types, missing/suppressed rules, original SHA-256 and count/period, selected fields and predeclared metric or evaluation rules. Provide a source manifest and explain deviations. Do not use undocumented alternative data.

## D2 — Core implementation
`src/train.py`, `src/route.py` or equivalent — runnable classifier baseline/model, threshold, demo.

`evaluation/predictions.csv`: query_id, split, method, truth_intent, predicted_intent, score, route, review_reason, correct; keep truth separate from runtime. `outputs/routing_demo.csv`: query_id, candidate_intent, score, queue, review_required.

Document actual commands, exact dependency versions, configuration and critical implementation decisions. Keep raw data unchanged. The deliverable must work on normal local equipment and not require paid infrastructure. Include open/refresh instructions for reports.

## D3 — Measurable outputs
`evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — matched per-query evaluation, coverage/routed accuracy, per-class metrics.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Macro-F1 | Mean per-intent F1 over declared test classes, scored before abstention; absent class noted. | Report both baseline and model; ≥0.75 proposed target. |
| K2 — Automatic coverage | Accepted (not manual review) / all valid in-scope test queries. | Report; propose ≥70% only if K3 passes. |
| K3 — Routed accuracy | Correct automatically routed queries / automatically routed queries; undefined if none. | ≥90% proposed pilot target; show denominator. |
| K4 — Unknown handling | Unknown/ambiguous authored examples directed to review / 10. | Report ≥8/10 target; not estimate of live banking performance. |

Every reported metric must include observed result, unit, scope, denominator where applicable, source/implementation evidence and target status. A screenshot without data lineage and a file with no observed output are insufficient.

## D4 — Validation
Execute T1–T5 in [acceptance criteria](ACCEPTANCE_CRITERIA.md). Use `docs/03-validation/test_results.csv`; fill actual observations, evidence path, status, defect and retest. Include the independent reconciliation specified by the project. Illustrative fixture: If 80/100 queries are automatically routed and 74 are correct, coverage=80%, routed accuracy=92.5%; 20 go to review. Report accuracy before abstention separately.

## D5 — Sponsor handover
Provide a one-page recommendation (approximately 300–500 words) and runbook: 3 concrete findings with numbers/denominators or verified outputs, decision (Retain manual triage, pilot limited automatic routing to selected queues, or revise the classifier. Low-confidence and out-of-scope queries must route to human review.), at least 2 next steps, at least 1 risk/unknown preventing a stronger claim, and actual target achievement/miss. If a target fails, recommend rework or retaining the existing process. Optional 3–5 minute walkthrough; not a prerequisite.

## D6 — Submission
Complete the final template with Git commit/tag, exact artefact paths, evidence for each D/AC/T/K identifier, cost, actual contribution and any external/AI assistance. Mettelo reviewer access required. No forced perfection or invented results.
