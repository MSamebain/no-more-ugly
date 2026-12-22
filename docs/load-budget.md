# Load budget: words an agent loads, by verb and route

Phase 4 of the reference mission (criteria 1 and 7), by Claude on branch
`reference/claude-phase-4-load`, 2026-12-21. What an agent reads when the
skill triggers, measured, and the one restructuring that lowers it without
losing a rule.

## How words are counted

- Words as `LC_ALL=C wc -w` counts them: the count the mission quotes,
  4,219 words for references/rejection.md at 2.0.2 (`d3529fe`). In the C
  locale an isolated dash is not a word; a UTF-8 locale counts 450 more in
  that file at 2.2.0. Bytes are given where they matter.
- A route loads SKILL.md and the three references of the route table in
  SKILL.md. Host product context, the files of the reviewed project and
  test specifications are not counted: they do not depend on the skill's
  layout.
- Surfaces measured for `review`, `refuse` and `prove`: mobile, desktop,
  forms-dashboards. The landing and new-product rows are the table's own.
- Executed in this lot on the files of `2c7eab2` (2.2.0) and of 2.3.0.

## Before, 2.2.0

references/rejection.md held 4,400 words, 36,497 bytes: the index, the
operating rules and all 45 cards. It is loaded on every route and made 56 %
to 68 % of the words each route loads. The route references cite 1 to 10
IDs each, and most cards are cross-cutting (contrast, states, feedback,
proof): grouping cards by route would load most of them on every route, so
the restructuring keeps one index for all routes and reads card detail per
cited ID.

## The restructuring, 2.3.0

- references/rejection.md keeps, word for word, the operating rules, the
  gap register, same-state proof and waivers, and one index line per rule:
  ID, title, severity, threshold, link to its card file. 1,180 words, 8,810
  bytes. Threshold values live there only.
- references/cards/NMU-001.md to NMU-045.md: every other field of each
  card, word for word, in the same order: severity, source, method,
  applicability, non-applicability, verdict and hypothesis examples,
  waiver template, test, page. 45 files, 3,347 words; 66 to 86 words each,
  median 74.
- SKILL.md: before citing an ID, read its card file; card files do not
  count against the three references. SKILL.md grows from 892 to 913
  words.

## After, by verb and route

| Verb | Route | References | 2.2.0 | 2.3.0, no card file read | Change |
|---|---|---|---|---|---|
| `review` | audit, surface mobile | rejection + mobile + states | 7,221 | 4,022 | -3,199 (-44 %) |
| `review` | audit, surface desktop | rejection + desktop + states | 6,685 | 3,486 | -3,199 (-48 %) |
| `review` | audit, surface forms-dashboards | rejection + forms-dashboards + states | 6,868 | 3,669 | -3,199 (-47 %) |
| `refuse` | remake, surface mobile | rejection + mobile + delivery | 7,813 | 4,614 | -3,199 (-41 %) |
| `refuse` | remake, surface desktop | rejection + desktop + delivery | 7,277 | 4,078 | -3,199 (-44 %) |
| `refuse` | remake, surface forms-dashboards | rejection + forms-dashboards + delivery | 7,460 | 4,261 | -3,199 (-43 %) |
| `mobile` | daily mobile, loading | mobile + rejection + loading | 7,045 | 3,846 | -3,199 (-45 %) |
| `mobile` | daily mobile, animation | mobile + rejection + animation | 7,207 | 4,008 | -3,199 (-44 %) |
| `prove` | delivery, surface mobile | delivery + rejection + mobile | 7,813 | 4,614 | -3,199 (-41 %) |
| `prove` | delivery, surface desktop | delivery + rejection + desktop | 7,277 | 4,078 | -3,199 (-44 %) |
| `prove` | delivery, surface forms-dashboards | delivery + rejection + forms-dashboards | 7,460 | 4,261 | -3,199 (-43 %) |
| `review` | landing/brand | landing-brand + design-context + rejection | 6,629 | 3,430 | -3,199 (-48 %) |
| `review` | new product brief | product-archetypes + design-context + rejection | 6,438 | 3,239 | -3,199 (-50 %) |

Each card file read adds 66 to 86 words. 2.3.0 loads fewer words than
2.2.0 on every route as long as at most 42 card files are read, whichever
they are; reading all 45 costs 148 words more than 2.2.0: the 45 card headings and pointer
lines, the 45 index links and the SKILL.md sentence.

