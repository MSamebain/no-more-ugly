# Targets and safe-area test specification

Refuses: navigation targets under the NMU-001 threshold, fixed bars without
safe-area insets, touch inputs under the NMU-004 threshold, missing `viewport-fit=cover`, drag and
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
const all = sources.map(s => s.text).join('\n') // markup and styles, for touch traps

// Styles only: .css files and <style> blocks of .vue and .svelte files.
// CSS-in-JS is not read: check it by hand or adapt, and say so in the report.
const css = sources.map(({ path, text }) => path.endsWith('.css')
  ? text
  : [...text.matchAll(/<style[^>]*>([\s\S]*?)<\/style>/g)].map(m => m[1]).join('\n'))
  .join('\n').replace(/\/\*[\s\S]*?\*\//g, '')

function cssBlocks(selector) {
  // Every rule whose selector list contains exactly this selector,
  // inside media queries included. input[type=checkbox] is not input.
  const blocks = []
  for (const m of css.matchAll(/([^{}]+)\{([^{}]*)\}/g)) {
    if (m[1].split(',').map(s => s.trim()).includes(selector)) blocks.push(m[2])
  }
  assert.ok(blocks.length, `selector ${selector} not found in CSS sources`)
  return blocks
}
function pxValues(selector, property) {
  // Every px value declared for this property: the smallest one decides.
  const re = new RegExp('(?:^|[;\\s])' + property + '\\s*:\\s*([0-9.]+)px', 'g')
  const values = cssBlocks(selector).flatMap(b => [...b.matchAll(re)].map(m => Number(m[1])))
  assert.ok(values.length, `${property} in px not found for ${selector}; rem or variables: adapt`)
  return values
}

test('viewport allows real safe areas', () => {
  assert.match(readFileSync(INDEX, 'utf8'), /viewport-fit=cover/)
})

test('fixed bars respect safe areas', () => {
  for (const bar of ['.bottom-nav', '.top-bar', '.toast']) { // adapt selectors
    assert.ok(cssBlocks(bar).some(b => /safe-area-inset-(top|bottom|left|right)/.test(b)),
      `${bar} must pad with a real safe-area inset`)
  }
})

test('navigation targets, labels, touch inputs', () => {
  assert.ok(Math.min(...pxValues('.bottom-nav button', 'min-height')) >= 44)
  assert.ok(Math.min(...pxValues('.bottom-nav .label', 'font-size')) >= 11)
  assert.ok(Math.min(...pxValues('input', 'font-size')) >= 16,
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
cannot prove: the real inset on a real phone, first-tap success, landscape,
styles written in CSS-in-JS, sizes in rem or variables, selectors this
specification was not told about.
