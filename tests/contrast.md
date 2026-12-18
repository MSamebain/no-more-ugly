# Contrast test specification

Refuses: text under 4.5:1 in light or dark, focus under 3:1, user accent variants that become illegible silently.

Copyable ratio function, WCAG relative luminance:

```js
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

test('text tokens pass in both themes', () => {
  for (const theme of ['light', 'dark']) {
    expect(ratio(token(theme, '--ink'), token(theme, '--paper'))).toBeGreaterThanOrEqual(4.5)
    expect(ratio(token(theme, '--accent-ink'), token(theme, '--paper'))).toBeGreaterThanOrEqual(4.5)
    expect(ratio(token(theme, '--focus'), token(theme, '--paper'))).toBeGreaterThanOrEqual(3)
  }
})

test('derived user accent never ships illegible', () => {
  for (const hex of ['#ffffff', '#000000', '#ffff00', '#da66a3']) {
    const derived = deriveAccent(hex)
    expect(ratio(derived.accentInkLight, '#ffffff')).toBeGreaterThanOrEqual(4.5)
    expect(ratio('#ffffff', derived.toastBackground)).toBeGreaterThanOrEqual(4.5)
  }
})
```

Report measured ratios in the delivery report, per theme, per accent choice.
