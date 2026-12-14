# PS4 report

Advanced track. 174 trades on 29 tickers, entered from 2026-04-13 to 2026-09-11 and held to expiration, 28 to 32 days later. Each trade uses one contract per leg, filled at the mid price, and counts equally in every average.

Settings (config/defaults.toml): short legs near 0.25 delta, wings near 0.10 delta, expirations near 30 days (within 5), risk-free rate 3.76% per year, margin rate 20% with a 10% floor, 10,000 simulated prices per trade and model, seed 5660, market benchmark SPY.

## 1. Summary: return on capital per trade

Return on capital is a trade's profit at expiration divided by the capital a broker would require you to set aside for it.

### Return on capital and benchmarks

| Structure | Trades | Won | Avg return on capital per trade (about 1 month) | Median |
| :-- | --: | --: | --: | --: |
| Short straddle | 174 | 65.5% | -2.3% | +7.8% |
| Short strangle | 174 | 73.0% | -6.4% | +11.8% |
| Protected strangle | 174 | 70.7% | +3.8% | +9.9% |
| Iron condor | 174 | 69.0% | +2.1% | +24.0% |
| Short put | 174 | 90.8% | +8.4% | +8.0% |
| Short call | 174 | 77.6% | -15.6% | +6.4% |
| Put credit spread | 174 | 88.5% | +10.3% | +17.5% |
| Call credit spread | 174 | 74.7% | -7.4% | +13.2% |
| **Benchmarks (not option trades)** |  |  |  |  |
| Cash at the risk-free rate (same days) | 174 | — | +0.3% | +0.3% |
| SPY, bought and held (same days) | 174 | — | +1.9% | +1.7% |
| The stock itself, bought and held (same days) | 174 | — | +4.6% | +1.8% |

Every row shows returns over one trade of about 30 days, not per year. The benchmark rows are what the same money would have earned over the same days: in cash at the risk-free rate, in SPY, or in the stock itself (SPY and the stock bought at the close on the entry date and sold at the close on the expiration date).

### Wins, losses, and capital

| Structure | Capital (% of share price) | Avg win | Avg loss | Worst trade | Lost more than capital | Change in value per 1% stock rise |
| :-- | --: | --: | --: | --: | --: | --: |
| Short straddle | 24.3% | +17.6% | -40.2% | -459.2% | 5 | -0.2% |
| Short strangle | 15.9% | +18.8% | -74.5% | -939.1% | 8 | +0.0% |
| Protected strangle | 16.4% | +14.7% | -22.4% | -78.9% | 0 | +0.6% |
| Iron condor | 6.4% | +30.4% | -60.7% | -100.0% | 0 | +0.1% |
| Short put | 15.7% | +11.3% | -19.9% | -54.8% | 0 | +1.6% |
| Short call | 14.6% | +9.5% | -102.8% | -1021.6% | 9 | -1.7% |
| Put credit spread | 5.6% | +18.9% | -55.4% | -100.0% | 0 | +3.0% |
| Call credit spread | 6.8% | +14.9% | -73.5% | -100.0% | 0 | -3.1% |

### Fill prices and dollars

| Structure | Avg return on capital per trade (about 1 month) | Avg return at bid/ask fills | Avg profit (USD/share) | Avg profit at bid/ask fills (USD/share) |
| :-- | --: | --: | --: | --: |
| Short straddle | -2.3% | -4.5% | +2.41 | +1.04 |
| Short strangle | -6.4% | -9.6% | +1.18 | +0.23 |
| Protected strangle | +3.8% | +0.5% | +3.29 | +1.91 |
| Iron condor | +2.1% | -7.4% | +1.60 | -0.16 |
| Short put | +8.4% | +7.3% | +4.28 | +3.80 |
| Short call | -15.6% | -17.5% | -3.10 | -3.57 |
| Put credit spread | +10.3% | +4.1% | +2.59 | +1.72 |
| Call credit spread | -7.4% | -12.3% | -0.99 | -1.89 |

How to read these tables:

