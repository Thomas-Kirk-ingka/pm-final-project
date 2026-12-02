# One-Tap Finish a Stop: prototype (B11a, first slice)

A single-file, clickable prototype of the finish-a-stop moment. It shows 3 screens: stop card, one-tap sheet, success.

Open `one-tap-finish-prototype.html` in any browser. No install, no login, no network.

Live: https://thomas-kirk-ingka.github.io/pm-final-project/04-roadmap/prototype/one-tap-finish-prototype.html (works after the page is merged and Pages has built).

Simulated: the stops (invented placeholder addresses), the proof photo, the saves, and the pilot counter. The Test panel beside the phone has two switches: one turns the one-tap flow off to show the old 3-screen flow, the other simulates no signal: the finished stop is saved on the phone, shown as waiting to send, and sends by itself when signal is back. The panel also counts screens per finish (one-tap 1, old flow 3).

Out of scope: offline stop list, crash fix, a real on-device store (the queue lives in page state), B1 redesign, B3. Behaviours shown are design intent (hypotheses to validate).

![Prototype flow](one-tap-finish-flow.png)
