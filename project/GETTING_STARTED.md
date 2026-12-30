# Getting started — Intelligent Customer Enquiry Routing

This guide is designed for a participant who has completed a course or bootcamp and is starting their first independently delivered professional project. It provides a path, not a completed solution.

## Before you start

- Read the [main README](../README.md) and [business case](BUSINESS_CONTEXT.md).
- Basic prerequisites: familiarity with files, Git/GitHub, and the tools named below. It is fine to learn one unfamiliar tool during the assignment.
- Create your own delivery repository; preserve the specification and document the master commit you used. Keep data local and never publish secrets.
- Python, pandas, datasets and scikit-learn. No LLM API is necessary.
- For Python work, create an isolated environment (`python -m venv .venv`); activate it on your OS, install the packages your chosen method requires and record tested versions in `requirements.txt` or equivalent. For GUI tools, record product/version and save an editable project file.
- Learning references: [Scikit-learn text feature extraction](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction) · [Classification metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics).

## Milestone 1 — First working session (30–90 minutes, excluding large downloads/installation)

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

1. Confirm your file can be opened (or queried) and inspect the first few rows or records.
2. Write down the field names, units, source date, data grain and apparent quality issues. Record source provenance in the [data source documentation](../data/README.md).
3. Confirm your first checkpoint: **You can print a real enquiry, its intent name and label ID, and produce a table of selected intent sizes.** If this fails, resolve it before building.

## Milestone 2 — Decide the scope and success measures (day 1–2)

Write `docs/01-discovery/requirements.md` in your own repository. In plain language, record the decision, stakeholder, scope, inputs, outputs and how you will verify them.

- Decision: Retain manual triage, pilot limited automatic routing to selected queues, or revise the classifier. Low-confidence and out-of-scope queries must route to human review.
- Bounded scope: 8–12 declared intents from BANKING77, published train/test splits; create validation from training only; target ≥10 held-out examples per selected class if available; 10 separate authored unknown/ambiguous examples clearly labelled test fixtures.
- Required questions:
  - Which enquiry types are most often confused?
  - How many queries can be automatically routed, and how many of those are routed correctly?
  - Can a confidence-based human-review route handle unfamiliar or ambiguous queries?
- Record KPI definitions before analysis, using [success metrics](SUCCESS_METRICS.md). Freeze sample/split choices before scoring where applicable.

## Milestone 3 — Build and investigate (days 2–5, extend within timebox if needed)

### Step 1: Explore the data
Count enquiries per intent, read examples and freeze the selection. Inspect training and test sizes; do not use test labels to tune.

### Step 2: Build a baseline
Predict the most frequent training intent, then build a TF-IDF plus logistic-regression classifier or comparable free method.

### Step 3: Create routing logic
Choose a confidence threshold using validation data only. Map high-confidence predictions to queues and everything uncertain to review.

Save reproducible code, queries or editable report files and intermediate evidence. Keep a short log of decisions and issues; don't copy an existing fully completed solution.

## Milestone 4 — Validate the result (days 5–7)

Run both methods on the same test enquiries; report macro-F1, accuracy, per-class confusion, coverage and routed accuracy. Test the ten unknown fixtures separately.

Run and record these project-specific checks:

- **T1 Split:** Check exact text/normalized duplicates across splits and model fit inputs. Expected: No test used to choose intent/threshold/model; overlap audited/excluded or explicitly controlled.
- **T2 Threshold boundary:** Score immediately below, equal and above frozen threshold. Expected: Below => review; equal policy stated and reproducible.
- **T3 Blank/unknown input:** Blank and 10 labelled out-of-scope examples. Expected: Blank always reviewed/rejected; unknown results reported, no bank advice.
- **T4 Label integrity:** Manually verify five predictions against official intent label map and route mapping. Expected: All mappings consistent.
- **T5 Repeat evaluation:** Re-run frozen evaluation with same code/version/seed. Expected: Same case count, metric calculation and documented any model nondeterminism.

A failure is a finding, not something to hide. Record exact observations, remediation and retest or mark the check blocked with an explanation. Keep source facts, fixtures and assumptions visibly separate.

## Milestone 5 — Communicate and submit (final days)

Review up to ten misroutes (all if fewer; highlight five where available) and recommend a supervised pilot or revision.

- D1: `config/intent_map.csv`, `config/splits.csv` — intent IDs and names, queue mapping, frozen split membership.
- D2: `src/train.py`, `src/route.py` or equivalent — runnable classifier baseline/model, threshold, demo.
- D3: `evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — matched per-query evaluation, coverage/routed accuracy, per-class metrics.
- D4: `docs/03-validation/test_results.csv` — executed T1–T5, separate unknown case results.
- D5: `docs/04-handover/recommendation.md` — 5 reviewed errors, route policy, decision and limitations.
- D6: complete the final submission and contribution record, with reviewer access.

Re-run from your documented setup, confirm links open, and apply the [assessment rubric](ASSESSMENT_RUBRIC.md). Submit following the [submission guide](../submission/SUBMISSION_GUIDE.md).

## Common difficulties

If an intent has very few test cases, choose another before freezing the scope or report the shortage. Never mix validation and test data; unknown authored examples are fixtures, not estimates of real traffic.

If a publisher changes a download, document the original link, observed change and approved alternative before continuing. The source links are provider pointers, not a guarantee that every environment can download or restore the data. Do not manufacture missing source records.

## Worked interpretation (illustrative, not project output)

If 80/100 queries are automatically routed and 74 are correct, coverage=80%, routed accuracy=92.5%; 20 go to review. Report accuracy before abstention separately.

Your submission should contain your own observed values and a clear decision based on them.
