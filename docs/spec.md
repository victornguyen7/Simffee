# Spec: how the simulation works

What the code does today. Section numbers are stable: code comments cite them (`SPEC 4.3`), so
add new sections at the end instead of renumbering. File formats are in [backend.md](backend.md),
reasons for the choices in [decisions.md](decisions.md), planned changes in [roadmap.md](roadmap.md).

## 1. Purpose

A shop owner asks "what if we change X?". Simulated regulars ("twins") live through the change day
by day, and the app reports who left, which mechanism moved them, and which fix brings them back.

Three constraints:

- Every twin has two layers: **what** they did (a purchase log) and **why** (an interview).
- The model decides as a person and translates requests. It never produces an analysis number.
- All people are synthetic, and the UI says so.

| Item | Value |
| --- | --- |
| Twins | 10 |
| Shops | 2: Simffee at (1,1), Starbucks at (3,3), on a 5×5 grid with Manhattan distance |
| Run length | 7 days by default; `days` per scenario; at most 28 through the API |
| Seeds | 0-2 in the committed cache |

## 2. The mechanism

A twin only "thinks" (a model call) when habit is weak, something is wrong at their usual shop, or
curiosity has outgrown the habit. Everything else is arithmetic. Constants are in `engine/schema.py`.

### 2.1 Habit

After a twin picks shop `s`: `habit[s] += 0.15 × (1 − habit[s])`, and every other shop's habit is
multiplied by 0.95. Skipping coffee reinforces nothing and decays every shop. The regular shop is
the one with the highest habit; ties go to the first shop id.

### 2.2 Disruption

Scored each day, for the twin's **regular shop only**. The score is the maximum source, not a sum.

| Source | Score | Condition |
| --- | --- | --- |
| `hours` | 1.0 | Closed at the twin's usual time |
| `closed` | 1.0 | Permanently closed |
| `product` | 0.7 | The usual order is off the menu |
| `price` | min(1, rise × 4) | The usual order costs at least 5% more than remembered |
| `wait` | min(1, (wait − tolerance) / 10) | The wait exceeds the twin's tolerance |
| `new_entrant` | 0.5, or 0.2 if shut at their usual time | Another shop opened today |

"Remembered" means day 1, or a later shop's opening day. It never re-anchors, so a price rise still
counts as a shock a week later. Price cuts are never a disruption.

### 2.3 Curiosity (`latent_interest`)

- **Word of mouth:** + 0.10 × valence, one day after a friend's visit.
- **Marketing:** + reach × `ad_sensitivity`, at most 0.05 a day, never for the regular shop.
- **Opening day:** + 0.15 once, if a new shop is within 2 × walk tolerance.
- **Visiting** a non-regular shop resets curiosity about it to 0 and records the visit.

### 2.4 Word of mouth

After all twins act, each twin who bought coffee makes one random roll against `talkativeness`. On
success they tell **all** their `social_links`; otherwise nobody.

### 2.5 The three gates into deliberation

Deliberation happens if any of these holds; otherwise the twin is on autopilot:

1. `habit[regular] < 0.60`
2. `disruption > disruption_threshold`
3. `latent_interest[other] > habit[regular] + 0.30`

## 3. Data model

### 3.1 Twin (`data/twins/T01.json`)

`profile`, `what_log` (30 days), `why_transcript` (five questions), `mechanism`, and an optional
`say_do_gap`. Where the mechanism numbers come from:

| Variable | Rule | Today |
| --- | --- | --- |
| `habit` | Share of the 30 logged days spent at that shop | Matches the log for all ten twins |
| `disruption_threshold` | From the "switching is a hassle" answer: strong attachment 0.55-0.7, switches easily 0.25-0.4 | Set by hand |
| `latent_interest` | Interview mentions the other shop: 0.3-0.5; doesn't: 0.05-0.15 | Set by hand |
| `talkativeness` | From the "when did you last tell someone" answer | Set by hand |
| `ad_sensitivity`, `social_links` | No rule yet | Set by hand |

No code applies these rules yet; the numbers are typed into the twin files.

### 3.2 Shop (`data/shops.json`)

`name`, `position`, `price` per item, `open`, `close`, `products`, `quality`, `avg_wait_min` and
`marketing` (`reach`, `message`). Prices are in VND.

### 3.3 Scenario (`data/scenarios/*.json`)

An id, an optional parent, and dated overrides. Parent overrides apply first, then the child's.

