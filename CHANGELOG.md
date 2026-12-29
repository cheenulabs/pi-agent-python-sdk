# Changelog

## Unreleased

### Changed

- Advance the independent experimental Durable baseline and all four host pins
  to Pi 1.12.0. Upstream fixes compaction output limits and shell timeout details;
  the SDK host protocol and SQLite/task schema versions are unchanged.
- Advance the tested coding-agent baseline to Pi 1.12.0; minimum remains 0.85.1.
  Strict-version users must install Pi 1.12.0 separately. Protocol/runtime source
  fingerprints are unchanged; no Python RPC migration is required.
- Advance the tested coding-agent baseline to Pi 1.11.0; minimum remains 0.85.1.
  Strict-version users must install Pi 1.11.0 separately. Extensions registering
  tools late must use Pi's `registerPendingNamespace()` instead of relying on
  codemode's `reachesTools`. The independent Durable baseline is unchanged.
  Pi owns its settings migrations, telemetry
  removal and session storage fixes; no Python RPC migration is required.
  Pass an explicit `--session-dir` through `extra_args` when new/fork/clone
  files must remain in custom storage after opening a session file.
- Add optional wire annotations for bash `fullOutputError` and usage/model-cost
  `imageOutput`, preserving upstream metadata without changing usage totals.

## 0.4.0

### Added

- `pi_agent.testing.FakePi` and `FakeReply`: a scripted fake Pi executable for
  testing code that uses the real clients without a model, credentials, or
  Node.js. Python runtime dependencies remain zero.
- `pi_agent.headless_args()` builds opt-in `extra_args` for unattended runs:
  Pi discovery, `SYSTEM.md`/`APPEND_SYSTEM.md` prompt files (unless
  `prompt_files=True`), MCP, and startup network work are disabled, and only
  named tools, extensions, and skills load. Client defaults are unchanged.
- `RunResult.raise_for_incomplete()` and `PiIncompleteRunError` reject a final
  stop other than `stop`, or blank text, while preserving partial work.
- `pi_agent.AgentConfig` writes models, settings, and credentials supplied in
  code to a private temporary agent directory and returns the matching client
  environment.

### Changed

- Advance the tested coding-agent baseline from 1.5.2 to 1.6.0, retaining the
  0.85.1 minimum. Strict-version users must install Pi 1.6.0 separately. The
  experimental Durable baseline remains 1.5.2.
- The outbound `max_record_bytes` error names `Limits.max_record_bytes` and
  explains that the limit also covers Pi's echoed prompt; the docs describe the
  headroom needed for large prompts. Behaviour is unchanged.
- Update README examples for the new helpers and pin documentation links to
  v0.4.0.

### Fixed

- Accept an inbound record exactly at `max_record_bytes` when its CRLF ending
  arrives in separate chunks, instead of closing the client.
- Extension UI dialogs with a zero, negative, non-finite, or boolean `timeout`
  no longer get an immediate local deadline; zero means no timer, as in Pi.

## 0.3.0

### Added

- Experimental `pi_agent.durable` sync/async clients for the original upstream
  Durable Harness: idempotent submissions, watches and crash recovery through a
  caller-supplied Node host. Python runtime dependencies remain zero.
- `pi_agent.coding` as the primary namespace for the existing coding-agent
  clients. Top-level imports remain supported and silent.
- Optional `PiCommandError.code` passthrough for upstream command error codes.

### Changed

- Advance the tested coding-agent baseline from 1.5.0 to 1.5.2, retaining the
  0.85.1 minimum. Strict-version users must install Pi 1.5.2 separately.
- Update README examples to the released `pi_agent.coding` namespace and pin
  documentation links to v0.3.0.

## 0.2.7

### Changed

- Advance the reviewed Pi baseline from 1.4.0 to 1.5.0, retaining the 0.85.1 minimum.
  Strict-version users must align their separately installed runtime with 1.5.0.
- Annotate optional package changelog paths and provider-reported cost provenance.
  Preserve supplied cost totals and raw metadata; tool schema/coercion, provider auth,
  session persistence and rendering behavior remain Pi-owned. RPC commands and event
  discriminators are unchanged.

## 0.2.6

### Changed

- Advance the reviewed Pi baseline from 1.3.0 to 1.4.0; keep the 0.85.1 minimum.
  Strict-version users must align their separately installed runtime with 1.4.0.
  RPC commands and wire shapes are unchanged; compaction, recovery, tool
  restoration, provider identity, and classifier behavior remain Pi-owned.

## 0.2.5

### Changed

- Advance the reviewed Pi baseline from 1.0.0 to 1.3.0; keep the 0.85.1 minimum.
  Strict-version users must align their separately installed runtime with 1.3.0.
- Annotate Pi timing, malformed tool arguments, per-thinking-level sampling,
  and settlement abort metadata. `AgentSettledEvent` now represents settlement
  separately from `EmptySessionEvent`.
- Resolve and validate the upstream version tag when npm omits `gitHead`, and
  fingerprint the extracted model/provider schemas without approving source drift.
- Recognize Pi's `--no-mcp` flag and document its changed tool-filtering and
  Azure provider behavior.

## 0.2.4

### Added

