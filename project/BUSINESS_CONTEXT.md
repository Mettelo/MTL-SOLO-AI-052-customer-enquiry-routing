# Business Case Study — Intelligent Customer Enquiry Routing

## Setting
Customer support operations manager at a fictional retail bank.

A shared digital support inbox receives short queries about cards, transfers, accounts and payments. Manual routing slows responses and misdirected enquiries create rework. The manager wants a first-pass classifier with a human fallback.

The organisation and request are a realistic **fictional assignment**; do not represent it as a commissioned client engagement. The supplied dataset provenance is documented independently.

## Current challenge
Classify incoming enquiries into existing intent categories and show when a prediction should be sent for manual review.

## Stakeholder request
Which categories can be reliably routed using a lightweight model, and which require human triage?

## Evidence required
- Runnable local enquiry classifier and queue mapping.
- Evaluation report with macro-F1, confusion matrix, coverage and error examples.
- Operational routing demo and one-page handover.

## Business value and constraints
The deliverable must make the stated decision or review possible using traceable evidence. Report measured outcomes of the prototype/analysis, not invented time savings, revenue, adoption or production impact. The stakeholder has asked for a small, single-person proof, not a transformation programme. No required paid tooling.

## Scope exclusions
No banking transactions, live inboxes, autonomous customer advice or paid model APIs. Benchmark enquiry distributions need not represent a specific bank.
