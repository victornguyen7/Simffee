# Backend reference

How to run, configure and change the Python side. The model itself is described in
[spec.md](spec.md), the overall structure in [architecture.md](architecture.md). Code comments cite
these section numbers (`BACKEND 2.1`), so keep them stable.

## 1. Setup

Python 3.11+. The only runtime dependency is the `openai` SDK, pointed at Groq.

```bash
pip install -r requirements-dev.txt      # runtime dependency + pytest
```

Live model calls need `GROQ_API_KEY` in `.env` at the repository root. Keep that file private
(`chmod 600`), and never give a secret a `VITE_` prefix: those values are sent to the browser.
Offline replay, analysis and tests need no key.

## 2. Contracts

Changing one of these means updating the engine, analyzer, tests and `src/types.ts` together.

### 2.1 Trajectory row

`<run>/<scenario>/<seed>.jsonl`, one JSON object per line, ordered by day then twin.

| Group | Fields |
| --- | --- |
| Identity | `scenario`, `seed`, `day`, `twin` |
| Mechanism | `mode`, `disruption {score, source}`, `state_before`, `state_after` |
| Outcome | `choice` (shop id or `none`), `spent`, `abandoned`, `valence` |
| Explanation | `primary_driver`, `secondary_driver`, `reasoning`, `told` |
| Provenance | `llm_failed`, `decision_source`, `llm_model`, `llm_cache_key` |

- Every twin appears exactly once per day.
- `spent` is 0 exactly when `choice` is `none`. `abandoned` means the same thing.
- `secondary_driver` may be null; `primary_driver` never is.
- `decision_source` is `autopilot`, `rule`, `llm` or `fallback`. Cached answers stay `llm`.
- Fallback rows still have a valid `choice`, but the analyzer does not treat them as evidence.

`engine/schema.py` defines and validates rows; `tools/validate.py` also checks the full grid.

### 2.2 State snapshot

`<run>/<scenario>/<seed>/state_day<N>.json`: habit, curiosity, inbox, three-day history, visited shops
and the random state after day N. Forks start from it.

### 2.3 Frontend bundle

`public/runs.json`, built by `build_runs.py`: `meta`, `shops`, `twins`, `scenarios` (rows, sales and
coverage per seed) and `analysis`. `meta.publishable` means complete, single-model and not a test
run. It says nothing about real-world accuracy. Change the shape by adding fields.

## 3. Engine

