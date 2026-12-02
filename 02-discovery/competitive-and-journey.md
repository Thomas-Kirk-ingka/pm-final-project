# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A delivery driver who works a long route of 40+ stops, often with weak or no signal.
- **Goal, what is this user ultimately trying to achieve?:** Complete each stop quickly and never lose the route.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Marking a stop delivered takes 3 taps across 3 screens (BUG-2055, UXR-01). The app crashes mid-route with 40+ stops (BUG-2031), and offline mode doesn't cache the stop list (BUG-2050). So 5 of 7 drivers carry a paper manifest and text the dispatcher.
- **External tools, the outside platforms or tools the user is forced to use:** Paper manifest, route screenshots, text messages to the dispatcher, and phone calls to the office.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. Screenshot the route and keep a paper manifest before leaving. 
2. Deliver the stop, then tick it off on paper. 
3. Text the dispatcher "delivered" instead of using the 3-tap flow. 
4. Retake the proof photo until it uploads. 
5. After a crash or lost signal, work from paper and call the office.
- **Core frustration, the exact moment the process feels most “broken”:** Mid-route, with 40+ stops, the app crashes and the remaining route is lost. Offline mode doesn't cache the stop list either, so the driver has nothing to work from (BUG-2031, BUG-2050).
- **The evidence, a specific quote or behavior from the research that proves this:** 5 of 7 drivers in the focus group keep a paper manifest (UXR-06). Marking a stop delivered takes 3 taps across 3 screens (BUG-2055, UXR-01), and photo uploads fail silently about 35% of the time (BUG-2061).
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/Thomas-Kirk-ingka/pm-final-project/blob/main/02-discovery/future-state-journey.png

Live page: https://thomas-kirk-ingka.github.io/pm-final-project/02-discovery/future-state-journey.html


## Future state journey

![RouteLogic Velocity: one tap to done](future-state-journey.png)

**Start. Deliver. Next stop.** Persona: a delivery driver on a long route of 40+ stops, often with weak or no signal. Goal: complete each stop quickly and never lose the route.

*Future-state behaviours below are design intent and hypotheses to validate with drivers and dispatchers, not measured results. BUG-/UXR- IDs and figures come from the evidence in this repo.*

1. **Stage Name: Start Route**
   - **User Action:** Tap Start Route → the stop list is ready and saved.
   - **Internal State:** Calm → the whole route is on the phone before signal fades.
   - **Pain Point Addressed:** Blank route offline; core actions buried 2-3 levels deep (BUG-2050, BUG-2079, UXR-06, UXR-11).
   - **Replaces today's hack:** Screenshot the route, print a paper manifest.
2. **Stage Name: Finish the Stop** *(the one-tap moment)*
   - **User Action:** One tap saves delivered, proof and checks together → next stop.
   - **Internal State:** In flow → the app keeps pace, so no hand-recording.
   - **Pain Point Addressed:** 3 taps across 3 screens (BUG-2055, UXR-01). Compliance checklist: 64% of drivers use it, rated 2.8 CSAT (M3 data).
   - **Replaces today's hack:** Tick paper, then text the dispatcher "delivered".
3. **Stage Name: Keep Going Offline**
   - **User Action:** Work through stop 40+ and dead zones → the route is never lost.
   - **Internal State:** Trusting → progress is saved on the phone and resumes after a crash.
   - **Pain Point Addressed:** Crash at ~40+ stops loses the route; offline caches nothing (BUG-2031, BUG-2050, UXR-03).
   - **Replaces today's hack:** Work from paper, call the office after a crash.
4. **Stage Name: Confirm and Stay in Sync**
   - **User Action:** Snap proof photo, move on → it retries, confirms, dispatch sees it.
   - **Internal State:** Assured → driver and dispatcher share the same current route.
   - **Pain Point Addressed:** ~35% silent photo failures; 8-15 min reassignment lag; 20-60 min status lag (BUG-2061, BUG-2044, BUG-2072).
   - **Replaces today's hack:** Retake photos, run a WhatsApp group with dispatch.

### 3 competitive advantages over the manual workaround
1. **Faster than paper:** One tap records the stop → no second tick-off, no text to dispatch.
2. **Works where paper was the backup:** Saved route and progress → no manifest to carry.
3. **One shared, current picture:** Status and photos sync → dispatch trusts the board, not a side channel.

## Competitive analysis: the status quo is the competitor

| Option | What it does well | Where it breaks | Why users stay |
|---|---|---|---|
| Paper manifest + texts to the dispatcher | Works with no signal. Never crashes. The driver is in control. | Everything is written twice. The dispatcher's board runs late (BUG-2072). Nothing lands in the system. | It is familiar, and it works when the app does not (5 of 7 drivers, UXR-06). |
| WhatsApp group / route screenshots | Quick. Already on every phone. A screenshot keeps the route visible offline. | Nothing is recorded in RouteLogic. A screenshot goes stale when the route changes (BUG-2044). | It beats waiting 8-15 min for a reassignment to reach the app. |
| Leaner competitor (ASSUMPTION: the brief names none, and no features are known) | Assumed to be simpler for everyday work. | Unknown. To validate. | One enterprise account is already looking at an alternative (UXR-10). |
| RouteLogic today | Drivers like the core (4.3 CSAT). Admin reporting is a perceived strength. | 3 taps across 3 screens (BUG-2055). Crashes at 40+ stops (BUG-2031). No offline stop list (BUG-2050). Compliance checks are used by 64% of drivers but rated 2.8. | Contracts, and the Live Dispatch Board (88% of drivers use it). |
| RouteLogic Velocity (target, hypothesis) | One tap finishes a stop: delivered, proof and checks together. The route is saved on the phone. | To validate in a pilot. | The workaround is no longer needed. |

**The breaking point:** 4 of 5 accounts now cite complexity as a churn reason. Coordinator NPS is -12. Frontline time lost is 31 min/day. Doing nothing now costs more than switching.

**The strategic gap:** make the workaround unnecessary. Remove the reasons for paper and texts. Do not add features.
