# Video Harness — MVP Roadmap

This roadmap describes the first editor-focused phase only. It is intentionally not a roadmap for the complete future production platform.

## Phase 0 — Reconnaissance (first task)

- [ ] Inspect this repository and confirm its current state.
- [ ] Inspect upstream FilmCraft repository, current branch/commit, license, AGENTS.md, web guide, agent guide, control protocol, architecture, testing, and performance docs.
- [ ] Confirm exact web build path and build commands.
- [ ] Build and run upstream FilmCraft Web without modifying it.
- [ ] Map browser API methods, command discovery, supported commands, project persistence, media import, preview, export, and browser limitations.
- [ ] Produce a concise integration report with facts, source links/paths, test evidence, risks, and recommended smallest next step.
- [ ] Do not implement a broad integration until this report is complete.

**Gate:** The operator can see what already works in the upstream browser build and what the Video Harness must add.

## Phase 1 — Browser editor foundation

- [ ] Establish a reproducible way to build and run the selected FilmCraft web revision.
- [ ] Preserve upstream attribution and license notices.
- [ ] Decide whether to pin upstream as a submodule, subtree, vendored source, or another method only after comparing maintenance and build implications.
- [ ] Keep upstream changes minimal and clearly separated from Video Harness integration.
- [ ] Verify a user can open the web editor and import sample media.

**Gate:** A working browser editor is available from the Video Harness development environment.

## Phase 2 — Agent control

- [ ] Verify and document the window.filmcraft browser API.
- [ ] Define the smallest secure bridge from external agent to the browser session.
- [ ] Implement capability discovery and structured command invocation.
- [ ] Implement project/timeline inspection.
- [ ] Implement structured errors and clear operation status.
- [ ] Implement preview/frame inspection.
- [ ] Implement export invocation and progress reporting to the extent supported upstream.
- [ ] Add authentication, session binding, validation, request limits, and authorization.

**Gate:** An authorized external agent can perform and verify a basic edit without GUI automation.

## Phase 3 — Persistence

- [ ] Inspect FilmCraft's project file format, autosave, OPFS recovery, and browser media handling.
- [ ] Define only the persistence that is missing for the MVP.
- [ ] Integrate Supabase database/storage/auth only for confirmed requirements.
- [ ] Define ownership and Row Level Security before exposing project data.
- [ ] Verify reload/reopen and media availability behavior.

**Gate:** The agreed project persistence workflow works and does not duplicate FilmCraft's own project model unnecessarily.

## Phase 4 — End-to-end validation

- [ ] Automated workflow: create/open project, import media, edit, inspect, preview, export.
- [ ] Test errors, invalid parameters, unauthorized access, disconnected browser sessions, and interrupted operations.
- [ ] Verify output media and project integrity.
- [ ] Establish browser performance baseline and document limitations.
- [ ] Fix critical reliability/performance issues demonstrated by tests.

**Gate:** The first end-to-end agent-operated editing workflow is repeatable.

## Deferred

Not part of this MVP unless explicitly approved:
- distributed rendering;
- native processing workers;
- desktop application;
- AI media generation;
- script/research/storyboard workflows;
- YouTube publishing;
- SaaS billing, teams, multi-tenancy;
- custom editing engine;
- redesign or replacement of FilmCraft UI.

## Progress tracking

Update this file only when a milestone meaningfully changes. For individual work items, use GitHub issues/PRs or a concise implementation report rather than turning this roadmap into a daily diary.
