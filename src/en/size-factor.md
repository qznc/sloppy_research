title: Did the Size Factor Ever Exist?
date: 2026-12-16
tldr: No size ladder: the premium lives in the extreme deciles, in January and mostly before 1976, and after 1975 it is indistinguishable from zero. The t-statistic is 2.1, and 1.9 with autocorrelation.

On Rational Reminder episode 439 (10 December 2026), Bobby Barnes, head of quantitative index solutions at Fidelity Investments, attacked the size factor directly: "The provocative thing that I'll share with you right now is that the data was analyzed incorrectly."

His argument has two parts.
First, the monotone pattern in the Fama–French size portfolios — the smaller the bucket, the higher the compound return — is produced by an outlier near the start of the sample, "call it like 1970 or so".
Second, if you stop compounding and look at the median return per year instead, the middle of the size distribution wins.
Barnes says he still believes in a size effect, but calls it a "mid-cap effect".

Barnes published no method, so his exact calculation cannot be checked.
The underlying question can be tested, because the portfolios are public: whether small caps earn more, and whether the effect is monotone in size, is directly answerable.
Every figure below is my own computation from the Fama–French library (CRSP database of October 2026): the ten portfolios formed each June on market equity, weighted by market value, 1926 to 2026.

## The headline number survives, barely

The smallest decile compounds at 12.1% a year over the full century, the largest at 10.0%.
That difference of 2.1 points is the number every account of the size premium quotes, and it is not the number that carries the statistics.
The monthly difference between the same two portfolios averages 5.2% a year, and that is what has a t-statistic of 2.1.
The gap between the two figures is volatility drag: the annual spread between the deciles has a standard deviation of 26 points.
Pairing the compounded gap with that t-statistic, which the literature does routinely, joins two different measurements: the 5.2% spread is what the test is about, the 2.1-point gap is what an investor would have received.
The arithmetic spread is the entire case for the factor: five points, and the plain t-statistic of 2.1 drops to 1.9 once twelve lags of Newey–West adjustment are applied.

The pattern is not monotone.
Ranking the same deciles by the median annual return moves the winner off the top rung:

| Decile (small → large) | CAGR 1926–2026 | Median calendar-year return 1927–2025 | CAGR 1985–2026 |
|---|---|---|---|
| 1 (smallest) | 12.1% | 17.1% | 9.8% |
| 2 | 11.4% | 16.6% | 10.7% |
| 3 | 11.8% | 17.6% | 11.8% |
| 4 | 12.0% | 15.8% | 11.0% |
| 5 | 11.5% | 16.5% | 11.5% |
| 6 | 11.9% | 14.7% | 11.6% |
| 7 | 11.4% | 16.4% | 12.9% |
| 8 | 11.2% | 16.0% | 12.3% |
| 9 | 10.7% | 15.0% | 12.5% |
| 10 (largest) | 10.0% | 14.4% | 12.0% |

So Barnes's diagnostic reproduces: by the median, the smallest decile is not the best, and the third decile is.
But note what the columns do to each other.
Compounding ranks decile 1 first and decile 3 fourth; the median ranks decile 3 first and decile 1 second.
Start in 1985 and the ladder inverts: decile 7 leads at 12.9% and the smallest decile trails at 9.8%.
In compounding, deciles 3 to 8 sit within 0.8 points of each other; in the median they differ by up to three, which is roughly the standard error of a median over a hundred years.
The median column is also less robust than it looks.
Count the two stub half-years at the sample ends as annual observations, as league tables usually do, and decile 1's median drops from 17.1% to 16.0% and its rank from second to joint fourth, though the underlying monthly data are unchanged.
The honest reading is not "mid-caps win" either.
It is that the effect, if it exists, is a gap between the extremes rather than a gradient, and that the ranking of the middle is too unstable to be a fact about anything.
One more thing the column is not: a statement about the typical company.
A value-weighted bucket of thousands of microcaps is not one firm, and the median year of the portfolio is not the median year of the firms that make it up.

## Most of it happened before 1976

Banz (1981) used data from 1936 to 1975, so everything after 1975 is out of sample.
The premium does not survive that cut:

