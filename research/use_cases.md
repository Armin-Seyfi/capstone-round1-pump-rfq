# Round 1 Use Cases — Industrial Pump RFQ Readiness

**Company scenario:** A hypothetical German distributor of industrial pumps with 50–150 employees. **Sponsor:** Chleo, the CEO. **Process owner:** Technical sales lead. The three proposals share a technical reference so staff can reuse the same requirements from customer enquiry through supplier quotation.

## 1. Check incoming customer RFQs — selected Round 1 prototype

- **User and trigger:** A technical sales engineer receives a forwarded customer email asking for a centrifugal pump for a new project.
- **Input and action:** An n8n workflow takes a synthetic email and a fixed technical reference. A language model extracts what the email says about flow rate, total dynamic head, pumped fluid, and operating fluid temperature. The workflow reports each field as present, missing, ambiguous, or conflicting. It preserves any stated units and shows the supporting email text for extracted values.
- **Output and decision:** An internal review summary identifies the gaps and drafts one clarification question per affected field. For example, an email stating 18 m³/h without total dynamic head produces a question asking for the required head at that flow. The engineer confirms whether the request can proceed and chooses what to send.
- **Fit and evidence:** One product family and one stage let a medium-sized team try the workflow in its existing email process. A standard form is a simpler option where customers can use it. Test the prototype on eight held-out synthetic emails against their expected field statuses and questions. A live pilot would compare active review time and missed critical gaps against the current process.

## 2. Build an approved technical schema from selected historical documents — product proposal

- **User and input:** A product specialist selects relevant historical RFQs, datasheets, and supplier offers for one product family.
- **Output and decision:** AI proposes a versioned schema: a list of technical fields, accepted units, and which fields are required or conditional at each stage. The proposal shows source evidence so the expert can edit fields and decide the requirements before approving the whole version. The approved version becomes the reference for later RFQ checks, supplier enquiry preparation, and offer comparisons.
- **Fit and evidence:** A medium-sized distributor could start with one product family and reuse the approved reference across its sales team. Validate with the expert's review time, corrections to critical fields, and agreement on the approved requirements. The Round 1 prototype uses a fixed demonstration reference to exercise use case 1.

## 3. Prepare supplier enquiry packages and review incoming offers — product extension

- **User and input:** A technical sales or sourcing engineer uses a reviewed customer RFQ, the approved product schema, the company enquiry template, and later the supplier offers.
- **Output and decision:** The system prepares a supplier enquiry draft in the company format. When offers arrive, it compares stated specifications with the approved requirements and flags omissions or deviations with their source. The engineer approves the outgoing package and makes the technical comparison before preparing the customer quotation.
- **Fit and evidence:** One reusable company template and one product family keep the first trial manageable for a medium-sized team. Measure time to prepare a package, traceability of flagged deviations, and critical deviations missed against an engineer-reviewed comparison. Reliable inputs from use cases 1 and 2 support this extension.

**Sequence:** Demonstrate intake review in Round 1. The wider SaaS concept adds expert-approved schema creation and supplier-side review. Longer-term extensions include technical review of other project documents, RFQ and order history, and preparation of ERP fields for expert approval before import.

[Sector evidence](sector_research.md) · [Opportunities and risks](opportunities_risks.md) · [Demo data and evaluation rules](../data/README.md)
