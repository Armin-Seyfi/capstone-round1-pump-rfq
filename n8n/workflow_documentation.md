# Round 1 — Pump RFQ Check

This n8n prototype checks a synthetic, free-text email for a new-project centrifugal pump against a fixed technical reference. It flags gaps and drafts questions for a technical sales engineer to review before contacting the customer or preparing a supplier enquiry.

## Reproduce the sample run

1. In n8n, use **Import from File** to open [workflow.json](workflow.json).
2. In **Check RFQ with OpenAI**, select your own OpenAI API credential. Keep the API key in n8n's credential store. The configured model is `gpt-5.4-mini`.
3. Select **Execute Workflow** and open the JSON output of **Internal review**. The preloaded case is `RFQ-002` from the [synthetic RFQ dataset](../data/synthetic_pump_rfqs.csv).

## Workflow nodes

| Node | Purpose |
| --- | --- |
| Start manually | Starts one run from the n8n editor. |
| Sample RFQ | Supplies the sample ID, email subject, and body. |
| Build model request | Adds versioned reference `pump-intake-demo-v1` and requests structured results for flow rate, total dynamic head, pumped fluid, and operating fluid temperature. The email text is sent without the dataset's evaluation labels. |
| Check RFQ with OpenAI | Sends the request to Chat Completions and returns the model response and token usage. |
| Internal review | Checks that the response is complete and its evidence quotes the email. It gathers draft questions, sets the outcome, and keeps human review required. An incomplete or invalid result stops the run with an error. |

## Observed result and limits

In the recorded run for `RFQ-002`, the result was `needs_clarification`. The output preserved **18 m³/h**, identified **clean rinse water** at **35 °C**, and flagged only **total dynamic head** as missing. It drafted one question: “What is the design total dynamic head for the pump?” The API returned `gpt-5.4-mini-2026-03-17` and **638 tokens** (527 input, 111 output).

To reproduce the check, verify the four field statuses, the original flow unit, and a single question about total dynamic head. Equivalent question wording is acceptable. The run is evidence for one synthetic email. The eight held-out cases in the [data guide](../data/README.md) are reserved for evaluation. This workflow prepares an internal review only. The engineer decides readiness and handles any external communication.
