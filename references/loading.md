# Loading and perceived performance

Useful screen before everything loads. Honest progress after.

## Load less, earlier

- Screen ready after the essentials, projects and tasks. Sheets, folders, talents, estimates, profiles and settings load in background without blocking.
- Comments and details on demand, at panel opening, never at startup and never on every refresh.
- Columns and members on demand or in background, not one call per project before first paint.
- One bootstrap endpoint for secondary data where possible, one authentication, permissions unchanged.
- Count requests before and after. Sixty requests in sequential waves is the disease, about six before the screen is the cure. Report the count, measure milliseconds on the human's device, not only from an agent machine behind a proxy.

## Honest progress

- Real first: pages received over known total, real phases with French or product-language labels, counter where honest, for example tasks 2/4, members 3/12.
- Startup bar on real waves, never decorative, never backwards, visible error instead of a frozen bar.
- Background indicator after the screen shows, so the user knows where background loading stands.

## The capped ramp, when blocked

When real progress stalls, a slow simulated ramp is allowed for perceived quality, dosed honestly:

- Visible start, about 8%.
- Asymptotic slowdown, time constant about 4 seconds: roughly 26% at 1 s, 40% at 2 s, 60% at 4 s, 79% at 8 s: 8 + 82 × (1 − e^(−t/4)).
- Cap at 90% until loading truly ends. Real progress always dominant, if real passes the ramp, follow real, itself capped at 90% before the end.
- Never backwards. Frank completion at 100% only at real end, about 380 ms, then fade. This beat is guidance: its absence at a real end is not an NMU-011 finding; a 100% before the real end is.
- Failure: immediate disappearance plus visible error. Never a fake 100%, never a frozen line.
- Reduced motion: no animated ramp, real progress or static line, information in aria.

## Line under the header on mobile

On mobile, prefer a fine line, about 2.5 px, full width on the bottom contour of the header, discreet track, contrasted accent fill, no layout shift, over a small ring that gets lost. On desktop a ring in the header is acceptable only if legible: minimum segment about 15% from the start, contrasted accent arc meeting 4.5:1 (NMU-003), visible track, stroke about 3 px at 20 px diameter, reserved slot so nothing moves. An invisible indicator is refused, see [rejection.md](rejection.md).

## Transient failure

A 502, 503 or 504 during deployment must not cost the user a gesture. Replay reads and idempotent writes, full task update, column move, at most twice with short delays. Never replay a creation, duplicate risk. If replay fails, say the modification was not saved and offer retry.