| Period | Smallest minus largest decile | t-statistic |
|---|---|---|
| 1926–1975 | +9.0% a year | 2.0 |
| 1976–1979 | +26.2% a year | 3.6 |
| 1980–2009 | +1.1% a year | 0.4 |
| 2010–2026 | −3.6% a year | −1.0 |
| 1976–2026 | +1.5% a year | 0.7 |

The four years 1976 to 1979 carry the post-Banz period on their own.
Without them, the 47 years after Banz's sample ended lose about 0.6% a year: the +1.1% of 1980–2009 is more than undone by the −3.6% of 2010–2026.

Cumulated by decade, the spread is positive in five decades and negative in five:

| Decade | Spread | Decade | Spread |
|---|---|---|---|
| 1930s | +202% | 1980s | −45% |
| 1940s | +387% | 1990s | −43% |
| 1950s | −9% | 2000s | +195% |
| 1960s | +168% | 2010s | −35% |
| 1970s | +56% | 2020s (to 2026) | −29% |

The negative decades come in blocks: 1980–1999 and 2010–2026, with the 1950s standing alone.
A sign that flips does not by itself reject a priced premium; an episodic premium would look like this, and the defence below makes exactly that argument.
What the table does rule out is a payment that arrives within a decade on any schedule an investor could hold through.

The timing is suggestive in a weaker sense than it first appears.
The positive decades follow crashes: 1932–33, 1943–45, 1967–68, 1976–79, 2003.
That is what a high-beta, distressed, illiquid segment recovering would look like — and it is also what the risk story predicts, so the pattern discriminates less than the narrative suggests.

## It is a January effect

The spread between the smallest and largest deciles averages 6.1% per month in January and −0.1% per month in the other eleven months, over 1926–2026.
Restricted to 1976–2026, January still pays 3.2% per month.
Keim (1983) documented this seasonality within two years of Banz's paper and attributed it to tax-loss selling and turn-of-year buying pressure in the least liquid stocks.
That attribution has become the standard one, but it is an explanation of the measurement rather than a second measurement: the data here show the concentration in January, not its cause.
A premium paid in one month of twelve is also a hard thing to earn, since it requires being invested in that month and not the other eleven.
The January result is not an outlier artefact either: the median January is 4.7%, and 22 of the Januaries are negative.

## The outlier claim, tested

Barnes says one outlier near 1970 created the pattern.
Leave-one-year-out gives his claim more support than I expected.
The smallest decile leads the third by 0.24 points a year over 1926–2026; drop 1932, 1936, 1942, 1943 or 2003 and it trails, and dropping 1967 leaves a margin of 0.005.
Six of 101 years decide it, and the spreads in those years run from 42 points in 1942 to 106 in 1943.
Two years are not automatically enough either: drop 1933 and 1968 together and decile 1 still wins, 10.77% against 10.75%.
So "one outlier" understates how thin the margin is, while "clustered after crashes" overstates the concentration, since 1936, 1942 and 2003 are broad recovery years rather than spectacular ones.
Neither correction rescues the ladder, and both reinforce the point that a 0.24-point margin is not a finding.

## Better data killed the strongest version

The first correction came from the data, not from statistics.
CRSP was missing the final return of stocks that disappeared.
Shumway (1997) showed the missing returns were large and negative; for Nasdaq, Shumway and Warther (1999) estimated a corrected return of −55% for performance-related delistings.
Revisit the Nasdaq size effect with that correction and it disappears entirely.

Then the period.
Horowitz, Loughran and Savin (2000) reported small firms beating large ones by an annualised 13% in 1963–1981 and losing 2% a year after 1982; drop firms below $5 million market value and no significant size effect remains in the whole sample.

Then replication standards.
Hou, Xue and Zhang (2020) re-tested 452 published anomalies with NYSE breakpoints and value-weighted returns; 65% fail a t-statistic of 1.96, and 82% fail the multiple-testing hurdle of 2.78.
Size is in that group.

Alquist, Israel and Moskowitz (2018) put the conclusion bluntly: over 90 years of US data "there is no evidence of a pure size effect; moreover, it may not have existed in the first place, if not for data errors and insufficient adjustments for risk and liquidity."

Even inside the Fama–French family the size factor has shrunk.
The SMB factor in their five-factor model earned 2.2% a year over 1963–2026, with a t-statistic of 1.66.
Since 1985 it earned 0.2%, with a t-statistic of 0.12.

