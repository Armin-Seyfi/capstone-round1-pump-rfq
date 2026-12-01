# Pump RFQ Readiness — Capstone Round 1

A proof of concept for a hypothetical German distributor of industrial pumps with 50–150 employees. It helps technical sales engineers check a free-text request for quotation (RFQ) before preparing a supplier enquiry. The engineer reviews the evidence and decides which questions to send.

The prototype focuses on one new-project centrifugal-pump scenario. It compares an email with a versioned reference for flow rate, total dynamic head, pumped fluid, and operating fluid temperature. The result flags missing, ambiguous, or conflicting information and drafts clarification questions for internal review.

## Start here

| To review | Where to go |
| --- | --- |
| Sector evidence, scope, and use cases | [Sector research](research/sector_research.md) · [Opportunities and risks](research/opportunities_risks.md) · [Use cases](research/use_cases.md) |
| The data and how it was labelled | [Synthetic RFQ CSV](data/synthetic_pump_rfqs.csv) · [Data guide](data/README.md) |
| The Tableau dashboard | Open `dashboard/dashboard.twbx` · [Dashboard guide](dashboard/dashboard_documentation.md) |
| The n8n workflow and its execution notes | [Workflow JSON](n8n/workflow.json) · [Workflow guide](n8n/workflow_documentation.md) |
| LangSmith evidence and held-out examples | [Trace evidence](langsmith/README.md) · [Holdout test set](langsmith/holdout_rfqs.json) |
| Estimated cost and decision gates | [Cost analysis](cost_estimation/cost_analysis.md) · [Timeline estimate](cost_estimation/timeline_estimate.md) |

## Run the demo

1. Import [workflow.json](n8n/workflow.json) into n8n. Open **Check RFQ with OpenAI** and select your OpenAI API credential.
2. Select **Execute Workflow** and open **Internal review**. The preloaded synthetic sample is `RFQ-002`.
3. Check for `needs_clarification`, the original `18 m³/h` flow evidence, and one question about total dynamic head. The [workflow guide](n8n/workflow_documentation.md) explains the nodes and expected result.

The workflow runs in n8n. API keys belong in the n8n credential store. The optional tracing variant uses a separate LangSmith credential. Python packages are unnecessary for this submission.

## What the evidence supports

- **Tableau:** 16 of 24 synthetic RFQs (66.7%) need clarification under the demo rules. Fluid temperature is the most frequently flagged field in that sample.
- **LangSmith:** The observed trace for `RFQ-002` shows the input, output, 1.65 s review duration, 638 tokens, and an estimated model cost of USD 0.00089475.
- **Validation status:** The holdout file contains eight independent examples with expected outputs. Results for that set are pending. A client pilot would measure handling time and critical-gap detection on eligible cases.