| Module | Responsibility |
| --- | --- |
| `schema.py` | Row contract, constants, validation, coverage |
| `loader.py` | Load and check data; scenario parents |
| `resolve.py` | Shop state for a day; checks overrides before a run |
| `loop.py` | Days, snapshots, forks |
| `habit.py`, `disruption.py`, `gossip.py` | The rules in [spec section 2](spec.md#2-the-mechanism) |
| `decide.py`, `prompt.py` | Autopilot, skip rule, deliberation, prompt |
| `llm.py`, `cache.py` | The only provider client; stored answers |
| `translate.py` | Sentence to scenario |
| `cli.py` | Batch runs |

```bash
python3 -m engine.cli --all --seeds 0-2 --offline --cache-defaults --out /tmp/simffee/runs
python3 tools/validate.py /tmp/simffee/runs
python3 build_runs.py /tmp/simffee/runs --seeds 0-2 --out /tmp/simffee/runs.json
```

| Flag | Effect |
| --- | --- |
| `--offline` | Never call a model; a cache miss becomes a flagged fallback |
| `--cache-defaults` | Use the settings `cache/` was filled with, whatever `.env` says |
| `--require-complete` | Exit 2 on any fallback or mixed-model run |
| `--include-all` | Also run the `bundle: false` scenarios |
| `--scenario-file` | Run a scenario from any JSON file |
| `--stop-on-quota` | Exit 3 at the first daily-quota refusal |

## 4. Analyzer and bundle

| Module | Computes |
| --- | --- |
| `breakpoint.py` | Break day |
| `attribution.py` | Obvious reading, actual driver, evidence |
| `impact.py`, `pairwise.py` | Losses net of control; who returns |
| `confidence.py` | Stability and support |
| `flows.py`, `templates.py` | Movement between shops; which question leads |
| `narrate.py` | Fixed-template sentences |
| `review.py` | Optional model sanity check; never changes results |

Rules:

- No model may produce a number. A review citing a figure missing from its input is rejected.
- Analysis functions take rows and return dicts. File access belongs in `build_runs.py` and the API.
- Keep `runs.json` under about 2 MB.

## 5. Configuration

Shell variables win over `.env`; the CLI's `--model` wins over both. Restart the API after a change.

| Variable | Default | Purpose |
| --- | --- | --- |
| `GROQ_API_KEY` | none | Live calls |
| `SIMFFEE_MODEL` | `qwen/qwen3.8-27b` | All model work |
| `SIMFFEE_DECISION_MODEL` | same as above | A different model for customer decisions only |
| `SIMFFEE_MAX_TOKENS` | 400 | Output limit |
| `SIMFFEE_REASONING_EFFORT` | unset | Groq reasoning effort for decisions |
| `SIMFFEE_MIN_INTERVAL` | 2.2 | Seconds between requests |
| `SIMFFEE_TIMEOUT_S` | 180 | Seconds per request |
| `SIMFFEE_FALLBACK_MODEL` | `qwen3.8` | Local Ollama model; empty disables it |
| `SIMFFEE_FALLBACK_URL` | `http://localhost:11434/v1` | Any OpenAI-compatible server |
| `SIMFFEE_FALLBACK_MAX_TOKENS` | 800 | Output limit for the fallback |
| `SIMFFEE_FALLBACK_REASONING_EFFORT` | `none` | Keeps local models from spending the budget thinking |

Model, token limit and reasoning effort are part of the cache key. Changing them makes every
committed answer a miss, except where `--cache-defaults` is passed.

**Fallback:** Ollama is used only when Groq refuses for tokens. Groq is then skipped for 15 minutes
after a daily quota, or 1 minute after a rate limit. Fallback answers are labelled `ollama/<model>`
and cached under their own key. A mixed-model run is analysed but is not publishable.

## 6. Guarantees

CI (`.github/workflows/ci.yml`) checks all of these without a key.

### 6.1 One command rebuilds the demo

`./tools/build_demo.sh` rebuilds the bundle offline from `cache/`, and `tools/check_bundle.py`
confirms it matches `public/runs.json`.

### 6.2 The same seed replays byte for byte

`./tools/check_determinism.sh` runs twice and compares. Any fallback fails the check.

## 7. Tests and tools

```bash
python3 -m pytest
python3 tools/check_llm_path.py          # retry, fallback and cache of one decision, stubbed
python3 tools/check_pipeline.py --out /tmp/simffee-pipeline      # --out must be new or empty
./tools/check_determinism.sh
./tools/build_demo.sh --out /tmp/simffee-demo                    # --out must be new or empty
python3 tools/check_bundle.py /tmp/simffee-demo/runs.json
python3 tools/check_links.py
```

Tests never call a model: `tests/conftest.py` removes keys and model overrides.

| Tool | Use |
| --- | --- |
| `tools/serve_demo.sh` | Library, API and web app together; deletes and rebuilds `runs/library` |
| `tools/fill_cache.sh` | Fill missing cache entries from Groq, waiting out the daily quota |
| `tools/prune_cache.py` | List unreachable cache entries; `--delete` removes them |
| `tools/check_translate_live.py` | Translator accuracy; makes live calls |
| `tools/cost_report.py`, `tools/pricing.json` | Per-run cost ledger and prices |

**After changing engine behaviour, prompts, twins or shops:** refill the cache, run `build_demo.sh`,
copy its `runs.json` to `public/`, then run the checks above.
