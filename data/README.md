# Round 1 Data — Synthetic Pump RFQs

`synthetic_pump_rfqs.csv` contains 24 fictional customer emails about a centrifugal pump for a new project. Each row represents one RFQ. The dates create four illustration weeks. The emails, dates, and distribution of gaps were designed for the classroom. Use **Synthetic demo data** on any dashboard using this file.

The technical fields were informed by the KSB pump lexicon. Public tender questions illustrate the kinds of ambiguity that motivated the examples. The email bodies were written from scratch. See [KSB operating conditions](https://www.ksb.com/en-global/centrifugal-pump-lexicon/article/operating-conditions-1117432) and the [UNOPS public tender clarification](https://www.ungm.org/Public/Notice/310734).

## Demo reference rules

The exercise checks four fields at the stated design duty. Real enquiries can require additional fields depending on the application.

| Field | What counts as present in this exercise |
| --- | --- |
| Flow rate | A stated design flow value and unit |
| Total dynamic head | A stated design head value and unit. A discharge-gauge pressure alone leaves this field missing. |
| Pumped fluid | An identified liquid or mixture. Further composition checks fall outside this exercise. |
| Fluid temperature | A stated operating liquid temperature and unit. Ambient temperature serves a different purpose. |

All values retain the units used in the email. Values for a clearly distinct alternative operating condition are allowed. The four field-status columns use `present`, `missing`, `ambiguous` (for example, a value without its unit), and `conflicting` (incompatible values for the same design duty). `passes_demo_check` means all four fields are present. Any other status gives `needs_clarification`. It is still the sales engineer's job to decide whether the enquiry is ready to send.

## Using the file

- **Tableau:** Use all 24 rows. Count RFQs by `rfq_id` and use `expected_outcome` for the percentage needing clarification. Use the four status columns to identify frequently affected fields. A single RFQ can have several field issues. The file measures no handling time, savings, or commercial outcomes.
- **n8n and LangSmith:** Use the 16 `development` cases for tuning. Reserve the eight `holdout` cases for the final demonstration check. Send only `email_subject` and `email_body`, plus the separate technical reference, to the model. Compare its four field statuses and proposed questions to the authored labels after the run. Equivalent question wording is acceptable if it addresses the same gap without inventing a value. If you tune on the holdout, designate fresh cases for the next evaluation.
- **Column guide:** `rfq_id` and `received_date` identify each case and its demo date. `data_origin` and `test_split` label the source and split. `issue_field_count` counts fields with a status other than `present`. `expected_clarification_questions` is empty for passing cases and uses ` | ` to separate questions when there are two.
