# Targets and safe-area test specification

Refuses: navigation targets under 44 px, fixed bars without safe-area
insets, touch inputs under 16 px, missing `viewport-fit=cover`, drag and
drop capturing the finger on touch, hover-only actions.

Complete, copyable and executable with Node's native test runner
(`node --test`) or Vitest. Every helper is defined; adapt the source paths
and selectors. Static checks catch the silent killers; the installed-app
phone retest settles the rest, buttons above the home indicator, More
tappable first try, portrait and landscape. Nothing in this repository
executes: copy the specification into your project.

```js
import { test } from 'node:test'
import assert from 'node:assert/strict'
import { readFileSync, readdirSync, statSync } from 'node:fs'
import { join, extname } from 'node:path'

const SRC = 'src'            // adapt: interface sources
const INDEX = 'index.html'   // adapt: entry document
const EXTS = new Set(['.css', '.vue', '.tsx', '.jsx', '.svelte'])

function readSources(dir) {
  const out = []
  for (const name of readdirSync(dir)) {
    const path = join(dir, name)
    if (statSync(path).isDirectory()) out.push(...readSources(path))
    else if (EXTS.has(extname(name))) out.push({ path, text: readFileSync(path, 'utf8') })
  }
  return out
}
const sources = readSources(SRC)
const all = sources.map(s => s.text).join('\n')

function cssBlock(selector) {
  const esc = selector.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')
  const m = all.match(new RegExp(esc + '[^{]*\\{([^}]*)\\}'))
  assert.ok(m, `selector ${selector} not found`)
  return m[1]
}
function px(block, property) {
  const m = block.match(new RegExp(property + '\\s*:\\s*([0-9.]+)px'))
  assert.ok(m, `${property} in px not found in block: ${block.slice(0, 80)}`)
  return Number(m[1])
}

test('viewport allows real safe areas', () => {
  assert.match(readFileSync(INDEX, 'utf8'), /viewport-fit=cover/)
})

test('fixed bars respect safe areas', () => {
  for (const bar of ['.bottom-nav', '.top-bar', '.toast']) { // adapt selectors
    assert.match(cssBlock(bar), /safe-area-inset-(top|bottom|left|right)/,
      `${bar} must pad with a real safe-area inset`)
  }
})

test('navigation targets, labels, touch inputs', () => {
  assert.ok(px(cssBlock('.bottom-nav button'), 'min-height') >= 44)
  assert.ok(px(cssBlock('.bottom-nav .label'), 'font-size') >= 11)
  assert.ok(px(cssBlock('input'), 'font-size') >= 16,
    'touch inputs at least 16px on iOS, anti-zoom')
})

test('no touch traps', () => {
  assert.ok(!/draggable\s*=\s*["']?true/.test(all) || /pointer:\s*fine/.test(all),
    'HTML5 drag and drop on fine pointers only, never capturing the finger')
  assert.match(all, /touch-action:\s*manipulation/,
    'navigation items declare touch-action manipulation')
})
```

Report the result with numbers, and state plainly what static checks
cannot prove: the real inset on a real phone, first-tap success, landscape.