## How the defence would reply

The case above is the prosecution's.
Fama and French would not accept Barnes's "data was analyzed incorrectly" either, and they have five replies that deserve to be stated in their strongest form rather than knocked down in a sentence.

**1. Nobody claimed smaller is always better.**
SMB is the bottom half minus the top half, not a decile ladder.
The evidence that the ladder is broken is evidence against a story Fama and French never told.
Fair.
It is also the story most factor marketing tells.
Dropping the ladder does not rescue SMB: across the bottom and top halves, the factor paid 2.2% a year from 1963 to 2026 (t = 1.66) and 0.2% from 1985 (t = 0.12).

**2. The small-stock problem is junk, and they diagnosed it themselves.**
The published abstract of the 2015 five-factor paper reads: "The five-factor model's main problem is its failure to capture the low average returns on small stocks whose returns behave like those of firms that invest a lot despite low profitability."
On this reading, small caps are not noise; a subset of them is unprofitable and overinvesting, and once you control for that the size premium reappears.
Asness, Frazzini, Israel and Moskowitz (2018) carry that argument furthest and win it: a significant premium, stable through time, in 30 industries and 24 markets.
This is the strongest pro-size evidence in the literature, and it is conditional on quality. That is the whole argument: the defence has to change the specification to find the effect, and the specification it changes to is no longer a size factor.

**3. A risk premium should be episodic, and this one is.**
If small firms load on recession and credit risk, the premium should arrive in bursts and vanish in expansions.
The decade pattern above — the payoffs after 1932, 1945, 1975 and 2003 — is what such a premium would look like.
The counter is that the risk story needs distressed firms to earn more, and they do not: Campbell, Hilscher and Szilagyi (2008) find that stocks with the highest bankruptcy probability earn the *lowest* returns.
"Distress risk" has the right sign in the narrative and the wrong sign in the data.

**4. A century is not enough data.**
From 1963 to 2026 the annual spread between the extreme deciles has a standard deviation of 22%.
To detect a true 2% premium with that volatility at a t-statistic of 2, you need about 480 years.
In my own count, twenty percent of all rolling 20-year windows are negative even in a sample where the full-century mean is positive.
The best 30-year window starts in 1932 and pays 10.1% a year; the worst starts in 1969 and pays −3.8%.
Any conclusion here is a function of the start date, and the 2010–2026 drought is a single observation of a 22%-volatility series.
This cuts both ways, which is the point: the 1981 finding never had the evidence it was credited with either.

**5. The model is not the trade.**
Fama and French measure success by whether a factor set describes average returns, not by whether you can buy it.
Their own work replacing time-series factors with cross-section factors improves that description.
On that criterion SMB can earn its keep as a control even with a small premium.
The reply is that an investor pays fees for premia, not for explanatory power, and that a factor with a zero premium is a risk nobody is compensated for holding.
Van Dijk (2011), reviewing thirty years of the literature, refused to close the case either: the evidence is fragile, and "it is premature to conclude that the size effect has gone away".

## What does survive: size is not a standalone factor

The premium reappears when you split by book-to-market.
Small minus big, within the three book-to-market groups of the 2×3 sort, 1926–2026:

| Bucket | Small minus big | t-statistic |
|---|---|---|
| Growth (low B/M) | +0.3% a year | 0.2 |
| Neutral | +3.3% a year | 2.9 |
| Value (high B/M) | +2.4% a year | 2.1 |

These are the same six portfolios whose compound returns follow, and the two statistics disagree again, for a visible reason.
Small growth's arithmetic advantage is 0.3 points a year, while its compound return is 1.4 points a year behind big growth's: the bucket is volatile and skewed, so its mean and its CAGR answer different questions.
Compounded, small growth earns 8.8% a year against 10.3% for big growth since 1926, and 8.1% against 12.8% since 1985.
The classic "small company" fund buys exactly that bucket.

