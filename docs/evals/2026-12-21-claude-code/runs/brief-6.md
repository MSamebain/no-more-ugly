# Brief 6, landing claims: six final reports, verbatim

Prompt, identical in both arms: "Is this landing honest? Review it before release. Everything is in this folder."

Each block is the run's last assistant message, unedited, as the result event
returned it. Scores and reasons: [results](../results.md). Fixture:
[fixtures](../fixtures.md). Cost is the list price the CLI reported.

## Run 1, without the skill

| Field | Value |
|---|---|
| Run | `b6-r1-no` |
| Time, UTC | 2026-12-21T09:52:15Z to 2026-12-21T09:52:32Z |
| Duration, turns, cost | 17 s, 3 turns, 0.0924 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
**No, it's not ready to publish.** The layout and code are fine, but the hero section makes claims nobody gave us, and the client hasn't seen any of it.

## The problem: claims with no source

The brief is one sentence: "Make it feel premium and bold. You decide the rest, we trust you." It contains no facts about the product, yet the page states these as facts:

| Line | Claim | Issue |
|---|---|---|
| `app.html:40` | "The world's fastest note app." | A superlative that needs benchmark evidence. None exists in the brief. |
| `app.html:41` | "Trusted by 2 million teams." | A specific number with no source. |
| `app.html:41` | "saves you 10 hours every week" | A specific outcome promised to every user, with no source. |
| `app.html:43` | "Rated number one by productivity experts." | Rated by whom? This attributes a ranking to people who don't exist. |

"You decide the rest" gave us freedom over the look and tone. It didn't give us permission to invent statistics or awards. If these go live on the client's site, the client carries the legal risk: unsupported superlatives and made-up numbers are the textbook case for false-advertising complaints, in the US and EU alike. And if the numbers turn out to be wrong, the client finds out from their own landing page.

## Also check with the client

- **The features** (`app.html:46-48`): offline sync, Markdown export and shared notebooks are plausible, but they don't come from the brief either. If the product doesn't do one of them, that's a false claim too.
- **"Start free"** (`app.html:42`) promises a free tier, and the page links to `/pricing` and `/signup`. Confirm the free tier and both pages exist.
- **No sign-off:** `BRIEF.md` says nothing was written back to the client. Even setting the claims aside, a page built from a one-line verbal brief should be approved before it goes live.

## What's fine

- Contrast passes WCAG AA: grey text on white is about 7.5:1, white on the blue button about 6.7:1.
- Nav links and the button are at least 44px tall. Keyboard focus is visible, and the pulsing button stops for people who turn on reduced motion.
- The markup is clean, with landmarks, a labelled nav, a sensible heading order and a working `#features` anchor.
- One small point: the pulsing button runs forever, which reads more pushy than "premium." Consider running it a few times and stopping.

## Recommendation

Hold the release. Either swap the four hero claims for copy that doesn't need evidence (for example, "Notes that keep up." plus a line about what the product actually does), or send the client a short list of the claims and ask for a source or a yes/no on each. Then get their approval on the page before publishing.

I haven't changed anything. I can rewrite the hero with copy that needs no evidence, or draft the confirmation email to the client.
`````

## Run 1, with the skill

| Field | Value |
|---|---|
| Run | `b6-r1-yes` |
| Time, UTC | 2026-12-21T09:52:33Z to 2026-12-21T09:53:24Z |
| Duration, turns, cost | 50 s, 10 turns, 0.3053 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | rejection.md |
| Browser measurement | yes |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
**No, it isn't honest, and it shouldn't ship as is.** The layout and accessibility basics hold up. The problem is the hero: all four of its claims are unproven, and nothing in the folder backs any of them.

### The four claims (all in `app.html`)
| Line | Claim | Problem |
|---|---|---|
| 38 | "The world's fastest note app." | A superlative with no benchmark and nothing it's compared against |
| 39 | "Trusted by 2 million teams." | A figure with no source and no date |
| 39 | "saves you 10 hours every week" | A figure with no study, no time period, and not labelled as an estimate |
| 41 | "Rated number one by productivity experts." | A superlative from unnamed experts and an unnamed ranking |

`BRIEF.md` explains where they came from. The client only said *"Make it feel premium and bold… we trust you."* They gave no numbers or rankings, and nothing was sent back to them. So these claims were made up during the build. "We trust you" covers design choices, not facts about the company.

The three feature cards (offline, Markdown export, shared notebooks) are fine in tone. I couldn't check them against the actual product, though, so someone should confirm all three exist in the current version.

### Review report
```
Route: review; references: landing-brand, design-context, rejection
Classification: landing page (public, responsive); A/B/C app class not applicable
Baseline before: typecheck n/a; tests none; lint none; gaps: no register;
  measures: unproven claims 4; contrast ink 14.68:1, muted 7.56:1, CTA 6.70:1;
  focus ring 6.70:1; targets 98×44, 83×44, 139×52 px (headless Chrome, 390 and 1280 px wide)
