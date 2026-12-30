# Project Brief — MTL-IND-AI-002

## 1. Business context
A shared digital support inbox receives short queries about cards, transfers, accounts and payments. Manual routing slows responses and misdirected enquiries create rework. The manager wants a first-pass classifier with a human fallback.

## 2. Problem statement
Classify incoming enquiries into existing intent categories and show when a prediction should be sent for manual review.

## 3. Primary user and decision
Customer support operations manager at a fictional retail bank.

Which categories can be reliably routed using a lightweight model, and which require human triage?

## 4. Data scope and grain
PolyAI BANKING77 (13,083 labelled banking customer-service queries, 77 intents) — [source](https://huggingface.co/datasets/PolyAI/banking77).

Download Parquet train/test files from the Files tab or use `datasets.load_dataset("PolyAI/banking77")`. Use the published train/test split. Choose 8–12 distinct intents with enough cases in both splits; freeze names before evaluation; retain the official test labels for evaluation, not training.

text (enquiry), label (integer intent mapped using dataset feature names); split. Intent names are from the dataset, not invented departments.

## 5. Required work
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

## 6. Technology and delivery constraints
Python, pandas, scikit-learn, Hugging Face datasets; optional local sentence-transformers. Use free/local tooling for the core. Record versions and local setup instructions, keep raw inputs unchanged, make configuration portable and limit data to the specified scope. Explain any deviations before interpreting results.

## 7. Out of scope
No banking transactions, live inboxes, autonomous customer advice or paid model APIs. Benchmark enquiry distributions need not represent a specific bank.

## 8. Definition of success
- Official test set is not used to select models or thresholds; report class counts.
- Predictions map to documented categories; uncertain/unsupported inputs can be reviewed.
- Macro-F1 and coverage are reported with test denominators; no claim of production reliability.
- No real customer data, secrets or external account actions.
A new reviewer can follow your instructions to obtain the same permitted data/subset, reproduce the evidence and understand its relevance to the decision. See [acceptance criteria](ACCEPTANCE_CRITERIA.md).

## 9. Suggested timeline
Days 1–2: source and discovery; days 3–5: implementation; days 6–8: validation and analysis; remaining time: documentation and submission. Keep total effort within 7–10 days.
