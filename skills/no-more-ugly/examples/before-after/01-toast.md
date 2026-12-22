# Before and after 01 — The invisible toast

Real case, anonymised. Same screen, same brief: confirm a validated task.

## Before

A discreet slide, a pale badge, a check drawn too small and too fast. Worse, the toast was emitted only after loading the board, posting the column change and re-reading the task, well after the click, when the gaze was already elsewhere. Human verdict, verbatim in spirit: "I saw nothing special. Is it just the slide?"

Measures: entry 240 ms, slide 12 px, badge 22 px tinted at 16%, ring drawn in 280 ms, check in 200 ms, display 2.6 s, emitted after network calls. One path emitted nothing at all.

**Refusal:** feedback after the gaze left is feedback lost. Blocker, toast timing. Major, perceptibility.

## After

Toast emitted immediately at the gesture, synchronous with the tap, network failure replaces it with a sober error. Accent background, white text and refined white icon, badge 36 px, ring and check drawn readably, brief halo and micro-strokes once, display 3.4 s. Rhythm then tuned by eye with the human: a first shortening to 460 ms total felt too fast, final cap 600 ms total, documented exception in the motion test.

Contrast: white on the raw brand pink measured 3.28:1, refused for text. Toast background darkened to a shade measuring 4.75:1 with white, visibly the same colour. Every accent choice measured above 4.5:1.

## Numbers

|  | Before | After |
|---|---|---|
| Emission | after network calls | at the gesture |
| Entry | 240 ms, 12 px | 480 ms, 32 px, controlled overshoot |
| Badge | 22 px, tinted | 36 px, full accent background |
| Total motion | not reconstructed: entry 240 ms, ring 280 ms, check 200 ms, sequence not recorded; unseen | capped 600 ms, felt |
| White text contrast | not applicable, ink text | 4.75:1 measured |

## What the agent must retain

Success that nobody sees is a defect, not modesty. Start feedback at the gesture, make the satisfaction moment perceptible once, measure the contrast of the celebration, tune rhythm with the human eye, document the exception with its cap.