## Proof: no ID lost, no field changed

Copy this block into a file at the repository root and run it with
Python 3, the previous release's commit as argument. It rebuilds each card
of the previous references/rejection.md and each card of the new layout,
index line plus card file, resolves every relative link to its path from
the repository root, and compares them field by field; then it compares
the four shared sections.

```python
import os, re, subprocess, sys
# Old: references/rejection.md at the base commit. New: index plus card files.
BASE = sys.argv[1] if len(sys.argv) > 1 else '2c7eab2'
old = subprocess.run(['git', 'show', f'{BASE}:references/rejection.md'],
                     capture_output=True, text=True, check=True).stdout
new = open('references/rejection.md', encoding='utf-8').read()

def resolve(value, from_dir):
    # Rewrite each relative link to its path from the repository root.
    return re.sub(r'\]\(([^)#]+)', lambda m: '](' + os.path.normpath(
        os.path.join(from_dir, m.group(1))), value)

def old_cards():
    out = {}
    for m in re.finditer(r'^### (NMU-\d{3}) — (.+?)\n\n((?:- \*\*.+\n)+)', old, re.M):
        fields = [(k, resolve(v, 'references'))
                  for k, v in re.findall(r'^- \*\*(.+?):\*\* (.+)$', m.group(3), re.M)]
        out[m.group(1)] = (m.group(2), fields)
    return out

def new_cards():
    out = {}
    for m in re.finditer(r'^- (NMU-\d{3}) — (.+?) — (P\d) — (.+) \[Card\]\(cards/(NMU-\d{3})\.md\)$', new, re.M):
        cid, title, sev, thr, target = m.groups()
        assert cid == target, cid
        card = open(f'references/cards/{cid}.md', encoding='utf-8').read()
        head = re.match(r'# (NMU-\d{3}) — (.+)\n', card)
        assert head.groups() == (cid, title), cid
        assert 'Threshold:' not in re.sub(r'^Threshold: \[index line\].*$', '', card, flags=re.M), cid
        fields = [(k, resolve(v, 'references/cards'))
                  for k, v in re.findall(r'^- \*\*(.+?):\*\* (.+)$', card, re.M)]
        fsev = dict(fields)['Severity']
        assert fsev == sev, (cid, 'severity in index and card file differ')
        out[cid] = (title, [('Threshold', thr)] + fields)
    return out

def sections(text, names):
    return {n: re.search(rf'^## {n}\n(.*?)(?=^#{{2,3}} |\Z)', text, re.M | re.S).group(1).strip()
            for n in names}

o, n = old_cards(), new_cards()
files = sorted(f[:-3] for f in os.listdir('references/cards') if f.endswith('.md'))
print('IDs before', len(o), 'after', len(n), 'card files', len(files))
assert list(o) == list(n) == files, 'an ID was lost, added or reordered'
diff = [cid for cid in o if o[cid] != n[cid]]
print('cards differing in any field, links resolved:', diff or 'none')
names = ['Operating rules', 'Living gap register', 'Same-state proof', 'Waivers']
so, sn = sections(old, names), sections(new, names)
print('sections differing:', [k for k in names if so[k] != sn[k]] or 'none')
fields = sum(len(v[1]) for v in o.values())
print('fields compared', fields)
```

Executed 2026-12-21 against `2c7eab2`:

```text
IDs before 45 after 45 card files 45
cards differing in any field, links resolved: none
sections differing: none
fields compared 495
```

The block also fails when it should, executed the same day: a word removed
from the NMU-013 card file printed `['NMU-013']`; a word changed in the
NMU-044 index line printed `['NMU-044']`. Both changes were reverted
before the result above.

## Measured in a replay

The phase 1 review was replayed three times on 2.2.0 and three times on
2.3.0 under a protocol sealed before the runs. Words loaded per run,
whole files counted: 2.2.0 11,328, 9,635 and 8,013; 2.3.0 6,434, 4,022 and
5,938. Quality held by the sealed rule. One 2.3.0 run read the card file
of every ID it cited, two did not. Record:
[docs/trials/2026-12-21-phase-4-replay](trials/2026-12-21-phase-4-replay/README.md).

## What did not change

