# Rejection criteria

Canonical rule cards. Threshold values live here only; other files cite the ID. Each card links a page for human readers in docs/rules, with its source checked, reason, fictional cases and history; the skill does not load those pages, and where one differs from its card, the card holds. Below a blocker threshold, remake, never decorate. A verdict needs rule, applicability evidence on this surface, and one correction; otherwise write a hypothesis. A suspicion never raises severity.

## Card index

One line per card: ID, title, severity. Threshold values live only in the cards below.

- NMU-001 — Touch target — P0
- NMU-002 — Home-indicator zone — P0
- NMU-003 — Text contrast — P0
- NMU-004 — Touch input font — P0
- NMU-005 — Mobile side menu — P0
- NMU-006 — Keyboard animation — P0
- NMU-007 — Daily-gesture duration — P0
- NMU-008 — Gesture feedback — P0
- NMU-009 — Toast focus — P0
- NMU-010 — Loading indicator — P0
- NMU-011 — Loading completion — P0
- NMU-012 — Empty state — P0
- NMU-013 — Error state — P0
- NMU-014 — Lost gesture — P0
- NMU-015 — Delivery report — P0
- NMU-016 — Counted taps — P1
- NMU-017 — Title back active state — P1
- NMU-018 — Accent surfaces — P1
- NMU-019 — Popover origin motion — P1
- NMU-020 — Blocking secondary loading — P1
- NMU-021 — Bottom-bar legibility — P1
- NMU-022 — Touch hover/drag — P1
- NMU-023 — Safe areas — P1
- NMU-024 — Illustration standard — P1
- NMU-025 — Desktop journey — P1
- NMU-026 — Forms — P1
- NMU-027 — Tables and dashboards — P1
- NMU-028 — Landing and brand claims — P1
- NMU-029 — Installed web app — P1
- NMU-030 — Same-state proof — P1
- NMU-031 — Triple proof — P1
- NMU-032 — Waiver expiry — P1
- NMU-033 — Intent gate — P1
- NMU-034 — Already-good screen — P1
- NMU-035 — Not reviewed — P1
- NMU-036 — Token role — P1
- NMU-037 — Focus indicator — P0
- NMU-038 — Submission and role guard — P0
- NMU-039 — Reduced motion — P1
- NMU-040 — Colour alone — P1
- NMU-041 — Preview budgets — P1
- NMU-042 — Pointer target — P1
- NMU-043 — Fictional data — P1
- NMU-044 — Icon-only name — P1
- NMU-045 — Autonomous motion — P1

## Operating rules

- **Severities.** P0 blocker: the screen is remade, not embellished, not shipped. P1 major: fixed in the same lot as the work that touched it. P2 minor: fixed when the surface is touched, otherwise registered with its chosen fix. P3 polish: only after blockers and majors are clean; rebounds, halos, micro-strokes play once, never loop on a work screen, and reduced motion removes them.
- **Triple proof.** Missing a leg, write a hypothesis with what would settle it. Hypotheses never block delivery; verdicts do. A finding takes the severity of the rule it proves; a rule only suspected on the same element is a separate hypothesis line.
- **Applicability is what the user meets.** A value that fails its threshold but is not rendered on the reviewed surface, a token no visible text uses, a style for a state that cannot be reached, is a hypothesis or registered debt, never a verdict.
- **Methods.** A number measured another way than the card's method is reported with its method. Lab numbers are labelled lab; field numbers name their percentile.
- **Verdict words.** PASS, REVISE, ESCALATE to the human, each with evidence and the smallest useful correction. A REVISE carrying a P0 is a refusal: the screen does not ship.
- **IDs are stable.** A retired rule keeps its ID and is marked retired.

### NMU-001 — Touch target

