# GTM Strategy & Success Dashboard (Module 6)

| Field | Value |
|---|---|
| Feature | B11a One-Tap Finish a Stop. One "Finish stop" button, with the photo and required checks on one screen and one confirm. No signal? It's saved on the phone and sends by itself later. It replaces 3 taps across 3 screens (BUG-2055). |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement. Drivers already open the app every shift (Live Dispatch Board, 88%). They don't need to hear about RouteLogic. They need to change one habit: finish the stop in the app, not on paper (5 of 7 keep a paper manifest, UXR-06). Keeping the account follows from that habit.
- **Target audience:** Drivers on routes of 40+ stops with weak or no signal, at current customers. They like the core app (4.3 CSAT) but keep paper as backup. Every driver at a live account gets the feature, but we brief and measure this group first. First the 3 pilot accounts, then one account at a time. We reach them through their dispatchers and operations leads, who switch it on and brief their drivers.

## Launch Tier
- **M, Targeted.** Reach: every driver who finishes stops, the 95% who use the app daily, rolled out one account at a time with a feature flag. Revenue: no new price, but it's our answer to the largest account, which is trialling a competitor. So that one account gets one senior touch: the PM and its account manager brief its operations leadership before the pilot and again at the week-8 decision. Silence risk: high. Drivers who miss the new button keep their paper, and an account that hears nothing sees more of the same. Not L: no new market, no pricing change, no paid media. It's a launch, not a release, because it changes a daily habit. The next slice, B11b (offline stop list and crash fix), just ships with a note.

## Channels
1. **Owned:** In-app tip on the stop card the first time "Finish stop" appears, plus a one-line note the first time "Waiting to send" shows. Drivers open the app every shift, so the message reaches them right when they finish a stop.
2. **Owned:** Customer Success briefs each account's operations lead and dispatchers, with a before-and-after one-pager. The operations lead switches the feature on and runs the shift-start briefing. An account's rollout checklist isn't done until that briefing is ticked off. The largest account hears about it from a person, not from release notes.
3. **Earned:** Driver champions. One or two pilot drivers per depot show the new flow at the shift-start briefing. Drivers keep paper because they don't trust the app. A colleague who used it on a route with no signal is more believable than we are. They start showing it in week 9, after the pilot test. Phase 2 accounts have no pilot drivers yet, so they see a short video of a pilot driver (with consent) until they pick their own champions in week 1.

## Enablement & Assets
- **Customer Success:** a before-and-after one-pager (3 screens become 1 screen and 1 confirm), a 2-minute demo recorded from the prototype, a rollout checklist for each depot, and a talk track for the largest account.
- **Support:** answers to "Why can't I finish?", "What does Waiting to send mean?", "How do I undo?" (from week 9, when Undo is switched on) and "Partial delivery?", plus how to escalate a record that's lost or sent twice.
- **Dispatchers:** a 5-minute briefing card and a note explaining "Pending sync".
- **Account manager:** a renewal one-pager once real pilot results exist.
- **Drivers at Phase 2 accounts:** a 60-second video of a pilot driver.
- No paid channel, because the audience already uses the product.

## Ownership, Budget & Timeline
- **Ownership & budget:** One person owns each activity. Each role is one named person.
  - Thomas (PM): plan, go/no-go, metrics, and the briefing for the largest account's leadership.
  - Engineering lead: flag and rollout per account. Runs a weekly metric query if the pilot dashboard (a Should) isn't built.
  - Pilot designer: in-app tip and wording. Confirms the languages each account needs by week 2.
  - Pilot CS lead: briefings and the enablement kit. Estimates CS hours for Phase 2 by week 6.
  - Support lead: answers and ticket tags, live before the flag goes on in week 2.
  - Account manager: renewal talk with the largest account.
  - Budget: no paid media. Costs extra: CS time to brief every account after the pilot (the pilot team covers only 3), the demo video and the pilot-driver video. Gaps: there's no in-app help today (BUG-2090), so the tip needs engineering time that competes with B11a. If it doesn't fit, we show the tip once and lean on the briefing card. The renewal case study waits for week-8 results.
