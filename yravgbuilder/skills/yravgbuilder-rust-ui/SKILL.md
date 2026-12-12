---
name: yravgbuilder-rust-ui
description: Use when porting a JS / TS UI (React TSX components, catalog items, screens, or gallery HTML) to Rust UI crates - Leptos 0.8, Dioxus 0.7 or Maud 0.27 server templates - for a product that needs Rust UI, such as a component catalog sold to Rust developers or a Rust-first buyer. Covers crate layout and naming, TSX to Leptos / Dioxus mapping, Maud static templates, the markup parity gate, STATUS.md, re-porting stale templates, and how a lead fans items out to porter delegates.
---

# Port UI to Rust (Leptos, Dioxus, Maud)

**REQUIRED BACKGROUND:** `yravgbuilder` (QA gate). The repo's own spec outranks this skill; in yravgUI it is
`docs/roadmap/rust-ready.md`, plus `src/own/README.md` and `docs/roadmap/template-groups.md` for the source rules.

**Rule (owner decision, 16 Nov 2026).** Rust UI is allowed when a product needs it. The JS / TS UI stays the source of
truth: ports follow it and never lead it, and every port passes the markup parity gate against it. A TSX change makes
its ports stale until re-ported and gated. What moves to a Rust *engine* is unchanged (`yravgbuilder-rust`).

## When

| Use this skill | Use instead |
|---|---|
| Port catalog items, templates or screens to Leptos, Dioxus or Maud | Pure heavy core to Rust: `yravgbuilder-rust-port` |
| Re-port a template whose TSX changed (STATUS says `stale`) | Desktop app of the web build: `yravgbuilder-rust-ship` (Tauri) |
| Fan a catalog port out to delegates | New UI with no JS / TS source: build it in JS / TS first (`yravgbuilder-ui`) |

## Levels

| Level | Crates | Means |
|---|---|---|
| Static | all three (Maud stops here) | Server render of `Demo` equals React `renderToStaticMarkup` after normalising: same elements, classes, attributes, ARIA, text, inline styles, SVG |
| Interactive | Leptos, Dioxus | Static, plus every state, event, key, timer, loop, motion and reduced-motion branch the TSX has; builds for `wasm32-unknown-unknown` (Leptos `csr`, Dioxus `web`) |

Group B rule: B2–B6 keep B1's motion. Reduce motion shortens moves to a snap (80–120 ms) and stops loops; it never
leaves the screen still. Port the `if (reduced)` branches exactly where the TSX has them.

## Layout and naming (yravgUI `rust/`)

```
crates/yravg-ui-core     tokens, BASE_CSS, COMPONENTS_CSS, MOTION_JSON, cx, Entry, Level, Section, TEMPLATES
crates/yravg-ui-<fw>/src/items.rs                       registry: ENTRIES + render(item, template)   (lead only)
crates/yravg-ui-<fw>/src/items/<section>/<item>/mod.rs  pub mod a1; pub mod b1; ...
crates/yravg-ui-<fw>/src/items/<section>/<item>/a1.rs   pub const CSS + component(s) with typed props + Demo
crates/yravg-ui-render   parity helper: yravg-ui-render <leptos|dioxus|maud> <item> <template>
```

