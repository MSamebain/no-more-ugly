# Before and after 03 — The ghost ring

Real case, anonymised. Same header, same background loading.

## Before

A 20 px ring in the header next to the search icon. At the start of member loading, progress was a determined 0%, so the accent arc had zero length. Only the track remained, pale grey on a near-white background, measured contrast 1.34:1. Even when the arc appeared, raw accent measured about 3.03:1 in light, stroke 2.5 px at 20 px diameter, too fine to read at a glance. The human annotated a screenshot with an arrow pointing at the ghost circle. The indicator showed nothing about where loading stood.

**Refusal:** invisible loading indicator, zero-length arc with no minimum segment. Blocker.

## After, mobile

The ring is removed on mobile. A fine line, 2.5 px, full width on the bottom contour of the header, discreet track, contrasted accent fill following the user accent. It advances even when blocked: visible start at 8%, asymptotic ramp slowing down, about 26% at 1 s, 40% at 2 s, 60% at 4 s, 79% at 8 s, capped at 90% until loading truly ends. Real progress, task pages and members, always dominant, never backwards. Frank completion at 100% only at real end, then fade. Failure: immediate disappearance, visible error, never a fake 100%.

## After, desktop

The ring stays, made legible: minimum segment 15% from the start, real value carried by aria, contrasted accent arc at least 4.5:1, visible track, stroke 3 px, round caps, reserved 20 px slot in the header so nothing moves.

## Numbers

|  | Before | After |
|---|---|---|
| Mobile indicator | 20 px pale ring | 2.5 px line under header |
| Start | 0%, arc length zero | 8% visible, ramp capped 90% |
| Track contrast | 1.34:1 | discreet but visible, accent contrasted |
| Completion | unclear | 100% only at real end, then fade |
| Reduced motion | rotation | no ramp, real progress and aria |

## What the agent must retain

An indicator that shows nothing lies by omission. On mobile a line under the header reads in one glance where a small ring gets lost. Simulated progress is allowed only dosed honestly: capped, slowing, real dominant, never backwards, never a fake finish.
