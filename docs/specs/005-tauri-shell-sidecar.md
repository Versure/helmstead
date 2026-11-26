---
id: 005
title: Tauri shell that starts the core as a sidecar
status: approved         # draft | approved | built
type: feature            # feature | fix | chore | spike
plan-phase: 0            # docs/plan.md §8
branch: feat/005-tauri-shell-sidecar
---

# 005 — Tauri shell that starts the core as a sidecar

## Problem
Helmstead is a desktop app on paper only: the web app runs in a browser behind a dev proxy and the core is started by hand on a fixed port with a development token. There is no `apps/shell`, so nothing creates the session token for a real run, starts and stops the core, or gives the web app the core's address. The first Phase 0 acceptance criterion (plan §8) cannot be met, and ADR-001 (Tauri or Electron) is still unwritten.

## Outcome
One program starts Helmstead on Windows, macOS and Linux. The shell creates a session token, starts the bundled core on a random loopback port, and hands the address and token to the web app in its window; the status badge shows `Connected`. Closing the app stops the core, and so does killing the shell. A second start brings the running window to the front. If the core does not start, the window still opens and says so. Development in the browser (`nx serve web` + `nx serve core`) works as before. This closes the first Phase 0 acceptance criterion; no installers are produced yet.

## Acceptance criteria
Each one is testable and names how it is checked.

### Core: random port and announcement
1. Given the core has started listening, then it writes exactly one line `HELMSTEAD_CORE_LISTENING http://127.0.0.1:<port>` to stdout, with the port Kestrel actually bound (from `IServerAddressesFeature`), flushed at once. This happens on every start, also on the fixed development port. The line never contains the token. — *check:* Kestrel-backed xUnit test on `127.0.0.1:0` that reads the line and calls `/health` on that port with the token.
2. Given the core is started with `ASPNETCORE_URLS=http://127.0.0.1:0`, then it binds a free port chosen by the OS, `LoopbackBinding` accepts it, and the host check accepts that port and no other. `npx nx serve core` stays on `5108`. — *check:* xUnit tests (extends the Kestrel-backed host-check test of spec 004); `tools/dev/serve-core.spec.ts` still passes.

### Core: stopping with its parent
3. Given the core runs as a process, when its standard input reaches end-of-file (the parent closed the pipe or died), then the core shuts down gracefully (`IHostApplicationLifetime.StopApplication`) and the process exits within 5 seconds. Nothing read from stdin is interpreted. No configuration or environment variable switches the watch off. — *check:* xUnit test of the watcher with a stream the test closes; process-level check in the smoke test (criterion 22).
4. Given the tests start the core through `CoreApp`, and given the OpenAPI generator builds the app, then the stdin watch does not stop them: tests supply their own stream, and the generator never starts hosted services. — *check:* the existing test suite and `npx nx run api-contracts:check` pass unchanged.
5. Given `npx nx serve core`, then the launcher gives the core a stdin pipe that it keeps open and closes on exit, so a killed launcher no longer leaves a core behind on any OS. — *check:* unit test in `tools/dev/serve-core.spec.ts` with the stub in place of `dotnet`.

### Core: the webview's origin
6. Given `SessionChecks.AllowedOrigins`, then it holds exactly one origin, a constant chosen by the OS the core runs on: `http://tauri.localhost` on Windows, `tauri://localhost` on macOS and Linux. No configuration or environment variable can add to it. The build verifies both values against the current Tauri v2 documentation and the real webview (criterion 21). — *check:* xUnit tests per OS value, and a test that a value from configuration and environment is ignored.
7. Given a request with the allowed origin that passes host and token checks, then the response carries `Access-Control-Allow-Origin: <that origin>` and `Vary: Origin`, and no `Access-Control-Allow-Credentials`. Given any other origin, the response is `403` with no `Access-Control-*` header, as before. Given no `Origin`, no `Access-Control-*` header is sent. — *check:* xUnit tests for each case, including the allowed origin with a wrong token (`401`, with the CORS headers so the web app can read the status).
8. Given an `OPTIONS` preflight (`Access-Control-Request-Method` present) from the allowed origin with a valid `Host`, then the checks answer it themselves with `204` and `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers: authorization, content-type` and `Access-Control-Max-Age`, without a token, and the request never reaches routing or an endpoint. This is the only request answered without a token; a preflight from any other origin or with a foreign `Host` stays `403`. — *check:* xUnit tests, including one that an endpoint mapped for `OPTIONS` is not invoked, and the walk over every endpoint of spec 004 still expecting `401` for non-preflight requests.
9. Given the order of the checks, then it is still host, origin, token, they are still the outermost startup filter, and nothing is logged from the headers. — *check:* the existing tests of spec 004.

