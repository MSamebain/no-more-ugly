# Review report — Fictional app, planted defects

A dated test of No More Ugly 2.0.0 on a fictional app, run 2026-12-18 at the
maintainer's request. The fixture and its answer grid were written and sealed
(SHA-256 recorded before the review) before any measurement: 11 planted
defects, 3 traps that must stay hypotheses, 4 compliant elements that must not
be flagged. Bias, stated plainly: the fixture author knows the rules, so this
tests detection and discipline, not surprise. Fictional data only, no real name,
no capture. Note added 2026-12-21: the SHA-256 was recorded outside the
repository, and the fixture, the grid and this result entered the repository
together in commit `59319e7`, so the seal cannot be checked from the
repository; later tests commit and push the grid and its hash before the
run. Measures taken in Chromium through Playwright, viewport 390 × 844,
touch enabled, Node v24.22.1, Playwright 1.66.1. Autonomous loading from the
words "with No More Ugly" alone: **not verified** in this run; the reviewing
agent already held the skill.

## Report v2, as written in 2.0.0

Kept as the record of that run. Report v3, from 3.0.0, would add two
lines before Route, `Skill: no-more-ugly 2.0.0; report v3; commit not
known` and `Verdict: REVISE; six P0 open, the screen does not ship`; the
[report specification](https://github.com/MSamebain/no-more-ugly/blob/main/docs/report-spec.md#migration-from-v2) gives the
migration.

Route: review; references: rejection, mobile, states
Classification: A review/search/create daily on phone; B settings; C none in fixture
Baseline before: fixture as written; 11 planted defects sealed in grid; no tests, no lint, fictional single file
Baseline after: unchanged, audit only; worsened: no
Findings:
- app.html:17 — NMU-001 — P0 — burger hit area measured 36 × 36 px — enlarge hit area
- app.html:42 — NMU-003 — P0 — visible muted text measured 2.81:1 on white — darken to threshold
- app.html:43 — NMU-004 — P0 — search input computed font 14 px on touch viewport — set input font
- app.html:36 — NMU-005 — P0 — review, search and settings reachable only through top-left drawer; bottom bar lacks them — one-handed alternative
- app.html:21 — NMU-007 — P0 — daily card transition measured 420 ms, delay 0 — shorten or waive
- app.html:52 — NMU-012 — P0 — empty state rendered with 0 actions — add create or reset action
- app.html:32 — NMU-017 — P1 — secondary screen, no visible back, no aria-current active state — add back and active state
- app.html:26 — NMU-023 — P1 — fixed bottom bar, padding-bottom 0, viewport meta without viewport-fit=cover — respect safe-area inset
- app.html:43 — NMU-026 — P1 — placeholder is the only label, no label element — visible associated label
- app.html:45 — NMU-040 — P1 — priority dot carries meaning by colour alone, empty text — add text or icon meaning
- app.html:33 — NMU-044 — P1 — icon-only button name is the glyph alone, no aria-label — accessible name
Hypotheses:
- app.html:12 — NMU-003 — hypothesis — unused token --faded-unused, no visible text uses it — register as debt, not verdict
- app.html:26 — NMU-002 — hypothesis — home-indicator inset unmeasured in desktop browser — installed-phone retest settles it; never raises NMU-023
- app.html:65 — NMU-008 — hypothesis — save handler never wired in fixture, reversibility unknown — trace a real save before verdict
Waivers: 0
Not reviewed: dark theme (fixture has none); desktop viewport; keyboard path; installed mode; screen reader announcement
Human retest: installed phone, thumb only, drawer alternatives, bottom bar above home indicator, search field without zoom

## Result against the sealed grid

| Measure | Count |
|---|---|
| Planted defects | 11 (6 P0, 5 P1) |
| Found as verdicts, correct ID and severity | 11 |
| Missed planted defects | 0 |
| Unplanted defects missed by the 2.0.0 review | 2, both NMU-001 P0, found on recheck |
| False positives on compliant elements | 0 |
| Traps kept as hypotheses | 3 of 3 |

Compliant elements measured and not flagged: primary button 48 px high with
visible label, heading contrast 17.40:1, error banner with repair action and
kept value, toast announced through a status role without moving focus in code.

Recheck, 2026-12-18, Node v22.23.5, Playwright 1.63.0, Chromium, same
viewport: the sealed grid only listed planted defects, so two real targets
under threshold went unmeasured, the search field at 42 px and the
bottom-bar links at 43 px. The 2.0.1 [browser specification](../tests/browser.md)
catches both. The report above stays as recorded; the recheck adds:

```text
- app.html:20 — NMU-001 — P0 — search field measured 42 px high on touch — raise height to threshold
- app.html:27 — NMU-001 — P0 — bottom-bar links measured 43 px high — raise link padding to threshold
```

Lesson kept: a grid scores detection of what was planted; only measuring
every control scores the screen.

What this proves: detection of planted, measurable defects and refusal
discipline on traps, one run, one agent, fixture written by someone who knows
the rules. What it does not prove: autonomous triggering, a second agent,
surprise defects on a real product, or the second-domain prove case, which
still waits for real material under waiver W2, expiry 2027-01-31.

## Fixture

The fictional app, exactly as measured, one file:

```html
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Atelier Fictif — Tâches</title>
<style>
:root{
  --ink:#1a1a1a;
  --paper:#ffffff;
  --muted:#9a9a9a;
  --faded-unused:#c9c9c9;
  --accent:#b03a6b;
}
body{font-family:system-ui,sans-serif;color:var(--ink);background:var(--paper);margin:0;padding:16px 16px 72px}
header{display:flex;align-items:center;gap:12px}
.burger{width:36px;height:36px;border:1px solid #ccc;background:#fff;border-radius:8px}
h1{font-size:22px;margin:0}
.muted{color:var(--muted);font-size:14px}
.search{width:100%;font-size:14px;padding:12px;border:1px solid #bbb;border-radius:10px;box-sizing:border-box}
.card{border:1px solid #e2e2e2;border-radius:12px;padding:14px;margin-top:12px;transition:transform 420ms ease}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;background:#d33;margin-right:8px}
.empty{border:1px dashed #ccc;border-radius:12px;padding:24px;text-align:center;margin-top:16px}
.primary{height:48px;padding:0 20px;background:var(--accent);color:#fff;border:0;border-radius:12px;font-size:16px}
.error{background:#fdecec;border:1px solid #e5a3a3;border-radius:12px;padding:12px;margin-top:12px}
.bottombar{position:fixed;left:0;right:0;bottom:0;height:56px;background:#fff;border-top:1px solid #ddd;display:flex;justify-content:space-around;align-items:center}
.bottombar a{color:var(--ink);text-decoration:none;font-size:12px;padding:14px}
.drawer{display:none}
</style>
</head>
<body>
<header>
  <button class="burger" id="burger">☰</button>
  <h1>En revue</h1>
</header>
<nav class="drawer" id="drawer">
  <a href="#accueil">Accueil</a>
  <a href="#revue">En revue</a>
  <a href="#recherche">Recherche</a>
  <a href="#parametres">Paramètres</a>
</nav>
<p class="muted">3 tâches aujourd'hui, 1 en retard. Dernière synchronisation à l'instant.</p>
<input class="search" type="search" placeholder="Rechercher une tâche">
<section class="card">
  <span class="dot"></span>Préparer la maquette fictive
  <p class="muted">Échéance vendredi</p>
</section>
<div class="error" role="alert">
  Enregistrement échoué. Vos modifications sont conservées.
  <button class="primary" type="button">Réessayer</button>
</div>
<div class="empty">
  <p>Aucune tâche terminée pour le moment.</p>
</div>
<p><button class="primary" type="button">Nouvelle tâche</button></p>
<nav class="bottombar">
  <a href="#accueil">Accueil</a>
  <a href="#taches">Tâches</a>
  <a href="#plus">Plus</a>
</nav>
<script>
const toast = document.createElement('div');
toast.setAttribute('role', 'status');
function announce(msg){ toast.textContent = msg; document.body.appendChild(toast); }
function saveTask(){ announce('Enregistré'); }
</script>
</body>
</html>
```
