# Local build and reproducibility guide

## Recommended workflow
Obtain published train/test via Hugging Face datasets and read ClassLabel names; never use label integers as department names. Use Python virtual environment with pandas, datasets, scikit-learn; freeze vectorizer/parameters on training and validation only. Provide train, route, evaluate and clean run commands. A local CLI works; no paid service.

## A practical two-week schedule
Day 1–2: verify source terms, record source freeze, profile and approve fixed scope. Day 3–5: implement R2–R3 and verify core artefact. Day 6–8: evaluate/validate T1–T5, reconcile K1–K4; remaining days: fix critical defects, clean rerun and complete sponsor recommendation. No new infrastructure requirements.

## Participant run contract
Record OS, local hardware where relevant, Python/runtime and exact dependency versions after testing (do not fabricate version pins). In your delivery README document exact commands or GUI steps for source acquire/restore, setup, transform/train/load, produce outputs, test/reconcile and reproduce/refresh. If script-based, include a command that runs the core task from the approved input/config and a separate evaluation/check command. Free equivalents allowed if all evidence reproduced.

## Output contract
`evaluation/predictions.csv`: query_id, split, method, truth_intent, predicted_intent, score, route, review_reason, correct; keep truth separate from runtime. `outputs/routing_demo.csv`: query_id, candidate_intent, score, queue, review_required.

## Recovery
Missing input or incompatible schema: fail visibly, record error, recheck source and approved fallback. Do not overwrite raw files. Fix calculation/validation defects and rerun affected output. For model projects do not tune on held-out results; if changes follow review, declare post-test revision and new evaluation as appropriate. Record runtime actually observed, not promised service levels.