# Mobile-First Coordinator Dashboard, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Fleet coordinators

## 1. The Big Picture
- **Vision:** Velocity puts the whole shift in the coordinator's hand: every route, every check and every handoff, one tap from done.
- **Press release:** RouteLogic Velocity: the shift, back in the coordinator's hands

Coordinators keep the fleet moving. They make dozens of decisions an hour while drivers wait for answers, so they shouldn't have to fight their own tools. Velocity gives them a dashboard built only around their work: compliance, handoff and reporting a tap away, live driver status always on screen, and every task picking up exactly where it was left. Everything they don't need is gone, and nothing they need is buried.

The result is a shift run from one place, at the pace the job demands. Coordinators finish what they start, managers get the complete picture they rely on, and RouteLogic becomes the place where the day's work actually gets done.
- **Success metric:** End-to-end workflow completion among coordinators (compliance, handoff and daily report), up from 18% to 50%, supported by step-level completion rates.
- **Guardrail:** Manager satisfaction with Compliance (3.9) and Reporting (4.5), and manager adoption of those features, must not drop.

## 2. The Details
### User stories
- 1.  As a coordinator, I want compliance, handoff and the daily report two taps from my home screen, so that I don't hunt through menus after assigning routes.
- ◦ Each of the three steps opens in 2 taps or fewer from the home screen.
- ◦ No manager-only feature (financial reporting, AI ETAs, fleet analytics) appears on the coordinator home screen.
- 2.  As a coordinator, I want my compliance check to save as I go and reopen where I stopped, so that a driver message doesn't make me start over.
- ◦ Every field entry is saved the moment it changes.
- ◦ Leaving and reopening the step restores every entered value and scrolls to the first empty field.
- ◦ A "Resume compliance" button appears on the home screen while the step is unfinished.
- 3.  As a coordinator, I want live driver status on the same screen as my current task, so that I can check on drivers without leaving the app for WhatsApp.
- ◦ A driver status strip is visible on the home screen and inside every workflow step.
- ◦ Each driver shows a status (On route, Delayed, Completed) and when it last updated.
### Screens to build
- Screen 1 · Coordinator home (entry point)
- • Header: coordinator name, shift date, shift clock
- • Three workflow buttons, each opening its step in one tap: Compliance checks, Shift handoff, Daily report
- • "Resume compliance" (or handoff, or report) button whenever a step is unfinished
- • Driver status strip: 5 sample drivers with status chip and "updated X min ago"
- • No manager features anywhere on the screen
- • Should Have, if capacity allows: a shift checklist showing each step as Not started, In progress or Done
- Screen 2 · Compliance check (feature core)
- • Back to home (1 tap)
- • Checklist of compliance items using the existing fields unchanged, with required items marked
- • "Saved" indicator that updates on every change
- • Driver status strip at the top, collapsible
- • "Submit compliance" button, disabled until all required items are complete
- • Should Have, if capacity allows: a one-tap link to the full live driver view
- Screen 3 · Shift complete (confirmation)
- • Confirmation message: "Shift complete: all 3 steps logged in RouteLogic"
- • Note that the manager's compliance and reporting records are updated
- • "Back to home" button
- • Could Have (V2): an end-of-shift summary with time per step against target and time saved
### Functional requirements
- 1.  Compliance, handoff and daily report each open in 2 taps or fewer from the home screen.
- 2.  The coordinator home screen shows only coordinator features; financial reporting, AI ETAs and fleet analytics never appear.
- 3.  Every field change in a workflow step is saved immediately, and the "Saved" indicator updates within 1 second.
- 4.  Reopening an unfinished step restores 100% of entered values and lands on the first empty field.
- 5.  The driver status strip is visible on every screen, showing each driver's status and last update time.
### Smart behaviors (Situation → Outcome)
- • If the coordinator leaves compliance unfinished → then home shows "Resume compliance", and reopening restores every value and jumps to the first empty field.
- • If a driver's status changes to Delayed while a step is open → then the driver strip highlights that driver, and the open step keeps all entered data.
- • If a step is submitted → then home's main button points to the next unfinished step (and its checklist badge turns Done, if the checklist is built).
- • If the coordinator taps Submit with a required field empty → then Submit stays disabled and the empty field is highlighted by name.
- • If all three steps are submitted → then the app opens Screen 3, Shift complete.
### Technical constraints
- • No external APIs: driver status, compliance items and timings use sample data in the prototype.
- • No login or accounts: the prototype opens straight to one sample coordinator.
- • State held in React useState only: no database, local storage or backend.
- • No new compliance fields or changes to existing ones; the compliance step cannot be submitted while a required field is empty.
- • Mobile layout only, inside the existing app's style; no desktop version.
- • No real notifications, messaging or sync; driver updates are simulated.

