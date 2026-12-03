# Pump RFQ Readiness — Capstone

## Round 2 — Capstone RFQ review

Capstone helps technical sales engineers at industrial pump distributors review an incoming request for quotation (RFQ). The engineer forwards a Gmail message to Capstone, reviews the technical evidence and gaps, then approves two editable drafts delivered to their own inbox. The engineer edits and sends any external correspondence in Gmail.

### Review the submission

| Deliverable | Link |
| --- | --- |
| Final presentation | [Presentation PDF](presentation.pdf) |
| MVP demo | [Capstone RFQ video](demo/capstone-rfq-demo.mov) |
| Run the MVP | [MVP setup and reproduction guide](mvp_documentation.md) · [Demo kit with n8n export and synthetic inputs](work/bootcamp-demo-kit/) |
| Use case | [Use case definition](use_case_definition.md) |
| Proof of concept | [Round 1 workflow reuse and MVP progression](poc/poc_documentation.md) |
| Economics and risks | [ROI and risk assessment](roi_risk_assessment.md) |
| Governance | [EU AI Act assessment](compliance/eu_ai_act_compliance.md) · [GDPR documentation](compliance/gdpr_documentation.md) |
| Pilot and rollout | [Strategic deployment and commercialisation plan](strategic_plan.md) |

The demo checks a synthetic RFQ against a preloaded schema. Nilaris demonstrates schema approval separately. Connecting Capstone to the exact approved schema version is a pilot readiness milestone. See the [MVP guide](mvp_documentation.md) for what each demo proves and how to reproduce it.

## Round 1 — Pump RFQ readiness

A proof of concept for a hypothetical German distributor of industrial pumps with 50–150 employees. It helps technical sales engineers check a free-text request for quotation (RFQ) before preparing a supplier enquiry. The engineer reviews the evidence and decides which questions to send.

The prototype focuses on one new-project centrifugal-pump scenario. It compares an email with a versioned reference for flow rate, total dynamic head, pumped fluid, and operating fluid temperature. The result flags missing, ambiguous, or conflicting information and drafts clarification questions for internal review.

### Start here

| To review | Where to go |
| --- | --- |
| Sector evidence, scope, and use cases | [Sector research](research/sector_research.md) · [Opportunities and risks](research/opportunities_risks.md) · [Use cases](research/use_cases.md) |
| The data and how it was labelled | [Synthetic RFQ CSV](data/synthetic_pump_rfqs.csv) · [Data guide](data/README.md) |
| The Tableau dashboard | Open `dashboard/dashboard.twbx` · [Dashboard guide](dashboard/dashboard_documentation.md) |
| The n8n workflow and its execution notes | [Workflow JSON](n8n/workflow.json) · [Workflow guide](n8n/workflow_documentation.md) |
| LangSmith evidence and held-out examples | [Trace evidence](langsmith/README.md) · [Holdout test set](langsmith/holdout_rfqs.json) |
| Estimated cost and decision gates | [Cost analysis](cost_estimation/cost_analysis.md) · [Timeline estimate](cost_estimation/timeline_estimate.md) |

### Run the demo

1. Import [workflow.json](n8n/workflow.json) into n8n. Open **Check RFQ with OpenAI** and select your OpenAI API credential.
2. Select **Execute Workflow** and open **Internal review**. The preloaded synthetic sample is `RFQ-002`.
3. Check for `needs_clarification`, the original `18 m³/h` flow evidence, and one question about total dynamic head. The [workflow guide](n8n/workflow_documentation.md) explains the nodes and expected result.

The workflow runs in n8n. API keys belong in the n8n credential store. The optional tracing variant uses a separate LangSmith credential. Python packages are unnecessary for this submission.

### What the evidence supports

- **Tableau:** 16 of 24 synthetic RFQs (66.7%) need clarification under the demo rules. Fluid temperature is the most frequently flagged field in that sample.
- **LangSmith:** The observed trace for `RFQ-002` shows the input, output, 1.65 s review duration, 638 tokens, and an estimated model cost of USD 0.00089475.
- **Validation status:** The holdout file contains eight independent examples with expected outputs. Results for that set are pending. A client pilot would measure handling time and critical-gap detection on eligible cases.
