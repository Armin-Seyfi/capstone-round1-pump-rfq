# Round 2 GDPR Documentation — Nilaris and Capstone RFQ Review

**Assessment date** · 3 December 2026  
**Scope** · A hypothetical German distributor of industrial pumps. Nilaris proposes a technical schema from selected historical datasheets for expert approval. Capstone assesses an incoming RFQ against a stored reference and prepares two drafts for the expert to review and send. This is a draft controller assessment for a future client-data pilot. [Use case definition](../use_case_definition.md) · [Demo and evidence](../mvp_documentation.md)

## 1. Data flow and accountability

The course submission demonstrates two components. Nilaris stores approved schema versions in PostgreSQL and can export them to Excel. Capstone uses an embedded synthetic reference and saves a copy with each case in an n8n Data Table. Connecting Capstone to the relevant expert-approved version in PostgreSQL is a planned integration. The reported M9 Nilaris run used live Drive and six OpenAI responses through Excel. The shareable Nilaris replay uses synthetic documents and simulated responses. The reported Capstone run used a synthetic RFQ, live Gmail and a live model call. Business contact data does not belong in the public demo kit. Operator accounts and access logs may still contain personal data.

```mermaid
flowchart TD
    A["Selected datasheets in Drive"] --> B["Nilaris document processing"]
    B --> C["Technical excerpts to OpenAI"]
    C --> D["Expert reviews candidate schema"]
    D --> E["Approved version in PostgreSQL"]
    E --> F["Excel export"]
    E -. "Planned connection" .-> H["Capstone case assessment"]
    G["Dedicated Gmail inbox and n8n parsing"] --> H
    I["Stored demo reference"] --> H
    H --> J["Recognised technical rows to OpenAI"]
    J --> K["n8n case record and review page"]
    K --> L["Approval sends two emails to expert inbox"]
    L --> M["Expert edits and sends in Gmail"]
```

**Email and model payload.** The expert forwards the RFQ to the dedicated mailbox. The Gmail trigger processes the message, and n8n extracts the HTML table from its body. In the reviewed bootcamp export, OpenAI's Responses API receives classification instructions and recognised row candidates, including field identifier, row position and extracted row data. The workflow constructs the request from those candidates, with `store=false`. A name or work email pasted into a recognised cell could still reach the API. Before client use, verify data minimisation and outbound payloads on the deployed version. The configured expert receives the review link and, after approval, two separate messages with proposed text. The expert sends the external messages in Gmail. The reviewer can see the findings and source evidence before approval.

