# Problem Hook & Value Proposition (Module 1)

## Responses
- **Chosen path, which scenario are you committing to? (StreamLine or RouteLogic, or your own):** RouteLogic
- **Strategic crisis, based on the brief, if the company does nothing for 12 months, what happens to its market position?:** If we do nothing for 12 months, we put enterprise renewals at risk and cede the "routing that just works" position to leaner competitors. Admin reporting is a perceived strength of RouteLogic (its role in purchase decisions is an assumption to validate). But a slow, cluttered and unreliable driver experience is suppressing adoption. 4 of 5 accounts now cite complexity as a churn reason (up from 1 of 8), and coordinator NPS fell from +18 to -12. At least one enterprise account is already evaluating an alternative.
- **Moment of misery, what is the user likely doing outside the product (Google, spreadsheets, a competitor) because your tool isn’t serving them?:** The user is currently forced to bypass the product. Drivers text dispatchers to mark stops delivered, carry paper manifests or screenshot routes in case the app dies, and dispatchers run a WhatsApp group because reassignments reach the screen 8-15 minutes late (BUG-2044) and status updates 20-60 minutes late (BUG-2072). They do this because finishing a stop is slow, and the app is unreliable when it matters most.
- **Problem hook, summarize the business risk and user pain into one urgent sentence.:** We must protect enterprise renewals by fixing the slow, fragile steps drivers face to finish a stop (3 taps across 3 screens, BUG-2055, plus crashes and a blank offline route), which push frontline teams onto paper, texts and WhatsApp.
- **Value proposition, based on the proposed initiative (Spotlight or Velocity), what is the new value and why is it urgent to launch now?:** For drivers on long, low-signal routes, and the dispatchers who rely on their data, we will make finishing a stop one quick, dependable step (proof and required checks included), keeping advanced tools out of the way, because frontline workarounds are already eroding trust in the product and putting renewals at risk.

## Cold-read your own hook
- **Is the business risk high enough to justify a new initiative, a high-stakes threat, or a minor inconvenience?:** High. Renewal risk at enterprise and regional accounts, and an active competitor evaluation (UXR-04, UXR-10).
- **Is the moment of misery a systemic problem or just an edge case?:** Systemic. Five of seven drivers keep paper manifests, and the same workaround pattern appears across roles (UXR-01, 02, 06, 12).
- **Does the value proposition actually remove the obstacle you identified, or is it a generic feature?:** Yes. It goes straight at the slow, fragile steps to finish a stop. Reliability and sync are covered in the roadmap (B11b) and the dispatcher dependency.

## 7. Finalized hypothesis
Based on 3 taps across 3 screens to mark a stop delivered (BUG-2055), 5 of 7 drivers on paper backup, and a compliance checklist used daily (64%) but rated 2.8, I believe that solving the slow, fragile steps to finish a stop for drivers on long, low-signal routes will bring their work back into the app, as measured by a 25% rise (proposed) in stops finished in-app with checks complete. I will protect Core Dispatch CSAT (4.3) and decide go/no-go after an 8-week pilot.

## The bet in 30 seconds
- **The bet:** One-Tap Finish a Stop (B11a). Delivered, proof photo and required checks on one screen, with one confirm. No signal? It's saved on the phone and sends later.
- **For:** Drivers on long routes of 40+ stops, often with weak or no signal, and the dispatchers who rely on their data.
- **The ask:** 2 engineers, 1 designer and 1 CS lead. 4 weeks to build, then an 8-week pilot with 3 accounts, including the largest one.
- **What you get:** A go/no-go at the end of pilot week 8, 12 weeks from the start. The ship, iterate and kill rules are written down before we begin (Module 5).
- **Why now:** Our largest account is trialling a leaner competitor. 4 of 5 accounts cite complexity (up from 1 of 8). Coordinator NPS fell from +18 to −12.
- **If it doesn't work:** We've spent 12 weeks of a small team, and nothing on paid media. The kill rule stops it at week 8. The crash fix (B11b) ships either way.
