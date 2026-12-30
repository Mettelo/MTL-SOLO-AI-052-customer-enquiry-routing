# Validation and assurance

Run all tests in [acceptance criteria](../../project/ACCEPTANCE_CRITERIA.md), complete `test_results.csv` with actual results, and attach independently calculated evidence. Record evaluator, timestamp, environment, defects and retests. Do not convert NOT RUN to PASS without proof.

| Test ID | Procedure | Expected observable result |
|---|---|---|
| T1 Split | Check exact text/normalized duplicates across splits and model fit inputs. | No test used to choose intent/threshold/model; overlap audited/excluded or explicitly controlled. |
| T2 Threshold boundary | Score immediately below, equal and above frozen threshold. | Below => review; equal policy stated and reproducible. |
| T3 Blank/unknown input | Blank and 10 labelled out-of-scope examples. | Blank always reviewed/rejected; unknown results reported, no bank advice. |
| T4 Label integrity | Manually verify five predictions against official intent label map and route mapping. | All mappings consistent. |
| T5 Repeat evaluation | Re-run frozen evaluation with same code/version/seed. | Same case count, metric calculation and documented any model nondeterminism. |

Report K1–K4 per [success metrics](../../project/SUCCESS_METRICS.md).