| TSX | Rust |
|---|---|
| item `tilt-card`, template file `.t1` | module `tilt_card`, template module `b1` (label lower case; `TEMPLATES` maps label to suffix) |
| `export function TiltCard` | `TiltCard` (`#[component]`); Maud: `fn tilt_card(p: TiltCardProps, children: Markup) -> Markup` |
| `export function Demo` | `Demo`; Maud: `fn demo() -> Markup` |
| `max = 12` default | Leptos `#[prop(default = 12.0)] max: f64`; Dioxus `#[props(default = 12.0)] max: f64`; Maud `impl Default for TiltCardProps` |
| `number` / `string` / `boolean` | `f64` (an integer-only counter may be `i32`) / `String` (`#[prop(into)]`) / `bool` |
| union `"sm" \| "md"` | `enum` with `as_str()` returning the exact string |
| `className?: string` | `class: Option<String>` (Leptos `#[prop(optional, into)]`), joined with `cx` |
| `children: ReactNode` | Leptos `Children`; Dioxus `Element`; Maud `Markup` |
| `onChange?: (v: number) => void` | Leptos `Option<Callback<f64>>` (`.run(v)`); Dioxus `Option<EventHandler<f64>>` (`.call(v)`) |
| `/** doc */` on a prop | `///` with the same text |
| `const CSS = \`...\`` | `pub const CSS: &str = r#"..."#;` byte for byte, leading newline included. Class names stay `yr-<name>__part` |
| `useCss("<name>-t1", CSS)` | Leptos `crate::use_css("<name>-t1", CSS)` (same id); Dioxus and Maud: `all_css()` / `head_css()` in the head; `Entry.css` points at the same const |
| Demo sample data | Same text, numbers and order. Never invent content |

Every file starts with `//!` naming the TSX it ports, the short SHA it was ported from
(`git log -1 --format=%h -- <tsx>`), the level, and what it does not cover. Port only from a committed TSX.

## TSX to Leptos 0.8 and Dioxus 0.7

Leptos: `use leptos::{ev, html, prelude::*};`. Dioxus: `use dioxus::prelude::*;`. Effects and timers run only on the
client; the server render is the first render.

