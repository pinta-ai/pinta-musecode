# Changelog

## 0.4.6-rc.1 - 2026-12-06

### Changed

- Bundle Core `0.14.0-rc.1` (PTA-1030). A guarded span also carries the hook process's own
  cost when the guard result is attached: `pinta.hook.decision_ms` (ms since process
  start), `pinta.hook.cpu_ms` and `pinta.hook.max_rss_bytes`, so the Pinta Manager can
  report hook cost per tool call. The metadata-only retry copy keeps them. No change to
  decisions or to what is collected.

## 0.4.5-rc.2

### Changed

- Bundle Core `0.13.0-rc.1`. Core no longer detects or masks: spans carry the original text plus a
  `pinta.mask_hints` attribute, and the Pinta manager masks. No `pinta.facts` / `pinta.credential_matches`.
- Removed `src/core/redact.ts` (re-exported APIs that Core removed).

## 0.4.5-rc.1

### Changed

- Bundle Core `0.12.0-rc.1`. Core now optionally sends the original guard copy (no `pinta.facts`)
  only when the manager-written guard endpoint carries `?guard_copy=original` and is loopback.
  No behavior change otherwise.

## 0.4.4 - 2026-11-27

### Changed

- Stable release of `0.4.4-pta1010.1`. Bundles Core `0.11.1`, which is the same code as
  Core `0.11.1-pta1010.2`. No behavior change from the Stage candidate.

## 0.4.4-pta1010.1

- Bundle Core `0.11.1-pta1010.1` for bounded Fetch-mode and CLI-option semantics
  and OpenAI-key token boundaries, including Acorn's MIT notice.
- Preserve returned-secret provenance in post-tool telemetry without assigning
  completed-input secrets to the output. Real secrets are still masked.
- Default shadow mode, opt-in pre-action enforcement and guard budgets are
  unchanged; no after-tool blocking channel is claimed or added.
- This Stage candidate requires explicit compatible catalog approval rather
  than changing production stable selection.

## 0.4.3

### Changed

- `@pinta-ai/core` 0.11.0 (PTA-735). 16,384바이트 이상 긴 입력은 guard 판정을 최대 3초 기다린다(요청 쪽만, 짧은 입력은 그대로). 이전에는 긴 명령의 판정이 마감에 걸려 판정 없이 통과할 수 있었다. 서버로 보낼 사본만 새 모양까지 가리고, guard 가 판정할 사본은 그대로 둔다.

## 0.4.2

### Fixed
- Return opt-in tool denials without waiting for collector network IO, retaining
  original redacted evidence through bounded retry-queue persistence (PTA-588).
- Bundle `@pinta-ai/core` `^0.9.2` to distinguish mysql-family short-password
  options from ordinary `find -path` and `find -print` arguments (PTA-515).

### Compatibility
- Default shadow observation is unchanged and is not enforcement. This release
  does not add native CLI proof or after-tool output blocking.
- Guard budgets, existing transport limits and guard/export ordering remain
  unchanged.

## 0.4.1

### Changed
- `@pinta-ai/core` `^0.8.0` → `^0.9.0`. The guard request now declares this
  adaptor's own timeout (10s) as `x-pinta-guard-budget-ms`, so the manager
  bounds its work — the backend package check in particular — by the number
  the caller actually waits rather than by a copy of it in the manager's repo.
  The value is unchanged, so the manager's behavior for this adaptor is too;
  the point is that a future change to `TIMEOUT_MS` needs no manager change.

### Compatibility
- Pinta Manager 0.1.11 or later remains the guard-payload floor. Managers
  before 0.1.10 ignore the header.

Refs PTA-579.

## 0.4.0

### Changed
- Keep the existing event-local scalar `muse.model` forwarding and add
  `muse.model_source=reported:model`. A reported selection, including on
  `PostLLMCall`, is not asserted to be the provider's actual response identity.
- Preserve raw model evidence while omitting blank, placeholder, non-string
  and JSON-prefixed IDs, including malformed/truncated strings starting with
  `{` or `[` after trimming.
- Add regression and built CJS/ESM loopback OTLP coverage for all event
  envelopes, switches, subagents, absent models, guards and redaction.

