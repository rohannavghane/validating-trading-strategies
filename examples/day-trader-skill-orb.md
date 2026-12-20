# Case study: the opening-range breakout in day-trader-skill, through the 12 checks

[day-trader-skill](https://github.com/jakeschincariol/day-trader-skill) is a popular open-source pack of Claude skills for
day trading (MIT licence). It scans for setups, times an entry, plans a stop and target, and enforces risk limits. It is
upfront about its odds: its README describes its own example as "close to a coin flip", says "Most people who day trade
lose money", and defaults to paper trading.

This is what the 12 checks say about its one mechanical trade when the rule is run on five years of data.

## Read this first: what the test is and is not

- **Market:** Indian stocks (NSE), not the US stocks the pack is written for. The pack's own replay tool has 60 days of
  5-minute history; this test needed years, and the data available was Indian.
- **Costs are Indian costs.** The after-cost figures include Indian intraday charges (brokerage, securities transaction
  tax, exchange fees) of roughly 0.1% a round trip, plus 2 basis points of slippage a side. A US commission-free account
  would pay less. The before-cost figures and the random-entry comparison are the parts that carry over best.
- **It is a test of one rule with default settings,** not of the pack's software, which did what it says.
- **Not tested:** US data, the news and earnings skills, any discretionary use.

## The rule

From the pack's defaults: the opening range is the first 15 minutes. Buy when a 5-minute bar closes above the range high
(first such bar of the day). Stop at the midpoint of the range. Target at twice the risk. Out before the close. Long
only, no margin. Account settings scaled from the pack's $5,000 example to Rs 1,00,000: at most 75% of the account in one
position, at most 1% lost per trade and 3% per day, 3 trades a day.

## Written down before the run

- Universe: each day, the 300 stocks with the highest traded value over the previous 20 sessions, price at least Rs 50.
- Fills: entry at the open of the bar after the signal; stop filled at the stop or at the open beyond it; a bar that
  touches both stop and target counts as the stop.
- Decide on 2022-2024. Read 2025 to November 2026 once, at the end, and change nothing afterwards.
- A pass mark for each of the 12 checks (the main ones: after-cost result per trade above zero with t >= 2; account
  growth at least 3 points a year above the index; the real entries beat every one of 20 random-entry runs).

## Results

"R" is the amount risked on a trade (entry minus stop).

| | 2022-2024 (decides) | 2025-Nov 2026 (unseen) |
|---|---|---|
| Stock-days examined | 218,820 | 139,782 |
| Breakout signals | 110,859 | 71,326 |
| Counted the pack's way (entry at the signal close, no costs) | -0.027R a trade | -0.008R |
| Entry at the next bar's open, before costs | -0.024R | -0.005R |
| After costs | -0.214R (t -17.7) | -0.194R (t -11.9) |
| Rs 1,00,000 account, after costs | -1,76,699 | -84,079 |
| Rs 1,00,000 account, before costs | -53,314 | -6,847 |
| Profitable trades / profit factor | 30.8% / 0.57 | 34.1% / 0.67 |
| Index (Nifty 500) buy and hold on Rs 1,00,000 | +47,162 | +8,487 |

| # | Check | Finding (2022-2024 unless noted) | Result |
|---|---|---|---|
| 1 | No look-ahead | A second, independent bar-by-bar implementation matched on 300 random stock-days | Pass |
| 2 | Realistic fills and costs | -0.214R a trade | Fail |
| 3 | Beats the benchmark | The account lost its capital; the index made 13.8% a year | Fail |
| 4 | Random-entry control | Random entries with the same stop, target and exit time made +0.015R (20 runs, +0.010 to +0.022R). The breakout made -0.024R: worse than random, t -3.4 | Fail |
| 5 | Point-in-time universe | Built from data up to the day before; delisted stocks were not available | Pass, with that limit |
| 6 | Hold-out | -0.194R a trade on the unseen period | Fail |
| 7 | Nearby settings | 10- and 30-minute ranges, 1R / 1.5R / 3R targets, stop at the range low: all negative (-0.129R to -0.235R) | Fail |
| 8 | Liquid names | 100 most-traded stocks -0.216R; the next 200 -0.214R | Fail |
| 9 | Not a few lucky trades | Nothing to carry: the account is negative | Fail |
| 10 | Drawdown | Deeper than the account | Fail |
| 11 | After costs and tax | Charges and slippage were larger than the account itself | Fail |
| 12 | Alpha, not beta | -0.446R on days the index fell, -0.087R on days it rose; worse than a long-only random entry (t -5.2) | Fail |

The pack's scanner also tags five daily setups. The same breakout taken only on stocks tagged the day before (2022-2024):

| Tag | Signals | Before costs | After costs | Best of 20 random runs |
|---|---|---|---|---|
| 20-day closing high | 15,425 | -0.045R | -0.225R | +0.038R |
| Bull flag | 6,665 | -0.051R | -0.219R | +0.040R |
| Reclaimed the 20-day average | 5,904 | -0.015R | -0.205R | +0.043R |
| Oversold (RSI under 30) | 3,366 | +0.095R | -0.071R | +0.065R |
| Oversold bounce | 1,793 | +0.081R | -0.097R | +0.062R |

Only the two oversold tags beat random entries before costs, and neither survives costs.

## What it shows

1. **Before costs the entry is a coin flip, or slightly worse.** That matches what the pack says about itself. The value
   of the test is the sample: 110,859 signals instead of 33.
2. **A tight stop makes costs the whole story.** The stop sat about 0.83% from the entry. Any cost near 0.1% of the trade
   value is then more than a tenth of the risk, on every trade, win or lose.
3. **Risk limits are not an edge.** The pack's limits worked: no day lost more than about 3% of the starting account. The
   account still drained steadily, because the trades had no positive expectation to protect.
4. **The checks caught my own bug.** Check 1 found a rounding error in my stop price on about 10% of stock-days before
   any result was used.

## What would change the verdict

A test on US data with US costs, using the same pre-registered checks. If the before-cost result there is also near zero,
lower costs make the loss smaller but do not turn it into a profit.
