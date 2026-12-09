# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

- **Role, who are you solving for?:** _(not filled in)_
- **Goal, what is this user ultimately trying to achieve?:** _(not filled in)_
- **Friction, the main barrier (moment of misery) stopping them:** _(not filled in)_
- **External tools the user is forced to use:** _(not filled in)_
- **The process, the 3–5 manual steps they take:** _(not filled in)_
- **Core frustration, where the process feels most "broken":** _(not filled in)_
- **The evidence, a quote or behavior from the research:** _(not filled in)_
- **Journey map, a shareable link or the map file you committed:** _(not filled in)_


# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Diego, the Doorstep Driver: A three-year veteran delivery driver who completes dozens of stops a day, often outdoors and one-handed
- **Goal, what is this user ultimately trying to achieve?:** Mark each stop delivered quickly so he can move to the next one.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Standing at a doorstep in the rain with a package in one hand, he must tap through three screens to confirm one delivery. He has started texting his dispatcher instead (UXR-01, BUG-2055, BUG-2079).
- **External tools, the outside platforms or tools the user is forced to use:** - External tool: SMS/text messaging to his dispatcher (UXR-01). This is the only workaround Diego states directly.
- Adjacent channel: Dispatchers at other accounts run a WhatsApp group as "the real system" (UXR-02). This suggests Diego's texting is part of a wider off-platform pattern, though our data doesn't say whether Diego uses WhatsApp.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. Diego reaches a doorstep and hands over the package.
2. He tries to mark the stop delivered but faces a 3-tap, 3-screen flow (BUG-2055).
3. He skips the app and texts his dispatcher instead.
4. The dispatcher then has to update the system, or relay the status manually. Our research doesn't confirm this step, so it should be validated in follow-up interviews.
- **Core frustration, the exact moment the process feels most “broken”:** Diego is at the doorstep, package in one hand, rain falling, and the app asks for a second tap on a second screen just to say "delivered.


The process feels most broken at the second screen. The first tap suggests this should be quick. The next screens show it won't be, and he is already standing exposed with his hands full. He abandons the app and texts his dispatcher (UXR-01, BUG-2055).
- **The evidence, a specific quote or behavior from the research that proves this:** ## Primary Quote (UXR-01, Diego)
"To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead."

Proves: the friction (3 screens), the context (rain, one-handed), and the behavior (abandoning the app for text).
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/varundhingra0904/pm-final-project/blob/main/journey-map.html
