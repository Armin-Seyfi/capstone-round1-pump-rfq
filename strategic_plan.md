# Round 2 Strategic Deployment and Commercialisation Plan — Nilaris and Capstone RFQ Review

**Decision for Chleo** · Approve preparation for a four-week pilot with one pump family, one approved Gmail intake route and two trained technical sales reviewers. Start the pilot after the team verifies that Capstone reads the exact schema version approved in Nilaris, and after IT and privacy approve the environment for pilot data. Use the pilot results to decide whether to deploy the same workflow to the wider technical sales team. [Use case definition](use_case_definition.md)

## 1. Deployment roadmap

**Evidence at submission.** Nilaris and Capstone have been demonstrated separately. Nilaris has an approval-to-Excel replay with simulated model responses and a separate accepted live-model run through Excel. The Capstone demo uses a stored reference and delivered two draft messages to the engineer's Gmail inbox after approval. An additional pump type field remained unresolved in the live demo and should be investigated as part of the pilot test design. The connection to Nilaris's approved-version database is the next integration milestone. [MVP documentation](mvp_documentation.md)

| Phase and indicative duration | Milestones | Owner and exit evidence |
| --- | --- | --- |
| **POC and integration readiness · 2–3 weeks** | Retain the recorded component evidence. Connect Capstone to the approved version, record the version with each RFQ and exercise the complete path on synthetic or otherwise authorised samples. Test failure and fallback before processing pilot RFQs. | Engineering and technical sales lead verify a version match from Nilaris to the Capstone case, source evidence and the two internal deliveries. IT and privacy sign off access, provider/data flow, retention and deletion for the intended environment. |
| **Limited pilot · 4 weeks** | Week 1 records the manual baseline and trains both reviewers. Weeks 2–3 run eligible cases through the assisted flow and compare them with comparable manual cases. Week 4 reviews exceptions, adoption, quality, operating costs and the updated business case. | Technical sales lead runs the comparison. Reviewers verify findings and edit and send drafts in Gmail. Chleo decides whether to deploy, extend the limited pilot, redesign or stop. |
| **Full deployment within the first agreed scope · 2–3 weeks, conditional** | Give the named technical sales team access for the pilot pump family. Hand over intake ownership, schema maintenance, monitoring, recovery and support. Review results weekly in the first month after rollout. | Process owner accepts handover. A second operator runs a case and recovers a sample failure from the guide. IT verifies rollback and Chleo approves the updated economics and operating budget. |

**Indicative calendar** · 6–7 weeks from preparation to the pilot decision and 8–10 weeks through rollout if approved. The estimate assumes available engineering and reviewers, authorised samples, timely IT decisions and reuse of the demo components. Readiness issues or insufficient pilot volume can move the decision date. Supplier-offer evaluation, final quotation, unattended external sending and ERP integration are outside this first deployment. [Risk and cost model](roi_risk_assessment.md)

## 2. KPIs and decision to deploy

Proposed thresholds below are starting points. The sponsor and the technical sales lead agree final thresholds and the payback window before the pilot. Use representative and exception cases, and document the independent engineer's reference answers. Report denominators alongside rates and test results.

| Phase and measure | Proposed acceptance evidence |
| --- | --- |
| **Readiness · version, evidence and recovery** | Reopen one approved schema and verify its version ID and edited label in Excel. Forward a test RFQ and verify that the same approved version ID is recorded in Capstone. Test a wrong or unavailable version, ambiguous pump type, partial delivery and the manual fallback. |
| **Pilot · schema quality** | In checked approvals, critical values have verifiable source evidence and zero unresolved critical discrepancies. Every sampled Excel export matches the approved record. Aim for 10 comparable schema jobs across both methods where workload permits. Mark the evidence insufficient if the sample is too small to estimate schema effort credibly. |
| **Pilot · RFQ quality and delivery** | Aim to evaluate 30 comparable RFQs across the manual and assisted methods, plus designated failure cases. On the checked assisted cases, require zero missed critical gaps, source evidence for critical findings marked present, and traceability from each critical gap to its applicable requirement. Each approved case in the sample has two distinct internal draft deliveries before release to the customer or supplier. Any partial delivery is visible and resolved through the documented process, with no autonomous external send. |
| **Pilot · adoption and effort** | Use provisional assisted-completion targets of 75% of eligible schema jobs and 65% of eligible RFQs, in line with base ROI assumptions. Log active minutes for review, corrections, recovery and fallback. Measure elapsed RFQ receipt to supplier-draft readiness separately. |
| **Pilot · economics** | Recalculate all three scenarios using observed eligible volume, assisted completion, loaded labour, release effort and actual running costs. Under the current base assumptions, break-even is month 13. A 12-month payback needs 68 assisted RFQs/month at 12 minutes released per RFQ, conditional on €975/month of schema capacity value. Compare against the sponsor's agreed window and test the result with reduced schema benefit. |
| **Rollout · stability and ownership** | Track time, quality failures, version mismatches, partial/duplicate deliveries and fallback weekly in the first month. Resolve critical failures before expanding scope. Test that the second operator can reproduce the manual fallback and that the process owner can suspend assisted intake. |

