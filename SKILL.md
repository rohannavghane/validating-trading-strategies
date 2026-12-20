---
name: validating-trading-strategies
description: Use when backtesting, evaluating, optimizing, or deciding whether to trade a quantitative or technical strategy — especially when a backtest looks profitable, beats a benchmark, you've been tuning parameters, or you feel ready to go live. Triggers include "the backtest shows", "it beats the index", "ready to deploy", comparing strategy variants, or any historical result that seems good.
---

# Validating Trading Strategies

## Core principle

**A profitable backtest is the null hypothesis, not evidence.** Treat every edge as fake until it survives a deliberate attempt to kill it. Most strategies that look good are overfit, survivorship-inflated, or statistically indistinguishable from random entries. Your job is not to confirm the strategy — it's to **try to destroy it** and adopt only what refuses to die.

**Violating the letter of these checks is violating their spirit.** A result that skips a check has not passed it.

## The one rule that comes first

**Pre-register before you run.** Write the exact rules, the parameters, the universe, AND the pass/fail thresholds in a file *before* seeing results. A threshold invented after the result is not a test. Tuning, then judging on the same data, is not a test.

## The kill battery

Run every check. A strategy is a *candidate* only if it survives all that apply — and a candidate is not a green light.

| # | Check | Fails if |
|---|---|---|
| 1 | **No look-ahead** | Any decision uses a bar's own (or a future) close/data. |
| 2 | **Realistic fills & costs** | Measured on next-bar-open fills with commission + slippage, not same-bar close. |
| 3 | **Beats the benchmark clearly** | CAGR only ~matches buy-and-hold the index. "Positive" is not the bar. |
| 4 | **Beats a random-entry control** | Same exits, matched trade frequency, **direction from a coin flip** — real edge must beat it with t ≥ 2 and above *every* random seed. |
| 5 | **Point-in-time universe** | Uses today's index members / today's survivors. Delisted names must be present or the result is optimistic. |
| 6 | **Out-of-sample holds** | Dev half decides; the untouched hold-out half collapses. |
| 7 | **Parameter neighbours hold, search deflated** | A lone peak — nearby settings lose (knife-edge = curve fit) — or the headline is just the best of a large grid, not deflated for how many parameter combinations were tried. |
| 8 | **Scales / works in liquid names** | Only works on tiny or illiquid stocks, or the position exceeds available liquidity. |
| 9 | **Not a few lucky trades** | Removing the best 5 trades erases the edge. |
| 10 | **Drawdown is survivable** | Max drawdown is one you would not actually hold through. |
| 11 | **After costs and tax still wins** | The margin over the benchmark lives only in the gross, pre-tax number. |
| 12 | **Alpha, not just beta** | The excess over the benchmark is really higher market exposure — it vanishes after beta/exposure adjustment, or lives only in a bull run and disappears in flat/down sub-periods. |

## The random-entry control (the check people get wrong)

This is the single most decisive test, and the easiest to fake. The control enters on **random days at the same frequency**, keeps the strategy's **real exits**, and — critically — takes its **direction from a coin flip, never from the real signal**. Letting the control borrow the signal's direction leaks the edge back in and makes garbage look profitable. If the real strategy cannot beat this control, the entry rule is random — stop.

## Reject ruthlessly

- A strategy that passes is a **candidate**, not a decision. Forward-test / paper-trade it before risking size.
- "Passes by the letter" (e.g. 3 of 5 neighbours clear the line, but the two that do are near-duplicates of the winner) is a **fail**. Say so.
- Report failed checks honestly, with the numbers. A validation that never rejects anything is broken.
- Prefer total profit AND smaller drawdown over a high win rate — win rate is the most gameable number.

## Rationalization table

| The thought | The reality |
|---|---|
| "The backtest shows 30% a year!" | On what universe, what fills, how many trades? Unverified CAGR is a rumor. |
| "It beats the index." | By how much, after costs, and does a coin-flip entry also beat it? |
| "I tuned it and now it's even better." | You tuned on the test set. That number is fiction until the hold-out confirms it. |
| "The random control is overkill here." | It is the whole test. The nicest-looking strategies are the ones it kills. |
| "This is obviously a real pattern." | 'Obvious' patterns are where overfitting hides. Make it beat the controls. |
| "Just peek at the hold-out this once." | One peek burns it. Now there is no out-of-sample. |
| "Close-fills are close enough." | Close-fills gave you prices you could never trade. Entries flip from winners to losers at the open. |
| "Delisted stocks don't matter much." | Survivorship can be the entire edge. Use a point-in-time universe. |
| "It's just one more parameter." | Every free parameter buys backtest performance and sells real-world return. |

## Red flags — STOP

- You decided the pass threshold *after* seeing the result.
- The random-entry control was never run, or it used the real signal's direction.
- You read the hold-out while tuning.
- The headline number uses same-bar-close fills or a current-membership universe.
- A single year, or ~5 trades, carries the whole result.
- You are about to deploy on the strength of a backtest alone.

**Any of these means: the strategy is unproven. Go back to the kill battery.**

## Common mistakes

- **Null-direction leak:** the random control inherits the real signal's long/short direction — the most common way a worthless strategy "passes".
- **Hold-out erosion:** tuning dozens of variants and checking the hold-out each time turns it into a second training set.
- **Benchmark laziness:** comparing to zero instead of to buying and holding the index.
- **Frictionless mirage:** a strong gross number that realistic costs erase — the gross figure is a trap, not a headline.
- **Beta in alpha's clothing:** a long-only system "beating" the index in a bull decade may just be carrying more market exposure. Adjust for beta and look at flat/down regimes before claiming skill.
- **Best-of-the-grid:** the top result of a wide parameter search is upward-biased by the search itself. Count the combinations tried and deflate the Sharpe accordingly.
