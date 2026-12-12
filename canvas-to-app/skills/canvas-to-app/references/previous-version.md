---
name: canvas-to-app
description: Use when drawing or changing a design-canvas board that the app will be built from, when porting a canvas board or one of its states (toggles such as After, Remaining, Empty, Error) into the real app, or when deciding whether a ported screen is done. Symptoms this prevents - app states reached only by ?view= links, drawn (static) panels standing in for bound ones, numbers on the board that drift from the app's sample data, buttons that say "Not built yet".
---

# Canvas to app

A board state is a contract, not a picture. Each state on a canvas board says how a user reaches it, what data fills it, and what every control does. The app port is done only when the parity harness reaches that state **by clicking** and finds the same text, the same pixels (1% tolerance) and no dead controls.

Why: a state drawn without an entry path, a data source and control meanings gets ported the easy way. The port copies the picture, opens the state through a `?view=` link, and types the values in. It looks done and isn't.

In a repo that has `docs/design/canvas-to-app.md`, read it first. It names that repo's board files, sample-data files, harness and gate status.

## 1. Board side: the state contract (REQUIRED fields)

Every state (view) on a board carries these fields in the board source. The canvas gate fails a board when any field is missing.

| Field | What it holds | Example |
|---|---|---|
| `entry` | The real click path from the board's default state or from another screen. One path per state. | `"Today's page: click a COP row in the register"` |
| `data` | The sample file and the record the values come from. | `"meridian-register.js -> COP-014"` |
| `controls` | One line per control, saying what it does when clicked. A control that is shown only as a future idea gets `later: true`. | `{ 'Rescan': 'rescans the COP root and refreshes the list', 'Export CRS': { later: true } }` |

Rules:
- **No entry path, no state.** A state that no click reaches is cut, or moved to a "Later" note on the board.
- **Values are read, never typed.** The board generator imports the same sample module the app uses, so the board and the app cannot drift. A value typed into board markup that also exists in a sample file is a gate failure.
- **`later` controls are drawn as later.** They get the board's "later" tag, and the app shows them disabled with the same tag. Nobody builds a fake handler for them.
- **At most 6 states per board** (the default state plus 5). A screen that needs more is split into smaller boards, one buildable screen each. Example: register, COP page, remaining.
- Loading, Empty and Error states also need an `entry`, written as the condition that triggers them (`"rescan running"`, `"COP root has no folders"`, `"register file offline"`). The harness forces that condition through the stubbed API. It never forces it through a URL.

## 2. App side: definition of done (per state)

A state is **done** only when the harness row for it passes all of:

1. **Reached by clicking.** The harness opens the app's default route for the screen, plays the state's `entry` clicks (or applies its stubbed API condition), and only then compares. A row whose route contains `?view=` or another state shortcut fails.
2. **Same text in every region:** top row, ribbon, crumbs, left, body, bottom, right, status. Zero missing, zero extra.
3. **Pixels: 1% or less** of the 1440x900 frame differs.
4. **Zero dead controls.** No `title="Not built yet"` on a control the board does not tag `later`.
5. **Bound, not drawn.** No region is filled by the drawn-board fallback (static markup copied from the board). Drawn regions are allowed only while work is in progress, and the harness reports them as failing.

The demo project the board uses (for example Meridian) stays in the app's project list, so the owner can open the app and the board side by side.

## 3. Procedure

1. **Gate before work (RED).** Read the repo's `docs/design/canvas-to-app.md` gate status. If the canvas gate does not yet check one of the fields in section 1, or the harness does not yet check one of the points in section 2, add that check first and watch it fail on the current boards or app.
2. **Board.** Add `entry`, `data` and `controls` to every state of the board. Import the sample module instead of typing values. Split boards with more than 6 states. Rebuild, run the canvas gate, and publish.
3. **App.** For one state at a time: bind the region to the sample/store data named in `data`, wire each control in `controls` (or render it disabled and tagged when it is `later`), and make the `entry` click path work.
4. **Harness (GREEN).** Run the harness for that `CODE:state` row only. Fix until it passes. Then run the whole board's rows.
5. **Look yourself.** Open the side-by-side image for each state and look at it before you report.
6. **Report** per state: passed, or failing with the reason (text diff, pixel %, dead controls, drawn region, entry not clickable). Never report a board as done while any of its states fails.

## Red flags: stop

| Thought | Reality |
|---|---|
| "I'll open the state with `?view=` for now and wire the click later." | The harness counts that row as failing. Wire the click first. That click is the feature. |
| "The values are the same as the sample file, I just typed them." | They drift on the next sample change. Import them. |
| "The button isn't built, I'll add a toast/no-op handler." | Either the board tags it `later` (render it disabled and tagged) or it gets a real handler. |
| "This board needs 11 states, splitting is extra work." | 11 states never get ported honestly. Split. |
| "The drawn panel matches pixel-perfect, good enough." | A drawn panel is a picture. Bind it to data. |
| "Text matches, pixels at 3%, close enough." | The bar is 1%. Find the difference. |
| "No entry path for this state, but the owner drew it." | Ask the owner for the click path, or move the state to a Later note. Don't guess one. |

## Quick reference

- Board state = `{ id, label, html, entry, data, controls }`, at most 6 per board.
- Done = harness pass reached by clicking + same text + pixels at or under 1% + 0 dead + 0 drawn.
- `?view=` shortcut or drawn region = failing row, never done.
- Demo project stays listed in the app.
