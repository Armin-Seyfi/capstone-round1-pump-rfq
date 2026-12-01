# Round 1 Sector Research — Industrial Pump RFQ Readiness

**Scenario:** A hypothetical German distributor of industrial pumps with 50–150 employees, within the bootcamp's medium-size category. **Users:** Technical sales engineers. **Decision-maker:** Chleo, the CEO. Sources checked 1 December 2026.

## Sector and problem

Germany's WZ 2008 category 46.69, wholesale of other machinery and equipment, provides a broad statistical reference for the sector. Eurostat's Structural Business Statistics dataset covers 2021–2024 and supports comparisons by activity and enterprise size. These categories cover more than pump distributors. [Destatis classification](https://www.destatis.de/DE/Methoden/Klassifikationen/Gueter-Wirtschaftsklassifikationen/Downloads/klassifikation-wz-2008-3100100089004-aktuell.pdf?__blob=publicationFile&v=2#page=112) · [Eurostat SBS dataset](https://ec.europa.eu/eurostat/databrowser/product/page/SBS_SC_OVW)

The proposed starting workflow is an emailed request for quotation (RFQ) for a centrifugal pump. A sales engineer checks whether the request contains enough information to prepare a supplier enquiry. KSB identifies flow rate, head, fluid properties and suction conditions as inputs that influence pump selection. ANZA Tech's bilingual enquiry form illustrates how a business can collect technical inputs such as flow with its unit, fluid temperature, and inlet and outlet pressure. The exact fields required at intake depend on the application and should be confirmed by an expert. [KSB operating conditions](https://www.ksb.com/en-global/centrifugal-pump-lexicon/article/operating-conditions-1117432) · [ANZA Tech pump enquiry form](https://www.anzatech.de/wp-content/uploads/2022/09/Anfrageformular_Pumpen-Pump_enquiry_form.pdf)

## Two documented clarification requests

| Public case | What happened |
| --- | --- |
| UNOPS pump and pipeline tender, August 2026 | A bidder asked whether the flow was stated per hour, minute, or day and requested confirmation of the design flow, total head, and motor power. [UN Global Marketplace notice](https://www.ungm.org/Public/Notice/310734) |
| City of Englewood, January 2025 | In question 10, a bidder asked for flow and head to price a replacement pump. The city's reply gave estimated total dynamic head for two alternatives, one rated at 300 US gal/min (1,180 ft) and the other at 450 US gal/min (1,300 ft). [City board packet, p. 28](https://englewoodgov.civicweb.net/document/433408/Water%20and%20Sewer%20Board%20-%2014%20Jan%202025.pdf?handle=EEC4E90143584FA9A6E20E7DB15BC9ED#page=28) |

Both cases document clarification in public procurement. The Round 1 research found no public dataset with German distributor RFQ email contents, clarification rates, and active staff time.

## Hypothesis and measurement

Missing or ambiguous information in free-text emails creates additional checking and clarification before a supplier enquiry can be prepared. Start by assessing whether a standard intake form can capture the details. For requests that still arrive as free text, the Round 1 prototype compares an email against a fixed technical reference and drafts clarification questions for internal review by a sales engineer.

In discovery, have the process owner label a sample of recent, permitted enquiries. Record RFQ volume, the share requiring clarification, affected fields, active staff minutes, and elapsed time to a supplier-ready enquiry. In a later pilot, compare active minutes for similar requests and include human review and correction time. As a sensitivity example, 40 RFQs per week × 25% requiring clarification × 12 active minutes gives **120 active minutes per week**. All three inputs are illustrative assumptions, and the result describes workload under those assumptions. The Round 1 Tableau workbook can use clearly labelled synthetic cases to show how the measures would be reported.
