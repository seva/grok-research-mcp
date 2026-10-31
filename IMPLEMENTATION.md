# grok-research-mcp — Implementation Plan

---

## Phase 0 — Discovery (prerequisite to Phase 2) `[L1]`

Must complete before writing `client/endpoints.py`.

- [x] `[L1]` Read `mem0ai/grok3-api` source: extract current endpoint URLs, request shapes, response format
- [x] `[L1]` Read `EveripediaNetwork/grokit` source: cross-reference endpoints, cookie set, bearer token value
- [x] `[L1]` Record: base URL, conversation init endpoint, message endpoint, streaming protocol, all required headers

Outputs: annotated endpoint reference committed to `docs/endpoints.md`.

---

## Phase 1 — Auth Module `[L1]`

**Goal:** `python -m grok_research_mcp auth` runs browser, captures cookies, stores to DPAPI, confirms.

### Tasks

- [x] `[L1]` `pyproject.toml` — project scaffold: `mcp`, `playwright`, `httpx`, `pywin32`, `pytest`, `pytest-asyncio`
- [x] `[L1]` `tests/auth/test_store.py`
  - `save()` writes encrypted blob to expected path
  - `load()` round-trips: save then load returns original dict
  - `load()` raises `AuthRequired` when file missing
  - `is_expired()` returns True when `sso` expiry is in the past
  - `is_expired()` returns False when `sso` expiry is in the future
- [x] `[L1]` `auth/store.py`
  - `save(data: dict)`: JSON → bytes → `CryptProtectData(dwFlags=CRYPTPROTECT_LOCAL_MACHINE=False)` → write `~/.grok-mcp/auth.dpapi`
  - `load() -> dict`: read blob → `CryptUnprotectData` → JSON parse; raise `AuthRequired` if file missing
  - `is_expired() -> bool`: check `sso` cookie `expires` field vs. `time.time()`
- [x] `[L1]` `tests/auth/test_browser.py`
  - Cookie detection logic: given a cookie list, correctly identifies when `sso` + `sso-rw` are both present
  - statsig ID extraction: correctly parses ID from localStorage snapshot
- [x] `[L1]` `auth/browser.py`
  - Playwright async: launch Chromium headed
  - Navigate to `grok.com` (Phase 0: API is grok.com, not x.com/i/grok)
  - Poll `context.cookies()` every 2s; done when `sso` + `sso-rw` both present
  - Capture: all cookies + statsig_id from localStorage (Phase 0: no bearer token needed)
  - Return data dict; close browser
- [x] `[L1]` `__main__.py` auth subcommand: call browser → save → print confirmation

**Verification `[L1]`:** `pytest tests/auth/` passes (11/11); `~/.grok-mcp/auth.dpapi` written with 84 cookies, sso+sso-rw present.
Note: `statsig_id` null at auth time — captured fresh at request time in Phase 2.

---

## Phase 2 — Grok Client `[L1]`

**Goal:** Grok client module can send a message with web/X search mode and return streamed response.
Depends on Phase 0 discovery outputs.

### Tasks

- [x] `[L1]` `tests/client/test_endpoints.py`
  - `send_message()` hits correct endpoint for new/existing conversation
  - `send_message()` includes correct mode parameter for `"web"`, `"x"`, `"none"`
  - `send_message()` yields `(token, conv_id, model_response)` 3-tuple
  - `parse_citations()` extracts title + url from webSearchResults fixture
- [x] `[L1]` `client/endpoints.py`
  - `send_message(session, conv_id, text, mode)` — conv_id=None → /conversations/new; else /conversations/{id}/responses
  - `parse_citations(model_response: dict) -> list[dict]` — reads `webSearchResults`
  - Note: no separate `new_conversation()` — conv_id returned in stream (Phase 0 gap resolved)
- [x] `[L1]` `tests/client/test_session.py`
  - `build_session()` injects cookies and statsig header into every request
  - `build_session()` raises `AuthExpired` on 401/403 response
- [x] `[L1]` `client/session.py`
  - `build_session(auth: dict)` async context manager: inject cookies + required headers + x-statsig-id
  - On 401/403: raise `AuthExpired`
- [x] `[L1]` Manual integration test: "Latest SpaceX news" → 45 citations, conv_id captured

