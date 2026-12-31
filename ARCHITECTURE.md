# Architecture — floating-agent

> Floating Multi-OS AI Assistant. Grounded in the repository's manifests and source;
> where README and `pyproject.toml` disagree, the manifest wins (noted inline).

## Purpose

An open-source, always-on-top floating AI assistant for **Windows** and **Linux**. It runs
as a single Python process: a native PySide6 (Qt) overlay over a tool-calling agent core.
A proactive engine (scheduler + notifier) can wake the agent to surface reminders. Tools
reach Notion (read/write), system metrics, calendar and messaging, and AI via the
`chrysa/ai-aggregator` backend. An optional FastAPI HTTP layer exposes the agent to other
chrysa tools. (An earlier Electron/React UI was removed — see `DECISIONS.md`.)

## Stack

- **Language/runtime:** Python (`requires-python >=3.14`; README's "Python 3.14" agrees).
- **UI shell:** PySide6 (Qt) ≥6.8 — native overlay.
- **HTTP (optional):** FastAPI ≥0.115 + Uvicorn (`--serve`).
- **System info:** psutil ≥6.0. **HTTP client:** httpx. **Models:** Pydantic v2 + pydantic-settings.
- **Secrets:** `keyring` (OS keychain) with env-var fallback.
- **Tests:** pytest + pytest-qt (+ pytest-asyncio, pytest-cov). **Lint/type:** Ruff, mypy (strict).
- **Packaging:** PyInstaller (spec at `packaging/floating-agent.spec`).
- **Build backend:** setuptools (`build-system` in `pyproject.toml`).

## Layout

- `floating_agent/` — application package.
  - `__main__.py` — `python -m floating_agent` entry; calls `overlay.app.run()`.
  - `main.py` — optional FastAPI app (`--serve`), localhost `127.0.0.1:34001`.
  - `models.py`, `secret_store.py` — shared models and `SecretStore` (keyring/env).
  - `overlay/` — `app.py`, `window.py`, `tray.py`, and `widgets/` (chat, system, async responder).
  - `agent/` — `loop.py` (tool-call loop), `tools.py`, `client.py`.
  - `plugins/` — `notion.py`, `system.py`, `calendar.py`, `messaging.py`.
  - `proactive/` — `scheduler.py`, `pulse.py`, `notifier.py`, `reminders.py`.
  - `api/routers/` — `health.py`, `system.py`.
- `tests/` — pytest suite (agent, overlay, plugins, proactive, secret store, health, ...).
- `scripts/` — `quality_gate.py`, `gen_context_files.py`.
- `packaging/` — PyInstaller spec. `makefiles/` — Makefile includes. `docs/`, `standards/`.

## Entrypoints

- **Overlay (primary):** `python -m floating_agent` → `floating_agent/overlay/app.py:run()`.
- **HTTP layer (optional):** FastAPI `app` in `floating_agent/main.py`, served via Uvicorn
  on `127.0.0.1:34001` (localhost only). Routers: `/health`, `/system`; docs at `/docs`.
- No `[project.scripts]` console entrypoint is declared in `pyproject.toml`.

## Data / External dependencies

- **AI:** `chrysa/ai-aggregator` (HTTP) via the agent client — provider AI routing backend.
- **Notion:** read/write through the Notion plugin.
- **System:** local host metrics via psutil.
- **Calendar / Messaging:** plugin integrations (see `plugins/`).
- **Secrets:** OS keychain via `keyring` (`SecretStore`), env-var fallback for headless/CI.
- Agent writes flagged `requires_confirmation` are denied unless an explicit confirmation
  callback approves them. Persistent database: N/A — not present in repo.

## Build & test (real commands)

Targets are defined in the `Makefile`:

```bash
make install     # install python deps + pre-commit hooks
make dev         # launch the PySide6 overlay (python -m floating_agent)
make serve       # (optional) FastAPI HTTP layer on 127.0.0.1:34001
make test        # run tests in Docker (alias: make docker-test)
make test-cov    # tests with coverage report
make lint        # Ruff
make typecheck   # mypy (strict)
make build       # PyInstaller standalone binary for current OS
make pre-commit  # run all pre-commit hooks
make ci          # lint + typecheck + test
```

Coverage gate: `--cov-fail-under=85` (see `[tool.pytest.ini_options]` in `pyproject.toml`).
A container test image is defined in `Dockerfile.test`.

## Verified details

> Tags: FACT (verified in code/config), INFERENCE (reasoned from evidence),
> UNKNOWN (not determinable from the repo). Never promote INFERENCE to FACT.

### Component map (FACT)

| Layer | Module | Responsibility |
| --- | --- | --- |
| Entrypoint | `floating_agent/__main__.py`, `overlay/app.py` (`run()`) | Boots QApplication, wires agent + scheduler + pulse, runs Qt event loop |
| Overlay UI | `overlay/window.py`, `overlay/tray.py`, `overlay/widgets/` (`chat_widget.py`, `system_widget.py`, `async_responder.py`) | Always-on-top window, system tray, chat + system widgets |
| Agent core | `agent/loop.py` | Tool-calling loop: `prompt → (tool calls → results)* → final answer`; confirmation gate |
| LLM client | `agent/client.py` | `AggregatorClient` (HTTP → ai-aggregator `/v1/messages`), `StubClient` offline fallback |
| Tools | `agent/tools.py` | Tool registry + specs; system / Notion / reminder / calendar / messaging tools |
| Plugins | `plugins/system.py`, `plugins/notion.py`, `plugins/calendar.py`, `plugins/messaging.py` | Integrations: psutil stats, Notion REST R/W, Google Calendar, Gmail unread |
| Proactive | `proactive/scheduler.py`, `proactive/reminders.py`, `proactive/pulse.py`, `proactive/notifier.py` | Reminder store + scheduler tick, emergent "pulse" decider, OS notifications |
| Secrets | `secret_store.py` | `SecretStore`: OS keychain (keyring) first, env var fallback |
| HTTP (opt.) | `main.py`, `api/routers/health.py`, `api/routers/system.py` | FastAPI app on `127.0.0.1:34001`, localhost-only |
| API schemas | `models.py` | Pydantic `SystemStats` and related response models |

### Runtime wiring (FACT — from `overlay/app.py::run()`)

1. `QApplication` created; `setQuitOnLastWindowClosed(False)` (lives in tray).
2. `ReminderStore` + `build_default_agent(reminder_store=...)` constructed.
3. `OverlayWindow(agent=...)` shown; tray built; `TrayNotifier` wraps the tray.
4. `ReminderScheduler` ticked by a `QTimer` (`_TICK_MS`) via `scheduler.tick(datetime.now())`.
5. Phase-2 emergent proactivity: `ProactivePulse(_build_decider(), notifier)` ticked by a
   second `QTimer` (`_PULSE_MS`) over `build_snapshot(system_plugin, store)`.
6. `_build_decider()` returns `NullDecider` unless `AI_AGGREGATOR_URL` is set, then `LLMDecider`.

### Agent loop (FACT — `agent/loop.py`)

- Bounded by `MAX_STEPS`; returns a "reached the maximum number of tool-calling steps" message
  if exceeded.
- A tool with `requires_confirmation=True` is **denied by default**; it runs only when a
  confirmation callback (`_confirm`) approves it. Unknown tool names return an error string.
- `LLMClient` is a Protocol (`complete(messages, tools) -> LLMResponse`). Implementations:
  `AggregatorClient` (HTTP) and `StubClient` (offline echo until `AI_AGGREGATOR_URL` is set).

### Data flow (INFERENCE)

Overlay chat input → `AgentLoop.run(user_message)` → `LLMClient.complete()` → optional tool
calls executed against plugins → final text rendered in the overlay. Proactive path: timers →
scheduler/pulse → `Notifier` → OS/tray notification. No local database observed; `ReminderStore`
appears in-memory (UNKNOWN whether persisted — no persistence layer found in the read modules).

### External integrations (FACT)

| Integration | Transport | Secret (via `SecretStore`) |
| --- | --- | --- |
| ai-aggregator | HTTP `POST {AI_AGGREGATOR_URL}/v1/messages` | `AI_AGGREGATOR_URL` |
| Notion | REST `https://api.notion.com/v1` (version `2022-06-28`) | `NOTION_API_KEY`, `NOTION_TASKS_DB_ID` |
| Google Calendar | HTTP (client in `plugins/calendar.py`) | `CALENDAR_ACCESS_TOKEN` |
| Gmail | HTTP (client in `plugins/messaging.py`) | `GMAIL_ACCESS_TOKEN` |

Network methods in the Notion/calendar/messaging clients are integration-only
(`# pragma: no cover`).

### Optional HTTP layer (FACT — `main.py`)

- FastAPI app `Floating Agent Daemon` v`0.1.0`, port `34001`, `docs_url=/docs`.
- CORS restricted to `http://localhost:5173`, credentials off, methods `GET`/`POST`.
- Routers: `/health`, `/system`.
- Comment states it is "never exposed externally" (localhost only).

### Platform support (FACT — README, "🚧/📋" status)

Linux X11 in progress; Linux Wayland (`wlr-layer-shell`) and Windows 10/11 (Win32) planned.
