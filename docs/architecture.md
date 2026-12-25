# Architecture

How the pieces fit together. Behaviour is in [spec.md](spec.md); commands and formats are in
[backend.md](backend.md).

## 1. Overview

A file-based Python backend and a React frontend. There is no database, queue or deployed service.

```text
 data/ (shops, twins, scenarios)
            |
            v
 engine/  -- cache/ first, then Groq, then local Ollama
            |
            v
 rows + snapshots (runs/)
            |
            v
 analyzer/ + build_runs.py
      |                  |
      v                  v
 public/runs.json     api/  <-- Ask page: sentence -> translate -> run
      |                  |
      +------ src/ ------+
```

There are two ways to see results:

| Path | How | Needs the API |
| --- | --- | --- |
| Demo | The browser reads the prebuilt `public/runs.json` | No |
| Ask | The API translates, simulates and analyses on request | Yes, plus a model key |

## 2. Stack

| Layer | Technology |
| --- | --- |
| Backend | Python 3.11+, standard library, `openai` SDK |
| Model | Groq (`qwen/qwen3.8-27b`), with a local Ollama fallback |
| API | `http.server.ThreadingHTTPServer` on `127.0.0.1:8765` |
| Storage | JSON and JSONL files |
| Frontend | React 19, TypeScript, Vite, Oxlint |
| Checks | pytest and GitHub Actions |

## 3. Repository map

| Path | Contents |
| --- | --- |
| `data/` | Shops, twins, scenarios, translator actions, attribution weights |
| `engine/` | Simulation, prompts, model client, cache, translator, CLI |
| `analyzer/` | Everything computed from rows |
| `api/` | `server.py` (HTTP) and `service.py` (live runs, no HTTP) |
| `build_runs.py` | Builds the bundle; its analysis is reused by the API |
| `src/` | Web app: `pages/`, `town/` (map), `sim/` (bundle loader and shop toy) |
| `cache/` | Committed model answers |
| `public/runs.json` | Committed demo bundle |
| `runs/` | Local output, ignored by git |
| `tools/`, `tests/` | Scripts, checks, tests |

Where to make a change: mechanisms in `engine/`; what users can ask for in `data/actions.json` and
`engine/translate.py`; metrics in `analyzer/`; bundle shape in `build_runs.py`.

## 4. Storage

```text
<run>/<scenario>/<seed>.jsonl             rows
<run>/<scenario>/<seed>/state_day<N>.json snapshots
cache/<hash>.json                         decisions
cache/translations/, cache/reviews/       translations, reviews
runs/live/registry.json                   finished live runs
runs/live/<run-id>/                       one live run: copied parents, rows, cost ledger
```

A live run copies its parents' files, so it can't modify the library or the demo bundle.

## 5. HTTP API

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Mode, models, available seeds |
| `GET /library` | Bundled scenarios, their analysis, past live runs |
| `POST /whatif` | `{text, parent?, seeds?, fresh?}`: translate, run, analyse |
| `POST /run` | `{scenario, seeds?}`: run a structured scenario |
| `GET /runs/<id>` | 202 while running, then the full answer |
| `POST /review` | `{run_id, refresh?}`: optional model sanity check |
| `POST /sketch` | Reword a canned sketch when no simulation is available |

- Bad input gets a 400 before any model call.
- One engine run at a time, behind a lock. Others wait.
- `/whatif` answers with `pending_run_id` after `--timeout` (240 s; `serve_demo.sh` uses 60 s) and the
  run continues. `/run` has no such timeout.
- After an API restart, a finished run keeps only its registry entry, not its full answer.

**Security:** it is a local service. It binds to loopback, accepts browser requests only from
allowed local origins, checks the `Host` header, requires JSON bodies, and restricts run ids to safe
folder names. It has no login.

## 6. Limits to fix before real use

- No accounts, tenant separation or database.
- One simulation at a time, in one process. In-progress runs are lost on restart.
- Re-running a scenario id replaces its earlier files.
- Shops and twins are fixed files; there is no import.
- The app has sprites and interiors only for `simffee` and `starbucks`.
- The Ask page says an answer is "playing in the town", but the town only plays bundled scenarios.
- With `--offline`, an uncached `/whatif` can still call the model to translate. `/run` doesn't.
- Free-text follow-ups can only build on bundled scenarios, not on earlier live runs.
- Bundle-wide coverage assumes 7 days, so other lengths need care before trusting `publishable`.

Model-side gaps are listed in [spec section 13](spec.md#13-known-gaps-between-the-model-and-reality).
