# Strategic Discovery Map (Module 1)

## Responses
- **Write one feature from the map that, if an engineer asked “why is this a priority for our 12-week roadmap?”, you honestly could not give a strategic answer for.:** Virtual mascot
- **Write one feature that looks “correct” for the app but has zero strategic weight, you have no idea if it helps the company make money or whether a single user actually asked for it.:** Motivational tips
- **Compare V3 to your Step 1 baseline. What changed, and is the output objectively better, did the AI get smarter, or did your added PM knowledge (JTBD, effort/impact, retention) force it to be useful?:** The added knowledge made a better output. Forcing the AI to certain structures forces it to include the knowledge we as people can provide which is otherwise guessed or ruled out by the AI.
- **Key takeaway: how does this prove the PM’s role is to think while the AI’s role is to execute?:** I do not see this being about thinking or executing, but rather providing context, rules and structure. Within those bounds thinking is okay also by AI.

---

## RouteLogic Velocity strategic map

> Grounded only in `02-discovery/ai-synthesis.md`, `01-product-thinking/problem-hook.md` and the README. Anything not backed by those files is marked **Assumption to validate**. Ideas are ranked, not scheduled: this is not a roadmap. No metrics beyond those already in the repo.

![RouteLogic Velocity one-page strategic map](strategic-map.png)

Live page: https://thomas-kirk-ingka.github.io/pm-final-project/01-product-thinking/strategic-map.html (works after the page is merged and Pages has built).

```mermaid
flowchart TB
  C(["🚚 <b>RouteLogic Velocity</b><br/>Discovery sprint"]):::centre

  subgraph S1["1 · Core jobs to be done"]
    direction TB
    J1["🚛 Driver: finish stops fast, never lose the route"]
    J2["📋 Dispatcher: reassign and trust the board"]
    J3["🆕 New driver: learn it in a day (UXR-08)"]
    J4["📦 Warehouse lead: know what is out and what is back<br/><i>Assumption to validate</i>"]
    J5["📊 Ops and finance: reporting and proof of delivery<br/><i>Assumption to validate</i>"]
    J6["🏢 Enterprise buyer: teams use what I pay for (UXR-04, UXR-10)"]
    T1["⚡ Tension: does one-tap delivery clash with enterprise proof-of-delivery and compliance rules?"]:::tension
  end

  subgraph S2["2 · Friction in today's behaviour → the workaround it causes"]
    direction TB
    F1["👆 3 taps to mark delivered → texts the dispatcher (BUG-2055)"]
    F2["🐌 Route changes land 8-15 min late → WhatsApp group (BUG-2044)"]
    F3["💥 Crash after ~40 stops → phones the office (BUG-2031)"]
    F4["📵 Blank route with no signal → morning screenshots (BUG-2050)"]
    F5["📸 Photo uploads fail silently → retakes three times (BUG-2061)"]
    F6["📉 Dashboard up to an hour behind → stops trusting the board (BUG-2072)"]
    F7["🧭 Routing ignores closures → overrides it daily (BUG-2068)"]
    F8["🗂️ Menus inside menus → paper manifest, just in case (BUG-2079, UXR-08)"]
    T2["⚡ Tension: the brief blames feature bloat, but the most severe pain is stability and sync. Simplify, fix or both?"]:::tension
  end

  subgraph S3["3 · Feature ideas: impact vs effort (effort is an assumption)"]
    direction TB
    subgraph Q1["Quick Win"]
      I1["One-tap Finish stop"]
      I2["Surface core actions"]
    end
    subgraph Q2["Major Project"]
      I3["Crash fix"]
      I4["Offline stop cache"]
      I5["Reassignment push"]
      I6["Photo retry queue"]
      I7["Accurate status board"]
    end
    subgraph Q3["Fill-In"]
      I8["Re-openable tutorial"]
      I9["GPS drift handling"]
    end
    subgraph Q4["Time Sinker"]
      I10["Saved route overrides"]
    end
    T3["⚡ Tension: hide or remove? Hiding protects the power users but keeps the clutter and cost in the code."]:::tension
  end

  subgraph S4["4 · Monetisation trade-offs (all assumptions)"]
    direction TB
    M1["🪶 Lean frontline tier → easier adoption, but splits the product"]
    M2["🏛️ Enterprise admin tier → protects reporting, keeps the clutter"]
    M3["👥 Role-based views in one plan → simple and powerful, needs a role model"]
    T4["⚡ Tension: is Velocity a retention play or a revenue play?"]:::tension
  end

  subgraph S5["5 · Retention risks and responses"]
    direction TB
    R1["📝 Frontline keeps paper and WhatsApp → fix core actions and reliability first"]
    R2["🔍 Account evaluating an alternative (UXR-10) → prioritise frontline fixes"]
    R3["🙈 Power users feel features vanish → moved, not removed, via role views<br/><i>Assumption to validate</i>"]
    T5["⚡ Tension: building around our biggest account could win the renewal but skew the product for everyone else."]:::tension
  end

  subgraph X["Cross-cutting"]
    direction TB
    X1["🏢 Buyer vs user: the C-suite buys power, the frontline needs speed. Whose view is the default?"]:::tension
  end

  C --> S1 & S2 & S3
  S1 ~~~ S4
  S2 ~~~ S5
  S3 ~~~ X
  J1 ~~~ J3 ~~~ J5 ~~~ T1
  J2 ~~~ J4 ~~~ J6
  F1 ~~~ F3 ~~~ F5 ~~~ F7 ~~~ T2
  F2 ~~~ F4 ~~~ F6 ~~~ F8
  M1 ~~~ M2 ~~~ M3 ~~~ T4
  R1 ~~~ R2 ~~~ R3 ~~~ T5

  classDef centre fill:#007AFF,stroke:#0060DF,color:#ffffff,stroke-width:2px
  classDef tension fill:#DCEBFF,stroke:#0060DF,color:#1D1D1F
  classDef default fill:#ffffff,stroke:#C6C6C8,color:#1D1D1F
  style S1 fill:#F2F2F7,stroke:#C6C6C8
  style S2 fill:#F2F2F7,stroke:#C6C6C8
  style S3 fill:#F2F2F7,stroke:#C6C6C8
  style S4 fill:#F2F2F7,stroke:#C6C6C8
  style S5 fill:#F2F2F7,stroke:#C6C6C8
  style X fill:#F2F2F7,stroke:#C6C6C8
```