### Core: the sidecar binary
10. Given `npx nx run core:publish`, then it produces a self-contained, single-file executable of `Helmstead.Core.Api` for the host's runtime identifier (no trimming, no Native AOT), named and placed as Tauri's `externalBin` expects (`helmstead-core-<target-triple>[.exe]`), in a folder ignored by git. `appsettings.Development.json` is not part of it. — *check:* the shell build and the smoke test use it on all three OSes; a workspace test that the output folder is git-ignored.

### Shell: project and guard rails
11. Given the workspace, then `apps/shell` is an Nx project `shell` with a Tauri v2 app (Rust), the tag `scope:shell` and the targets `lint` (`cargo fmt --check` and `cargo clippy -- -D warnings`), `test` (`cargo test`), `build` (depends on `web:build` and `core:publish`; builds the app with `--locked` and without installer bundles) and `serve` (builds web and core and runs the shell against the built web app, no dev server). `scope:shell` may import nothing and nothing may import it. The Rust toolchain is pinned in `rust-toolchain.toml`; `Cargo.lock` is committed. — *check:* `tools/workspace/scope-tags.spec.ts` and the boundary fixtures in `tools/eslint/boundaries.spec.ts` extended for the new scope; `node scripts/sdlc/verify.mjs` runs the shell targets.
12. Given the shell's dependencies, then the Rust crates named in `Cargo.toml` are only crates published by the Tauri project (`tauri`, `tauri-build`, `tauri-plugin-single-instance`) and what the criteria below strictly need from the Rust ecosystem's base crates (for example `serde`, `getrandom`); `tauri-plugin-shell` is not used. New npm packages are `@tauri-apps/cli` (dev), `@tauri-apps/api` (shipped) and the WebDriver test runner (dev), and pass the licence check. The PR lists every direct dependency added, with its licence. — *check:* `node tools/supply-chain/cli.mjs licenses`; spec-reviewer reads `Cargo.toml` against the PR list.

### Shell: starting the core
13. Given the app starts, then the shell makes 32 random bytes from the OS random source, base64url-encodes them without padding (43 characters), and starts the bundled core with `std::process::Command`: stdin and stdout piped, an environment built explicitly (`env_clear`, then only what the core needs, `HELMSTEAD_SESSION_TOKEN`, `ASPNETCORE_URLS=http://127.0.0.1:0` and `ASPNETCORE_ENVIRONMENT=Production`), no shell in between, no console window on Windows. The token is never put in the shell's own environment, on a command line, in a file or in any log or panic message. — *check:* Rust unit tests of the token (length, alphabet, two calls differ) and of the command builder (environment contents, arguments); a test that the `Debug` output of the session type does not contain the token.
14. Given the core was started, then the shell reads its stdout line by line, takes the address from the first `HELMSTEAD_CORE_LISTENING` line, accepts it only if it is `http://127.0.0.1:<port>` with a port from 1 to 65535, ignores every other line, and then calls `GET /health` with the token until it answers `200`. If the line or the `200` has not arrived 15 seconds after the start, or the core exits first, the start has failed: the shell stops the core (criterion 17) and remembers the failure. — *check:* Rust unit tests of the line parser (valid line, other host, name instead of IP, bad port, noise before the line) and of the start sequence against a stub program for: success, no line, exit before the line, health never `200`.
15. Given a second start of Helmstead while it runs, then the second process exits without starting a core, and the first window is shown, un-minimised and focused. — *check:* smoke test on all three OSes: after a second start there is still exactly one core process and one shell process.

