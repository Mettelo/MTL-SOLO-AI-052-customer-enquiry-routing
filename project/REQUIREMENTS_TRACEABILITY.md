# Requirements traceability

| Requirement (MUST) | Deliverable | Acceptance gate | Domain test / evidence |
|---|---|---|---|
| R1 Freeze selected intent names, label-to-queue mapping, train/validation/test IDs and class counts. | D1 | AC1 | T1 plus observed result |
| R2 Fit majority baseline and TF-IDF logistic regression; optional embedding method, not mandatory. | D2 | AC2 | T2 plus observed result |
| R3 Select confidence threshold only on validation; output candidate intent, confidence and queue or MANUAL_REVIEW. | D2 | AC2 | T3 plus observed result |
| R4 Evaluate same frozen test subset for baseline/model, macro-F1, per-class recall, coverage and accuracy among routed queries; unknown test examples are separate. | D3 | AC3 | T4 plus observed result |
| R5 Show 5 misroutes/uncertain cases (or all if fewer) and recommend a bounded routing policy. | D5 | AC5 | T5 plus observed result |

D4 must include all T1–T5 executed evidence, D6 indexes final commit and reviewer access. Add any approved deviation and affected metrics, artefacts and tests.