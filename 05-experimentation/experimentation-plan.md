# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B4: Mobile-First Coordinator Dashboard |
| Persona | Fleet coordinator (dispatcher) who manages drivers and routes throughout the shift. |
| Expected outcome | Coordinators complete compliance, handoff and the daily report in RouteLogic instead of dropping out after route assignment and switching to WhatsApp. |
| Primary success metric | End-to-end workflow completion: the share of coordinator shifts where compliance, handoff and the daily report are all completed in the app. |
| Baseline rate | 18% of coordinators currently complete the full workflow. |
| Guardrail metric | Manager satisfaction with Compliance and Reporting. |
| Guardrail boundary | Manager CSAT must not fall more than 0.2 points: Compliance must stay at 3.7 or above (from 3.9), and Reporting at 4.3 or above (from 4.5). |
| Second guardrail | Coordinator satisfaction with Core Dispatch must not fall below 3.9 (from 4.1). |
| Minimum Detectable Effect | +15 pts (18% → 33%). This is the minimum lift that keeps the 50% GA target realistic |
| Sample size per arm | 32 |
| Traffic split | 50/50 |
| Test duration | 2 weeks |
| Significance threshold | 5% |

## Control vs. Variant
- **Control (A):** Coordinators use the current RouteLogic app, unchanged. After assigning routes, they dig through menus to reach compliance, handoff and the daily report, alongside features they don't use (financial reporting, AI ETAs, manager analytics). Progress isn't saved if they're interrupted, and driver status sits on a separate screen.

Moment of misery: just after assigning routes, the coordinator spends almost 15 minutes on compliance checks that should take 3, while drivers message in and the dashboard falls behind. With handoff and reporting still to do, they give up and run the rest of the shift from WhatsApp.

What it produces: 94% load the fleet view and 71% assign routes, but only 48% log compliance (14.6 min against a 3-min benchmark), 31% complete handoff (11.3 min against 4.5) and 18% file the daily report (9.7 min against 3).
- **Variant (B):** The change: a coordinator dashboard in the existing app, from the M4 PRD.

Screen 1, coordinator home: header (coordinator name, shift date, shift clock); three workflow buttons, each opening its step in one tap (Compliance checks, Shift handoff, Daily report); a "Resume" button whenever a step is unfinished; a driver status strip showing each driver's status and when it last updated; no manager features.

Screen 2, compliance check: back to home (1 tap);  the existing compliance fields, unchanged, with required items marked; a "Saved" indicator; the driver status strip at the top; Submit, disabled until all required items are complete.

Screen 3, shift complete: "Shift complete: all 3 steps logged in RouteLogic"; a note that manager records are updated; Back to home.

Functional requirements:

Compliance, handoff and the daily report each open in 2 taps or fewer from home.
The coordinator home shows only coordinator features; financial reporting, AI ETAs and fleet analytics never appear.
Every field change is saved immediately, with the "Saved" indicator updating within 1 second.
Reopening an unfinished step restores 100% of entered values and lands on the first empty field.
The driver status strip is visible on every screen, with each driver's status and last update time.
- **Held constant (isolation check):** App version and backend
Compliance, handoff and report fields and data
What managers see in reporting and compliance
Route Optimizer and route assignment
Sync speed (reassignment delays are unchanged)
Notifications: Driver Alert Notifications (B6) are switched off for both groups
Onboarding and training
Customer support
Accounts and contracts: both groups are drawn from the same 3 accounts

## Hypothesis
> I believe that B4: Mobile-First Coordinator Dashboard for Fleet coordinator (dispatcher) who manages drivers and routes throughout the shift. will result in Coordinators complete compliance, handoff and the daily report in RouteLogic instead of dropping out after route assignment and switching to WhatsApp., as measured by a +15 pts (18% → 33%). This is the minimum lift that keeps the 50% GA target realistic change in End-to-end workflow completion: the share of coordinator shifts where compliance, handoff and the daily report are all completed in the app. within 2 weeks. We will protect Manager satisfaction with Compliance and Reporting. throughout the test.

## Shipping criteria
> We will **ship** if End-to-end workflow completion: the share of coordinator shifts where compliance, handoff and the daily report are all completed in the app. improves by ≥ +15 pts (18% → 33%). This is the minimum lift that keeps the 50% GA target realistic at 5% and Manager satisfaction with Compliance and Reporting. does not reach Manager CSAT must not fall more than 0.2 points: Compliance must stay at 3.7 or above (from 3.9), and Reporting at 4.3 or above (from 4.5). after 2 weeks.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 2 weeks, no results reviewed before this date.