### Shell: stopping the core
16. Given the user closes the window or quits the app, then the app exits (on macOS too: closing the last window quits) and the shell first closes the core's stdin, waits up to 5 seconds for it to exit, and kills it only after that. — *check:* Rust unit test of the stop sequence against a stub that exits on stdin EOF and one that ignores it; smoke test (criterion 22).
17. Given the shell process dies without running its exit code (crash, `kill -9`, Task Manager), then the core exits by itself within 5 seconds through criterion 3. — *check:* smoke test (criterion 22).

### Shell: the window and its permissions
18. Given the shell's configuration, then: there is one window, loading only the bundled web app; the content security policy has no remote host and no `unsafe-eval`, and `connect-src` allows only the app itself, Tauri's IPC and `http://127.0.0.1:*`; navigation to any other origin is refused; `withGlobalTauri` is off; and the only capability, for the main window only, permits the one app command `core_session` and nothing else (no plugin permissions, no file system, no shell, no HTTP). — *check:* a workspace test that reads `tauri.conf.json` and `capabilities/` and asserts each point; security-reviewer.
19. Given the web app calls the command `core_session`, then it resolves when the start has succeeded, with `{ baseUrl, token }`, or rejects when the start has failed, with a fixed error that contains no detail of the core's output. It answers every call the same way for the whole run. — *check:* Rust unit tests of the command for the waiting, succeeded and failed states.