The evidence behind each box (BUG-/UXR- IDs, ratings, assumptions) is in the sections below.

**Effort vs impact (rough positions).** Placed from the qualitative ratings in section 3; effort is an **assumption to validate**, not an estimate. Numbers match the rank column.

```mermaid
quadrantChart
    title Ranked ideas: effort vs impact (assumption to validate)
    x-axis Low effort --> High effort
    y-axis Low impact --> High impact
    quadrant-1 Major Project
    quadrant-2 Quick Win
    quadrant-3 Fill-In
    quadrant-4 Time Sinker
    "1 One-tap delivered": [0.3, 0.9]
    "2 Crash fix": [0.5, 0.92]
    "3 Offline cache": [0.68, 0.88]
    "4 Reassign push": [0.5, 0.84]
    "5 Photo retry": [0.52, 0.74]
    "6 Surface core actions": [0.28, 0.56]
    "7 Status board": [0.48, 0.54]
    "8 Local overrides": [0.88, 0.55]
    "9 Tutorial and help": [0.14, 0.4]
    "10 GPS drift": [0.52, 0.2]
```

### Objectives and values filter

Objectives and values separate a loud complaint from a strategic problem (Day 1 idea). Here:

- **Goal:** protect enterprise renewals by restoring the speed of core actions (Start Route, Mark Delivered) and the reliability of the data (problem-hook.md).
- **Passes the filter:** issues that push frontline teams to paper, texts and WhatsApp, and that feed renewal risk (UXR-04, UXR-10).
- **Noise for now:** requests that do not touch core-action speed, reliability or renewal risk. Admin-side wishes and minor polish (BUG-2085, BUG-2090) are low priority. **Assumption to validate:** no loud admin request exists in the repo, so none was weighed.

### 1. Core jobs-to-be-done

