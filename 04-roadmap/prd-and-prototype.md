# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** B11a: One-Tap Finish a Stop. The driver marks a stop delivered, adds proof and completes the checks in one tap.
  I picked B11a, not B1, because it is the top Now item. It hits the moment of misery directly: 3 taps across 3 screens (BUG-2055).

**What "one tap" means.** The driver taps Finish stop once. Photo and checks sit on one screen, and one confirm saves it. That is one screen and one confirm, instead of 3 taps across 3 screens.
- **My finalized Must-Haves (after overriding the AI):**
  - One tap finishes the stop.
  - Proof and required checks are completed in that action.
  - Finish is blocked, with an inline prompt, if a required item is missing.
  - Same records reach the backend.
  - Metric instrumentation and a feature flag.
- **What I demoted from Must → Should/Won’t, and why:**
  - The on-device queue moves from Won't to Must, for the finish record and proof photo only. A blocked save pushes drivers back to paper. The offline stop list stays in B11b.
  - Undo, the exception path, the saved confirmation and the pilot dashboard go to Should, because they are polish or safety, not the core one-tap.
  - Smart defaults and batch finish go to Could, because they're V2.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** The PRD makes it explicit that "one tap" must not skip compliance. The finish is blocked if proof or a required check is missing, and the driver confirms every check. A vague brief would have said "make finishing faster" and missed that. So speed never costs complete records.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** Building it showed that the PRD didn't say what happens if the save fails. I first added a clear failed state, so a failure is never a silent success. It also didn't say how the old 3-tap flow should handle blocking. The flag-off flow needs the same proof and check blocks.
  - **Second gap:** a failed save that blocks the flow pushes drivers back to paper. So the save now waits on the phone and sends by itself when there is signal.

- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://github.com/Thomas-Kirk-ingka/pm-final-project/blob/main/04-roadmap/prototype/one-tap-finish-prototype.html (live: https://thomas-kirk-ingka.github.io/pm-final-project/04-roadmap/prototype/one-tap-finish-prototype.html)

## Simplified PRD

**Title:** One-Tap Finish a Stop (B11a). **Author:** Thomas. **Status:** Draft. **Target:** High-fidelity prototype.

### 1. Big picture

- **Vision:** A driver finishes a stop in one tap, with proof and checks done.
- **Press release:** Drivers on long, low-signal routes lose time finishing stops. Today it takes 3 taps across 3 screens (BUG-2055). Five of 7 drivers keep a paper manifest as backup. Now there is one "Finish stop" button. Proof and required checks happen in the same action. The stop is done, and the record is complete.
- **Metrics:**
  - Primary: stops finished in-app with checks complete, 12.5 points above group A (about +25%, proposed).
  - Guardrail: Core Dispatch CSAT stays >= 4.3 for drivers, and compliance and proof records stay complete.

### 2. Details

**User stories**

1. As a driver, I want to finish a stop in one tap so that I stop using paper. Done when: one tap, no extra screen.
2. As a driver, I want proof and checks in the same action so that nothing is missed. Done when: the finish is blocked until the required items are done.
3. As a coordinator, I want the same delivered records as today so that dispatch is unchanged. Done when: records match today's fields.

**Screens**

1. Entry (stop card): stop address, status, big "Finish stop" button, required-checks count.
2. Core (one-tap sheet): proof photo slot, pre-filled required-checks list, missing-item prompt, "Confirm finish".
3. Success: "Stop finished" message, saved tick, "Undo" for a few seconds, "Next stop".

**Functional requirements**

1. One tap starts the whole action.
2. Proof and required checks are completed inside the same sheet.
3. Finish is blocked with an inline prompt if a required check or proof is missing.
4. Delivered, proof and check records are written as today.
5. Every finish logs "finished in-app with checks complete" and tap count.
6. A feature flag turns it on for 3 pilot accounts and off instantly.
7. Tap count to finish is 1, down from 3.

**Smart behaviours**

| Situation | What happens |
| --- | --- |
| Proof and checks complete | Finish succeeds, success screen |
| Proof missing | Blocked, "Add proof" |
| Required check missing | Blocked, names the check |
| Partial or failed delivery | Old flow opens (Should) |
| Mis-tap | Undo for a few seconds (Should) |
| No signal | Saved on phone, "Waiting to send", sends by itself |
| Flag off | Old 3-tap flow |

**Technical constraints:** no external APIs, no login, simple in-page state, no framework, no offline stop list, no new screens beyond 3. The on-device queue is simulated in page state.

### 3. Logistics

- **Features out:** offline stop list (BUG-2050), crash fix (BUG-2031), B1 redesign and B3, everything in Later and Cut, paper-manifest replacement, new proof types or checks.
- **Edge cases:**
  - No signal at Confirm: the stop is saved on the phone and shows "Waiting to send". It sends by itself when signal returns, and the dispatcher sees "Pending sync". Never silent.
  - Queue risks: a lost record, a double send, or a stale dispatcher view. Mitigations: save before confirm, a unique ID per record, the queue survives an app restart, and the "Pending sync" label.
  - Check pre-fill must never auto-confirm. The driver confirms every required check (safety guard).
  - Photo fails: show an error, and the sheet stays open.
- **Decision log:**
  1. Slice 1 is now bigger: it includes save-on-phone and photo resend for the finish flow (BUG-2061). The offline stop list and crash fix stay in B11b. If the pilot can't carry it, B1's pre-fill moves to Next first.
  2. Pre-fill stays minimal, so B1 doesn't swallow B11a.
  3. B1's pre-fill moves to Next. The A/B test (Module 5) changes one thing, so pre-fill and Undo wait until after the week-8 read.
- **Evals (proposed targets):**
  - 100% of finishes have complete required checks and proof.
  - Time on task: 1 tap, and time to finish falls versus today's flow (baseline measured in week 1).
  - Safety: zero silent failures, and 100% of failures show an error.

### 4. Happy path

1. Tap **Finish stop** on the stop card.
2. Add the photo and confirm the required checks, all on one screen. Tap **Confirm finish**.
3. The stop is saved. Undo for 5 seconds, or tap **Next stop**.

### 5. Alignment handshake

Planned, not yet held. This is what I will show and what I need from each person.

| Who | What we show | What we need |
|---|---|---|
| Manager | The prototype and the primary metric (12.5 points above group A, about +25%, proposed) | A green light on the problem and the metric |
| Engineering lead | The smart behaviours: block, save on phone, undo, flag | Can we ship it in 4 weeks? Is there a simpler path? |
| Design lead | The logic map and the happy path, not a finished design | A high-fidelity version of the flow |

## Prototype

Open the clickable prototype: [one-tap-finish-prototype.html](prototype/one-tap-finish-prototype.html). Live: https://thomas-kirk-ingka.github.io/pm-final-project/04-roadmap/prototype/one-tap-finish-prototype.html. The three steps below show the flow: tap Finish stop, photo and checks on one screen, saved with undo.

![One-tap finish flow](prototype/one-tap-finish-flow.png)

The stops, photo and saves are simulated. See [prototype/README.md](prototype/README.md).
