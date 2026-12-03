# Round 2 ROI and Risk Assessment — Industrial Pump Schema and RFQ Review

**Decision for Chleo** · Fund a limited pilot for one pump family after the schema connection and approval controls pass acceptance tests. The base scenario projects **−1.7% at 12 months**, **+71.4% at 36 months** and **break-even in month 13**, based on the value of staff time released. The conservative case has a monthly shortfall and does not reach break-even. Measure actual volume, review effort and operating costs before funding rollout.

## 1. Scope and evidence

The target workflow covers two distinct units of work for a hypothetical mid-sized German pump distributor.

| Unit of work | Start and finish | Benefit included |
| --- | --- | --- |
| **One new or materially revised schema** | Start with selected historical pump datasheets. Finish when the engineer has reviewed and approved the reusable version and verified that it can be reopened and exported. | Active preparation and approval time released. Each schema job counts once. |
| **One eligible incoming RFQ** | Start with a qualifying RFQ in Gmail. Finish when the engineer considers both the customer clarification and preliminary supplier enquiry ready to send. Include the engineer's review and edits. | Active handling time released per RFQ after a schema is already available. Record elapsed time to draft readiness separately. |

In the course evidence, Nilaris completed the approval-to-Excel path with simulated model responses. A separate accepted M9 build used live Google Drive and six real model responses through Excel. The Capstone synthetic RFQ demo delivered two internal messages after approval and left `Pump type` unresolved in addition to the two expected gaps. Capstone uses a preloaded reference in the submission. The model below assumes a future connection to the exact expert-approved schema version. These runs establish component behaviour. Manual timings, realised workload, adoption and integrated unit costs still need to be measured. Supplier-response time, revenue gains and avoided errors are outside the financial benefit calculation. [Use case definition](use_case_definition.md) · [MVP evidence](mvp_documentation.md)

## 2. Cost assumptions

Illustrative buyer-side costs in euros, excluding VAT and undiscounted. Rates are assumed fully loaded. The budget assumes reuse of the two demo components for one pump family and a limited rollout. A pilot quote or SaaS fee should replace the delivery or operating lines it covers. Re-estimate if the deployment requires broader integration, a different hosting setup or dedicated support.

| Upfront cost | Schema baseline | RFQ and integration increment | Combined |
| --- | ---: | ---: | ---: |
| Delivery, configuration and tests at €90/h | 40 h · €3,600 | 28 h · €2,520 | €6,120 |
| Technical sales baseline and validation at €65/h | 16 h · €1,040 | 8 h · €520 | €1,560 |
| IT and security at €95/h | 12 h · €1,140 | 8 h · €760 | €1,900 |
| Training and handover at €65/h | 8 h · €520 | Included in shared training hours | €520 |
| Tool allowance for setup and tests | €100 | €200 | €300 |
| Subtotal | €6,400 | €4,000 | €10,400 |
| Contingency at 15% | €960 | €600 | €1,560 |
| **Total upfront** | **€7,360** | **€4,600** | **€11,960** |

The 28 incremental delivery hours assume 12 h for publishing and resolving the approved version, 8 h for mailbox and draft-routing setup, and 8 h for end-to-end testing and handover. The separate IT allocation covers account access, permissions, logs and deployment review.

| Ongoing cost | Schema baseline per month | RFQ increment per month | Combined per month |
| --- | ---: | ---: | ---: |
| Support at €90/h | €270 · 3 h | €180 · 2 h | €450 |
| Cross-case process and reference maintenance at €65/h | €65 · 1 h | €65 · 1 h | €130 |
| Hosting, backups, logs and mailbox allowance | €55 | €45 | €100 |
| Model usage allowance | €10 | €10 | €20 |
| **Total ongoing** | **€400** | **€300** | **€700** |