- **Threshold:** At least 44 px hit area on touch.
- **Severity:** P0
- **Source:** WCAG 2.5.5 AAA; Apple HIG
- **Method:** Browser bounding box incl. padding.
- **Applies when:** Rendered touch control under threshold.
- **Does not apply when:** Pointer-only surface; use NMU-042.
- **Verdict example:** `src/Nav.vue:42 — NMU-001 — P0 — 38 px target — enlarge hit area.`
- **Hypothesis example:** `src/Nav.vue:42 — NMU-001 — hypothesis — target size not measured.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [targets](../tests/targets.md), [browser](../tests/browser.md)
- **Page:** [docs/rules/NMU-001.md](../docs/rules/NMU-001.md)

### NMU-002 — Home-indicator zone

- **Threshold:** No navigation target inside home-indicator gesture zone.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Installed inset, label position, human tap.
- **Applies when:** Rendered label/hit area intersects inset.
- **Does not apply when:** No bottom navigation; inset clear.
- **Verdict example:** `Bar.vue:18 — NMU-002 — P0 — label 6px edge, inset 0 — add inset.`
- **Hypothesis example:** `Bar.vue:18 — NMU-002 — hypothesis — inset unmeasured.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-002.md](../docs/rules/NMU-002.md)

### NMU-003 — Text contrast

- **Threshold:** At least 4.5:1, light and dark, including large text.
- **Severity:** P0
- **Source:** WCAG 1.4.3 AA; stricter large text
- **Method:** Computed colours and effective opacity composited on effective background; placeholder text included.
- **Applies when:** Visible text, placeholder included, under threshold either theme.
- **Does not apply when:** Unused token/unreachable state: debt.
- **Verdict example:** `Card.vue:9 — NMU-003 — P0 — visible 3.2:1 — darken.`
- **Hypothesis example:** `tokens.css:4 — NMU-003 — hypothesis — unused token 3.2:1.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [contrast](../tests/contrast.md), [browser](../tests/browser.md)
- **Page:** [docs/rules/NMU-003.md](../docs/rules/NMU-003.md)

### NMU-004 — Touch input font

- **Threshold:** At least 16 px computed font on touch iOS inputs.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Computed font-size, touch viewport.
- **Applies when:** Rendered editable input under threshold.
- **Does not apply when:** Read-only/pointer-only.
- **Verdict example:** `src/Form.vue:31 — NMU-004 — P0 — input 14 px — set 16 px.`
- **Hypothesis example:** `src/Form.vue:31 — NMU-004 — hypothesis — computed size not measured.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [targets](../tests/targets.md), [browser](../tests/browser.md)
- **Page:** [docs/rules/NMU-004.md](../docs/rules/NMU-004.md)

### NMU-005 — Mobile side menu

- **Threshold:** No side menu without one-handed alternative.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Count taps one-handed from landing screen.
- **Applies when:** Daily navigation only via menu.
- **Does not apply when:** Class C explicit summary.
- **Verdict example:** `src/App.vue:12 — NMU-005 — P0 — daily screens behind top-left menu — bottom bar and More.`
- **Hypothesis example:** `src/App.vue:12 — NMU-005 — hypothesis — usage frequency unknown.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-005.md](../docs/rules/NMU-005.md)

### NMU-006 — Keyboard animation

- **Threshold:** No animation on keyboard action.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Trigger by keyboard; inspect computed transition.
- **Applies when:** Keyboard-triggered change animates.
- **Does not apply when:** Pointer-only decorative change; reduced-motion state with animation removed.
- **Verdict example:** `src/Menu.vue:8 — NMU-006 — P0 — keyboard open animates 160 ms — instant.`
- **Hypothesis example:** `src/Menu.vue:8 — NMU-006 — hypothesis — trigger path not tested.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [motion](../tests/motion.md)
- **Page:** [docs/rules/NMU-006.md](../docs/rules/NMU-006.md)

### NMU-007 — Daily-gesture duration