- **Timeline:** All weeks are proposed.
  - Before week 1: a 4-week build of B11a by 2 engineers, 1 designer and 1 CS lead. The weeks below count from the pilot start.
  - Phase 1, beta (weeks 1–8): 3 pilot accounts, including the largest one. Week 1: flag off, we measure the baseline. From week 2, every pilot driver gets the phone save, and a random half get the new button (the A/B test in Module 5). We pick champions, and the support answers go live. Go/no-go at week 8.
  - Phase 2, launch (weeks 9–12), only if the pilot passes: roll out one account at a time, with a CS briefing first and the in-app tip on day one.
  - Phase 3, post-launch (weeks 13–20): weekly metric review and support ticket themes, and B11b ships as a quiet release, whatever the week-8 result. Decide at week 20.

## Success Metrics
- **Metrics:** All targets are proposed.
  1. First use: 80% of active drivers at a live account finish a stop with the new button in their first week with it.
  2. Stops finished in-app with checks complete: 12.5 points (about +25%) above group A, the drivers in the same accounts who keep today's screens, over weeks 2–8. This is the primary metric from Module 3.
  3. Still using it 4 weeks later: 70% of the drivers who tried it in their first week.
  - Guardrails: Core Dispatch CSAT stays at or above 4.3 for drivers and 4.1 for coordinators. Records stay complete. Zero records lost or sent twice, and zero records still "Waiting to send" when the shift ends.
- **Bad signal to watch for:**
  - Under 50% first use in a driver's first week: the message didn't land. The CS lead re-runs the briefing within a week. Fix the briefing, not the product.
  - Use 4 weeks later below half of first-week users: it's slower or less trusted on a real route than in the demo. Ride along with two drivers before changing anything.
  - In the weekly CS check-in, dispatchers say they still phone drivers to confirm stops: the board isn't trusted yet (BUG-2072). Take it to the roadmap review.
  - Any record lost or sent twice: pause the rollout the same day.
- **Likely post-launch decision:** Iterate. A first slice rarely hits 12.5 points straight away.
  - Iterate at 5 to 12.5 points (about +10% to +25%) with the guardrails holding.
  - Double down at 12.5 points or more: roll out to everyone and pull B11b forward.
  - Pivot if in-app use rises but minutes lost (31 a day today, re-measured at week 8) don't fall.
  - Deprioritise under 5 points by week 8, or if a guardrail breaks.

## Go-to-market summary

An M-sized, targeted launch of One-Tap Finish a Stop to drivers at current customers. The goal is engagement: finish the stop in the app, not on paper. Three channels, no paid media: an in-app tip at the moment of use, a CS-led briefing for operations leads and dispatchers, and pilot-driver champions at shift start. It starts as an 8-week pilot with 3 accounts, including the largest one, which is trialling a competitor. It rolls out one account at a time only if the pilot passes.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Drivers who finish a stop with the new button in their first week | 0% (new feature) | 80% (proposed) | Each driver's first week with it |
| Stops finished in-app with checks complete (primary) | Week 1, flag off (not measured yet, 50% estimated) | +12.5 points (about +25%) vs group A (proposed) | Weeks 2–8 of the pilot |
| First-week users still using it 4 weeks later | No baseline (new feature) | 70% (proposed) | 4 weeks after first use |
| Frontline minutes lost to workarounds per day (north star) | 31 min | Under 15 (proposed) | Re-measured at week 8 and week 20 |
| Guardrail: Core Dispatch CSAT | 4.3 drivers / 4.1 coordinators | Not below 4.3 / 4.1 | Monthly, from week 2 |
| Guardrail: records lost, sent twice, or still waiting at shift end | Not measured yet | 0 | Daily, from week 2 |
