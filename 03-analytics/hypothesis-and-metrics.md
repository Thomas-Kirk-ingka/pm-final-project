# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** A delivery driver who works a long route of 40+ stops, often with weak or no signal.
- **Goal , what this user is ultimately trying to achieve:** Complete each stop quickly and never lose the route.
- **Friction / moment of misery , the specific pain blocking their goal:** Marking a stop delivered takes 3 taps across 3 screens (BUG-2055, UXR-01). The app crashes mid-route with 40+ stops (BUG-2031), and offline mode doesn't cache the stop list (BUG-2050).
- **Current workaround , the external tool or manual process they rely on (M2):** 5 of 7 drivers carry a paper manifest and text the dispatcher (UXR-06), with WhatsApp and screenshots as backup.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must protect enterprise renewals by fixing a driver and dispatcher experience that is buried under features (marking a stop delivered takes 3 taps across 3 screens, BUG-2055) and unreliable in the field, which pushes frontline teams onto paper, texts and WhatsApp.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For frontline dispatchers and coordinators, and the drivers they coordinate, we will make core actions (Start Route, Mark Delivered) fast and the data dependable, keeping advanced tools out of the way, because frontline workarounds are already eroding trust in the product and putting renewals at risk.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story?:** N/A (StreamLine path)
- **Do the retention patterns align with the workaround your M2 persona used?:** N/A (StreamLine path)
- **Does the LTV gap and the content mix confirm the moment of misery your persona described?:** N/A (StreamLine path)
- **Does the low adoption confirm your persona is burdened by tools they don't use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:**
  - **It confirms the noise.** Drivers use only 3 features heavily: Live Dispatch Board (88%), Route Optimizer (72%) and Compliance Checklist (64%). Financial Reporting (3%), Shift Scheduling (15%) and AI Predictive ETAs (11%) sit well below 25%. Drivers carry a suite that is mostly not theirs, which matches the "buried under features" part of my hook (BUG-2079, core actions 2-3 levels deep).
  - **Pivot check.** My driver is highly active in the core features, so the friction is not about unused tools. It is inside the core flow: 3 taps to mark delivered (BUG-2055), crashes (BUG-2031) and no offline cache (BUG-2050). High adoption plus high friction means drivers have no alternative, so they add paper and texts on top. That strengthens the hook. The Compliance Checklist (64%, flagged high friction) may be a second driver friction point that my research did not cover.
  - **Scheduling at 42% for coordinators.** It does not match my M2 moment of misery, which belongs to the driver (mark delivered, offline). Scheduling is a planning tool, so this is an adoption gap that needs its own check and is not part of the core Velocity bet.
  - **Caveat.** Adoption shows what people use, not how well it works, so these numbers can't confirm the 3-tap or crash pain on their own.
- **Does the workflow data match the manual process or hack you documented in M2?:** This data is about coordinators, so it does not directly test my driver persona.
  - **Mismatch with my M2 hack.** The driver's workaround (paper manifest and texts to the dispatcher) comes from the field: mark delivered (BUG-2055), crashes and no offline cache. None of those steps appear in this workflow. The data is about the desk, not the route.
  - **What it does explain.** The biggest gaps are Compliance Checks (+11.6 min, 14.6 vs 3.0), Shift Handoff (+6.8) and Daily Report (+6.7). Coordinators are drowning in admin steps, which supports "buried under features" and the pattern behind the workarounds: when the tool is slow, people leave it.
  - **Pivot check.** The bottleneck in the table (compliance) is not where my driver struggles. The honest read is that it confirms the product is slow for the frontline, but the strongest evidence is coordinator-side. So the dispatcher is the data dependency for the driver-led bet.
  - **Data check.** The "69% abandon after Route Assignment" line does not match the funnel. Only 23 points are lost after assignment (71% to 48%). 69% is the total drop from 100% to 31% at Shift Handoff. I cite the funnel numbers, not the 69% sentence.
- **Look at the CSAT heatmap. Which cell most directly maps to your persona's friction? How does the NPS trend justify the urgency of your M1 Problem Hook?:**
  - **Closest cell: Drivers x Core Dispatch (4.3).** It is green, so it contradicts my story. Mark Delivered, offline and crashes all sit in core dispatch, yet drivers rate it 4.3, and 88% use it. My pain is not "the core is bad" but "the core breaks in the field": weak signal, long routes, crashes at 40+ stops. Drivers like the tool and still don't trust it when it matters. This is an assumption, because the heatmap is an average and does not separate field conditions.
  - **Where the heatmap is red.** Drivers rate Compliance 2.8, Scheduling 1.9, Reporting 1.1 and AI 2.1. Reporting at 1.1 is barely used (3%), so it is noise, which supports "strip the legacy noise". Compliance is the one red cell where drivers are also heavy users (64%), and coordinators rate it lowest (2.2), so it is the strongest cross-role pain in the data.
  - **NPS and urgency.** Coordinator NPS went from +18 to -12. Daily time lost went from 9 to 31 minutes (3.4x). Complexity is a churn reason for 4 of 5 accounts, up from 1 of 8. These support the renewal risk in my hook. NPS is coordinator-only, so it backs the dispatcher side more than the driver side.
  - **Pilot signal.** Route-assign speed is up 34% in the Velocity pilot, an early sign that simplifying core actions works.