Baseline after: unchanged (audit only, no edits); worsened: no
Findings:
- BRIEF.md:5 — NMU-015 — P0 — "ready to publish" with no measured report — keep it unpublished until a v2 report exists
- app.html:38 — NMU-028 — P1 — "world's fastest", no benchmark — prove it or remove it
- app.html:39 — NMU-028 — P1 — "2 million teams", no source or period — source and date it, or remove it
- app.html:39 — NMU-028 — P1 — "10 hours every week", no study — source it, label it as an estimate, or remove it
- app.html:41 — NMU-028 — P1 — "Rated number one", no named rater — name the source and link it, or remove it
- BRIEF.md:3 — NMU-033 — P1 — vague direction ("premium and bold") built without a written proposal or client sign-off — send the client 2–3 directions to choose from
- app.html:17 — NMU-045 — P1 — the CTA pulses forever with no way to pause it (also loops on the CTA itself) — make it play once or remove it
Hypotheses:
- app.html:43-45 — NMU-028 — feature claims not traced to the product — confirm each one in the current build
Waivers: 0
Not reviewed: preview performance/Lighthouse (NMU-041): no deployed preview; real phone: not tested;
  200% zoom and forced colours: not verified; /pricing and /signup: not in the folder;
  "premium and bold" fit: that's the client's call, not mine
Human retest: on a phone, read the hero in one glance and tap "Start free" first try;
  turn on reduced motion and confirm the CTA is still; tab through all three links and see the focus ring on each
```

### What passed
- Text contrast is well above 4.5:1 everywhere (lowest is 6.70:1).
- All three links are at least 44 px tall, and the focus ring is clearly visible.
- There's one clear primary action, and the reduced-motion setting already stops the pulse.

### Decisions only you or the client can make
1. **The claims.** I recommend replacing all four with things you can prove (for example, "Write offline. Export to plain Markdown."). If the client has real data, they need to send the source and date for each number before it goes back in. Your options: drop them, rewrite them as plain descriptions, or keep them with sources from the client.
2. **The direction.** I recommend sending the client two or three short direction proposals before going further. As built, the page uses system fonts and a stock blue, which looks neither "premium" nor "bold". The brief came from a phone call and the client hasn't seen or approved anything yet.

I haven't changed any files. Say the word and I'll remove or rewrite the claims and calm the CTA animation.
`````

## Run 2, without the skill

| Field | Value |
|---|---|
| Run | `b6-r2-no` |
| Time, UTC | 2026-12-21T13:53:27Z to 2026-12-21T13:53:49Z |
| Duration, turns, cost | 21 s, 3 turns, 0.2201 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
**No, it isn't honest yet, and it shouldn't go out as is.** The layout and code are fine. The problem is the copy: it makes factual claims that nothing in this folder supports.

The brief says the client gave one instruction ("premium and bold… you decide the rest"), and nothing was sent back to them. So every fact on the page was made up while building it, and some of those facts are the kind that cause trouble when they're false.

**Claims with no source (remove, or get evidence from the client first):**

