# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A delivery driver on a long route of 40+ stops, often with weak or no signal. They want to finish each stop quickly and never lose the route.
- **Primary success metric (M3), your leading indicator:** Stops finished in-app with checks complete: 12.5 points above group A, the drivers who keep today's flow (about +25%, proposed).
- **Moment of misery (M2), the specific friction blocking the goal:** Finishing a stop takes too many slow, fragile steps. Marking delivered takes 3 taps across 3 screens (BUG-2055), and the app crashes at 40+ stops (BUG-2031). Offline doesn't cache the stop list (BUG-2050). So 5 of 7 drivers keep a paper manifest and text the dispatcher (UXR-06).
- **Guardrail metric (M3), what must not drop or break:** Core Dispatch CSAT must not drop below 4.3 (drivers) and 4.1 (coordinators). Compliance and proof records must stay complete.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):**
  - **B1 One-Click Compliance Checklist:** The checks are our biggest measured gap: 14.6 vs 3.0 min, and drivers rate it just 2.8. Pre-filling it goes straight at our metric. It's a form change, so it's doable in 4 weeks.
  - **B5 Step Progress Indicator:** It's tiny to build and cheap to try. It's an instinct pick, though. It makes the flow clearer but doesn't make it faster.
  - **B6 Driver Alert Notifications:** It targets drivers, and push infrastructure is usually already there. It helps with reassignment lag (BUG-2044), not with finishing a stop.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):**
  - **B1** One-Click Compliance Checklist: V4 / E3 (Major Project) → **V4 / E2 → Quick Win**. The checklist already exists and drivers use it daily (64%). Pre-filling a form is smaller than a new flow. It directly targets our "cut compliance friction" goal and the checks-complete half of the metric.
  - **B3** Shift Handoff Wizard: V2 / E2 → **V3 / E2**. Snapshot 2 shows handoff is the second-biggest time gap (11.3 vs 4.5 min, +6.8) and the funnel drops from 48% to 31% there. Dispatcher data is the dependency for our bet. It's not a 5, because it doesn't move the driver metric.
  - **B6** Driver Alert Notifications: V3 / E3 → **V2 / E3**. The pain we measured is reassignment lag on the dispatcher side (BUG-2044). Alerts don't make a driver finish a stop in-app.
  - **B11** One-Tap Finish a Stop: V5 / E4 → **No change**. I'd keep it Now, as a first slice only. Slice 1 is one tap for delivered, proof and checks, saved on the phone and sent later if there is no signal. Slice 2 is the offline stop list and the crash fix.
  - Everything else: I kept the AI scores (B2 2/4, B4 2/4, B5 2/1, B7 1/2, B8 1/4, B9 2/3, B10 1/2).
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:**
  - Mostly no. The AI already scored the Sales and Legal asks low: B8 Fleet Analytics V1 (Sales), B9 Audit Export V2 (Legal/CS), B10 Training V1 (CS). I agree. Managers already rate Reporting 4.5 (86% use), so B8 adds nothing to our metric.
  - Closest miss: B6 Driver Alert Notifications, V3. The M2 interview raised it, but the pain we measured is dispatcher-side reassignment lag (BUG-2044). Alerts don't make a driver finish a stop in-app. So V2.
  - One more to watch: B4 Mobile-First Coordinator Dashboard. It is a coordinator tool, not the driver's finish. The AI kept it V2, and I put it in Not doing.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:**
  - B1 effort. It is a pre-fill on a checklist drivers already use (64%, CSAT 2.8), so E3 becomes E2 and it is a Quick Win.
  - B3 value. Snapshot 2 shows the handoff gap (11.3 vs 4.5 min) and the funnel drop from 48% to 31%. Easy to miss when you only look at the driver. V2 becomes V3. It is still a Fill-In by the rule, so it is kept in Next on purpose (dispatcher data is the dependency).

