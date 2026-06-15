# Evaluation Framework

Every strategy is scored the same way so they're directly comparable. Scoring is
deliberately skeptical: the default assumption is that an edge posted on X is
either curve-fit, discretionary in a way that hides the operator's skill, or
already arbitraged away. The job of evaluation is to **try to disprove the
edge** and see what survives.

## The six dimensions (0–5 each)

| # | Dimension | Question it answers | Weight |
|---|---|---|:--:|
| 1 | **Profitability evidence** | Is there real, out-of-sample proof it makes money — not just an in-sample equity curve? | ×3 |
| 2 | **Automatability** | Can it be fully mechanised, or does it lean on discretion ("draw the level", "feel the tape")? | ×3 |
| 3 | **Edge plausibility** | Is there a *reason* it should work (structural / behavioural), or is it pattern-matching noise? | ×2 |
| 4 | **Risk management** | Are stop, position size, and R:R defined and survivable through a losing streak? | ×2 |
| 5 | **Robustness** | Few parameters, stable across regimes/assets/timeframes — i.e. not overfit? | ×1 |
| 6 | **Operational simplicity** | Realistic data, infra, and monitoring burden to actually run it? | ×1 |

**Weighted total out of 60.** The two stated priorities — *consistent
profitability* and *automation* — carry the heaviest weight (×3 each).

### Score anchors (per dimension)

- **0** — absent / fails outright
- **1–2** — weak, major red flags
- **3** — plausible but unproven
- **4** — solid, minor caveats
- **5** — strong, well-evidenced

## Reading the weighted total

| Weighted total /60 | Verdict |
|---|---|
| 48–60 | **Priority** — build and backtest now |
| 36–47 | **Promising** — worth coding when there's time |
| 24–35 | **Marginal** — needs a specific reason to pursue |
| < 24 | **Reject** — log the reason, move on |

## Automatability sub-checklist

Because automation is a core goal, score dimension 2 against these concretely:

- [ ] Entry trigger is a precise, codeable condition (no "use judgment")
- [ ] Levels / zones are algorithmically definable (pivots, VWAP, prior H/L…)
- [ ] Exit (stop + target) is rule-based
- [ ] Position sizing is formulaic
- [ ] No required human-in-the-loop step during market hours
- [ ] Data needed is available from a normal feed (no alt-data, no manual scrape)

Each unchecked box is a point off and a note in the strategy's "Automation gaps"
section.

## Red flags that cap a score

- Results shown only on a single hand-picked chart → profitability capped at 2.
- "It's 80% win rate" with no R:R or sample size → profitability capped at 2.
- Requires reading order flow / sentiment by eye → automatability capped at 2.
- More than ~6 tunable parameters with no out-of-sample test → robustness capped at 2.
- Sells a course / signal group as the real product → treat all claims as marketing; evidence burden goes up.

## Pipeline (status)

`🗒️ Backlog → 🔧 Coded → 📊 Backtested → 🧪 Forward-tested → ✅ Live`
(or `❌ Rejected` at any stage, with the reason recorded).

A strategy only advances a stage when the prior stage's evidence exists in its
note. No skipping straight to "Live" off a backtest.
