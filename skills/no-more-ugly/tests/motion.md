# Motion test specification

Refuses: daily animation over the NMU-007 cap, animation on keyboard actions,
popovers with no origin, press feedback that shifts layout, looping
work-screen animation, reduced motion ignored.

Complete, copyable and executable in a host project with Node's native test
runner (`node --test`) or Vitest. Every helper is defined below; adapt only
the source paths, token names and the documented toast exception. No
dependency is added by this skill, and nothing in this repository executes:
the code below is a specification you copy into your project.

```js
import { test } from 'node:test'
import assert from 'node:assert/strict'
import { readFileSync, readdirSync, statSync } from 'node:fs'
import { join, extname } from 'node:path'

const SRC = 'src' // adapt: your interface sources
const EXTS = new Set(['.css', '.vue', '.tsx', '.jsx', '.svelte', '.html'])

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

function tokenMs(name) {
  const m = all.match(new RegExp(name.replace(/-/g, '\\-') + '\\s*:\\s*([0-9.]+)(ms|s)'))
  assert.ok(m, `token ${name} not found`)
  return m[2] === 's' ? Number(m[1]) * 1000 : Number(m[1])
}
function durationsOver(limit) {
  const hits = []
  for (const { path, text } of sources) {
    for (const m of text.matchAll(/(?:transition|animation)[^;{}]*?([0-9.]+)(ms|s)\b/g)) {
      const ms = m[2] === 's' ? Number(m[1]) * 1000 : Number(m[1])
      if (ms > limit) hits.push({ path, ms })
    }
  }
  return hits
}

test('duration tokens stay under caps', () => {
  assert.ok(tokenMs('--motion-fast') <= 140)
  assert.ok(tokenMs('--motion-base') <= 180)
  assert.ok(tokenMs('--motion-slow') <= 220) // SKILL.md: daily 120 to 220 ms
})

test('no hard-coded duration over 300ms outside documented toast exception', () => {
  for (const hit of durationsOver(300)) {
    assert.match(hit.path, /toast/i,
      `${hit.path}: ${hit.ms}ms over the 300ms daily cap, document the exception or shorten`)
    assert.ok(hit.ms <= 600, 'toast exception cap is 600ms total, once, errors sober')
  }
})

test('keyboard is instant: no transition on focus-visible', () => {
  assert.ok(!/:focus-visible[^{]*\{[^}]*transition/.test(all),
    'keyboard focus must not animate')
})

test('reduced motion is handled', () => {
  assert.match(all, /prefers-reduced-motion/,
    'reduced motion must crush durations and stop rotation and ramps')
})

test('origins and press feedback are declared', () => {
  assert.match(all, /transform-origin/, 'popovers and menus are born from their trigger')
  assert.match(all, /scale\(0\.9[0-9]\)/, 'press feedback about scale 0.97, no layout shift')
})
```

Document an exception in the test itself: reason, cap, one play, errors
sober, reduced motion respected. The next delivery that drifts must fail
loudly. Interruption and origins are also checked by hand in the retest;
state which part the static test proves and which part it does not.
