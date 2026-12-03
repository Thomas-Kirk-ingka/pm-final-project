# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** A delivery driver who works a long route of 40+ stops, often with weak or no signal.
- **Goal , what this user is ultimately trying to achieve:** Complete each stop quickly and never lose the route.
- **Friction / moment of misery , the specific pain blocking their goal:** Marking a stop delivered takes 3 taps across 3 screens (BUG-2055, UXR-01). The app crashes mid-route with 40+ stops (BUG-2031), and offline mode doesn't cache the stop list (BUG-2050).
- **Current workaround , the external tool or manual process they rely on (M2):** 5 of 7 drivers carry a paper manifest and text the dispatcher (UXR-06), with WhatsApp and screenshots as backup.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must protect enterprise renewals by fixing the slow, fragile steps drivers face to finish a stop (3 taps across 3 screens, BUG-2055, plus crashes and a blank offline route), which push frontline teams onto paper, texts and WhatsApp.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For drivers on long, low-signal routes, and the dispatchers who rely on their data, we will make finishing a stop one quick, dependable step (proof and required checks included), keeping advanced tools out of the way, because frontline workarounds are already eroding trust in the product and putting renewals at risk.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** Not used for RouteLogic (StreamLine-only).
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** Not used for RouteLogic (StreamLine-only).
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** Not used for RouteLogic (StreamLine-only).
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:**
  - **Mostly noise.** Drivers use three features a lot: Live Dispatch Board (88%), Route Optimizer (72%) and Compliance Checklist (64%). Reporting (3%), Scheduling (15%) and AI ETAs (11%) sit unused. That fits "buried under features" (BUG-2079).
  - **Not the whole story.** My driver uses the core every day, so unused tools are not the pain. The pain sits inside the core flow. Drivers add paper because they have no other way.
  - **Scheduling (42%) is a coordinator tool.** It does not match my driver's misery. It needs its own check and is not part of this bet.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:**
  - **The desk, not the route.** This data is about coordinators, so it does not test my driver's hack. The biggest gap is Compliance Checks (+11.6 min, 14.6 vs 3.0), then Shift Handoff (+6.8) and Daily Report (+6.7).
  - **Compliance matters to drivers too.** They use it a lot (64%). It is the one slow step they cannot skip, so I fold it into the bet.
  - **Data check.** The "69% abandon after Route Assignment" line does not match the funnel. Only 23 points are lost there (71% → 48%). 69% is the whole drop from 100% to 31% at Shift Handoff. I use the funnel numbers.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:**
  - **Closest cell: Drivers × Core Dispatch (4.3).** It is green, so it contradicts my first story. Drivers like the core. What is slow and fragile are the must-do steps around each stop. The heatmap is an average, so this is an assumption.
  - **Compliance is the one weak cell drivers use every day** (64% use, 2.8). Coordinators rate it lowest (2.2). Reporting (1.1) is barely used (3%), so it is plain noise.
  - **The urgency is real.** Coordinator NPS went from +18 to −12. Time lost went from ~9 to 31 min/day. 4 of 5 accounts cite complexity (up from 1 of 8). NPS is coordinator-only, so it speaks more for dispatch than for drivers.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Marking a stop delivered takes 3 taps across 3 screens (BUG-2055). The app crashes mid-route at 40+ stops (BUG-2031). Offline mode does not cache the stop list (BUG-2050). Proof photos fail about 35% of the time (BUG-2061). So 5 of 7 drivers keep a paper manifest and text the dispatcher (UXR-06).
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Driver numbers first: the Compliance Checklist is used by 64% of drivers but rated 2.8 CSAT. Frontline use clusters on three features (Live Dispatch Board 88%, Route Optimizer 72%, Compliance 64%). Why now: 31 min/day lost to workarounds (up from ~9; Snapshot 2 points mainly to compliance checks), coordinator NPS +18 to −12, and 4 of 5 accounts cite complexity (up from 1 of 8).
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** A delivery driver on a long route of 40+ stops, often with weak or no signal. They like the core (4.3 CSAT, 88% use). The must-do steps around each stop are slow and fragile.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Finishing a stop takes too many slow, fragile steps (delivered, proof photo, compliance checks), so drivers fall back on paper and texts.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Optimizing the existing, mapped to AARRR Retention. Drivers finish stops in the app and dispatch gets dependable data. Fewer workarounds mean more trust and less churn risk at renewal.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Stops finished in-app with checks complete: 12.5 points above group A, the drivers who keep today's flow (about +25% on a 50% estimated baseline, proposed). Supporting: median time to finish a stop. No measured baseline yet. Week 1 sets it.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Core Dispatch CSAT must not fall below 4.3 (drivers) and 4.1 (coordinators). Compliance records stay complete, to protect the enterprise buyer. Crash rate and photo success are not guardrails, because this bet fixes them.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 8 weeks. Week 1 sets the baseline with the flag off. In weeks 2–8, drivers with the new flow (group B) are compared with drivers who keep today's flow (group A), read once at the end of week 8 (Module 5). All thresholds are proposed. Ship at 12.5 points or more above group A (about +25%) with the guardrails holding. Iterate at 5 to 12.5 points. Kill under 5 points (about +10%), or if a guardrail breaks. Pivot if in-app share rises but minutes lost do not fall.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on 3 taps across 3 screens to mark a stop delivered (BUG-2055), 5 of 7 drivers on paper backup, and a compliance checklist used daily (64%) but rated 2.8, I believe that solving the slow, fragile steps to finish a stop for drivers on long, low-signal routes will bring their work back into the app, as measured by a 25% rise (proposed) in stops finished in-app with checks complete. I will protect Core Dispatch CSAT (4.3) and decide go/no-go after an 8-week pilot.

