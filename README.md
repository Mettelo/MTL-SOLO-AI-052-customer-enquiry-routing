# MTL-IND-AI-002 — Intelligent Customer Enquiry Routing

**Mettelo Individual Project** | Artificial Intelligence | Beginner–Intermediate | 7–10 days | 1 participant

## Challenge
A shared digital support inbox receives short queries about cards, transfers, accounts and payments. Manual routing slows responses and misdirected enquiries create rework. The manager wants a first-pass classifier with a human fallback.

Classify incoming enquiries into existing intent categories and show when a prediction should be sent for manual review.

## Business decision
Which categories can be reliably routed using a lightweight model, and which require human triage?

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

## Core deliverables
- Runnable local enquiry classifier and queue mapping.
- Evaluation report with macro-F1, confusion matrix, coverage and error examples.
- Operational routing demo and one-page handover.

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
- [Individual contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

## Individual submission
This repository is the challenge specification. Create your own delivery repository named `MTL-IND-AI-002-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No banking transactions, live inboxes, autonomous customer advice or paid model APIs. Benchmark enquiry distributions need not represent a specific bank.

---
**Mettelo — Built for What’s Next**
