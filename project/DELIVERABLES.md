# Required Deliverables

## D1 — Source assessment and problem framing
Complete `docs/01-discovery/README.md` with the problem, stakeholder decision, source provenance, grain, selected scope, field mapping, baseline/metrics and assumptions. Record source snapshot and licence in `data/metadata/SOURCE_MANIFEST.md`.

## D2 — Core implementation
- **D2.1:** Runnable local enquiry classifier and queue mapping.
- **D2.2:** Evaluation report with macro-F1, confusion matrix, coverage and error examples.
- **D2.3:** Operational routing demo and one-page handover.

Implementation files go in `src/`, `analysis/` or `outputs/` as appropriate. Preserve reproducible setup/run instructions and configuration in `docs/02-implementation/README.md`. Do not provide screenshots alone where executable code or an editable BI file is relevant.

## D3 — Testing, validation and evidence
- Official test set is not used to select models or thresholds; report class counts.
- Predictions map to documented categories; uncertain/unsupported inputs can be reviewed.
- Macro-F1 and coverage are reported with test denominators; no claim of production reliability.
- No real customer data, secrets or external account actions.

Place test code or validation queries in `tests/` where appropriate. Document checks, expected vs actual results, pass/fail status, evidence links and limitations in `docs/03-validation/README.md`. Never fabricate results.

## D4 — Handover and decision recommendation
Summarise the answer to: Which categories can be reliably routed using a lightweight model, and which require human triage?

Provide a concise decision-focused handover in `docs/04-handover/README.md`: 2–3 supported findings, actions/next questions, known risks, setup and reproducibility instructions. For BI include the native report file if shareable and screenshots/export; for engineering and AI include runnable code and evaluation outputs.

## D5 — Final individual submission
Complete `submission/FINAL_SUBMISSION.md`, record meaningful Git history and tag the delivered version. Submit the repository URL with reviewer access.
