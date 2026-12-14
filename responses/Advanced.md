# PS4 Advanced responses

**Central question:** Does selling option premium pay, and what does
protection cost?

Answer between each question's `<!-- answer-N:start -->` and
`<!-- answer-N:end -->` markers, replacing the TODO. Label each part with its
letter, keep it to a few sentences, and cite numbers from `results/Report.md`.

## 1. What does each structure promise?

**a. Predict** (before writing code; accuracy is not graded). Which Standard
structure will have the highest win rate, which the highest average return on
capital, and which side of the short strangle the higher average profit? Why?

**b. What does each wing change?** Adding the call wing turns the short
strangle into the protected strangle; adding the put wing to that gives the
iron condor. By how many percentage points does each wing change the average
`Model POP: market (r, IV)` and `Capital (% of share price)`, and why?

<!-- answer-1:start -->
**a.** Prediction, written before completing any function. I expect the
**short strangle** to have the highest win rate: its strikes sit farther from
the share price than the straddle's, so its breakevens are wider, and unlike
the protected strangle and iron condor it pays nothing for wings, so its
credit and its breakevens are not pulled in. I expect the **short straddle**
to have the highest average return on capital: it collects the largest
credit, from at-the-money options with the most time value, against a margin
of roughly 20% of the share price, and sellers usually earn something because
implied volatility tends to exceed realized volatility. On the short strangle,
I expect the **put side** to have the higher average profit: out-of-the-money
puts are usually priced at a higher implied volatility than calls (the skew),
and if stocks drifted up over April to September, the short puts mostly
expired worthless while some short calls were run over.

**b.** The call wing (short strangle to protected strangle) lowers the
average market POP from 67.2% to 64.9%, by 2.3 percentage points, and raises
the average capital from 15.9% to 16.4% of the share price, by 0.5 points.
The put wing (protected strangle to iron condor) lowers the POP again, from
64.9% to 61.7%, by 3.2 points, and cuts the capital from 16.4% to 6.4%, by
10.0 points. POP falls because each wing is paid for out of the credit (the
average credit drops from about 3.1% to 2.6% to 2.0% of the share price), so
the breakevens move closer to the share price; a wing only pays beyond its
own strike, where the structure is already losing, so it shrinks losses but
never turns one into a win. The call wing barely moves the capital because
the rule takes the larger of the naked put's capital, which is unchanged, and
the call spread's maximum loss; that maximum loss is above the old capital on
only 22 of the 174 trades, the volatile names whose wing strike sits far
above the short call. The put wing caps the loss on both sides, so capital
becomes the wider spread's width minus the credit instead of a 20% margin
cushion, and it collapses.
<!-- answer-1:end -->

## 2. What happened?

**a. Promise versus outcome.** Did each Standard structure's win rate
(`Won`) beat or fall short of the market model's POP? Of the two models that
change only the drift or only the volatility, which came closer to the win
rates, and what does that suggest about the gap?

**b. Winning often versus making money.** For the Standard structure with
the highest win rate, compare its average win and average loss, and use
**Dropping the worst trades** to show how much its average return on
capital changes without its worst trades. Why does a high win rate not
guarantee a high average return on capital?

<!-- answer-2:start -->
**a.** Every Standard structure won more often than the market model
promised: short straddle 65.5% against a POP of 57.5% (+8.0 points), short
strangle 73.0% against 67.2% (+5.8), protected strangle 70.7% against 64.9%
(+5.8), and iron condor 69.0% against 61.7% (+7.3). Swapping in only the
historical drift moved the POPs the wrong way (54.2%, 64.7%, 62.6%, 59.4%),
while swapping in only the historical volatility moved them toward the win
rates (60.5%, 70.1%, 67.8%, 64.7%). So the gap is mostly about volatility:
the implied volatility in the option prices was higher than the volatility
the stocks had shown and mostly delivered, so the market priced bigger moves
than usually happened, which is the premium a seller is paid to carry.

