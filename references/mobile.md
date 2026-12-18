# Mobile and installed web app

When usage is mobile, mobile is the product. Not the compressed desktop.

## Navigation

- **No side menu by default on mobile.** Bottom bar for main screens, a More page for secondary screens, clients, projects, settings, account.
- Count taps per screen before and after. Report both. Main screens in one tap, creation in one tap, search in one tap.
- Creation in the thumb zone, central or bottom, labelled or unmistakable, at least 44 px.
- Visible back on secondary screens. Permanent screen title, truncated cleanly, never hidden to save space.
- Active state readable without opening anything. Small accent touch, label kept.
- Badges for waiting work, review queue, open tasks, legible at a glance, at least 11 px text.
- Desktop may keep its sidebar. Say clearly what is mobile-only and never degrade desktop to fix mobile.

## Safe areas, the silent killer

- `viewport-fit=cover` is mandatory, otherwise safe-area insets report zero and every padding you wrote does nothing.
- Fixed bars respect `safe-area-inset-top`, `bottom`, `left`, `right`. Landscape included.
- Bottom-bar buttons sit fully above the home indicator, centred in a compact bar, labels entirely visible and tappable. Too low reads as unclickable, because the system gesture intercepts.
- Content is padded so nothing hides behind the bottom bar. Toast sits above the bar.
- Test in installed web app mode, not only the browser. Closing and reopening the installed app is part of the retest, a cached shell keeps the old viewport.

## Touch

- Targets at least 44 px, full column width where possible, 46 to 52 px for primary navigation rows.
- Inputs at least 16 px on touch iOS, anti-zoom.
- No hover-only action. No sticky hover states on touch.
- No HTML5 drag and drop on touch. It captures the finger and kills the tap. Fine pointers only.
- Veils and overlays must physically avoid covering menu items. A full-screen close veil under a panel will intercept taps when stacking shifts.
- Press feedback without layout shift. `touch-action: manipulation` on navigation items.

## Density

Mobile density is its own scale. Titles, cards and rows sized for a phone held in one hand, not desktop values shrunk. Compact bar, refined icons and labels, discreet badges, targets preserved. If it looks big in a screenshot, it is big.

## Layout

- `100dvh` wherever screen height matters, shell, login, loading.
- Nothing glued to the edges. Landscape side insets respected.
- Long names truncate cleanly, never overlap neighbours. Fixed columns inside narrow containers are a classic overlap trap, use a compact two-level row.
- Horizontal scroll only where it is the gesture, never as an accident of fixed widths.

## Retest, one hand

Give the human precise gestures: bottom bar everywhere, main screens in one tap, central creation, badges, More page search and projects, back visible, toast above the bar, nothing hidden at the bottom of lists, portrait and landscape, installed app closed and reopened.
