# Motion test specification

Refuses: daily animation over 300 ms, animation on keyboard actions, popovers with no origin, press feedback that shifts layout, looping work-screen animation, reduced motion ignored.

Copyable example logic, adapt paths and token names:

```js
// Read your CSS sources as text. No browser needed for the static checks.
const sources = readAllCssAndVueFiles('src')

test('duration tokens stay under caps', () => {
  expect(tokenMs('--motion-fast')).toBeLessThanOrEqual(140)
  expect(tokenMs('--motion-base')).toBeLessThanOrEqual(180)
  expect(tokenMs('--motion-slow')).toBeLessThanOrEqual(240)
})

test('no hard-coded duration over 300ms outside documented toast', () => {
  for (const hit of durationsOver(sources, 300)) {
    expect(hit.file).toMatch(/toast/i) // documented exception, cap below
  }
  expect(toastTotalMs()).toBeLessThanOrEqual(600)
})

test('keyboard is instant', () => {
  expect(opensInstantlyOnShortcut('n')).toBe(true)
  expect(searchResultsAnimate()).toBe(false)
})

test('origins and press feedback', () => {
  expect(popoverTransformOrigin()).toMatch(/top|bottom/)
  expect(pressScale()).toBeCloseTo(0.97)
  expect(reducedMotionCrushesDurations()).toBe(true)
})
```

Document an exception in the test itself: reason, cap, one play, errors sober, reduced motion respected. The next delivery that drifts must fail loudly.
