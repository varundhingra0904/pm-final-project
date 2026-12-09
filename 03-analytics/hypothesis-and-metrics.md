# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| _North-star_ | | _____ | _____ |
| _Leading indicator_ | | _____ | _____ |
| _Guardrail_ | | _____ | _____ |


# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Diego, the Doorstep Driver: A three-year veteran delivery driver who completes dozens of stops a day, often outdoors and one-handed
- **Goal , what this user is ultimately trying to achieve:** Mark each stop delivered quickly so he can move to the next one.
- **Friction / moment of misery , the specific pain blocking their goal:** Standing at a doorstep in the rain with a package in one hand, he must tap through three screens to confirm one delivery. He has started texting his dispatcher instead (UXR-01, BUG-2055, BUG-2079).
- **Current workaround , the external tool or manual process they rely on (M2):** External tool: SMS/text messaging to his dispatcher (UXR-01). This is the only workaround Diego states directly.
Adjacent channel: Dispatchers at other accounts run a WhatsApp group as "the real system" (UXR-02). This suggests Diego's texting is part of a wider off-platform pattern, though our data doesn't say whether Diego uses WhatsApp.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** RouteLogic’s growing complexity is frustrating frontline users, pushing them towards spreadsheets and competitors, putting customer retention, revenue and market leadership at serious risk.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** Value Proposition: "Less complexity, faster operations, greater value."
Why now? Because customers are already exploring alternatives. Delaying the transformation risks losing customer trust, adoption and market share.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** The data supports the "unused tools" burden, but not as strongly as UXR-04's "5%" claim implies.

**The 42% scheduling figure does not match M2.** None of the three red flags involve scheduling, and none are about coordinators' scheduling behavior.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** **It matches step 4, not Diego's steps 1-3.** The data is about *coordinators*, so it describes the dispatcher's side of the hack, not Diego's.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Drivers × Compliance: 2.8 (Weak): It's the only cell tying a driver to a workflow step that sits next to his "Mark delivered" moment. Snapshot 1 showed 64% of drivers use Compliance, so it's in his daily path, and it's the best available proxy for his friction.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** At the doorstep, one-handed in the rain, Diego faces a 3-tap, 3-screen "Mark delivered" flow (BUG-2055, High) and abandons the app to text his dispatcher.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Avg daily time lost to manual workarounds: 31 min, up from ~9 min two years ago (3.4x), Snapshot 3.
**Drivers × Compliance CSAT: 2.8 (Weak),** Snapshot 3. Compliance is in Diego's daily path (64% of drivers use it, Snapshot 1), and it is the nearest driver-side cell to his friction.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** ## Persona
**Diego, the Doorstep Driver**

## Role
A three-year veteran delivery driver who completes dozens of stops a day, often outdoors and one-handed.

## Goal
Mark each stop delivered quickly so he can move to the next one.

## Friction confirmed in reconciliation

- **Confirmed:**
  - The 3-tap, 3-screen "Mark delivered" flow, with core actions buried (UXR-01, BUG-2055, BUG-2079).
  - Diego abandons the app and texts his dispatcher instead.
  - The wider complexity pattern is corroborated by:
    - 31 min/day lost to workarounds, up from ~9 (3.4x).
    - 4 of 5 accounts citing complexity as a churn reason.
    - Drivers × Compliance CSAT of 2.8.
- **Not confirmed:**
  - No driver-side metric measures "Mark delivered" directly (taps, time, abandonment).
  - The dispatcher's manual relay (step 4) is still inferred, though coordinator workflow data makes it plausible.
  - Drivers rate Core Dispatch 4.3 (Strong), so the friction sits around a good core, not in it.

**Reconciled friction statement:** Diego's friction is not that the product fails him, but that its core action is too slow and buried under accumulated complexity, so he works around it in the moment.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Delivery drivers like Diego must tap through three screens to mark a stop delivered, because core actions are buried under accumulated features, so they bypass the app and push work off-platform.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Drivers like Diego mark stops delivered **in the app, not by text**, because a single-tap action is faster than the workaround. Completions land in the system in real time, so dispatchers stop relaying or re-entering them.

## Mapping to business outcomes


1. **Adoption → data trust:** In-app completion keeps the dispatch board accurate, which addresses the stale status that dispatchers can't trust (UXR-09, BUG-2072).
2. **Data trust → satisfaction:** Less time lost to workarounds should reverse the rise from ~9 to 31 min/day and ease the coordinator NPS drop (+18 → -12).
3. **Satisfaction → retention and churn:** A faster frontline experience removes the main reason accounts are leaving. 4 of 5 now cite complexity as a churn reason (up from 1 of 8), and renewal is at risk (UXR-10).
4. **Retention → revenue:** Protecting renewals preserves the revenue from accounts that bought for admin reporting, which managers rate 4.5.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** **Average daily time lost to manual workarounds**, currently **31 min**, up from **~9 min** two years ago
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Managers × Reporting CSAT: 4.5 (Strong)

- **It protects the product's purchase driver.** Admin reporting is why customers bought (UXR-10), and managers rate it highest of any cell on the heatmap.
- **Simplifying the frontline could damage it.** Stripping "legacy noise" risks removing or burying manager-facing features. The strategy mentions stripping noise, and managers are the ones who sign renewals.
- **It has a real baseline** and a clear threshold: it must stay at or above 4.0 (Strong band), with a hard floor at the current 4.5 as the target to hold.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** **8 weeks:** 2 weeks instrumentation and baseline, then a 6-week pilot with a subset of drivers and accounts. The window is long enough to see behavior settle, and short enough given that 4 of 5 accounts already cite complexity as a churn reason.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on **Diego's account of tapping through three screens to mark a delivered stop and texting his dispatcher instead (UXR-01, BUG-2055), alongside a 3.4x rise in daily time lost to workarounds (~9 → 31 min) and 4 of 5 accounts now citing complexity as a churn reason**, I believe that **replacing the 3-screen flow with single-tap "Mark delivered" and surfacing core actions on the home screen** for **delivery drivers like Diego** will result in **drivers completing deliveries in-app instead of off-platform, reducing complexity-driven churn risk**, as measured by a **35% reduction (31 → ~20 min)** in **average daily time lost to manual workarounds**. I will protect **Managers × Reporting CSAT (4.5, floor of 4.0)** and will make a go/no-go decision after **an 8-week pilot (2 weeks baseline, 6 weeks live)**.
