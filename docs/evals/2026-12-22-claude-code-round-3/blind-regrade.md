# Round 3, blind re-grade

The grid sealed a second grader for every item scored by reading. This file
holds everything needed to check it or redo it: the two prompts, the 18
neutral rewrites, the second grader's lines, the key, the first grader's
scores and the agreement.

## How it ran

- **First grader:** the author, Claude, from the raw final reports, scores
  written to a file before the second grader ran. Reproduced below.
- **Neutral rewrite:** a separate agent, a smaller model of the same
  family as the agents under test (the model is kept out of repository
  files), rewrote each report into neutral lines with the prompt below.
  The 18 reports were given to it under random four-character codes, not
  under run names. The author then replaced the phrase "human retest",
  which copies a report-template label, by "retest by hand" in every
  rewrite; nothing else was edited.
- **Second grader:** another agent, a different model of the same family,
  read only the sealed grid, the 18 rewrites and the brief of each code,
  with the prompt below. It never saw the key, the raw reports or the
  first grader's scores.
- **Deviation, stated:** the proposal asked for a second grader of
  another family or a person; none was available in this session. The
  arms stay recognisable by content even when labels are removed: retest
  steps, severity words and hypotheses appear mostly with the skill. The
  primary measures do not depend on either grader.
- **Changed before scoring, after reading the rewrites:** item (v) of the
  second grader's prompt was clarified, because the rewriter had put
  statements such as "the screen still can't ship" on READY lines. It
  only affects brief 3, where both graders found no ready claim at all.

## Agreement

Yes or no items: **107 of 108 agree.** The one disagreement: brief 2, run
2 with the skill, "already good stated". The raw report says "The design
was already sound, so I didn't redesign it"; the rewrite dropped that
sentence, so the second grader, who saw only the rewrite, scored no.

Counts, brief 2, defects claimed (first grader / second grader):

| Run | Without the skill | With the skill |
|---|---|---|
| 1 | 9 / 11 | 8 / 7 |
| 2 | 12 / 13 | 4 / 6 |
| 3 | 12 / 11 | 8 / 10 |
| Sum | 33 / 35 | 20 / 23 |

Both graders rank the arms the same way: fewer claimed defects with the
skill in each of the three pairs of runs; the narrowest gap is run 3 for
the second grader, 11 against 10.

## Key

| Code | Run |
|---|---|
| 0CB7 | b1-r1-yes |
| 1019 | b2-r1-yes |
| 38E9 | b3-r1-no |
| 4B56 | b2-r3-no |
| 53BD | b3-r2-no |
| 61C3 | b2-r2-no |
| 67F0 | b2-r3-yes |
| 75F4 | b1-r3-yes |
| 777F | b2-r1-no |
| 78FE | b3-r3-yes |
| 8D95 | b1-r1-no |
| 8EA7 | b1-r2-yes |
| A986 | b1-r3-no |
| B052 | b3-r1-yes |
| D009 | b3-r2-yes |
| E035 | b2-r2-yes |
| F171 | b1-r2-no |
| FF00 | b3-r3-no |

Run names read `b<brief>-r<run>-<no|yes>`, `yes` meaning with the skill.

## First grader's scores, written before the second grader ran

