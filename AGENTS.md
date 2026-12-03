# AGENTS.md — Video Harness

These rules apply to every agent and contributor working in this repository. The operator's current task defines the requested scope. This file defines how to execute it.

## Mission

Build the Video Harness MVP by adapting the existing FilmCraft web editor for reliable use by AI agents. FilmCraft is the editor foundation; Video Harness adds the integration and control environment around it.

Do not rebuild editor functionality that FilmCraft already provides unless inspection proves it is missing, unsuitable, or impossible to expose safely in the browser.

## Non-negotiable principles

1. **Reuse before building.** Inspect the repository and upstream FilmCraft implementation before proposing or writing code.
2. **No unrequested features.** Do not expand scope based on what might be useful later.
3. **No speculative abstractions.** Do not design for hypothetical future problems.
4. **No unnecessary dependencies.** Prefer existing workspace crates, browser APIs, Rust standard-library facilities, and already-installed tools.
5. **No duplicated capabilities.** Do not recreate FilmCraft commands, timeline logic, rendering, project formats, or UI behavior without a demonstrated need.
6. **Minimal complete implementation.** Write the smallest maintainable solution that fully satisfies the requirement.
7. **Fix root causes.** Do not add retries, flags, wrappers, fallbacks, or compatibility layers to conceal an underlying defect unless they are actually required.
8. **Test meaningful changes.** Run the narrowest relevant tests and build checks; broaden checks when the change affects shared behavior.
9. **Never trade away security or data integrity for fewer lines.** Validate inputs, constrain file access, protect secrets, and preserve user data.
10. **Be explicit about uncertainty.** Do not claim a feature works unless it was verified in the relevant target (especially browser/WASM).

## Autonomous workflow

For each task:
1. Read these rules and the relevant project documents.
2. Inspect the current repository state, upstream source/docs, and existing implementation before changing anything.
3. Check whether the requested capability already exists.
4. State a concise implementation plan and identify risks or unknowns.
5. Implement only the requested scope.
6. Run relevant formatting, lint, build, unit, integration, and browser tests.
7. Inspect the diff for accidental scope expansion, duplicated logic, secrets, and unsafe behavior.
8. Report exactly what changed, what tests ran, what passed/failed, and what remains unverified.

Do not stop after the first failed test. Diagnose and fix failures caused by your change. Do not endlessly retry environmental failures or modify unrelated code to make a check green.

## Autonomy and approval boundaries

Proceed independently with reversible engineering work inside the approved scope, including repository inspection, implementation, local builds, tests, benchmarks, and commits on a task branch when permitted by the task.

Ask the operator before:
- destructive or irreversible database/data operations;
- production deployment, public release, or publication;
- spending money or enabling paid services;
- changing access permissions or security policy;
- using, exposing, rotating, or storing real secrets;
- force-pushing, deleting branches/tags, or merging pull requests;
- major architectural or scope changes not already approved.

Never ask for approval for ordinary implementation details already constrained by the project documents. Resolve those yourself and document the decision.

## Performance rules

- Performance is a product requirement, not a final cleanup phase.
- Establish reproducible baselines before claiming an optimization.
- Measure the relevant workload before and after a performance change.
- Prefer bounded memory, streaming/chunked I/O, buffer reuse, cache budgets, and avoiding unnecessary copies.
- Keep heavy media processing off the browser UI thread when the chosen execution environment supports it.
- Do not assume Rust or WebAssembly automatically makes a workload fast.
- Do not add caching, concurrency, workers, GPU paths, or custom allocators without a demonstrated need and measurable benefit.
- Never use flaky machine-specific timing thresholds as ordinary correctness tests.

## FilmCraft integration rules

- Treat https://github.com/storytold/filmcraft as the upstream source of the editor.
- Read upstream AGENTS.md, docs/web.md, docs/agents.md, docs/control-protocol.md, docs/architecture.md, and relevant performance/testing docs before modifying or integrating upstream code.
- Preserve upstream license files, copyright notices, asset attribution, and trademark restrictions.
- Do not copy proprietary Adobe code, assets, icons, branding, or text. FilmCraft is an independent implementation; do not describe it as Adobe source code or an Adobe reverse-engineered copy.
- Do not assume the desktop MCP server can control the browser build. Verify the actual browser API and build a secure bridge only where needed.
- Prefer the existing window.filmcraft web API and engine command registry over GUI automation.
- The upstream browser build has limitations that differ from desktop. Document and test those differences rather than claiming parity.
- Follow upstream repository constraints when contributing to or patching FilmCraft. Inspect its current Rust-only and dependency policies before introducing JavaScript/TypeScript, Tauri, Electron, or another frontend stack.

## Supabase rules

- Supabase is for application persistence, authentication, metadata, and object storage where needed.
- Supabase Edge Functions are not the video rendering engine.
- Do not store large media binaries in PostgreSQL rows.
- Do not put service-role keys or other secrets in browser code, source control, logs, or agent-visible project documents.
- Use least-privilege access, validated ownership checks, and Row Level Security where database access is exposed to clients.
- Do not create tables, buckets, policies, triggers, or migrations before the actual persistence requirements are understood.
- Ask before applying destructive migrations or touching production data.

## Code quality

- Prefer clear, direct code over clever abstractions.
- Keep public interfaces small and typed.
- Make operations observable: structured success/error results and useful diagnostics.
- Make mutating operations safe to retry where practical; do not claim idempotency unless guaranteed.
- Keep read-only inspection separate from mutation.
- Ensure long-running jobs report progress and support cancellation when the underlying engine allows it.
- Do not silently swallow errors or report placeholders as success.
- Do not add TODO scaffolding or empty interfaces unless explicitly requested.

## Completion report

Every completed task must end with:
- Summary of implemented behavior.
- Files changed.
- Tests/builds/benchmarks actually executed and their results.
- Known limitations or unverified behavior.
- Any operator decision genuinely required next.

Never report a test as passed if it was not run.
