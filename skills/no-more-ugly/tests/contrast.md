# Contrast test specification

Refuses: text under the NMU-003 ratio in light or dark, focus under the NMU-037 ratio, user accent
variants that become illegible silently.

Complete, copyable and executable with Node's native test runner
(`node --test`) or Vitest. Every helper is defined; adapt the token source
path, token names and the accent derivation to your project, keeping the
thresholds. Nothing in this repository executes.

```js
import { test } from 'node:test'
import assert from 'node:assert/strict'
import { readFileSync } from 'node:fs'

const TOKENS = 'src/styles/tokens.css' // adapt: your single token source
const css = readFileSync(TOKENS, 'utf8')

function token(theme, name) {
  // Reads --name: #rrggbb; inside :root (light) or [data-theme="dark"].
  const scope = theme === 'dark'
    ? css.match(/\[data-theme=["']dark["']\][^{]*\{([^}]*)\}/)?.[1]
    : css.match(/:root[^{]*\{([^}]*)\}/)?.[1]
  assert.ok(scope, `theme scope ${theme} not found in ${TOKENS}`)
  const m = scope.match(new RegExp(name.replace(/-/g, '\\-') + '\\s*:\\s*(#[0-9a-fA-F]{6})'))
  assert.ok(m, `token ${name} (${theme}) not found as #rrggbb`)
  return m[1]
}
function luminance(hex) {
  const c = hex.replace('#', '')
  const rgb = [0, 2, 4].map(i => parseInt(c.slice(i, i + 2), 16) / 255)
    .map(v => (v <= 0.03928 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4)))
  return 0.2126 * rgb[0] + 0.7152 * rgb[1] + 0.0722 * rgb[2]
}
function ratio(a, b) {
  const [hi, lo] = [luminance(a), luminance(b)].sort((x, y) => y - x)
  return (hi + 0.05) / (lo + 0.05)
}
function darkenUntil(hex, background, target) {
  // Reference derivation: step toward black until the ratio passes.
  // Replace with your product derivation; keep the assertion.
  let [r, g, b] = [1, 3, 5].map(i => parseInt(hex.slice(i, i + 2), 16))
  for (let step = 0; step < 40; step++) {
    const current = '#' + [r, g, b].map(v => v.toString(16).padStart(2, '0')).join('')
    if (ratio(current, background) >= target) return current
    r = Math.floor(r * 0.9); g = Math.floor(g * 0.9); b = Math.floor(b * 0.9)
  }
  return '#000000'
}

test('text tokens pass in both themes, measured separately', () => {
  for (const theme of ['light', 'dark']) {
    assert.ok(ratio(token(theme, '--ink'), token(theme, '--paper')) >= 4.5, theme)
    assert.ok(ratio(token(theme, '--accent-ink'), token(theme, '--paper')) >= 4.5, theme)
    assert.ok(ratio(token(theme, '--focus'), token(theme, '--paper')) >= 3, theme)
  }
})

test('derived user accent never ships illegible', () => {
  for (const hex of ['#ffffff', '#000000', '#ffff00', '#da66a3']) {
    const accentInk = darkenUntil(hex, '#ffffff', 4.5)
    const toastBackground = darkenUntil(hex, '#ffffff', 4.5)
    assert.ok(ratio(accentInk, '#ffffff') >= 4.5, hex)
    assert.ok(ratio('#ffffff', toastBackground) >= 4.5, hex)
  }
})
```

Report measured ratios in the delivery report, per theme, per accent
choice. An adjustment forced by contrast is announced in the interface,
never silent.