- Describe Pi 1.0.0 input dispositions, assistant thinking levels, nested tool
  call records, parent tool-call IDs and model type in the typed wire annotations.
  New fields remain optional where older supported runtimes omit them.

### Changed

- Update the tested Pi runtime from 0.87.0 to 1.0.0, retaining 0.85.1 as the minimum.
  Python `prompt`, `steer` and `follow_up` still return `None`; use `request()`
  for the response envelope and `data.disposition`.
- Refresh the TypeScript behavior contract and extend parity coverage for
  prompt streaming behavior and Pi 1.0.0 metadata.
- Update development tools and pinned CI actions.

## 0.2.3

### Added

- Describe Pi 0.87.0 context-edit session entries and optional model image input
  limits in the typed wire annotations. Both remain Pi-owned behavior; unknown
  fields continue to pass through unchanged.

### Changed

- Update the tested Pi runtime to 0.87.0, retaining 0.85.1 as the minimum.
- Refresh the README's quick start, branding, and demonstration video.

## 0.2.2

### Changed

- Update the tested Pi runtime to 0.86.1, retaining 0.85.1 as the minimum.

## 0.2.1

### Added

- Stop process observations without closing Pi, then drain buffered records;
  report scoped stop, discard, overflow, and process termination separately.

### Fixed

- Drain the ready queue in each blocking iterator transfer to avoid finite-burst
  overflow caused by repeated partial transfers. Queue limits remain unchanged;
  the additional batch is bounded by the same count and byte budgets.
- Allow sequential async stream iterator reuse while retaining concurrent-reader
  and result-drain protections.
- Keep a healthy client usable after locally rejected, unsent input, without
  relaxing ownership or cleanup for commands that may have reached Pi.

### Changed

- Update the tested Pi runtime to 0.86.0, retaining 0.85.1 as the minimum.
- Clarify Python interface choice, async event consumption, and structured-output
  boundaries; demonstrate thinking, tool events, and unknown metadata.
- Describe system transcript messages, session usage entries, compaction system
  snapshots, and model prompt-cache metadata in the wire annotations. Preserve
  legacy optional fields and raw metadata; Pi still owns transcript and cache behavior.

## 0.2.0

### Breaking changes

- `prompt()` returns `None` after checked acknowledgement. Use `request("prompt", ...)`
  for the response envelope and ID; `AcceptanceReceipt` is removed.
- `cycle_thinking_level()` and `export_html()` return their complete result
  dictionaries, preserving unknown fields. Read `result["level"]` or `result["path"]`.
- Session mutations invalidate cached identity without an implicit state query.
  Call `get_state()` explicitly when updated identity is needed.

### Added

- TypeScript-style listeners and settlement helpers: `on_event()`,
  `collect_events()`, `wait_for_idle()`, and `prompt_and_wait()` through both facades.
- Opt-in observation of original stderr/stdout bytes and all parsed RPC objects,
  with bounded queues and explicit completion/loss status.
- Subscriptions before startup, including extension events and startup failures.
- Maintained TypeScript command/event comparison for source checkouts and installed
  wheels across supported Python and operating-system versions.

### Fixed

- Stream events before prompt acknowledgement while still requiring successful
  acknowledgement and settlement before completing a result.
- Preserve UI callback causes; dialog expiry cancels only the dialog, and late
  handler answers cannot override it.
- Deliver buffered event prefixes before terminal failures; preserve overflow
  errors during concurrent blocking-context cleanup.
- Yield during finite output bursts and batch blocking reads; result-only runs
  no longer buffer discarded progress. Slow consumers still fail explicitly.
- Preserve JSON-escaped lone surrogates on outbound commands and UI replies.

- Share deadline validation across runs, commands, collectors, and limits; invalid
  types and integers too large for timers consistently raise `ValueError`.
- Document the retained run/stream conveniences and the reasons for their
  internal ownership, session, and cleanup rules.

## 0.1.0

- Introduce the `pi-agent-python-sdk` distribution with the `pi_agent` Python
  import. Users of earlier source checkouts must update their imports.
- Keep the standalone SDK scoped to core RPC with zero runtime dependencies;
  document loading caller-owned extensions through native Pi arguments.
- Prevent owned runs from claiming delayed events after low-level submissions.
- Bound retained run messages independently of event queues.
- Preserve unknown usage measurements, concatenate final text blocks directly,
  and measure run latency from submission to settlement.
- Reject malformed known text deltas while preserving unknown event variants.
- Add `AsyncPiClient` and `PiClient` with explicit methods for all 33 Pi 0.85.1 RPC commands.
- Add typed wire payloads, future-only event subscriptions, extension dialogs,
  streamed text, and settled results with session identity and observed usage.
- Preserve Pi configuration while owning process readiness, bounded I/O,
  checked failures, cancellation cleanup, and offline compatibility checks.
- Add deterministic subprocess tests and isolated real-Pi integration using a
  local faux provider, including retries, compaction, tools, and saved sessions.
- Add nine runnable examples and guides for the API, errors, compatibility,
  dependency updates, and releases.
- Add Python/platform CI, Dependabot, daily latest-Pi checks, reviewed source
  fingerprints, distribution inspection, and Trusted Publishing workflows.
- Verify published wheel and source hashes, and smoke-test index installations
  before promoting the same artifacts from TestPyPI to PyPI.
