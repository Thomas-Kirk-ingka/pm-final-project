# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A delivery driver on a long route of 40+ stops, often with weak or no signal. They want to finish each stop quickly and never lose the route.
- **Primary success metric (M3), your leading indicator:** Stops finished in-app with checks complete: +25% vs the pilot baseline (proposed).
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
  - **B11** One-Tap Finish a Stop: V5 / E4 → **No change**. I'd keep it Now, as a first slice only. Slice 1 is one tap for delivered, proof and checks. Slice 2 is the offline cache and photo retry.
  - Everything else: I kept the AI scores (B2 2/4, B4 2/4, B5 2/1, B7 1/2, B8 1/4, B9 2/3, B10 1/2).
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:**
  - Mostly no. The AI already scored the Sales and Legal asks low: B8 Fleet Analytics V1 (Sales), B9 Audit Export V2 (Legal/CS), B10 Training V1 (CS). I agree. Managers already rate Reporting 4.5 (86% use), so B8 adds nothing to our metric.
  - Closest miss: B6 Driver Alert Notifications, V3. The M2 interview raised it, but the pain we measured is dispatcher-side reassignment lag (BUG-2044). Alerts don't make a driver finish a stop in-app. So V2.
  - One more to watch: B4 Mobile-First Coordinator Dashboard. Same "2 taps" promise as B11, but for the desk. The AI kept it V2, and I cut it.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:**
  - B1 effort. It is a pre-fill on a checklist drivers already use (64%, CSAT 2.8), so E3 becomes E2 and it is a Quick Win.
  - B3 value. Snapshot 2 shows the handoff gap (11.3 vs 4.5 min) and the funnel drop from 48% to 31%. Easy to miss when you only look at the driver. V2 becomes V3. It is still a Fill-In by the rule, so it is kept in Next on purpose (dispatcher data is the dependency).

### Final scores
| ID | Value | Effort | Quadrant | Decision | One-line rationale |
|---|---|---|---|---|---|
| B1 | 4 | 2 | Quick Win | Now | Drivers use the checklist daily (64%) but rate it 2.8. A pre-fill is a small change. |
| B2 | 2 | 4 | Time Sinker | Later | Reports are not the stop bottleneck. AI-filled checks risk incomplete records. |
| B3 | 3 | 2 | Fill-In | Next | Second-biggest time gap (+6.8 min). Dispatcher data is our dependency. |
| B4 | 2 | 4 | Time Sinker | Cut | B11 gives the driver the same two-tap promise. |
| B5 | 2 | 1 | Fill-In | Cut | Cheap, but it does not make finishing faster. Fold it into the B11 design. |
| B6 | 2 | 3 | Time Sinker | Later | The measured pain is dispatcher-side reassignment lag (BUG-2044). |
| B7 | 1 | 2 | Fill-In | Cut | 11% adoption. No link to stops finished with checks. |
| B8 | 1 | 4 | Time Sinker | Cut | Managers already rate Reporting 4.5 (86% use). Keep it, hide by role. |
| B9 | 2 | 3 | Time Sinker | Later | It helps audits after the stop, not finishing it. |
| B10 | 1 | 2 | Fill-In | Cut | The misery is the driver's, not the new coordinator's. |
| B11 | 5 | 4 | Major Project | Now (slice 1), Next (slice 2) | One tap saves delivered, proof and checks together. Replaces 3 taps across 3 screens (BUG-2055). |

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:**
  - **B11a: One-Tap Finish a Stop, first slice.** One tap saves delivered, proof photo and required checks together. It replaces 3 taps across 3 screens (BUG-2055) and moves the primary metric directly. It's also the feature I'll prototype in Lab 2.
  - **B1: One-Click Compliance Checklist.** It pre-fills the checklist drivers use daily (64%) but rate 2.8. It's a Quick Win, because the checklist already exists. If capacity is tight, I'll build it inside B11a.
- **What I cut, and the “no” I’m protecting the scope from:** I cut B4 Mobile-First Coordinator Dashboard, B5 Step Progress Indicator, B7 Contextual AI ETA Display, B8 Fleet Analytics Manager View, and B10 In-App Coordinator Training. The "no" I'm protecting the scope from is desk and Sales features. They don't help a driver finish a stop faster, and every one we add delays the one-tap stop in a 4-week pilot with 2 engineers. Managers already rate Reporting 4.5, so B8 is not rebuilt. I keep Reporting and hide it by role.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://github.com/Thomas-Kirk-ingka/pm-final-project/blob/main/04-roadmap/routelogic-velocity-roadmap.png

## Roadmap

![Roadmap](routelogic-velocity-roadmap.png)

The HTML version is clickable: open `routelogic-velocity-roadmap.html` to filter by lane and search.

**Now** (weeks 1-4, pilot with 3 accounts)
- **B11a One-Tap Finish a Stop (first slice).** One tap saves delivered, proof and checks together. It replaces 3 taps across 3 screens (BUG-2055).
- **B1 One-Click Compliance Checklist.** Drivers use it daily (64%) but rate it 2.8. A pre-fill is a small change.

**Next** (weeks 5-8)
- **B11b One-Tap Finish a Stop (offline stop list + photo retry).** Fixes BUG-2050 and BUG-2061 (~35% of photo uploads fail).
- **B3 Shift Handoff Wizard.** Handoff is the second-biggest time gap (+6.8 min). Dispatcher data is our dependency.

**Later**
- **B6 Driver Alert Notifications.** The measured pain is dispatcher-side reassignment lag (BUG-2044).
- **B9 Compliance Audit Trail Export.** It helps audits after the stop, not finishing it.
- **B2 Smart Daily Report Auto-Fill.** Reports are not the stop bottleneck. AI-filled checks risk incomplete records.

**Cut** (the no we protect)
- **B4 Mobile-First Coordinator Dashboard.** B11 gives the driver the same two-tap promise.
- **B5 Step Progress Indicator.** Cheap, but it does not make finishing faster. Fold it into the B11 design.
- **B7 Contextual AI ETA Display.** 11% adoption. No link to stops finished with checks.
- **B8 Fleet Analytics Manager View.** Managers already rate Reporting 4.5 (86% use). Keep it, hide by role.
- **B10 In-App Coordinator Training.** The misery is the driver's, not the new coordinator's.

## High-level product roadmap

_(not filled in)_

## PRD snippets

_(not filled in)_

## Wireframes / prototype

_(not filled in)_