**Decision gate.** Deploy within the first scope when the quality and adoption gates pass, evidence supports the agreed payback window, the IT/privacy release checks close and a named support owner accepts handover. Extend the limited trial with a specific measurement question if volume is insufficient. Pause assisted intake and switch to the manual Gmail workflow after a critical quality, version or unauthorised-delivery failure until its cause is verified and fixed. Redesign or stop if the measured benefit cannot justify ongoing support and integration. [ROI and risk assessment](roi_risk_assessment.md) · [EU AI Act assessment](compliance/eu_ai_act_compliance.md) · [GDPR assessment](compliance/gdpr_documentation.md)

## 3. Stakeholder communication

| When | Who and what |
| --- | --- |
| Readiness review | Engineering shows the schema version match, data path and failure tests. The sales lead confirms the eligible workflow. IT and privacy record release decisions and owners. |
| Pilot kickoff | Chleo and the sales lead agree the scope, acceptance gates, roles and review dates. Both reviewers practise checking evidence, confirming open items and deciding whether to send each draft. |
| Weekly pilot review | Reviewers share one useful case and one correction. The sales lead reports workload, adoption, time and critical misses. Engineering reports retries and delivery exceptions. IT handles access or privacy incidents with the relevant owners. |
| Week 4 decision | Give Chleo actual volume and effort, quality by sample, updated payback, remaining issues and a recommendation to deploy, extend, redesign or stop. |
| Rollout and support | Train the wider team. Publish the release, support owner, escalation channel and fallback steps. Confirm who approves and revises each schema version. |

## 4. Go-to-market and commercialisation

**Buyer and problem hypothesis.** Start with medium-sized DACH industrial distributors that repeatedly review incoming pump RFQs and can supply approved historical datasheets and representative cases. The head of technical sales is the likely champion, with the managing director or operations lead as potential budget owner. IT and privacy participate in onboarding. In discovery, have the buyer show the last RFQ with missing information, the manual work it created, and how often the same gaps recur. Confirm the need to create or revise schemas as well as the volume of incoming RFQs.

**Channel and offer.** Use warm introductions through industrial networks, targeted conversations with technical sales leads and referrals from integration partners. Demonstrate two related tasks using synthetic examples: expert approval of a source-backed schema and review of an incoming RFQ with internal delivery of the two editable drafts. The proposition to validate is earlier initiation of supplier enquiry with open items visible, source evidence available and the engineer retaining control of what goes out.

| Commercial stage | What the customer buys | Delivery and pricing basis |
| --- | --- | --- |
| Fixed-scope paid pilot | One pump family, one intake route, two reviewers, an approved schema, an end-to-end RFQ check, baseline and assisted results, and a decision brief | Quote a fixed fee with acceptance criteria, authorised data, exclusions and support hours in the statement of work. Scope any exceptional integration separately. |
| Deployment | Broader access for the agreed first scope, training, operating procedures, handover and initial monitoring | Quote onboarding and integration separately if outside the pilot. State which costs and third-party charges are included. |
| Recurring SaaS and services | Workspace access, an agreed processing allowance and defined support, with optional integration or expert assistance | Test an onboarding fee plus subscription after observed usage, support cost and willingness to pay. Validate repeatability across independent buyers before expanding the product. |

**Pilot pricing hypothesis.** As a worked example, use the ROI model's 68 delivery hours at an assumed €90/h supplier-side cost plus €300 for setup tools. With 15% contingency and a target 25% gross margin, the illustrative fee is **about €9,850 excluding VAT**. This assumes all 68 delivery hours are in the quoted scope. Verify supplier labour, specialist review and support obligations before quoting. For the buyer's business case, replace the delivery and tools costs and their related allowance with the fee. Retain the buyer's actual staff, IT and recurring costs. Agree data access and ownership of customer inputs, schemas, deliverables and reusable components in the statement of work. [Budget assumptions](roi_risk_assessment.md)