| Persona | Job | Evidence |
|---|---|---|
| Driver | "When I'm mid-route, help me complete stops quickly and never lose my route, so I don't call the office." | BUG-2055, BUG-2031, UXR-01, UXR-03 |
| Dispatcher / coordinator | "When plans change, let me reassign and see true driver status, so I'm not running a parallel WhatsApp group." | BUG-2044, BUG-2072, UXR-02, UXR-09 |
| Admin / ops lead | "Give me reporting and control across the fleet." | Admin reporting is a perceived strength (problem-hook.md). **Assumption to validate:** it is the main reason customers bought. |
| Enterprise buyer | "Make sure my teams actually use what I pay for." | UXR-04, UXR-10 (renewal risk, competitor evaluation) |

**Primary persona: driver-led, with dispatcher data as the dependency (decided in M3).** The driver feels the pain on the route (BUG-2055, BUG-2031, BUG-2050). The dispatcher needs the driver's data to be on time and right (BUG-2044, BUG-2072). **Assumption to validate:** this holds for the buyer's renewal decision (see tension 2).

### 2. Key friction points in existing behaviour

What people do instead of using the product (problem-hook.md): drivers text dispatchers, carry paper manifests (5 of 7 in the focus group) or screenshot routes; dispatchers run WhatsApp.

- **Core actions are slow and buried.** Mark Delivered takes 3 taps across 3 screens (BUG-2055, UXR-01). Start Route and Mark Delivered sit 2-3 levels deep, with no configurable home screen (BUG-2079, UXR-11). Onboarding is not achievable in a day (UXR-08); "report failed delivery" is hard to find (UXR-04).
- **Reliability fails when it matters.** Crash on Android 12/13 with ~40+ stops loses the route (BUG-2031, UXR-03). Offline mode does not cache the stop list, blocking rural routes (BUG-2050, UXR-06). Proof-of-delivery photo upload fails silently on weak signal, ~35% failure (BUG-2061, UXR-07).
- **Dispatch and drivers see different realities.** Reassignments take 8-15 minutes with no push (BUG-2044, UXR-02). Dispatcher status lags 20-60 minutes (BUG-2072, UXR-09).
- **Optimizer is not trusted.** Ignores closures, traffic and access constraints; no saved local overrides (BUG-2068, UXR-05).
- **Minor:** GPS pin drift up to 200m (BUG-2085); tutorial cannot be re-opened (BUG-2090).

### 3. Feature / initiative ideas, ranked by effort vs impact

Types are my Kano-style reading, an **Assumption to validate** with users. Ranks 2-5 are repairs: users expect them to work, so fixing them removes pain but does not delight. Only rank 8 is a candidate differentiator, and it is high effort. A repair-only story is a risk (tension 5). Ranking is directional. Effort estimates are **Assumption to validate** (no engineering input yet). Impact reflects severity and frequency in the evidence.

| Rank | Idea | Addresses | Type (Kano-style) | Impact | Effort | Note |
|---|---|---|---|---|---|---|
| 1 | Single-tap "Mark Delivered" | BUG-2055, UXR-01 | Basic need (repair) | High | Low-Med (assumption) | Top frontline complaint; drives workarounds |
| 2 | Fix mid-route crash on long stop lists | BUG-2031, UXR-03 | Basic need (repair) | High | Med (assumption) | Critical; a fix, not a feature |
| 3 | Cache stop list for offline mode | BUG-2050, UXR-06 | Basic need (repair) | High | Med-High (assumption) | Unblocks rural routes |
| 4 | Push notification on reassignment, faster sync | BUG-2044, UXR-02 | Basic need (repair) | High | Med (assumption) | Critical; cause of the 8-15 min lag not in evidence |
| 5 | Photo upload retry queue with confirmation | BUG-2061, UXR-07 | Basic need (repair) | Med-High | Med (assumption) | Silent failures on weak signal |
| 6 | Surface Start Route / Mark Delivered; configurable home screen | BUG-2079, UXR-11 | Performance | Med | Low-Med (assumption) | Pairs with rank 1 |
| 7 | Accurate dispatcher status board | BUG-2072, UXR-09 | Performance | Med | Med (assumption) | Trust in the board |
| 8 | Saved local route overrides (closures, docks) | BUG-2068, UXR-05 | Potential differentiator | Med | High (assumption) | Needs optimizer changes |
| 9 | Re-openable tutorial / in-app help; findable failed-delivery flow | BUG-2090, UXR-08, UXR-04 | Basic need | Low-Med | Low (assumption) | Onboarding in a day |
| 10 | GPS drift handling for auto-arrival | BUG-2085 | Basic need (minor) | Low | Med (assumption) | Minor debt |

