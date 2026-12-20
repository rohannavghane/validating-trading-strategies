# validating-trading-strategies

A Claude skill for judging a trading strategy's backtest before any money goes on it. It treats a profitable backtest as
unproven and asks Claude to try to break it first.

## What it checks

Twelve checks, with the pass marks written down before the run:

1. No look-ahead
2. Realistic fills and costs
3. Beats the benchmark clearly
4. Beats a random-entry control (same exits, direction from a coin flip)
5. Point-in-time universe, including delisted names
6. The untouched hold-out period holds up
7. Nearby parameter settings hold, and the result is deflated for the size of the search
8. Works in liquid names and at size
9. Not carried by a few lucky trades
10. A drawdown you could actually sit through
11. Still ahead after costs and tax
12. Alpha, not just more market exposure

A strategy that survives is a candidate for paper trading, not a decision to trade.

## A worked example: profitable in both periods, and still rejected

The idea is a common chart setup: buy a stock when its weekly close breaks out of a range that lasted several months, put
the stop just under the range, and sell on a daily close below the 50-day average. It was tested on Indian (NSE) stocks
with a 0.5% round-trip cost. The rules and pass marks were fixed first, on 2008-2019; 2020-2026 was kept unseen.

| | 2008-2019 (used to decide) | 2020-2026 (unseen) |
|---|---|---|
| Trades | 298 | 577 |
| Net result per trade | +2.93% | +2.97% |
| Profit factor | 1.71 | 1.64 |

It made money in both periods, at almost the same rate. Most people would stop here and trade it.

The control (check 4) says otherwise. For every trade, other stocks that were simply in an uptrend were bought on the same
day and sold by the same rules. In 2020-2026 those ordinary stocks made +1.66% per trade after costs, and week by week
the breakout trades were no better than them (t = 0.0). Ten trades out of 577 produced 71% of the profit (check 9).

Verdict: rejected. The exit rule and a rising market earned the return. The breakout pattern added nothing.

A second version of the same setup, with a 1:2 profit target and a "do not chase" filter, passed every check on
2008-2019, the control included: 391 trades, +0.95% per trade, profit factor 1.34. On the unseen years it made
-0.02% per trade over 704 trades, profit factor 1.00. The filter had been chosen by looking at the 2008-2019 trades,
which is exactly what check 6 exists to catch.

## A second example: a popular day-trading skill pack

[day-trader-skill](https://github.com/jakeschincariol/day-trader-skill) is an open-source pack of Claude skills built
around an opening-range breakout. It is honest about its odds (its own README calls its example "close to a coin flip").
The 12 checks put numbers on that, using its default rule on Indian (NSE) stocks, not the US market it is written for:

| | 2022-2024 | 2025-Nov 2026 (unseen) |
|---|---|---|
| Breakout signals | 110,859 | 71,326 |
| Result per trade before costs | -0.024R | -0.005R |
| Result per trade after Indian costs | -0.214R | -0.194R |
| Random entries, same stop and target, before costs | +0.015R | +0.007R |

It fails 10 of the 12 checks. Before costs the entry is no better than random; with a stop about 0.8% away, costs do the
rest. The full write-up, with the pass marks fixed beforehand and the limits of the test, is in
[examples/day-trader-skill-orb.md](examples/day-trader-skill-orb.md).

## Does the skill change what Claude does?

In a small test, fresh Claude agents were given a tempting backtest with clean data, realistic fills and a hold-out, and
asked for a go or no-go.

| | Asked for the random-entry control | Held to "candidate, not a decision" |
|---|---|---|
| With the skill (3 runs) | 3 of 3 | 3 of 3 |
| Without it (3 runs) | 0 of 3 | one suggested starting small on Monday |

Three runs each is a small sample; it shows the direction, not a measured rate.

## Install

Claude Code:

    git clone https://github.com/rohannavghane/validating-trading-strategies ~/.claude/skills/validating-trading-strategies

Or copy `SKILL.md` into a folder named `validating-trading-strategies` inside your skills directory. Claude loads it when
you discuss a backtest, compare strategy variants, or talk about going live. You can also call it by name:
`/validating-trading-strategies`.

## Note

This is a method for testing ideas, not investment advice, and it contains no trading strategy. Licence: MIT.
