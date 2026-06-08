# Goals

The vast majority of fresh installs of this extension are on **ChromeOS**. That
makes ChromeOS worth treating as a first-class target rather than just another
browser. ChromeOS exposes a real OS-level input-method API
([`chrome.input.ime`](https://developer.chrome.com/docs/extensions/reference/api/input/ime)),
ChromeOS-only and MV3-compatible, which lets an extension act as a genuine system
IME.

**Goal:** on ChromeOS, run as a real OS-level IME so Hangul typing works
**system-wide** — every text field on the device (native UI, launcher/search,
app fields, and all web pages), *including Google Docs and Word for the Web*,
which the content-script approach fundamentally [can't reach](Editor-Support).
Reuse the existing `HangulCompositor` engine. Other platforms keep today's
content-script approach unchanged — **this is purely additive**.

This is the headline win over the web-only version: real IME input is *trusted*
input (it's exactly what the EditContext API consumes), so the canvas-based
editors that ignore our synthetic composition events accept it natively.

# Packaging decision: one build, runtime detection

The first real question is distribution: a **separate ChromeOS extension**, or
**one build** that detects ChromeOS at runtime? **Decision: one build, runtime
capability detection. Do not fork the package.**

Why not a separate extension:

- **You can't serve different packages per-OS from one Web Store listing.** A
  store item is one CRX. "Separate package" really means a *second listing* —
  which fragments reviews, ratings, and the install base (the very ChromeOS
  install base this whole effort is meant to serve).
- **You can't migrate existing ChromeOS users to a new listing.** There's no
  mechanism to move an installed base from listing A to listing B; users would
  have to discover and re-install. Most won't. That abandons the audience we're
  trying to serve better.
- **"Prevent new installs" of the current one isn't a clean lever either** —
  unpublishing hurts non-ChromeOS users and search ranking for no gain.

The only thing a separate extension buys is not shipping the (few KB of) inert
content-script code to ChromeOS users and vice versa. Not worth any of the above.

Why one build works cleanly:

- **`chrome.input.ime` and the `input_components` manifest key are simply
  *ignored* on non-ChromeOS** — they don't error or activate, they're inert. So a
  runtime `if (chrome.input?.ime)` check is all the gating needed.
- **It's purely additive** — same Parcel build, same listing, same
  `HangulCompositor`. We add a second *front-end* onto the shared engine, not a
  second product.
- **It fits the existing per-browser manifest system.** Manifests are already
  generated from `manifest.base.json` by `build-manifest.mjs`. `input_components`
  + the `"input"` permission belong **only in the Chrome target override**, never
  Firefox (`chrome.input.ime` is ChromeOS-only; Firefox has no equivalent). One
  more entry in the target overrides already maintained — no new build target.

So the divergence is a *runtime branch*, not a *packaging* split — and on the
ChromeOS branch most of the content-script machinery stands down (no element
detection, no adapters, no in-page UI).

# User-visible behaviour changes (on ChromeOS, as a system IME)

- **One-time setup is different:** instead of install-and-go, the user adds
  "Korean IME" in ChromeOS Settings → Inputs; it then appears in the input-method
  list.
- **Switching uses the OS, not the extension:** activate via the ChromeOS input
  switcher (globe/Launcher key, Ctrl+Space, or the input indicator in the shelf
  tray) — not the toolbar icon or "press right-Alt to turn on".
- **Works everywhere:** every text field on the device, **including Google Docs
  and Word for the Web** — the editors the web-only version can't touch.
- **Composition looks native:** the in-progress syllable shows as underlined IME
  composition and commits on completion, like the built-in IMEs.
- **right-Alt becomes the Han/Eng toggle *within* the IME** (authentic
  Korean-keyboard behaviour), not an extension on/off switch.
- **The web-only UI goes away on ChromeOS:** the toolbar `a`/`한` icon toggle and
  the on-screen keyboard are the content-script mechanism; with the system IME
  they're redundant and would be hidden/disabled to avoid conflict. (Romanize via
  right-click stays.)
- No candidate window needed for 2-Beolsik Hangul (unlike pinyin/Japanese).
  [Hanja](Hanja-Feature) would be a separate addition.

# Behaviour the app must implement

- **Declare an input method:** manifest `input_components` (id, name, language
  `ko`, layout) + the `"input"` permission (Chrome target override only).
- **Handle the IME engine lifecycle** (in the service worker):
  - `onActivate` / `onDeactivated` — engine enabled/disabled.
  - `onFocus` / `onBlur` — track the active `contextID` (needed to commit text
    into the focused field).
  - `onKeyEvent` — the core loop: per keydown, decide whether it's part of Hangul
    composition; if so consume it (return handled) and update composition;
    otherwise pass through (return not-handled). Must be fast.
  - `onReset` — drop the composition (caret moved, etc.).
- **Drive composition via the API:** `setComposition({contextID, text, cursor})`
  for the in-progress block; `commitText({contextID, text})` to finalize;
  `clearComposition` as needed.
- **Reuse the compositor:** map keys → jamo, feed `HangulCompositor`; on an
  updated block → `setComposition`; on a completed block → `commitText`.
- **Han/Eng mode within the IME:** track Hangul vs Latin; right-Alt toggles it;
  in Latin mode pass keys straight through.
- **Commit boundaries:** commit the current syllable on space/punctuation/non-jamo
  keys, focus loss, or reset — then handle the triggering key.
- **Backspace:** remove the last jamo from the in-progress block (update
  `setComposition`); pass through when not composing. (Shift+Backspace re-edit of
  an *already-committed* block needs surrounding-text APIs — likely deferred.)
- **Platform gating:** on ChromeOS (`chrome.input?.ime` present), stand the
  content-script input path down (in-page IME, icon toggle, OSK) so the two don't
  fight over keystrokes; keep Romanize.
- **Survive the service-worker lifecycle:** register handlers synchronously at SW
  startup and keep IME state resilient so an idle-then-revived worker doesn't
  drop input (see risks).

# Architectural changes

- **A second front-end onto the shared engine.** Today: `HangulCompositor`
  (pure) ← driven by `HangulImeController` in the *content script*, delivering
  text via `CompositionAdapter` (DOM). New: a `chrome.input.ime` engine running
  in the *service worker*, driven by IME events, delivering via
  `setComposition`/`commitText`. Both share `HangulCompositor` and the jamo key
  map; they differ only in event source and text sink.
  - New module (e.g. `src/chromeos-ime/`) with an `ImeEngine` — the OS-surface
    analogue of `HangulImeController`: wires the `chrome.input.ime` handlers,
    holds per-`contextID` composition + Han/Eng state, calls the compositor,
    commits text.
  - The `CompositionAdapter` (DOM-editor) abstraction does **not** apply here —
    the OS IME is a different, non-DOM sink. Don't force-fit it.
- **Share the jamo key map.** `keyMap`/`KeyCode` need to be importable by the IME
  path without pulling in a content-script dependency — keep them in a neutral
  home (`src/keyboard/` / `src/composition/`) so both front-ends import them
  freely.
- **Service-worker entry:** if `chrome.input?.ime`, register the engine handlers
  synchronously at top level (MV3 listener rule). Inert on other platforms.
- **Manifest:** add `input_components` + `"input"` in the Chrome override only.
  (Spike: confirm this adds no permission warning / listing change for
  non-ChromeOS users.)
- **Content-script gating:** detect ChromeOS and disable the content-script input
  path + action toggle + OSK there.
- **Tests:** unit-test the new engine by mocking `chrome.input.ime` (jamo
  feeding, commit boundaries, mode toggle). `HangulCompositor` is already
  covered. No new build target — same Parcel webextension build, manifest just
  gains the IME keys.

# Open questions / risks

Resolve these before or during a spike. The first three are worth spiking
**before** committing to the work.

1. **MV3 service-worker lifecycle — the main technical risk.** 🔴 When the worker
   idles, IME input can bypass the engine and go straight to the app. IMEs are
   stateful and latency-sensitive → need a keepalive / fast-revive strategy.
   Validate this early; it's the thing most likely to make-or-break the feature.
2. **Key routing:** does ChromeOS route keys to the active IME *before* the
   page's content script sees them (no conflict), or do both fire? Determines
   whether we must hard-disable the content-script path on ChromeOS or it's
   naturally inert. Spike this.
3. **Manifest side-effects on other platforms:** does adding `input_components` +
   `"input"` change the listing or throw a permission warning for non-ChromeOS
   users? Expectation is no, but verify on a real Windows/Mac install before
   committing — it's the one finding that could reopen the packaging decision.
   (Mitigation if it does: keep the IME keys in the Chrome override only and
   confirm the warning doesn't surface cross-platform.)
4. **ChromeOS already ships a built-in Korean IME.** Confirm the value-add
   *before* investing — most likely **managed/school devices where users can't
   add OS input methods**, or matching this extension's specific layout/behaviour.
   Worth checking what's actually driving the ChromeOS install base (stats tell us
   *that* they use it, not *why*).
5. **Deprecation risk:** `chrome.input.ime` was nearly removed in 2023
   (reversed); alive and documented now, with no replacement — but Google is
   ambivalent about it.

---

_Status: design draft, for discussion. Suggested phasing: spike risks #1–#3
first, then build the `ImeEngine` front-end behind the existing feature-flag
pattern, ship dark until solid._
