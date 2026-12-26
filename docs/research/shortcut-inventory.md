# Inventory of bare-key and Shift-key shortcuts

Every keyboard shortcut in the editor that fires with **no modifier** or **Shift only**, as of `c2afe49b` on `master`.
Ctrl/Cmd and Alt shortcuts are left out. They are listed only where they share a key with a bare or Shift shortcut.

**Matching**

- `key`: `event.key`. Follows the keyboard layout. Excalidraw corrects letters for CapsLock (`App.tsx` `onKeyDown` Proxy).
- `key→code`: `matchKey()` in `packages/common/src/keys.ts`. Uses `event.key` on Latin layouts and falls back to `event.code` on non-Latin layouts.
- `code`: `event.code`. Physical key position.

**Paths**: `Tools.tsx` is `packages/excalidraw/components/Tools.tsx`, `App.tsx` is `packages/excalidraw/components/App.tsx`, and `actions/` is `packages/excalidraw/actions/`.

## 1. Tool shortcuts (`TOOLS`, matched by `findShapeByKey`)

They run only after every action `keyTest` has failed (see [Precedence](#5-precedence-in-apponkeydown)). They are blocked while Ctrl, Alt or Meta is held, or while you draw, drag or marquee-select.

| Key | Mod | Tool | Notes | Match |
|---|---|---|---|---|
| H | none | hand | toggle: press again to go back to the previous tool. Works in view mode | key |
| V / 1 | none | selection | activates `preferredSelectionTool` (selection or lasso). From laser, goes back to the preferred selection tool | key |
| R / 2 | none | rectangle | | key |
| D / 3 | none | diamond | | key |
| O / 4 | none | ellipse | | key |
| A / 5 | none | arrow | pressing again while the arrow tool is active cycles sharp → round → elbow (cursor hint) | key |
| L / 6 | none | line | | key |
| P, X / 7 | none | freedraw | two letter keys | key |
| T / 8 | none | text | | key |
| N | none | stickynote | no number key | key |
| 9 | none | image | number key only | key |
| E / 0 | none | eraser | toggle | key |
| F | none | frame | | key |
| X | **Shift** | autoshape | the only Shift-bound tool. Bare X is freedraw | key |
| K | none | laser | works in view mode | key |
| B | none | bucketfill | pressing again while bucketfill is active cycles the background color | key |
| — | — | embeddable, lasso | no key. Lasso is reached through V when it's the preferred selection tool | — |

## 2. Action shortcuts: bare key

| Key | Action | Condition | Defined in | Match |
|---|---|---|---|---|
| Q | toggle tool lock | in the tool branch, after `findShapeByKey` finds no tool | `App.tsx` `onKeyDown` | key |
| W | toggle wrap (`toggleWrap`) | something is selected. Otherwise W does nothing | `actions/actionToggleWrap.ts` | key→code |
| G | open background color popup | the active tool, or a selected element, has a background. Returns early if the selection tool is active with nothing selected | `App.tsx` | key |
| S | open stroke color popup | something is selected, or a non-selection tool is active | `App.tsx` | key |
| I | eyedropper (background) | always. **No modifier guard**, so Ctrl+I also triggers it | `App.tsx` (eye dropper block) | key |
| ? | help dialog | handled twice: `App.tsx` and `actions/actionMenu.ts` `toggleShortcuts`. US layout needs Shift | key |
| Space (hold) | pan | no pointers down. Cursor changes to grab | `App.tsx` `onKeyDown` / `onKeyUp` | key |
| Escape | deselect / back to the preferred selection tool / leave group or linear selection / close embeddable | see `actionDeselect.ts`. Also see §4 | `actions/actionDeselect.ts` | key |
| Escape | finalize the linear element being drawn or edited | `multiElement` or `selectedLinearElement.isEditing` | `actions/actionFinalize.tsx` | key |
| Escape | back to selection in view mode | `appState.viewModeEnabled` and not forced by the prop | `App.tsx` | key |
| Enter | finalize the multi-point line or arrow being drawn | `multiElement !== null` | `actions/actionFinalize.tsx` | key |
| Enter | edit the selected element: line → linear editor, text or container → text editing, frame → rename, image → crop | exactly 1 element selected. Arrows need Ctrl+Enter | `App.tsx` | key |
| Delete / Backspace | delete selected | not with Ctrl (Ctrl+Delete clears the canvas) | `actions/actionDeleteSelected.tsx` | key |
| Arrow keys | nudge selection by 1 px, or by grid size when the grid is on | | `App.tsx` | key |
| Tab | convert element type: open panel / next type | canvas container focused | `App.tsx` | key |
| PageUp / PageDown | scroll the canvas one page vertically | also in non-interactive navigation mode | `App.tsx` `maybeHandlePageScrollKeyDown` | key |

## 3. Action shortcuts: Shift + key

| Key | Action | Condition | Defined in | Match |
|---|---|---|---|---|
| Shift+H | flip horizontal | | `actions/actionFlip.ts` | code |
| Shift+V | flip vertical | not with Ctrl | `actions/actionFlip.ts` | code |
| Shift+F | open font family popup | text tool active, or a text or labeled element selected | `App.tsx` | key |
| Shift+S | eyedropper (stroke) | | `App.tsx` | key |
| Shift+G | eyedropper (background) | | `App.tsx` | key |
| Shift+1 | zoom to fit all | | `actions/actionCanvas.tsx` | code |
| Shift+2 | zoom to fit selection in viewport | | `actions/actionCanvas.tsx` | code |
| Shift+3 | zoom to fit selection | | `actions/actionCanvas.tsx` | code |
| Shift+= / Shift+Numpad+ | zoom in | **undocumented**. The keyTest accepts Ctrl **or** Shift | `actions/actionCanvas.tsx` | code |
| Shift+- / Shift+Numpad− | zoom out | **undocumented**, same as above | `actions/actionCanvas.tsx` | code |
| Shift+0 / Shift+Numpad0 | reset zoom | **undocumented**, same as above | `actions/actionCanvas.tsx` | code |
| Shift+arrows | nudge selection by 5 px, or 1 px when the grid is on | | `App.tsx` | key |
| Shift+Tab | convert element type: previous type | panel open | `App.tsx` | key |
| Shift+PageUp / PageDown | scroll the canvas one page horizontally | | `App.tsx` | key |

**Held modifiers** (not shortcuts, but they occupy the keys during pointer interactions): Shift locks angles and aspect ratio and adds to the selection. Alt duplicates on drag, resizes from the center and skips binding. With bucketfill, Alt opens a temporary eyedropper. Ctrl/Cmd (held) toggles binding and disables grid snapping. Presets must not rebind these.

## 4. Context-dependent keys

These apply only while a mode or popup has focus. They usually shadow the global map.

| Context | Keys | Where |
|---|---|---|
| **Text editing** (wysiwyg textarea) | Every canvas shortcut is suppressed (the `isWritableElement` bail in `onKeyDown`), except Escape. Escape commits. Ctrl+Enter commits. Tab / Shift+Tab indent / outdent. Shift+Enter is a native newline. Composition is guarded on Ctrl+Enter (`isComposing`, keyCode 229) | `wysiwyg/textWysiwyg.tsx` |
| **Linear editor** (`selectedLinearElement.isEditing`) | Escape exits. Bare Enter enters it on a line, Ctrl+Enter on an arrow. Shift and Alt act as held modifiers. No letter keys of its own | `actionFinalize.tsx`, `App.tsx`, `element/src/linearElementEditor.ts` |
| **Drawing a multi-point line or arrow** | Escape / Enter finalize | `actionFinalize.tsx` |
| **Image crop** (`croppingElementId`) | Escape / Enter finish cropping. They are checked first in `onKeyDown`, before anything else | `App.tsx` |
| **Frame rename** (name input) | Escape / Enter end the rename. It's an input, so canvas shortcuts are suppressed | `App.tsx` (frame name `<input>`) |
| **Convert-element-type popup** | Tab / Shift+Tab cycle the types. Escape / Enter close the popup only | `App.tsx` |
| **Flowchart** | Ctrl+arrows create nodes, Alt+arrows navigate, Escape cancels the pending creation. Only Escape is bare | `components/App.flowchart.ts` |
| **Color picker open** | **Q W E R T / A S D F G / Z X C V B** pick palette colors (`colorPickerHotkeyBindings`). 1–5 pick custom colors. Shift+1–5 (`code` Digit1–5) pick shades. I opens the eyedropper. Arrows, Tab and Escape navigate. Dead hotkeys are still marked handled, so Q doesn't leak to tool lock | `ColorPicker/colorPickerUtils.ts`, `ColorPicker/keyboardNavHandlers.ts` |
| **Font picker open** | Arrows, Enter, Escape. Shift+F refocuses the search input | `FontPicker/keyboardNavHandlers.ts` |
| **Eyedropper active** | Escape cancels. Alt picks the other color | `EyeDropper.tsx` |
| **Dragging a tool out of the toolbar** | Escape cancels | `App.toolDrag.ts` |
| **Hyperlink editor** | Enter / Escape submit or close. Ctrl+K | `hyperlink/Hyperlink.tsx` |
| **Sidebar / library** | Escape closes | `Sidebar/Sidebar.tsx`, `LibraryMenu.tsx` |
| **Any `aria-modal` dialog** | Bare keys don't reach the canvas. Ctrl/Cmd shortcuts and arrows still do | `App.tsx` top of `onKeyDown` |
| **View mode** | Only the H (hand) and K (laser) tool keys work. Escape goes back to selection. Navigation actions (zoom, PageUp/PageDown) work | `App.tsx` |

## 5. Precedence in `App.onKeyDown`

From first to last. The first handler that matches wins.

1. `aria-modal` guard → CapsLock normalization
2. Crop: Escape / Enter → image Enter starts crop → convert-type popup: Escape / Enter / Tab → flowchart
3. Ctrl+P hint, Ctrl+V paste
4. **Bail if the target is writable** (except Escape) or an arrow key is pressed in an input
5. `?` → Ctrl+Shift+E → PageUp / PageDown
6. `actionManager.handleKeyDown`: every action `keyTest` (Shift+H/V, Shift+1/2/3, Shift+=/-/0, W, Delete, Escape, Enter…)
7. View-mode Escape
8. **Tools**: `findShapeByKey`, else Q (tool lock)
9. Arrows / Enter (editing) → Space → G / S popups → Shift+F → Ctrl+Delete → eyedropper (I, Shift+S, Shift+G)

Steps 6 and 8 have this consequence: an action keyTest **shadows** a tool on the same key. That's why W (wrap) can coexist with an unbound W but would steal W from a tool whenever something is selected. Steps 8 and 9 have a similar one: G / S / I sit after the tool lookup, so a preset that binds G, S or I to a tool silently disables the popup or the eyedropper.

## 6. Key occupancy at a glance

**Bare letters**

| Status | Letters |
|---|---|
| Tool | A B D E F H K L N O P R T V X |
| Action | Q (lock), W (wrap, needs a selection), G (background popup, conditional), S (stroke popup, conditional), I (eyedropper) |
| **Free** | **C J M U Y Z** |

**Shift letters**

| Status | Letters |
|---|---|
| Tool | Shift+X |
| Action | Shift+H, Shift+V, Shift+F, Shift+S, Shift+G |
| **Free** | everything else |

**Number row**: bare 1–0 are tools (kept in every preset). Shift+1/2/3 and Shift+0 are zoom actions, Shift+= and Shift+- zoom in and out. Shift+4–9 are free.

**Left-hand cluster** (QWERT / ASDFG / ZXCVB, US positions): tools on R T A D F X V B E and Shift+X; actions on Q W S G and Shift+S, Shift+G, Shift+F, Shift+V. It's the busiest zone, and the same 15 keys are the color picker hotkeys.

## 7. Findings that matter for presets and custom keymaps

1. **Tool keys match `event.key`, without a `code` fallback.** On a non-Latin layout (Cyrillic, Greek) letter tool shortcuts **don't work at all**, while `matchKey` actions (W, Z, Y) do. On AZERTY the bare number row produces `& é " '…`, so **numeric tool keys don't work** there either. Moving to `event.code` fixes both, and it changes behavior for existing Dvorak and AZERTY users of the Default keymap (A/Q, Z/W swap on AZERTY).
2. **Matching is inconsistent across actions**: `key` (Q, G, S, I, Shift+F/S/G, Delete), `key→code` (W, Alt+Z, Ctrl+Z/Y) and `code` (Shift+H/V, Shift+digits, every Alt+letter). Presets that move actions will hit all three.
3. **Hard-coded shortcut labels that won't follow the keymap**:
   - `HelpDialog.tsx` lists every tool key literally (`KEYS.H`, `[KEYS.V, KEYS["1"]]`, …), plus the eyedropper keys (`I`, `Shift+S`, `Shift+G`) and `Q`.
   - `Toolbar.tsx` "more tools" menu: F, K, B. Only autoshape uses `getToolShortcut`.
   - `MobileToolbar.tsx`: T, N, F, K, B.
   - `actions/shortcuts.ts` (`getShortcutFromShortcutName`, which feeds the command palette and tooltips) holds its own string per action (`toolLock: "Q"`, `toggleWrap: "W"`, …).

   `Tools.tsx` (`getToolShortcut` / `getToolLetter`) is the only source that already reads `TOOLS`.
4. **The color picker claims the whole left-hand cluster** while it's open. That's harmless, since it's modal, but a left-hand preset would make the picker's letter hotkeys and the tool keys overlap visually in users' muscle memory.
5. **Undocumented**: Shift+= / Shift+- / Shift+0 zoom. Bare `I` has no modifier guard.
6. **`X` is double-booked**: a secondary key for freedraw (bare) and the key for autoshape (Shift). `P` is the primary freedraw key.
7. Precedence (§5) means a tool bound to G, S, I or Q **wins** over those actions, but a tool bound to W, Escape or Enter, or to a Shift key used by an action, **loses** to the action. A custom keymap editor needs to know this to report conflicts.
