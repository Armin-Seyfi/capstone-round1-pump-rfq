# Round 2 EU AI Act Assessment — Nilaris and Capstone RFQ Review

**Assessment date** · 3 December 2026  
**Assessed use** · Technical sales support for a hypothetical German distributor of industrial pumps.  
**Preliminary classification** · The defined purpose does not meet the high-risk criteria in Article 6 on the available facts. AI literacy and transparency are assessed separately. This assessment applies to the documented intended purpose and the outputs described below. [Use case definition](../use_case_definition.md)

## 1. Intended purpose and classification

| Component | Purpose, model role and human decision |
| --- | --- |
| **Nilaris — build a technical reference** | The model proposes technical fields from selected historical datasheets and links source evidence. A technical sales engineer reviews, edits and explicitly approves the schema version. The approved version can be reopened and exported with the product map to Excel. |
| **Capstone — review an incoming RFQ** | The engineer forwards a Gmail message to a dedicated inbox. n8n parses the table in the email body and compares the case with a stored schema. The model classifies recognised evidence as confirmed or ambiguous. Workflow rules assemble findings and show gaps and evidence for the engineer to review. After approval, fixed templates combine the findings and reviewer inputs into a customer clarification and a preliminary supplier enquiry. n8n sends both as separate messages to the engineer's inbox. The engineer edits and personally sends the external messages in Gmail. |

Capstone uses a preloaded reference in the submission. In the target workflow it will read and record the exact expert-approved schema version from Nilaris. The assessed purpose stops at technical intake and preliminary correspondence. It excludes autonomous external sending, supplier selection, final pricing or quotations, pump sizing or selection decisions, safety validation, product certification, operational control and ERP write-back. [Demo and evidence](../mvp_documentation.md)

| Step | Finding for the assessed use |
| --- | --- |
| **1. AI system and actors · Articles 2 and 3** | The model-enabled functions infer candidate fields or evidence classifications from inputs. The n8n templates and delivery steps are conventional automation within the broader system. Assume that Nilaris acts as provider when it markets or puts the branded SaaS into service in the EU, and the distributor acts as deployer when it uses the SaaS under its authority. The model provider is an upstream actor. Confirm roles for the actual deployment and contract. [Article 2](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2) · [Article 3](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-3) |
| **2. Classroom testing · Article 2(8)** | A controlled test before placement on the market or putting into service may fall within the research, testing or development exclusion, subject to its conditions. Real-world testing does not qualify for that exclusion. This assessment addresses the intended commercial use and does not rely on the exclusion for a client pilot. [Article 2](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2) |
| **3. Prohibited practices · Article 5** | Drafting technical references, classifying RFQ evidence and preparing ordinary business correspondence show no indication of a prohibited practice under the defined purpose. [Article 5](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-5) |
| **4. Product route · Article 6(1) and Annex I** | Both conditions must hold. The AI must itself be a product, or be intended as a safety component of a product, covered by the listed legislation. That product must also require third-party conformity assessment under the listed legislation. Document assistance for a pump distributor has no assigned pump safety function in this scope. Reassess if the system is intended to perform or support a regulated safety function, safety-critical selection, certification or control. [Article 6](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-6) · [Annex I](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-1) |
| **5. Listed-use route · Article 6(2) and Annex III** | Internal schema drafting and B2B RFQ preparation do not fall within a listed use on the defined facts, including safety components in the management or operation of critical infrastructure, employment decisions and listed access decisions. The assessed workflow does not rely on an Article 6(3) exception. Expert approval reduces operational risk. Classification follows the intended purpose and both Article 6 routes. [Article 6](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-6) · [Annex III](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3) |

## 2. Obligations and controls before release

