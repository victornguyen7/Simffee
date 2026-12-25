# Roadmap

Where the project is going. What works today is in [spec.md](spec.md). Code comments cite the step
labels below (`ROADMAP B2`), so keep them stable.

## 0. Goal and status

> *Describe your situation and your plan in plain words. Simulated customers live through it day by
> day. You see who did what, why, and what it cost. Change the plan, run it again.*

The hackathon proved the idea on invented people. The next goal is something a real shop can rely on.

| Phase | What | Status |
| --- | --- | --- |
| A | Typed what-ifs for the shop's own changes | Done |
| B | A competitor opens | Done |
| R | Make it realistic: mechanism, real data, validation | **Proposed next** |
| C | Launching a new shop | Not started |
| D | Happy hour, bundles, loyalty, delivery | Not started |
| E | A generated crowd, for counts | Not started |

## 1. The rule that keeps it a simulation

A situation or action can be simulated only if it changes something a twin can perceive: a shop
field, whether a shop exists, or the twin's own state. Anything else would be the model's opinion.
Both lists below are closed, and "we can't simulate that yet" is a correct answer.

## 2. Situations

| # | Situation | Status |
| --- | --- | --- |
| S1 | Our shop changes hours, price, wait, menu, quality or marketing | Works, with gaps (section 3) |
| S2 | A competitor opens | Works |
| S3 | We launch a new shop, including to people who don't buy coffee out | Phase C; counts in E |
| S4 | A competitor changes or closes | Works; only its own regulars react |
| S5 | The market shifts: a new office, a season, a closed road | Phase E |

## 3. Actions

| # | Action | Status |
| --- | --- | --- |
| A1 | Open or close earlier or later | Works |
| A2 | Change a price | Rises can cause a shock; **cuts never do**, and rivals' regulars don't notice (R1) |
| A3 | Add or drop an item | Dropping works; **adding has no effect** (R1) |
| A4 | Change the wait | Works |
| A5 | Change quality | **No effect** (R1) |
| A6 | Advertise | Raises curiosity, but **can't win a loyal customer alone** (R1) |
| A7 | Close for good | Works |
| A8 | Loyalty card | Phase D |
| A9 | Delivery or pre-order | Phase D |
| A10 | Happy hour | Phase D |
| A11 | Bundle | Phase D |
| A12 | Events, music, atmosphere | Unsupported: twins can't perceive it |

## 4. Where the people come from

| Stage | People | Label shown |
| --- | --- | --- |
| Today | 10 hand-built twins | Synthetic, 10 twins |
| R2 | Twins derived from a shop's own records and interviews | Derived from N records |
| C | Plus three who don't buy coffee out | 13 twins, 3 of whom don't buy coffee out |
| E | Plus a generated crowd calibrated to the twins | Generated agents, with agreement shown |

## 5. Phases

### Phase R: from demo to real use (proposed)

In order, because each step depends on the one before. The gaps are listed in
[spec section 13](spec.md#13-known-gaps-between-the-model-and-reality).

| Step | What | Done when |
| --- | --- | --- |
| R1 | Fix the mechanism: every offered action has an effect or is removed; twins can notice other shops; arrival times can shift; the control is clean | Each action changes a result in a test, and price can win or lose on its merits |
| R2 | Real data: import a shop's sales export and derive habits from it | A twin is built from real records with no hand-typed numbers |
| R3 | Validation: predict a past change at a real shop, following [protocol.md](protocol.md) | It beats "everyone does what they usually do", or we learn it doesn't |
| R4 | Product: accounts, database, job queue, profit instead of revenue | Two shops can use it at once without seeing each other's data |

R2 and R3 decide whether this is a real product, so R4 waits for them.

Detailed proposal for replacing the language model: [our own behaviour model](update/behavior-model.md).

### Phase A: typed what-ifs (done)

| Step | What |
| --- | --- |
| A1 | Scenario fields `days`, `focus_shop`, `source`, `unset`, `prompt.shop_label` |
| A2 | Translator: `engine/translate.py`, `data/actions.json` |
| A3 | Local API: `api/` |
| A4 | Ask page |
| A5 | `cf_discount` restores hours as well as cutting the price |

### Phase B: a competitor opens (done)

| Step | What |
| --- | --- |
| B1 | `exists_from_day`: a shop can be absent before a given day |
| B2 | `new_entrant` disruption and opening-day curiosity |
| B3 | `analyzer/flows.py`: who left for whom, and who came back |
| B4 | Scenarios `s2_entrant` and `s2_entrant_only` |
| B5 | Translator and analyzer understand "a competitor opens on day N" |
| B6 | `abl_rename`: tests whether twins react to the brand name |

### Phase C: launching a new shop

| Step | What |
| --- | --- |
| C1 | A "dormant" state for people with no coffee habit, and how they become customers |
| C2 | Three non-coffee-buying twins |
| C3 | A 14-day launch scenario where our shop is the newcomer |
| C4 | Analysis of who came, from where, and who stayed |
| C5 | Translator understands "I'm opening a shop at..." |

### Phase D: richer actions

| Step | What |
| --- | --- |
| D1 | Happy hour and bundles |
| D2 | Loyalty balance per twin |
| D3 | Delivery: distance and queue removed for app users |

Each new action needs an entry in `data/actions.json`, translator examples, a test that it has an
effect, and a test that results without it are unchanged.

### Phase E: the crowd

About 500 generated agents using a simple statistical choice model fitted to the twins' decisions, so
answers can be counts instead of ten opinions. `analyzer/flows.py` was written to accept them.

The original step-by-step designs for C, D and E are in the
[old roadmap](https://github.com/victornguyen7/Simffee/blob/0afbe44/spec/ROADMAP.md#5-phases).

## 6. Order and what never gets cut

R → C → E, with D at any point after R1. C and E add people to the simulation, so they are worth
little until R3 shows the people behave realistically.

Never cut: the "unsupported" answer, the summary of what was actually simulated, the cost line, and
the synthetic-data label.
