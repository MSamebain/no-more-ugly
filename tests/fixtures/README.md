# Fictional fixtures, Markdown blocks only

Copy one block into a host project as `fixture.html`, serve it, point
`NMU_BASE_URL` at it, run [browser specification](../browser.md).
Compliant version first. Each variant changes one value just under its
card threshold. Fictional data only.

## Compliant

```html
<!doctype html><html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
body{background:#ffffff;color:#111111;font:16px system-ui}
@media (prefers-color-scheme:dark){body{background:#111111;color:#ffffff}}
button{min-width:48px;min-height:48px;transition:opacity 160ms ease-out}
input{font-size:16px;min-height:48px;background:transparent;color:inherit}
input::placeholder{color:inherit;opacity:1}
.icon{width:48px;height:48px}
.custom{width:48px;height:48px;display:grid;place-items:center}
.custom:focus-visible{outline:2px solid currentColor;outline-offset:2px}
</style></head><body>
<button>Save fictional task</button>
<label>Fictional name <input placeholder="Ada Example"></label>
<button class="icon" aria-label="Search fictional items">⌕</button>
<div class="custom" role="checkbox" aria-checked="false" tabindex="0" aria-label="Fictional option">✓</div>
</body></html>
```

## Variants, one defect each

- NMU-001: compliant block with `button{min-height:43px}`.
- NMU-003: compliant block with `button{color:#777777;background:#ffffff}` on white.
- NMU-003, opacity: compliant block plus `<p style="opacity:.3;color:#111111">Fictional muted text</p>`; the colour alone passes, the rendered opacity does not.
- NMU-003, placeholder: compliant block with `input::placeholder{color:#777777;opacity:1}` on white.
- NMU-004: compliant block with `input{font-size:15px}`.
- NMU-004, must still pass: compliant block plus `<input type="checkbox" aria-label="Fictional reminder" style="width:48px;height:48px">`; a checkbox takes no typed text, so its small computed font never fails NMU-004.
- NMU-007: compliant block with `transition:opacity 301ms ease-out`.
- NMU-023: compliant block with viewport meta without `viewport-fit=cover`.
- NMU-023, focus hidden: compliant block plus `<header style="position:fixed;top:0;left:0;right:0;height:240px;background-color:inherit">Fictional header</header>` as the first child of `body`; every control sits under the header when focused, and must fail NMU-023 on the pointer viewport.
- NMU-023, focus clear, must still pass: the same header with `body{padding-top:240px}`; nothing focused is hidden.
- NMU-037, outline removed: compliant block with `*:focus{outline:none}`.
- NMU-037, faint ring: compliant block with `*:focus-visible{outline:2px solid #dddddd}`.
- NMU-037, custom control: compliant block with `.custom:focus-visible{outline:none}`; the custom checkbox is reached by Tab and must fail NMU-037.
- NMU-037, date fields, must still pass: compliant block plus `<label>Fictional day <input type="date" value="2026-12-23"></label>` and `<label>Fictional slot <input type="datetime-local" value="2026-12-23T09:00"></label>` before the icon button; each field is one stop of the Tab walk.
- NMU-037, date field first, must still pass: the date field alone, as the first child of `body`.
- NMU-037, date field first, custom control: the same page with `.custom:focus-visible{outline:none}`; the walk must go past the date field and fail NMU-037 on the custom checkbox.
- NMU-037, keyboard trap: compliant block with `onkeydown="if(event.key==='Tab')event.preventDefault()"` on the text field; the walk must report itself incomplete.
- NMU-037, one control, must still pass: compliant block whose `body` holds only the first button; Tab leaves the page and the walk ends complete.
- NMU-042: pointer viewport, primary button `min-height:31px`.
- NMU-003, entry fade, must still pass: compliant block plus `<p style="animation:enter 300ms ease-out">Fictional entry</p>` and `@keyframes enter{from{opacity:0}to{opacity:1}}`; at rest the text passes, its first frame does not.
- NMU-003, late row: compliant block plus `<script>setTimeout(()=>document.body.insertAdjacentHTML('beforeend','<p class="late" style="color:#777777;background:#ffffff">Fictional late row</p>'),800)</script>`; missed by default, must fail NMU-003 with `NMU_READY=.late`.
- Ready selector absent: compliant block with `NMU_READY=.never`; every context must fail after 10 s, never pass unmeasured.
- Pointer only, must pass with `NMU_POINTER_ONLY=1`: compliant block with `button,.custom,.icon{min-width:36px;min-height:36px;width:36px;height:36px}` and a viewport meta without `viewport-fit=cover`; without the option it must fail NMU-001 and NMU-023.
- NMU-044: icon button empty, without `aria-label`.
- NMU-045: compliant block plus `<div style="animation:pulse 200ms ease-in-out infinite alternate">Fictional pulse</div>` and `@keyframes pulse{from{opacity:.8}to{opacity:1}}`; the cycle is under 300 ms (NMU-007), the autonomous motion is not.
- NMU-045, long but finite: compliant block plus `<div style="animation:pulse 7s linear 1">Fictional long pulse</div>` and the same keyframes; the wait stops at 5 s and NMU-045 must still fail.

Expected: specification passes compliant, fails each variant on its ID.
Results are published only after a real run, with date and versions;
otherwise write `not run`.
