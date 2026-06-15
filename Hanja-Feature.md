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

Everything depends on this eventually, but not for the early phases. The good news: the two leading sources are both permissively licensed and shippable, and libhangul turns out to provide everything the core feature needs (including frequency).

- **libhangul** (`data/hanja/`, BSD-3-Clause, Choe Hwanjin) — the hanja data used by the actual Korean input library. The natural fit for the core feature. Folder breakdown:

  | File | What it is |
  | --- | --- |
  | hanja.txt | The main dictionary. reading:hanja:gloss — e.g. 한:韓:나라 이름 한, 한나라 한. 303k entries, 222k unique reading-keys. Keys are both single syllables (한) and whole words (중국), which is what makes "smart" multi-syllable possible later. The gloss is the native+Sino reading ("나라 이름 한") — your table's middle columns.
  | freq-hanja.txt | Frequency per single hanja character (㐊:248). 27k chars. 0 = unseen. |
  | freq-hanjaeo.txt | frequency per hanja **word/compound** (한자어), e.g. `一下:6000109`. (The number looks like packed fields rather than a raw count — but we don't need to decode it; it's only ever used as a sort key, higher = more frequent.) |
  | compat-table.txt | maps Unicode CJK *Compatibility* Ideographs (U+F900…) to their unified equivalents, so the same character isn't duplicated. |
  | mssymbol.txt | MS-IME quirk: a bare jamo + Hanja key offers symbols/punctuation (ㄱ → `！＇，．` …). Bonus behaviour, not core — defer. |
  | merge.py | the build pipeline: loads both freq tables + the compat table, then for each dictionary entry unifies compat chars, attaches frequency, and **sorts each key's candidates by frequency descending** — i.e. it emits the runtime-ready form. It's Python 2 (`unichr`, `has_key`); we'd port it to a Node `scripts/*.mjs` that outputs a slim JSON keyed by reading with candidates pre-sorted.
- **Unihan** (Unicode's Han database, Unicode license — redistribution permitted) — needed only for the **"points of difference"** enrichment, which libhangul doesn't carry: `kSimplifiedVariant` (Simplified Hanzi) and `kMandarin` (Pinyin). `hanja.txt` already has the Korean reading/gloss, so Unihan is purely additive. |

**Why this is a safe bet:** libhangul is the hanja engine behind the default Linux Korean IMEs — ibus-hangul (the distro default on Ubuntu/Fedora/Debian, and maintained under the same `libhangul` org), plus fcitx-hangul and nimf-libhangul. So this is the same dictionary + frequency data real Korean users type against daily, so our candidate ordering will match what they already expect. One caveat: the two are maintained very differently. The dictionary (`hanja.txt`) is still actively curated — entries were added as recently as 2023 — but the frequency/priority data is effectively frozen: `freq-hanjaeo.txt` hasn't changed since 2008 and `freq-hanja.txt` got a single fix in 2010 and nothing since (consistent with the masoris import in **Provenance** below). So it's battle-tested rather than a one-off scrape, but the candidate ordering reflects late-2000s usage, not a continuously updated frequency model.

**Decision (core): libhangul.** It provides readings, candidates, *and* frequency — so the "frequency-based selection" step (phase 4) needs no separate source. **Enrichment (Hanzi/Pinyin): Unihan**, as a separate optional data chunk. Both permissive — no licensing blocker.

**Resolved:** "does libhangul carry frequency?" → **yes** (the two freq files, merged by `merge.py`).

### `freq-hanjaeo.txt` number encoding (partially decoded) ⚠️ affects ranking, not fully understood

The per-word numbers are **not raw frequencies** — they're a fixed 7-digit packed code. We've analysed the distribution but **only partly cracked it** (no libhangul docs exist; see Provenance below).

```
寒國:6000096   →  [6][000][096]
韓國:3000104   →  [3][000][104]
社會:6052712   →  [6][052][712]
```

| Field | Digits | What we think | Confidence |
|---|---|---|---|
| class | leading 1 | A **priority class** that dominates ordering. We could **not** identify what the classes (1–9) actually mean — sampling words from each gave a similar mix of obscure compounds, no clean "place names" / "loanwords" split. | structured but **unexplained** |
| frequency-ish | middle 3 | Within **class 6** it clearly tracks corpus frequency (sorting class-6 words by it reproduces 社會·問題·文化·時間·世界…). But it's **almost only populated for class 6** (~14.7k nonzero in class 6 vs a few hundred–thousand across all of 1–5), so it is *not* a universal frequency field. | real signal **within class 6 only** |
| id / tiebreaker | last 3 | Stable id, ~uniform `000`–`999`, no frequency correlation. | likely, low stakes |

**Unresolved anomaly:** very common words sit at middle-`000`. `韓國` (Korea) is `3000104` — class 3, middle **000** — i.e. our model implies "frequency zero" for an extremely common word, which is clearly wrong. So the middle field is *not* a general frequency, and we don't yet understand why a high-frequency word lands in class 3 with a zero middle. **The leading class digit is doing most of the real work, and we can't name the classes.** Flagged for masoris (see Provenance).

**The `한국 → 寒國` mis-ranking (noted in Goals) is still explained:** `merge.py` sorts on the **raw integer**, so `寒國 (6000096) > 韓國 (3000104)` — it sorts on the leading class digit, ranking 寒國 first. Whatever the classes mean, raw-integer sorting is the wrong key.

**Build note (phase 3) — provisional:** don't sort on the raw number. A safer ranking that doesn't depend on understanding the classes: **rank candidates primarily by single-character frequency from `freq-hanja.txt`** (which *is* plain counts, range ~50–12400, where `韓 11122 ≫ 寒 8018` → correct 韓國), using the class-6 middle field only as a secondary boost for known frequent compounds. Revisit once we have a confirmed spec.

_Caveat: this is reverse-engineered from the data, not documented, and the leading-digit semantics remain unknown. Treat the parsing as provisional until confirmed (ideally by masoris)._

**Provenance (what we could establish):** the frequency data is not libhangul's own — it's an imported, attributed dataset. From libhangul's git/SVN history:

- Source: a hanja **priority/ranking** dataset (`freq_hanja_masoris_20080121.tar.gz`, updated `_20080127`), contributed by **Kim Song-yil ("masoris", masoris@gmail.com)** in **January 2008**, discussed on the libhangul *hangul-hackers* mailing list (posts #276 / #283).
- Adjusted later (commit `b087604`, 2010) to push **KS X 1002** hanja earlier — confirming the field is an explicit *priority* construct, not a raw corpus count.
- The defining sources (the mailing-list posts and the original tarball/README) are **lost**: `lists.kldp.net` was never captured by the Wayback Machine, and KLDP's old SVN/file area is gone. So the exact digit layout above remains *inferred*, not spec-confirmed.
- masoris is still active on GitHub (as of late 2025) with the same email — emailing him is the most likely route to an authoritative format definition, if we ever want to upgrade the interpretation from "inferred" to "confirmed".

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
- **Licensing / attribution:** the bundled data carries third-party licenses we must honour in the distribution. **libhangul** data (`hanja.txt`, the freq/compat tables) is **BSD-3-Clause** (© Choe Hwanjin) — its copyright notice + license text must be included with the shipped extension. **Unihan** (if we add Hanzi/Pinyin enrichment) is under the **Unicode license**, which likewise requires its notice. Plan a `THIRD-PARTY-LICENSES` (or similar) file in the package, and check the BSD-3 terms before reformatting/deriving from the data (notice-retention is the main obligation; both licenses permit redistribution and modification).
