# Round 2 Use Case Definition — Industrial Pump RFQ Readiness

**Scope update — 3 December 2026**

## Business problem and company profile

The scenario is a hypothetical German industrial-equipment distributor with 50–150 employees, in the course's medium-size category. When an incomplete request for quotation (RFQ) arrives, a technical sales engineer must identify which specifications are known, which ones are missing, and which questions should go back to the customer before or alongside an initial supplier enquiry. The same team also maintains the technical references that determine which information to ask for. Finding requirements in historical datasheets and checking incoming RFQs against them are separate tasks in the proposed current-state workflow. Their frequency and handling time will be measured in discovery. [Round 1 sector research](research/sector_research.md)

## Proposed solution and system type

This is an **AI-assisted decision-support workflow with expert review**. It has two demonstrable parts.

| Part | Workflow and outcome |
| --- | --- |
| **Nilaris — build the technical reference** | The workflow uses selected historical datasheets from a designated Google Drive source to propose technical fields with supporting sources. The engineer examines the evidence, edits or rejects suggestions, approves the whole schema version, and confirms the pump type's place in the product map. The approved version can be reopened and exported with the map to Excel. |
| **Capstone — qualify an incoming RFQ** | The engineer forwards a customer RFQ from Gmail to a dedicated Capstone mailbox. An n8n workflow reads the message automatically, processes the table in the email body, and compares it with a stored schema. The review page shows available information, gaps, and supporting evidence. It prepares two drafts: a request to the customer for missing information, and an initial supplier enquiry that identifies the outstanding items to be completed later. |

**Approval and delivery.** Clicking Approve in Capstone delivers the two drafts as separate emails to the engineer's own inbox. The engineer edits them in Gmail and personally sends the external messages to the customer and supplier. The supplier draft is explicitly preliminary. The engineer decides whether to proceed with the information available.

## Stakeholders

| Stakeholder | Interest and responsibility |
| --- | --- |
| Technical sales engineer | Reviews source evidence, approves the schema, checks and edits the drafts, and controls external sending. |
| Technical sales lead | Owns the reference, agrees which fields and gaps are critical, and reviews pilot quality and workload. |
| Chleo, CEO | Sponsors a narrowly scoped trial and uses quality and time measures to judge the business case. |
| Customer and supplier | The customer receives targeted clarification questions. The supplier receives known specifications and an explicit list of outstanding items. |
| IT and data-protection reviewers | Review mailbox access, processing and storage, recipients, and handling of emails, documents and execution logs before a client-data pilot. |

## Success criteria

| Proposed outcome | How to measure it |
| --- | --- |
| **Schema traceability and export consistency** | In the selected synthetic case, open the supporting passage for the critical field. Edit its label, approve the schema and compare both the approved version ID and edited label in the reopened record and Excel. Expect two matching export checks out of two. |
| **RFQ evidence and gap quality** | Use a synthetic RFQ with an agreed set of present and missing critical fields. Compare the result against the reference set. Expect zero missed critical gaps in the selected case, source evidence for each selected finding marked present, and a traceable schema requirement for each selected gap. The absence of information may be explained by the material reviewed. |
| **Draft delivery and human control** | Approve the reviewed RFQ and check that exactly two messages reach the engineer's inbox. Confirm that the customer draft asks for the missing details and that relevant open items are marked as pending in the supplier draft. Check that the workflow sends neither message to an external party. |
| **Pilot value** | Compare median active minutes per approved schema and elapsed time from RFQ receipt to a supplier draft the engineer considers ready to send. Include the engineer's checks and edits. Measure supplier response separately. Agree the improvement and quality thresholds after recording the manual baseline. |

## Demonstration scope and evidence status

**Round 2 demonstration.** The Bootcamp Nilaris demo uses synthetic datasheets and simulated model responses for the connected approval-to-Excel run. In a separate accepted M9 run on 3 December 2026, a different Nilaris build used live Google Drive intake and six real OpenAI extraction responses through Excel. The M9 run provides live-model evidence. The reproducible Bootcamp run demonstrates the workflow on synthetic data.

**Capstone execution evidence.** The recorded Gmail check for `CAP-DEMO-001` confirmed delivery of both drafts to the engineer's inbox after approval. The live result also left `Pump type` unresolved, in addition to the two gaps expected in the controlled example. The cause was outside the delivery evidence check. The demo uses preloaded reference schemas and has no direct connection to the Nilaris approval database. [MVP reproduction and evidence](mvp_documentation.md)

**Target product workflow.** Capstone should read the specific approved schema version published by Nilaris and record that version with the RFQ assessment. This connection is the next integration step. Supplier-offer evaluation, final pricing or quotation, ERP write-back, and scanned-document OCR are outside the current demonstration.

## Evolution from Round 1

The sector, company size, and goal of improving pump RFQ readiness carry over. Round 1 checked a new email against a fixed technical reference and drafted clarification questions. Round 2 demonstrates creating and approving that kind of reference in Nilaris, and separately using stored references in Capstone to check an incoming RFQ, show evidence and prepare both follow-up drafts. [Round 1 use cases](research/use_cases.md) · [Round 1 POC](n8n/workflow_documentation.md)