- **Threshold:** At most 300 ms without waiver.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Computed duration plus delay in browser.
- **Applies when:** Frequent gesture exceeds threshold.
- **Does not apply when:** Rare satisfaction moment with bounded waiver.
- **Verdict example:** `src/Toast.vue:7 — NMU-007 — P0 — daily feedback 420 ms, no waiver — shorten or waive.`
- **Hypothesis example:** `src/Toast.vue:7 — NMU-007 — hypothesis — frequency unknown.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [motion](../tests/motion.md), [browser](../tests/browser.md)
- **Page:** [docs/rules/NMU-007.md](../docs/rules/NMU-007.md)

### NMU-008 — Gesture feedback

- **Threshold:** At gesture; immediate success only reversible+undo, else pending→confirmed.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Trace gesture, feedback, network, confirmation, failure.
- **Applies when:** Late feedback or premature success.
- **Does not apply when:** Background sync, honest status.
- **Verdict example:** `Task.vue:44 — NMU-008 — P0 — premature success — pending first.`
- **Hypothesis example:** `src/Task.vue:44 — NMU-008 — hypothesis — reversibility not established.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-008.md](../docs/rules/NMU-008.md)

### NMU-009 — Toast focus

- **Threshold:** Toast never steals focus.
- **Severity:** P0
- **Source:** WCAG 4.1.3 AA; NMU, assumed
- **Method:** Record active element before and after toast.
- **Applies when:** Focus moves to toast or next action interrupted.
- **Does not apply when:** Modal decision intentionally requested by user.
- **Verdict example:** `src/Toast.vue:15 — NMU-009 — P0 — focus moves to toast — announce without focus.`
- **Hypothesis example:** `src/Toast.vue:15 — NMU-009 — hypothesis — focus path not run.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-009.md](../docs/rules/NMU-009.md)

### NMU-010 — Loading indicator

- **Threshold:** Visible indicator with non-zero minimum segment.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Render at start; measure arc or line and contrast.
- **Applies when:** Loading shown with invisible or zero-length indicator.
- **Does not apply when:** Instant operation with no loading state claimed.
- **Verdict example:** `src/Load.vue:6 — NMU-010 — P0 — 0% arc invisible — minimum segment.`
- **Hypothesis example:** `src/Load.vue:6 — NMU-010 — hypothesis — start state not rendered.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-010.md](../docs/rules/NMU-010.md)

### NMU-011 — Loading completion

- **Threshold:** No fake 100%; no frozen indicator.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Block, complete and fail loading; observe values.
- **Applies when:** 100% before end, frozen state, or failure without error.
- **Does not apply when:** Real completion, then the indicator leaves, with or without a final 100% beat.
- **Verdict example:** `src/Load.vue:20 — NMU-011 — P0 — 100% before data ends — cap ramp.`
- **Hypothesis example:** `src/Load.vue:20 — NMU-011 — hypothesis — failure path not run.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-011.md](../docs/rules/NMU-011.md)

### NMU-012 — Empty state

- **Threshold:** Clear action offered.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Render empty and filtered-empty states.
- **Applies when:** Empty screen, no next action.
- **Does not apply when:** Filtered empty with reset.
- **Verdict example:** `src/List.vue:50 — NMU-012 — P0 — empty list, no action — add create or reset.`
- **Hypothesis example:** `src/List.vue:50 — NMU-012 — hypothesis — empty state not rendered.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-012.md](../docs/rules/NMU-012.md)

### NMU-013 — Error state

- **Threshold:** Repair path, kept data, next step.
- **Severity:** P0
- **Source:** WCAG 3.3.1 A; WCAG 3.3.3 AA; NMU, assumed
- **Method:** Trigger error; inspect message and recovery.
- **Applies when:** Visible error, no repair.
- **Does not apply when:** No error surface: Not reviewed.
- **Verdict example:** `src/Form.vue:60 — NMU-013 — P0 — error only says failed — name repair.`
- **Hypothesis example:** `src/Form.vue:60 — NMU-013 — hypothesis — error not triggered.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-013.md](../docs/rules/NMU-013.md)

### NMU-014 — Lost gesture

- **Threshold:** Unsaved modification is announced with retry.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Force save failure; observe state and retry.
- **Applies when:** Gesture silently lost or shown saved.
- **Does not apply when:** No mutation in scope.
- **Verdict example:** `src/Edit.vue:33 — NMU-014 — P0 — save fails silently — announce and retry.`
- **Hypothesis example:** `src/Edit.vue:33 — NMU-014 — hypothesis — failure not forced.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-014.md](../docs/rules/NMU-014.md)

