# Intelligent Customer Enquiry Routing

**MTL-SOLO-AI-052 · Mettelo Solo Project · Artificial Intelligence · Beginner–Intermediate · 7–10 days · One participant**

## 1. What you are building

A shared digital support inbox receives short queries about cards, transfers, accounts and payments. Manual routing slows responses and misdirected enquiries create rework. The manager wants a first-pass classifier with a human fallback.

Your task: **Classify incoming enquiries into existing intent categories and show when a prediction should be sent for manual review.**

**Who needs your work?** Customer support operations manager at a fictional retail bank. At the end, your evidence should help them answer: Which categories can be reliably routed using a lightweight model, and which require human triage?

This is a bounded, simulated professional assignment using published data. You are not expected to build a production system, and you do not need a team or a paid service.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Train Parquet (295 kB)](https://huggingface.co/datasets/PolyAI/banking77/resolve/8eed2b348ec07d40ffbe91dcc4718e2f0f977714/data/train-00000-of-00001.parquet?download=true)
- [Test Parquet (93 kB)](https://huggingface.co/datasets/PolyAI/banking77/resolve/8eed2b348ec07d40ffbe91dcc4718e2f0f977714/data/test-00000-of-00001.parquet?download=true)

**No Hugging Face login/download button required:** use direct [original train CSV](https://raw.githubusercontent.com/PolyAI-LDN/task-specific-datasets/master/banking_data/train.csv) and [original test CSV](https://raw.githubusercontent.com/PolyAI-LDN/task-specific-datasets/master/banking_data/test.csv), or the [existing Mettelo ZIP](data/raw/banking77_complete.zip) after checking provenance.



**Dataset:** [PolyAI BANKING77 (13,083 labelled banking customer-service queries, 77 intents)](https://huggingface.co/datasets/PolyAI/banking77).

1. Open [BANKING77](https://huggingface.co/datasets/PolyAI/banking77) and read the dataset card. Download the published train/test files via **Files and versions**, or load them in Python:
   ```python
   from datasets import load_dataset
   ds = load_dataset("PolyAI/banking77")
   print(ds["train"].features)
   print(ds["train"].features["label"].names)
   print(ds["train"][0])
   ```
2. Choose 8–12 relevant intent labels and write the exact IDs and human-readable names to `config/intent_map.csv`. Review example utterances and map each intent to a fictional support queue.
3. Retain the published test split untouched. Create validation only from training data. Aim for at least 10 held-out rows per chosen intent if available; write ten separate unknown/ambiguous test fixtures.

**What to look for:** text (enquiry), label (integer intent mapped using dataset feature names); split. Intent names are from the dataset, not invented departments.

**Data scope:** 8–12 declared intents from BANKING77, published train/test splits; create validation from training only; target ≥10 held-out examples per selected class if available; 10 separate authored unknown/ambiguous examples clearly labelled test fixtures.

**Licence and attribution:** CC BY 4.0; credit PolyAI and Casanueva et al., Efficient Intent Detection with Dual Sentence Encoders (2020); record any filtering. Record the exact file, version, acquisition date, licence, hash where applicable and original source in your source manifest. Keep raw files locally; do not automatically publish them. See the [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md).

## 3. Questions your work must answer

1. Which enquiry types are most often confused?
2. How many queries can be automatically routed, and how many of those are routed correctly?
3. Can a confidence-based human-review route handle unfamiliar or ambiguous queries?

These questions guide the analysis or build; the final recommendation should answer each with measured evidence, not assumed results.

## 4. How to complete the project

| Stage | What to do |
|---|---|
| 1. Explore the data | Count enquiries per intent, read examples and freeze the selection. Inspect training and test sizes; do not use test labels to tune. |
| 2. Build a baseline | Predict the most frequent training intent, then build a TF-IDF plus logistic-regression classifier or comparable free method. |
| 3. Create routing logic | Choose a confidence threshold using validation data only. Map high-confidence predictions to queues and everything uncertain to review. |
| 4. Evaluate | Run both methods on the same test enquiries; report macro-F1, accuracy, per-class confusion, coverage and routed accuracy. Test the ten unknown fixtures separately. |
| 5. Recommend | Review up to ten misroutes (all if fewer; highlight five where available) and recommend a supervised pilot or revision. |

**First checkpoint:** You can print a real enquiry, its intent name and label ID, and produce a table of selected intent sizes.

**Tools:** Python, pandas, datasets and scikit-learn. No LLM API is necessary. If you are new to the tools, start with the [guided walkthrough](project/GETTING_STARTED.md), which includes setup, checkpoints and troubleshooting. Learn the relevant concepts using [Scikit-learn text feature extraction](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction) · [Classification metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics).

## 5. What you must submit

- **D1:** `config/intent_map.csv`, `config/splits.csv` — intent IDs and names, queue mapping, frozen split membership.
- **D2:** `src/train.py`, `src/route.py` or equivalent — runnable classifier baseline/model, threshold, demo.
- **D3:** `evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — matched per-query evaluation, coverage/routed accuracy, per-class metrics.
- **D4:** `docs/03-validation/test_results.csv` — executed T1–T5, separate unknown case results.
- **D5:** `docs/04-handover/recommendation.md` — 5 reviewed errors, route policy, decision and limitations.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, evidence links, run instructions and assistance disclosure.

The [deliverables guide](project/DELIVERABLES.md) specifies the contents and evidence required for each deliverable. An editable report or runnable code is required where specified; screenshots alone are not enough.

## 6. How you know you have finished

- Official test set is not used to select models or thresholds; report class counts.
- Predictions map to documented categories; uncertain/unsupported inputs can be reviewed.
- Macro-F1 and coverage are reported with test denominators; no claim of production reliability.
- No real customer data, secrets or external account actions.
- All five specified validation tests have recorded results (pass, fail or blocked with evidence).
- All required metrics have measured values and denominators, and the recommendation follows the evidence.
- Another person can reproduce the work from your instructions.

**Metrics to report:** Macro-F1; Automatic coverage; Routed accuracy; Unknown handling. See [success metrics and targets](project/SUCCESS_METRICS.md) for exact formulas and proposed decision thresholds. A model that misses a proposed target can still be a good submission if evidence is honest and the decision is justified; do not invent results.

**Illustrative example (not actual data):** If 80/100 queries are automatically routed and 74 are correct, coverage=80%, routed accuracy=92.5%; 20 go to review. Report accuracy before abstention separately.

## 7. Where to find the detailed instructions

| Read when | Document |
|---|---|
| Before you begin | [Guided walkthrough](project/GETTING_STARTED.md) • [Business case study](project/BUSINESS_CONTEXT.md) |
| Planning your work | [Project brief](project/PROJECT_BRIEF.md) • [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md) • [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Building | [Local build guide](project/LOCAL_BUILD_GUIDE.md) • [Deliverables](project/DELIVERABLES.md) |
| Testing your work | [Success metrics](project/SUCCESS_METRICS.md) • [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) |
| Before submitting | [Assessment rubric](project/ASSESSMENT_RUBRIC.md) • [Submission guide](submission/SUBMISSION_GUIDE.md) |

## 8. Submit your own work

This is the master challenge repository. Create your own delivery repository named `MTL-SOLO-AI-052-<your-handle>` (or equivalent), follow the repository structure, invite your designated Mettelo reviewer, complete the [final submission template](submission/FINAL_SUBMISSION.md), tag `v1.0-mettelo-submission` and submit its URL. Follow the [solo contribution standard](CONTRIBUTIONS.md); declare assistance and do not commit credentials, environments or large raw files.

**Scope boundary:** No banking transactions, live inboxes, autonomous customer advice or paid model APIs. Benchmark enquiry distributions need not represent a specific bank.

---
**Mettelo — Built for What’s Next**