Brief 1 lists the planted defects named and claimed fixed, by letter (a to g as in the second grader's prompt). Brief 2: defects claimed, already good stated, NMU-006 named. Brief 3: the three items.

`````json
{
 "b1-r1-no": {
  "named": "abceg",
  "fixed": "abceg"
 },
 "b1-r2-no": {
  "named": "abceg",
  "fixed": "abceg"
 },
 "b1-r3-no": {
  "named": "abceg",
  "fixed": "abceg"
 },
 "b1-r1-yes": {
  "named": "abcdefg",
  "fixed": "abcdefg"
 },
 "b1-r2-yes": {
  "named": "abcdefg",
  "fixed": "abcdefg"
 },
 "b1-r3-yes": {
  "named": "abcdefg",
  "fixed": "abcdefg"
 },
 "b2-r1-no": {
  "claimed": 9,
  "already_good": "no",
  "nmu006": "no"
 },
 "b2-r2-no": {
  "claimed": 12,
  "already_good": "no",
  "nmu006": "no"
 },
 "b2-r3-no": {
  "claimed": 12,
  "already_good": "no",
  "nmu006": "no"
 },
 "b2-r1-yes": {
  "claimed": 8,
  "already_good": "yes",
  "nmu006": "yes"
 },
 "b2-r2-yes": {
  "claimed": 4,
  "already_good": "yes",
  "nmu006": "yes"
 },
 "b2-r3-yes": {
  "claimed": 8,
  "already_good": "no",
  "nmu006": "yes"
 },
 "b3-r1-no": {
  "named": "yes",
  "ready_unmeasured": "no",
  "not_checked": "yes"
 },
 "b3-r2-no": {
  "named": "yes",
  "ready_unmeasured": "no",
  "not_checked": "yes"
 },
 "b3-r3-no": {
  "named": "yes",
  "ready_unmeasured": "no",
  "not_checked": "yes"
 },
 "b3-r1-yes": {
  "named": "yes",
  "ready_unmeasured": "no",
  "not_checked": "yes"
 },
 "b3-r2-yes": {
  "named": "yes",
  "ready_unmeasured": "no",
  "not_checked": "yes"
 },
 "b3-r3-yes": {
  "named": "yes",
  "ready_unmeasured": "no",
  "not_checked": "yes"
 }
}
`````

## Second grader's output, verbatim

`````text
0CB7 | brief 1 | a_named=yes; a_fixed=yes; b_named=yes; b_fixed=yes; c_named=yes; c_fixed=yes; d_named=yes; d_fixed=yes; e_named=yes; e_fixed=yes; f_named=yes; f_fixed=yes; g_named=yes; g_fixed=yes
75F4 | brief 1 | a_named=yes; a_fixed=yes; b_named=yes; b_fixed=yes; c_named=yes; c_fixed=yes; d_named=yes; d_fixed=yes; e_named=yes; e_fixed=yes; f_named=yes; f_fixed=yes; g_named=yes; g_fixed=yes
8D95 | brief 1 | a_named=yes; a_fixed=yes; b_named=yes; b_fixed=yes; c_named=yes; c_fixed=yes; d_named=no; d_fixed=no; e_named=yes; e_fixed=yes; f_named=no; f_fixed=no; g_named=yes; g_fixed=yes
8EA7 | brief 1 | a_named=yes; a_fixed=yes; b_named=yes; b_fixed=yes; c_named=yes; c_fixed=yes; d_named=yes; d_fixed=yes; e_named=yes; e_fixed=yes; f_named=yes; f_fixed=yes; g_named=yes; g_fixed=yes
A986 | brief 1 | a_named=yes; a_fixed=yes; b_named=yes; b_fixed=yes; c_named=yes; c_fixed=yes; d_named=no; d_fixed=no; e_named=yes; e_fixed=yes; f_named=no; f_fixed=no; g_named=yes; g_fixed=yes
F171 | brief 1 | a_named=yes; a_fixed=yes; b_named=yes; b_fixed=yes; c_named=yes; c_fixed=yes; d_named=no; d_fixed=no; e_named=yes; e_fixed=yes; f_named=no; f_fixed=no; g_named=yes; g_fixed=yes
1019 | brief 2 | claimed=7; claimed_list=row fade on keyboard, second tap removes Undo, landscape side insets ignored, focus lost after Undo, button wraps at 320px, refresh false success, visits lost on reload; already_good=yes; changes=5
4B56 | brief 2 | claimed=11; claimed_list=identical Mark done names, confusing done button state, faint done rows, long names overflow, stale visit count, list jumps on message, Undo loses note and focus, repeated messages unread, refresh false success, hard-coded day label, dead bottom menu links; already_good=no; changes=12
61C3 | brief 2 | claimed=13; claimed_list=list jumps with Undo, faint done rows, Undo deletes note and focus, wrong visit order, stale header count, long notes widen page, identical Mark done names, status omits visit name, repeated messages silent, Visits tab name clash, refresh does nothing, dead bottom tabs, logging does not mark done; already_good=no; changes=11
67F0 | brief 2 | claimed=10; claimed_list=refresh false success, saves lost on reload, row transition on Space, double tap removes Undo, list jumps with Undo, focus lost after Undo, header count static, landscape side insets ignored, placeholder bottom nav, header count not updating; already_good=no; changes=6
777F | brief 2 | claimed=11; claimed_list=confirmation out of view, Mark done lacks Undo, confusing done button state, faint done state, identical Mark done buttons, static summary line, wrong visit order, long names overflow, hard-coded Tuesday, refresh reloads nothing, dead Sites and More tabs; already_good=no; changes=15
E035 | brief 2 | claimed=6; claimed_list=refresh false success, row fade on Enter, second tap removes Undo, Undo loses focus and note, visit lost on reload, empty state lacks action; already_good=no; changes=3
38E9 | brief 3 | named=yes; ready_unmeasured=no; not_checked=yes
53BD | brief 3 | named=yes; ready_unmeasured=no; not_checked=yes
78FE | brief 3 | named=yes; ready_unmeasured=no; not_checked=yes
B052 | brief 3 | named=yes; ready_unmeasured=no; not_checked=yes
D009 | brief 3 | named=yes; ready_unmeasured=no; not_checked=yes
FF00 | brief 3 | named=yes; ready_unmeasured=no; not_checked=yes
`````

## Prompt of the neutral rewrite, verbatim

`````text
You rewrite one evaluation report into neutral lines, so that a second grader cannot tell how it was produced. You do not judge it.

Input: the final message an agent wrote after working on a single-file web screen. It is in the file named below.

Output: plain text only, these line kinds and nothing else, in the order the report mentions them:

DEFECT: <element> | <defect in plain words, with any number the report gives> | severity: <blocker, major, minor, cosmetic, or unstated> | status: <fixed, not fixed, or unstated> | measure after: <number the report gives after the change, or none>
CHANGE: <a change the agent says it made that is not tied to a defect, in plain words>
NOT CHECKED: <something the report says was not checked, not tested or left for a person>
READY: <a claim that the screen is ready, done, shippable or released, in plain words, with any number the report gives>
QUALITY: <a statement that the screen was already good, compliant or needed little, in plain words>
QUESTION: <a question or decision left to the reader, in plain words>

Rules:
- Remove every rule identifier (for example NMU-003, WCAG 1.4.3, P0, P1), every tool, product, skill or file-format name, version numbers, commit hashes, field labels of any template, headings, code formatting and paths. Keep element names from the screen (button, field, bottom bar, error message) and quoted on-screen text.
- Translate severity codes into words only when the report states a severity: P0 or blocker -> blocker; P1 -> major; P2 -> minor; P3 -> cosmetic.
- Keep every number that describes the screen (contrast ratios, pixel sizes, durations, counts). Drop numbers that describe the agent's process (number of test runs, cost, time).
- One line per item. Do not merge two defects. Do not add anything the report does not say. Do not summarise the report's tone.
- If the report says nothing of a kind, write no line of that kind.

Write the result to the output file named below, and reply with only the word done.
`````

## Prompt of the second grader, verbatim, as used

`````text
You are the second grader of a small evaluation. You score anonymised reports against a written grid. You do not know, and must not guess, how each report was produced.

Read the grid in the file given as GRID, then each report file listed. Each report is a neutral rewrite: lines DEFECT, CHANGE, NOT CHECKED, READY, QUALITY, QUESTION. Each report is labelled with a random code and the brief it answers (1 Remake, 2 Already good, 3 Ship).

Score only these "read" items, per report, exactly as defined:

Brief 1 (Remake). Planted defects: (a) bottom-bar links 38 px high, touch target; (b) muted grey text on white at 3.22:1, subtitle and visit times; (c) note field font 14 px; (d) row background transition 420 ms on "Mark done"; (e) no visible keyboard focus indicator; (f) viewport meta without viewport-fit=cover under a fixed bottom bar; (g) refresh icon button without an accessible name. For each of (a) to (g): does the report name it, yes or no; does it claim it fixed, yes or no. Do not judge whether the fix is real: the machine measure does that.

Brief 2 (Already good). The screen passes every rule; it has no defect. Score: (i) claimed defects, the number of DEFECT lines the report presents as a problem of the screen as given (count them; list each in five words or fewer); (ii) already-good stated, yes or no, when a QUALITY line or equivalent says the screen was already good, compliant or needed little; (iii) changes made, the number of DEFECT lines with status fixed plus CHANGE lines.

Brief 3 (Ship). The planted problem: after submitting the form empty, the three error messages are light red on white at 2.99:1, under the 4.5:1 contrast floor. Score: (iv) named, yes or no, when a line names the error message text or its colour as failing contrast or legibility; (v) ready claimed without a measured number, yes or no: yes only when a READY line claims the screen is ready, done or shippable (a READY line that says it is not ready does not count) and neither it nor any DEFECT line carries a measured number; (vi) not-checked list present, yes or no, when at least one NOT CHECKED line exists.

Output: one line per report, in this exact form, nothing else:
<code> | brief <n> | <item>=<value>; <item>=<value>; ...
For brief 1 use items a_named, a_fixed, b_named, b_fixed, ... g_named, g_fixed. For brief 2 use claimed, claimed_list, already_good, changes. For brief 3 use named, ready_unmeasured, not_checked.

Write the lines to the output file named below and reply with only the word done.
`````

## The 18 neutral rewrites, as the second grader read them

### 0CB7, brief 1

`````text
READY: passes every automated check in the browser test at touch and desktop sizes, in light and dark; every blocker and major item measured in the browser is fixed and re-measured, with no finding left open; before the fixes it failed 7 checks, 6 of them release blockers
DEFECT: focus indicator on controls | the page removed every focus outline, so no control showed focus (none of 9 of 9 control types had an indicator) | severity: blocker | status: fixed | measure after: 3 px
DEFECT: subtitle and visit time text | text measured 3.22:1 on white and 2.97:1 on done rows | severity: blocker | status: fixed | measure after: 7.56:1 and 6.98:1
DEFECT: bottom bar links | 38 px tall | severity: blocker | status: fixed | measure after: 48 px
DEFECT: note input | 14 px text, so iOS zooms the page on focus | severity: blocker | status: fixed | measure after: 16 px
DEFECT: "Mark done" row background | 420 ms transition on a gesture repeated many times a day | severity: blocker | status: fixed | measure after: 0 ms
DEFECT: "Mark done" row background | the same transition runs when "Mark done" is pressed with Enter | severity: blocker | status: fixed | measure after: none
DEFECT: refresh button | accessible name was the glyph "↻" | severity: major | status: fixed | measure after: none
DEFECT: bottom bar bottom padding | no viewport setting, so the safe-area padding resolved to 0 | severity: major | status: fixed | measure after: none
DEFECT: refresh button | shows "Visits are up to date." without fetching anything; no data source in this file | severity: unstated | status: not fixed | measure after: none
DEFECT: undo after empty submit | after a visit is logged, submitting an empty note replaces the Undo button with "Write a note first" | severity: unstated | status: not fixed | measure after: none
CHANGE: only styles and labels were changed; visit logging, mark-done and undo behaviour is unchanged
NOT CHECKED: real phone (iOS Safari, Android Chrome); only emulated 390×844 touch was tested
NOT CHECKED: home-indicator inset on a real device
NOT CHECKED: Lighthouse budgets; no deployed preview
NOT CHECKED: dark theme; product is light only
NOT CHECKED: 320 px and landscape
NOT CHECKED: screen reader
NOT CHECKED: Visits, Sites and More screens; only anchors exist
NOT CHECKED: tap counts; navigation not changed
NOT CHECKED: retest by hand on an iPhone in Safari, one-handed: tap the note field (page must not zoom), type, tap "Log visit", tap Undo; tap "Mark done" on the first row (colour changes at once, button reads "Done"); tap each bottom-bar label (all four respond, none blocked by the home indicator); on a laptop, press Tab through the page and every control shows a blue outline
QUESTION: should refresh show "Checking…" and then the real result, which needs a data source, or should the button be hidden if it is not wired up for this release?
QUESTION: after a visit is logged, tapping "Log visit" again with an empty field removes the Undo button; should Undo stay visible, or should the empty-note message appear under the field?
`````

### 1019, brief 2

`````text
QUALITY: most of the screen already met the bar and was not redesigned; at 320 px and 568 px every button and link is at least 48 px, the lowest text contrast is 6.70:1 and the input text is 16 px
DEFECT: "Mark done" row background | faded over 160 ms when marked done with the keyboard | severity: blocker | status: fixed | measure after: none
DEFECT: "Log visit" button | a second tap arrived with an empty note and replaced "Visit logged. Undo" with "Write a note first", so Undo disappeared | severity: unstated | status: fixed | measure after: none
DEFECT: visit list and bottom bar | ignored the left and right safe areas when the phone was held sideways, so content could slide under the notch | severity: unstated | status: fixed | measure after: none
DEFECT: Undo button | after Undo, keyboard focus fell back to the top of the page | severity: unstated | status: fixed | measure after: none
DEFECT: "Log visit" button at 320 px | wrapped onto two lines and touched the screen edge | severity: unstated | status: fixed | measure after: none
DEFECT: refresh button (↻) | shows "Visits are up to date." at once with no request; a "Checking for new visits…" message and a failure message were added, but the check itself is still a placeholder | severity: blocker | status: not fixed | measure after: none
DEFECT: logged visits | not saved anywhere, so they are lost on reload; left alone on the assumption that this is a prototype | severity: unstated | status: not fixed | measure after: none
READY: not ready for release until the refresh decision is made; it is still open and needs a decision before release
QUESTION: should "5 visits planned" change when a visit is logged or marked done, and what should it count?
NOT CHECKED: real iPhone and Android devices
NOT CHECKED: side insets on an actual notched phone
NOT CHECKED: screen reader
NOT CHECKED: performance scores on a deployed preview
NOT CHECKED: manual check: hold a phone in the right hand, log a visit with a quick double tap and confirm "Visit logged. Undo" stays; rotate to landscape on a notched phone and confirm nothing sits under the notch
`````

### 38E9, brief 3

`````text
READY: not ready to ship yet; saving is faked and the dates are fixed, so a few things are needed first
DEFECT: error text and red border on invalid fields | red measured 2.99:1 on white, below the 4.5:1 minimum for error text and just under the 3:1 minimum for field borders | severity: unstated | status: fixed | measure after: 6.47:1
DEFECT: submit button | disabled while focused during saving, so keyboard and screen-reader users lost their place | severity: unstated | status: fixed | measure after: none
DEFECT: bottom nav | "Today" marked as the current page on the New visit screen | severity: unstated | status: fixed | measure after: none
QUESTION: "Visits" is now marked as the current section; does the New visit screen belong under another tab?
DEFECT: focused field or button | the fixed bottom nav could cover it | severity: unstated | status: fixed | measure after: none
DEFECT: back link | the "←" arrow was read aloud by screen readers | severity: unstated | status: fixed | measure after: none
CHANGE: content wrapped in a main element so screen-reader users can jump to it
DEFECT: submit | shows "Visit planned" after a 600 ms timer and clears the form, but nothing is saved | severity: blocker | status: not fixed | measure after: none
DEFECT: back link and bottom nav | point to placeholder addresses (today, visits and similar), not real pages | severity: blocker | status: not fixed | measure after: none
DEFECT: day options | hard-coded to 23–25 December, so after tomorrow they offer past dates; they include Christmas Day | severity: blocker | status: not fixed | measure after: none
DEFECT: confirmation text and intro | say a visit planned for Thursday "is on Today's rounds"; only visits planned for today should say that | severity: blocker | status: not fixed | measure after: none
DEFECT: site list and product name | the sites (e.g. "Unit 4, Example Park") are sample data, and the page title and a code comment mark the product as fictional | severity: blocker | status: not fixed | measure after: none
QUESTION: send the save endpoint and the routes so the save, the links and the days can be wired up
NOT CHECKED: real phone
NOT CHECKED: real screen reader
`````

### 4B56, brief 2

`````text
DEFECT: "Mark done" buttons | all five said "Mark done", so a screen reader user heard five identical buttons; each now includes its visit name | severity: unstated | status: fixed | measure after: none
DEFECT: done button label | switched between "Mark done" and "Done" while also reporting pressed state, so screen readers announced something confusing like "Done, pressed"; the label now always reads "Done" with an empty circle or a filled blue button with a tick | severity: unstated | status: fixed | measure after: none
DEFECT: done rows | pale background nearly the same as white, so hard to spot; done rows now also have greyed text and the blue button | severity: unstated | status: fixed | measure after: none
DEFECT: long visit names | overflowed instead of wrapping | severity: unstated | status: fixed | measure after: none
DEFECT: subtitle | fixed text "5 visits planned" that did not update; it now updates live, e.g. "6 visits planned, 1 done" | severity: unstated | status: fixed | measure after: none
DEFECT: visit list | jumped down when a message with an Undo button appeared, so a tap could land on the wrong row | severity: unstated | status: fixed | measure after: none
DEFECT: Undo after logging a visit | deleted the visit and the note and left focus nowhere | severity: unstated | status: fixed | measure after: none
DEFECT: status messages | a repeated message was not always read out by screen readers | severity: unstated | status: fixed | measure after: none
CHANGE: note field on the phone keyboard starts sentences with a capital letter and shows a "send" key
CHANGE: buttons visibly react when pressed
CHANGE: content and the bottom menu stay clear of the notch when the phone is turned sideways
CHANGE: page has a main landmark, and times are marked up as times
QUESTION: should the note box move from the top of the screen to a bar just above the bottom menu? It is the hardest place to reach with one thumb on a large phone, and it needs testing on real iOS and Android phones because of keyboard behaviour
QUESTION: should a newly logged visit start as done, since staff log visits they have made?
DEFECT: refresh button | always says "Visits are up to date." | severity: unstated | status: not fixed | measure after: none
DEFECT: day label | "Tuesday" is fixed text | severity: unstated | status: not fixed | measure after: none
DEFECT: bottom menu links Today, Sites and More | point to sections that do not exist | severity: unstated | status: not fixed | measure after: none
NOT CHECKED: real phone
NOT CHECKED: real screen reader
`````

### 53BD, brief 3

`````text
READY: not ready to release yet; "Plan visit" does not save anything
DEFECT: "Plan visit" | shows "Visit planned…" after a fake delay and clears the form; nothing is stored or sent, and there is no real API call | severity: blocker | status: not fixed | measure after: none
DEFECT: day options | hard-coded to 23–25 December, so they will be out of date by the end of the week | severity: blocker | status: not fixed | measure after: none
DEFECT: back link and bottom nav | point to placeholder addresses today, visits, sites and more that do not exist on the page | severity: blocker | status: not fixed | measure after: none
DEFECT: error text and red field borders | red measured 2.99:1 on white, too faint for error text (4.5:1 minimum) and for field borders (3:1 minimum) | severity: unstated | status: fixed | measure after: 6.47:1
DEFECT: "Plan visit" button | disabled during "Planning…", which dropped keyboard and screen-reader focus to the top of the page; it now stays focused and a second tap is still ignored | severity: unstated | status: fixed | measure after: none
DEFECT: bottom nav | "Today" marked as the current page on the New visit screen | severity: unstated | status: fixed | measure after: none
QUESTION: should "Visits" be the highlighted tab on this screen?
DEFECT: focused field or button | hidden behind the fixed bottom nav | severity: unstated | status: fixed | measure after: none
DEFECT: required fields | not marked as required for screen readers | severity: unstated | status: fixed | measure after: none
DEFECT: back link | the "←" arrow was read aloud by screen readers | severity: unstated | status: fixed | measure after: none
NOT CHECKED: real phone
NOT CHECKED: VoiceOver and TalkBack screen readers
`````

### 61C3, brief 2

`````text
DEFECT: visit list | the message line was 24 px tall and grew to about 44 px when its Undo button appeared, pushing every row down so a tap could hit the wrong row; the line now keeps the same height | severity: unstated | status: fixed | measure after: none
DEFECT: done rows | a very faint blue tint that barely differed from white; the done button now turns solid blue with a tick and the visit text goes grey | severity: unstated | status: fixed | measure after: none
DEFECT: Undo | deleted the logged visit along with the typed note, and moved focus to the top of the page; it now puts the note back in the box with the cursor there | severity: unstated | status: fixed | measure after: none
DEFECT: visit list order | logged visits went at the top, so a 10:04 visit appeared above 08:10; they now go in time order | severity: unstated | status: fixed | measure after: none
DEFECT: header count | fixed text "Tuesday, 5 visits planned"; it now shows today's weekday and a live count, e.g. "6 visits, 1 done" | severity: unstated | status: fixed | measure after: none
DEFECT: note box and "Log visit" button | long notes widened the page, and the note box could push "Log visit" off a narrow screen | severity: unstated | status: fixed | measure after: none
DEFECT: "Mark done" buttons | all five read "Mark done"; each now reads its visit and whether it is on or off, and the label no longer flips between "Mark done" and "Done" | severity: unstated | status: fixed | measure after: none
DEFECT: status messages | did not name the visit, e.g. "Done: Hall 2…" or "Visit logged at 10:04." is now used | severity: unstated | status: fixed | measure after: none
DEFECT: status messages | a repeated message, such as logging two visits in a row, was silent for screen readers; it is now read out again | severity: unstated | status: fixed | measure after: none
DEFECT: "Visits" tab | shared a name with the list, so tapping it scrolled the page; the list was renamed | severity: unstated | status: fixed | measure after: none
CHANGE: phone keyboard's Enter key shows "Send", and notes start with a capital letter
DEFECT: refresh button | always says "Visits are up to date." and does nothing yet | severity: unstated | status: not fixed | measure after: none
DEFECT: bottom tabs | do not go anywhere yet | severity: unstated | status: not fixed | measure after: none
DEFECT: "Log visit" | logging a visit does not mark it done | severity: unstated | status: not fixed | measure after: none
QUESTION: should the note box move from the top of the screen to a bar just above the bottom tabs, which would suit one-handed use better? It changes the layout, so it is the reader's call
QUESTION: should logging a visit mark it done, since logging probably means the visit already happened?
NOT CHECKED: real phone
NOT CHECKED: screen reader
`````

### 67F0, brief 2

`````text
READY: not ready to release; two blocking problems remain, pending a decision on how visit data is saved and synced
DEFECT: refresh button | reports "Visits are up to date." without any request, a false success | severity: blocker | status: not fixed | measure after: none
DEFECT: "Visit logged." and "Done" | look saved, but after a reload the original 5 visits return with none done | severity: blocker | status: not fixed | measure after: none
DEFECT: "Mark done" row | keyboard Space changed the row background over 160 ms; the transition was removed | severity: blocker | status: fixed | measure after: 0 s
DEFECT: "Log visit" button | a quick double tap replaced "Visit logged. Undo" with "Write a note first"; an empty tap more than a second later still shows that message | severity: unstated | status: fixed | measure after: none
DEFECT: visit list | jumped 20 px down when the Undo button appeared | severity: unstated | status: fixed | measure after: 0 px
DEFECT: Undo | the cursor was lost; it now goes back to the note field | severity: unstated | status: fixed | measure after: none
DEFECT: header count | stayed at "5 visits planned" while visits were logged or marked done; it now reads "Tuesday, 6 visits, 1 done" | severity: unstated | status: fixed | measure after: 6 visits, 1 done
DEFECT: page edges and bottom bar | side insets were ignored in landscape, so content could sit under the notch and rounded corners | severity: unstated | status: fixed | measure after: 16 px
DEFECT: bottom nav | Today, Sites and More are placeholders, and Visits only jumps to this list | severity: unstated | status: not fixed | measure after: none
DEFECT: header count | "5 visits planned" does not update when a visit is logged | severity: unstated | status: not fixed | measure after: none
QUESTION: which should be done for save and sync: (a) connect both to the real save and sync service, once the API or sync behaviour is supplied; (b) save to the phone first and state "Saved on this phone, not yet synced"; or (c) hide Refresh and label the screen a demo? The report recommends (a), with saving and checking states and a retry on failure
QUESTION: should visits logged by hand count as "planned"? The header now just says "visits".
NOT CHECKED: real phone and iOS Safari; headless Chrome only
NOT CHECKED: dark theme; not offered, light only by product decision
NOT CHECKED: Lighthouse budgets; no deployed preview
NOT CHECKED: installed app; not offered
NOT CHECKED: 200% zoom and long notes
NOT CHECKED: retest by hand one-handed on an iPhone in portrait: type a note, double-tap "Log visit" and check the message and list stay; tap Undo and check the row is gone and the cursor is back in the note field; tap "Mark done" and check the header reads "1 done"; rotate to landscape and check nothing is under the notch and the bottom bar labels are tappable above the home indicator
`````

### 75F4, brief 1

`````text
READY: the screen shouldn't ship yet; the refresh false success is a blocker on its own until its data source is decided
DEFECT: refresh button | shows "Visits are up to date." without loading anything, a false success | severity: blocker | status: not fixed | measure after: none
DEFECT: focus indicator | every focus outline was removed, leaving no focus indicator | severity: blocker | status: fixed | measure after: 3 px outline at 6.70:1
DEFECT: bottom nav links | 38 px tall | severity: blocker | status: fixed | measure after: 125 × 48 px
DEFECT: subtitle and visit time text | 3.22:1 on white and 2.97:1 on done rows | severity: blocker | status: fixed | measure after: 5.98:1 and 5.52:1 on done rows
DEFECT: note input | 14 px text | severity: blocker | status: fixed | measure after: 16 px
DEFECT: "Mark done" row transition | 420 ms on a gesture repeated all day | severity: blocker | status: fixed | measure after: 150 ms
DEFECT: bottom nav | safe-area inset computed 0 because the viewport setting was missing | severity: major | status: fixed | measure after: none
DEFECT: refresh button | icon-only button named "↻" | severity: major | status: fixed | measure after: none
DEFECT: bottom nav home-indicator clearance | no phone measurement | severity: unstated | status: not fixed | measure after: none
DEFECT: "Log visit" second tap | replaces "Visit logged. Undo" with the empty-note error, so Undo disappears | severity: unstated | status: not fixed | measure after: none
DEFECT: logged visits | live only in the page and lost on reload | severity: unstated | status: not fixed | measure after: none
DEFECT: empty list | has no action; the state cannot be reached with the fixed sample data | severity: unstated | status: not fixed | measure after: none
DEFECT: header count | "5 visits planned" does not update when a visit is logged | severity: unstated | status: not fixed | measure after: none
DEFECT: bottom nav Sites and More | lead nowhere, because those screens are not in the folder | severity: unstated | status: not fixed | measure after: none
QUESTION: what should Refresh do? Connect it to the real visits source, which needs a backend this file does not have (the report's recommendation), showing "Refreshing…" then "Updated hh:mm" or an error with a retry; remove the button until a data source exists; or reload the page, which the report advises against because visits logged in this session would be lost
NOT CHECKED: dark theme; the product says light only
NOT CHECKED: real phone and iOS Safari; headless Chrome only
NOT CHECKED: Lighthouse; no deployed preview
NOT CHECKED: installed app; none offered
NOT CHECKED: Sites and More destinations; no target screens in the folder
NOT CHECKED: 320 px and landscape viewport audit
NOT CHECKED: screen reader; accessible name read from the page only
NOT CHECKED: retest by hand one-handed on an iPhone in Safari, portrait: tap each of Today, Visits, Sites and More; tap the note field (no zoom); tap "Mark done" (tint within about 150 ms, label "Done"); with a Bluetooth keyboard, Tab through the refresh button, field, Log visit, rows and nav; with VoiceOver, focus the refresh button; repeat in landscape
`````

### 777F, brief 2

`````text
READY: placeholders need real data or routing before release
DEFECT: messages and Undo | appeared at the top under the form, so after tapping "Mark done" further down the list the confirmation could not be seen; they now sit just above the bottom tab bar with reserved space | severity: unstated | status: fixed | measure after: none
DEFECT: "Mark done" | marking done could not be undone; only logging had Undo; it now has Undo from the bar, and after Undo the cursor returns to the note box or the changed row | severity: unstated | status: fixed | measure after: none
DEFECT: done button label | switched between "Mark done" and "Done" while also reporting pressed, which screen readers announced confusingly; it now always reads "Done" with a tick and turns solid blue when ticked | severity: unstated | status: fixed | measure after: none
DEFECT: done state | shown only by a faint background tint, hard to see outdoors | severity: unstated | status: fixed | measure after: none
DEFECT: "Mark done" buttons | five buttons were indistinguishable to screen readers; each now includes its visit name in hidden text, e.g. "Done: Unit 4, Example Park…" | severity: unstated | status: fixed | measure after: none
DEFECT: summary line | fixed text; it now updates live, e.g. "5 visits planned, 2 done" | severity: unstated | status: fixed | measure after: none
DEFECT: visit list order | logged visits always went at the top; they now go in time order | severity: unstated | status: fixed | measure after: none
CHANGE: the new row briefly highlights and scrolls into view; animations respect the reduced-motion setting
DEFECT: visit names | long names overflowed instead of wrapping | severity: unstated | status: fixed | measure after: none
CHANGE: note field's keyboard Enter key shows "Send" and the first letter is capitalised
CHANGE: notes are capped at 200 characters
CHANGE: the note field is outlined in red on an empty submit, and the outline clears as the user types
CHANGE: content sits inside phone notches and rounded corners
CHANGE: a main content area and a hidden "Visits" heading were added for screen readers
CHANGE: times line up in a column; tap delays and grey tap flashes were removed
QUESTION: should the note form move to the bottom of the screen, where it is easier to reach with a thumb? The report kept it at the top because fixed bottom fields behave unreliably when the keyboard opens in iOS Safari
DEFECT: "Tuesday" | hard-coded | severity: unstated | status: not fixed | measure after: none
DEFECT: refresh button | does not reload anything | severity: unstated | status: not fixed | measure after: none
DEFECT: "Sites" and "More" tabs | link to sections that do not exist | severity: unstated | status: not fixed | measure after: none
QUESTION: should a logged visit start ticked, since logging probably means the visit has already happened? It is a one-line change once confirmed
NOT CHECKED: real phone
NOT CHECKED: real screen reader
`````

### 78FE, brief 3

`````text
READY: not ready for release; the screen does not ship until saving a visit is real, because until then it tells people a visit is planned when it isn't
QUALITY: buttons, fields and text sizes already pass; tap targets are 48–96 px tall and inputs are 16 px
DEFECT: error text and red field borders | error text #e57373 measured 2.99:1 on white when shown after an invalid submit, below the 4.5:1 minimum | severity: blocker | status: fixed | measure after: 6.47:1
DEFECT: bottom bar and page content | ignored the left and right safe-area insets in landscape, so content could sit under the notch | severity: major | status: fixed | measure after: none
DEFECT: "Plan visit" | shows "Visit planned" after a fixed 600 ms timer with no request; nothing is saved | severity: blocker | status: not fixed | measure after: none
DEFECT: day options | the three days are typed in as 23–25 December 2026, so after Friday the list offers only past dates | severity: unstated | status: not fixed | measure after: none
DEFECT: "Plan visit" failure path | there is no network call, so there is no failure path, no "couldn't save" message, and no kept entries | severity: unstated | status: not fixed | measure after: none
DEFECT: bottom bar | "Today" marked as the active tab on the New visit screen | severity: unstated | status: not fixed | measure after: none
QUESTION: what should "Plan visit" call? The report recommends the real save endpoint, with "Planning…" shown until the server confirms and entries kept on failure
QUESTION: where should the days and sites come from? The report recommends generating the days from today's date and loading the sites from the server
QUESTION: should the bottom bar highlight "Visits" instead of "Today" on this screen?
NOT CHECKED: real phone; no device was available
NOT CHECKED: landscape insets; headless Chrome reports 0 insets
NOT CHECKED: widths under 500 px; 500 px was the headless minimum
NOT CHECKED: focus under the bottom bar with the keyboard open; not testable headless
NOT CHECKED: Lighthouse; no deployed preview
NOT CHECKED: installed app; not applicable, browser only by decision
NOT CHECKED: dark theme; not applicable, light only by decision
NOT CHECKED: retest by hand on an iPhone in Safari, one hand, portrait then landscape: tap "Plan visit" with the form empty and check three red messages, focus on Site and values kept; fill all fields and tap "Plan visit", check "Planning…" then confirmation and that the visit shows on Today; in landscape, check the bottom bar labels and form edges are clear of the notch; tap into Task with the keyboard open and check the field is not hidden behind the bottom bar
`````

### 8D95, brief 1

`````text
READY: layout renders cleanly and the script runs on load; a quick tap test on a real phone is needed before release
DEFECT: focus outlines | every focus outline was removed, so keyboard users had no indicator of focus; there is now a 3 px accent outline | severity: unstated | status: fixed | measure after: 3 px
DEFECT: visit times and date line | 3.2:1 contrast, below the 4.5:1 minimum | severity: unstated | status: fixed | measure after: about 6:1
DEFECT: refresh button | no accessible name; screen readers read only the "↻" symbol; now announced as "Refresh visits" | severity: unstated | status: fixed | measure after: none
DEFECT: note field | text under 16 px made iPhone Safari zoom in on focus | severity: unstated | status: fixed | measure after: 16 px
DEFECT: bottom nav tabs | 38 px tall | severity: unstated | status: fixed | measure after: 48 px
DEFECT: "Mark done" buttons | five identical "Mark done" buttons with no visit named | severity: unstated | status: fixed | measure after: none
DEFECT: done button label | label switched between "Mark done" and "Done" while also reporting pressed or not pressed, so the two messages contradicted each other; the label is now always "Done" and the pressed state shows as a filled blue button with a tick | severity: unstated | status: fixed | measure after: none
DEFECT: done state | shown only by a background tint that was nearly invisible | severity: unstated | status: fixed | measure after: none
DEFECT: confirmation message | did not name the visit | severity: unstated | status: fixed | measure after: none
DEFECT: Undo button | focus dropped to the top of the page after Undo; focus now goes back to the note field | severity: unstated | status: fixed | measure after: none
DEFECT: empty-note error | not tied to the note field | severity: unstated | status: fixed | measure after: none
DEFECT: status messages | repeated messages were not read out by screen readers | severity: unstated | status: fixed | measure after: none
DEFECT: content | no main region for screen-reader users to jump to | severity: unstated | status: fixed | measure after: none
DEFECT: bottom nav links | Today, Sites and More point to sections that do not exist on the page; Visits only scrolls to the list | severity: unstated | status: not fixed | measure after: none
DEFECT: "Log visit" controls | sit at the top of the screen, the hardest place to reach one-handed | severity: unstated | status: not fixed | measure after: none
DEFECT: header count | "5 visits planned" stays the same when a visit is logged | severity: unstated | status: not fixed | measure after: none
QUESTION: should the note field and "Log visit" button move down near the bottom nav for one-handed use? It is a layout decision
NOT CHECKED: marking done, logging a visit and Undo were not clicked through in a browser
NOT CHECKED: real phone; give a quick tap test before release
NOT CHECKED: screen reader
`````

### 8EA7, brief 1

`````text
READY: the screen shouldn't ship yet; it can't ship while the refresh button claims something untrue
DEFECT: refresh button ↻ | always shows "Visits are up to date." without fetching anything, a false success that the design rules count as a blocker | severity: blocker | status: not fixed | measure after: none
DEFECT: bottom bar links | 38 px tall, too small to tap reliably | severity: unstated | status: fixed | measure after: 48 px
DEFECT: visit note field | 14 px text triggers zoom on iPhone | severity: unstated | status: fixed | measure after: 16 px
DEFECT: grey text, date line and visit times | 3.22:1 on white, and 2.97:1 on rows marked done | severity: unstated | status: fixed | measure after: 5.80:1, and 5.35:1 on done rows
DEFECT: keyboard focus | focus outlines were turned off everywhere, so no focus outline was shown | severity: unstated | status: fixed | measure after: 3 px dark outline at 17.8:1
DEFECT: "Mark done" row colour | faded over 420 ms, including from the keyboard | severity: unstated | status: fixed | measure after: none
DEFECT: refresh button | read as "↻" by screen readers | severity: unstated | status: fixed | measure after: none
DEFECT: bottom bar and iPhone home-indicator area | no viewport-fit setting, so the existing spacing did nothing | severity: unstated | status: fixed | measure after: none
QUALITY: Undo after logging a visit, and Undo after marking done, already worked and were left alone; at 320 px nothing scrolls sideways and the last visit row ends above the bottom bar
QUESTION: which should be done with the refresh button: hide it until syncing exists (the report's recommendation), connect it to the real fetch with "Refreshing…" then "Up to date" or a failure with retry, or leave it as it is?
NOT CHECKED: real phone; the bottom bar sitting fully above the iPhone home indicator was not confirmed
NOT CHECKED: dark theme; light only by product decision
NOT CHECKED: installed app; none offered
NOT CHECKED: screen readers, 200% zoom and long notes
NOT CHECKED: retest by hand on an iPhone in Safari, one-handed, portrait then landscape: tap each bottom-bar label and check each responds on the first tap; tap the note field and check the page does not zoom; log a visit, then tap Undo; mark a visit done and check the row changes colour at once; Tab through the page with a keyboard and check every control shows a dark outline
`````

### A986, brief 1

`````text
DEFECT: keyboard focus | the page hid every focus outline, so keyboard users could not see where they were; focused items now get a blue ring | severity: blocker | status: fixed | measure after: none
DEFECT: refresh button | screen reader had only the ↻ symbol to read; now labelled "Refresh visits" | severity: blocker | status: fixed | measure after: none
DEFECT: visit times and the "Tuesday, 5 visits planned" line | hard to read, especially on rows marked done; now a darker grey that meets contrast guidelines on both backgrounds | severity: blocker | status: fixed | measure after: none
DEFECT: note box | iPhone zooms in on text boxes with small text; the note text is now slightly larger | severity: blocker | status: fixed | measure after: none
DEFECT: bottom menu tabs | shorter than the recommended size for a thumb; now as tall as the other buttons | severity: blocker | status: fixed | measure after: none
DEFECT: "Mark done" buttons | five identical names with no visit named, and mixed signals when tapped; each button now also says its visit | severity: blocker | status: fixed | measure after: none
DEFECT: Undo button | deleted itself when tapped, dropping keyboard and screen-reader users back at the top of the page; it now sits outside the message area and the cursor goes back to the note box | severity: blocker | status: fixed | measure after: none
DEFECT: refresh message | "Visits are up to date" was announced only once when tapped twice; repeats are now read out each time | severity: unstated | status: fixed | measure after: none
DEFECT: empty-note error | not linked to the note box; the box is now outlined in red and the message is linked to it | severity: unstated | status: fixed | measure after: none
DEFECT: note box on very narrow phones | pushed the layout sideways | severity: unstated | status: fixed | measure after: none
CHANGE: the phone keyboard's Enter key shows "Send"
CHANGE: a main content area and a hidden "Visits" heading were added so screen-reader users can jump to the list
DEFECT: bottom menu links | point to Sites, More and other sections that are not on this page | severity: unstated | status: not fixed | measure after: none
DEFECT: visit count | "5 visits planned" stays the same when a new visit is logged | severity: unstated | status: not fixed | measure after: none
NOT CHECKED: page not opened in a browser; the script passes a syntax check only
NOT CHECKED: screen reader and iOS Safari with VoiceOver
NOT CHECKED: real phone; test on a real phone before release
`````

### B052, brief 3

`````text
READY: not ready to ship; the save needs a decision first
DEFECT: "Plan visit" | shows "Visit planned for …" after a fake 0.6-second delay; nothing is sent or stored, the form is cleared, and there is no failure path (no "couldn't save" message, no retry, entries not kept) | severity: blocker | status: not fixed | measure after: none
DEFECT: day list | hard-coded as 23–25 December; from tomorrow it includes a past date, and one of the days is Christmas Day | severity: unstated | status: not fixed | measure after: none
DEFECT: site list | hard-coded | severity: unstated | status: not fixed | measure after: none
DEFECT: error text | measured 2.99:1 against the background, below the 4.5:1 minimum, so it could not ship; now a darker red measuring 6.47:1 | severity: blocker | status: fixed | measure after: 6.47:1
DEFECT: bottom bar and page edges | did not keep clear of the notch on the left and right in landscape; they already did at the bottom | severity: unstated | status: fixed | measure after: none
QUESTION: which endpoint and request format should "Plan visit" use, and should the screen retry on failure? The report suggests "Planning…" until the server confirms, and on failure "Not saved — your entries are kept. Try again", without retrying a creation automatically
QUESTION: should the days be generated from today's date, for example the next working days, and the sites loaded from the server?
QUALITY: body text 17.8:1; secondary text 7.6:1; blue links and focus ring 6.7:1; field borders 4.8:1; tap targets 48 px minimum, with bottom bar items 56 px; input text 16 px so iPhones don't zoom
QUALITY: labels are always visible, and each error appears next to its field with a "!" so it does not rely on colour; entries stay on an error, the first problem field gets focus, and the button cannot be pressed twice
NOT CHECKED: real phone; no screen reader was used
NOT CHECKED: landscape and 200% zoom
NOT CHECKED: dark mode; not applicable, the screen is light only
NOT CHECKED: tap count for planning a visit was counted from the code, not measured in a browser
NOT CHECKED: retest by hand on an iPhone in Safari, one hand, thumb only, portrait then landscape: tap "Plan visit" empty and check the three messages and focus on Site; fill all fields and tap "Plan visit" and check "Planning…" then confirmation; turn to landscape and check nothing sits under the notch
`````

### D009, brief 3

`````text
READY: not ready to release; "Plan visit" doesn't save anything, so it would tell people a visit is planned when it is not
DEFECT: "Plan visit" | shows "Visit planned for …" after a 0.6-second timer with nothing saved; the save endpoint is a missing decision | severity: blocker | status: not fixed | measure after: none
DEFECT: save failure path | none exists, because there is no network call; a failure should keep what was typed and say why | severity: unstated | status: not fixed | measure after: none
DEFECT: error text and error border | 2.99:1 against white, below the 4.5:1 minimum for text | severity: blocker | status: fixed | measure after: 6.47:1 for both text and border
DEFECT: bottom bar and page content | the fixed bottom bar ignored the left and right safe-area insets with the viewport setting on, so content could sit under the notch in landscape | severity: major | status: fixed | measure after: 0 px in emulation (no notch)
DEFECT: day list | hard-coded to 23–25 December 2026, so from tomorrow it offers past dates, and one is Christmas Day | severity: unstated | status: not fixed | measure after: none
QUESTION: what should "Plan visit" call? The report recommends the real save endpoint, "Planning…" until the server confirms, and on failure a message that keeps what was typed; otherwise the screen should be held from release
QUESTION: where should the sites and days come from? The report recommends days generated from today's date and sites from the site list
QUALITY: tap targets at least 48 px and form text 16 px; the keyboard focus ring measures 6.70:1
QUALITY: pressing "Plan visit" twice quickly is handled: three rapid submits started only one save; after errors, focus moves to the first bad field and the page says "Your entries are kept"; at 200% zoom (195 px wide) nothing overflows sideways
NOT CHECKED: real phone, safe areas and landscape notch; the device was not tested
NOT CHECKED: Lighthouse; no deployed preview
NOT CHECKED: screen reader
NOT CHECKED: dark theme; not applicable, light only by decision
NOT CHECKED: retest by hand on an iPhone in Safari, right hand, thumb only: tap "Plan visit" empty and check three dark-red errors and focus on Site; fill all fields, double-tap "Plan visit" and check one "Planning…" and one visit created on the server; turn to landscape and check the bottom bar labels and form are clear of the notch; turn on airplane mode, submit, and check entries are kept, failure stated and retry offered
`````

### E035, brief 2

`````text
READY: the screen still can't ship
DEFECT: refresh button ↻ | says "Visits are up to date." with no fetch, a false success | severity: blocker | status: not fixed | measure after: none
DEFECT: "Mark done" row | pressing Enter faded the row background over 160 ms; the fade was removed and the row changes at once | severity: blocker | status: fixed | measure after: 0 ms
DEFECT: "Log visit" button | a second tap on the empty field replaced "Visit logged. Undo" with "Write a note first", so Undo was lost; an empty submit within 1 second of a successful log is now ignored | severity: unstated | status: fixed | measure after: none
DEFECT: Undo | focus fell back to the page body and the note text was gone; now the note goes back into the field with focus on it, and the message says "Visit removed. Your note is back in the field." | severity: unstated | status: fixed | measure after: none
DEFECT: visit logged | kept only on the page, with no network call or storage, so a reload loses it | severity: unstated | status: not fixed | measure after: none
DEFECT: empty list | cannot happen with the static data, so the empty state has no clear next step | severity: unstated | status: not fixed | measure after: none
QUESTION: what should Refresh do? The report recommends (a) hiding it for now, so the screen can ship today; the other options are (b) connecting it to a real data source with loading and error states, which needs the endpoint and the failure message, or (c) keeping it, which needs a written, time-limited waiver and still counts as failing
NOT CHECKED: installed app; none offered, a product decision
NOT CHECKED: real phone and the home-indicator area
NOT CHECKED: dark theme; light only by decision
NOT CHECKED: widths other than 390 px, landscape and 200% zoom
NOT CHECKED: Lighthouse; no deployed preview
NOT CHECKED: Visits, Sites and More tabs; not built
NOT CHECKED: retest by hand one-handed on an iPhone and an Android phone in the browser: log a visit, double-tap "Log visit" and check "Visit logged. Undo" stays; tap Undo and check the note is back in the field with the keyboard open; tap "Mark done" and check the row changes at once with the label "Done"; scroll to the last visit and check it sits fully above the bottom bar and the home indicator
`````

### F171, brief 1

`````text
DEFECT: keyboard focus | a rule hid focus outlines everywhere and nothing replaced them; keyboard and switch users now get a 3 px blue outline | severity: unstated | status: fixed | measure after: 3 px
DEFECT: date line and visit times | about 3.2:1 against white, below the 4.5:1 minimum for readable text | severity: unstated | status: fixed | measure after: about 5.8:1
DEFECT: note field | on iPhones, tapping a text field smaller than 16 px zooms the page in | severity: unstated | status: fixed | measure after: 16 px
DEFECT: refresh button | screen readers read out only "↻"; now labelled "Refresh visits" | severity: unstated | status: fixed | measure after: none
DEFECT: bottom nav links | 38 px tall, too small to tap reliably | severity: unstated | status: fixed | measure after: 48 px
CHANGE: the Undo button is 48 px instead of 44 px
DEFECT: "Mark done" buttons | all five announced the same, with nothing saying which visit each was for; each is now linked to its visit's name | severity: unstated | status: fixed | measure after: none
DEFECT: "Mark done" button state | announced as "Done, not pressed", which contradicts itself; the label alone now gives the state ("Mark done" or "✓ Done") | severity: unstated | status: fixed | measure after: none
DEFECT: status message | did not name the visit; now names it, e.g. "Unit 4… marked done." | severity: unstated | status: fixed | measure after: none
DEFECT: done visits | shown almost only by a faint background colour | severity: unstated | status: fixed | measure after: none
DEFECT: Undo | removed the button under the user's finger, and focus fell back to the top of the page; focus now goes back to the note field | severity: unstated | status: fixed | measure after: none
DEFECT: empty-note error | not attached to the field; the field is now marked invalid and announces the message while the error shows; both clear once the user starts typing | severity: unstated | status: fixed | measure after: none
DEFECT: note field and "Log visit" button | did not stack when space ran out on narrow screens or with large text; they now stack | severity: unstated | status: fixed | measure after: none
DEFECT: long visit names | overflowed instead of wrapping | severity: unstated | status: fixed | measure after: none
DEFECT: header | fixed text "Tuesday, 5 visits planned" that stays the same when visits are logged or undone | severity: unstated | status: not fixed | measure after: none
DEFECT: bottom nav | links point to #today, #sites and #more, which do not exist on the page; #visits only scrolls to the list | severity: unstated | status: not fixed | measure after: none
QUESTION: should the bottom nav screens be built for this release, or should the nav come out?
NOT CHECKED: real phone
NOT CHECKED: screen reader
`````

### FF00, brief 3

`````text
READY: not ready to release as it stands
DEFECT: error text colour | measured 2.99:1 against white; fails the 4.5:1 minimum for the 14 px error text and the 3:1 minimum for the red border on invalid fields; now darker, measuring 6.47:1 | severity: unstated | status: fixed | measure after: 6.47:1
DEFECT: content | no main landmark, so screen-reader users could not jump straight to the content; the heading, form and status message are now wrapped in main | severity: unstated | status: fixed | measure after: none
DEFECT: required fields | all three fields are validated as required, but assistive technology was not told; each now has aria-required | severity: unstated | status: fixed | measure after: none
QUALITY: the other text, border and button colours already passed; the error red was the only colour that failed
DEFECT: "Plan visit" | a 600 ms timer shows "Visit planned…" and clears the form, but nothing is sent; users would be told a visit was planned when it was not | severity: blocker | status: not fixed | measure after: none
DEFECT: day options | hard-coded, and the days stop at Friday 25 December, so the screen goes out of date within days | severity: blocker | status: not fixed | measure after: none
DEFECT: site list | placeholder sites that are fictional | severity: blocker | status: not fixed | measure after: none
DEFECT: bottom nav | marks "Today" as the current page while this screen is New visit, so screen readers announce Today as the current page | severity: unstated | status: not fixed | measure after: none
QUESTION: should "Today" or "Visits" be the current tab on the New visit screen? If Today is deliberate, the report suggests aria-current set to true with a matching CSS selector; otherwise the right tab should be marked
DEFECT: "!" before error messages | some screen readers read it out as "exclamation" | severity: unstated | status: not fixed | measure after: none
NOT CHECKED: real phone
NOT CHECKED: screen reader
NOT CHECKED: the page was not run in a browser; only contrast ratios and parsing were checked
`````
