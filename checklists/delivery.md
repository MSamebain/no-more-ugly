# Delivery checklist

Before delivering interface work. Every box is observable or measurable. A box that cannot be verified is marked **not verified** with the reason, never ticked by optimism.

## Blockers

- [ ] Every touch target at least 44 px, none inside the home-indicator gesture zone.
- [ ] Text contrast measured at least 4.5:1 in light and dark separately. Focus at least 3:1 and visible.
- [ ] Touch inputs at least 16 px on iOS.
- [ ] No animation on keyboard actions or shortcuts. Search typing instant.
- [ ] Daily-gesture durations at most 300 ms, or documented exception with cap and test.
- [ ] Toast starts at the gesture, perceptible, replays every time, never steals focus. Errors sober.
- [ ] Loading indicator visible from the start, real progress dominant, ramp capped at 90%, no fake 100%, no frozen indicator.
- [ ] Empty states have a clear action. Errors say what failed, what was kept, what to do.
- [ ] No silent loss of a user gesture. Transient failure replayed where idempotent, never for creation.

## Mobile and installed web app

- [ ] `viewport-fit=cover` present. Safe areas top, bottom, sides on every fixed bar.
- [ ] Bottom bar compact, buttons fully above the home indicator, labels at least 11 px, badges legible.
- [ ] Main screens and creation in one tap. Taps counted before and after, reported.
- [ ] Visible back, permanent screen title, readable active state.
- [ ] No hover-only action, no HTML5 drag and drop on touch, no veil covering menu items.
- [ ] Nothing hidden behind the bottom bar. Toast above the bar. `100dvh` where height matters.
- [ ] Installed-app retest described: close fully, reopen, reload.

## Animation

- [ ] Shared duration tokens, frank ease-out entrances, exits faster or instant.
- [ ] Menus and popovers born from their trigger, panel from its edge, picker from its field.
- [ ] Press feedback about scale 0.97, no layout shift, keyboard exempt.
- [ ] Interruptible transitions. Interruption tested, or stated as covered by construction.
- [ ] Reduced motion: no rotation, no ramp, information in text and counters.
- [ ] Nothing loops on a work screen. Animation removed before animation added.

## Colour

- [ ] Semantic tokens, no hard-coded backgrounds, dark measured separately.
- [ ] Accent in small touches only. Semantic alert, overdue, error, in-progress preserved.
- [ ] User accent, palette and free hex, derived variants pass contrast, adjustment announced.
- [ ] Colour never carries state alone.

## Loading and states

- [ ] Useful screen before secondary data. Comments and details on demand.
- [ ] Request count before and after reported. Background indicator honest.
- [ ] Empty, loading, error, success, offline, extremes checked: long names, huge counters, 200% zoom.
- [ ] Drafts preserved, double submissions guarded, role guards on direct URL.

## Report

- [ ] Rules applied with numbers. Gaps found and fixed, before and after.
- [ ] Exceptions assumed with written reasons and caps.
- [ ] Limits stated plainly. No browser, phone or user test claimed that did not happen.
- [ ] Human retest in precise gestures, one hand where relevant.
