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
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/Thomas-Kirk-ingka/pm-final-project/blob/main/02-discovery/mermaid-diagram.png


## Future state journey

![RouteLogic Velocity: one tap to done](future-state-journey.png)

**Start. Deliver. Next stop.** Persona: a delivery driver on a long route of 40+ stops, often with weak or no signal. Goal: complete each stop quickly and never lose the route.

*Future-state behaviours below are design intent and hypotheses to validate with drivers and dispatchers, not measured results. BUG-/UXR- IDs and figures come from the evidence in this repo.*

1. **Stage Name: Start Route**
   - **User Action:** Tap Start Route → the stop list is ready and saved.
   - **Internal State:** Calm → the whole route is on the phone before signal fades.
   - **Pain Point Addressed:** Blank route offline; core actions buried 2-3 levels deep (BUG-2050, BUG-2079, UXR-06, UXR-11).
   - **Replaces today's hack:** Screenshot the route, print a paper manifest.
2. **Stage Name: Deliver the Stop** *(the one-tap moment)*
   - **User Action:** One tap on Mark Delivered → next stop, no extra screens.
   - **Internal State:** In flow → the app keeps pace, so no hand-recording.
   - **Pain Point Addressed:** 3 taps across 3 screens to mark a stop delivered (BUG-2055, UXR-01).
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
| Paper manifest + texts to the dispatcher | Works with no signal and never crashes. Drivers control it. | Double entry, and the dispatcher's board lags (BUG-2072). Nothing is captured in the system. | It is familiar and it works when the app does not (5 of 7 drivers, UXR-06). |
| WhatsApp group / route screenshots | Instant and already on every phone. Screenshots keep the route visible offline. | Off-platform, so no record in RouteLogic. A screenshot goes stale on reassignment (BUG-2044). | It is faster than waiting for reassignments to reach the app (8-15 min). |
| Leaner competitor (ASSUMPTION: the brief names none and no features are known) | Assumed to be simpler for everyday work. | Unknown. To validate. | One enterprise account is already evaluating an alternative (UXR-10). |
| RouteLogic today | Core dispatch is liked (drivers 4.3 CSAT) and admin reporting is a perceived strength. | 3 taps across 3 screens (BUG-2055), crash at 40+ stops (BUG-2031), no offline stop list (BUG-2050). | Contracts, and the Live Dispatch Board (88% driver adoption). |
| RouteLogic Velocity (target, hypothesis) | One-tap Mark Delivered, a saved route, dependable sync. | To validate in a pilot. | The workaround becomes unnecessary. |

**The breaking point:** 4 of 5 accounts now cite complexity as a churn reason, coordinator NPS is -12, and frontline time lost is 31 min/day. Doing nothing now costs more than switching.

**The strategic gap:** make the workaround unnecessary, by removing the reasons for paper and texts rather than adding features.