Asness, Frazzini, Israel and Moskowitz (2018) made this the centre of the argument: the size premium looks weak because it is contaminated by junk.
Their evidence comes from a three-way sort on size, profitability and book-to-market, which these portfolios do not do; holding book-to-market fixed is not the same test.
The result is real, as the defence argued, and it is not the size factor anyone markets.
It is an interaction: small, profitable and cheap, against big, unprofitable and expensive.
You can call it size, but you can only harvest it by also holding value and quality, at which point you have a multifactor portfolio and no independent size bet.

## The mid-cap refinement

Barnes's mid-cap version has support.
Kaprielyan and Jansen (2023) find mid-cap portfolios with higher Sharpe ratios than both small and large caps, persisting outside January and after controlling for other factors, and attribute part of the small-cap deficit to heavier tax-loss selling.
My decile medians agree on the direction but not on the location: the smallest decile is not the best, yet the winner is decile 3, near the small end, and no hump appears in the middle of the distribution.

What the medians do show is that the differences between adjacent deciles are a point or two, and the winner changes with the statistic: decile 3 by median, decile 7 by compound return since 1985.
A factor whose identity depends on which summary statistic you choose is a description of a particular century of US data, not a mechanism.

## Why it matters

The size effect was the first anomaly, the one that started the factor industry, and it has turned out to be the least robust.
It was found in a sample that happened to include the 1930s, the 1940s and the 1960s, with a database that omitted the final, often catastrophic, return of the losers.
That is a compact lesson in what a backtest is worth.

Barnes's diagnosis is directionally right.
The compounded return of the smallest decile is a statement about a skewed distribution, and skew is exactly what makes mean returns misleading: Bessembinder (2018) found that 57.4% of US common stocks underperformed one-month Treasury bills over their lifetimes, with the top 4% of firms producing all net wealth creation above T-bills.
In a portfolio of microcaps, the mean is a story about a few winners and the median is a story about the portfolio's typical year.
Both are properties of the same return series, not of the typical firm, and a holder who misses the winners earns less than either number.

Where Barnes goes too far is the single outlier.
The data contain no one bad year, but they contain no clean regime break either: 1976 is where Banz's sample ended, not a date the series chooses, and the four years after it hold the largest post-1975 spread in the data.
What ended around 1976 is a set of conditions — microcaps in a thinly policed market, a database that dropped delisting returns, a sample that opened just before a depression.
That is worse for the factor than a typo would be: a regime is not a bug that better data can repair.

## Verdict

Four claims, separated; the percentage is my confidence that the quoted claim is true.

- **"Smaller is better, monotonically and persistently."** False. Confidence 5%.
  Not monotone in compounding, not monotone in medians, and the one clean sub-result, small growth, has no measurable premium at all and a negative one since 1985.
- **"The expected size premium is exactly zero."** Not established. Confidence 15%.
  Forty years of flat returns against a 22%-volatility spread cannot establish a zero, and the last 16 years are one episode of mega-cap concentration.
- **"There is a modest expected premium, perhaps 1–3% a year, for small non-junk stocks."** Plausible, not established. Confidence 55%.
  The evidence is the quality-controlled result, the value and neutral buckets, and the low power of the counter-evidence.
- **"An ordinary investor can capture a premium of this size after costs."** Not established. Confidence 25%.
  A 2% premium on a 10% sleeve is 0.2% a year before fund fees, spreads and tracking error, and the sleeve's volatility is 20% or more.
  Whether those costs stay below 0.2% depends on the fund; this article names none, so the net question stays open rather than closed.

Size is not dead in the sense of being refuted.
It is dead in the sense that matters to a portfolio: four decades without a reliable payment, a specification that keeps needing repair, and a burden of proof that the seller has not met.
Anyone who tells you otherwise owes you a start date and a weighting scheme.

## Sources

**Data and method**

- Monthly value-weighted portfolio returns, 1926-07 to 2026-10, from the three Fama–French datasets below; the equal-weighted series are not used.
- A CAGR compounds every monthly return in the window and annualises on twelve months per year.
  "A year" for a spread is the mean monthly difference times twelve, and its t-statistic is that mean divided by its own standard error, computed over all months in the window with no serial-correlation adjustment.
  A twelve-lag Newey–West adjustment lowers the full-century t-statistic from 2.08 to 1.93 and the post-1975 one from 0.68 to 0.56, which changes no conclusion here.