**Controller and processors.** The distributor determines the business purpose and access rules and would normally be the controller for client communications and staff review records. Nilaris would act as a processor for operations performed on documented customer instructions in a hosted service. Identify the contracting party for each provider, then document the applicable processor or subprocessor relationship. Identify any processing for a provider's or Nilaris's own purposes separately. Evaluate the roles of the recipients of external business emails according to their actual use of the data. [GDPR, Articles 4, 5, 25 and 28](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

## 2. Draft processing register

Subjects include customer and supplier business contacts, reviewers and administrators. Pump specifications are generally product data. Names, work emails, signatures, forwarded history, correspondence identifiers and review records can relate to identifiable people. The distributor should complete its Article 30 record, including entity and contact details, transfers, safeguards and retention. Where Nilaris acts as processor, record the processing categories and customer instructions in its corresponding record.

| Processing and purpose | Data / categories of people | Candidate legal basis for the distributor | Recipients and access | Proposed pilot retention |
| --- | --- | --- | --- | --- |
| Select and ingest historical datasheets to build the schema | Files, versions and hashes, possible names and signatures | Art. 6(1)(f) for maintaining technical references, subject to necessity and balancing | Authorised project staff, instructed operator, Drive provider | Originals follow the distributor's schedule. Pilot copies and derived content up to 30 days after pilot close or earlier where agreed. |
| Extract technical features and approve the schema | Selected text excerpts, evidence pointers, expert edits, reviewer identifiers and timestamps | Art. 6(1)(f) potentially for technical standardisation and accountable approval. Check applicable staff-data rules. | Approved model provider for extraction excerpts, authorised staff for schema and Excel | Govern drafts, approvals, exports and vendor copies separately. Document any agreed handover and subsequent retention. |
| Receive forwarded RFQs and extract tables | Full forwarded email in Gmail, including possible contact details and thread history, plus parsed rows and message identifiers in n8n | Art. 6(1)(f) potentially for handling business enquiries and preparing quotations. Confirm the basis for each distinct purpose. | Restricted Gmail inbox, authorised reviewers and instructed VPS operators | Business original follows the distributor's schedule. Apply a separate expiry to copies in the dedicated intake mailbox. |
| Classify technical RFQ evidence | Selected recognised rows and technical values, with possible incidental personal data in cells | Art. 6(1)(f) only if the controller shows this step is necessary and proportionate for the purpose. Compare with local or rule-based processing. | Approved OpenAI project and restricted operators | Verify vendor retention and project-level controls. Keep local payload-bearing logs to the minimum needed. |
| Review findings and deliver two drafts internally | Case snapshot and reference version, manual edits, approval metadata, review token hash and delivery IDs. Internal emails contain draft content and case references. | Art. 6(1)(f) potentially for controlled quotation preparation and traceability. Confirm rules for staff records. | Assigned expert, restricted support staff, Gmail and hosting services as contracted | Pilot table records and extra internal email copies up to 30 days after close or earlier as agreed. Check each system separately. |
| Edit and send external correspondence | Selected contact details, clarification questions and preliminary supplier enquiry, Gmail Sent records | Art. 6(1)(f) potentially for B2B correspondence. Assess Art. 6(1)(b) only when the individual is a contracting party and its conditions apply. | Expert, Gmail provider and the customer or supplier selected by the expert | Apply the distributor's business correspondence schedule to external messages. Track any separate pilot copies. |
| Operate, secure and support the service | Restricted operational logs, access and job IDs, timestamps, failures and backup copies | Art. 6(1)(f) potentially for proportionate security and support | Authorised IT, contracted hosting and approved support providers | Proposed 30-day rolling operational metadata window. Set and test deletion for each backing store and verify after a restore. |

Record the legitimate interest, necessity, less intrusive options and balancing outcome. Assign separate retention owners for PostgreSQL, n8n Data Tables and execution records, Gmail intake and Sent items, reverse-proxy logs, vendor records, backups and exports. The reviewed export disables saving manual, successful and failed executions and progress by default. Verify deployed settings and test deletion directly in the case table and backups. The review link's lifetime controls access to the page. Case records need their own deletion policy. [GDPR, Articles 5, 6, 28, 30 and 32](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

## 3. Short DPIA — forwarding and reviewing live RFQs

The proposed assessment covers processing real emails, passing selected technical data to an external model, keeping a review case and producing draft correspondence. Contact details and signatures are incidental to the technical assessment. Evaluate whether users can supply a clean table with less disclosure, and whether local classification can meet the same purpose. Apply equivalent excerpt screening before model calls on historical datasheets. Manual handling remains available when the system cannot safely process a case.

| Risk to individuals | Proposed mitigation and evidence before client use |
| --- | --- |
| Contact details or confidential forwarded history are exposed to the model provider or captured in diagnostics. | Strip unneeded headers and thread text at the appropriate boundary. Screen and redact recognised cell values locally, or route uncertain cases to manual processing. Seed test messages and PDFs with names and work emails and inspect the actual outbound payload and diagnostics. |
| A forwarded review link lets another person view details or approve drafts. | The export checks a token and its expiry, stores a hash and sets a 24-hour validity period. Treat the link as a bearer credential. Require an authenticated, assigned reviewer and case-level authorisation for client use. Test expired links, wrong users and token revocation. Exclude tokens from logs. |
| An internal draft reaches the wrong inbox, or an external message discloses customer data to a supplier. | The export routes the two internal emails to the configured expert. Verify recipient restrictions on the deployed workflow and test misuse. At external send time the expert checks the selected recipient and removes identifiers or commercial context unnecessary for the supplier. |
| Case rows, linked email copies or backups remain after the approved period, frustrating rights requests. | Map and test deletion or justified restriction across the intake and reviewer mailboxes, case rows, exports and restorable backups. Confirm that a restore does not silently reintroduce deleted records. |
| The future database integration exposes another customer's schema or evidence. | Resolve the approved version within the customer's workspace and restrict the fields retrieved to those needed for the RFQ. Test cross-workspace access, wrong versions and revocation. |

**Residual risk** · Undetermined for client data. The controller must record Article 35 screening against the intended deployment and complete a full DPIA if required. If a DPIA identifies residual high risk that cannot be mitigated, consult the competent supervisory authority before processing under Article 36. Using live customer data requires documented provider and transfer checks, evidence of the payload and authorisation tests, and a tested deletion path. [GDPR, Articles 25, 32, 35 and 36](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

## 4. Data subject rights and incidents

- The distributor publishes a contact channel and provides the applicable Articles 13 or 14 information, including purposes, recipients, retention, transfers and rights. IT, Nilaris and providers assist on controller instructions.
- Verify identity proportionately. Locate the data using authorised searches across Drive source and evidence records, Gmail intake and Sent folders, the n8n case table, approved versions, known Excel exports and relevant logs. Assess access, rectification, erasure, restriction, portability and objection where applicable, together with exceptions and other individuals' rights.
- Record outcomes and communicate rectification, erasure or restriction to recipients as applicable under Article 19. Respond under Article 12 without undue delay and normally within one month. If an extension is justified, inform the person within the first month. Rehearse a request from lookup to documented resolution with synthetic data.
- The processor reports suspected breaches to the controller without undue delay. The controller assesses and documents its obligations to the supervisory authority and affected people under Articles 33 and 34. Include mailbox access, review-link exposure and misdirected drafts in the exercise. [GDPR, Articles 12–21, 28, 33 and 34](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

## 5. Third parties and cross-border transfers

| Service | What to verify for client use |
| --- | --- |
| Google Drive and Gmail | Confirm account type, contracting entity, applicable processor terms, mailbox ownership, OAuth permissions, data region, support access, subprocessors, retention and deletion. Check whether the contracted Google Workspace addendum actually applies to the deployment. [Google Cloud Data Processing Addendum](https://cloud.google.com/terms/data-processing-addendum/) |
| OpenAI Responses API | Verify the actual organisation, project, model and endpoint, applicable DPA, available residency controls and subprocessors for each component. The Capstone export sets `store=false`; verify the deployed request. This setting governs applicable stored response state. Default abuse-monitoring logs may contain customer content and generally have up to 30 days' retention, subject to provider exceptions. Check whether any approved changes apply. [OpenAI DPA](https://openai.com/policies/data-processing-addendum/) · [OpenAI API data controls](https://developers.openai.com/api/docs/guides/your-data) |
| IONOS VPS and self-hosted n8n | The live Capstone demo runs on an operator-hosted VPS. Verify contracted entity and DPA, server and backup regions, administrative and support access locations, encryption, key ownership and deletion. Check what the installed n8n deployment transmits to external services, including optional telemetry, and document any services enabled. [IONOS data protection](https://www.ionos.com/help/data-protection/) |
| Nilaris host and backups | Confirm where PostgreSQL, PDF copies, logs and backups reside and who may administer them. Plan controls for delivered Excel copies and any separately configured observability service. |

For relevant transfers outside the EEA, including remote access, identify the importer, destination, categories and access. Document the applicable Chapter V mechanism. Where using Article 46 safeguards such as standard contractual clauses, assess the destination and supplementary measures as needed. Hosting region alone cannot establish the transfer position. Agreement, environment and deletion checks remain open for the proposed client deployment. [GDPR, Articles 28 and 44–49](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · [EDPB recommendations on transfer safeguards](https://www.edpb.europa.eu/documents/recommendation/recommendations-012020-on-measures-that-supplement-transfer-tools-to_en)
