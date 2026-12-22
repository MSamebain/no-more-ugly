# Example: the living gap register

Anonymised worked example. Known gaps in one place, each with severity and a chosen fix, corrected in one block, history kept with commits. The mistake this prevents: gaps scattered in chat and memory, rediscovered by the human, who ends up redoing the work behind the agent.

## Register, open gaps

| Where | Gap, measured | Severity | Chosen fix | State |
|---|---|---|---|---|
| Bottom bar, installed web app | Labels 6 px from the screen edge, inside the home-indicator zone, taps stolen | P0 blocker | `viewport-fit=cover`, real safe-area inset, 46 px targets | Scheduled, next lot |
| Validation toast | Emitted after three network calls, perceived as nothing | P0 blocker | Emit at the gesture, replace on failure, replay every time | Scheduled, next lot |
| Loading ring | 20 px, 0% arc, 1.34:1 contrast, reads as a pale circle | P1 major | Minimum 15% segment, contrasted accent arc, or header line on mobile | Scheduled, next lot |
| Colour values | 23 hard-coded values outside the token source | P1 major | Tokenise lot by lot, count reported each delivery | In progress, 23 to 17 |
| Empty chantier figure | Finish below product level, unreadable at small size | P3 polish | One good figure or none, low intensity, empty state only | Open, awaiting direction |

## Rules the register enforces

- **Fixed in one block:** the three blockers and majors above ship in one dedicated lot, re-verified together. Only a critical gap harming users now jumps the queue, alone.
- **Exceptions justified on the spot and bounded, each one a waiver:** the validation toast may run 600 ms total because it is the satisfaction moment, once, errors sober, reduced motion respected, cap written in a test. The exception never extends silently to other animations.
- **Waiver with expiry (fictional dates, example):** NMU-007 waived for the validation toast only, reason satisfaction moment, scope task validation, cap 600 ms total once, test reduced-motion and error sobriety checked, owner maintainer, expires 2027-01-31 or at the next animation review. Expired or no-longer-masking waiver equals failure; waiver count stated in every report headline.
- **Baseline honesty:** every delivery reports gaps before and after. A new gap introduced by the lot is named as a failure of the lot. Inherited debt is counted and scheduled, never hidden.
- **History keeps the commit:** fixed gaps move below with the commit that fixed them. Nothing is deleted to make the register look clean.

## History, fixed

| Gap | Fixed by | Proof |
|---|---|---|
| Side menu veil intercepting taps | commit `a1b2c3d` (fictional hash, example) | Veil physically limited outside the panel, targets 46 px, retest one-handed |
| Accent on whole surfaces | commit `d4e5f6a` (fictional hash, example) | Small touches only, semantic colours preserved, contrast measured light and dark |

## Prompt to try

> Open the gap register for this product with No More Ugly. List every known UI and UX gap with measure, threshold, severity and chosen fix. Mark exceptions with reason, cap and test. Report the baseline count, and refuse any delivery that worsens it without naming the new gap.