The monthly allowance is held constant across scenarios for comparison. Check it against actual bills and observed model use. In the upside case, a planning load of six calls per schema and one per RFQ gives 264 calls/month before retries, or about 317 with 20% headroom. The usage allowance is a budget input. At the pilot, calculate actual cost by model using billed input and output tokens, retries and the applicable rate. Verify whether assisted exceptions or higher volumes also increase support and infrastructure costs. [OpenAI API pricing](https://developers.openai.com/api/docs/pricing)

## 3. Value and scenario assumptions

Effective assisted volume equals eligible volume multiplied by the assumed share completed with assistance. Time figures represent average active staff minutes. Assisted timings include evidence checks, corrections, approval and draft edits as applicable. Charge abandoned assisted attempts, recovery and manual fallback overhead to the assisted route when measuring effective savings. Count recurring work on the reference outside an individual case under maintenance. If the business does not already perform a comparable schema job manually, set the schema-time benefit to zero until a credible baseline exists.

| Assumption | Conservative | Base | Upside |
| --- | ---: | ---: | ---: |
| Eligible schema jobs/month | 8 | 16 | 25 |
| Schema jobs completed with assistance | 62.5% | 75% | 80% |
| Effective assisted schemas/month | 5 | 12 | 20 |
| Active minutes per schema, manual → assisted | 145 → 115 | 180 → 105 | 225 → 120 |
| Eligible RFQs/month | 40 | 100 | 180 |
| RFQs completed with assistance | 50% | 65% | 80% |
| Effective assisted RFQs/month | 20 | 65 | 144 |
| Active minutes per RFQ, manual → assisted | 25 → 20 | 30 → 18 | 35 → 17 |
| Staff hours released per steady month | 4.17 | 28.00 | 78.20 |
| Schema capacity value/month at €65/h | €162.50 | €975.00 | €2,275.00 |
| RFQ capacity value/month at €65/h | €108.33 | €845.00 | €2,808.00 |
| **Total capacity value/month** | **€270.83** | **€1,820.00** | **€5,083.00** |
| Capacity value less ongoing cost/month | −€429.17 | €1,120.00 | €4,383.00 |

Capacity value estimates the loaded cost of time available for other work. To claim a budget saving, identify and validate the specific expense that would fall. Measure time from receipt to supplier draft readiness as a separate operational KPI. Report customer clarification waiting time and supplier response separately when available.

### ROI and break-even

Pay setup in month 0. Month 1 incurs running costs and earns zero benefit during onboarding. From month 2, the selected case remains constant. Formulas use unrounded inputs and assume no discounting, price increases or workload growth.

`Monthly gross capacity value = [(effective assisted schemas × schema minutes released) + (effective assisted RFQs × RFQ minutes released)] × €65 ÷ 60`  
`Total cost = €11,960 + (€700 × months)`  
`Gross capacity value = monthly gross capacity value × (months − 1)`  
`Net benefit = gross capacity value − total cost`  
`ROI = (net benefit ÷ total cost) × 100`

Total cost is **€20,360 at 12 months** and **€37,160 at 36 months**.

| Scenario | 12-month gross value | 12-month net benefit | 12-month ROI | 36-month gross value | 36-month net benefit | 36-month ROI | Break-even month |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Conservative | €2,979.17 | −€17,380.83 | −85.4% | €9,479.17 | −€27,680.83 | −74.5% | None under these assumptions |
| Base | €20,020 | −€340 | −1.7% | €63,700 | €26,540 | +71.4% | 13 |
| Upside | €55,913 | €35,553 | +174.6% | €177,905 | €140,745 | +378.8% | 4 |

Break-even is the first whole month with cumulative net benefit at or above zero. Twelve-month break-even requires about **€1,851 of monthly capacity value** after onboarding. At the base schema contribution of €975/month, that takes **68 assisted RFQs/month at 12 minutes released each**, or **about 12.44 minutes per RFQ at 65 assisted RFQs/month**. With the same cost and base RFQ benefit but zero baseline schema benefit, the 12-month ROI falls to **−54.3%**. That sensitivity makes recurring schema workload a material assumption to verify. The upside is an illustration of higher volume and savings, with operating costs to be revalidated at that load.

## 4. Risk matrix

Likelihood (L) and impact (I) are provisional scores before controls. Likelihood ranges from 1 (rare) to 5 (likely). Impact ranges from 1 (minor rework) to 5 (severe business or data harm). Score equals L × I. Owners are proposed for the pilot.

| Area and risk | L | I | Score | Control and verification | Owner |
| --- | ---: | ---: | ---: | --- | --- |
| Regulatory · A forwarded email, cell or PDF excerpt exposes personal or confidential data to logs or providers | 3 | 5 | 15 | Use permitted inputs and limit payloads. Test seeded identifiers through the actual endpoint, mailboxes, logs, case data and deletion paths. | IT and privacy lead |
| Regulatory · Deployment or purpose changes after the initial assessment | 2 | 4 | 8 | Record approved scope and release decisions. Reassess the AI Act and GDPR checks before autonomous sending, new recipients or safety-related uses. | Compliance lead |
| Technical · Wrong field, unit or source becomes a confirmed value | 4 | 5 | 20 | Match findings against source evidence. Test maximum versus duty values, ambiguous pump type, conflicting units and missing critical data against engineer labels. | Technical sales lead |
| Technical · The RFQ uses the wrong or stale schema version | 3 | 5 | 15 | Verify exact version selection and persist the approved version ID on the case. Test missing and mismatched versions, and verify that the system pauses for manual review. | Engineering lead |
| Technical · Model outage or an unsupported table blocks assessment | 3 | 4 | 12 | Show a recoverable failure, preserve the original Gmail message and test the manual intake and draft route. | Engineering lead |
| Ethical · Reviewers trust a plausible draft and miss unsupported details or omit open items | 3 | 5 | 15 | Require source review of critical findings. Verify that pending fields stay visible in the supplier draft and that reviewers can amend or withhold it. | Technical sales lead |
| Operational · Approval creates a duplicate or partial draft delivery | 3 | 4 | 12 | Test duplicate approval and partial delivery. Verify exact destinations and a visible status for each email. Reconcile with the inbox before retrying. | Engineering lead |
| Operational · The wrong person opens a review link or receives a draft | 3 | 5 | 15 | Require case-level reviewer authorisation for client use. Test wrong reviewer, expired links and fixed internal routing. The engineer checks external recipients in Gmail. | IT and technical sales leads |
| Operational · Low adoption or costly review erodes capacity value | 4 | 4 | 16 | Track eligibility, assisted completion, reviewer time and fallback overhead separately. Recalculate ROI before expansion. | Pilot sponsor |

## 5. Pilot evidence and decision

Agree a manual baseline and critical fields with the process owner. Compare manual and assisted cases from one pump family, with similar complexity and a mix of ordinary and exception cases. Record volume, adoption, mean active time for the ROI calculation and median and range for operational reporting. Measure elapsed RFQ-to-draft time separately. Count false confirmations, missed critical gaps, unresolved items, corrections, fallbacks and review or retry time. If too few new schemas occur during the pilot, report the sample size and leave the schema contribution uncertain.

Before rollout, demonstrate that Capstone reads the intended approved version, both drafts go to the authorised engineer, open items remain explicit and the engineer controls external sending. Close the privacy and access checks and verify recovery from a partial delivery. Use observed workload, time and operating costs to rerun all three scenarios. Expand, adjust or stop based on the resulting economics and quality evidence. [EU AI Act assessment](compliance/eu_ai_act_compliance.md) · [GDPR assessment](compliance/gdpr_documentation.md)