### NMU-015 — Delivery report

- **Threshold:** Measured report required before delivery claim.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Check report fields, numbers, limits, retest.
- **Applies when:** Delivery claimed without numbers or limits.
- **Does not apply when:** Audit-only answer with findings and Not reviewed.
- **Verdict example:** `report:1 — NMU-015 — P0 — delivery claimed, no measures — add v2 report.`
- **Hypothesis example:** `report:1 — NMU-015 — hypothesis — report not supplied.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-015.md](../docs/rules/NMU-015.md)

### NMU-016 — Counted taps

- **Threshold:** Mobile navigation work reports taps before and after.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Count one-handed from landing screen.
- **Applies when:** Mobile navigation changed without tap counts.
- **Does not apply when:** No navigation change.
- **Verdict example:** `src/Nav.vue:1 — NMU-016 — P1 — taps not counted — count before and after.`
- **Hypothesis example:** `src/Nav.vue:1 — NMU-016 — hypothesis — landing screen unknown.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-016.md](../docs/rules/NMU-016.md)

### NMU-017 — Title back active state

- **Threshold:** Title, visible back and active state present.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Inspect secondary mobile screens.
- **Applies when:** Title absent, browser-only back, hidden active state.
- **Does not apply when:** Root screen with no back need.
- **Verdict example:** `src/Page.vue:4 — NMU-017 — P1 — no visible back — add back and title.`
- **Hypothesis example:** `src/Page.vue:4 — NMU-017 — hypothesis — secondary screen not rendered.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-017.md](../docs/rules/NMU-017.md)

### NMU-018 — Accent surfaces

- **Threshold:** Accent in small touches; semantic colours preserved.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Inspect surfaces and semantic states in both themes.
- **Applies when:** Accent floods surfaces or overwrites alert meaning.
- **Does not apply when:** Brand surface under written design context.
- **Verdict example:** `src/Home.vue:9 — NMU-018 — P1 — accent surface hides alert colour — restore semantics.`
- **Hypothesis example:** `src/Home.vue:9 — NMU-018 — hypothesis — brand context not read.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-018.md](../docs/rules/NMU-018.md)

### NMU-019 — Popover origin motion

- **Threshold:** Popover born from trigger; close fast; transition interruptible.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Open, close, interrupt; computed durations.
- **Applies when:** No origin, slow close, non-interruptible motion.
- **Does not apply when:** Keyboard opening, instant by NMU-006.
- **Verdict example:** `src/Menu.vue:20 — NMU-019 — P1 — menu scales from centre — origin at trigger.`
- **Hypothesis example:** `src/Menu.vue:20 — NMU-019 — hypothesis — interruption not tested.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [motion](../tests/motion.md)
- **Page:** [docs/rules/NMU-019.md](../docs/rules/NMU-019.md)

### NMU-020 — Blocking secondary loading

- **Threshold:** Useful screen first; comments on demand.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Startup requests; useful-screen time.
- **Applies when:** Secondary data blocks/reloads.
- **Does not apply when:** Required first decision data.
- **Verdict example:** `src/Home.vue:2 — NMU-020 — P1 — comments load at startup — load on open.`
- **Hypothesis example:** `src/Home.vue:2 — NMU-020 — hypothesis — request trace absent.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-020.md](../docs/rules/NMU-020.md)

### NMU-021 — Bottom-bar legibility

