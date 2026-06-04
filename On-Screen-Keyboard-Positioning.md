# On-Screen Keyboard Positioning

Design notes for how the floating on-screen keyboard (OSK) is positioned, what is wrong with it today, and the directions we want to take it.

## Background

The OSK is a floating Korean keyboard rendered by the content script in the top window. You can click its keys to type, click 한/영 to switch modes, and drag it around. Today its positioning behaves like this:

- It always starts at the bottom-right of the viewport.
- It can be dragged anywhere on screen.
- Once moved, it anchors itself to a corner based on which quadrant its centre is in. Drag it to the bottom-left and it stays bottom-left when the window is resized, and so on.
- None of this is stored - every page load starts fresh at bottom-right.

### How it actually works (for reference)

- Fixed 480px wide (set inline, overriding the responsive CSS), `position: fixed`, max z-index.
- Dragging is by grabbing the keyboard body or the gaps between keys (`.row`), using mouse events only.
- The corner anchoring is done with CSS edge offsets (`right`/`bottom` or `left`/`top`), which is why it sticks to its corner when the window is resized.

## Problems

1. **It covers content.** As a fixed overlay it sits on top of the page, including - in the worst case - the very field you are typing into (chat boxes, search bars and comment fields all live where the OSK likes to sit). You have to drag it out of the way.
2. **Position is not remembered.** Every page load resets it to bottom-right, so any adjustment you make is thrown away.
3. **It can end up off-screen on resize (bug).** There is no resize listener. The CSS edge-anchoring keeps it glued to its corner, but the clamp-to-viewport logic never re-runs, so shrinking the window can push it partly or fully off-screen with no way back except toggling it off and on.
4. **Not responsive.** The fixed 480px is too wide on narrow windows (it overflows) and small on large / hi-dpi screens. No scaling or size option.
5. **No real drag handle.** You move it by grabbing the empty gaps between keys, which is undiscoverable and causes accidental drags when you miss a key. There is also nowhere to hang buttons.
6. **Mouse-only dragging.** No pointer/touch events, so it cannot be repositioned by touch.
7. **Accessibility gaps.** No keyboard way to move it; no ARIA.

## Guiding principle: good defaults, optional depth

We are wary of settings overload. The aim is for the default behaviour to be good enough that most people never open a setting, while anyone who does want to change the behaviour finds a flexible option waiting. So: sensible defaults first, and expose flexibility progressively rather than putting every knob in front of everyone.

## Goals

- Remember where the user put the keyboard.
- Stop it covering the thing the user is actually working on.
- Fix the off-screen-on-resize bug.
- Make it easy to get the keyboard out of the way.

## Non-goals (for now)

- **Touch / tablet support.** Using this on a tablet is a genuinely interesting idea and worth keeping in mind, but the current focus is the PC/Mac experience. Touch dragging and tablet ergonomics come later.
- **A dock that reserves page space.** See below - this is experimental and deliberately last.
- **Viewport-responsive sizing.** The keyboard should not auto-scale with the browser window - the screen's DPI does not change when the window does. Manual resizing to an explicit width is in scope instead (proposed work #4 below).
- **Deep accessibility work.** Noted, later.

## Proposed work

### 1. Re-clamp on resize (bug fix)