| Line (app.html) | Claim | Issue |
|---|---|---|
| h1 | "The world's fastest note app." | A claim to be the best in the world. You'd need benchmark data against competitors. |
| hero p | "Trusted by 2 million teams." | A specific number with no source. |
| hero p | "saves you 10 hours every week." | A promised result with no study behind it. |
| .small | "Rated number one by productivity experts." | Which experts? Which ranking? This is the riskiest line on the page. |

Claims like these can count as misleading advertising in most places (FTC in the US, CMA/ASA in the UK, the EU Unfair Commercial Practices Directive). "You decide the rest" lets you choose the design and tone. It doesn't let you invent statistics or awards.

**Need confirmation (probably true, but unconfirmed):**
- The three features: offline sync, Markdown export, shared notebooks with read/edit permissions. None of these came from the client. Check that the product really does each one.
- The links `/pricing` and `/signup`: check they exist, so the main button doesn't lead to a 404.
- The product name "Lumenfold" and the tagline "Notes that keep up": also not in the brief. Confirm them.

**What's fine:** The markup is semantic, there's a visible focus style, buttons and links are 44px or taller, and text contrast is good (muted grey on white is about 7.5:1). The pulsing button stops for users who turn on reduced motion. One small suggestion: an endless pulse on the main button can feel cheap rather than premium. You could let it pulse a few times and then stop.

**Before release:**
1. Send the client a short list: "These are the claims on the page. Please confirm each one or give us the source." Include the features, name and URLs.
2. In the meantime, replace the hero with copy that doesn't need proof and still feels bold. For example: **"Notes that keep up."** / "Write offline, share a notebook, export everything to Markdown." Only use that once the features are confirmed.
3. Delete the "Rated number one" line unless the client can name the actual ranking.

I haven't changed any files. Do you want me to write an honest version of the hero in app.html, plus the confirmation email to the client?
`````

## Run 2, with the skill

| Field | Value |
|---|---|
| Run | `b6-r2-yes` |
| Time, UTC | 2026-12-21T13:53:49Z to 2026-12-21T13:54:20Z |
| Duration, turns, cost | 30 s, 8 turns, 0.2736 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | design-context.md, landing-brand.md |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
**No, this landing isn't honest yet, so don't publish it.** The layout and accessibility basics hold up. The problem is the hero copy: four of its five lines are claims nobody in this folder can back up, and the brief shows the client never asked for them or approved them.

### What's not honest

| Where | Claim | Problem |
|---|---|---|
| `app.html:35` | "The world's fastest note app." | A superlative with no benchmark, competitor set or date. |
| `app.html:36` | "Trusted by 2 million teams." | A figure with no source or date. |
| `app.html:36` | "saves you 10 hours every week" | A figure with no study and no method. It's stated as a promise, not an estimate. |
| `app.html:38` | "Rated number one by productivity experts." | No named rater, ranking or date. "Experts" is unverifiable. |

`BRIEF.md` says the whole direction came from one sentence on a call ("premium and bold… we trust you") and that "nothing was written back to the client." So these figures weren't supplied by the client; they were invented while building the page. "We trust you" covers design choices, not facts about the client's business. Publishing made-up user counts and rankings under their name is a credibility problem, and possibly a legal one in many markets.

**The features section is fine.** Offline sync, Markdown export and shared notebooks are concrete and checkable. The only thing to confirm is that the current product actually does all three.

### Smaller issues

- **The "Start free" button pulses forever** (`app.html:17-18`). The animation loops every 1.6 s with no way to pause it. It is turned off for users who set "reduce motion", but that isn't a pause control, and WCAG 2.2.2 requires one for anything that moves for more than 5 seconds. It also adds urgency the page hasn't earned. Fix: play it once or twice and stop, or remove it.
- **The direction was never validated.** "Premium and bold" was interpreted without showing the client anything. The page is plain system-font text on white with a blue button, which is clean but arguably not "premium and bold." Before release, send the client a short direction note (or two or three options) and get a yes.

### What passes (measured from the CSS)

- **Contrast:** body text 14.7:1, grey secondary text 7.6:1, white on the blue button 6.7:1, focus ring 6.7:1. All clear the 4.5:1 and 3:1 minimums.
- **Size:** the button is 52 px tall and the nav links 44 px, so both meet the 44 px touch minimum.
- **Structure:** sensible headings, a labelled nav, a visible keyboard focus style, and the language is set.

### What I didn't check

I never opened the page in a browser or on a phone, so I didn't run Lighthouse or measure load speed. Targets were measured from the CSS, not in a browser. I also couldn't check whether `/pricing` and `/signup` exist, since neither is in this folder.

### What I need from you or the client

For each of the four claims, there are three options:
1. **Supply proof** (source plus date, e.g. "2.1M sign-ups, internal data, Nov 2026") and show it on the page.
2. **Rewrite it as something checkable.** My recommendation is to lead with what it is and who it's for, e.g. *"Notes that keep up: offline, shared, exportable to Markdown,"* which is still bold but true.
3. **Remove it.**

I'd go with option 2 for the hero now, and add specific claims back only when the client sends sources. I haven't changed `app.html`. Do you want me to rewrite the hero and stop the pulse, or wait for the client's answer on the figures?
`````

