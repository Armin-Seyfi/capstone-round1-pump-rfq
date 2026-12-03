# Proof of concept — Pump RFQ check

Round 2 reuses the [Round 1 n8n workflow](../n8n/workflow.json). It checks a synthetic pump enquiry against a fixed technical reference, flags missing information and drafts a clarification question for a technical sales engineer. In the recorded sample, it identified total dynamic head as missing and asked for the design value.

To reproduce the sample, follow the [Round 1 workflow guide](../n8n/workflow_documentation.md).

The [Round 2 MVP](../mvp_documentation.md) extends this workflow with Gmail intake, a review page that shows the evidence, and engineer approval that delivers two editable drafts to the engineer's inbox.