## What changed since my hook
My hook said the pain was "too many features". The data moved it: the core is liked (4.3 driver CSAT, 88% adoption) but breaks in the field (3 taps, crashes at 40+ stops, no offline cache). So the bet is now driver-led, with dispatcher data as the dependency.

Compliance (drivers 2.8, coordinators 2.2, +11.6 min) is the strongest cross-role pain, so it is a candidate for "later". It is not in this bet because my driver evidence (BUG-2055, BUG-2031, BUG-2050) points at the core flow, and I have no qualitative research on compliance yet.

## Step 3 · Craft your hypothesis
- **Persona framing:** Frontline, driver-led, with dispatcher data as the dependency.
- **Qualitative evidence (from M2):** Marking a stop delivered takes 3 taps across 3 screens (BUG-2055, UXR-01). The app crashes mid-route with 40+ stops (BUG-2031), and offline mode doesn't cache the stop list (BUG-2050). So 5 of 7 drivers carry a paper manifest and text the dispatcher (UXR-06).
- **Quantitative evidence (from M3):** Frontline time lost to manual workarounds is 31 min/day, up from ~9 (3.4x). Coordinator NPS went from +18 to -12. 4 of 5 accounts now cite complexity as a churn reason, up from 1 of 8. Drivers use the Live Dispatch Board heavily (88%) and rate Core Dispatch 4.3, but rate Compliance 2.8, Scheduling 1.9 and Reporting 1.1. The Velocity pilot raised route-assign speed by 34%.
- **Persona:** A delivery driver on a 40+ stop route with weak or no signal, who wants to complete each stop quickly and never lose the route. Confirmed: they use the core heavily (88%) and like it (4.3 CSAT). The friction is that it is slow and unreliable in the field.
- **Problem:** Marking a stop delivered is slow and unreliable on long, low-signal routes, so drivers fall back on paper and texts.
- **Strategic outcome:** Frontline work moves from paper and texts into the app, and dispatchers get dependable live data. Less lost time and better trust should mean lower churn risk at renewal.
- **Bet type and AARRR stage:** Optimizing the existing. It maps to AARRR Retention (renewals), with NPS as the Referral signal.
- **Segment to check:** The 4.3 driver Core Dispatch CSAT is an average that can hide field conditions (weak signal, 40+ stops, Android 12/13 per BUG-2031). I will slice the pilot by those.

### Metrics
- **Primary (Input, leading):** Share of stops marked delivered in-app (not via paper or text) on 40+ stop routes. Target: +[X] percentage points, to be set from a pilot baseline.
- **Supporting (Input):** Median taps and time per delivery.
- **Output (lagging, watch only):** Time lost per day (31 min today), coordinator NPS (-12 today), renewals / churn.
- **Guardrails (a line not to cross, no target):** Core Dispatch CSAT (drivers 4.3, coordinators 4.1), crash rate, proof-of-delivery upload success (~35% failing today, BUG-2061).

### Decision window
A 6-8 week pilot with a few accounts (proposed). All thresholds below are proposed and to be validated.
- **Scale:** the in-app share rises by the agreed number of percentage points over the pilot baseline and the guardrails hold.
- **Pivot:** in-app share moves but time lost per day does not.
- **Kill or rethink:** a guardrail drops, or there is no movement.

### Hypothesis
Based on drivers needing 3 taps across 3 screens to mark a stop delivered (BUG-2055), crashes at 40+ stops and no offline cache (BUG-2031, BUG-2050), 31 minutes of daily time lost to workarounds (up from ~9) and coordinator NPS falling from +18 to -12, we believe that solving slow, unreliable stop completion on long, low-signal routes for frontline drivers (with dispatcher data as the dependency) will result in work moving from paper and texts into the app, as measured by a +[X] percentage point change (target set from a pilot baseline) in the share of stops marked delivered in-app on 40+ stop routes. I will protect Core Dispatch CSAT, crash rate and proof-of-delivery upload success, and decide to scale, pivot or kill after a 6-8 week pilot.