**Not now** (kept out so the repairs stay focused; all **Assumption to validate** unless noted):

- New admin features: no evidence of unmet admin need in the repo.
- Pricing changes: no pricing data (see section 4).
- Optimizer changes: rank 8 is high effort (assumption) and the evidence is medium impact.

### 4. Monetization / commercial paths with tradeoffs

The repo contains no pricing or revenue data. Everything here is an **Assumption to validate**.

| Path | Upside | Tradeoff / risk |
|---|---|---|
| Keep one product, fix core experience | Protects renewals directly; no packaging change | Does not answer a leaner competitor on price |
| Lean frontline tier (core actions only) next to the enterprise tier | Matches the "routing that just works" position; lower barrier for frontline adoption | Risk of splitting the product and cannibalising enterprise; two experiences to maintain |
| Enterprise tier keeps admin reporting and advanced tools | Protects the perceived differentiator (admin reporting) | Advanced tools stay a source of clutter unless hidden by role |
| Role-based views inside one plan (drivers see lean UI, admins see full) | Simplicity without removing power | Needs role model and permissions work |
| Pricing by seat vs by tier | Unknown | Not enough evidence; do not decide yet |

### 5. Retention / renewal risks and how to address them

| Risk | Evidence | Possible response |
|---|---|---|
| Frontline teams route around the product (paper, text, WhatsApp), so trust erodes | problem-hook.md; UXR-01, 02, 06, 12 | Fix the core actions and reliability first (ideas 1-4) |
| Enterprise and regional accounts at risk; at least one is evaluating an alternative | UXR-04, UXR-10 | Prioritise the frontline fixes; **Assumption to validate:** which accounts and when |
| Leaner competitors take the "routing that just works" position | problem-hook.md | Keep advanced tools out of the way |
| Onboarding takes too long, so new drivers never adopt | UXR-08, BUG-2090 | Simplify first-run; findable help |
| Optimizer overridden daily, reducing perceived value | BUG-2068, UXR-05 | Local overrides |
| Fixing the frontline alienates the admin buyer | **Assumption to validate** | Test with admin users before hiding anything |

### Strategic tensions to debate

1. **Simplicity vs enterprise power.** The bet is a lean core with advanced tools out of the way. But admin reporting is a perceived strength. How much can we de-emphasise before the buyer notices?
2. **Primary persona: driver, dispatcher or admin?** The README names dispatchers and drivers; the buyer and the renewal decision may sit with admins/enterprise. Who do we optimise for when they conflict? (**Assumption to validate:** who signs the renewal.)
3. **Speed of core actions vs reliability and offline fixes.** One-tap delivery (BUG-2055) is the top complaint, but crashes and offline gaps (BUG-2031, BUG-2050) lose the route entirely. A faster button on an unreliable app may not rebuild trust.
4. **Hide vs remove features.** Hiding by role keeps enterprise value; removing cuts clutter and maintenance. No evidence yet on which features are actually used.
5. **Fix vs differentiate.** Most evidence points to repairs (ranks 2-5), not new capability. Repairs restore trust but may not hold off a leaner competitor. A repair-only story is a risk.
6. **One product vs a lean tier.** Packaging could solve tension 1 commercially, but adds cost and cannibalisation risk (section 4).

### Open questions (all Assumptions to validate)

- What did customers buy it for?
- Who signs the renewal: admin, dispatcher or enterprise buyer?
- Which features are used, and by which role? (no usage data in the repo)

### Answered by M3 data
- **Feature use by role (answers the question above, and tension 4).** Frontline use clusters on the dispatch board (88% / 91%), the optimizer (72% / 85%) and the compliance checklist (64% / 77%). Managers use reporting (86%) and rate it 4.5. So we hide by role. We don't remove.
- **Tension 1.** Keep the checks, but capture them in the same step as Mark Delivered.