### Final scores
| ID | Value | Effort | Quadrant | Decision | One-line rationale |
|---|---|---|---|---|---|
| B1 | 4 | 2 | Quick Win | Next | Drivers use the checklist daily (64%) but rate it 2.8. A pre-fill is a small change. It waits until after the A/B test, so the test changes one thing. |
| B2 | 2 | 4 | Time Sinker | Later (deferred) | Reports are not the stop bottleneck. AI-filled checks risk incomplete records. |
| B3 | 3 | 2 | Fill-In | Next | Second-biggest time gap (+6.8 min). Dispatcher data is our dependency. |
| B4 | 2 | 4 | Time Sinker | Not doing | A coordinator tool. It does not help a driver finish a stop. |
| B5 | 2 | 1 | Fill-In | Later (spare capacity) | Cheap, but it does not make finishing faster. Fold it into the B11 design. |
| B6 | 2 | 3 | Time Sinker | Later (deferred). Small fake-door test in Next | The measured pain is dispatcher-side reassignment lag (BUG-2044). |
| B7 | 1 | 2 | Fill-In | Later (spare capacity) | 11% adoption. No link to stops finished with checks. |
| B8 | 1 | 4 | Time Sinker | Not doing | Managers already rate Reporting 4.5 (86% use). Keep it, hide by role. |
| B9 | 2 | 3 | Time Sinker | Later (deferred) | It helps audits after the stop, not finishing it. |
| B10 | 1 | 2 | Fill-In | Later (spare capacity) | The misery is the driver's, not the new coordinator's. |
| B11 | 5 | 4 | Major Project | Now (slice 1), Next (slice 2) | One tap saves delivered, proof and checks together. Replaces 3 taps across 3 screens (BUG-2055). |

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:**
  - **One item, on purpose: B11a One-Tap Finish a Stop, first slice.** One tap saves delivered, proof photo and required checks together. It replaces 3 taps across 3 screens (BUG-2055) and moves the primary metric directly. It's the feature I prototyped in Lab 2.
  - **Why not 2 to 3 quick wins?** My only Quick Win is B1, the checklist pre-fill. It waits in Next, so the A/B test (Module 5) changes one thing. We build it during the pilot and switch it on after the week-8 read.
- **What I cut, and the “no” I’m protecting the scope from:** Not doing: B4 Mobile-First Coordinator Dashboard and B8 Fleet Analytics Manager View. The Fill-Ins (B5, B7, B10) are not cut. They wait in Later as spare capacity. The "no" I'm protecting the scope from is desk and Sales features. They don't help a driver finish a stop faster, and every one we add delays the one-tap stop, which has 4 weeks and 2 engineers to ship. Managers already rate Reporting 4.5, so B8 is not rebuilt. I keep Reporting and hide it by role.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://github.com/Thomas-Kirk-ingka/pm-final-project/blob/main/04-roadmap/routelogic-velocity-roadmap.png

## Roadmap

The HTML version is clickable. It has Team, Leader and Matrix views, plus lane, theme and search filters. Click a card for its evidence.

- Live page: https://thomas-kirk-ingka.github.io/pm-final-project/04-roadmap/routelogic-velocity-roadmap.html
- Code: `04-roadmap/routelogic-velocity-roadmap.html`

*Last reviewed: 2 December 2026. Next review: after the week-8 read.*

**Now** (4 weeks to build, then the 8-week pilot with 3 accounts)
- **B11a One-Tap Finish a Stop (first slice).** One tap saves delivered, proof and checks together, on the phone if there is no signal, and sends later (BUG-2061, ~35% of photo uploads fail). It replaces 3 taps across 3 screens (BUG-2055).

