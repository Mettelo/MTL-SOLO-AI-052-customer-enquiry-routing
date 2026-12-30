# Discovery and requirements

Classify incoming enquiries into existing intent categories and show when a prediction should be sent for manual review.

Retain manual triage, pilot limited automatic routing to selected queues, or revise the classifier. Low-confidence and out-of-scope queries must route to human review.

Record source freeze, exact fields and data grain, declared scope: 8–12 declared intents from BANKING77, published train/test splits; create validation from training only; target ≥10 held-out examples per selected class if available; 10 separate authored unknown/ambiguous examples clearly labelled test fixtures.

- R1 Freeze selected intent names, label-to-queue mapping, train/validation/test IDs and class counts.
- R2 Fit majority baseline and TF-IDF logistic regression; optional embedding method, not mandatory.
- R3 Select confidence threshold only on validation; output candidate intent, confidence and queue or MANUAL_REVIEW.
- R4 Evaluate same frozen test subset for baseline/model, macro-F1, per-class recall, coverage and accuracy among routed queries; unknown test examples are separate.
- R5 Show 5 misroutes/uncertain cases (or all if fewer) and recommend a bounded routing policy.

Deliver D1 with source manifest, requirements and documented assumptions before model or implementation selection.