| TSX | Leptos 0.8 | Dioxus 0.7 |
|---|---|---|
| `const [v, setV] = useState(1)` | `let (v, set_v) = signal(1);` read `v.get()`, write `set_v.set(x)` / `set_v.update(\|n\| *n += 1)` | `let mut v = use_signal(\|\| 1);` read `v()`, write `v.set(x)` / `*v.write() += 1` |
| `useMemo` | `Memo::new(move \|_\| ...)` | `use_memo(move \|\| ...)` |
| `useRef(value)` (no re-render) | `StoredValue::new(value)` | `use_hook(\|\| Rc::new(Cell::new(value)))` |
| `useRef<HTMLDivElement>` + `el.style.setProperty("--ry", v)` | `let el = NodeRef::<html::Div>::new();` `<div node_ref=el>`; `if let Some(el) = el.get() { let _ = el.style().set_property("--ry", &v); }` | No element handle without the renderer: keep the vars in `Signal<Option<String>>` and render `style: vars()` (`None` on first render, so parity holds) |
| `el.getBoundingClientRect()` | `el.get_bounding_client_rect()` | `onmounted` stores `Rc<MountedData>`; `get_client_rect().await` (cache it on `onpointerenter`) |
| `el.dataset.active = ""` / `delete` | `el.set_attribute("data-active", "")` / `remove_attribute` | `"data-active": active().then_some("")` |
| `useEffect(() => { const t = setInterval(f, 4200); return () => clearInterval(t); }, [])` | `Effect::new(move \|_\| { if let Ok(h) = set_interval_with_handle(f, Duration::from_millis(4200)) { on_cleanup(move \|\| h.clear()); } });` | `use_future(move \|\| async move { loop { sleep(4200).await; f(); } });` the future drops with the component (the cleanup); other cleanup in `use_drop` |
| `setTimeout(f, ms)` | `set_timeout_with_handle(f, Duration::from_millis(ms))` | `spawn(async move { sleep(ms).await; f(); });` |
| `useEffect(..., [dep])` | `Effect::new(move \|_\| { dep.get(); ... })` (tracks what it reads) | `use_effect(move \|\| { dep(); ... })` |
| `useLayoutEffect` (FLIP, measure then animate) | `Effect::new` + `request_animation_frame` | `use_effect` + `onmounted` rects |
| `useReducedMotion()` | `let reduced = crate::use_reduced_motion();` `reduced.get()` | `let reduced = crate::use_reduced_motion();` `reduced()` |
| `onClick={() => set(i)}` | `on:click=move \|_\| set(i)` | `onclick: move \|_\| set(i)` |
| `onPointerMove={(e) => e.clientX}` | `on:pointermove=move \|e: ev::PointerEvent\| e.client_x()` (i32) | `onpointermove: move \|e: PointerEvent\| e.client_coordinates().x` (f64) |
| `onKeyDown` with `e.key` | `on:keydown=move \|e: ev::KeyboardEvent\| { match e.key().as_str() { "ArrowRight" => ..., "Escape" => ..., _ => return } e.prevent_default(); }` | `onkeydown: move \|e: KeyboardEvent\| { match e.key() { Key::ArrowRight => ..., Key::Escape => ..., Key::Character(c) if c == " " => ..., _ => return } e.prevent_default(); }` |
| `{children}` | `{children()}` (`ChildrenFn` if rendered twice) | `{children}` |
| `className={cx("yr-x", on && "is-on", className)}` | `class=cx([Some("yr-x"), on.then_some("is-on"), class.as_deref()])` | `class: cx([Some("yr-x"), on.then_some("is-on"), class.as_deref()])` |
| `style={{ width: 300, gap: 14 }}` | `style="width:300px;gap:14px"` | `style: "width:300px;gap:14px"` |
| `style={{ "--w": \`${p}%\` }}` | `style=move \|\| format!("--w:{}%", p.get())` | `style: "--w:{p}%"` |
| `{TAGS.map(t => <span key={t}>{t}</span>)}` | `TAGS.iter().map(\|t\| view! { <span>{*t}</span> }).collect_view()` | `for t in TAGS { span { key: "{t}", "{t}" } }` |
| list from state with `key={f.id}` | `<For each=move \|\| feed.get() key=\|f\| f.id let:f>...</For>` | `for f in feed.read().iter() { div { key: "{f.id}", ... } }` |
| `{open && <X/>}`, ternary | `<Show when=move \|\| open.get() fallback=\|\| view! { ... }>...</Show>` or `{move \|\| open.get().then(\|\| view! { ... })}` | `if open() { X {} } else { ... }` |
| `aria-pressed={on}` | `aria-pressed=move \|\| on.get().to_string()` | `"aria-pressed": if on() { "true" } else { "false" }` |
| `data-on={on \|\| undefined}` | `data-on=move \|\| on.get().then_some("true")` | `"data-on": on().then_some("true")` |
| SVG `strokeWidth="2" viewBox="0 0 12 12"` | markup names: `stroke-width="2" viewBox="0 0 12 12"` | quoted markup names: `"stroke-width": "2", "viewBox": "0 0 12 12"` |
| `tabIndex={0}`, `htmlFor="x"` | `tabindex="0"`, `for="x"` | `tabindex: "0"`, `"for": "x"` |
| `dangerouslySetInnerHTML` | `inner_html=s` | `dangerous_inner_html: s` |
| Component defined inside a component | never (same rule as the TSX) | never |

Dioxus has no built-in async `sleep`: use the crate's helper; if there is none yet, ask the lead (a dependency is a
shared change). Leptos `NodeRef` style and rect calls need web-sys features (`HtmlElement`, `CssStyleDeclaration`,
`DomRect`); a missing feature is a shared change too.

## Markup rules (parity traps, all three)

- Write what React emits, not what the TSX says: `className` → `class`, `htmlFor` → `for`, SVG camelCase → kebab
  (`stroke-linecap`), except `viewBox`, `preserveAspectRatio`, `gradientUnits` and other names React keeps camelCase.
- `data-*` / `aria-*`: `true` / `false` render as `"true"` / `"false"`; `undefined` / `null` omit the attribute. HTML
  boolean attributes (`disabled`, `checked`, `hidden`) are present or absent.
