# Video Harness — Initial Architecture

## Architectural intent

Keep the MVP thin. FilmCraft remains responsible for editing behavior. Video Harness provides the secure session boundary and the services needed for an external agent to operate the browser editor.

Do not build a second editing engine or a generic orchestration platform.

## Conceptual components

### FilmCraft Web

Upstream repository: https://github.com/storytold/filmcraft

Relevant upstream paths/docs to verify against the selected commit:
- apps/filmcraft-web
- docs/web.md
- docs/agents.md
- docs/control-protocol.md
- docs/architecture.md

FilmCraft's web target compiles the same Rust engine and egui UI to WebAssembly. Its browser-specific API is exposed through window.filmcraft. Inspect the actual API surface, supported commands, and browser limitations; do not infer them from desktop MCP behavior.

### Video Harness Agent Interface

A narrow, typed interface through which an external agent can:
- establish an authorized session;
- discover tools and command schemas;
- inspect editor/project state;
- invoke editor commands;
- receive structured results and errors;
- observe long-running jobs;
- request visual verification;
- close or release the session.

Prefer the upstream command registry and browser API. Add only the minimum bridge required to make the browser instance reachable safely from an external agent.

### Browser Editor Session

The active FilmCraft Web instance. The browser owns the editor UI and browser-managed resources such as picked files, WebAssembly memory, WebCodecs, WebGPU/WebGL, WebAudio, and OPFS where supported.

Do not assume a remote server can directly read browser-local files. File handles, permissions, reload behavior, and media persistence must be explicitly handled.

### Supabase

Planned responsibilities:
- user/session authentication where required;
- project metadata and ownership;
- project document persistence if not already adequately handled by FilmCraft's own save/recovery mechanisms;
- media/object storage where remote persistence is required.

Supabase is not the editing engine and must not be used to perform long-running video rendering in Edge Functions.

Avoid duplicating FilmCraft's project model in PostgreSQL. Store the project document as a versioned file/object when that is simpler and safer; use relational records for ownership, indexing, and lifecycle metadata only when needed. Confirm the actual FilmCraft project format and save behavior before designing schemas.

### Optional native processing worker

Not an MVP assumption. FilmCraft Web's current threading and processing limitations may require native processing for specific workloads in the future. First measure and classify browser limitations. Introduce a Rust worker only for a demonstrated capability/performance gap and only after the operator approves the scope.

## Control flow

1. Agent authenticates with the Video Harness control endpoint.
2. Harness authorizes the agent for a specific editor session/project.
3. Agent requests tool discovery or project inspection.
4. Harness forwards an allowed structured operation to the correct browser editor instance.
5. FilmCraft executes through its existing command system.
6. Harness returns the actual result, error, or job identifier.
7. Agent inspects the changed state and optionally requests a preview frame.
8. Agent starts/monitors export and receives final status.

A request being accepted or queued is not equivalent to the edit/export being complete.

## Trust boundaries and security

Treat the browser editor, external agent, backend, and storage as separate trust boundaries.

Requirements:
- Authenticate and authorize every external control session.
- Bind each session to an explicitly authorized project/editor instance.
- Validate tool names, command identifiers, parameter shapes, payload sizes, and file references.
- Use an allowlist or upstream command metadata to control which commands are exposed.
- Do not expose arbitrary filesystem paths or unrestricted browser evaluation.
- Do not forward raw untrusted strings into shell commands.
- Keep service-role credentials server-side only.
- Enforce project ownership in database/storage policies.
- Use short-lived session credentials where appropriate.
- Avoid logging tokens, signed URLs, private media contents, or sensitive payloads.
- Apply timeouts, request-size limits, and concurrency limits.
- Separate read-only inspection from mutations.
- Mark destructive operations and require explicit authorization where necessary.

The desktop FilmCraft control protocol's loopback/token protections do not automatically secure a browser bridge. Design and test the bridge independently.

## Data ownership

FilmCraft owns its editing document model and timeline semantics.

Video Harness owns:
- agent session metadata;
- authorization mapping;
- external project ownership/index records, if required;
- integration job metadata not already provided by FilmCraft;
- references to remote project/media objects.

Do not create parallel representations of clips, tracks, effects, keyframes, or transitions in Supabase unless a concrete query/use case requires a derived index.

## Browser-specific constraints

Read upstream docs/web.md before implementation. The currently documented web target includes:
- a WASM web build using eframe/egui;
- WebGPU with WebGL2 fallback;
- browser-specific media services and OPFS recovery;
- WebCodecs where supported;
- cooperative single-threaded work for decoding/rendering/mixing/export in the current build;
- some thread-dependent commands unavailable on web;
- window.filmcraft as the browser agent/test API.

These details may change upstream. Verify them at the exact commit used by Video Harness and record that commit.

## Architectural decision rule

Before adding a service, crate, worker, queue, abstraction, database table, or dependency, answer:
1. Which explicit MVP requirement needs it?
2. Does FilmCraft or the existing platform already provide it?
3. What is the smallest implementation that satisfies the requirement?
4. What measurable benefit or necessary safety property does it provide?
5. What operational cost does it introduce?

If there is no concrete answer, do not build it.