**b.** The short strangle had the highest win rate, 73.0%, but its average
win was +18.8% of capital while its average loss was -74.5%, about four times
larger; its worst trade, MRNA from August 7 to September 4 (+146.1%), returned
-939.1%, and 8 trades lost more than their capital. Those few trades decide
the average: it is -6.4% with every trade, -1.0% without the worst one,
+1.5% without the worst two, and +6.7% without the worst five, so one trade
out of 174 moves it by 5.4 points. The win rate counts trades and ignores
their size. Roughly 73% of trades times +18.8% minus 27% times -74.5% gives
the -6.4% average: frequent wins capped at the credit lose to rare losses
that a naked short option leaves unbounded.
<!-- answer-2:end -->

## 3. What can we conclude, and which side made the money?

**a. Answer the central question.** Compare each Standard structure's
average return on capital with the benchmark rows: did selling premium beat
them? How did each wing change the average return and the `Worst trade`? Did
your win-rate and return predictions hold?

**b. Which side?** In **Put side and call side**, which side had the higher
average profit (USD/share) in each split structure? What does that say about
the direction the stocks moved, and did your short-strangle prediction
hold?

**c. Why per trade?** Citing the report, give two reasons why multiplying an
average return per trade by twelve would mislead.

<!-- answer-3:start -->
**a.** Over the same days, cash earned +0.3% per trade, SPY +1.9%, and the
stock itself +4.6% on average (median +1.8%). The two naked structures lost
on average, the short straddle -2.3% and the short strangle -6.4%, below even
cash. The protected strangle (+3.8%) and the iron condor (+2.1%) beat cash
and SPY but not the stock's average, and their median trades (+9.9%, +24.0%)
come with returns on a small, leveraged capital, so the comparison is not
risk for risk. Selling premium therefore paid only once the losses were
capped, and even then it did not beat simply holding the stocks in this
rising period. The call wing raised the average return from -6.4% to +3.8%
and lifted the worst trade from -939.1% to -78.9%; the put wing then lowered
the average to +2.1%, and its worst trade fell to -100.0%: on the MRNA
rally the condor lost its full capital, 8.58 USD/share against the protected
strangle's 7.81, because the put wing's cost adds to the loss when the stock
rises, and the condor can always lose all of its (much smaller) capital.
With bid/ask fills the condor falls to -7.4%, so it is also the most
sensitive to trading costs. My win-rate prediction held (the short strangle
won most, 73.0%), but my return prediction did not: the short straddle
averaged -2.3%, and the protected strangle had the highest average, +3.8%.

**b.** The put side made the money in every split. In the short strangle the
short put averaged +4.28 USD/share and the short call -3.10; in the protected
strangle the short put made +4.28 and the call credit spread -0.99; in the
iron condor the put credit spread made +2.59 and the call credit spread
-0.99. The stocks went up: the average share-price move over a trade was
+4.6%, and the largest moves were rallies (MRNA +146.1%, AMD +71.8%, MU
+69.6%, QCOM +51.5%) while the worst drops were around -15%. That is why the
short put won 90.8% of trades against a POP of 78.3%, while the short call
won only 77.6% against 81.0%, and why adding the historical (upward) drift
raised the short put's POP to 85.9% and cut the short call's to 71.0%, the
same direction as what happened. It also explains the wings: the call wing
paid for itself by capping the rallies, while the put wing cost the put side
about 1.69 USD/share (4.28 down to 2.59) in a period when puts rarely paid.
My short-strangle prediction held, but the report suggests the reason was
mostly direction, not the price skew I cited.

**c.** First, the average is not a steady monthly return: it is driven by a
handful of trades. The short strangle's mean is -6.4% but its median is
+11.8%, and dropping one trade moves the mean by 5.4 points, so multiplying
by twelve would scale up the luck of one or two trades, and twelve months
would not repeat the same draw. Losses also compound, and a naked trade can
lose more than its capital (8 short-strangle trades did, down to -939.1%),
after which there is no capital left to earn the next eleven months, so a
simple times-twelve ignores ruin. Second, the sample is one rising period of
174 trades entered from April to September 2026, about six entry months, in
which the stock averaged +4.6% per trade and SPY +1.9%; scaling that to a year
assumes the same market for a whole year and would also turn the benchmarks
into unrealistic annual figures.
<!-- answer-3:end -->