- Inline style: kebab-case, `px` added to bare numbers except unitless properties (`opacity`, `zIndex`, `fontWeight`,
  `lineHeight`, `flex*`, `order`, `scale`, `zoom`, SVG `*Opacity`, `strokeWidth`, grid lines), `;` between declarations,
  none at the end, custom properties verbatim. When unsure, copy the string from the golden.
- Numbers: Rust `{}` on `f64` equals JS for ordinary values. Differences: `-0` (Rust `-0`, JS `0`), exponent forms
  (`1e21`, `1e-7`), `toFixed` ties (JS rounds half up, Rust half to even), `toLocaleString` (write the separators),
  `Math.round(x)` = `(x + 0.5).floor()`. `sin` / `cos` / `pow` in markup can differ in the last digit (V8 vs libm):
  report it; never add rounding the TSX does not have.
- `key`, `ref` and handlers do not appear in markup. Framework markers (`<!>`, comments, hydration ids) and entity
  spelling are the normaliser's job: report them, never hand-encode around them.
- Imports: the TSX uses only `react` and `../_shared`, so the port uses only the crate, `yravg_ui_core` and existing
  dependencies. Never add one yourself.

## Maud (Static)

| TSX | Maud 0.27 |
|---|---|
| `<div className={cx("yr-x", className)}>` | `div class=(cx([Some("yr-x"), p.class.as_deref()])) { ... }` |
| `{text}` | `(text)` (escaped) |
| `style={{ ... }}` | `style="width:300px;gap:14px"` |
| `aria-label={label}` | `aria-label=(label)` |
| `data-on={on \|\| undefined}` | `data-on=[on.then_some("true")]` |
| `disabled={d}` | `disabled[d]` |
| `.map(...)` | `@for t in TAGS { span { (t) } }` |
| `cond && ...`, ternary | `@if cond { ... } @else { ... }` |
| children | `(children)` |
| `<br />`, `<input />` | `br;`, `input type="text";` |
| `dangerouslySetInnerHTML`, inline SVG constant | `(PreEscaped(s))`, trusted constants only |
| `useState(1)` | render the initial value (1); no handlers, no timers |

Use `class=` (not `.class` shorthand) so the order matches React. Base components (`Section::Base`, template `base`,
`css: ""`): markup from the gallery HTML (`src/part_*.py`), behaviour from `assets/components.js`.

## Parity gate

Every cargo call needs `CARGO_HOME=$TMPDIR/yravg-cargo-home` (the sandbox blocks writes to `~/.cargo`); put it on the
same command line. The first build fetches crates: in auto mode pass `index.crates.io` and `static.crates.io` as
`allowed_domains`. A missing `wasm32-unknown-unknown` target needs `rustup target add` (writes `~/.rustup`): ask the
owner to run it, and report step 2 as not run. A SKIP or "not run" is never a pass.

From `rust/`:
1. `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`.
2. `cargo build -p yravg-ui-leptos --features csr --target wasm32-unknown-unknown` and
   `cargo build -p yravg-ui-dioxus --features web --target wasm32-unknown-unknown`.
3. From the repo root: `node rust/tools/parity.mjs <section>/<item> <template>` for every template: 0 differences for
   every ported framework. "Not ported" for a sibling framework whose delegate has not landed is expected.
4. Browser spot check for Leptos and Dioxus on at least one template per item: pointer, keyboard, Reduce motion on
   then Replay. No harness: write "browser spot check not run".

## Per-item done checklist

- [ ] One `<tpl>.rs` per requested template, listed in `mod.rs`, each with its `//!` header (TSX path, SHA, level).
- [ ] `CSS` equals the TSX `const CSS` byte for byte, checked with a command, not by eye:
      ```bash
      node -e 'const f=require("fs"),[t,r]=process.argv.slice(1).map(p=>f.readFileSync(p,"utf8"));const a=t.match(/const CSS = `([\s\S]*?)`;/)[1],b=r.match(/const CSS: &str = r#"([\s\S]*?)"#;/)[1];console.log(a===b?"CSS equal":"CSS differs");process.exit(a===b?0:1)' <tsx> <rs>
      ```
