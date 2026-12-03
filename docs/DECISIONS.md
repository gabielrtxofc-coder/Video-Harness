# Video Harness — Decision Log

This log records current project decisions. Revisit a decision only when new evidence or an explicit operator request justifies it.

## D-001 — FilmCraft is the editor foundation

**Status:** Accepted

Use the upstream FilmCraft project as the starting editor. Video Harness should adapt and expose the existing editor to agents, not recreate its timeline, effects, codecs, audio, captions, or renderer.

Reference: https://github.com/storytold/filmcraft

## D-002 — The MVP targets the browser build

**Status:** Accepted

Start from FilmCraft's existing WebAssembly/browser target. Do not convert the desktop app into a new web application from scratch. Verify the current web build, API, and limitations before integration.

Reference: https://github.com/storytold/filmcraft/blob/main/docs/web.md

## D-003 — Agent-first control

**Status:** Accepted

Agents should operate through structured commands and inspectable state, preferably using FilmCraft's existing command registry and browser API. GUI automation is not the primary control interface.

Reference: https://github.com/storytold/filmcraft/blob/main/docs/agents.md

## D-004 — Rust-first, not Rust-at-any-cost

**Status:** Accepted

Rust is the primary language for the editor engine and engine-side work. Reuse the upstream Rust/WASM application. Use browser/platform interfaces where required by the existing architecture. Do not add a separate frontend stack or runtime without a demonstrated need and a documented decision.

## D-005 — Supabase is persistence infrastructure, not a media renderer

**Status:** Accepted

Use Supabase for confirmed authentication, metadata, and object storage needs. Do not use PostgreSQL rows for large media binaries or Edge Functions for long-running video rendering.

## D-006 — Performance-first with evidence

**Status:** Accepted

Establish browser performance baselines and measure relevant workloads. Do not assume Rust/WASM is automatically fast or that desktop performance transfers to browser execution.

## D-007 — Minimal engineering discipline

**Status:** Accepted

Follow AGENTS.md and PONYTAIL_ENGINEERING.md: no unrequested features, speculative abstractions, unnecessary dependencies, duplicated functionality, or unnecessary layers. Never weaken security or data integrity to reduce code.

## D-008 — First development task is reconnaissance

**Status:** Accepted

The first Arena task is to inspect the new Video Harness repository and the upstream FilmCraft web application, build/run the upstream web editor, map the browser agent API and limitations, then report a minimal integration plan. Do not begin broad implementation before this report.
