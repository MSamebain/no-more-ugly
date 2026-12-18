# Targets and safe-area test specification

Refuses: navigation targets under 44 px, fixed bars without safe-area insets, touch inputs under 16 px, missing `viewport-fit=cover`.

Copyable example logic, static checks on sources plus one rendered check where your stack allows it:

```js
test('viewport allows real safe areas', () => {
  expect(indexHtml()).toContain('viewport-fit=cover')
})

test('fixed bars respect safe areas', () => {
  for (const bar of ['.bottom-nav', '.top-bar', '.toast']) {
    expect(cssFor(bar)).toMatch(/safe-area-inset-(top|bottom|left|right)/)
  }
})

test('navigation targets and labels', () => {
  expect(minTargetHeight('.bottom-nav')).toBeGreaterThanOrEqual(44)
  expect(labelFontSize('.bottom-nav')).toBeGreaterThanOrEqual(11)
  expect(touchInputFontSize()).toBeGreaterThanOrEqual(16)
})

test('no touch traps', () => {
  expect(draggableOnTouchRows()).toBe(false)
  expect(hoverOnlyActions()).toEqual([])
})
```

Static checks catch the silent killers. The installed-app phone retest settles the rest, buttons above the home indicator, More tappable first try, portrait and landscape.