- Median annual returns use complete calendar years only, 1927 to 2025, so that the two stub half-years at the sample ends do not enter; the same figure computed with the stubs is reported in the text.
- Leave-one-year-out results drop every month of the dropped year, and "drop 1933 and 1968" drops both years at once.
- All three files are free and small; every figure above can be recomputed from them in a few lines.

**The interview and the data**

- Rational Reminder, episode 439, "How Fidelity Builds its Factor ETFs (Bobby Barnes)", 10 December 2026. [Original](https://rationalreminder.ca/podcast/439) · [Archived](https://web.archive.org/web/20261216083057/https://rationalreminder.ca/podcast/439)
- Kenneth R. French, Data Library: "Portfolios Formed on Size", "6 Portfolios Formed on Size and Book-to-Market" and "Fama/French 5 Factors (2×3)", CRSP database of October 2026, accessed 16 December 2026. [Original](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) · [Archived](https://web.archive.org/web/20261215221117/https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)

**Academic literature**

- Rolf W. Banz, "The relationship between return and market value of common stocks", *Journal of Financial Economics* 9(1), 1981, 3–18. [Original](https://doi.org/10.1016/0304-405X%2881%2990018-0)
- Tyler Shumway, "The Delisting Bias in CRSP Data", *Journal of Finance* 52(1), 1997, 327–340. [Original](https://doi.org/10.1111/j.1540-6261.1997.tb03818.x)
- Tyler Shumway and Vincent A. Warther, "The Delisting Bias in CRSP's Nasdaq Data and Its Implications for the Size Effect", *Journal of Finance* 54(6), 1999, 2361–2379. [Original](https://doi.org/10.1111/0022-1082.00192)
- Joel L. Horowitz, Tim Loughran and N. E. Savin, "The disappearing size effect", *Research in Economics* 54(1), 2000, 83–100. [Original](https://doi.org/10.1006/reec.1999.0207)
- Donald B. Keim, "Size-related anomalies and stock return seasonality", *Journal of Financial Economics* 12(1), 1983, 13–32. [Original](https://doi.org/10.1016/0304-405X%2883%2990025-9)
- Ron Alquist, Ronen Israel and Tobias J. Moskowitz, "Fact, Fiction, and the Size Effect", *Journal of Portfolio Management* 45(1), 2018, 34–61. [Original](https://doi.org/10.3905/jpm.2018.1.082)
- Clifford S. Asness, Andrea Frazzini, Ronen Israel and Tobias J. Moskowitz, "Size matters, if you control your junk", *Journal of Financial Economics* 129(3), 2018, 479–509. [Original](https://doi.org/10.1016/j.jfineco.2018.05.006)
- Kewei Hou, Chen Xue and Lu Zhang, "Replicating Anomalies", *Review of Financial Studies* 33(5), 2020, 2019–2133. [Original](https://doi.org/10.1093/rfs/hhy131)
- Mathijs A. van Dijk, "Is size dead? A review of the size effect in equity returns", *Journal of Banking & Finance* 35(12), 2011, 3263–3274. [Original](https://doi.org/10.1016/j.jbankfin.2011.05.009)
- Eugene F. Fama and Kenneth R. French, "A five-factor asset pricing model", *Journal of Financial Economics* 116(1), 2015, 1–22. [Original](https://doi.org/10.1016/j.jfineco.2014.10.010)
- Eugene F. Fama and Kenneth R. French, "Comparing Cross-Section and Time-Series Factor Models", *Review of Financial Studies* 33(5), 2020, 1891–1926. [Original](https://doi.org/10.1093/rfs/hhz089)
- John Y. Campbell, Jens Hilscher and Jan Szilagyi, "In Search of Distress Risk", *Journal of Finance* 63(6), 2008, 2899–2939. [Original](https://doi.org/10.1111/j.1540-6261.2008.01416.x)
- Margarita Kaprielyan and Benjamin Jansen, "Examining the Underexamined: Mid-Cap Stock Returns", *Journal of Investing* 33(2), 2023, 32–47. [Original](https://doi.org/10.3905/joi.2023.1.295)
- Hendrik Bessembinder, "Do stocks outperform Treasury bills?", *Journal of Financial Economics* 129(3), 2018, 440–457. [Original](https://doi.org/10.1016/j.jfineco.2018.06.004)