- **Threshold:** Labels at least 11 px; counters legible; no compressed desktop density.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Computed sizes and rendered mobile bar.
- **Applies when:** Label or counter under threshold or illegible.
- **Does not apply when:** No bottom bar.
- **Verdict example:** `src/Bar.vue:22 — NMU-021 — P1 — label 10 px — set 11 px.`
- **Hypothesis example:** `src/Bar.vue:22 — NMU-021 — hypothesis — computed size absent.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-021.md](../docs/rules/NMU-021.md)

### NMU-022 — Touch hover/drag

- **Threshold:** No hover-only/HTML5 drag touch.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Touch path test; inspect draggable behaviour.
- **Applies when:** Action unreachable/drag steals tap.
- **Does not apply when:** Pointer surface; use NMU-025.
- **Verdict example:** `src/Row.vue:11 — NMU-022 — P1 — draggable row steals tap — disable on touch.`
- **Hypothesis example:** `src/Row.vue:11 — NMU-022 — hypothesis — touch path not run.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-022.md](../docs/rules/NMU-022.md)

### NMU-023 — Safe areas

- **Threshold:** Fixed bars respect safe-area insets; content not hidden.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Installed app insets, viewport-fit, content clearance.
- **Applies when:** Fixed bar overlaps content or ignores inset.
- **Does not apply when:** No fixed bar.
- **Verdict example:** `src/Bar.vue:5 — NMU-023 — P1 — content hidden behind bar — add clearance.`
- **Hypothesis example:** `src/Bar.vue:5 — NMU-023 — hypothesis — installed state not tested.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [browser](../tests/browser.md) for `viewport-fit=cover`; installed-phone retest for insets
- **Page:** [docs/rules/NMU-023.md](../docs/rules/NMU-023.md)

### NMU-024 — Illustration standard

- **Threshold:** Human refusal or written asset standard decides.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Read design context; record human refusal.
- **Applies when:** Refused figure shipped or written standard missed.
- **Does not apply when:** No standard and no refusal: hypothesis only.
- **Verdict example:** `src/Empty.vue:8 — NMU-024 — P1 — refused figure shipped — remove or remake.`
- **Hypothesis example:** `src/Empty.vue:8 — NMU-024 — hypothesis — no written standard read.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-024.md](../docs/rules/NMU-024.md)

### NMU-025 — Desktop journey

- **Threshold:** Keyboard journey, focus return, drag alternative, counted selection.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Keyboard-only journey and destructive selection count.
- **Applies when:** Hover-only, impossible keyboard path, lost focus, uncounted selection.
- **Does not apply when:** Touch-only class A screen.
- **Verdict example:** `src/Table.vue:40 — NMU-025 — P1 — bulk delete selection uncounted — state count.`
- **Hypothesis example:** `src/Table.vue:40 — NMU-025 — hypothesis — keyboard journey not run.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-025.md](../docs/rules/NMU-025.md)

### NMU-026 — Forms

- **Threshold:** Visible labels; repairable errors; values kept; ambiguity shown.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Submit invalid, correct, inspect preserved values.
- **Applies when:** Placeholder label, colour-only error, lost value, silent ambiguity.
- **Does not apply when:** No form in scope.
- **Verdict example:** `src/Form.vue:18 — NMU-026 — P1 — placeholder is label — add associated label.`
- **Hypothesis example:** `src/Form.vue:18 — NMU-026 — hypothesis — invalid submit not run.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-026.md](../docs/rules/NMU-026.md)

### NMU-027 — Tables and dashboards

- **Threshold:** Totals stated; numbers aligned; period and source shown.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Inspect truncation, totals, alignment, figure metadata.
- **Applies when:** Silent truncation or figure without period/source.
- **Does not apply when:** No table or figure.
- **Verdict example:** `src/Dash.vue:27 — NMU-027 — P1 — figure lacks period — state period and source.`
- **Hypothesis example:** `src/Dash.vue:27 — NMU-027 — hypothesis — data source unknown.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-027.md](../docs/rules/NMU-027.md)

### NMU-028 — Landing and brand claims

- **Threshold:** No superlative, figure or claim without proof.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Trace every claim to current product proof.
- **Applies when:** Unproven claim, invisible primary action, dark pattern.
- **Does not apply when:** Internal product screen without public claim.
- **Verdict example:** `src/Hero.vue:6 — NMU-028 — P1 — unproven figure — prove or remove.`
- **Hypothesis example:** `src/Hero.vue:6 — NMU-028 — hypothesis — proof source not supplied.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-028.md](../docs/rules/NMU-028.md)