**Verification `[L1]`:** `pytest tests/client/` 13/13; live query returns text + 45 citations.

---

## Phase 3 — MCP Server `[L1]`

**Goal:** Any MCP client can call `grok_web_search` and `grok_x_search` tools.

### Tasks

- [x] `[L1]` `tests/tools/test_research.py`
  - `grok_web_search()` returns string containing response text and `Sources:` section
  - `grok_x_search()` uses mode=x
  - Citation formatting: given parsed citations, output matches expected markdown
- [x] `[L1]` `tools/research.py`
  - `grok_web_search(query: str) -> str`: new conv → send (mode=web) → collect stream → format result with citations
  - `grok_x_search(query: str) -> str`: same, mode=x
  - Result format: `<response text>\n\nSources:\n- [title](url)\n...`
- [x] `[L1]` `server.py`
  - MCP stdio server via `FastMCP`
  - On startup: `store.load()` — if `AuthRequired`, exit with message
  - Registers `grok_web_search_tool` and `grok_x_search_tool`
- [x] `[L1]` `__main__.py` serve subcommand: start MCP server

**Verification `[L1]`:** `pytest tests/` 28/28. MCP client connection pending.

---

## Phase 4 — Integration + Packaging `[L1]`

### Tasks

- [x] `[L1]` `README.md`: install steps, auth setup, MCP client config examples (Claude Code, Cursor, Cline)
- [x] `[L1]` Error handling review: auth expiry checked on startup; AuthExpired + NetworkError caught in tools layer
- [x] `[L1]` `pip install -e .` verified from clean venv — all imports ok

---

## Dependencies

```toml
[project]
name = "grok-research-mcp"
requires-python = ">=3.11"

dependencies = [
  "mcp>=1.0",
  "playwright>=1.40",
  "httpx>=0.27",
  "keyring>=24.0",
  "filelock>=3.13",
]

[project.optional-dependencies]
dev = [
  "pytest>=8.0",
  "pytest-asyncio>=0.23",
  "pytest-cov>=4.0",
  "respx>=0.20",
]
windows = [
  "pywin32>=306",
]
```

Install Playwright browsers after install:
```
playwright install chromium
```

---

## Phase 5 — Post-Release Fixes and Enhancements `[L1]`

