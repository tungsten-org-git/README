---
title: README
emoji: 📚
colorFrom: purple
colorTo: green
sdk: static
pinned: false
---

# Tungsten

**Ultra-lightweight, open-source web utilities built for speed and zero bloat.**

Modern web apps have become bloated—weighed down by heavy frameworks, forced logins, and invasive tracking. **Tungsten** builds fast, single-purpose browser tools that load in milliseconds, run locally on your device, and respect your time.

---

### The Tungsten Suite

| Tool | Description | Status |
| :--- | :--- | :--- |
| **Tungsten Calc** (`tungsten-calc`) | Browser calculator with Standard, Scientific, Graphing, Programmer, Date and Converter modes, 32-digit decimal math, 3D plots and 13 converters. `?mode=lite` gives the compact calculator. | **Live** |
| **Tungsten Calc Lite** (`tungsten-calc-lite`) | Redirects to Tungsten Calc `?mode=lite`; lite mode is a URL parameter, not a separate codebase. | **Live** |
| **Tungsten X-Ray** (`tungsten-xray`) | Paste any Bitcoin, EVM, Tron, Solana or Monero transaction, wallet, or token contract for an instant plain-English breakdown. Token scanner with SAFE/CAUTION/DANGER verdicts, BYOK RPC and JSON/CSV export. | **Live** |
| **OpenPolyglot** (`openpolyglot`) | Offline-first language courses (Russian and Polish, A1–C2) with five skill trainers, SRS flashcards, grammar guides and a comparative dictionary. | **Live** |
| **OpenPolyglot Lite** (`openpolyglot-lite`) | Single self-contained HTML file of OpenPolyglot; no install and works offline. | **Live** |
| **Tungsten Write** (`tungsten-write`) | Distraction-free Markdown editor with live preview, instant local autosave, document sidebar, focus mode (`?mode=focus`) and zero-dependency `.md`, `.html`, `.pdf` and `.docx` export. | **Live** |
| **Tungsten Shell** (`tungsten-shell`) | Shared template for the suite: design tokens, 48px top bar, offline status pill, backup contract and esbuild single-file builder. | **Live** |
| **Tungsten Grid** (`tungsten-grid`) | High-speed, lightweight browser spreadsheets without cloud lag or tracking. | **Planned** |
| **Tungsten Voxel** (`tungsten-voxel`) | Instant-loading 3D WebGL/WebGPU voxel sandbox built to benchmark web performance. | **Planned** |

---

### Core Principles

* **Zero Bloat:** Engineered to load in milliseconds and run locally in your browser.
* **100% Open Source:** Transparent code you can inspect, fork, or save offline as standalone HTML.
* **No Forced Accounts:** Open a tool and start working immediately—no sign-ups or paywalls.
* **One Suite, One Design:** Shared tokens, 48px top bar, offline status pill, theme toggle and a single JSON backup contract (`{ app: "tungsten-<name>", version: 1, state }`) across every app.
* **Two Builds:** Every app ships a Version A PWA and a Version B single-file HTML that runs from `file://`.

---

*Long-term vision: Uniting this entire suite into a fast, sleek, web browser with built-in search and optional user-controlled rewards.*
