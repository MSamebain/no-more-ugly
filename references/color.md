# Colour

Small touches. Not a theme park.

## Tokens before style

Semantic tokens first, accent, accent-ink, on-accent, surface, muted, line, alert, error, ok. Components consume tokens, never raw values copied everywhere. Light and dark are separate designs measured separately, hard-coded backgrounds removed.

## Accent in small touches

Accent appears on: active navigation state, focus outline, progress fill, validation moment, today marker, drag indicator, typographic accent, brand mark, default project colour. It does not appear on whole surfaces, backgrounds, primary buttons everywhere, navigation chrome, body text or cards, unless the product truly is that colour and the human chose it.

Semantic colours survive the accent: missing field, alert, overdue, warning, overload, error toast, in-progress status, partial availability. Priorities stay distinguishable without colour alone.

## Contrast, measured

- Text meeting 4.5:1 (NMU-003), light and dark separately, measured with a ratio function, never estimated by eye.
- Focus indicator meeting 3:1 (NMU-037) against its surroundings.
- White text on an accent background must be checked per accent choice. A brand pink at 3.28:1 with white is refused for text; darken the toast background shade until white passes 4.5:1 (NMU-003), visibly the same colour, ratio reported.
- Ink check on a pink badge may beat white. Choose by ratio, state the choice.

## User-chosen accent, including free hex

Offer a short, careful palette with a strong default, plus free hex entry when the product allows it:

- Text field with hash, 3 or 6 characters, native picker as complement, immediate preview, format error only after entry, one-tap return to presets.
- Synchronised between devices like the theme, applied before first paint, no flash of wrong colour.
- Variants derived automatically: accent, darkened accent-ink for small text in light, lightened in dark, darkened toast background for white text, focus accent meeting 3:1 (NMU-037), on-accent black or white whichever contrasts most.
- If the chosen colour is too light or too dark, say so on screen with the adjustment applied. Never silently illegible, even for white, black or pure yellow.

## One token source, counted debt

- Tokens live in one canonical source. Components consume tokens; a new hard-coded colour value in a component is refused until it becomes a token or is justified on the spot.
- Frozen hard-coded values inherited from the existing product are debt: counted, listed in the gap register, reduced lot by lot. The count before and after is reported; it never silently grows.
- Two lists defining the same colour will eventually disagree. Delete one in the same lot.

## Words and numbers carry proof too

- No superlative without proof in interface copy, marketing claims inside the product, or delivery reports. Fast, best, seamless: measured or removed.
- No invented figure. A number in a label, a badge, a report or a README is measured, sourced, or marked as an estimate. Rounded-up numbers are refused like unmeasured contrast.
- Labels are written from the user's point of view: what they get, what happens next, never internal vocabulary leaked onto the screen.

## Never colour alone

State, priority, error and progress always carry text, icon, position or counter as well. Colour is the touch, not the message (NMU-040).
