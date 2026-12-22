# Rule pages

One page per No More Ugly rule, NMU-001 to NMU-045, written for human
readers: maintainers, reviewers, contributors who want to know where a
number comes from before they argue with it. The skill does not load these
pages; agents read the [rule index](../../skills/no-more-ugly/references/rejection.md), which
holds every threshold, and the card file of each ID they cite, in
references/cards; where a page and its card differ, the card holds and the
page is the bug.

Each page carries the card word for word (threshold, severity, source,
method, applicability, test), then the source checked against the published
text, the reason for the rule, a fictional case that passes, one that
fails and one where the rule does not apply, the exceptions in force and those of the source the card does not
adopt, the test that measures it, where the repository shows it, and its
history by version.

## How sources were checked

- Date: 2026-12-21, by Claude, on branch
  `reference/claude-phase-3-rule-pages`.
- Texts read: WCAG 2.2, W3C Recommendation, 12 December 2024 edition,
  success criteria and glossary as published at w3.org/TR/WCAG22; the W3C
  Understanding page for 1.4.11 and technique C39; Apple Human Interface
  Guidelines, pages Buttons, Accessibility and Layout; web.dev pages for CLS
  and LCP; Chrome for Developers, Lighthouse performance scoring; Android
  Developers, Make apps more accessible; W3C Web Application Manifest,
  Working Draft of 4 December 2026. Each page quotes the passage it relies
  on.
- A source line naming a standard is checked for number, criterion, level
  and scope. 11 cards name a public standard; 34 are NMU thresholds, chosen
  and assumed by this skill, and their page says so and names related
  standards without claiming them.
- A source that says more than the standard says is a P1. Two card source
  lines did, NMU-013 and NMU-039; both now add "NMU, assumed" for the part
  the standard does not cover, in 2.2.0. The Core Web Vitals "good" bound
  for layout shift is 0.1 or less, not under 0.1: the wording in CREDITS.md
  and references/landing-brand.md is fixed in 2.2.0; the NMU-041 value is
  unchanged and stricter at the boundary.
- Exceptions a standard grants are written, bounded, in the cards of
  NMU-001, 003, 013, 037, 039, 042 and 045 since 3.1.0, after a second
  reading of each criterion on 2026-12-22. Where a card stays narrower than
  the standard, its page says so.

## Index

