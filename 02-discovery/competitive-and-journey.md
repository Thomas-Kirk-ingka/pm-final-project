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
