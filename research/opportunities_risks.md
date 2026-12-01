# Round 1 Opportunities and Risks — Pump RFQ Readiness

**Decision for Chleo:** Authorize a short discovery exercise to measure rework in new-project centrifugal-pump enquiries. Consider a limited trial if the sales engineers confirm recurring clarification work and can review the drafts within their existing workflow.

Round 1 demonstrates one task: check a free-text RFQ email against a fixed technical reference and draft clarification questions for internal review. The [sector research](sector_research.md) includes two documented clarification requests from public procurement. The [demo data](../data/README.md) contains synthetic cases that illustrate how to measure the problem. The distributor's actual workload, savings, and error rates remain open questions.

## Opportunities

| Opportunity | What to measure in discovery or a pilot |
| --- | --- |
| Identify missing, ambiguous, or conflicting information earlier | Measure the share of incoming RFQs that need clarification. Compare flags against an engineer-reviewed reference and record critical gaps missed by the workflow. |
| Spend less active time checking emails and drafting questions | Compare active minutes for similar requests under the current and assisted methods. Include reading, reviewing, correcting, and preparing the message for sending. Report elapsed time separately because customer response time can vary. |
| Make a recurring check easier to review and hand over | Ask engineers to verify flagged fields against the supporting email text and the reference. Record how often they accept, edit, or reject the draft questions. |
| Prevent gaps at intake where customers can use a form | Compare a short form or checklist with existing email intake on completion rates and effort. Trial the AI workflow on free-text emails where staff still need to interpret prose. |

## Risks and controls

| Risk and consequence | Control and verification |
| --- | --- |
| **Missed critical gap:** An incomplete request could be treated as ready for a supplier. | Compare the four field statuses with the authored labels on held-out emails. Track missed critical gaps separately and have a sales engineer confirm readiness before any external use. |
| **Invented value or wrong interpretation:** A guessed unit, confused pressure reading, or misread operating point could produce a misleading draft. | Require supporting email text for any extracted value. Preserve the stated unit and distinguish missing, ambiguous, and conflicting information. Include examples with missing units, discharge pressure alone, and distinct operating points in the test set. |
| **Wrong or outdated reference:** Applying the wrong requirements can create unnecessary questions or miss relevant ones. | Limit the demo to a single application scenario. For a live trial, assign a process owner to approve and version the reference and send other scenarios to manual review. |
| **Confidential email or unintended sending:** Real customer details could reach a public repository, a trace, or an unintended recipient. | Use synthetic inputs and traces for Round 1. Keep generated questions internal and have the engineer decide whether to send them. Before a live trial, verify the approved data path, access, and retention with IT. |
| **Poor fit in daily work:** Review effort could consume the time saved or the tool might be bypassed. | Observe engineers using the trial on eligible cases. Track actual usage, total active minutes including review, and reasons for rejection. Retain the current manual process for exceptions and tool failures. |

## Pilot decision

Have the technical sales lead agree on the baseline, the list of critical fields, and acceptance thresholds before a customer-data trial. Proceed with a limited pilot if there is recurring workload worth measuring and the held-out demo shows that identified gaps are reviewable. After the pilot, expand only if active staff time falls while critical-gap detection meets the agreed quality threshold. If the intake form resolves most of the recurring gaps with lower effort, prioritize the form.
