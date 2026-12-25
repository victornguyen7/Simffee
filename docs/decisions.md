# Decisions

Why the project is the way it is. Newest first. Add an entry when you make a choice that someone
might later question; if you reverse one, mark it superseded instead of deleting it.

## Log

| # | Date | Decision | Why |
| --- | --- | --- | --- |
| 17 | 2026-12-24 | All documentation lives in `docs/`; superseded documents are deleted, since git keeps them | Docs were spread over four places and contradicted the code |
| 16 | 2026-11-11 | Every scenario, bundled or not, must replay from `cache/` | Results nobody can reproduce are not evidence |
| 15 | 2026-11-10 | The AI review runs only when asked | It cost a model call on every answer |
| 14 | 2026-11-10 | Without a model, Ask shows labelled sketches, not cached decisions | A no-key run would mostly be fallback rows with the analysis withheld |
| 13 | 2026-11-10 | Fall back to local Ollama only when Groq is out of tokens | Other failures, such as a bad key, should be visible |
| 12 | 2026-11-10 | The API accepts only local origins, safe run ids and JSON bodies | A crafted run id could delete folders outside the live directory |
| 11 | 2026-11-10 | Back to Groq with `qwen/qwen3.8-27b` | The xAI hackathon credit ran out; the cache already used this model |
| 10 | 2026-09-20 | *Superseded by 11.* Use xAI's Grok | Groq's free limits were blocking runs |
| 9 | 2026-09-20 | A new competitor is its own disruption source and reruns from day 1 | Days 1-3 differ if the shop never existed, so a fork would be wrong |
| 8 | 2026-09-20 | The translator picks from a closed action list and may answer "unsupported" | Anything else is the model's opinion, not simulated behaviour |
| 7 | 2026-09-20 | `cf_discount` also restores the opening hours | A discount behind a shut door reaches nobody, so the comparison said nothing |
| 6 | 2026-09-20 | Narration uses fixed templates, not a model | Checking for unknown numbers can't catch a right number in the wrong place |
| 5 | 2026-09-20 | Fallback rows withhold the analysis | A provider outage must not look like customer behaviour |
| 4 | 2026-09-20 | 400 output tokens and a non-reasoning model | The answer is about 60 tokens; reasoning models spent the budget thinking |
| 3 | 2026-09-19 | One word-of-mouth roll per twin, not one per friend | Changing it later would invalidate every cached decision |
| 2 | 2026-09-19 | Call the model only when a habit breaks | It is the behavioural claim, and it keeps cost low |
| 1 | 2026-09-19 | Files only, no database | Enough for a demo on one laptop |

Behaviour the first spec left open, settled in code: skipping coffee decays every habit; prices are
always compared with day 1; reasoning is cut at 40 words instead of rejected; skips have a negative
valence.

## Open

| Question | Why it matters |
| --- | --- |
| How should twins notice changes at a shop they don't use? | Without it, no discount, advert or improvement can win a new customer |
| Should `cf_null` keep its day-6 wait spike? | It creates losses the baseline never had a chance to share |
| Should remembered prices re-anchor over time? | Today a price rise shocks people forever |
| Real shop data, or a public dataset first? | It decides what the twin format must support |
| When does storage move to a database? | Decision 1 stops working with more than one user |

## Audit of November 2026

Code comments cite these as `AUDIT_FIX_PLAN #n`. All are closed; details are in the
[original audit](https://github.com/victornguyen7/Simffee/blob/0afbe44/spec/AUDIT_FIX_PLAN.md). Comments citing `RUN_PLAN` or `COST_PLAN`
refer to old plans in the [same commit](https://github.com/victornguyen7/Simffee/tree/0afbe44/spec/archive).

| # | Issue |
| --- | --- |
| 1, 2 | Local `.env` settings broke offline replay; default model and provider did not match |
| 3 | The API could delete folders outside its own directory |
| 4, 11 | Stale demo bundle; no CI to notice |
| 5, 6, 7, 23 | Ask page: timed-out runs lost, wrong seed list, misleading no-key state |
| 8, 9, 22 | Bad input crashed the API; unpriced menu items crashed the engine |
| 10, 12 | Five test files never ran; the determinism check compared fallbacks |
| 13, 19, 20, 21, 27 | Outdated docs, unreachable or missing cache entries, unused files |
| 14, 15, 16, 17, 26 | Frontend: render bugs, unlabelled toy page, duplicate loading and types |
| 18, 24, 25 | Automatic review cost; unlabelled failures; fallback model setup |