No threshold, severity, source, method, applicability, example, waiver
template or test changed; no rule was added or retired; the report format
v2 keeps its nine fields. The rule pages in [docs/rules](rules/README.md)
now link the index line and the card file, with a 2.3.0 history row each.

## Since then

The tables above are the 2.3.0 record. Counted again on 2026-12-22 for
3.0.2, `LC_ALL=C wc -w`: SKILL.md 1,036, ten more than 3.0.1 for the
report block; loading.md 468, three fewer; forms-dashboards.md 955,
twenty-six more for the out-of-scope line; rule index 1,192, review
checklist 812 and delivery checklist 1,255, unchanged.

## 3.1.0: applicability on the index

Two of three replayed 2.3.0 runs cited rules without opening their cards,
so each index line now carries its card's "Applies when" and "Does not
apply when". The price, `LC_ALL=C wc -w`, no card file read:

| Verb | Route | 3.0.2 | 3.1.0 | Change |
|---|---|---|---|---|
| `review` | audit, mobile | 4,162 | 5,309 | +1,147 (+28 %) |
| `review` | audit, desktop | 3,621 | 4,630 | +1,009 (+28 %) |
| `review` | audit, forms-dashboards | 3,830 | 4,839 | +1,009 (+26 %) |
| `refuse` | remake, mobile | 4,770 | 5,937 | +1,167 (+24 %) |
| `refuse` | remake, desktop | 4,229 | 5,258 | +1,029 (+24 %) |
| `refuse` | remake, forms-dashboards | 4,438 | 5,467 | +1,029 (+23 %) |
| `mobile` | daily mobile, loading | 3,983 | 5,130 | +1,147 (+29 %) |
| `mobile` | daily mobile, animation | 4,148 | 5,295 | +1,147 (+28 %) |
| `review` | landing/brand | 3,563 | 4,572 | +1,009 (+28 %) |
| `review` | new product brief | 3,374 | 4,383 | +1,009 (+30 %) |

`prove` loads the same files as `refuse`. The index goes from 1,192 to
2,201 words, not the 570 more announced in the roadmap: that estimate
counted neither the two labels, 270 words over 45 lines, nor the new
exceptions. mobile.md gains 138 words for the landscape pass, the delivery
checklist 20 for the report block. A route
still loads fewer words than 2.2.0 did. Card files: 45, 3,900 words, 72 to
146 each.

The proof block above reads the 2.3.0 index line, without applicability.
For 3.1.0, copy this one into a file at the repository root:

```python
import re
# Each index line of 3.1.0 against its card file and its rule page.
idx = open('skills/no-more-ugly/references/rejection.md', encoding='utf-8').read()
line = r'^- (NMU-\d{3}) — .+? — (P\d) — (.+?) Applies when: (.+?) Does not apply when: (.+) \[Card\]\(cards/(NMU-\d{3})\.md\)$'
rows = re.findall(line, idx, re.M)
differ = []
for cid, sev, thr, applies, not_applies, target in rows:
    card = dict(re.findall(r'^- \*\*(.+?):\*\* (.+)$', open(f'skills/no-more-ugly/references/cards/{cid}.md', encoding='utf-8').read(), re.M))
    page = dict(re.findall(r'^\| (Threshold|Severity|Applies when|Does not apply when) \| (.+) \|$', open(f'docs/rules/{cid}.md', encoding='utf-8').read(), re.M))
    index = {'Severity': sev, 'Applies when': applies, 'Does not apply when': not_applies}
    if target != cid or any(card[k] != v or page[k] != v for k, v in index.items()) or page['Threshold'] != thr:
        differ.append(cid)
print('index lines', len(rows), 'differing from card or page:', differ or 'none')
```

Executed 2026-12-22 on 3.1.0:

```text
index lines 45 differing from card or page: none
```

With one word removed from the NMU-013 card file it printed `['NMU-013']`;
the change was reverted. A second comparison, against `7804b60`: ID, title,
severity and threshold of the 45 lines are identical to 3.0.2.

## 3.2.0: new instructions, same load

Safety, compared directions and a shorter report add 264 words to a mobile
review; sentences said twice were removed from SKILL.md, the index and
mobile.md for the same amount. Mobile review: 5,309 words before, 5,308
after, short of the 4,800 the standards aim at. The skill moved to skills/no-more-ugly: an install copies 77 files
and 0.21 MB, instead of 261 files and 2.5 MB. The first proof block above
reads the older layout; the second reads the new one.