_Tracked in [#73](https://github.com/vmcnabb/korean-ime/issues/73)._

Add a `resize` / `visualViewport` listener that re-runs the placement/clamp logic so the keyboard can never be stranded off-screen. Small; do first.

Follow-on: make the resolved anchor visible (_tracked in [#79](https://github.com/vmcnabb/korean-ime/issues/79)_). Because the keyboard anchors to two viewport edges, once re-clamping preserves that anchor we should show which edges are active. The most literal treatment is a pair of dotted guides from the keyboard midpoints to the anchored edges: for example, bottom-right would show one guide from the bottom midpoint to the bottom edge of the viewport and another from the right midpoint to the right edge. If full guides feel too busy, lighter alternatives include showing them only while dragging and briefly after drop / re-clamp, highlighting the active edges instead of drawing full connectors, adding a small corner badge in the OSK header, or using short connector ticks rather than full-length lines.

### 2. Persist the position - per-site, per-device

_Tracked in [#74](https://github.com/vmcnabb/korean-ime/issues/74)._

Remember the keyboard's anchor (corner + offset) and restore it when the keyboard is shown.

- **Per-site.** Position should be remembered separately for each site. A position that makes sense on one site (clear of its content) is wrong on another, so a single global position is not enough. Key it by site.
- **Per-device, not synced.** Store this in `chrome.storage.local`, not `sync`. A pixel position is meaningful only on the screen it was set on; syncing it to a device with a different resolution would be wrong.
- **Default** stays bottom-right (today's behaviour), used until the user moves the keyboard on that site.

**What counts as a site.** The key is the lowercased `location.hostname` with a single leading `www.` removed; scheme and port are ignored. So `https://www.example.com` and `http://example.com` share one position, while each subdomain (`mail.example.com`, `docs.example.com`) is its own site - subdomains are usually different apps with different layouts, so they should each remember their own spot. This is deliberately *finer* than the browser's own security notion of a site (scheme + registrable domain / eTLD+1), which would wrongly lump subdomains together.

The heuristic is safe precisely because the stakes are tiny: if it guesses "same site" wrongly, the worst case is the keyboard reappearing in an unexpected spot - a one-drag fix - so a cheap rule that nails the common apex-vs-`www` case is good enough. Knowingly-accepted edges: other aliases (`m.`, `www2.`) are left distinct (impractical to know per site), and `localhost:3000` vs `:8080` collapse together (include the port later if local dev ever needs it). This stays an under-the-hood rule with no setting attached. New sites simply start at the default (bottom-right) until moved - there is no inherited custom global position.

**Permissions: per-site is free.** Keying by site needs no new permissions on Chrome or Firefox, provided the hostname is read in the content script (`location.hostname` / `location.origin`) - that is plain page JavaScript, not a permissioned API, and the content script already runs on every site. Storage is already covered by the existing `storage` permission, so there is no new install/upgrade warning and existing users are not re-prompted; per-site therefore costs exactly the same (nothing) as a single global position. The thing to avoid is reading the URL from the service worker via the `tabs` API (`tab.url` / `tab.pendingUrl`), which is gated behind the `tabs` permission - so do the keying in the content script, where the OSK already lives. (Entries are a few numbers each, so `unlimitedStorage` is not needed, and because the data stays in `storage.local` and never leaves the device it does not change the Web Store / AMO data-collection answers.)

### 3. Add a header / handle with collapse and close

_Tracked in [#75](https://github.com/vmcnabb/korean-ime/issues/75)._

Give the keyboard a small header bar that:

- acts as an explicit, discoverable drag handle (fixing the "grab the gaps between keys" problem and accidental drags), and
- hosts a **collapse / minimise** control (shrink to a small pill when not in use) and a **close** control.

This alone turns "it is in my way" into a one-click action instead of a drag, and gives us somewhere to put a future dock toggle. It needs no settings and fits how the OSK already works, which is why it comes before the content-avoidance work below.

### 4. Resize the keyboard manually

_Tracked in [#76](https://github.com/vmcnabb/korean-ime/issues/76)._

Let the user set the keyboard's size by dragging a resize handle, **keeping its aspect ratio**. The keys are square and derived from the width (see the SCSS), so resizing by width and letting the height follow preserves the whole layout.

The size is an **explicit width, not viewport-responsive.** The keyboard should *not* auto-scale when the browser window is resized: resizing a window does not change the screen's DPI, so the keyboard's physical size should be a deliberate choice, not a function of the window. This is the answer to problem #4 (the fixed 480px and "no size option") - the fix is a user-set size, not responsiveness.

- Default width stays 480px (today's size).
- Remember the chosen size alongside the position (#74). Size reads more as a device-level ergonomic preference than a per-site one - the same comfortable size suits every site on a given screen - so it most likely wants to be **global (per-device)** even though position is per-site. Worth confirming.
- Apply a sensible min/max, and keep the keyboard clamped on-screen (#73) after a resize.

### 5. Keep clear of what the user is working on

This is the heart of the "it covers content" problem, and unlike docking it works on every site.

- When the keyboard would overlap the **focused element**, move it clear of that element. When the element is large (a big editor or textarea), avoid the **caret** rather than the whole element.
- **Direction is a personal, context-dependent choice, so it must be an option.** Concretely: when writing code comments you are often reading the code *below* the cursor, so anything that pops up below the caret (the OSK - but also editor autocomplete) covers exactly what you are looking at, annoying enough that you end up hammering ESC to dismiss autocompletes. Defaulting the OSK to *above* would just hit the symmetric problem for people who read what is above the caret. So give a preference: keep clear above vs below the caret (and possibly an "auto - whichever side has more room" choice).

### 6. Docking that reserves space (experimental, last)

A true dock would pin the keyboard to an edge and reserve space for it by padding the document so page content reflows out from under it.

This is deliberately last and clearly experimental. Reserving space by framing/padding the top document fixes the overlap cleanly on many sites but will break others - sites that find and manipulate the top frame, or that rely on `100vh` / their own fixed footers. So it ships opt-in, labelled experimental, after everything above.

## Suggested sequencing

1. Re-clamp on resize (small bug fix).
2. Persist position (per-site, `storage.local`).
3. Header / handle with collapse + close.
4. Manual resize (fixed aspect ratio, explicit width).
5. Keep clear of the focused element / caret, with the above/below option.
6. Later: docking experiment; touch / pointer + tablet; accessibility.

Roughly ordered by value for effort: 1 -> 2 -> 3 -> 4 -> 5, with 6 as follow-ups once those land.

## Open questions

- Default avoidance direction: below, above, or auto?
- Should the collapsed / closed state also persist (per-site)?
- Interaction with "share across tabs" - position is per-site and per-device, so probably independent of that setting, but worth confirming.