### NMU-029 — Installed web app

- **Threshold:** Manifest, maskable icon, token theme, stated update path.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Inspect manifest, icons, theme, update behaviour.
- **Applies when:** Installed claim with missing manifest/icon/update path.
- **Does not apply when:** Browser-only product, stated plainly.
- **Verdict example:** `manifest:1 — NMU-029 — P1 — no maskable icon — add icon set.`
- **Hypothesis example:** `manifest:1 — NMU-029 — hypothesis — manifest not supplied.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-029.md](../docs/rules/NMU-029.md)

### NMU-030 — Same-state proof

- **Threshold:** Before and after share data, filters, selection, viewport, theme.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Compare capture state and counted density.
- **Applies when:** Proof changes more than correction variable.
- **Does not apply when:** No before-and-after claim.
- **Verdict example:** `report:8 — NMU-030 — P1 — captures use different data — recapture same state.`
- **Hypothesis example:** `report:8 — NMU-030 — hypothesis — capture state unstated.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-030.md](../docs/rules/NMU-030.md)

### NMU-031 — Triple proof

- **Threshold:** Verdict needs rule, applicability evidence, one correction.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Check each finding three legs.
- **Applies when:** Verdict missing applicability or correction.
- **Does not apply when:** Labelled hypothesis with settling evidence.
- **Verdict example:** `report:9 — NMU-031 — P1 — verdict without applicability — downgrade hypothesis.`
- **Hypothesis example:** `report:9 — NMU-031 — hypothesis — evidence may exist elsewhere.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-031.md](../docs/rules/NMU-031.md)

### NMU-032 — Waiver expiry

- **Threshold:** Waiver has reason, scope, cap, test, owner, expiry.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Read waiver; check expiry and masked finding.
- **Applies when:** Expired, useless or incomplete waiver.
- **Does not apply when:** No waiver claimed.
- **Verdict example:** `register:4 — NMU-032 — P1 — waiver expired — renew or apply rule.`
- **Hypothesis example:** `register:4 — NMU-032 — hypothesis — expiry not supplied.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-032.md](../docs/rules/NMU-032.md)

### NMU-033 — Intent gate

- **Threshold:** Open direction gets intent gate and validation stop.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Check job, archetype, five-line direction, proof plan.
- **Applies when:** Open direction built without gate or stop.
- **Does not apply when:** Validated direction already recorded.
- **Verdict example:** `report:3 — NMU-033 — P1 — open direction, no gate — stop and propose.`
- **Hypothesis example:** `report:3 — NMU-033 — hypothesis — validation record absent.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-033.md](../docs/rules/NMU-033.md)

### NMU-034 — Already-good screen

- **Threshold:** Passing screen is not redesigned; at most three refinements.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Compare thresholds before redesign proposal.
- **Applies when:** Passing screen redesigned to justify run.
- **Does not apply when:** Blocker or major proven.
- **Verdict example:** `report:5 — NMU-034 — P1 — passing screen redesigned — say already good.`
- **Hypothesis example:** `report:5 — NMU-034 — hypothesis — baseline not measured.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-034.md](../docs/rules/NMU-034.md)

### NMU-035 — Not reviewed

- **Threshold:** Unreviewed domain is written, never implied.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Compare scope with report domains.
- **Applies when:** Domain silently omitted.
- **Does not apply when:** Domain reviewed with evidence.
- **Verdict example:** `report:12 — NMU-035 — P1 — phone domain silent — write Not reviewed.`
- **Hypothesis example:** `report:12 — NMU-035 — hypothesis — scope unstated.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-035.md](../docs/rules/NMU-035.md)

### NMU-036 — Token role

- **Threshold:** Token has role; context deviation registered.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Read design context and token usage.
- **Applies when:** Roleless token or unregistered deviation.
- **Does not apply when:** One-off value counted as debt with fix.
- **Verdict example:** `tokens.css:12 — NMU-036 — P1 — token has no role — name role or remove.`
- **Hypothesis example:** `tokens.css:12 — NMU-036 — hypothesis — context not read.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-036.md](../docs/rules/NMU-036.md)

