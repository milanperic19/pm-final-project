# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | B4: Mobile-First Coordinator Dashboard (RouteLogic Velocity) |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, Coordinators already use RouteLogic but drop out after assigning routes: only 18% complete the full workflow, and the rest switch to tools like WhatsApp. Velocity's job is to bring them back into the app for compliance, handoff and reporting. Complexity is now the reason most churning accounts give for leaving, and our largest customer is trialling a competitor, so getting deeper use from existing customers matters more right now than reaching new ones.
- **Target audience:** Primary: fleet coordinators (dispatchers) at existing RouteLogic accounts, starting with the 3 pilot accounts and then all current customers at GA.
Secondary: operations managers at enterprise accounts coming up for renewal, especially the account trialling a competitor. They need to see that their coordinators are now using the product fully.

## Launch Tier
- **M, Targeted**, Velocity is for existing customers, not new ones. The audience is coordinators and ops managers at accounts we already serve, and we can reach them directly, so multi-channel reach would be wasted effort. The revenue impact is still high: complexity is the churn reason for 4 of 5 lost accounts, and our largest customer is trialling a competitor .Saying nothing would leave coordinators on other tools and would put renewals at risk, so the launch has to be targeted and deliberate, not minimal.

## Channels
1. **Owned: In-app launch: coordinators land on the new dashboard with a short "What's new" walkthrough. This reaches them at the moment they'd otherwise abandon the workflow.**
2. **Owned: CSM-led rollout to ops managers: a dashboard demo in QBRs and renewal calls, starting with the account trialling a competitor, plus a launch email to coordinators.**
3. **Earned: Pilot customer story: a short case study from the 3 pilot accounts showing completion before and after, shared by CS with other accounts and used in renewal conversations.**

## Enablement & Assets
In-app walkthrough (3 screens) and a coordinator launch email
A one-page guide to the dashboard for CS and Support
A 2-minute demo video for QBRs and product team can join customer calls to support demos.
The pilot case study, with completion before and after
Talking points for CSMs on renewal calls, focused on the account at risk, as well as direct product support

## Ownership, Budget & Timeline
- **Ownership & budget:** PM (me): owns the launch plan, the pilot decision and post-launch metrics, as well as supports with customer walkthroughs and commercial team enablement.
Marketing lead: owns the launch email, in-app walkthrough copy, the pilot case study write-up and CS enablement materials (one-pager and talking points).
Designer: owns the in-app walkthrough design and the 2-minute demo video.
Engineering lead: owns building the dashboard, the feature flag for the pilot and the 10% holdout, and event tracking.
CS lead: owns pilot account recruitment, the QBR and renewal-call rollout (starting with the account trialling a competitor), collecting pilot results for the case study, and briefing support.

Flag: Marketing isn't part of the core team (2 engineers, 1 designer, 1 CS lead). If no marketer is available, the PM owns all enablement and launch communications: the launch email, walkthrough copy, the case study, the CS one-pager and talking point
- **Timeline:** Phase 1, beta (weeks 1–4): weeks 1–2 build the dashboard and recruit the 3 pilot accounts; weeks 3–4 run the 2-week A/B test, with a stop check at the end of week 3. Decide at the end of week 4.
Phase 2, launch (week 5): roll out to all coordinators, with the in-app walkthrough and launch email live. CSMs demo it to ops managers, starting with accounts up for renewal.
Phase 3, post-launch (weeks 5–8+): a 10% holdout for 4 weeks to confirm the lift lasts, publish the pilot case study, and gather coordinator feedback for other features being made (B1, B2 and B3).

## Success Metrics
- **Metrics:** 1. End-to-end workflow completion: from 18% to at least 33% in the pilot, and towards 50% after GA.
2. Dashboard adoption: at least 70% of coordinators use the dashboard weekly within 30 days of GA.
3. Compliance completion time: the average time coordinators spend logging compliance falls from 14.6 minutes to 10 minutes or less within 30 days of GA.
- **Bad signal to watch for:** Completion rises but compliance quality falls. If more coordinators finish the workflow while compliance audit failures or manager complaints go up, coordinators are rushing through the checks to finish, and the data managers rely on gets worse. That puts the buyers, and the renewals, at risk.
- **Likely post-launch decision:** Iterate: keep the dashboard and bring B1 (faster compliance form) forward. The trigger: dashboard adoption is at least 70% but the completion lift is under 15 points. If the lift is 15 points or more, double down and roll out B3 and B2 as planned.
