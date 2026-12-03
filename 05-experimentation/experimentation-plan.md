# Experimentation Plan (Module 5)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | One-Tap Finish a Stop (B11a): the 3 finish screens become one sheet with one confirm |
| Persona | Drivers on routes of 40+ stops, often with weak or no signal (M2) |
| Expected outcome | More stops finished in the app, with proof and checks complete, instead of on paper |
| Primary success metric | Share of a driver's delivered stops finished in the app with the proof photo and all required checks. Counted per driver. A stop saved on the phone counts once it sends the same day. |
| Baseline rate | 50%, an estimate, not measured yet. About 35% of proof photos fail silently today (BUG-2061), and losing signal and crashes cost more on top. Week 1, with the flag off, measures the real number. |
| Guardrail metric | Core Dispatch CSAT for drivers |
| Guardrail boundary | Group B scores below 4.3 (today's score), or more than 0.2 below group A, in the week-8 survey |
| Second guardrail | Zero records lost or sent twice, and zero still "Waiting to send" when the shift ends. This catches harm to the data, not to how drivers feel. Checked daily. One breach pauses the test the same day. |
| Minimum detectable effect | 12.5 points above group A (+25% at a 50% baseline) |
| Sample size per arm | 247 drivers, 494 in total, at 80% power and 95% confidence. Counted per driver, because one driver's stops aren't independent. Re-run on the week-1 number before the flag goes on, then locked. |
| Traffic split | 50/50 by driver, inside each of the 3 pilot accounts. Each driver stays in the same group. The split is checked weekly. |
| Test duration | 7 weeks (pilot weeks 2–8) |
| Significance threshold | 95% confidence (p < 0.05, two-sided) |

## Control vs. Variant
- **Control (A):** Today's flow (BUG-2055): mark the stop delivered, add the proof photo, then do the checks. That's 3 taps across 3 screens. It has the same proof and check blocks as B, as the PRD says. From week 2 it also gets the same phone save as B.
- **Variant (B):** One change: the 3 screens become one sheet with one confirm.
  1. The stop card has a big "Finish stop" button and the number of required checks.
  2. One sheet has the photo slot, the same checks as today, a prompt if anything is missing, and "Confirm finish".
  3. The driver sees "Stop finished" and "Next stop".
- **Held constant (isolation check):** Both groups have:
  - the same accounts, depots and routes, because drivers are split inside each account;
  - the same stop list, offline stop list and crashes, because B11b isn't in the test;
  - the same checks, starting the same way as today, and the same blocks;
  - the same phone save from week 2: with no signal, the stop shows "Waiting to send" and sends by itself, photo included;
  - the same records for dispatch;
  - the old flow for partial deliveries.

  No other driver-app changes go out during weeks 1–8. Nobody shows the new button to group A; champions start showing it in week 9. Undo and pre-filled checks wait until after the test.

**Why the phone save goes to both groups.** It fixes bugs that lose data: photos that fail silently (BUG-2061) and saves that fail with no signal. We won't hold back a data fix from half the drivers at an account that's already trialling a competitor. It also makes B exactly one change. For the test only, the old flow gets the phone save too, which the PRD's "flag off" row didn't have. Comparing group A in week 1 with weeks 2–8 gives a rough read on what the phone save did. That read isn't randomised.

## Hypothesis
> I believe that One-Tap Finish a Stop (B11a), with one sheet and one confirm instead of 3 screens, for drivers on routes of 40+ stops, often with weak or no signal, will result in more stops finished in the app, with proof and checks complete, instead of on paper, as measured by a 12.5-point rise over group A in the share of stops finished in-app with proof and checks complete within 7 weeks (pilot weeks 2–8). We will protect Core Dispatch CSAT for drivers, and every record, throughout the test.

## Shipping criteria
We read the result once, on the last day of week 8. No one looks at the primary metric before then. The daily record check is a safety stop, not a peek.

- **Ship** if group B is 12.5 points or more above group A (p < 0.05), B's driver CSAT is 4.3 or more and within 0.2 of A, and no record was lost or sent twice. Then roll out one account at a time (GTM Phase 2).
- **Iterate** if B is 5 to 12.5 points ahead, with the guardrails holding. Keep B on in the pilot accounts, ride along with two drivers, fix the top issues, and run the test again.
- **Kill** if B is less than 5 points ahead, or behind, or a guardrail breaks. Don't roll out. Go back to the problem.
- A record lost or sent twice pauses the test the same day. It restarts only after a fix, and the paused days don't count.
- **Why the ship bar is 12.5 points:** We only roll out a clear win. The test is sized to spot 12.5 points, so a real 12.5-point lift clears the bar about half the time. A smaller win that's still significant (about 9 points or more with 247 drivers per group) lands in iterate, not kill. We accept that trade, because a second test costs less than rolling out a weak change.

## Also measured, not part of the decision
- **Speed:** median seconds from tapping "Finish stop" to the saved tick, A against B. This is the moment of misery itself (BUG-2055).
- **Paper:** in week 8, ride along with drivers in both groups and see who still keeps a paper manifest (5 of 7 today, UXR-06).
- **Persona cut:** the primary metric for drivers on 40+ stop routes only. We read it but don't decide on it, because the group is smaller.
- **Phone save:** how often "Waiting to send" shows, and group A in week 1 against weeks 2–8.
- **Coordinator CSAT (4.1):** dispatchers see both groups, so it can't be split here. The GTM plan tracks it.

## Before the flag goes on (week 1)
- The 3 pilot accounts need about 500 active drivers. If they have fewer, add a fourth account or accept a bigger MDE.
- Re-run the sample size on the real week-1 baseline. If it's above 80%, a 12.5-point rise is close to the ceiling, so switch the primary metric to time to finish before week 2.
- The largest account agrees that half its drivers wait until week 9. If it won't, all its drivers get B, and it's left out of the read.
- Week 1 also checks that both groups look the same before anything changes.

## Overview

A 7-week A/B test inside the 8-week pilot, with 3 pilot accounts, including the largest one, which is trialling a competitor. Drivers are split 50/50 inside each account. Group B gets the one-sheet finish flow, and group A keeps today's 3 screens. Both groups get the phone save from week 2. Week 1 is flag off and sets the baseline. One read at the end of week 8 feeds the go/no-go in the GTM plan.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | The one-sheet finish flow raises the share of stops finished in-app with proof and checks complete by 12.5 points over today's 3 screens, for drivers on long, low-signal routes. |
| Experiment design (A/B, etc.) | A/B, 50/50 by driver inside each of the 3 pilot accounts, 247 drivers per arm. Week 1 flag off (baseline, and a check that both groups match). Weeks 2–8 live. |
| Primary metric | Share of delivered stops finished in-app with proof and all required checks, per driver |
| Guardrail metric | Driver Core Dispatch CSAT: not below 4.3, and not more than 0.2 below A. Zero records lost, sent twice or still waiting at shift end. |
| Decision rule (ship / kill / pivot) | Ship at 12.5 points or more (p < 0.05) with the guardrails holding. Iterate at 5 to 12.5 points. Kill under 5 points, or if a guardrail breaks. Read once at the end of week 8. |

## Findings & decision _(after running it)_

Not run yet. The test runs in pilot weeks 1–8, and this section gets filled in after the week-8 read.
