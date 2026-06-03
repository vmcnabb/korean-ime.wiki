# Goals
## Feature parity
I want the Hanja feature to eventually be on par with the standard Microsoft IME Hanja feature.
E.g.
* Smart multi-syllable selection. e.g. typing `한국` then pressing the Hanja key should immediately suggest `韓國`. Funnily enough, Microsoft suggested `寒國` for that one. Anyway, we should decide it on frequency.

## Points of difference
Most people who actively use Hanja are extremely likely to just be using a system IME. I'm not sure who it would be useful for, but I would certainly find it interesting if when typing `국` the user would see not just a list like
| | |
|---|---:|
| 國 | 나라 국 |
| 局 | 판 국 |

i.e. Hanja - Native Korean Reading - Sino-Korean reading

but something like
| | | | |
|---|---:|---|---|
| 國 | 나라 국 | 国 | guó |
| 局 | 판 국 |  | jú |

i.e. Hanja - Native Korean - Sino Korean - Simplified Hanzi if it's different - Pinyin.

## Get something working
This isn't going to become good overnight, so it should be feature flagged until it becomes slightly useful.

I envisage the development of the feature working like this, where 1 could be multiple PRs, 2 probably multiple commits in a PR, etc.

1. Just get something working i.e.:
    1. Just have one word in the dictionary: 한 -> 韓
    1. If the caret is positioned immediately after that syllable (한), pressing the Hanja key will give us a list of our one and only candidate
    1. If 한 is currently in composition - same behaviour - we get a list with our one and only candidate (韓)
    1. Pressing the key at any other time does nothing - because we only have one Hanja in our dictionary
1. Add a few more Hanja to the dictionary for testing
1. Add a full on dictionary so that all Hanja are possible
1. Implement selection of Hanja based on frequency
1. Implement smart selection

    E.g. when we type `중국이` and press Hanja, it highlights just `중국` and offers `중국` as the first selection
1. Reach some kind of parity with MS IME - not sure how to actually qualify this - if we could measure the quality of selections, we'd just have better selections.


# Design considerations & open questions

_Mechanics to settle. Ordered most-fundamental first, but tagged by **when** each actually blocks progress — they don't all need answering at once._

**When each blocks:**
- 🔴 **Needed for phases 1–2** (the hardcoded one-entry dictionary): #3 trigger/composition, #4 candidate UI. These are the only ones that gate getting *something* working.
- 🟡 **Needed before shipping** (phase 3, the full dictionary): #1 data source, #2 bundle size.
- 🟢 **Much later** (phase 5+): #5 smart multi-syllable.

> Phases 1–2 use a hardcoded `한 → 韓` dictionary, so they sidestep #1/#2 completely — early development only needs answers to #3 and #4.

## 1. Dictionary data source 🟡 _(before shipping — phase 3)_

Everything depends on this eventually, but not for the early phases. The good news: the two leading sources are both permissively licensed and shippable.

- **libhangul `hanja.txt`** — the hanja dictionary used by the actual Korean input library. Format is essentially `Hangul:Hanja:gloss`, i.e. it already carries the *Sino-Korean reading → Hanja → meaning* mapping we need, curated for IME use. BSD-3-Clause (Choe Hwanjin). This is the most natural fit for the core feature — it's literally hanja-conversion data for an IME.
- **Unihan** (Unicode's Han database) — authoritative, and the source for our "points of difference": `kHangul` gives the Korean reading, `kSimplifiedVariant` the simplified Hanzi, `kMandarin`/pinyin the Mandarin reading. Unicode license permits redistribution. Bigger and more general (per-character, CJK-wide), so more processing to slim down to what we use.

**Likely answer:** libhangul for the core hangul→hanja candidates + frequency; Unihan to *enrich* each candidate with Simplified Hanzi + Pinyin (the differentiator). Both are permissive — no licensing blocker. **Open:** does libhangul carry frequency/ordering, or do we need a frequency source separately?

## 2. Bundle size & loading 🟡 _(before shipping — phase 3)_

A full hanja dictionary is large, and the extension is currently tiny. The phase-3 "full dictionary" step has a real size cost (not a concern while the dictionary is one hardcoded entry).

- Does the dictionary ship **in the bundle**, or as a separate asset fetched/lazy-loaded on first Hanja use?
- It only matters for the content script when the user actually invokes Hanja — argues for lazy-loading rather than inflating every page's content-script payload.
- The enrichment data (Hanzi/Pinyin) could be a *separate* lazy chunk from the core conversion data, so the basic feature stays lean.

## 3. Trigger & how it hooks into composition 🔴 _(needed now — phases 1–2)_

There's already latent intent here: the locales contain `keyboard_key_controlRight_tooltip` = "Convert the selected Hangul to Hanja" — so **Right-Ctrl** was the intended Hanja key. Worth confirming whether any wiring survives.

- Hanja conversion is a **distinct phase** from jamo assembly: it acts on an *already-composed* block (or a selection), not on incoming jamo. So it sits alongside `HangulCompositor`, not inside it.
- Two entry states (the goals already note both): (a) caret immediately *after* a committed syllable, (b) a syllable *currently in composition*. Both should offer the same candidate list.
- Open: does it also work on an arbitrary *selection* of Hangul (like the romanize feature does)? That would reuse the existing selection-based plumbing.

## 4. Candidate UI 🔴 _(needed now — phases 1–2)_

"A list of candidates" — but rendered how? This is where it touches `content-script` / the on-screen-keyboard rendering.

- A floating popup anchored at the caret (what system IMEs do) vs. reusing/extending the on-screen-keyboard surface.
- Selection mechanism: number keys (1–9, classic IME), or arrows + Enter, or click.
- The candidate row is richer than usual (Hanja · native reading · Sino-Korean · Simplified · Pinyin — per the table above), so the popup needs real layout, not just a one-column list.
- Must behave inside arbitrary host pages (the same adapter concerns as the IME: plain input vs contenteditable vs CKEditor).

## 5. "Smart" multi-syllable selection — scope honestly 🟢 _(much later — phase 5+)_

Recognising `중국` inside `중국이` is **word segmentation**, genuinely hard, and the part least likely to reach MS parity. Doesn't need an answer for a long time.

- Phase it last (the plan already does).
- Frame "MS parity" as a *direction*, not a definition of done — MS has decades of frequency tuning; matching the *mechanic* is realistic, matching the *quality* of suggestions is open-ended.
- A tractable first cut: longest-match against the dictionary from the caret backwards, ranked by frequency — no real NLP, but covers common compounds.

## Cross-cutting

- **Feature flag:** reuse the established pattern (`KIME_ENABLE_*`, like `KIME_ENABLE_WORD`) so it ships dark until useful.
- **Romanization synergy:** we already have Revised-Romanization logic; the Pinyin/reading enrichment is adjacent but distinct (Korean vs Mandarin romanization) — worth noting they don't share code.
