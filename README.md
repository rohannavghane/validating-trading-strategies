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

## Install

Claude Code:

    git clone https://github.com/rohannavghane/validating-trading-strategies ~/.claude/skills/validating-trading-strategies

Or copy `SKILL.md` into a folder named `validating-trading-strategies` inside your skills directory. Claude loads it when
you discuss a backtest, compare strategy variants, or talk about going live.

## Note

This is a method for testing ideas, not investment advice, and it contains no trading strategy.
