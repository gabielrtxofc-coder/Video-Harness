# Video Harness

Agent-first audiovisual editing environment built on the existing [FilmCraft](https://github.com/storytold/filmcraft) web editor.

## MVP

Adapt FilmCraft's Rust/WebAssembly browser editor so authorized AI agents can discover its capabilities, inspect projects and timelines, execute edits, verify frames, and export media through structured tools.

This is an internal production environment for Óctopus. The MVP is not a public SaaS and does not include scriptwriting, AI media generation, YouTube publishing, billing, teams, or a replacement editing engine.

## Principles

- **Reuse first:** FilmCraft remains the editing foundation. Do not rebuild existing editor capabilities.
- **Agent-first:** important operations must be available through structured commands and inspectable state.
- **Performance-first:** measure real browser workloads and optimize demonstrated bottlenecks.
- **Ponytail engineering:** smallest complete implementation; no unrequested features, speculative abstractions, unnecessary dependencies, duplicated functionality, or needless files/layers.
- **Safe by default:** preserve validation, authorization, secrets, and project integrity.
- **Honest reporting:** never claim untested or unsupported behavior works.

## Technology direction

- FilmCraft Rust engine and its existing WebAssembly/browser app.
- Rust for engine-side/backend components where appropriate.
- WebGPU/WebGL2 and browser media APIs as supported upstream.
- Supabase for confirmed authentication, metadata, and object-storage needs, not video rendering.
- Arena as the initial development agent.
- GitHub as the source of truth.

The browser build is not necessarily feature- or performance-equivalent to desktop. Verify upstream constraints before making implementation decisions.

## Documents

- [Agent rules](AGENTS.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [Decision log](docs/DECISIONS.md)

## Upstream references

- [FilmCraft source](https://github.com/storytold/filmcraft)
- [Web build guide](https://github.com/storytold/filmcraft/blob/main/docs/web.md)
- [Agent guide](https://github.com/storytold/filmcraft/blob/main/docs/agents.md)
- [Control protocol](https://github.com/storytold/filmcraft/blob/main/docs/control-protocol.md)
- [Architecture](https://github.com/storytold/filmcraft/blob/main/docs/architecture.md)
- [Performance](https://github.com/storytold/filmcraft/blob/main/docs/performance.md)

FilmCraft is an independent implementation, not Adobe source code. Preserve upstream MIT/Apache license notices, attribution, and trademark restrictions. Verify the exact upstream revision and licenses before copying or redistributing code/assets.

## Status

The repository began empty. No application integration, Supabase schema, deployment, or runtime behavior is assumed to exist until verified and implemented.
