# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** A fleet coordinator who manages drivers and routes throughout the shift.
- **Primary metric:** End-to-end workflow completion among coordinators, from 18% to 50%. Supported by step-level completion rates and time per step falling toward benchmark (compliance 14.6 → 3 minutes, handoff 11.3 → 4.5, reporting 9.7 → 3).
- **Moment of misery:** Just after assigning routes, the coordinator spends almost 15 minutes logging compliance checks that should take 3, while drivers message in and the dashboard falls behind. With handoff and reporting still to do, they give up on the app and run the rest of the shift from WhatsApp. This follows slow dispatch: assigning routes already takes twice the benchmark and loses almost a quarter of coordinators.
- **Guardrail:** Manager satisfaction with Compliance (3.9) and Reporting (4.5) and adoption of these features must not drop. Managers are the buyers, and simplifying compliance for coordinators mustn't reduce the data or quality they rely on.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 5 | 4 | Major Project | Next | Addresses directly the moment of misery, likely more demanding to build  |
| B2 Smart Daily Report Auto-Fill | 4 | 4 | Major Project | Next | Closes the final workflow step, but AI accuracy for a report managers rely on needs time to get right. |
| B3 Shift Handoff Wizard | 4 | 3 | Major Project | Next | Handoff is where completion drops to 31%; a guided flow builds on what B4 simplifies. |
| B4 Mobile-First Coordinator Dashboard | 5 | 2 | Quick Win | Now | Puts dispatch, compliance and handoff two taps away in the existing app, speeding up every step. Probably relatively simple to build if it's in the existing app. |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Later | Shows coordinators where they are but saves no time. Cheap polish if the quick wins ship early. |
| B6 Driver Alert Notifications | 4 | 1 | Quick Win | Now | Route assignment takes twice the benchmark, and changes reach drivers 8–15 minutes late. Alerts remove the main reason coordinators repost changes in WhatsApp. |
| B7 Contextual AI ETA Display | 1 | 3 | Time Sinker | Cut | 11% adoption and no link to the coordinator workflow. |
| B8 Fleet Analytics Manager View | 1 | 5 | Time Sinker | Cut | Serves managers, who already rate Reporting 4.5; does nothing for coordinators. |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Later | A regulator and manager need, not coordinator friction. |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Later | It would be useful and not demanding, but knowledge of the app is not a barrier. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B4 Mobile-First Coordinator Dashboard**, Puts dispatch, compliance and handoff two taps away in the existing app, speeding up every step. Probably relatively simple to build if it's in the existing app.
- **B6 Driver Alert Notifications**, Route assignment takes twice the benchmark, and changes reach drivers 8–15 minutes late. Alerts remove the main reason coordinators repost changes in WhatsApp.

### NEXT, GA Release (weeks 5-8)
- **B1 One-Click Compliance Checklist**, Addresses directly the moment of misery, likely more demanding to build
- **B2 Smart Daily Report Auto-Fill**, Closes the final workflow step, but AI accuracy for a report managers rely on needs time to get right.
- **B3 Shift Handoff Wizard**, Handoff is where completion drops to 31%; a guided flow builds on what B4 simplifies.

### LATER, backlog
- **B5 Step Progress Indicator**, Shows coordinators where they are but saves no time. Cheap polish if the quick wins ship early.
- **B9 Compliance Audit Trail Export**, A regulator and manager need, not coordinator friction.
- **B10 In-App Coordinator Training**, It would be useful and not demanding, but knowledge of the app is not a barrier.

### ✂ Cut List
- **B7 Contextual AI ETA Display**, 11% adoption and no link to the coordinator workflow.
- **B8 Fleet Analytics Manager View**, Serves managers, who already rate Reporting 4.5; does nothing for coordinators.
