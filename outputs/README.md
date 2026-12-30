# Expected Outputs

- D1: `config/intent_map.csv`, `config/splits.csv` — intent IDs and names, queue mapping, frozen split membership.
- D2: `src/train.py`, `src/route.py` or equivalent — runnable classifier baseline/model, threshold, demo.
- D3: `evaluation/predictions.csv`, `outputs/metrics.csv`, `outputs/confusion_matrix.png` — matched per-query evaluation, coverage/routed accuracy, per-class metrics.
- D4: `docs/03-validation/test_results.csv` — executed T1–T5, separate unknown case results.
- D5: `docs/04-handover/recommendation.md` — 5 reviewed errors, route policy, decision and limitations.
- D6: `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration.

Do not include bulk source data or personal information. Include only actual evidence with attribution and clear links. Report failures honestly.