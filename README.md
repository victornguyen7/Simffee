# Simffee — the coffee shop what-if machine

Built at **HackMIT 2026**.

Simffee simulates a coffee shop's regulars as ten synthetic "twins," each carrying two
layers of data — a 30-day purchase log (**what** they do) and an interview transcript
(**why** they do it). Run a scenario (a price change, new hours, a competitor opening
nearby) across seven simulated days and Simffee doesn't just report that sales moved —
it attributes *which lever moved which customer, and why*, and lets you compare that
against a counterfactual where the lever wasn't pulled.

The pitch: a static read of a sales dip almost always blames the obvious thing (a price
rise). Simffee's seeded scenario shows the obvious reading getting refuted — the real
mechanism is a later opening time, not the price — because the simulation tracks habit,
disruption tolerance, and word-of-mouth per twin instead of one aggregate number.

**Everything here is synthetic.** No real customer data is used or claimed to be
predictive. See [Documentation](#documentation) for how it works and where it falls short.

## How it works

- **Deterministic rules, selective LLM calls.** Routine purchases follow habit with no
  model call. A disruption (price/hours/competitor change), weak habit, or enough
  curiosity opens the door to a model-backed reappraisal, which is cached and validated.
- **Two shops, ten twins, a 5×5 grid.** Simffee Coffee and Starbucks, connected by
  Manhattan-distance social links that carry gossip and marketing.
- **Two ways to see it**: a precomputed demo bundle (`public/runs.json`, no backend
  needed) and an interactive what-if flow (type or build a scenario, get back rows,
  mechanism attribution, and cost/coverage info from a local API).

## Documentation

| Document | Read it for |
| --- | --- |
| [Spec](docs/spec.md) | How the simulation works, the demo results, and known gaps |
| [Architecture](docs/architecture.md) | How the pieces fit together, the API, and current limits |
| [Backend](docs/backend.md) | Commands, configuration, data formats, tests |
| [Roadmap](docs/roadmap.md) | What is done and what comes next |
| [Decisions](docs/decisions.md) | Why things are the way they are, and open questions |
| [Protocol](docs/protocol.md) | How to test the simulation against real people |

## Quick start

Requires Node (for the frontend) and Python 3.11+ (for the engine/API). No API key is
needed to see the demo — a committed decision cache (`cache/`) makes the default run
fully offline.

```bash
git clone <this-repo>
cd Simffee
npm install
pip install -r requirements.txt

./tools/serve_demo.sh
```

This replays the library scenarios from `cache/`, starts the API on
`http://127.0.0.1:8765`, and starts the Vite dev server on `http://localhost:5173`.
Open the second URL to use the app. Pass `--no-web` to run the API alone (for `curl`).

To just rebuild the static demo bundle without running a server:

```bash
./tools/build_demo.sh --offline
```

### Live model calls (optional)

Interactive what-ifs need a [Groq](https://console.groq.com/keys) API key. Put it in a
local `.env` (git-ignored, keep it `600`):

```
GROQ_API_KEY=...
# SIMFFEE_MODEL=qwen/qwen3.8-27b   # the default, and the model cache/ was filled with
```

Changing `SIMFFEE_MODEL` or `SIMFFEE_MAX_TOKENS` is fine for live runs; the demo scripts
still replay the committed cache with its own settings (`engine.cli --cache-defaults`).

**Fallback when Groq runs out of tokens.** If Groq refuses for a daily quota (or a rate limit
that outlasts the retries), requests go to a local [Ollama](https://ollama.com) server instead,
and Groq is skipped for a cool-down (15 minutes after a quota, 1 minute after a rate limit).
Every answer is labelled with the model that gave it (e.g. `ollama/qwen3.8`), and the Ask page
says when the fallback is active. Set it up with `ollama pull <model>` and, if needed:

```
SIMFFEE_FALLBACK_MODEL=qwen3.8                     # the default; empty disables the fallback
SIMFFEE_FALLBACK_URL=http://localhost:11434/v1     # the default; any OpenAI-compatible server
```

`qwen3.8` is a 17.7 GB model and needs a machine with more than 16 GB of memory; on a smaller
machine, pick a smaller model or point the URL at another machine. On an 8 GB Mac, `qwen3:4b`
(2.5 GB, `ollama pull qwen3:4b`, `SIMFFEE_FALLBACK_MODEL=qwen3:4b`) answers a decision in about
2-4 seconds. The fallback's "thinking" is off by default (`SIMFFEE_FALLBACK_REASONING_EFFORT=none`):
left on, local Qwen3 models spend their whole token budget thinking and never answer.

See [docs/backend.md](docs/backend.md#5-configuration) for the full list of `SIMFFEE_*` environment
variables and their defaults.

### History: the Grok API (xAI) at HackMIT

During HackMIT (September 2026, commit `27d8e1c`) Simffee ran on xAI's **Grok** model
(`grok-4.6`) through the xAI Responses API (`https://api.x.ai/v1`, `XAI_API_KEY`). Grok is a
model made by xAI. It is not the same as Groq, the hosting service the project uses now.

What Grok did:

- **Customer decisions.** Each simulated customer asked Grok every day whether to visit and
  what to buy. The answer came back as strict JSON matching a schema. These calls used
  low reasoning effort.
- **Translation.** It turned a typed what-if, such as *"a competitor opens across the street
  on day 4, I open at 6 and add pastries at 30k"*, into a scenario the engine can run. This
  used high reasoning effort, because low effort missed parts of mixed requests.
- **Review and narration** for the analyzer, also at high effort.

How it helped:

- It got around the Groq free tier's limits of 250 requests a day and 70k tokens a minute,
  which had been wasting calls on rate-limit errors.
- Its reasoning handled Phase B, where a competitor enters the market, with no fallback
  answers.
- With low effort for customer decisions, a decision took about 9 s instead of about 60 s.
  A full competitor what-if finished in about 3 minutes.
- Requests set `store: False`, so xAI kept no customer data.

The Grok setup was removed only because the **$50 of xAI API credit from HackMIT ran out**,
not because of how the model performed. The project went back to Groq with Qwen, and later
added a local Ollama fallback. The xAI transport, its speed tuning and the live results are
described in [the Phase B report](https://github.com/victornguyen7/Simffee/blob/0afbe44/spec/archive/PHASE_B_REPORT.md).

## Project layout

| Path | What's there |
| --- | --- |
| [engine/](engine) | Simulation loop, habit/disruption/gossip rules, LLM transport, decision cache, CLI |
| [analyzer/](analyzer) | Attribution, counterfactual comparison, flows, confidence, narration |
| [api/](api) | Local HTTP API (`server.py` routing, `service.py` orchestration) |
| [data/](data) | Shops, twins, scenarios, allowed translator actions |
| [src/](src) | React/TypeScript frontend (dashboard, playback, what-if UI, town view) |
| [tools/](tools) | Demo build/serve scripts; determinism, pipeline, bundle, link and cache checks |
| [tests/](tests) | Python test suite for engine, API, analyzer, translation |
| [docs/](docs) | All documentation |

## Running tests

```bash
pip install -r requirements-dev.txt     # requirements.txt + pytest
python3 -m pytest                       # every Python test, including the script-style suites
npm run lint && npm run build           # oxlint (warnings fail) + tsc -b + vite build
```

The tests never call a model or need a key: `tests/conftest.py` strips credentials and model
overrides from the environment. CI ([.github/workflows/ci.yml](.github/workflows/ci.yml)) runs
the above plus these end-to-end checks, which also work locally:

```bash
python3 tools/check_pipeline.py --out /tmp/simffee-pipeline   # stubbed engine -> bundle pipeline
./tools/check_determinism.sh                                  # same seed replays byte for byte
./tools/build_demo.sh --out /tmp/simffee-demo                 # offline rebuild of the demo bundle
python3 tools/check_bundle.py /tmp/simffee-demo/runs.json     # ...matches public/runs.json
python3 tools/check_links.py                                  # no broken relative Markdown links
```

`python3 tools/prune_cache.py` reports decision-cache entries the current code can no longer
reach (add `--delete` to remove them). `./tools/fill_cache.sh` fills missing ones from Groq,
waiting out the daily token quota between attempts.

## Tech stack

Python (stdlib `http.server`, `dataclasses`, OpenAI SDK pointed at Groq's OpenAI-compatible API)
on the backend; React 19 + TypeScript + Vite on the frontend. No database — everything
is JSON/JSONL on the local filesystem. Full rationale in
[docs/architecture.md](docs/architecture.md).

## Status and known limitations

This is a hackathon-stage demo, not a validated forecasting tool. Several levers, including quality
and new menu items, don't affect customers yet. See the
[known gaps](docs/spec.md#13-known-gaps-between-the-model-and-reality) and the
[roadmap](docs/roadmap.md).
