# Plan: our own behaviour model

**Status:** proposal, 2026-12-24. Nothing here is built. It expands steps R1-R3 of the
[roadmap](../roadmap.md#phase-r-from-demo-to-real-use-proposed).

## 1. Summary

Today a general-purpose model (Qwen, through Groq) role-plays each customer. We want to replace it
with models trained on how people really buy coffee.

**Proposal: two small models instead of one large one.**

| Model | Job | Trained on |
| --- | --- | --- |
| Choice model | Decides what people do | Real purchases, a survey, a real shop change |
| Talking model | Puts decisions into words | Interviews and reviews |

The choice model comes first. It holds the value of the product, and it is small enough to train on
a laptop. The talking model is optional and comes last.

## 2. Why change

- **Most levers do nothing.** Halving prices, perfect quality or a new menu item moves nobody
  ([spec section 13](../spec.md#13-known-gaps-between-the-model-and-reality)).
- **Nothing is learned from people.** The thresholds are typed in by hand, and Qwen's answers have
  never been compared with real customers.
- **Reasons are self-reported.** "Hours caused it" currently means the model said so.
- **It doesn't scale.** Each deliberation is a paced network call, so thousands of customers are
  impractical.

### Options considered

| Option | Verdict | Why |
| --- | --- | --- |
| Train a language model from scratch | No | Needs far more text and compute than we have, for a worse result |
| Train on Qwen's saved answers | No | 322 answers about ten invented people, 60% of them "skip coffee"; we'd copy guesses |
| Fine-tune a language model to make the decisions | Later, as a comparison | Needs many real choices first |
| **Train a choice model on real behaviour** | **Yes** | Needs less data, is fast, and can be explained |

Research points the same way. In an energy survey study, a classic choice model
[beat language models][mixed-logit]. Another study found their answers
[can't yet replace real preference data][synthetic], though past choices helped. [Centaur][centaur]
shows fine-tuning can work, using over 10 million real choices from about 60,000 people.

## 3. What to simulate

| Behaviour | First version | Later |
| --- | --- | --- |
| Go for coffee today? | Yes | Weather, holidays |
| What time? | Yes: can shift around the usual time | Commute patterns |
| Which shop, or none? | Yes | More than two shops |
| What to buy? | Usual item or a substitute | Several items per visit |
| Forming and losing habits | Yes | Different speeds per person |
| Telling a friend | Yes: chance of telling, and its effect | Online reviews |
| Actual conversations | No | Talking model; display only |
| Noticing a change at another shop | Yes: chance of noticing | Adverts, social media |

Out of scope: anything a customer can't perceive, as in [roadmap section 1](../roadmap.md).

## 4. How the choice model works

Each day, every option gets a score for each person. "No coffee" is always an option.

```text
score(person, option) =  taste for this shop
                       + habit
                       + quality and menu match
                       + friends' opinions
                       − price
                       − walking distance
                       − waiting time
                       − shift from usual time
```

Shut shops, and changes the person hasn't noticed, are handled before scoring. Scores become
probabilities, for example 70% Simffee, 20% none, 10% Starbucks. One option is then drawn at random.

- **Training** finds the weights that best explain real choices.
- **People differ.** Each person has their own weights, pulled towards the average when we know
  little about them. This is a *mixed logit* model, a standard tool for studying choices.
- **Habit** is updated after every visit, as now, but its speeds are learned instead of set by hand.
- **Start simple.** Add machine learning such as boosted trees only if it wins on unseen data.

### What we get

- Every lever can have an effect, and data decides how large it is.
- **Causes are measured, not claimed.** Undo one change at a time and see how the probabilities move.
- Thousands of simulated customers, so answers become ranges: "lose 8-14% of regulars".

## 5. Data

This is the hardest part. No single source is enough.

| Source | Teaches | Can't teach |
| --- | --- | --- |
| [Coffee sales with anonymous card ids][card], about 3,500 sales | Habit, timing, repeat visits | Rival visits, or why a day was skipped |
| [Foursquare check-ins][checkins], up to 22.8 million | Choosing between places, distance | Prices, waits; only visits people chose to share |
| Our own survey | Price, wait, hours and quality trade-offs | Real behaviour; people overstate |
| A partner café's sales | Real local habits | What happens elsewhere |
| One real change at that café | **Cause and effect** | Other kinds of change |

Two traps:

- **No variation, no lesson.** If a shop never changed its prices, its sales can't show what a price
  rise does. The survey and the real change fill that gap.
- **Habit and taste look alike.** Someone who goes daily may be loyal or may simply live next door.
  Separating them needs many visits per person, including after something changed.

### Survey sketch

100-200 coffee drinkers, about ten questions each: *shop A, shop B or no coffee?* Price, wait,
distance, opening time and quality vary between questions. Also ask about their last week of real
visits, to check the answers against behaviour. The numbers are starting guesses; run a small pilot
before fixing them.

### Rules for data

- Check each public dataset's licence before using it, and especially before commercial use.
- Real people's data never enters this repository. Follow
  [protocol section 6](../protocol.md#6-handling-peoples-data).
- Keep a record of where every training row came from.

## 6. How we know it works

**The bar:** beat "they do what they usually do" on people and dates the model has never seen.

| Test | Question |
| --- | --- |
| Later dates | Can it predict next month from this month? |
| New people | Does it work for someone it wasn't trained on? |
| Honest probabilities | When it says 70%, does it happen about 70% of the time? |
| Direction | Does a higher price or longer wait ever *attract* people? It shouldn't |
| Against Qwen | Is it better than what we have now? |
| Real change | Did it predict the café's change, written down beforehand? |

Only the last test shows the model can answer what-if questions. The others are necessary but not
enough. If it can't beat the simple baseline, stop and fix the data before adding complexity.

## 7. Fitting it into Simffee

| Part | Change |
| --- | --- |
| `engine/decide.py` | The choice model replaces the autopilot gate and the model call |
| `engine/disruption.py` | Thresholds go; what someone notices becomes an input |
| `engine/habit.py`, `gossip.py` | Same idea, learned numbers |
| `engine/schema.py` | Rows record the probabilities and model version; reasons come from the scores |
| `analyzer/` | Causes from undoing changes; ranges instead of the current confidence score |
| `data/twins/` | Twins built from data; the ten invented ones stay as test cases |
| `engine/llm.py`, `translate.py` | Still used to turn a typed question into a scenario |
| Scenarios, forks, town, Ask page | Mostly unchanged |

Compared branches must use the same random draws, so a difference comes from the change and not from
luck. Keep the current engine selectable until the new one has passed section 6.

## 8. The talking model (last)

It would explain a decision already made, in that person's voice, and write short chats between
friends. It **never** changes a choice or a number.

- Start with an existing model and a good prompt. Fine-tune only if the result isn't good enough.
- Fine-tuning would use a small open model and real interview text, with consent.
- The current 8 GB Mac is tight for this, so plan on a rented GPU.

## 9. Stages

| Stage | Work | Continue if |
| --- | --- | --- |
| 0. Check the data | Open the card data; check licence, repeat customers, gaps | Enough people have many visits |
| **1. First checkpoint** | Three-way test on return visits (below) | Our model beats both the simple rule and Qwen |
| 2. Trade-offs | Pilot, then run the survey; fit the choice model | Effects point the right way on unseen people |
| 3. Integrate | Run it inside the engine beside the current one | Every lever has a tested effect |
| 4. Prove it | Predict a real café's change in advance | It beats the baseline |
| 5. Voice | Talking model | Stages 1-4 are done |

Finding a partner café can start now, because it is likely to be the slowest step.

### First checkpoint: is our own model worth it?

A small, cheap test before paying for a survey or a GPU. It uses the public card data from stage 0.

1. Hide the last few weeks of purchases. Nothing may be tuned on them.
2. For each customer and each hidden day, ask three contenders: *what is the chance they buy?*
   - **Simple rule:** they keep their usual pattern, such as the same weekdays as before.
   - **Qwen:** given the same purchase history as text.
   - **Our model:** a small model trained on the earlier purchases.
3. Score all three against what really happened, on the same customers and days. Check both how often
   they are right and whether their percentages are honest (section 6).

Write down the scoring method and the smallest win that counts **before** looking at the hidden weeks.

| Result | What we do |
| --- | --- |
| Our model clearly wins | Go on to stage 2 |
| Qwen wins | Keep Qwen for decisions for now; find out what it knows that our model doesn't |
| The simple rule wins, or it's a tie | Stop and get better data before building a better model |
| Too few repeat customers to tell | No verdict; use another dataset or a café's sales |

**What it can't show:** how people react to price or hours changes, or how they choose between shops.
The card data covers one seller. Stages 2 and 4 test those.

Before sending any purchase history to Groq, check that the dataset's licence allows it. Otherwise
run Qwen locally.

## 10. Risks

| Risk | Response |
| --- | --- |
| No partner café | Stages 0-3 still work, but we can't claim real accuracy |
| Public data doesn't match our market | Use it to build the method, then refit on local data |
| Survey answers differ from behaviour | Adjust them with real purchases |
| One café's results don't transfer | Say so; test a second café before claiming more |
| Too few visits per person | Lean on group averages and show wider ranges |

## 11. Decisions needed

1. **Main goal:** a product for café owners, or learning to train models? The order above assumes a
   product. For learning, the talking model could move earlier.
2. **Market:** Vietnam or the US? This decides the survey, the prices and the café.
3. **Access:** can we reach a café, or 100 or more coffee drinkers?
4. **Budget** for survey rewards and a rented GPU.

Record the answers in [decisions.md](../decisions.md).

## Sources

Read as search summaries only, not in full. Read them properly, and check dataset licences and
sizes, before relying on them.

- [Choice models vs language models in energy surveys][mixed-logit]
- [Language models as synthetic survey respondents][synthetic]
- [Centaur and the Psych-101 dataset][centaur]
- [Coffee Sales dataset][card]
- [LBSN2Vec++ Foursquare check-ins][checkins]

[mixed-logit]: https://arxiv.org/abs/2503.10652v2
[synthetic]: https://neurips.cc/virtual/2026/169654
[centaur]: https://arxiv.org/abs/2410.20268
[card]: https://gts.ai/dataset-download/coffee-sales-dataset/
[checkins]: https://doi.org/10.4121/15112308