## What changed since my hook
I thought drivers were buried under features. They use three, and like them. What slows them down is the must-do work around each stop.

So the bet stays driver-led, with dispatcher data as the dependency. Compliance moves in: drivers use it daily (64%) and rate it 2.8.

## Essential or noise? The feature audit
The brief asks what to strip. The usage data gives a clear answer.

| Feature | Drivers use it | Who it's really for | Call |
|---|---|---|---|
| Live Dispatch Board | 88% | Drivers and dispatchers | Essential. Keep it up front. |
| Route Optimizer | 72% | Drivers | Essential. Keep it up front. |
| Compliance Checklist | 64%, rated 2.8 | Drivers, and the enterprise buyer | Essential, but slow. Fix it (B11a now, B1 next). |
| Scheduling | 15% | Coordinators (42%) | Keep it for coordinators. Hide it from drivers. |
| AI ETAs | 11% | Not clear yet | Noise for now. It waits in Later (B7). |
| Reporting | 3%, rated 1.1 | Managers (86%, rated 4.5) | Keep it for managers. Hide it from drivers. |

**So Velocity strips steps, not features.** Enterprise tools stay with the people who use them. Drivers get a short path through the three they need. Hiding by role isn't part of this pilot. We test it with admin users before we hide anything.

## Finalized product hypothesis
Based on 3 taps across 3 screens to mark a stop delivered (BUG-2055), 5 of 7 drivers on paper backup, and a compliance checklist used daily (64%) but rated 2.8, I believe that solving the slow, fragile steps to finish a stop for drivers on long, low-signal routes will bring their work back into the app, as measured by a 25% rise (proposed) in stops finished in-app with checks complete. I will protect Core Dispatch CSAT (4.3) and decide go/no-go after an 8-week pilot.

## Success metrics
| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Frontline minutes lost to workarounds per day | North-star (output) | 31 to under 15 (proposed). It was ~9 two years ago. | Time lost is what drives complexity churn and the NPS fall. |
| Stops finished in-app with checks complete | Leading indicator (input) | 12.5 points above group A (about +25%, proposed) | Shows work moving off paper and texts. |
| Core Dispatch CSAT, compliance record completeness | Guardrail | Not below 4.3 drivers / 4.1 coordinators. Records stay complete. | Protects what drivers like and what the enterprise buyer needs. |

## Assumptions to check
- Where the checklist sits in the driver's day: at shift start or at each stop.
- Whether the 3 screens in BUG-2055 include the proof and check steps.
- There is no baseline yet for in-app share.