### Web app
20. Given the web app runs inside the shell (detected by Tauri's IPC being present), then it renders at once with the badge on `Connecting`, calls `core_session` once through `@tauri-apps/api`, and afterwards the interceptor of spec 004 sends requests to that base URL with that token. The token is held in memory only: never in `localStorage`, `sessionStorage`, a cookie, the URL or a log. If the command rejects, the status is the new `{ state: 'failed' }` in `@helmstead/system-model`, shown as the danger tone with the label `Core did not start`, the title `Restart Helmstead to try again` and no Retry button, announced through the existing `role="status"` region and not by colour alone. Outside the shell nothing changes: empty base URL, no token, the dev proxy. The IPC call lives in `@helmstead/system-data-access`; `apps/web` gains no logic beyond wiring. — *check:* unit tests with a fake IPC for success, rejection and no shell; component test of the badge state; screenshot of the `failed` badge in both themes in the PR.

### End to end
21. Given the built app on Windows and Linux, when a WebDriver session (`tauri-driver`) starts it, then the status badge reads `Connected` within 15 seconds, which proves the real webview's origin, the CORS headers, the preflight and the token hand-over together. On macOS, where Tauri has no WebDriver, the same is shown by one screenshot of the running app in the PR (taken by the CI job if the runner allows it, otherwise by the owner before approving; the PR says which). — *check:* `npx nx run shell:e2e` in CI on Windows and Linux (under a virtual display on Linux); the macOS screenshot.
22. Given the built app on Windows, macOS and Linux, when the smoke test starts it, then a core process appears as a child of the shell and answers `/health` with `200` only when the token is sent (`401` without); after the app is asked to quit, no core process is left within 10 seconds; and after a fresh start and a hard kill of the shell, no core process is left within 10 seconds. The test prints the time from start to a healthy core, as a first measurement against the 3-second budget of plan §6; it does not fail on it. — *check:* `npx nx run shell:e2e` in CI on all three OSes. The test talks to loopback only and is not a live test.
23. Given `.github/workflows/ci.yml`, then the `verify` job on each OS installs the pinned Rust toolchain and, on Linux, the system packages Tauri needs, caches Cargo's registry and build output with `actions/cache`, and runs the smoke test after `verify.mjs`. The job list and the `ci` gate job are unchanged; no new third-party action is added. — *check:* `tools/workspace/ci-workflow.spec.ts`, extended for the new steps.

### Documentation
24. Given `docs/adr/`, then `001-desktop-shell-tauri.md` records: Tauri v2 over Electron and why (plan §3.2), that the owner decided without a separate spike and that this spec's CI run on three OSes is the evidence for sidecar management, that keychain integration is proven in the SQLite/keychain spec and the ADR is revisited if that fails, how the core is started and stopped (std process, stdin watch, no auto-restart, single instance), how address and token reach the web app (IPC command, memory only), the window's CSP and capability, the self-contained single-file core, the development workflow (the shell always loads the built web app; no dev origin in the core), and the limits: no WebDriver on macOS, no installers or signing yet. — *check:* spec-reviewer.
25. Given the other documents, then: ADR-006 describes the allowed origin per OS, the CORS headers and the preflight as the one tokenless answer, and its "What spec 005 adds" section says it is done; ADR-005 says Cargo dependencies are locked but not yet checked for licences and advisories, and that spec 006 adds that; ADR-002 lists `scope:shell`; ADR-004's sentences about `CORE_BASE_URL` and the shell's CSP match what was built; plan §11 marks "Tauri or Electron" as decided with a link to ADR-001; `CLAUDE.md` gains the commands to run, test and smoke-test the shell and what a developer must install (Rust, Linux packages). — *check:* spec-reviewer.

## Out of scope
- Cargo in the supply-chain policy: licence tiers and advisory checks for crates, `dependency-policy.json` and its schema. That is spec 006, built directly after this one. Until then crates are pinned by `Cargo.lock` and built with `--locked`.
- Installers, bundles as CI artifacts, code signing, notarisation and auto-update (plan §11, distribution).
- Restarting a core that crashed, and rotating the token within a run. A crashed core shows as `Core unreachable`.
- Hot reload inside the shell, and any development origin in the core's allowed-origins list.
- Keychain integration, SQLite, log files and the settings page (other Phase 0 specs). The core's stderr and other stdout lines are passed to the shell's stderr and not stored.
- The navigation layout of plan §5 and a dashboard; the smoke test checks the status badge.
- Token transport for SSE and WebSocket (decided with the first streaming endpoint).
- Enforcing the performance budget of plan §6; this spec only prints a first measurement.
- Tray icon, menus, deep links, multiple windows, an app icon beyond Tauri's default.

## Decisions from the interview
- How to cut the work → 005 is the shell with everything it needs in the core and the web app; Cargo in the supply-chain policy becomes its own spec 006. 005 will still be above 1000 changed lines and is high risk anyway.
- The time between 005 and 006 → accepted: crates are on `main` unchecked until 006, which comes next. `Cargo.lock` is committed, builds use `--locked`, direct crates come from the Tauri project, the gap is named in ADR-005 and the PR. Nothing is shipped to users yet.
- How address and token reach the web app → a Tauri command over IPC, asked once at startup; the shell answers when the core is healthy. Why: Tauri only accepts IPC from the app's own origin, so a foreign page can never get the token.
- The core binary → self-contained, single-file, no trimming. Why: nothing for the user to install, and no reflection limits for EF Core later.
- Smoke test → process checks on all three OSes, plus the UI through WebDriver on Windows and Linux; macOS UI by one screenshot, recorded as a limit in ADR-001.
- Orphaned core → the core watches its stdin and stops at end-of-file; graceful stop is closing stdin, waiting 5 seconds, then kill. Same code on all OSes; `nx serve core` uses it too.
- Core does not start or crashes → report, do not restart. Failed start: the window opens and the badge says `Core did not start`. One token and one port per run, as in ADR-006.
- Development → the shell always loads the built web app. Daily UI work stays in the browser with the two dev servers. No dev exception in the origin check.
- Second start → single instance; the running window comes to the front (`tauri-plugin-single-instance`).
- Starting the process → Rust's standard library, no `tauri-plugin-shell`; the webview gets no right to start processes.
- Installers → none in this spec.

Already decided in spec 004 (not asked again): Tauri v2 without a spike; the token in `HELMSTEAD_SESSION_TOKEN`; the core binds port 0 itself and reports the port on stdout; the shell waits on `/health` with the token.

Defaults chosen while writing (not asked, sensible and reversible):
- Announcement format → one line `HELMSTEAD_CORE_LISTENING http://127.0.0.1:<port>`; the shell asks for port 0 through `ASPNETCORE_URLS`.
- Timeouts → 15 seconds to a healthy core, 5 seconds for a graceful stop.
- Allowed origin → one constant per OS rather than both on every OS.
- Preflight → answered by the session checks themselves, not by ASP.NET Core's CORS middleware: no endpoint is reachable without a token and no CORS policy can be configured wider.
- New Nx tag `scope:shell` that may import nothing.
- macOS → closing the window quits the app.
- The smoke test is its own target (`shell:e2e`), run in CI after `verify.mjs`, not part of local `verify.mjs` (it needs a display).
- Cargo cache with `actions/cache`, no new third-party action.

## Risk forecast
High risk. The owner will want to look at:
- **Security** — everything in `apps/shell/`: token creation and that it appears in no log, environment or file; the child's environment and how the binary path is resolved; the stdout parser (it reads untrusted text); `tauri.conf.json` (CSP, navigation) and `capabilities/` (only `core_session`). In the core: the allowed origin per OS, the CORS headers, and the preflight, which is the first answer given without a token. In the web app: where the token is held.
- **Architecture** — the new project and the `scope:shell` tag with its boundary rule and fixtures; changes under `Shared/Session/`; the `core:publish` target and other `project.json` changes; ADR-001 and the edits to ADRs 002, 004, 005, 006 and the plan; the new `failed` member of `SystemStatus`.
- **Pipeline** — `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`; new npm packages and `package-lock.json`; `.github/workflows/ci.yml` (Rust, Linux packages, cache, smoke test, longer runs on three OSes); `CLAUDE.md`. Rust dependencies have no licence or advisory check until spec 006.
- **Data** — none.
- **Size** — expected above 1000 changed lines.

## Notes for the build
- Plan §3.3, §6, §9, §10 rule 3 and rule 6; ADR-006 (all of it, especially "What spec 005 adds" and the note on the native environment block); ADR-004 on `CORE_BASE_URL` and CSP; ADR-005.
- Verify against the current Tauri v2 documentation before implementing (plan §10 rule 3): the webview origin per OS (`http://tauri.localhost` on Windows unless `useHttpsScheme` is set, `tauri://localhost` elsewhere), how app commands are restricted by capabilities (an app manifest in `build.rs` may be needed for the capability to gate `core_session`), `externalBin` naming, `--no-bundle`, and `tauri-driver` setup per OS.
- The webview must be allowed to fetch `http://127.0.0.1:<port>` from its origin on all three OSes (mixed content from `tauri://` on WKWebView and WebKitGTK; Private Network Access preflights in WebView2, which may need `Access-Control-Allow-Private-Network`). If a webview refuses and the only way out is a different transport (a proxy through IPC, a custom protocol, HTTPS on loopback), stop and ask: that changes the security design.
- A fetch with an `Authorization` header from the webview's origin is always preflighted, and the preflight carries no token: criterion 8 is what makes the app work at all.
- `SessionChecks.AllowedOrigins` is documented as a constant; keep it non-configurable when it becomes OS-dependent.
- `CORE_BASE_URL` and `CORE_SESSION_TOKEN` are plain injection tokens today, but the values now arrive asynchronously after the first render. How the data-access lib holds them is the build's choice, as long as criterion 20 and the interceptor tests of spec 004 (prefix rule) hold; list it under "Decisions I made".
- Prefer not adding an HTTP client crate for the one `/health` call if a small request over `std::net::TcpStream` does it; if a crate is needed, say so in the PR.
- Never write a literal token in a test or fixture (Rust, .NET or TypeScript): build it at runtime, or the secret scan blocks the commit.
- `verify.mjs` runs `nx run-many -t lint test build check`, so the shell's `build` compiles Tauri on every OS in CI; make the Cargo cache work before judging CI time. Check that the Stop hook's `verify` stays usable locally.
- The cloud build container has `cargo` but may lack the Linux webview packages and a display; Windows and macOS are proven by CI only.
- Badge: Helm design system StatusPill, as in specs 002 and 004. No new mockup.

## Open questions
