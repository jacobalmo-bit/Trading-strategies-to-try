# Trading Strategies — Evaluation Vault

A running, organized **bucket for trading strategies** (mostly sourced from X /
Twitter) so each one can be evaluated consistently, scored, and compared against
everything tried before. The goal driving every evaluation:

> Find something **truly profitable on a regular basis** and **as automated as
> possible.**

Those two priorities are weighted heaviest in the scoring rubric.

## How this vault works

1. **You send a strategy** (a link, a screenshot's text, a description, or Pine
   code). It goes in as a new entry, no matter how rough.
2. **It gets logged** in [`STRATEGY_LOG.md`](STRATEGY_LOG.md) — the master
   index / comparison table — and gets its own note in
   [`strategies/`](strategies/).
3. **It gets scored** against the shared rubric in
   [`EVALUATION_FRAMEWORK.md`](EVALUATION_FRAMEWORK.md) so apples compare to
   apples: edge, profitability evidence, automatability, risk, robustness,
   operational simplicity.
4. **It moves through a pipeline** — `Backlog → Coded → Backtested →
   Forward-tested → Live`, or `Rejected` with a reason. Nothing gets silently
   dropped; rejects stay logged so we don't re-litigate the same idea twice.

## Layout

| Path | What it is |
|---|---|
| [`STRATEGY_LOG.md`](STRATEGY_LOG.md) | Master comparison table — every strategy, score, and status at a glance |
| [`EVALUATION_FRAMEWORK.md`](EVALUATION_FRAMEWORK.md) | The rubric every strategy is scored against |
| [`strategies/`](strategies/) | One detailed note per strategy (the deep dive) |
| [`strategies/TEMPLATE.md`](strategies/TEMPLATE.md) | Copy this to start a new entry |

## Related repo

- **`trading-reversal-strategy`** — holds the actual implemented code (currently
  the Koroush AK reversal Pine script). The vault *references* implementations
  there; it doesn't duplicate them.

## Status legend

| Status | Meaning |
|---|---|
| 🗒️ Backlog | Logged, not yet built |
| 🔧 Coded | Mechanised into a script |
| 📊 Backtested | Run through a historical tester |
| 🧪 Forward-tested | Paper / out-of-sample validation in progress |
| ✅ Live | Trading real (or fully validated) |
| ❌ Rejected | Dropped — reason recorded |

> Not financial advice. This is a research log. Every strategy is treated as a
> hypothesis to be disproven, not a recipe to trust.
