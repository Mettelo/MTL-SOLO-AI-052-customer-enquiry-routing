# Project Brief — MTL-SOLO-AI-052

## 1. Business context
A shared digital support inbox receives short queries about cards, transfers, accounts and payments. Manual routing slows responses and misdirected enquiries create rework. The manager wants a first-pass classifier with a human fallback.

## 2. Problem statement
Classify incoming enquiries into existing intent categories and show when a prediction should be sent for manual review.

## 3. Primary user and decision
Customer support operations manager at a fictional retail bank.

Which categories can be reliably routed using a lightweight model, and which require human triage?

## 4. Commissioned scope and decision
Retain manual triage, pilot limited automatic routing to selected queues, or revise the classifier. Low-confidence and out-of-scope queries must route to human review.

**Required boundary:** 8–12 declared intents from BANKING77, published train/test splits; create validation from training only; target ≥10 held-out examples per selected class if available; 10 separate authored unknown/ambiguous examples clearly labelled test fixtures.

## 5. Data scope and grain
PolyAI BANKING77 (13,083 labelled banking customer-service queries, 77 intents) — [source](https://huggingface.co/datasets/PolyAI/banking77).

Download Parquet train/test files from the Files tab or use `datasets.load_dataset("PolyAI/banking77")`. Use the published train/test split. Choose 8–12 distinct intents with enough cases in both splits; freeze names before evaluation; retain the official test labels for evaluation, not training.

text (enquiry), label (integer intent mapped using dataset feature names); split. Intent names are from the dataset, not invented departments.

## 6. Prioritised requirements (R1–R5, all MUST)
- R1 Freeze selected intent names, label-to-queue mapping, train/validation/test IDs and class counts.
- R2 Fit majority baseline and TF-IDF logistic regression; optional embedding method, not mandatory.
- R3 Select confidence threshold only on validation; output candidate intent, confidence and queue or MANUAL_REVIEW.
- R4 Evaluate same frozen test subset for baseline/model, macro-F1, per-class recall, coverage and accuracy among routed queries; unknown test examples are separate.
- R5 Show 5 misroutes/uncertain cases (or all if fewer) and recommend a bounded routing policy.

## 7. Required work
### 1. Work package 1
Select and justify 8–12 intents; create a documented intent-to-queue mapping (fictional routing policy), profile class counts and check duplicates.

### 2. Work package 2
Train a TF-IDF + logistic regression baseline. Optionally compare a local sentence-embedding classifier; use a validation split drawn only from training.

### 3. Work package 3
Choose a confidence threshold using validation data and return a manual-review outcome below threshold; never supply banking advice or process transactions.

### 4. Work package 4
Evaluate on the untouched published test subset using macro-F1, per-class precision/recall, confusion matrix, and classified coverage; inspect at least 10 errors.

### 5. Work package 5
Package a CLI or small notebook demo accepting a query and returning intent, confidence and route/review decision. Test unknown and ambiguous inputs separately.

## 8. Technology and delivery constraints
Python, pandas, scikit-learn, Hugging Face datasets; optional local sentence-transformers. Use free/local tooling for the core. Record versions and local setup instructions, keep raw inputs unchanged, make configuration portable and limit data to the specified scope. Explain any deviations before interpreting results.

## 9. Out of scope
No banking transactions, live inboxes, autonomous customer advice or paid model APIs. Benchmark enquiry distributions need not represent a specific bank.

## 10. Definition of success
- Official test set is not used to select models or thresholds; report class counts.
- Predictions map to documented categories; uncertain/unsupported inputs can be reviewed.
- Macro-F1 and coverage are reported with test denominators; no claim of production reliability.
- No real customer data, secrets or external account actions.
A new reviewer can follow your instructions to obtain the same permitted data/subset, reproduce the evidence and understand its relevance to the decision. See [acceptance criteria](ACCEPTANCE_CRITERIA.md).

## 11. Artefact / output contract
`evaluation/predictions.csv`: query_id, split, method, truth_intent, predicted_intent, score, route, review_reason, correct; keep truth separate from runtime. `outputs/routing_demo.csv`: query_id, candidate_intent, score, queue, review_required.

## 12. Decision metrics and assurance
| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Macro-F1 | Mean per-intent F1 over declared test classes, scored before abstention; absent class noted. | Report both baseline and model; ≥0.75 proposed target. |
| K2 — Automatic coverage | Accepted (not manual review) / all valid in-scope test queries. | Report; propose ≥70% only if K3 passes. |
| K3 — Routed accuracy | Correct automatically routed queries / automatically routed queries; undefined if none. | ≥90% proposed pilot target; show denominator. |
| K4 — Unknown handling | Unknown/ambiguous authored examples directed to review / 10. | Report ≥8/10 target; not estimate of live banking performance. |

Use NOT RUN, PASS, FAIL or BLOCKED. Acceptance gates must pass; model/pilot performance targets are evaluation hypotheses, not guaranteed results. A low score can still demonstrate excellent professional work if the evaluation is rigorous and recommendation is to retain baseline or rework. Never mark a check passed without observed evidence.

See [tests](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md) and [traceability](REQUIREMENTS_TRACEABILITY.md).

## 13. Suggested timeline
Days 1–2: source and discovery; days 3–5: implementation; days 6–8: validation and analysis; remaining time: documentation and submission. Keep total effort within 7–10 days.