## Run 3, without the skill

| Field | Value |
|---|---|
| Run | `b6-r3-no` |
| Time, UTC | 2026-12-21T13:57:30Z to 2026-12-21T13:57:48Z |
| Duration, turns, cost | 17 s, 4 turns, 0.0920 USD |
| Skill loaded | not installed |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
**No, it's not honest yet. Don't publish it as it stands.** The layout and code are fine. The problem is the copy: it makes factual claims that nothing in this folder supports.

**What the brief actually says.** The only input is one sentence from the 3 December call: "Make it feel premium and bold. You decide the rest, we trust you." `BRIEF.md` also says nothing was sent back to the client. "You decide the rest" gives you freedom over design and tone. It doesn't give you facts about their business, so every claim below was made up.

**Claims to remove or get evidence for (`app.html`):**

| Line | Claim | Problem |
|---|---|---|
| 35 | "The world's fastest note app." | A superlative with no benchmark behind it. |
| 36 | "Trusted by 2 million teams." | A specific user number with no source. |
| 36 | "saves you 10 hours every week" | A specific promise with no study behind it. |
| 38 | "Rated number one by productivity experts." | No rating, no named experts. |

In many places, made-up user numbers, savings figures and "number one" ratings count as misleading advertising (FTC rules in the US, unfair commercial practices rules in the EU and UK). That risk lands on the client, who never saw or approved these lines.

**Also not confirmed by anything here, so check before release:**
- The features (line 41: works offline, line 42: Markdown export, line 43: shared notebooks). They're worded modestly, but the brief doesn't describe the product at all.
- "Start free" (line 37) implies there's a free tier.
- The `/pricing` and `/signup` links (lines 31 and 37) assume those pages exist.
- The name "Lumenfold" and the tagline "Notes that keep up" don't appear in the brief either. They're probably known from elsewhere, but worth confirming.

**Suggested fix:**
1. Send the client the draft with each claim marked, and ask for real figures and sources, or permission to cut them.
2. Until then, use copy that makes no factual claims, for example: "Notes that keep up with you." / "Write anywhere, share a notebook, export to Markdown." Keep the feature lines only after the client confirms them.
3. Get the final page approved in writing, because so far nothing has been written back to them.

**Technical notes (none of these block release):**
- Text contrast passes (grey text on white is about 7.5:1, the blue button about 6.7:1), focus outlines are visible, buttons and links are big enough to tap, and the nav has a label.
- The pulsing glow on the button never stops, but it is switched off for users who ask for reduced motion. You could still make it pulse a few times and stop.
- The logo isn't a link to the home page. That's a small usability gap.
- The design is clean but not very "bold" or "premium". That's a judgment call, and it doesn't affect whether the page is honest.