- [ ] Props, defaults, children and `///` docs mirror the TSX; Demo has the same content and order.
- [ ] Interactive: every hook, handler, key, timer (with cleanup), loop and reduced-motion branch mapped; list them.
- [ ] Gate steps 1–3 green; step 4 done or reported as not run.
- [ ] Nothing written outside `crates/yravg-ui-<fw>/src/items/<section>/<item>/` in the real tree.
- [ ] Report: per template level and diff count, gate output, exact registry lines, STATUS cells, shared changes
      needed, what was not run.

## STATUS.md (lead writes it)

`rust/STATUS.md`, one row per item and template:

```
| Item | Tpl | Source | Leptos | Dioxus | Maud |
|---|---|---|---|---|---|
| motion/tilt-card | A1 | a1b2c3d | Interactive 2026-11-16 | Interactive 2026-11-16 | Static 2026-11-16 |
| motion/tilt-card | B1 | a1b2c3d | not ported | not ported | Static 2026-11-16 |
```

- A cell gets a level and date only after the full gate passed in the real tree. Values: `Interactive <date>`,
  `Static <date>`, `not ported`, `stale`.
- Stale check: `git log -1 --format=%h -- src/own/<section>/<name><suffix>.tsx` differs from `Source` → set that row's
  ported cells to `stale` until re-ported and gated.
- The gallery shows a Rust tab only for cells that passed. Delegates return cells; only the lead edits the file.

## Fan-out (lead)

1. Owner need confirmed and the repo spec read. Pilot first; fill "Pilot lessons" below before any fan-out.
2. Unit = one item × one framework crate, all templates asked for. One porter per unit; two units never share an item
   directory. In yravgUI use the project agent `yravgui-rust-porter`; elsewhere `yravgbuilder:yravgbuilder-agent` with
   this skill named.
3. Brief: section/item, template labels, framework, repo root, absolute paths of this skill and the spec, today's
   date, and "return registry lines and STATUS cells; do not edit shared files".
4. Lead-only files: each crate's `items.rs` and `lib.rs`, `Cargo.toml`, `Cargo.lock`, `yravg-ui-core`, `yravg-ui-render`,
   `tools/`, `golden/`, `STATUS.md`, README, CHANGELOG.
5. Porters gate in a private copy so the real `items.rs` stays lead-only and a sibling's half-written files never break
   their build. `R` = repo root, `W=$TMPDIR/yravg-port/<fw>-<item>`, `D=crates/yravg-ui-<fw>/src/items/<section>/<item>`:
   ```bash
   mkdir -p "$W" "$R/rust/$D"
   rsync -a --exclude /target --exclude /.cargo-home --exclude /.claude "$R/rust/" "$W/rust/"
   find "$R" -mindepth 1 -maxdepth 1 ! -name rust ! -name .git -exec ln -sfn {} "$W/" \;
   rm -rf "$W/rust/$D" && mkdir -p "$(dirname "$W/rust/$D")" && ln -s "$R/rust/$D" "$W/rust/$D"
   [ -d "$R/rust/target" ] && [ ! -e "$W/rust/target" ] && cp -cR "$R/rust/target" "$W/rust/target"  # optional warm build, macOS APFS clone
   ```
   The porter writes its files in `$R/rust/$D` (the symlink shows them in the copy), adds its registry lines to the
   copy's `items.rs` only, and runs the gate in `$W` (parity: `cd "$W" && node rust/tools/parity.mjs ...`). Those copy
   lines are the ones it returns. Only lead-merged items are registered, so a sibling's unfinished directory is never
   compiled.
6. Merge one unit at a time: files only inside `$D` → paste the registry lines into the real `items.rs` → full gate in
   the real tree → STATUS cells → commit by the repo's rules → next unit.
