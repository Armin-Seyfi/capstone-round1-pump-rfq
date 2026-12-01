# Round 1 Cost Estimate — Pump RFQ Readiness

**Planning case:** €7,153 for prototype readiness and a limited pilot, including contingency. This is a hypothetical delivery budget for a mid-sized German pump distributor, excluding VAT. The classroom demo already exists. The prototype allowance below covers preparing a client-ready trial from that demo.

## Evidence from the demo

The observed synthetic trace for RFQ-002 recorded 527 input and 111 output tokens. Its estimated model cost was **USD 0.00089475** using the GPT-5.4 mini standard rates of USD 0.75 per million uncached input tokens and USD 4.50 per million output tokens. The estimate covers the model call. [Trace evidence](../langsmith/README.md) · [OpenAI model pricing](https://developers.openai.com/api/docs/models/gpt-5.4-mini)

## Planning assumptions

| Driver | Base assumption |
| --- | --- |
| Pilot scope | One product family, one new-project scenario, one approved intake route, and two technical sales engineers. Questions are drafted for internal review. |
| Labour rates | Illustrative cost rates: €90/h for consulting and automation delivery, €65/h for technical sales, and €95/h for IT/security. These are planning inputs. Obtain internal rates and supplier quotes before committing. |
| Volume and model usage | 300 eligible RFQs per month, with 20% additional calls for testing or retries. Budget 1,000 uncached input tokens and 200 output tokens per call. At the stated rates, 360 calls cost USD 0.594, about €0.53 at an assumed EUR 0.90 per USD. |
| Tooling | Allocate €100 for short-pilot tool usage across the prototype and pilot. n8n Cloud Starter lists €20/month billed annually with 2,500 executions per month. LangSmith Plus lists USD 39 per seat/month, with one monitoring seat assumed. Confirm approved plans and actual billing before purchase. The allocation assumes access to an existing or short-term n8n subscription. A new annual commitment requires approval and a revised cash budget. |
| Exclusions and reserve | Excludes VAT, ERP integration, multi-product rollout and any new enterprise licensing. Apply a 15% contingency to the initial labour and tool allowance. |

Vendor rates checked 1 December 2026. [n8n pricing](https://n8n.io/pricing/) · [LangSmith pricing](https://www.langchain.com/pricing)

## Initial delivery budget

| Work | Basis | Estimate |
| --- | --- | ---: |
| Prototype readiness | 16 h delivery + 4 h technical sales | €1,700 |
| Limited pilot | 32 h delivery + 12 h technical sales + 8 h IT/security | €4,420 |
| Tool allocation | n8n, LangSmith and model usage | €100 |
| Contingency | 15% × €6,220 | €933 |
| **Initial total** | **72 labour hours plus tools and contingency** | **€7,153** |

If the pilot meets the acceptance criteria, **limited rollout** adds an illustrative **€3,700 in labour** (24 h delivery, 12 h technical sales, 8 h IT). Reconfirm tooling and training requirements before setting the rollout budget. For ongoing operations, budget approximately **€790/month** from 5 h delivery support (€450), 4 h technical sales maintenance (€260), and an €80 tool allowance. Per-case review time remains part of the sales process. Measure it separately and include it when assessing the pilot's economics.

**Decision:** Fund the pilot against the measured baseline and a scope agreed with the owner. Actual case volume, active handling time and critical-gap detection determine the business case. The demo trace provides a model-cost observation for one synthetic email. [Timeline and gates](timeline_estimate.md)