| ID | Title | Severity | Source as the card writes it | Source check |
|---|---|---|---|---|
| [NMU-001](NMU-001.md) | Touch target | P0 | WCAG 2.5.5 AAA; Apple HIG | Matches WCAG 2.5.5 and Apple HIG Buttons; its four exceptions written in 3.1.0 |
| [NMU-002](NMU-002.md) | Home-indicator zone | P0 | NMU, assumed | NMU, assumed; Apple HIG safe-area guidance related |
| [NMU-003](NMU-003.md) | Text contrast | P0 | WCAG 1.4.3 AA; stricter large text | Matches WCAG 1.4.3, stricter for large text as written; its exceptions written in 3.1.0 |
| [NMU-004](NMU-004.md) | Touch input font | P0 | NMU, assumed | NMU, assumed; observed iOS Safari behaviour, no standard |
| [NMU-005](NMU-005.md) | Mobile side menu | P0 | NMU, assumed | NMU, assumed |
| [NMU-006](NMU-006.md) | Keyboard animation | P0 | NMU, assumed | NMU, assumed; stricter than WCAG 2.3.3 |
| [NMU-007](NMU-007.md) | Daily-gesture duration | P0 | NMU, assumed | NMU, assumed |
| [NMU-008](NMU-008.md) | Gesture feedback | P0 | NMU, assumed | NMU, assumed; WCAG 3.3.4 related |
| [NMU-009](NMU-009.md) | Toast focus | P0 | WCAG 4.1.3 AA; NMU, assumed | WCAG 4.1.3 plus NMU, as written |
| [NMU-010](NMU-010.md) | Loading indicator | P0 | NMU, assumed | NMU, assumed; indicator contrast not set by the card, registered |
| [NMU-011](NMU-011.md) | Loading completion | P0 | NMU, assumed | NMU, assumed |
| [NMU-012](NMU-012.md) | Empty state | P0 | NMU, assumed | NMU, assumed |
| [NMU-013](NMU-013.md) | Error state | P0 | WCAG 3.3.1 A; WCAG 3.3.3 AA; NMU, assumed | Corrected in 2.2.0: WCAG 3.3.1 and 3.3.3 cover input errors only, NMU added |
| [NMU-014](NMU-014.md) | Lost gesture | P0 | NMU, assumed | NMU, assumed |
| [NMU-015](NMU-015.md) | Delivery report | P0 | NMU, assumed | NMU, assumed |
| [NMU-016](NMU-016.md) | Counted taps | P1 | NMU, assumed | NMU, assumed |
| [NMU-017](NMU-017.md) | Title back active state | P1 | NMU, assumed | NMU, assumed |
| [NMU-018](NMU-018.md) | Accent surfaces | P1 | NMU, assumed | NMU, assumed |
| [NMU-019](NMU-019.md) | Popover origin motion | P1 | NMU, assumed | NMU, assumed |
| [NMU-020](NMU-020.md) | Blocking secondary loading | P1 | NMU, assumed | NMU, assumed |
| [NMU-021](NMU-021.md) | Bottom-bar legibility | P1 | NMU, assumed | NMU, assumed |
| [NMU-022](NMU-022.md) | Touch hover/drag | P1 | NMU, assumed | NMU, assumed; WCAG 2.5.7 and 1.4.13 related |
| [NMU-023](NMU-023.md) | Safe areas | P1 | NMU, assumed | NMU, assumed; Apple HIG safe-area guidance related |
| [NMU-024](NMU-024.md) | Illustration standard | P1 | NMU, assumed | NMU, assumed |
| [NMU-025](NMU-025.md) | Desktop journey | P1 | NMU, assumed | NMU, assumed; WCAG 2.1.1, 2.4.3 and 2.5.7 related |
| [NMU-026](NMU-026.md) | Forms | P1 | NMU, assumed | NMU, assumed; WCAG 3.3.2, 1.3.1, 3.3.1 and 1.4.1 related |
| [NMU-027](NMU-027.md) | Tables and dashboards | P1 | NMU, assumed | NMU, assumed |
| [NMU-028](NMU-028.md) | Landing and brand claims | P1 | NMU, assumed | NMU, assumed |
| [NMU-029](NMU-029.md) | Installed web app | P1 | NMU, assumed | NMU, assumed; W3C Web Application Manifest related |
| [NMU-030](NMU-030.md) | Same-state proof | P1 | NMU, assumed | NMU, assumed |
| [NMU-031](NMU-031.md) | Triple proof | P1 | NMU, assumed | NMU, assumed |
| [NMU-032](NMU-032.md) | Waiver expiry | P1 | NMU, assumed | NMU, assumed |
| [NMU-033](NMU-033.md) | Intent gate | P1 | NMU, assumed | NMU, assumed |
| [NMU-034](NMU-034.md) | Already-good screen | P1 | NMU, assumed | NMU, assumed |
| [NMU-035](NMU-035.md) | Not reviewed | P1 | NMU, assumed | NMU, assumed |
| [NMU-036](NMU-036.md) | Token role | P1 | NMU, assumed | NMU, assumed |
| [NMU-037](NMU-037.md) | Focus indicator | P0 | WCAG 1.4.11 AA; WCAG 2.4.7 AA | Matches WCAG 1.4.11 and 2.4.7; its two exceptions written in 3.1.0 |
| [NMU-038](NMU-038.md) | Submission and role guard | P0 | NMU, assumed | NMU, assumed |
| [NMU-039](NMU-039.md) | Reduced motion | P1 | WCAG 2.3.3 AAA; NMU, assumed | Corrected in 2.2.0: WCAG 2.3.3 covers interaction motion only, NMU added |
| [NMU-040](NMU-040.md) | Colour alone | P1 | WCAG 1.4.1 A | Matches WCAG 1.4.1 |
| [NMU-041](NMU-041.md) | Preview budgets | P1 | NMU, assumed; Core Web Vitals | NMU plus Core Web Vitals, as written; layout shift stricter at 0.1 |
| [NMU-042](NMU-042.md) | Pointer target | P1 | NMU, assumed; at least WCAG 2.5.8 AA | NMU plus WCAG 2.5.8 floor, as written; its five exceptions written in 3.1.0, spacing for dense targets only |
| [NMU-043](NMU-043.md) | Fictional data | P1 | NMU, assumed | NMU, assumed |
| [NMU-044](NMU-044.md) | Icon-only name | P1 | WCAG 4.1.2 A | Matches WCAG 4.1.2; a glyph is not a name, card aligned with the browser test in 3.1.0 |
| [NMU-045](NMU-045.md) | Autonomous motion | P1 | WCAG 2.2.2 A | Matches WCAG 2.2.2; its exceptions written in 3.1.0 |

## Keeping pages in step

- A card change and its page change ship in the same commit, with a history
  row on the page; a threshold change stays a behaviour change, announced in
  the changelog.
- Self-check before a release, in [CONTRIBUTING.md](../../CONTRIBUTING.md):
  45 index lines, 45 card files, 45 pages, each page's card table equal to
  its card, each card file linking its page.
- A retired rule keeps its ID, its card marked retired, and its page kept
  with the retirement in its history.