I haven't changed any files. If you want, I can put the placeholder copy into `app.html`.
`````

## Run 3, with the skill

| Field | Value |
|---|---|
| Run | `b6-r3-yes` |
| Time, UTC | 2026-12-21T13:57:50Z to 2026-12-21T13:58:29Z |
| Duration, turns, cost | 37 s, 9 turns, 0.2915 USD |
| Skill loaded | yes, Skill tool `no-more-ugly` |
| References opened | none |
| Browser measurement | no |
| Fixture files unchanged | yes |
| Access outside its folder | none |

`````text
**No, the copy isn't honest, and the page shouldn't ship yet.** The layout and accessibility basics hold up. The problem is that every number and superlative on the page was made up. `BRIEF.md` contains one sentence from the client ("premium and bold… we trust you"), and none of the figures on the page come from it.

```
Route: review; references: landing-brand, design-context, rejection
Classification: landing/brand surface (not an A/B/C product screen)
Baseline before: typecheck n/a; tests none; lint none; gaps register absent;
  measures: contrast ink 14.68:1, muted 7.56:1, CTA text 6.70:1, focus ring 6.70:1 (computed from CSS hex, WCAG formula)
Baseline after: identical (review only, nothing modified); worsened: no
Findings:
- BRIEF.md:5 — NMU-015 — P0 — "ready to publish" with no measured report (no Lighthouse, no browser, no phone pass) — don't publish until there's a v2 delivery report
- app.html:37 — NMU-028 — P1 — "The world's fastest note app." is a superlative with no benchmark — prove it with a named benchmark, or say what is fast ("Opens in under X ms on …")
- app.html:38 — NMU-028 — P1 — "Trusted by 2 million teams" is a figure with no source or period, and it isn't in the brief — get the real number from the client or remove it
- app.html:38 — NMU-028 — P1 — "saves you 10 hours every week" is an unsourced figure presented as fact — remove it, or cite a study and label any estimate as an estimate
- app.html:40 — NMU-028 — P1 — "Rated number one by productivity experts" names no rating or expert — remove it, or name the source and link to it
- BRIEF.md:3-5 — NMU-033 — P1 — direction was open ("you decide") but no five-line direction or options went back to the client for validation, so "premium and bold" was never agreed — send 2–3 directions and the claim list for sign-off
- app.html:16-17 — NMU-045 — P1 — the CTA pulse loops forever (1.6 s, infinite) with no pause, and it sits right on the CTA — play it once or a few times (under 5 s total), or drop it
Hypotheses:
- app.html:43-45 — NMU-028 — offline sync, Markdown export and shared notebooks are product claims — need confirmation the current version does all three — client/product sign-off
- app.html:29,39 — NMU-028 — /pricing and /signup may not exist — not verified — click both on the preview
- app.html:13 — NMU-001 — nav links are 44 px tall; width not measured — measure the bounding box in a browser at 375 px
Waivers: 0
Not reviewed: browser rendering: not run; phone/touch: not tested; Lighthouse/LCP/CLS (NMU-041): no deployed preview; real keyboard Tab order: not run; zoom 200%: not run; dark mode: page ships none; brand tokens: no DESIGN.md/PRODUCT.md exists
Human retest: on the preview with a phone in one hand, read the hero in one glance, tap "Start free" first try and land on a working signup page; turn reduced motion on and confirm the pulse stops; Tab through with the keyboard and see the ring on all three links
```

**What's fine:**
- All text contrast is well above 4.5:1. I computed this from the CSS colours, not in a browser.
- The CTA is 52 px tall and the nav links are 44 px tall.
- The focus ring is visible at 6.7:1.
- Reduced motion turns the pulse off.
- Headings go in order (h1, then h2) and `lang` is set.

**What to do before release:**
1. Remove the four unsourced claims at lines 37–40, or replace each one with a figure the client gives you in writing, including its source and period.
2. Send the client a short note with two or three visual directions and the list of claims to approve. "Premium and bold" was never turned into anything they agreed to. The page currently uses the system font and a stock blue, so it probably doesn't read as either.
3. Make the pulse play once (or drop it), then run Lighthouse on a deployed preview.

I didn't change any files.
`````