The assessment uses Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744. The Commission identifies 2 August 2026 as the general application date for Article 50. For an actual launch, confirm any applicable transitional provision against the market or service date. [Digital Omnibus on AI](https://eur-lex.europa.eu/eli/reg/2026/1744/oj) · [Commission Article 50 guidelines](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems)

| Provision | Assessment and action |
| --- | --- |
| **Article 4 · AI literacy** | Under the amended Article 4, providers and deployers take measures to support the development of AI literacy appropriate to the people and context. The pilot measures should include a short walkthrough and practice cases covering source checks, missing or ambiguous values, the approval action, the intended recipient of each draft and the manual fallback. Record the material and who received it. [Article 4](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4) |
| **Article 50(1) and (5) · Direct interaction** | The model runs in the background. The engineer uses forms and approval controls. Customers and suppliers receive emails from the engineer and do not interact directly with the model in this flow. Check the actual staff-facing interface for a genuine direct exchange with the AI under the Commission guidelines, especially if interactive suggestions or dialogue are added. Show a clear and accessible explanation of AI assistance at first use as a product control, including which findings require verification. [Article 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50) · [Commission transparency FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act) |
| **Article 50(2) · Output marking** | Assess each output by what it contains and how it is produced. If an output is in scope, the provider must ensure it carries a machine-readable mark and can be detected as artificially generated or manipulated, to the extent and standard set out in Article 50(2). Test covered output formats before release. A review button or a visible notice alone does not establish machine-readable marking. [Article 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50) |
| **Article 50(3) and (4) · Deployer disclosures** | The workflow uses no emotion recognition, biometric categorisation or deepfakes. Individual customer and supplier messages and internal schema files do not serve to inform the public on matters of public interest in this workflow. The text-publication disclosure therefore does not apply to the stated use. Reassess if the content or publication purpose changes. [Article 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50) |

### Article 50(2) output review

| Output | Release decision to document |
| --- | --- |
| **Nilaris source values and evidence excerpts** | Verify whether the system preserves the supplied data and meaning. Document any basis for applying the statutory exception for faithful assistive use to the relevant output. |
| **Nilaris proposed field labels, definitions, requirements and Excel** | Identify genuinely model-generated text and trace which parts survive into reviewer screens and Excel. Evaluate marking for covered output and verify the exported file. Expert editing and approval do not by themselves resolve the provider's marking obligation. |
| **Capstone evidence classifications and review page** | The reviewed export uses structured classifications and checks model observations against recognised input rows. Confirm what model output users see and whether the system adds substantive generated text or changes the meaning of the source. Keep model-assisted findings, source evidence and reviewer edits distinguishable. |
| **Capstone customer and supplier drafts** | The reviewed export assembles fixed text using schema labels, findings and reviewer-entered values. The model influences the evidence states used in assembly. It does not write the email prose in this export. Inspect actual delivered messages and any model-generated content carried into them before concluding that marking is unnecessary. Document any reliance on the Commission's narrow B2B guidance against its conditions. Reassess if a model later drafts the prose. |

## 3. Conformity assessment summary

**Result for this purpose.** The high-risk conformity assessment route under Article 43 is not triggered on the available facts. Record the classification, deployment and output-level transparency decision for the actual release. If a later configuration meets Article 6, reassess the applicable conformity route and obligations before putting that use into service. [Article 43](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-43)

**Evidence available.** The course Nilaris replay covers synthetic datasheets through approval, reopening and Excel with simulated model responses. A separate accepted M9 run on a different build used live Google Drive and six real model responses through Excel. The Capstone execution on a synthetic RFQ showed delivery of both internal emails after approval. It also left `Pump type` unresolved beyond the two expected gaps. Record this as a quality observation for investigation. The evidence supports those component flows. The connected run that takes a schema approved in Nilaris and resolves that version for the same RFQ in Capstone remains to be demonstrated. [MVP documentation](../mvp_documentation.md) · [ROI and risk assessment](../roi_risk_assessment.md)

| Release check | Owner and acceptance evidence |
| --- | --- |
| Classification and role review | Product owner and compliance reviewer record the intended purpose, actors, build, use boundaries and relevant Article 50 decision per output. |
| Version and evidence integrity | Engineering verifies that an RFQ resolves the correct approved version and records its identifier. Test wrong or unavailable versions, conflicting data, absent evidence and unclear values. Keep unresolved requirements visible. |
| Review and delivery | Engineering tests that approval sends both messages to the authorised reviewer inbox, covers partial delivery and duplicate approval, and verifies that the workflow sends neither message to an external party. The technical sales lead checks that reviewers can verify evidence, edit drafts and use the manual path. |
| Transparency and operations | The product and compliance owners inspect the first-use notice, actual outputs and any required marking. The deployer records training and escalation. IT and privacy owners validate access, data minimisation and deletion before client-data use. [GDPR documentation](gdpr_documentation.md) |

Reopen this assessment if the purpose, safety reliance, interaction design, publication audience, model-generated outputs, recipient automation or approved-schema versioning changes materially.

## 4. Technical documentation outline

Maintain a versioned release record. If later changes bring the system within a high-risk route, revisit the required technical documentation under Annex IV. [Annex IV](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-4)

1. **System identification and intended purpose.** Releases, provider and deployer roles, users, use boundaries and classification.
2. **Architecture and data.** Drive intake, extraction model, PostgreSQL and Excel, Gmail and n8n, evidence classifier, case storage, reference version and recipient routing.
3. **Human review and transparency.** Schema approval, RFQ evidence and unresolved items, internal approval, manual external sending, first-use notice and output marking decisions.
4. **Evaluation and limits.** Reference cases, source traceability, critical-field missing and ambiguity errors, separate evidence for simulated and live-model runs, approval and Excel checks, partial email delivery and review access.
5. **Operations and change management.** AI literacy measures, monitoring, incidents, manual fallback, retention and deletion, release owners and reassessment triggers.

[Regulation (EU) 2024/1689 on EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) · [Consolidated text dated 27 July 2026](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng) · [European Commission AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en)