### NMU-037 — Focus indicator

- **Threshold:** At least 3:1 against surroundings and visible.
- **Severity:** P0
- **Source:** WCAG 1.4.11 AA; WCAG 2.4.7 AA
- **Method:** Real Tab sequence; indicator, opacity, surroundings computed.
- **Applies when:** Rendered focus indicator invisible or under threshold.
- **Does not apply when:** No keyboard-focusable control in scope.
- **Verdict example:** `src/Button.vue:14 — NMU-037 — P0 — focus ring 1.8:1 — strengthen ring.`
- **Hypothesis example:** `src/Button.vue:14 — NMU-037 — hypothesis — focus state not rendered.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [contrast](../tests/contrast.md), [browser](../tests/browser.md)
- **Page:** [docs/rules/NMU-037.md](../docs/rules/NMU-037.md)

### NMU-038 — Submission and role guard

- **Threshold:** Double submission guarded; role enforced beyond hiding UI.
- **Severity:** P0
- **Source:** NMU, assumed
- **Method:** Submit twice; call action without role.
- **Applies when:** Duplicate created or hidden button is only guard.
- **Does not apply when:** Read-only action with no mutation.
- **Verdict example:** `src/Form.vue:70 — NMU-038 — P0 — double submit duplicates — guard submission.`
- **Hypothesis example:** `src/Form.vue:70 — NMU-038 — hypothesis — second submit not run.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-038.md](../docs/rules/NMU-038.md)

### NMU-039 — Reduced motion

- **Threshold:** Reduced motion crushes durations and stops autonomous motion.
- **Severity:** P1
- **Source:** WCAG 2.3.3 AAA; NMU, assumed
- **Method:** Emulate reduced motion; computed durations.
- **Applies when:** Rotation, ramp, parallax or duration remains.
- **Does not apply when:** No motion in scope.
- **Verdict example:** `src/Hero.vue:9 — NMU-039 — P1 — parallax runs reduced-motion — stop it.`
- **Hypothesis example:** `src/Hero.vue:9 — NMU-039 — hypothesis — preference not emulated.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [motion](../tests/motion.md)
- **Page:** [docs/rules/NMU-039.md](../docs/rules/NMU-039.md)

### NMU-040 — Colour alone

- **Threshold:** State, priority, error, progress not colour alone.
- **Severity:** P1
- **Source:** WCAG 1.4.1 A
- **Method:** Remove colour mentally; inspect text, icon, shape.
- **Applies when:** Meaning disappears without colour.
- **Does not apply when:** Colour repeats text or icon meaning.
- **Verdict example:** `src/Status.vue:7 — NMU-040 — P1 — error is red only — add text.`
- **Hypothesis example:** `src/Status.vue:7 — NMU-040 — hypothesis — non-colour cue not inspected.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-040.md](../docs/rules/NMU-040.md)

### NMU-041 — Preview budgets

- **Threshold:** Lighthouse performance ≥80, accessibility ≥90, CLS <0.1, LCP ≤2.5s.
- **Severity:** P1
- **Source:** NMU, assumed; Core Web Vitals
- **Method:** Lab: median three deployed-preview runs; field: percentile and period named.
- **Applies when:** Preview misses budget.
- **Does not apply when:** No preview: not verified.
- **Verdict example:** `preview:1 — NMU-041 — P1 — accessibility 84 median — fix then rerun.`
- **Hypothesis example:** `preview:1 — NMU-041 — hypothesis — preview not measured.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-041.md](../docs/rules/NMU-041.md)

### NMU-042 — Pointer target

- **Threshold:** Primary ≥32px; dense secondary ≥24px.
- **Severity:** P1
- **Source:** NMU, assumed; at least WCAG 2.5.8 AA
- **Method:** Bounding box, pointer viewport.
- **Applies when:** Pointer control under class threshold.
- **Does not apply when:** Touch surface; use NMU-001.
- **Verdict example:** `src/Toolbar.vue:16 — NMU-042 — P1 — primary target 28 px — enlarge.`
- **Hypothesis example:** `src/Toolbar.vue:16 — NMU-042 — hypothesis — control class unknown.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [targets](../tests/targets.md), [browser](../tests/browser.md)
- **Page:** [docs/rules/NMU-042.md](../docs/rules/NMU-042.md)

