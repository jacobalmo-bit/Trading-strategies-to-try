# 0001 — Koroush AK Mean-Reversion (Reversal)

| | |
|---|---|
| **Source** | [@KoroushAK](https://x.com/KoroushAK) — "My Reversal Trading Strategy" article |
| **Date logged** | 2026-06-15 |
| **Style** | Discretionary intraday mean-reversion (fade fast spikes into S/R) |
| **Market** | Crypto (intended); generalises to liquid intraday markets |
| **Timeframe** | 1m–15m (1m entry trigger) |
| **Status** | 🔧 Coded (not yet backtested) |
| **Implementation** | `trading-reversal-strategy/koroushakreversal.pine` (Pine v6) |

## The claim (as posted)

Fade fast spikes into support/resistance — counter-trade momentum traders who
entered from an exhausted position, so the level holds and price reverts. Graded
by a 4-filter checklist:

1. **Fast spike** into the level (1–2 big candles, not a grind) — *most
   important; author cites ~70% reversal win-rate on fast spikes in his data.*
2. **Flat / decreasing volume** into the level (judged *before* the spike).
3. **Choppy tape** — frequent price/30-MA crossovers, sideways MA.
4. **Choppy left-hand side** — prior ~4–8h chopped sideways, levels respected.

Execution: on the 1-minute chart, wait for one candle to **close back inside**
the level after the spike. Stop at the recent swing high/low, minimum 1% away.
Take profit at **1R** (1:1).

## How it has been mechanised

Already coded (see implementation). Discretionary parts automated:

| Article rule | Mechanisation |
|---|---|
| Hand-drawn S/R | Most recent swing pivots (`pivothigh`/`pivotlow`) |
| Fast spike | Approach range over N bars ≥ k×ATR |
| Flat/down volume | Volume-SMA slope before the spike not rising past tolerance |
| Choppy MAs | ≥ N price/30-MA crossovers + sideways MA |
| Choppy left side | Kaufman efficiency ratio ≤ threshold |
| Entry | Wick through level + close back inside |
| Stop / TP | Swing high/low floored at 1%; 1R target |
| Grading | Risk scales with filters passed (A = 4/4 → full risk) |

## Score

| Dimension | Score /5 | Notes |
|---|:--:|---|
| Profitability evidence (×3) | 2 | Author's ~70% figure is discretionary/self-reported; the mechanised version has **not** been backtested yet. No out-of-sample proof. |
| Automatability (×3) | 3 | Mechanised via pivots/ATR/ER, but the author *stresses* manual level-drawing and judgment — the auto-levels are a proxy of uncertain fidelity. |
| Edge plausibility (×2) | 4 | Fading exhausted momentum into levels in chop is a real, behaviourally-grounded edge. |
| Risk management (×2) | 4 | Well-defined: swing stop, min-1% floor, 1R target, grade-scaled sizing. |
| Robustness (×1) | 2 | Many tunable filter thresholds → real overfit risk; untested across assets/regimes. |
| Operational simplicity (×1) | 3 | Standard intraday crypto data, but 1m execution demands genuine low-latency automation or constant screen time. |
| **Weighted total** | **36/60** | 6 + 9 + 8 + 8 + 2 + 3 |

**Verdict:** Promising (sits right at the Promising threshold). Plausible edge
and solid risk design, held back by zero out-of-sample evidence and overfit risk
from the filter stack.

## Automation gaps

- **Level selection** is the big one — the author draws S/R by eye; swing pivots
  approximate but won't always match a human's read. Worth testing pivot length
  sensitivity and alternative level definitions (prior day H/L, VWAP bands).
- **Filter thresholds** (spike ×ATR, ER cutoff, crossover count) are judgment
  calls baked into inputs — each is a degree of freedom to overfit on.

## Comparison to what we've tried

Baseline entry — the first and (so far) only implemented strategy. Future
mean-reversion submissions should be diffed against this one to avoid logging a
re-skin of the same fade-into-a-level idea.

## Next action

**Backtest it.** Run the Pine script in TradingView's Strategy Tester on several
intraday crypto symbols and a few date ranges; record net profit, win rate,
profit factor, and max drawdown here, then move status to 📊 Backtested. The
single most valuable thing this strategy lacks is out-of-sample numbers.
