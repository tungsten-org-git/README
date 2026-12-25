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

Modern web apps have become bloated—weighed down by heavy frameworks, forced logins, and invasive tracking. **Tungsten** builds fast, single-purpose browser tools that load in milliseconds and respect your time. Offline apps such as Calc, Write and OpenPolyglot run fully in your browser. X-Ray needs network access because it queries public RPCs.

---

### The Tungsten Suite

| Tool | Description | Status |
| :--- | :--- | :--- |
| **Tungsten Calc** (`tungsten-calc`) | Browser calculator with Standard, Scientific, Graphing, Programmer, Date and Converter modes, 32-digit decimal math, 3D plots and 13 converters. `?mode=lite` gives the compact calculator. | **Live** |
| **Tungsten Calc Lite** (`tungsten-calc-lite`) | Redirect entrypoint to Tungsten Calc `?mode=lite`; lite mode is a URL parameter, not a separate codebase. | **Live** |
| **Tungsten X-Ray** (`tungsten-xray`) | Paste any Bitcoin, EVM, Tron, Solana or Monero transaction, wallet, or token contract for an instant plain-English breakdown. Token scanner with heuristic SAFE/CAUTION/DANGER risk verdicts (not security audits), BYOK RPC and JSON/CSV export. | **Live** |
| **OpenPolyglot** (`openpolyglot`) | Offline-first language courses (Russian and Polish, A1–C2) with structured lessons, SRS drills, five skill trainers, grammar guides and a comparative dictionary. Audio uses the browser's Web Speech API voices. | **Live** |
| **OpenPolyglot Lite** (`openpolyglot-lite`) | Single self-contained HTML file of OpenPolyglot; no install and works offline from `file://`. | **Live** |
| **Tungsten Write** (`tungsten-write`) | Distraction-free Markdown editor with live preview, instant local autosave, document sidebar, focus mode (`?mode=focus`) and `.md`, `.html`, print-ready `.pdf` and lightweight `.docx` export. | **Live** |
| **Tungsten Shell** (`tungsten-shell`) | Shared template for the suite: design tokens, 48px top bar, offline status pill, backup contract, shared install hint and esbuild single-file bundler. | **Live** |
| **Tungsten Site** (`tungsten-site`) | Landing page, guides and free mirror site for the suite: all apps on one URL, one-file backup for all apps on that site. | **Live** |
| **Tungsten Grid** (`tungsten-grid`) | High-speed, lightweight browser spreadsheets without cloud lag or tracking. | **Planned (not yet published)** |
| **Tungsten Voxel** (`tungsten-voxel`) | Instant-loading 3D WebGL/WebGPU voxel sandbox built to benchmark web performance. | **Planned (not yet published)** |

---

### Core Principles

* **Zero Framework Bloat:** No heavy frameworks. Apps load fast. Offline apps (Calc, Write, OpenPolyglot) run fully in your browser. X-Ray queries public RPCs, with a free cap of 10 token scans per day and unlimited lookups via your own RPC (BYOK) or the Pro waitlist.
* **One Free Site:** Every app also runs at [tungsten-suite.tungsten-org.workers.dev](https://tungsten-suite.tungsten-org.workers.dev/) with guided pages and a one-file backup for all apps on that site.
* **100% Open Source:** Transparent code you can inspect, fork, or save offline as standalone HTML. Code lives on GitHub (`tungsten-org-git`) and Hugging Face (`tungsten-org`).
* **No Forced Accounts:** Open a tool and start working immediately—no sign-ups or paywalls.
* **No Tracking:** No cookies, no ads, no personal data. One anonymous count of page opens and scans (app name and event type only, no IDs, IP addresses not stored) keeps aggregate totals. Single-file offline builds send nothing.
* **One Suite, One Design:** Shared tokens, 48px top bar, offline status pill, theme toggle and a single JSON backup contract (`{ app: "tungsten-<name>", version: 1, state }`) across every app.
* **Two Builds:** Every app ships a Version A PWA and a Version B single-file HTML that runs from `file://`.

---

*Long-term vision: Uniting this entire suite into a fast, sleek web browser with built-in search.*
