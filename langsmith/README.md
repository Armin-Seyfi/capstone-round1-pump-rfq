# LangSmith — Round 1 monitoring evidence

## Observed trace

The n8n workflow sent one observed synthetic run to the LangSmith project `round1-pump-rfq`. The trace for `RFQ-002` shows the email, reference `pump-intake-demo-v1`, model output, and review duration. The output preserves `18 m³/h` with a quote from the email and proposes a clarification question about total dynamic head.

| Evidence | What to look for |
| --- | --- |
| [Input screenshot](rfq-002-input.png) | Synthetic RFQ email and versioned technical reference |
| [Output screenshot](rfq-002-output.png) | `needs_clarification`, question about head, and original flow evidence |
| [Metadata screenshot](rfq-002-metadata.png) | Model `gpt-5.4-mini-2026-03-17`, 638 total tokens, 1.65 s review duration, and USD 0.00089475 estimated model cost |

The duration covers the model request and internal review up to trace preparation. The estimate uses standard model token rates. It represents the model only. The trace gives a reviewer a way to match the draft question to the original email and the reference used.

## Holdout test set

[holdout_rfqs.json](holdout_rfqs.json) contains the eight synthetic holdout cases from the [RFQ dataset](../data/synthetic_pump_rfqs.csv). They cover complete requests, missing data, ambiguous units, and conflicting specifications. The screenshots record the separate development case `RFQ-002`. Holdout execution results are pending.

To run a case, paste its `inputs` object into the n8n **Sample RFQ** node and execute the workflow with tracing enabled. Compare **Internal review** with `expected_outputs`: check the overall outcome, the four field statuses, and the fields for which a question was drafted. Equivalent question wording is acceptable when it addresses the same gap and introduces no unsupported value.