- A trade lasts about a month, so every return here is for one trade, not for a year.
- Won: the share of trades with a profit above zero at expiration.
- Lost more than capital: the number of trades whose loss was larger than the capital set aside, a return on capital below -100%. Only a structure with a naked short option can do this; a credit spread or an iron condor can lose at most its capital.
- Change in value per 1% stock rise: how much a small rise in the stock changes the trade's value, as a share of its capital, from the option deltas at entry. It measures exposure to the direction of the stock. For structures with short options on both sides it is near zero, because the two sides offset; their risk is a large move in either direction, which the worst trades show.
- Bid/ask fills: the same trades, with short legs sold at the bid and long legs bought at the ask, and the capital recomputed at those prices. The quotes come from an indicative data feed, so read this as what a spread of that size would cost, not as prices a trader paid.
- Avg profit (USD/share) is a secondary unit: expensive stocks dominate averages in dollars.

### Probability of profit: four models and what happened

| Structure | Won | Model POP: market (r, IV) | Model POP: historical drift, IV | Model POP: r, historical vol | Model POP: historical drift and vol |
| :-- | --: | --: | --: | --: | --: |
| Short straddle | 65.5% | 57.5% | 54.2% | 60.5% | 56.6% |
| Short strangle | 73.0% | 67.2% | 64.7% | 70.1% | 67.2% |
| Protected strangle | 70.7% | 64.9% | 62.6% | 67.8% | 65.1% |
| Iron condor | 69.0% | 61.7% | 59.4% | 64.7% | 62.0% |
| Short put | 90.8% | 78.3% | 85.9% | 80.0% | 87.4% |
| Short call | 77.6% | 81.0% | 71.0% | 82.3% | 72.1% |
| Put credit spread | 88.5% | 76.5% | 84.5% | 78.2% | 86.0% |
| Call credit spread | 74.7% | 79.8% | 69.5% | 81.1% | 70.6% |

Each model simulates the share price at expiration as geometric Brownian motion and counts the share of simulated prices with a profit above zero. r is the risk-free rate and IV the at-the-money implied volatility at entry. The historical drift and vol come from the year of daily closes before entry. Won is what happened.

## 2. The worst trades

Each structure's 2 lowest returns on capital, worst first. Compare the structures that buy protection with those that do not.

| Structure | Ticker | Entry | Expiration | Share-price move | ATM implied vol | Return on capital |
| :-- | :-- | :-- | :-- | --: | --: | --: |
| Short straddle | MRNA | 2026-08-07 | 2026-09-04 | +146.1% | 73.4% | -459.2% |
| Short straddle | AMD | 2026-04-13 | 2026-05-15 | +71.8% | 56.2% | -211.0% |
| Short strangle | MRNA | 2026-08-07 | 2026-09-04 | +146.1% | 73.4% | -939.1% |
| Short strangle | AMD | 2026-04-13 | 2026-05-15 | +71.8% | 56.2% | -432.2% |
| Protected strangle | MRNA | 2026-08-07 | 2026-09-04 | +146.1% | 73.4% | -78.9% |
| Protected strangle | MU | 2026-04-13 | 2026-05-15 | +69.6% | 70.2% | -75.0% |
| Iron condor | MRNA | 2026-08-07 | 2026-09-04 | +146.1% | 73.4% | -100.0% |
| Iron condor | AAPL | 2026-04-13 | 2026-05-15 | +15.8% | 29.0% | -100.0% |
| Short put | BAC | 2026-09-04 | 2026-10-02 | -14.2% | 20.7% | -54.8% |
| Short put | WFC | 2026-04-13 | 2026-05-15 | -15.2% | 32.6% | -44.2% |
| Short call | MRNA | 2026-08-07 | 2026-09-04 | +146.1% | 73.4% | -1021.6% |
| Short call | AMD | 2026-04-13 | 2026-05-15 | +71.8% | 56.2% | -452.8% |
| Put credit spread | WFC | 2026-04-13 | 2026-05-15 | -15.2% | 32.6% | -100.0% |
| Put credit spread | GS | 2026-09-04 | 2026-10-02 | -13.0% | 30.8% | -100.0% |
| Call credit spread | QCOM | 2026-04-15 | 2026-05-15 | +51.5% | 43.4% | -100.0% |
| Call credit spread | AMGN | 2026-07-10 | 2026-08-07 | +13.1% | 31.5% | -100.0% |

