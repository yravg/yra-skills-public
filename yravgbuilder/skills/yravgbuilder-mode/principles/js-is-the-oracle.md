# JS is the oracle

**When:** Rust, WASM, Tauri, Leptos, Dioxus, Maud or "make it faster" comes up.

Only a pure, heavy (or cross-platform-exact) core with a JS reference moves to a Rust engine. The JS stays as oracle and fallback. The UI stays JS/TS by default; a Rust UI (Leptos 0.8, Dioxus 0.7, Maud) is allowed only when a product needs it, and the JS/TS UI stays its source of truth (`../../yravgbuilder-rust-ui/SKILL.md`).

Rules:
- Measure the largest real input first. Fast enough in JS: say "no Rust candidate".
- Golden files from JS first; Rust equals JS byte for byte; no float tolerance.
- Rollout: flag off, then default with JS fallback and an opt-out flag.
- Rust UI port: follows the JS/TS, never leads it; markup parity gate 0 differences per framework.