### Compatibility
- Pinta Manager 0.1.11 or later remains the guard-payload compatibility floor;
  `@pinta-ai/core` remains `^0.8.0`. No new required envelope fields or additional
  desktop upgrade are needed.
- LLM-event opt-in, guard/shadow behavior, internal-tool exemptions and event
  counts are unchanged. Missing models are not inferred from prior events,
  parents, subagents or transcripts; no model cache or I/O is added.

Refs PTA-524.

## 0.3.0

### Changed
- The guard is asked about the span, not about a summary of it. Until now the
  `PreToolUse` gate assembled a five-field `GuardInput` (tool name, input, working
  directory, hook, session) beside the span that carried the same facts under
  `muse.*`, and the two were free to drift — `cwd` (PTA-176) and the hook name
  (PTA-207) were on the span and missing from the summary. Now the span is built
  first, `POST /guard/evaluate` receives that OTLP payload unwrapped, the manager
  projects it through the same AgentEvent assembly the backend stores it with,
  and the verdict is attached to the same object before it is relayed — the span
  the manager judged is the span the backend stores, `spanId` included.
  Requires Pinta Manager 0.1.11 or later; an older manager answers `400` and the
  gate fails open (`pinta.guard.fail_open_reason: error`), a newer manager that
  refuses a body answers `410`, recorded as `refused`.
- `@pinta-ai/core` `^0.6.0` → `^0.8.0` (`evaluateGuard(payload)`, `attachGuard`).

## 0.2.0

- Version derived from one literal (`src/core/version.ts`); the build fails on drift.

## 0.1.2

### Fixed
- Every span emitted by 0.1.1 reported `telemetry.sdk.version: 0.1.0`, and the
  guard `User-Agent` was still `pinta-musecode/0.1.0` — two separate literals,
  each guarded only by a `// keep in sync with package.json` comment, and both
  drifted. The first failed on the very first version bump.
  Both values are *stored* by their consumers rather than just inspected, which
  is why neither drift was visible locally: aware-backend persists the SDK
  version verbatim (`ingest.parser.ts` → `telemetrySdkVersion`), and the
  manager parses `pinta-musecode/<version>` from the `User-Agent` to attribute
  guard calls per adaptor. So spans from the *fixed* 0.1.1 were being
  attributed to 0.1.0 — the version with the OTLP endpoint bug — and guard
  traffic was misattributed the same way.
  Neither defect affected behaviour: span routing keys off the explicit ingest
  type, not the SDK version. They were data-accuracy defects, which made
  "which adaptor version produced this?" unanswerable from stored data —
  exactly the question you have to answer to confirm a fix rolled out.
  Found by enrolling the real published 0.1.1 through the real manager and
  running the real `muse` binary.

### Changed
- There is now exactly one version literal in `src/`, in `src/core/version.ts`.
  `otlp.ts` re-exports it and `guard.ts` derives its `User-Agent` from it.

### Added
- `tests/core/version.test.ts` checks that constant against `package.json`
  **and** scans `src/` for any other literal of the same shape. Pinning one
  more constant would have left the pattern that produced two identical bugs
  intact, so the pattern is what the test bans. Host-binary references like
  `muse 0.1.0-R708.1` are deliberately not matched — they record what was
  measured, not what ships.

## 0.1.1

No code change. Cut so the catalog can ship a corrected manifest: published
manifests are immutable (`pinta-catalog` blocks in-place edits, because a
manager verifies the sha256 it already has), so the env-key fix needs a new
version to land on.

### Fixed
- The manifest template in `PUBLISHING.md` mapped `relay-endpoint` to
  `OTEL_EXPORTER_OTLP_ENDPOINT`, and the catalog entry was copied from it.
  `relay-endpoint` resolves to the **complete** traces URL, and that variable is
  the non-signal *base* URL — an exporter appends the signal path to it and
  posts to `/v1/traces/v1/traces`. The sidecar relay serves only
  `POST /v1/traces`, so every span was dropped while enrollment reported
  success and the hooks file looked correct. Measured by firing a real
  `SessionStart` hook through each variable:
  `OTEL_EXPORTER_OTLP_ENDPOINT` → `/v1/traces/v1/traces`,
  `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` → `/v1/traces`.
  `README.md` already documented the `_TRACES_` form, so the two files
  disagreed and the wrong one is what shipped.