### Audit fixes (commit `80ae163`)
- [x] `[L1]` `auth/store.py` — removed mkdir side effect from `_auth_path()`; `load()` wraps decrypt in try/except → `AuthRequired`; `is_expired()` checks both `sso` and `sso-rw`
- [x] `[L1]` `client/session.py` — distinguished 401 (`AuthExpired`) from 403 (`AccessDenied`); added `httpx.Timeout(120.0, connect=10.0)`
- [x] `[L1]` `client/endpoints.py` — fixed `_payload` signature; `parentResponseId` included when `response_id` set
- [x] `[L1]` `tools/research.py` — `modelResponse.message` as canonical text; `AccessDenied` handled; `grok:render` tags stripped (Closes #18)

### #19 — Anti-bot: human request patterns
- [x] `[L1]` `tests/client/test_session.py` — tests for `Accept-Language`, `sec-ch-ua*`, `DNT` headers
- [x] `[L1]` `tests/tools/test_research.py` — jitter delay tests (first call undelayed; consecutive calls sleep)
- [x] `[L1]` `client/session.py` — enriched Chrome fingerprint headers; `_CHROME_VERSION` constant
- [x] `[L1]` `tools/research.py` — per-query jitter (2–8s, applied between consecutive calls only)

### #20 — HTTP 400 retry with exponential backoff
- [x] `[L1]` `tests/tools/test_research.py` — retry-then-succeed and exhausted-retry tests
- [x] `[L1]` `tools/research.py` — retry loop: 3× max, 30s/60s/120s backoff, "Grok appears to be down" on exhaustion

### #21 — `query` CLI subcommand
- [x] `[L1]` `tests/test_main.py` — routing, mode, error exit, subprocess auth-missing tests
- [x] `[L1]` `__main__.py` — `query [--mode web|x] [--reasoning] QUERY...` subcommand; exit 0/1 contract

### #22 — `isReasoning` as tool parameter
- [x] `[L1]` `tests/client/test_endpoints.py` — payload tests for `is_reasoning` true/false
- [x] `[L1]` `tests/tools/test_research.py` — threading tests through `_run_query`
- [x] `[L1]` `client/endpoints.py` — `_payload` and `send_message` accept `is_reasoning: bool = False`
- [x] `[L1]` `tools/research.py` — `grok_web_search` and `grok_x_search` expose `is_reasoning`
- [x] `[L1]` `server.py` — MCP tools expose `is_reasoning` with description

**Verification `[L1]`:** `pytest tests/` 60/60. Integration confirmed by external Claude Code session.

### Coverage Notes

| Module | Coverage | Classification | Reason |
|---|---|---|---|
| `server.py` | ~48% | Acceptable | `run()` body tested via subprocess; subprocess output doesn't feed `coverage` |
| `auth/browser.py` | ~63% | Acceptable | Playwright paths require a real headed browser — not unit-testable |
| `__main__.py` | ~70% | Acceptable | `auth` and `serve` subcommands require browser/stdio — not unit-testable |

---

## Phase 6 — Cross-platform credential storage (#17, macOS scope) `[L1]`

**Goal:** `auth/store.py` works on macOS via `keyring` (Keychain). Windows DPAPI path unchanged. `pywin32` becomes Windows-only optional dep.

### Tasks

- [x] `[L1]` `tests/auth/test_store.py` — add macOS keyring path tests (mock `keyring`):
  - `save()` calls `keyring.set_password` with correct service/username and JSON payload
  - `load()` calls `keyring.get_password`; returns parsed dict on hit
  - `load()` raises `AuthRequired` when `keyring.get_password` returns `None`
  - `load()` raises `AuthRequired` on corrupt/non-JSON value
- [x] `[L1]` `auth/store.py` — platform-aware dispatch:
  - `sys.platform == "win32"` → existing DPAPI path (unchanged)
  - otherwise → `keyring.set_password` / `keyring.get_password` with `service="grok-research-mcp"`, `username="auth"`
  - JSON stored as string; `load()` parses and returns dict
- [x] `[L1]` `pyproject.toml`:
  - add `keyring>=24.0` to `dependencies`
  - move `pywin32>=306` to `[project.optional-dependencies]` under `windows`
  - add install note to README

**Verification `[L1]`:** `pytest tests/` 60 passed, 4 skipped (Windows DPAPI tests skipped on macOS). Full suite clean. Integration confirmed: OpenCode session with live Keychain auth.

### Coverage Notes

| Module | Coverage | Classification | Reason |
|---|---|---|---|
| `auth/store_win32.py` | 0% on macOS | Acceptable | Windows-only DPAPI branch; not executable on macOS. Covered on Windows by the 4 skipped tests. |
| `auth/store.py` | ~71% | Acceptable | Win32 branch (line 4) not reachable on macOS. |

---

## Phase 7 — Cross-process query serialization (#24) `[L1]`

**Goal:** concurrent queries serialize across MCP client processes (each stdio client spawns its own server process; the in-process `asyncio.Lock` is insufficient alone).

### Tasks

- [x] `[L1]` `pyproject.toml` — add `filelock>=3.13` to `dependencies`
- [x] `[L1]` `tools/research.py`
  - in-process `_query_lock = asyncio.Lock()` (intra-process fast path)
  - `_acquire_file_lock()` — fresh `FileLock("~/.grok-mcp/query.lock", timeout=-1, thread_local=False)` per query, acquired/released via `asyncio.to_thread` (variant b: body stays async)
  - `thread_local=False` is mandatory — acquire/release run on different thread-pool workers, otherwise release silently no-ops
  - `_run_query` chains both locks, delegates to `_run_query_locked`
- [x] `[L1]` `tests/tools/test_research.py`
  - lock-held-during-flight (independent probe with `timeout=0` fails to acquire mid-query, succeeds after)
  - concurrent-calls-serialize (two `gather`ed queries execute enter→exit→enter→exit; patches applied once outside `gather` — per-coroutine patching clobbers the shared module global when the first context exits)
- [x] `[L1]` #25 — 400-retry backoff sleeps while holding the global lock (retry loop moved outside the file lock: `_run_query` holds `_query_lock` across the query, acquires `_acquire_file_lock()` per attempt, sleeps backoff unlocked; test-first: backoff-probe test failed red, then green)
- [x] `[L1]` #26 — record 429 no-retry rationale (Owner ruling: retry dismissed; preventive jitter+serialization only — closed)

**Verification `[L1]`:** `pytest tests/` 66 passed, 4 skipped (Windows DPAPI tests skipped on macOS; macOS keyring tests skipped on Windows).

### Coverage Notes (superseded by Phase 8 Coverage Notes below — line numbers shifted after the #28 implementation)

- [x] `[L1]` `tests/tools/test_research.py` — auth-error test: `AuthRequired` from session layer returns actionable error through both locks

## Phase 8 — Rate-limit cooldown + bounded wait (#28, #29) `[L1]`

**Goal:** a 429 produces a shared cross-process cooldown instead of immediate refire; a queued caller gets an actionable busy error instead of hanging into the client's mystery timeout.

### Tasks

- [x] `[L1]` `tests/tools/test_research.py` (#28, test-first: red on missing `_cooldown_path`, green after)
  - 429 writes shared wall-clock cooldown (default 60s + 0–30s jitter)
  - query waits out a live cooldown unlocked before `send_message` runs
  - `Retry-After` header overrides the default duration
  - `_cooldown_delay` parsing edges (numeric / garbage / zero / negative / None)
  - cooldown write failure (path is a directory) degrades gracefully, query still returns
  - generic 5xx returns `Error: API returned NNN`
- [x] `[L1]` `tools/research.py` (#28)
  - `_cooldown_path` (`~/.grok-mcp/cooldown.txt`), `_COOLDOWN_BASE = 60.0`, `_COOLDOWN_JITTER = 30.0`
  - `_read_cooldown` (missing/corrupt → 0.0), `_write_cooldown` (best-effort, OSError swallowed), `_cooldown_delay` (numeric Retry-After or base+jitter)
  - `_wait_for_cooldown` loop (re-reads after sleep — another process may extend); checked pre-lock and re-checked inside `_query_lock` before each attempt, never while holding the file lock
  - 429 handler writes cooldown, returns `Error: API returned 429 (rate limited; cooling down Ns)` — no retry (#26 stands)
- [x] `[L1]` #29 — bound the file-lock wait (`FileLock(timeout=60)` → actionable busy error)

- [x] `[L1]` `tools/research.py` (#29, test-first: red on missing `_LOCK_TIMEOUT`, green after)
  - `_LOCK_TIMEOUT = 60.0`; `_acquire_file_lock` raises `_QueryBusy` on expiry → `Error: another query is in flight (waited 60s); retry shortly`
- [x] `[L1]` `tests/tools/test_research.py` (#29) — lock pre-held, query returns busy error in well under the old forever-wait

**Verification `[L1]`:** `pytest tests/` 73 passed, 4 skipped.

### Coverage Notes

| Module | Coverage | Classification | Reason |
|---|---|---|---|
| `tools/research.py` 44–45 | Uncovered | Acceptable | `_get_session` body — mocked out in all tool tests; covered indirectly by integration |
| `tools/research.py` 135→137 | Uncovered | Acceptable | jitter-skip branch (`elapsed >= jitter`) — timing-dependent; consecutive-call path covered |
| `client/endpoints.py` 63 | Uncovered | Acceptable | Blank-line `continue` in NDJSON stream — defensive skip; exercised in live integration |
| `client/session.py` | 100% | — | statsig-absent branch covered (Phase 7 audit test) |

---

## Open Questions

1. **Research mode parameter** — exact field name + value in `send_message` payload that activates web vs. X search. Resolved in Phase 0.
2. **Bearer token** — static value or rotated? If rotated per session, must capture fresh each auth run. If static, can hardcode from discovery. Resolved in Phase 0.
3. **Streaming protocol** — SSE, chunked JSON, or other? Determines `stream_response()` implementation. Resolved in Phase 0.
4. **Conversation reuse** — can one `conv_id` accept multiple queries, or must each query start a new conversation? Affects latency. Resolved in Phase 2 testing.
