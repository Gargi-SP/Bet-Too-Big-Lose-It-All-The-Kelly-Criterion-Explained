# Bet Too Big, Lose It All: The Kelly Criterion Explained

A simulation-and-theory walkthrough of one of the most common quant-interview
questions — and one that exposes a real misconception about expected value.

## The question

You can make a repeated bet with a known edge — say, a 60% win probability at
even-money payout. **What fraction of your bankroll should you bet each round
to maximize long-run growth?**

The naive answer is "as much as possible, since I have positive expected value."
**That answer is wrong**, and this project proves why, both analytically and via
20,000-path Monte Carlo simulation.

## The result

![Kelly curve](kelly_curve.png)

Expected growth peaks at the Kelly fraction `f* = (bp - q)/b` and turns sharply
negative well before you reach 100% of your bankroll — even though every single
bet along that curve still has positive expected value per round.

```
Win probability p = 60%, payout b = 1.0:1  ->  Kelly optimal fraction f* = 20.0%

Strategy                   Bet %   Median wealth   Mean wealth   P(ruined)
No bet (0%)                 0.0%           1.000         1.000        0.0%
Half Kelly                 10.0%          20.255        51.984        0.0%
Full Kelly (optimal)       20.0%          56.098      2037.642        0.1%
1.5x Kelly (overbet)       30.0%          19.101     33794.582        3.7%
2x Kelly (overbet)         40.0%           0.613    124142.656       25.2%
3x Kelly (way overbet)     60.0%           0.000      1593.543       89.1%
```

## The point of this table

Look at **2x Kelly**: mean wealth is *higher* than at the true optimum
(124,142 vs. 2,037) — a few lucky paths get astronomically rich and drag the
average up — but the **median** collapses to 0.61 (most paths actually lose
money) and a quarter of all paths go broke.

This is the whole interview question: **expected value is the wrong statistic
for judging a strategy you only get to live through once, sequentially.** The
right statistic is the geometric growth rate — what a single path actually
experiences over time — not the arithmetic mean across hypothetical parallel
universes.

## Why this matters for trading, not just casino bets

The continuous-return version of Kelly, `f* = μ/σ²` (expected return over
variance), is literally how position sizing relative to a strategy's edge and
volatility is reasoned about in practice. This isn't just a math puzzle about
coin flips — it's the formal justification for "don't bet your whole book on
one signal even if it's positive-EV."

Natural follow-up questions (the kind an interviewer asks next):

- *What if you don't know `p` exactly?* → Half Kelly gets ~75% of the growth
  rate of Full Kelly with a fraction of the ruin risk — a standard
  robustness margin against parameter uncertainty.
- *How does this change with continuous returns instead of discrete win/loss?*
  → `f* = μ/σ²`, the continuous-time analogue derived the same way.

## What's in this repo

| File | Description |
|---|---|
| `kelly.py` | Standalone script — run it, get the table + chart printed/saved |
| `kelly_criterion.ipynb` | Same analysis as a notebook, pre-executed, plus a bonus wealth-distribution histogram comparing Full Kelly vs. 2x Kelly side by side |
| `kelly_curve.png` | The growth-rate-vs-bet-size chart shown above |

## Running it

```bash
pip install numpy matplotlib
python kelly.py
```

No other dependencies, no data files, no network access required.

## License

MIT
