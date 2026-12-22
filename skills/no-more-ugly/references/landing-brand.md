# Landing and brand surfaces

Landing and brand work enters No More Ugly under the same gate, with one
inversion stated plainly: the brand rules, skills advise. Direction is the
brand's call, proven in a lab before the page; this skill refuses what
cannot prove itself on the page: unproven claims, invisible calls to action,
motion that agitates, performance and accessibility promised but not
measured, conversion tricks that deceive.

## The brand decides, in a lab

- Brand strategy, voice and design system are the single sources. Tokens,
  type and colour territories come from them, never invented per page,
  never hard-coded outside the token source. Debt of frozen values is
  counted, like everywhere else.
- Open direction is shown as comparable proposals in a lab or preview and
  reported before correcting. A remark that opens a direction calls for
  options to compare, not a silent delivery. The human chooses; the chosen
  direction is then proven like everything else.
- A missing brand decision is a STOP plus a question, with a recommendation
  and options. Inventing a territory, a claim or a figure is refused.

## Hero and proof

- The hero states what it is, for whom, and the next action, readable in
  one glance, primary action visible without scrolling on the target
  device, target meeting 44 px (NMU-001) on touch, contrast measured at least
  4.5:1 (NMU-003) over the actual background, image included.
- Proof before superlative: no superlative, no figure, no logo, no
  testimonial without a source the maintainer can show. Numbers state
  their period and source; estimation is marked estimation.
- Voice is codified and checked: banned words absent, claims the current
  version cannot honour do not ship; the text waits for the product, never
  the reverse.
- Imagery at the finish level of the brand or none. A mediocre figure is
  refused on a landing page exactly as in an empty state.

## Motion that breathes

- Brand motion may breathe where interface motion must be instant: slower,
  once, in service of the story, never agitating, never looping over the
  call to action, never delaying the useful content. Anything that moves,
  blinks or scrolls by itself beyond 5 s (NMU-045) has pause, stop
  or hide (WCAG 2.2.2).
- Daily-gesture rules still hold for interactive elements: press feedback,
  menus from their trigger, keyboard instant, exits faster than entries.
- Reduced motion wins, always: static composition carries the same message.
  Scroll-driven effects never hide content from keyboard, find-in-page or
  assistive technology.

## Performance and accessibility, measured

- Budgets measured on the deployed preview, not localhost: Lighthouse
  mobile performance at least 80 and accessibility at least 90 as this
  skill's working thresholds, stated as such, median of three runs on the
  default mobile profile, or the miss registered with its chosen fix
  (NMU-041).
- Largest contentful paint at most 2.5 s and layout shift under 0.1 (NMU-041);
  Core Web Vitals call 2.5 s or less and 0.1 or less "good", so the layout
  shift budget is stricter at 0.1. Lab or field stated, fonts and hero media
  budgeted, nothing essential behind a script that can fail silently.
- Semantic structure, heading order, alt text that says something, focus
  visible, zoom 200%, dark or forced-colours checked where the brand
  ships them.

## Conversion without dark patterns

- One primary action per view, labelled with what happens next. Secondary
  actions visibly secondary. No disguised ads, no confirm-shaming, no
  pre-ticked consent, no countdown that resets, no price revealed only at
  the last step where the product knows it earlier.
- Forms on landing pages obey [forms-dashboards.md](forms-dashboards.md):
  labels, repairable errors, 16 px touch inputs (NMU-004), draft kept, success felt
  at the gesture.
- Analytics and consent respect the visitor and the law of the market;
  what is measured is stated in the delivery report, nothing is smuggled.

## Coherence, checked like code

- Voice, tokens and claims are checked at every delivery, not remembered.
  Known deviations live in the gap register with severity and chosen fix;
  a new deviation introduced by the lot fails the lot. Exceptions are
  justified on the spot, bounded, text by text, never silently extended.
- Baseline before touching: performance, accessibility, claim inventory,
  deviation count. Delivery proves it did not worsen them.

## Retest, landing

Phone in hand, installed or browser as the audience arrives: hero read in
one glance, primary action tapped first try, form submitted wrong and
repaired, reduced motion on, slow network, zoom 200%. Report measures and
what was not verified. The brand chose the direction; the page still has
to prove it.

## Two or three directions, five lines each

Before passes, each direction fits in five lines. They differ in
structure or signature, not in palette alone:

1. Product: what it is, for whom, in plain words.
2. Character: three words the brand would defend.
3. World: the references, materials and places it belongs to, from the brand's own sources.
4. Colour moments: where colour speaks, and where it stays silent.
5. Signature detail: the one detail a competitor cannot reuse without looking like a copy.

Recommend one. Ordered to create or redo, build it; without that order, or without any brand source, stop for the choice. Passes follow in order: structure, type, colour, motion, proof. If the page already passes its thresholds and carries its claims, say already good, propose at most three refinements, and do not redesign (NMU-034).