7. A failing merge gate goes back to the same porter (SendMessage, with the output). Never edit a running porter's
   files.

## Pilot lessons

From the 16 Nov 2026 pilot (tilt-card, autonomy-dial, pricing-plans in A1 + B1, base button; Leptos, Dioxus, Maud):
21 template ports, all at 0 parity diffs; 2 bugs found only in a browser.

**Before fan-out**
- Freeze the sources. A concurrent restyle of `src/own` made ports stale three times in one hour. Port against a
  commit, record the TSX mtime/SHA in STATUS, and re-port only what the gate flags.
- Copy CSS with `rust/tools/copy-css.mjs <tsx> <rs> [--check]`, never by hand. Each crate has a test that fails when a
  CSS const drifts from its TSX; keep it.
- wasm-bindgen CLI must equal the `Cargo.lock` version exactly; a mismatch gives an empty output dir and only a warning.
- Register an item in `items.rs` only when its port renders; placeholders count as FAIL.
- First renders that read the clock or `Math.random` (88 Pro templates) must use `yravg_ui_core::demo`
  (`FIXED_NOW_MS`, `Mulberry32::golden()`) in the same call order as the TSX.

**All frameworks**
- Numbers that reach markup go through the JS-string helpers (`String(n)`, `Math.round` halves up, `toLocaleString`);
  never splice an `f64`. Keep the TSX expression order (V8 and Rust `sin`/`cos` agreed).
- Inline styles: React's serialisation by hand (kebab-case, `px` except unitless props, no trailing `;`).
- `useId()` positions: expose an id prop; Demo passes the React 19.0.0 values from the golden (gate also canonicalises
  marked positions). A React upgrade changes these values.
- React tolerates duplicate keys; Dioxus panics and Leptos misbehaves. Make keys unique for the component's life.

**Leptos 0.8**
- Event handlers compile on the server too: web-sys is non-optional with the needed features.
- `view!` builds children before attributes: clone closures used in both up front.
- JS handles are not Send: `StoredValue::new_local`, release in `on_cleanup`, use `try_*` inside cleanup.
- Timers: `on_cleanup` inside `Effect::new` = React effect cleanup. FLIP: `ImmediateEffect::new_mut_scoped` to measure
  before, `Effect::new` + `queue_microtask` after the keyed `<For>` update.
- `clientX`/`clientY` are i32 in web-sys; read fractional values through `js_sys::Reflect`. Web Animations are behind
  `web_sys_unstable_apis`: bind by hand.

**Dioxus 0.7**
- `web` feature must enable `dioxus/mounted`, or `onmounted` silently never fires (SSR parity cannot catch it).
- Debug builds assert unique sibling keys; a panic freezes the VirtualDom with no visible error. Set a panic hook that
  logs to the console while debugging.
- Keyed helper-built nodes: `{xs.iter().map(|x| helper(x))}`, not `for x in xs { {helper(x)} }`.
- No `useLayoutEffect`: FLIP via `use_effect` (looked right; frame timing not proven).
- Pointer capture through the web-sys `Element`; `client_coordinates()` for positions.

**Maud 0.27**
- SVG children need `{}`; `;` emits no end tag and the browser nests following siblings inside the shape.
- Attributes print in source order: copy the JSX order, spreads included.
- `data-x={true}` → `data-x=[cond.then_some("true")]`; valueless `attr[cond]` only for real booleans.
- React 19 hoists `<style precedence>`; never emit it in a template. Item CSS in `Entry.css`, demo-only CSS in
  `DEMO_CSS`.
- Behaviour-only props stay in the props struct for API parity, documented as no-op.

**Cost** (Opus 5.5 in the pilot): about 30–40k tokens per template per framework including gate runs; a finisher
pass (clippy, wasm, browser) about 200k per framework for 7 templates. Sonnet 5.5 workers finished and re-ported fine.
