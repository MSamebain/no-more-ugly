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
input{font-size:16px;min-height:48px}
.icon{width:48px;height:48px}
</style></head><body>
<button>Save fictional task</button>
<label>Fictional name <input value="Ada Example"></label>
<button class="icon" aria-label="Search fictional items">⌕</button>
</body></html>
```

## Variants, one defect each

- NMU-001: compliant block with `button{min-height:43px}`.
- NMU-003: compliant block with `button{color:#777777;background:#ffffff}` on white.
- NMU-004: compliant block with `input{font-size:15px}`.
- NMU-007: compliant block with `transition:opacity 301ms ease-out`.
- NMU-023: compliant block with viewport meta without `viewport-fit=cover`.
- NMU-037, outline removed: compliant block with `*:focus{outline:none}`.
- NMU-037, faint ring: compliant block with `*:focus-visible{outline:2px solid #dddddd}`.
- NMU-042: pointer viewport, primary button `min-height:31px`.
- NMU-044: icon button empty, without `aria-label`.

Expected: specification passes compliant, fails each variant on its ID.
Results are published only after a real run, with date and versions;
otherwise write `not run`.