## 3. The Logistics
### Features out
- • Shift handoff wizard (B3) and AI report auto-fill (B2): both planned for Next.
- • A new native app or rebuild: Velocity works inside the existing app only, which is what keeps effort at 2.
- • Any change to compliance or reporting data: protects the guardrail.
- • Desktop redesign: the pilot covers mobile only.
### Edge cases & safety guard
- Unhappy paths
- • If the coordinator opens handoff while compliance is unfinished → then allow it; compliance stays In progress with its values kept.
- • If there are no drivers in the sample data → then the driver strip shows "No drivers on shift" instead of an empty space.
- • If every driver is Delayed at once → then the strip lists them all in order of delay, and the open step is not interrupted.
- • If the coordinator taps Submit twice → then the step is logged once and the second tap does nothing.
- • If the page is refreshed → then entered values are lost, because state is useState only; this is a known prototype limit, flagged to testers.
- • If a step runs far past its target → then the coordinator can keep going; no time limit stops them.
- Safety guard: the prototype must NEVER
- • Fill in, suggest or guess a compliance value; every value comes from the coordinator's input.
- • Mark a step Done unless the coordinator submits it with every required field complete.
- • Show a default in an empty field; empty stays empty.
- • Change, add or remove an existing compliance or reporting field.
- • Lose entered values when the coordinator switches between steps.
### Decision log
- Decision
- Keep every compliance field unchanged; make it faster to reach and resume, not shorter
- Why
- Managers rate Compliance 3.9 and depend on the full record. Shortening the form is B1's job, with manager review
- Decision
- Build inside the existing app, and leave sync fixes out
- Why
- Keeps effort at 2 for a 2-engineer, 4-week pilot. The sync delays are real (8–15 min), but fixing them is backend work that would push the pilot past 4 weeks
### Evals
- Eval 1: Resume accuracy
- Target: 100% of entered values restored after leaving and reopening a step.
- How measured: testers fill half a compliance check, switch steps, reopen it and compare the values.
- Eval 2: Time to reach each step
- Target: 2 taps or fewer and under 10 seconds from the home screen for compliance, handoff and the daily report.
- How measured: timed walkthrough with coordinators from the 3 pilot accounts.
- Eval 3: Invented-data trigger (safety)
- Target: 0 cases of a value the coordinator didn't enter, or a step marked Done without a submit.
- How measured: review each test session's saved state against what the tester entered.

## MoSCoW scope
- **Must:** 1. A coordinator home screen with compliance, handoff and the daily report each two taps away. This is the core promise of the feature: coordinators shouldn't have to dig through menus to reach the steps they abandon.; 2, Features coordinators don't use are hidden from their view, such as financial reporting, AI ETAs and the manager analytics. That clutter is what slows them down, so if it stays, the dashboard doesn't solve the problem.; 3. Progress saves automatically and coordinators can pick up where they left off. This addresses the moment of misery directly: coordinators get interrupted by driver messages during compliance, and today that means starting over or giving up.; 4.Live driver status visible on the same screen as the workflow steps. Coordinators shouldn't have to leave their task to check on drivers, since that's exactly when they switch to WhatsApp.
- **Should:** 1. A shift checklist that shows which steps are done and which are left (compliance, handoff, report). Without it, coordinators lose track mid-shift and fall back on WhatsApp.; 2.Compliance drafts saved offline and synced when signal returns.; 3. A one-tap route back to the live driver view from any workflow step.
- **Could:** 1. Coordinators can rearrange their home screen.; 2. A step progress indicator (B5).; 3. An end-of-shift summary showing what was completed and time saved.; 4. Layout adjusted for one-handed use.
- **Won't (now):** 1. The handoff wizard (B3) or AI report auto-fill (B2): both planned for Next.; 2. A new native app or rebuild: this works within the existing app only, which is what keeps effort at 2.; 3. Any changes to compliance or reporting data: this protects the guardrail.; 4. A desktop redesign: the pilot covers mobile only.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
