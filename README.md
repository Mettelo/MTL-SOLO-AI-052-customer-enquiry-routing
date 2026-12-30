# MTL-SOLO-AI-052 — Intelligent Customer Enquiry Routing

**Mettelo Solo Project** | Artificial Intelligence | Beginner–Intermediate | 7–10 days | 1 participant

## Challenge
A shared digital support inbox receives short queries about cards, transfers, accounts and payments. Manual routing slows responses and misdirected enquiries create rework. The manager wants a first-pass classifier with a human fallback.

Classify incoming enquiries into existing intent categories and show when a prediction should be sent for manual review.

## Business decision
Which categories can be reliably routed using a lightweight model, and which require human triage?

## Commissioned decision and success outcomes
Retain manual triage, pilot limited automatic routing to selected queues, or revise the classifier. Low-confidence and out-of-scope queries must route to human review.

**Bounded delivery:** 8–12 declared intents from BANKING77, published train/test splits; create validation from training only; target ≥10 held-out examples per selected class if available; 10 separate authored unknown/ambiguous examples clearly labelled test fixtures.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Macro-F1 | Mean per-intent F1 over declared test classes, scored before abstention; absent class noted. | Report both baseline and model; ≥0.75 proposed target. |
| K2 — Automatic coverage | Accepted (not manual review) / all valid in-scope test queries. | Report; propose ≥70% only if K3 passes. |
| K3 — Routed accuracy | Correct automatically routed queries / automatically routed queries; undefined if none. | ≥90% proposed pilot target; show denominator. |
| K4 — Unknown handling | Unknown/ambiguous authored examples directed to review / 10. | Report ≥8/10 target; not estimate of live banking performance. |

These are assignment-level evidence requirements and illustrative pilot targets, not promised performance. The success of the submission is shown by reproducible results, executed checks and a justified decision even if a prototype does not exceed its target.

## Core objectives
1. Select and justify 8–12 intents; create a documented intent-to-queue mapping (fictional routing policy), profile class counts and check duplicates.
2. Train a TF-IDF + logistic regression baseline. Optionally compare a local sentence-embedding classifier; use a validation split drawn only from training.
3. Choose a confidence threshold using validation data and return a manual-review outcome below threshold; never supply banking advice or process transactions.
4. Evaluate on the untouched published test subset using macro-F1, per-class precision/recall, confusion matrix, and classified coverage; inspect at least 10 errors.
5. Package a CLI or small notebook demo accepting a query and returning intent, confidence and route/review decision. Test unknown and ambiguous inputs separately.

## Official / published dataset
[PolyAI BANKING77 (13,083 labelled banking customer-service queries, 77 intents)](https://huggingface.co/datasets/PolyAI/banking77)

CC BY 4.0; credit PolyAI and Casanueva et al., Efficient Intent Detection with Dual Sentence Encoders (2020); record any filtering.

Raw data is sourced from the provider using the acquisition instructions, not bundled in this specification repo. Use the specified manageable subset. Source metadata must be captured before analysis.

## Required artefacts (D1–D6)
- **D1:** `config/intent_map.csv`, `config/splits.csv` — intent IDs and names, queue mapping, frozen split membership.
- **D2:** `src/train.py`, `src/route.py` or equivalent — runnable classifier baseline/model, threshold, demo.
- **D3:** `evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — matched per-query evaluation, coverage/routed accuracy, per-class metrics.
- **D4:** `docs/03-validation/test_results.csv` — executed T1–T5, separate unknown case results.
- **D5:** `docs/04-handover/recommendation.md` — 5 reviewed errors, route policy, decision and limitations.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration.

See [deliverable evidence requirements](project/DELIVERABLES.md).

## Recommended stack
Python, pandas, scikit-learn, Hugging Face datasets; optional local sentence-transformers.

The core solution must be achievable without a required paid API, cloud subscription or production deployment. A local/free equivalent is acceptable. Timebox optional extensions; do not expand the scope.

## Start here
- [Business case study](project/BUSINESS_CONTEXT.md)
- [Project brief](project/PROJECT_BRIEF.md)
- [Required deliverables](project/DELIVERABLES.md)
- [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md)
- [Repository structure](project/REPOSITORY_STRUCTURE.md)
- [Data acquisition and source licence](data/README.md)
- [Solo contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

- [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md)
- [Success metrics](project/SUCCESS_METRICS.md)
- [Assessment rubric](project/ASSESSMENT_RUBRIC.md)
- [Local build guide](project/LOCAL_BUILD_GUIDE.md)
- [Data source register](data/SOURCE_REGISTER.md)

## Repository identity

Catalogue ID: `MTL-SOLO-AI-052`. Intended canonical repository name: `MTL-SOLO-AI-052-customer-enquiry-routing`. Until the GitHub repository is renamed, its current URL remains valid.

## Solo submission
This repository is the challenge specification. Create your own delivery repository named `MTL-SOLO-AI-052-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No banking transactions, live inboxes, autonomous customer advice or paid model APIs. Benchmark enquiry distributions need not represent a specific bank.

---
**Mettelo — Built for What’s Next**
