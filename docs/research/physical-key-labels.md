# Showing physical-key shortcuts on the user's keyboard layout

Research for [#5](https://github.com/e-serebriakov/excalidraw/issues/5), a child of the map [#2](https://github.com/e-serebriakov/excalidraw/issues/2) (ergonomic tool shortcuts: one-hand keymap presets and custom keymaps).

**Question.** Presets will match tool shortcuts by physical key (`KeyboardEvent.code`, for example `KeyQ`). How do we show the character printed on the user's own keyboard for that key in tooltips, badges and the help dialog, on AZERTY, QWERTZ, Dvorak, Colemak and non-Latin layouts?

Researched 2026-12-26. Claims marked **(unverified)** could not be traced to a primary source.

## TL;DR

- `navigator.keyboard.getLayoutMap()` is the only platform API for this. It ships **only in Chromium** (Chrome 69+, Edge 79+, Opera). Firefox and Safari don't have it, and Mozilla's standards position is **negative**. Plan on the fallback being the common case, not an edge case.
- The API is **secure-context only**. It works in the top-level document and in same-origin iframes. A **cross-origin iframe needs `allow="keyboard-map"`** on the `<iframe>`, which the embedding site controls, not us.
- It returns the **first ASCII-capable layout**, not necessarily the active one. A Russian user with `ru` and `us` installed gets the US map. For shortcut labels that is usually what we want, because such keyboards print both scripts.
- It can **resolve with an empty map** (Chrome on Android, and any platform without a layout engine). Treat an empty map like a missing API.
- **No change event.** The spec's `layoutchange` event is not implemented in Chromium. Chromium builds the map fresh on every call, so call it again on `window` `focus` (and optionally on `keydown`) to pick up a mid-session switch.
- Real apps fall back in three ways: keep the US QWERTY label (most games, Google Docs), offer a **manual layout picker** (Figma: 15 layouts; VS Code: `keyboard.layout` setting), or **learn the label from the user's own keypresses**, because every `keydown` carries both `code` and `key` (VS Code web, several open-source games).

## 1. The API: `navigator.keyboard.getLayoutMap()`

### Spec status

- Defined by the [Keyboard Map](https://wicg.github.io/keyboard-map/) spec, a WICG **Draft Community Group Report** dated 17 June 2022. The spec says it is "not a W3C Standard nor is it on the W3C Standards Track".
- It returns a `Promise<KeyboardLayoutMap>`, a read-only map-like object from `code` strings (`"KeyW"`) to the unmodified key value (`"z"` on AZERTY). Only the "Writing System Keys" are included: letters, digits and punctuation, not modifiers, arrows or F-keys. Dead keys are replaced by their standalone character. ([spec, getLayoutMap algorithm](https://wicg.github.io/keyboard-map/))
- **Which layout.** The spec uses "the highest priority ASCII-capable keyboard layout", or the highest priority layout if none is ASCII-capable. The spec names this as a fingerprinting mitigation. ([spec](https://wicg.github.io/keyboard-map/))
- MDN marks it **Experimental**, **Secure context** and **Limited availability, not Baseline**. The only documented exception is a `SecurityError` "if the call is blocked by a permission policy". ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Keyboard/getLayoutMap))

### Browser support

From [MDN browser-compat-data `api/Keyboard.json`](https://github.com/mdn/browser-compat-data/blob/main/api/Keyboard.json), fetched 2026-12-26:

| Browser | `Keyboard` | `getLayoutMap` |
|---|---|---|
| Chrome desktop | 68 | 69 |
| Chrome Android, Edge, Opera, Samsung Internet, WebView | mirror Chrome | mirror Chrome |
| Firefox (desktop and Android) | no | no |
| Safari (macOS and iOS) | no | no |

BCD flags the feature `experimental: true`. BCD has **no entry** for a `layoutchange` event and **no entry** for the `keyboard-map` Permissions-Policy directive.

The [web-features explorer](https://web-platform-dx.github.io/web-features-explorer/features/keyboard-map/) says the feature has a negative standards position from at least one vendor, so it is "very unlikely to ever become Baseline in its current form".

### Standards positions

- **Mozilla: negative.** [mozilla/standards-positions#300](https://github.com/mozilla/standards-positions/issues/300) is closed with the label `position: negative`; the Bugzilla bug is [1469017](https://bugzilla.mozilla.org/show_bug.cgi?id=1469017). The reasons in the thread:
  - The map is a strong **fingerprinting** source for users of uncommon layouts (Masayuki Nakano).
  - It turns a fingerprinting vector that needs user interaction (reading `key` and `code` from real keypresses) into one that doesn't (dbaron).
  - Henri Sivonen suggests that a JS library could instead ask for two keypresses (the keys below "1" and below "6") to tell QWERTY, AZERTY, QWERTZ and the main non-Latin layouts apart.
- **WebKit: no formal position.** A search of [WebKit/standards-positions](https://github.com/WebKit/standards-positions) for "keyboard map", "getLayoutMap" and "keyboard" finds only Keyboard Lock issues. In the Mozilla thread, Masayuki wrote that "Apple has already refused". **(unverified: there is no Apple primary source for that.)**
- **Chromium:** shipped. Its blink-dev intent threads were not read for this note.

## 2. Constraints: secure context, iframes, permissions policy

### Secure context

`Keyboard` and `KeyboardLayoutMap` are `[SecureContext]` in Blink's IDL ([keyboard.idl](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/modules/keyboard/keyboard.idl)). Over plain `http:` (other than `localhost`), `navigator.keyboard` is `undefined`.

### Iframes and the `keyboard-map` permissions policy

- **Spec.** The policy-controlled feature is `keyboard-map` with default allowlist `"self"`. If the document is not "allowed to use" it, the promise rejects with `SecurityError`. ([spec](https://wicg.github.io/keyboard-map/))
- **Chromium enforcement**, from [`KeyboardLockServiceImpl::GetKeyboardLayoutMap`](https://chromium.googlesource.com/chromium/src/+/main/content/browser/keyboard_lock/keyboard_lock_service_impl.cc):

  ```cpp
  // The keyboard layout map is only accessible from the outermost main frame or
  // with the permission policy enabled.
  if (frame_host_impl.GetParentOrOuterDocument() &&
      !frame_host_impl.IsFeatureEnabled(...kKeyboardMap)) { → kDenied
  ```

  A denied call rejects with `SecurityError`: "getLayoutMap() must be called from a top-level browsing context or allowed by the permission policy." ([keyboard_layout.cc](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/modules/keyboard/keyboard_layout.cc))
- `keyboard-map` uses Chromium's default `EnableForSelf` ([permissions_policy_features.json5](https://chromium.googlesource.com/chromium/src/+/main/services/network/public/cpp/permissions_policy/permissions_policy_features.json5)). In practice:
  - **Top-level document:** always allowed. Chromium skips the policy check for the main frame, so even `Permissions-Policy: keyboard-map=()` doesn't block it there. The spec gap is open as [WICG/keyboard-map#44](https://github.com/WICG/keyboard-map/issues/44).
  - **Same-origin iframe:** allowed by default.
  - **Cross-origin iframe:** rejected unless the embedder writes `<iframe allow="keyboard-map">`. The embedder can also be blocked by its own header.
- **Since when.** The [W3C permissions-policy features list](https://github.com/w3c/webappsec-permissions-policy/blob/main/features.md) lists `keyboard-map` as shipped in Chrome 97. Before that, Chromium allowed only top-level frames, per the Chromium CL "Add keyboard-map to the feature policy". The WPT tests `keyboard-map/navigator-keyboard-map-allowed-from-iframe.https.html` and related tests cover the blocked, allowed and cross-origin cases.
- **What this means for Excalidraw:**
  - `@excalidraw/excalidraw` runs inside the host page's frame. If the host page is top-level, the API works on Chromium.
  - When excalidraw.com, or any host app, is embedded cross-origin (Notion-style embeds, CMS widgets, Obsidian-like webviews), the call **rejects** unless the outer page opted in. We can't control that, so the code must catch the rejection and fall back silently.
  - VS Code's comment on the same `try/catch` says it directly: "getLayoutMap can throw if invoked from a nested browsing context" ([keyboardLayoutService.ts](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/services/keybinding/browser/keyboardLayoutService.ts)).

### Platform coverage inside Chromium

All from Chromium source:

| Platform | Behaviour | Source |
|---|---|---|
| Windows | Enumerates `GetKeyboardLayoutList`, puts the **current** layout (`GetKeyboardLayout(0)`) first, returns the first ASCII-capable one | [dom_keyboard_layout_map_win.cc](https://chromium.googlesource.com/chromium/src/+/main/ui/events/keycodes/dom/dom_keyboard_layout_map_win.cc) |
| macOS | Uses `TISCopyCurrentASCIICapableKeyboardLayoutInputSource()`, the current ASCII-capable input source | [dom_keyboard_layout_map_mac.mm](https://chromium.googlesource.com/chromium/src/+/main/ui/events/keycodes/dom/dom_keyboard_layout_map_mac.mm) |
| Linux / ChromeOS (Ozone) | Uses the XKB keymap's layouts in index order, first ASCII-capable | [dom_keyboard_layout_map_ozone.cc](https://chromium.googlesource.com/chromium/src/+/main/ui/events/keycodes/dom/dom_keyboard_layout_map_ozone.cc), [xkb_keyboard_layout_engine.cc](https://chromium.googlesource.com/chromium/src/+/main/ui/events/ozone/layout/xkb/xkb_keyboard_layout_engine.cc) |
| Android | `RenderWidgetHostViewBase::GetKeyboardLayoutMap()` is `NOTIMPLEMENTED_LOG_ONCE()`; the promise **resolves with an empty map** | [render_widget_host_view_base.cc](https://chromium.googlesource.com/chromium/src/+/main/content/browser/renderer_host/render_widget_host_view_base.cc) |

The shared builder ([dom_keyboard_layout_map_base.cc](https://chromium.googlesource.com/chromium/src/+/main/ui/events/keycodes/dom/dom_keyboard_layout_map_base.cc)) returns `{}` when the platform reports no layouts.

**Feature-detect on content, not only on presence:** `map.size === 0` means "no data".

### What the map gives for each layout family

This is inferred from the algorithm above and was not tested on real hardware for this note.

| Layout | `map.get("KeyQ")` / `get("KeyW")` / `get("KeyZ")` | Notes |
|---|---|---|
| US QWERTY | `q` / `w` / `z` | |
| French AZERTY | `a` / `z` / `w` | |
| German QWERTZ | `q` / `w` / `y` | |
| Dvorak | `'` / `,` / `;` | punctuation labels; badge must handle non-letters |
| Colemak | `q` / `w` / `z` (`KeyE` gives `f`) | |
| Russian + US installed | US letters | first ASCII-capable layout wins |
| Only a non-ASCII layout installed | that layout's characters (for example Cyrillic) | spec fallback: highest-priority layout |

Values are lowercase, unshifted characters. Uppercase them for display.

## 3. Does the map update when the OS layout changes mid-session?

- **Spec:** yes, through an event. "When the user agent detects that the current keyboard layout has changed, then it MUST fire a `layoutchange` event". If the change happened while the browser was in the background, the event fires on regaining focus. ([spec](https://wicg.github.io/keyboard-map/))
- **Chromium: no event.** Blink's `Keyboard` interface is not an `EventTarget` and has no `onlayoutchange` ([keyboard.idl](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/modules/keyboard/keyboard.idl)). BCD has no entry for it. VS Code feature-detects `navigator.keyboard.addEventListener` before subscribing, so its listener never attaches in today's Chromium. That is inferred from the IDL.
- **Chromium does build a fresh map on each call.** The browser-side handler calls `GetPage().GetKeyboardLayoutMap()`, which on Aura and Mac calls `ui::GenerateDomKeyboardLayoutMap()` directly, with no cache ([window_tree_host_platform.cc](https://chromium.googlesource.com/chromium/src/+/main/ui/aura/window_tree_host_platform.cc), [render_widget_host_view_mac.mm](https://chromium.googlesource.com/chromium/src/+/main/content/browser/renderer_host/render_widget_host_view_mac.mm)). Calling `getLayoutMap()` again after a switch returns the new layout.
  - **Exception:** both the old and the new layout must be ASCII-capable. Switching from `us` to `ru` does not change the result.
- **Recommendation:**
  - Call `getLayoutMap()` again on `window` `focus` and when the help dialog or a tooltip opens. The call is cheap and builds about 50 entries.
  - Optionally also call it on `keydown` when `event.key` disagrees with the cached map for `event.code`. VS Code does this check (`_validateCurrentKeyboardMapping`).

## 4. How real web apps label keys when the API is missing

### VS Code for the Web: API, then learning from keypresses, then a manual setting

Source: [keyboardLayoutService.ts](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/services/keybinding/browser/keyboardLayoutService.ts).

- **API first.** It calls `navigator.keyboard.getLayoutMap()` when `navigator.keyboard` exists, inside `try/catch`. On failure it sets `keyboardLayoutMapAllowed = false`.
- **Learning from keypresses.** It ships per-platform layout tables: 48 files in [`browser/keyboardLayouts/`](https://github.com/microsoft/vscode/tree/main/src/vs/workbench/services/keybinding/browser/keyboardLayouts). On each unmodified `keydown` it records `{[event.code]: event.key}` and scores it against the known layouts (`getMatchedKeymapInfo`), keeping an MRU list. It skips `key === 'Dead'` and IME composition. When `event.key` contradicts the active layout, it switches to the best match.
- **Manual override.** The `keyboard.layout` setting (`"autodetect"` or a layout id), plus a user-supplied keyboard layout file.
- **Last resort.** `keyboard.dispatch: keyCode` gives a fallback mapper that ignores layout.

### Figma: manual layout picker with a mismatch notice

- **Setting.** Help → Keyboard shortcuts → **Layout** tab, or Preferences → Keyboard layout. It offers 15 layouts plus "Generic" (US): Chinese (Pinyin), Danish, Finnish, French AZERTY, German QWERTZ, Italian, Japanese (Kana), Korean, Norwegian, Portuguese, Spanish, Spanish (LATAM), Swedish, U.K. (Mac/PC), U.S. QWERTY/Generic. The help article says: "When possible, Figma will notify you of a mismatch between your system keyboard and your keyboard layout in Figma." ([Figma help](https://help.figma.com/hc/en-us/articles/5665442977431-Select-keyboard-layout))
- **Engineering blog** ([Behind the scenes: international keyboard shortcuts](https://www.figma.com/blog/behind-the-scenes-international-keyboard-shortcuts/)):
  - The desktop app reads the OS layout name.
  - In browsers, "the best we could do was make guesses based on heuristics involving the experimental Keyboard API", and "there are several layouts that we cannot detect at all via this method".
  - They logged more than 2.5k distinct layouts in 30 days.
  - They **dropped auto-switching** to the OS layout because "at best, it would alert people when they switch keyboard layouts, and at worst, cause unintended changes to their settings", since people switch OS layouts mid-session.
- **Caveat:** Figma remaps the *shortcuts themselves* per layout, which is a character-based model. It does not relabel physical keys. The detection lessons still apply.

### Google Docs: no relabelling

- The [shortcut help](https://support.google.com/docs/answer/179738) notes that some shortcuts "might not work for all languages or keyboards".
- The [screen-reader help](https://support.google.com/docs/answer/1632201) tells Windows users on non-US layouts to switch to the US English layout temporarily, because Ctrl+Alt is treated as AltGr.
- Google publishes no per-layout label mapping. A forum claim that Docs uses legacy `keyCode` matching is **(unverified)**.

### Browser games and small apps

Primary-source quality varies; these are individual GitHub projects found by search and not read in depth, so treat them as **(unverified)** examples. The common pattern is: match by `event.code`, label with `getLayoutMap()` on Chromium, otherwise either show US QWERTY labels or learn `code → key` from keypresses.

- [DoomR.js#21](https://github.com/1pizzateam/DoomR.js/issues/21): learns from keypresses, with preset tables for QWERTY, AZERTY, QWERTZ and Dvorak.
- [archer-game#48](https://github.com/tehZevo/archer-game/pull/48): keeps QWERTY labels on Firefox and Safari.
- [OpenFrontIO#5568](https://github.com/openfrontio/OpenFrontIO/pull/5568): mapped labels when available, otherwise the existing formatting.
- [taildefense#96](https://github.com/hatspencer/taildefense/pull/96): API, otherwise learned from presses.

## 5. Implications for Excalidraw (proposal, not a decision)

Today, [`matchKey`](../../packages/common/src/keys.ts) matches on `event.key` when it is Latin and falls back to `event.code` otherwise. Nothing in the repo calls `getLayoutMap` yet. A label resolver for `code`-based presets could resolve each `code` in this order:

1. **Learned map.** `code → key` pairs seen in this session from unmodified `keydown` events, skipping `key === "Dead"` and `isComposing`. This works in every browser and every iframe, and it is always the *active* layout. Excalidraw already listens to `keydown` on the canvas, so this costs one map write per keypress.
2. **`getLayoutMap()`.**
   - Only if `navigator.keyboard?.getLayoutMap` exists.
   - Wrap it in `try/catch` and treat a rejection as missing.
   - Use it only if the result is non-empty.
   - Re-query on `window` `focus` and when the help dialog opens.
3. **US QWERTY label** derived from the `code` (`KeyQ` → `Q`, `Digit1` → `1`, `Semicolon` → `;`). This is what Firefox and Safari users see until they press the key once.
4. **Optional:** a manual layout picker, as in Figma and VS Code, only if 1 to 3 prove insufficient. YAGNI for the first cut.

Display rules:

- Uppercase single letters.
- Render punctuation (Dvorak) and non-Latin glyphs as they are.
- Keep the tooltip accessible, for example `aria-label="Shortcut: A (physical key Q on US layout)"` or similar. Exact wording is for the design issue.

Open risks:

- On Firefox and Safari, labels are QWERTY until the user has pressed the key. An AZERTY user sees "Q" on a key printed "A". That is a known and accepted trade-off in the apps surveyed. Option 1 fixes it after first use.
- The fingerprinting concern is Mozilla's reason for rejecting the API. Our use is local-only: labels are never sent anywhere. That is worth stating if a privacy review comes up.

## Sources

Primary:

- WICG Keyboard Map spec: https://wicg.github.io/keyboard-map/
- MDN `Keyboard.getLayoutMap()`: https://developer.mozilla.org/en-US/docs/Web/API/Keyboard/getLayoutMap
- MDN BCD `api/Keyboard.json`: https://github.com/mdn/browser-compat-data/blob/main/api/Keyboard.json
- Mozilla standards position #300: https://github.com/mozilla/standards-positions/issues/300
- WebKit standards positions (no entry): https://github.com/WebKit/standards-positions
- WICG/keyboard-map#44 (top-level policy gap): https://github.com/WICG/keyboard-map/issues/44
- W3C permissions-policy features list: https://github.com/w3c/webappsec-permissions-policy/blob/main/features.md
- Chromium sources, linked inline above (`keyboard.idl`, `keyboard_layout.cc`, `keyboard_lock_service_impl.cc`, `permissions_policy_features.json5`, `dom_keyboard_layout_map_*`)
- VS Code `keyboardLayoutService.ts`: https://github.com/microsoft/vscode/blob/main/src/vs/workbench/services/keybinding/browser/keyboardLayoutService.ts
- Figma help: https://help.figma.com/hc/en-us/articles/5665442977431-Select-keyboard-layout
- Figma engineering blog: https://www.figma.com/blog/behind-the-scenes-international-keyboard-shortcuts/
- Google Docs help: https://support.google.com/docs/answer/179738, https://support.google.com/docs/answer/1632201

Secondary (examples only): the game repositories linked in section 4, and https://web-platform-dx.github.io/web-features-explorer/features/keyboard-map/
