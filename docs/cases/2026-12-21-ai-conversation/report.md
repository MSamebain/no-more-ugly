Route: review; references: rejection, mobile, states
Classification: A, fully mobile (the product owner decided this on 2026-11-02, per the comment at `app.html:8`)
Baseline before: typecheck n/a (a single HTML file, no project); tests none; lint none; gaps: no register found; measures: headless Chrome at 390×844 touch, light and dark (lab)
Baseline after: same, because review only changes nothing; worsened: no

**Verdict: REVISE with P0s. This screen should not ship as it is.**

Findings:
- `app.html:159` — NMU-008 — P0 — tapping "Apply to order" shows "Order updated: 8 items replaced" 32 ms after the tap. The fake API only answers at 1200 ms. Applying replaces the order and the server keeps no previous version, so the success message comes before anything is saved, on an action that can't be undone. — Wait for `api.apply`. Show "Applying…" with the button disabled, show the toast only after the server confirms, and ask for confirmation before replacing the order.
- `app.html:146` — NMU-011 — P0 — the progress bar reaches `aria-valuenow=100` at about 1.7 s, when 1 of 8 table rows has arrived. It stays stuck at 100 until about 4.5 s while the answer keeps streaming. — Stop the bar short of 100 (around 90) until the stream ends, or replace it with an indeterminate indicator.
- `app.html:175` — NMU-013 — P0 — with `?fail=1` the answer says only "Something went wrong." with 0 buttons. It doesn't say what failed, offer a retry, or say that the question is still in the box (it is kept: `"Q kept?"` was measured). — Say "The assistant didn't answer. Your question is still in the box below." and add a Retry button.
- `app.html:194` — NMU-038 — P0 — tapping Send twice creates 2 user messages and 2 assistant answers (measured), which also means 2 model calls. The input is only cleared when the first chunk arrives, 900 ms after the tap. — Disable Send and ignore new submits while an answer is in progress.
- `app.html:52` — NMU-001 — P0 — the 👍/👎 feedback buttons ("Good answer" and "Bad answer") measure 30×30 px on touch. — Make them 48×48, the same size as `.square`.
- `app.html:149` — NMU-044 — P1 — the Stop button shows only an icon and has no accessible name (`aria-label` is null and it has no text). — Add `aria-label="Stop generating"`.
- `app.html:135` — NMU-045 — P1 — the "Try: …" suggestion changes every 3 s with no limit and no way to pause it. Over 12 s it cycled through all 4 ideas, so the text can change just as the user taps it. It does stop when the user turns on reduced motion (measured). — Show the 4 ideas as fixed chips, or stop rotating on focus or touch and after one cycle.

Hypotheses:
- `app.html:159` — NMU-014 — the result of `api.apply` is never awaited or checked, so a failed save would still read "Order updated" — failure not forced, because the fake API can't fail — settle it with a `?applyfail=1` switch and check that an error with Retry appears.
- `app.html:159` — NMU-038 — Apply stays enabled after 3 taps and sends 3 apply requests — no duplicate seen, because replacing quantities may be idempotent on the server — settle it by tapping 3 times against the real API and checking the order history.
- `app.html:53` — NMU-040 — the pressed state of the feedback buttons is shown only by a change of fill colour, and the ▲/▼ symbol stays the same — the check without colour wasn't done with a human — settle it with a grayscale screenshot of both states.
- `app.html:65` — NMU-003 — `.debug-tokens` uses the colour `#b9c2bd` but is `display:none`, so users never see it — this is registered debt, not a verdict.

Passed (measured): all visible text contrast is at least 5.61:1 in both themes, the lowest being dark text on the light answer bubble. The focus outline measures 5.61 to 10.34:1 against its background (computed; a real Tab sequence wasn't run). The text box uses 16 px text. Back, Send, Copy, Apply and Regenerate are all 48 px tall. The empty states offer an action. The table at 330 px doesn't scroll sideways, aligns numbers, states the total, and shows period and source. The toast doesn't take focus. With reduced motion, animations stop.

Waivers: 0
Not reviewed: installed app, manifest and app-wide navigation (outside this file); widths of 320 px, landscape and 200% zoom; desktop layout; real iOS or Android phone; Lighthouse budgets (no preview URL); screen reader; test with long or unusual data. One more point: the "8% price rise in January" sentence in the answer is presented as fact with no source, but no rule card covers it, so it isn't a finding.
Human retest: on a phone, held in one hand, portrait, as an installed app:
1. Ask "Suggest next week's order". Check that the bar never reads full while rows are still arriving.
2. Tap Apply. You should see a pending state first, then a confirmation only after saving.
3. Double-tap Send. You should get one answer.
4. Load with `?fail=1`. You should see a Retry button, and the question should still be in the box.
5. Tap 👍 with your thumb. It should register on the first try.
6. Repeat in dark mode and in landscape.

Screenshots and the scripts I used are in `/tmp/nmu-probe/`.