### NMU-043 — Fictional data

- **Threshold:** No real names in examples/tests.
- **Severity:** P1
- **Source:** NMU, assumed
- **Method:** Search fixtures/seeds/screenshots/placeholders.
- **Applies when:** Real name in example data.
- **Does not apply when:** Production data, not example.
- **Verdict example:** `tests/fixture.md:3 — NMU-043 — P1 — real name in fixture — fictionalise.`
- **Hypothesis example:** `tests/fixture.md:3 — NMU-043 — hypothesis — name origin unknown.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** manual retest
- **Page:** [docs/rules/NMU-043.md](../docs/rules/NMU-043.md)

### NMU-044 — Icon-only name

- **Threshold:** Icon-only control has accessible name.
- **Severity:** P1
- **Source:** WCAG 4.1.2 A
- **Method:** Accessibility tree or computed accessible name.
- **Applies when:** Rendered icon-only control name empty.
- **Does not apply when:** Visible text names the control.
- **Verdict example:** `src/Search.vue:5 — NMU-044 — P1 — icon button name empty — add label.`
- **Hypothesis example:** `src/Search.vue:5 — NMU-044 — hypothesis — accessibility tree not read.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [browser](../tests/browser.md); screen reader retest
- **Page:** [docs/rules/NMU-044.md](../docs/rules/NMU-044.md)

### NMU-045 — Autonomous motion

- **Threshold:** Moving content over 5 s has pause, stop or hide.
- **Severity:** P1
- **Source:** WCAG 2.2.2 A
- **Method:** Observe duration and controls.
- **Applies when:** Auto-moving content exceeds limit without control.
- **Does not apply when:** Motion stops within limit or user started it.
- **Verdict example:** `src/Carousel.vue:12 — NMU-045 — P1 — auto-scroll 12 s, no pause — add pause.`
- **Hypothesis example:** `src/Carousel.vue:12 — NMU-045 — hypothesis — duration not observed.`
- **Waiver template:** `reason|scope|cap|test|owner|expiry`
- **Test:** [motion](../tests/motion.md), [browser](../tests/browser.md)
- **Page:** [docs/rules/NMU-045.md](../docs/rules/NMU-045.md)

## Living gap register

Known gaps live in one register in the product documentation. Each entry states location, trigger, severity, chosen fix and state. Fix gaps in one block, except a critical gap harming users now. Exceptions are waivers: reason, exact scope, cap, test, owner, expiry or review trigger, never silently extended. Fixed gaps move to history with the commit. Baseline honesty: gaps before, gaps after, new gaps named as failures of the lot. Worked example: [examples/gap-register.md](../examples/gap-register.md).

## Same-state proof

Before and after share data, filters, selection, account state, viewport and theme. Change one variable, the correction. Count useful density: complete items visible, taps to main action, fields above the fold, readable rows. A capture with different data is refused as evidence (NMU-030).

## Waivers

A waiver is a documented temporary decision not to apply a rule. Expired waiver equals failure. Useless waiver equals failure. Waivers are counted in every report and a delivery that adds one says so in its headline. A waived P0 stays P0, its expiry next to it. Renewal needs a new reason. Example: a validation toast may exceed the NMU-007 cap because it is the satisfaction moment the user asked to feel, capped at 600 ms total, once, errors sober, reduced motion respected; the cap lives in the test, so a drift fails loudly. See NMU-032.
