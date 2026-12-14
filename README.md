# PS4: Does Selling Options Pay?

*CHEME 5660 · Cornell University · Fall 2026 · Advanced track · Julia*

A backtest of premium-selling strategies on 174 real one-month option trades (April–September 2026). Four structures are compared: short straddle, short strangle, protected strangle and iron condor. For each one, the probability of profit implied by market prices is checked against the realized win rate, returns on capital are measured, and the results are benchmarked against cash, SPY and simply holding the stock.

## What I implemented (`src/Advanced.jl`)

| Function | What it does |
|:--|:--|
| `build_short_straddle`, `build_short_strangle` | Naked short-volatility structures |
| `build_protected_strangle`, `build_iron_condor` | The same trades with call and put wings that cap the loss |
| `build_short_put`, `build_short_call` | Single legs, used to split results by side |
| `build_put_credit_spread`, `build_call_credit_spread` | Defined-risk credit spreads |
| `trade_profit` | Payoff and return on capital of a structure at expiration |
| `probability_of_profit` | Market-implied probability of profit (POP) |

## Key results

| Structure | Market POP | Realized win rate | Mean return on capital |
|:--|--:|--:|--:|
| Short straddle | 57.5% | 65.5% | −2.3% |
| Short strangle | 67.2% | 73.0% | −6.4% |
| Protected strangle | 64.9% | 70.7% | **+3.8%** |
| Iron condor | 61.7% | 69.0% | +2.1% |
| *Benchmarks over the same days* | | | *cash +0.3%, SPY +1.9%, stock +4.6%* |

- **Sellers win more often than the market predicts.** Every structure beat its POP. Swapping in historical volatility explains most of the gap: implied volatility was priced above realized volatility.
- **The win rate is misleading.** The short strangle won 73% of the time but averaged −6.4%, because losses were about four times larger than wins. A single trade (MRNA, −939% of capital) moved the average by 5.4 points.
- **Selling premium only paid once losses were capped**, and even then it did not beat holding the stocks in a rising market. The put side earned the money in every split.

Full analysis in [`responses/Advanced.md`](responses/Advanced.md).

## Repository layout

```
src/Advanced.jl          my implementation
responses/Advanced.md    full written analysis (3 questions)
results/                 outcomes, summary, sides, worst trades, benchmarks, Report.md
data/                    option trades, parameters and benchmark series
explore.jl, config/      exploration script and settings
docs/                    the assignment's mathematical companion (PDF)
ASSIGNMENT.md            original assignment statement
```

## Run it

Requires Julia 1.12.

```bash
julia --project=. --startup-file=no -e 'using Pkg; Pkg.instantiate()'
julia --project=. --startup-file=no check_submission.jl
```

All 40 public tests pass.

## Credits

Assignment, data, support code, tests, mathematical companion and the `VLQuantitativeFinancePackage` are by Prof. Jeffrey Varner (Varner Lab, Cornell). My contribution is the implementation in `src/Advanced.jl` and the analysis in `responses/Advanced.md`.
