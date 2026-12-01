# Round 1 Timeline Estimate — Pump RFQ Readiness

**Planning window:** 4–5 elapsed weeks through pilot decision, or 6–8 weeks including a conditional limited rollout. Week 1 starts when the technical sales lead and IT contact are available and the team has approval to use the required environments. The durations assume part-time participation and timely decisions.

| Phase | Elapsed time and effort | Work and completion evidence |
| --- | --- | --- |
| **Prototype readiness** | 1 week. 16 h delivery + 4 h technical sales. | Review the reference for the new-project centrifugal-pump scenario. Run the synthetic holdout set and record field-level results, draft questions and critical misses. Agree on eligible requests, the baseline measure and what counts as a critical gap. |
| **Limited pilot** | 3–4 weeks. 32 h delivery + 12 h technical sales + 8 h IT/security. | Set up one approved intake route and access for two engineers. Observe the current process on comparable enquiries, then run assisted reviews. Record active minutes including human review, missed critical gaps, edits and exceptions. Keep draft questions internal until an engineer approves sending. |
| **Limited rollout** | 2–3 weeks after the pilot decision. 24 h delivery + 12 h technical sales + 8 h IT/security. | Train the team, assign support and reference ownership, document monitoring and recovery, and rehearse a switch back to manual review. Start with the same product family and expand access in stages. |

## Decision gates

1. **Enter pilot:** The technical sales lead approves the reference, baseline and acceptance thresholds. IT approves access, data routing and trace visibility. The synthetic review results and critical misses have been reviewed.
2. **Enter limited rollout:** The pilot meets the agreed critical-gap detection threshold, demonstrates lower active handling time on comparable cases, and has an assigned support owner and tested manual fallback. If any condition falls short, decide which issue to fix or stop the trial.
3. **Close rollout:** The owner accepts the handover, confirms the team can operate and recover the workflow, and schedules a review of quality and usage.

The estimate assumes one product family, no ERP integration and an available sales lead, two pilot users and an IT reviewer. Access approvals and a sufficient sample of comparable RFQs can extend elapsed time. The completed classroom demo and its single LangSmith trace provide a starting point for the prototype readiness phase. [Linked cost estimate](cost_analysis.md)