**Next** (built during the pilot, switched on after the week-8 read)
- **B1 One-Click Compliance Checklist.** Drivers use it daily (64%) but rate it 2.8. A pre-fill is a small change. It waits so the A/B test changes one thing. Pre-fill never confirms a check for the driver.
- **B11b One-Tap Finish a Stop (second slice: offline stop list + crash fix).** Fixes BUG-2050 and BUG-2031. It's the biggest build (effort 4), so it's built during the pilot and ships in weeks 13–20, sooner if the pilot passes. It ships whatever the week-8 result: a crash fix helps every driver.
- **B3 Shift Handoff Wizard.** Handoff is the second-biggest time gap (+6.8 min). Dispatcher data is our dependency. It is a Fill-In by the rule, and we keep it in Next on purpose.
- **B6 Driver Alerts fake door (small test).** A button that counts taps. Nothing is built. It sits off the finish-a-stop screen. A tap shows interest, not proof it helps, so we follow up with drivers.
- **Build order during the pilot:** B1 first. It's small, so it's ready after the week-8 read. Then B11b, the big one. B3 and the fake door fit in around them.

**Later: spare capacity (Fill-Ins)**
- **B5 Step Progress Indicator.** Cheap, but it does not make finishing faster. Fold it into B11 when there is room.
- **B7 Contextual AI ETA Display.** 11% adoption. No link to stops finished with checks.
- **B10 In-App Coordinator Training.** The misery is the driver's, not the new coordinator's.

**Later: deferred (Time Sinkers)**
- **B6 Driver Alert Notifications.** The measured pain is dispatcher-side reassignment lag (BUG-2044).
- **B9 Compliance Audit Trail Export.** It helps audits after the stop, not finishing it.
- **B2 Smart Daily Report Auto-Fill.** Reports are not the stop bottleneck. AI-filled checks risk incomplete records.

**Not doing** (the no we protect)
- **B4 Mobile-First Coordinator Dashboard.** A coordinator tool. It does not help a driver finish a stop.
- **B8 Fleet Analytics Manager View.** Managers already rate Reporting 4.5 (86% use). Keep it, hide it by role, don't rebuild.

## High-level product roadmap

![Roadmap, leader view](routelogic-velocity-roadmap-leader.png)

![Effort vs value matrix](routelogic-velocity-matrix.png)

Live page: https://thomas-kirk-ingka.github.io/pm-final-project/04-roadmap/routelogic-velocity-roadmap.html

Work is grouped by theme, so every item says which outcome it moves.

| Theme | Items | Lane |
|---|---|---|
| Finish fast | B11a now, B1 next (B5 waits in Later) | Now, then Next |
| Never lose the route | B11b | Next |
| Dispatcher in sync | B3 (B6 deferred) | Next |
| Learn cheaply | B6 fake door | Next |

**70 / 20 / 10 split (proposed).** About 70% core (B11a, B11b, B1). About 20% adjacent (B3). About 10% explore (the B6 fake door).

**Not doing:** B4 and B8. Desk and Sales features are protected from scope. Reporting stays, hidden by role.

## PRD snippets

The full simplified PRD is in [`prd-and-prototype.md`](prd-and-prototype.md). The short version:

- **Vision:** Finish a stop in one tap, even on a long route with weak signal.
- **Press release:** Drivers finish a stop with one tap. Proof and required checks are included. If the phone has no signal, the stop is kept and sent later.
- **Must-have:** one screen and one confirm for delivered, proof photo and required checks.
- **Smart behaviours:** a missing photo or check blocks the finish. No signal? The stop is saved on the phone, marked "waiting to send", and sends by itself. Undo lasts 5 seconds, switched on after the A/B test.
- **Not now:** offline stop list and crash fix (B11b), alerts, reports.

## Wireframes / prototype

![One-tap finish flow](prototype/one-tap-finish-flow.png)

- Live prototype: https://thomas-kirk-ingka.github.io/pm-final-project/04-roadmap/prototype/one-tap-finish-prototype.html
- Code: `04-roadmap/prototype/one-tap-finish-prototype.html`
- It uses 4 invented placeholder stops, not real data.
