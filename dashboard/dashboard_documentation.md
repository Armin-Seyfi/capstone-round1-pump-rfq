# Pump RFQ Readiness — Dashboard Guide

Open `dashboard.twbx` in Tableau Desktop and select **Pump RFQ Readiness**. Start with the two cards at the top for volume and the share needing clarification. Then use the issue-type chart to see why clarification is needed and the affected-field chart to see what information to check first.

**Data source:** [Synthetic pump RFQ dataset](../data/synthetic_pump_rfqs.csv) and [label definitions](../data/README.md). Each of the 24 rows represents one fictional centrifugal-pump request for quotation (RFQ). The dashboard uses authored labels for the four technical fields. Its figures describe the demo sample.

| Metric | How to read it | Demo result |
| --- | --- | --- |
| Total RFQs | Distinct RFQ IDs in the sample | 24 |
| RFQs needing clarification | Distinct RFQs with at least one affected field, divided by total RFQs | 16 of 24 (66.7%) |
| Missing information | Distinct RFQs with at least one required demo field absent | 8 |
| Ambiguous information | Distinct RFQs with at least one unclear field value, such as a number without a unit | 5 |
| Conflicting information | Distinct RFQs with incompatible values for at least one field at the same operating point | 5 |
| RFQs by affected field | Distinct RFQs per field marked missing, ambiguous, or conflicting | Fluid temperature 6, total dynamic head 5, flow rate 4, pumped fluid 3 |

An RFQ can appear in more than one issue category or field. Read each bar as a separate count. The overall rate counts each RFQ needing clarification once.

**Key insight for Chleo:** In this sample, fluid temperature is flagged most often. Check a sample of real enquiries before deciding which input fields to improve. If the pattern holds, ask for the operating fluid temperature and its unit explicitly, then measure whether follow-up questions decline.