Share-price move: the change from the entry price to the close on the expiration date. ATM implied vol: the at-the-money implied volatility at entry, quoted per year as usual.

## 3. Dropping the worst trades

Average return on capital per trade after removing each structure's worst trades.

| Structure | All trades | Without the worst 1 | Without the worst 2 | Without the worst 3 | Without the worst 4 | Without the worst 5 |
| :-- | --: | --: | --: | --: | --: | --: |
| Short straddle | -2.3% | +0.3% | +1.5% | +2.6% | +3.6% | +4.6% |
| Short strangle | -6.4% | -1.0% | +1.5% | +3.5% | +5.3% | +6.7% |
| Protected strangle | +3.8% | +4.3% | +4.7% | +5.2% | +5.6% | +6.0% |
| Iron condor | +2.1% | +2.7% | +3.3% | +3.9% | +4.5% | +5.2% |
| Short put | +8.4% | +8.8% | +9.1% | +9.4% | +9.7% | +9.9% |
| Short call | -15.6% | -9.8% | -7.3% | -5.1% | -3.2% | -1.3% |
| Put credit spread | +10.3% | +11.0% | +11.6% | +12.3% | +12.9% | +13.6% |
| Call credit spread | -7.4% | -6.9% | -6.4% | -5.8% | -5.3% | -4.7% |

## 4. Results by ticker group

Average return on capital per trade within each group. Stock's own return is the average share-price change over the same trade windows.

| Group | Trades | Stock's own return | Short straddle | Short strangle | Protected strangle | Iron condor | Short put | Short call | Put credit spread | Call credit spread |
| :-- | --: | --: | --: | --: | --: | --: | --: | --: | --: | --: |
| Technology | 54 | +8.2% | -6.5% | -12.1% | +5.1% | +2.5% | +14.5% | -28.7% | +15.9% | -10.6% |
| Healthcare | 48 | +6.3% | -5.9% | -15.7% | +2.5% | -0.8% | +9.2% | -25.9% | +13.7% | -13.4% |
| Financials | 24 | +0.4% | -2.7% | -2.7% | -2.5% | -13.1% | -2.1% | -0.8% | -7.3% | -3.7% |
| Energy | 18 | +1.0% | +8.0% | +10.5% | +8.1% | +11.9% | +7.0% | +4.4% | +10.4% | +0.9% |
| Retail and transport | 18 | +0.3% | +5.5% | +8.8% | +6.5% | +9.9% | +5.7% | +3.5% | +6.1% | +1.7% |
| Exchange-traded funds | 12 | +2.7% | +4.5% | +0.5% | +4.9% | +16.0% | +5.0% | -4.5% | +13.4% | -3.0% |

## 5. Put side and call side

Each structure split into a put side and a call side, on the same trades. Profits in USD/share add up: the put side plus the call side equals the whole structure, trade by trade. Returns on capital do not add, because each part has its own capital.

| Structure | Part | Trades | Avg profit (USD/share) | Won | Model POP: market (r, IV) |
| :-- | :-- | --: | --: | --: | --: |
| Short strangle | Whole structure | 174 | +1.18 | 73.0% | 67.2% |
| Short strangle | Put side: short put | 174 | +4.28 | 90.8% | 78.3% |
| Short strangle | Call side: short call | 174 | -3.10 | 77.6% | 81.0% |
| Protected strangle | Whole structure | 174 | +3.29 | 70.7% | 64.9% |
| Protected strangle | Put side: short put | 174 | +4.28 | 90.8% | 78.3% |
| Protected strangle | Call side: call credit spread | 174 | -0.99 | 74.7% | 79.8% |
| Iron condor | Whole structure | 174 | +1.60 | 69.0% | 61.7% |
| Iron condor | Put side: put credit spread | 174 | +2.59 | 88.5% | 76.5% |
| Iron condor | Call side: call credit spread | 174 | -0.99 | 74.7% | 79.8% |