| Key | Meaning |
| --- | --- |
| `overrides[].set` | Dotted fields to change, e.g. `price.latte` |
| `overrides[].unset` | Fields to restore to their `shops.json` value |
| `days`, `focus_shop` | Run length; the shop being analysed. Both inherit from the parent |
| `role` | `baseline`, `control`, `whatif`, `situation` or `ablation` |
| `bundle: false` | Run on demand, not included in `public/runs.json` |
| `source` | Where it came from; user scenarios keep the original sentence |

Special fields: `exists_from_day` (the shop is absent before that day), `permanently_closed`, and
`prompt.shop_label` (renames a shop in the model's text only).

### 3.4 Trajectory row

One row per twin per day. Fields are in [backend.md](backend.md#21-trajectory-row).

## 4. One day

### 4.1 Order

For each twin in id order: apply yesterday's gossip, then marketing and any opening-day bump; score
disruption; decide; update habit. Then one word-of-mouth pass, and a state snapshot is saved.

### 4.2 Autopilot

No model call. The twin goes to the regular shop with valence +0.3. If the shop can't serve them but
the shock is within their threshold, they skip coffee with valence −0.2.

### 4.3 Deliberation

**Skip rule first, no model call:** if the shop is shut, curiosity about every other shop is below
0.20, and no previously visited alternative is open, the twin skips with valence −0.3.

Otherwise the model gets four blocks: identity with three relevant interview lines, what is wrong
today, the options, and the last three days. It returns `choice`, `primary_driver`,
`secondary_driver`, `valence` and `reasoning`. Drivers come from a fixed list: habit, hours, price,
distance, wait, product, curiosity, social, quality.

The reply is validated locally. Choosing a shop that is shut is rejected. An invalid reply is retried
once (temperature 0.7, then 0.3). After that, or when no model is available, the twin behaves as on
autopilot and the row is marked `llm_failed`. Reasoning is cut at 40 words.

## 5. What-ifs

### 5.1 Snapshot and fork

A child scenario loads its parent's state and random stream from the day before its first override,
so the override is the only difference. Changing whether a shop exists forces a rerun from day 1.

### 5.2 Control arm

`cf_null` is the world without our change. Losses that also happen there are not blamed on us.

### 5.3 Paired comparison

Branches are compared twin by twin, never only in total. "Returns 3 of 4" means three of the four
customers the baseline lost end the run at the focus shop.

## 6. Analysis

Arithmetic over rows. Conclusions are withheld if any input row is a fallback.

### 6.1 Break day

The first day focus-shop sales move at least 25% from the previous three-day average, up or down,
when the control does not move the same way.

### 6.2 Obvious reading vs actual driver

- **Obvious reading:** the change with the largest weight in `data/naive_weights.json`. Price is
  weighted high on purpose, to imitate a hurried owner.
- **Actual driver:** drivers given by twins who changed shop that day; secondary drivers count half.

If they differ, the result is a "surprise".

### 6.3 Evidence

Two quotes: one twin who moved, and one who took a shock and did not go to a competitor.

### 6.4 Impact

Customers lost in the baseline, minus those also lost in the control.

### 6.5 Confidence

`0.7 × stability + 0.3 × support`. Stability is how often seeds agree on a twin's choice. Support is
a keyword match between the driver and the twin's interview. It needs three usable seeds; otherwise
it is reported as unmeasured. It measures self-consistency, **not accuracy against real life**.

### 6.6 Narration

Fixed sentence templates filled from the computed values. No model call.

### 6.7 Flows and question template

`flows` lists who left for whom, who came back, and why, per day. A scenario with a new competitor
leads with flows; any other leads with the break day.

## 7. The shipped demo

### 7.1 Scenarios

| Scenario | What changes | Bundled |
| --- | --- | --- |
| `baseline` | Day 4: opens 07:00 instead of 06:30, latte 45k → 48k | Yes |
| `cf_null` | Control: no change, but a 12-minute wait from day 6 | Yes |
| `cf_restore_hours` | Day 5: reopens 06:30, keeps 48k | Yes |
| `cf_discount` | Day 5: reopens 06:30, latte 38k | Yes |
| `s2_entrant` | Starbucks only opens on day 4, plus the baseline change | No |
| `s2_entrant_only` | Starbucks opens on day 4; Simffee changes nothing | No |
| `abl_rename` | `s2_entrant` with Starbucks shown to the model as "Shop B" | No |

### 7.2 Results (committed cache, seed 0)

- Sales break on day 4, down 76%. Obvious reading: price. Actual driver: hours.
- Six of eight regulars are lost. The control also loses two of them (see 13).
- Confidence is 0.89 for the break day and unmeasured for both what-ifs.

| Fix | Lost customers who return | Revenue vs baseline, days 5-7 |
| --- | --- | --- |
| Reopen at 06:30 | 6 of 6 | +290k a day |
| Reopen and discount | 6 of 6 | +240k a day |

Renaming Starbucks leaves 90% of choices unchanged (80% of deliberated ones), averaged over seeds
0-2.

## 8. The ten twins

| Id | Name | Usual time | Habit Simffee / Starbucks | Curiosity about the other shop | Threshold |
| --- | --- | --- | --- | --- | --- |
| T01 | Minh | 06:45 | 0.80 / 0.07 | 0.35 | 0.45 |
| T02 | Hà | 06:40 | 0.80 / 0.10 | 0.40 | 0.40 |
| T03 | Linh | 07:10 | 0.93 / 0.03 | 0.10 | 0.60 |
| T04 | Tùng | 08:00 | 0.70 / 0.20 | 0.25 | 0.50 |
| T05 | Ngọc | 06:30 | 0.73 / 0.17 | 0.45 | 0.35 |
| T06 | Đức | 06:50 | 0.77 / 0.13 | 0.30 | 0.45 |
| T07 | Vy | 06:35 | 0.87 / 0.03 | 0.05 | 0.50 |
| T08 | Mai | 06:40 | 0.90 / 0.00 | 0.15 | 0.70 |
| T09 | Khoa | 07:30 | 0.20 / 0.73 | 0.10 | 0.50 |
| T10 | An | 08:15 | 0.10 / 0.87 | 0.35 | 0.55 |

T03, T06 and T08 have a `say_do_gap`: they describe themselves differently from how they behave, and
the prompt tells the model to follow the behaviour. The `role` text in each twin file is the
hackathon's intended storyline. The model never sees it, and results do not always match it.

## 9. User interface

| Page | Shows |
| --- | --- |
| Town | Bundled scenarios played day by day |
| Shop interior | A stand-alone toy; not connected to the engine |
| Model | Per-day numbers for a bundled scenario |
| Why | The analysis in section 6 |
| Ask | A typed what-if, run through the API |

If the API or model key is missing, Ask shows a labelled illustrative sketch from a canned pool. It
is not a simulation result.

## 10. Reproducibility

### 10.1 Decision cache

Model answers are stored in `cache/`, keyed by a hash of everything that could change them: twin,
state, shops, prompt, schema, model, token limit, scenario, seed and day. Any change is a new key.

### 10.2 Determinism

Twins run in id order and gossip has its own seeded random stream. The seed is not sent to the model,
so repeatability comes from the cache.

### 10.4 What is committed

`cache/` and `public/runs.json` are committed, so a clone runs with no key. `runs/` is ignored.

## 11. Translator

One model call turns a sentence into actions from the closed list in `data/actions.json`. Code then
validates them and compiles the overrides. The model never writes an override itself.

- Limits: 6 actions, prices 0.3-3× the base price, waits of 0-30 minutes, nothing before day 2.
- An action starts the day after the parent's change unless the sentence says otherwise.
- Anything outside the list comes back as `unsupported` with a reason.
- An invalid translation is retried once with the problems listed. Good ones are cached.

## 12. Live what-ifs

The API translates, checks, forks from the parent's snapshot, runs the seeds and analyses. A run that
exceeds the timeout continues in the background and the page polls for it. Endpoints are in
[architecture.md](architecture.md#5-http-api).

## 13. Known gaps between the model and reality

Measured by running the engine, 2026-12-24. Nothing else changed in each run.

| Change at Simffee | Twins who reconsidered |
| --- | --- |
| Halve all prices, 28 days | 0 |
| Quality 1.0 and ad reach 1.0, 28 days | 0 |
| Quality 0, 28 days | 0 |
| Add croissants, 7 days | 0 |
| Latte 45k → 48k alone, 7 days | 0 |
| Open at 07:00, 7 days | 6 of 10 |

1. **The headline result is built in.** A 3k rise scores 0.27; the lowest threshold is 0.35. Price
   could not have been the trigger.
2. **Quality and added menu items have no effect.** Neither appears in the prompt or the disruption
   score, although the translator accepts both.
3. **A shop can't win a rival's regulars by its own changes.** Twins only notice their own shop, and
   gate 3 is out of reach while habit is above 0.70.
4. **The control is not clean.** `cf_null` has a day-6 wait spike the baseline lacks. That spike
   causes both "would have left anyway" losses.
5. **Arrival times are fixed.** Nobody waits ten minutes for a 07:00 opening.
6. **No weekdays, baskets or costs.** One item per visit, and revenue rather than profit.
7. **The what-if fixes are decided by rule.** After reopening, habit is still above 0.60, so every
   customer returns on autopilot without a model call.