## 0.1.0

Initial scaffold — stage 1 (observation) of the MuseCode adapter plan.

### Added
- Hook dispatch for all twelve Muse Code lifecycle events, with event-name
  resolution from **both** argv and the stdin payload (argv wins).
- OTLP export with the `musecode` ingest discriminator and `muse.*` attributes,
  reusing `@pinta-ai/core` for redaction, transport, retry queue, and traces.
- Per-turn trace rotation on `UserPromptSubmit`.
- Guard evaluation on `PreToolUse` and `PermissionRequest`, with the
  enforce-before-telemetry ordering invariant covered by tests.
- Exemption for the six documented subagent control tools.
- `tools/doctor.ts` — environment preflight; fails on Linux without Node.
- `tools/capture-hook.mjs` + `tools/spike.ts` — stage-0 spike harness that
  captures real hook invocations and reports payload shapes, event-name source,
  undocumented events, and the surviving env allowlist.

### Verified

Stage 0 was executed against **`muse 0.1.0-R708.1`**. The adapter ran as a real
managed hook and emitted OTLP spans end to end. See README §Confirmed contracts.
Notable corrections this produced:

- The managed hooks file needs the `hooks` wrapper **and** a matcher-group level;
  the previous template had neither and would have been ignored silently.
  `schema_version` and `matcher` turned out to be optional. Now guarded by
  `tests/managed-hooks.test.ts`.
- **Group and handler objects are deserialized strictly, and rejection is silent.**
  One unrecognised key skips the whole event while the rest of the file keeps
  working, so a typo removes monitoring from one event and leaves the adapter
  looking healthy. Accepted handler keys: `type`, `command`, `commandWindows`,
  `timeout`, `statusMessage`, `silent`, `async`.
- **The per-handler `env` block does not work** — it is one of the rejected keys,
  despite appearing in the binary's strings. This promotes the env file from the
  preferable channel to the only one.
- `timeout` is in **seconds**, not milliseconds.
- `managed_hooks_path` is a `settings.json` key, not an environment variable.
- The hook environment is filtered to 13 variables, confirming the env file as
  the only usable config channel — and revealing that `XDG_CONFIG_HOME` is
  stripped, so the env file must be written under `$HOME/.config/muse/`.
- `PreLLMCall`/`PostLLMCall` carry the full `messages` array, which justifies
  keeping them opt-in.
- `SubagentStart` reports the child's `session_id`, not the parent's.
- The six subagent control tool names in `INTERNAL_TOOLS` are confirmed exactly
  as listed, including `subagent_status`.
- `session.jsonl` records the hook events too, alongside token counts and
  parent/child session links that the hook payload omits — so it is a workable
  backstop for stage 3. Tool arguments were not observed and remain open.
- Hook cost is ~45 ms per invocation, essentially all Node start-up, and hooks
  for different subagents run in parallel — 16 concurrent invocations finish in
  123 ms. Five hooks fire on a turn that does nothing, two of them
  `SubagentStart`, so subagent traffic is the volume driver rather than tools.

### Fixed

- **The deny contract was wrong.** `hookSpecificOutput.permissionDecision` is
  ignored for `UserPromptSubmit` — the turn just proceeds. The working shape is
  the top-level `{"decision":"block","reason":…}`. `renderDenyJson()` now
  branches on the event family, and `PINTA_MUSE_DENY_FORMAT` defaults to `auto`,
  pairing the JSON with exit 2 (measured to block on its own).
  Verified end to end: the adapter's own output cancelled a live turn.
- Ruled out Muse Code's native OTLP export as a cheaper telemetry path — it
  refuses to send to a non-Meta destination by design.

### Notes
- Enforcement is **off by default** (shadow mode). The deny wire contract is
  unconfirmed and isolated in `src/core/decision.ts`; see README "Spike-pending".
- `PreLLMCall` / `PostLLMCall` are opt-in via `PINTA_MUSE_LLM_EVENTS=1`.
