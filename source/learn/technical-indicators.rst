.. meta::
   :description: Research papers and posts on technical indicators, RSI, moving average crossovers, breakout strategies, and calendar seasonality in trading.

Technical Indicators
~~~~~~~~~~~~~~~~~~~~

Technical indicators translate raw price and volume data into quantitative signals for entry, exit, and timing decisions. The research here spans the oldest tools in systematic trading — moving averages, RSI, Donchian channels — as well as rigorous empirical tests of whether these signals contain genuine predictive content once data-mining bias and transaction costs are accounted for. A recurring tension is between the simplicity that makes these indicators robust and the difficulty of distinguishing real edge from overfitting in historical tests.

This collection covers profitability tests of simple technical rules in Bitcoin markets, RSI as both an overbought-momentum signal and a counter-intuitive trend continuation signal, SMA and EMA crossover performance in crypto, volatility-normalized MACD, seasonality effects tied to calendar effects and time-of-day, and breakout strategies including opening-range and Donchian channel approaches. Several entries provide practical implementations with backtested equity curves rather than purely academic evaluations.

Related topics include :doc:`Trend Following <./trend-following>` for moving-average-based trend systems, :doc:`Momentum <./momentum>` for return-based momentum signals distinct from indicator-driven approaches, and :doc:`Backtesting & Research Methodology <./backtesting>` for frameworks for validating whether observed indicator edges are genuine.

For complete worked examples of trading strategies and individual factors, see :doc:`Strategy Examples <./strategy-examples>` and :doc:`Factor Examples <./factor-examples>`.

Are Simple Technical Trading Rules Profitable in Bitcoin Markets?
-----------------------------------------------------------------

This paper examines the profitability of simple technical trading rules in bitcoin markets comprehensively, taking into account realistic investor behavior. The study investigates whether classic technical analysis strategies such as moving average rules can generate excess returns in cryptocurrency markets, contributing to the ongoing debate about market efficiency in digital asset markets.

By Michael Frömmel and Niek Deprez, published in the International Review of Economics & Finance (2024).

Mentioned by Jungle Rock in `this discussion <https://x.com/JungleRockRes/status/2019145963844100349>`__.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4401552>`__

Why Overbought RSI Readings Signal Continued Momentum in Crypto
---------------------------------------------------------------

Research Article #67 from Trading Research Hub. Challenges the conventional interpretation of the Relative Strength Index (RSI) by testing a contrarian approach where traditional "overbought" readings are used as buy signals rather than sell signals. The study examines whether high RSI values in trending crypto markets actually predict continued momentum rather than reversals.

The backtesting results demonstrate that in strongly trending crypto markets, high RSI readings often signal persistent momentum rather than imminent reversals. This counter-intuitive finding aligns with the broader momentum literature showing that strong assets tend to continue strengthening, challenging the typical retail trader assumption that overbought conditions automatically warrant selling.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/flipping-the-rsi-script-when-overbought>`__.

SMA Crossovers in Crypto: Why Simpler Trend Signals Outperform Complex Models
------------------------------------------------------------------------------

Research Article #66 from Trading Research Hub. Demonstrates the effectiveness of simple moving average (SMA) crossover strategies in cryptocurrency markets. The study makes the case that simplicity in signal design often leads to more robust out-of-sample performance than complex multi-parameter models.

The article tests various SMA crossover configurations on crypto market data, evaluating performance across different lookback periods and market conditions. The results reinforce the principle that simple, well-understood trading rules with few parameters are less likely to be overfit and more likely to maintain their edge in live trading.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-edge-of-simplicity-trend-following>`__.

EMA Rate-of-Change as a Trend Signal: 3,906% Returns with Controlled Drawdowns
--------------------------------------------------------------------------------

Research Article #59 from Trading Research Hub. Presents a data-driven trend-following strategy using EMA derivatives that generated 3,906% total return with a maximum drawdown of just -27.25%, compared to the market's -92.58% drawdown. The strategy achieved an annualized return of 56.96% with a Sharpe Ratio of 1.5002.

The EMA-derivative approach captures crypto trends through the rate of change of exponential moving averages rather than simple crossovers, providing earlier trend detection while filtering out noise. The article demonstrates through rigorous backtesting that consistent profitability in cryptocurrency markets is achievable through disciplined systematic trading that manages volatility as a core feature.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/how-an-ema-derivative-strategy-delivered>`__.

A Counter-Intuitive RSI Strategy Delivering 602% Returns at Half the Drawdown
------------------------------------------------------------------------------

Research Article #60 from Trading Research Hub. Presents a systematic RSI-based trading strategy that achieved 602.91% total return while limiting maximum drawdown to -33.22% compared to the market's -92.58%. The strategy delivered a Sharpe Ratio of 0.9925, significantly outperforming benchmark risk-adjusted metrics.

The approach transforms traditional RSI interpretations by using a methodical, counter-intuitive framework that turns market volatility from a threat into an opportunity. Rather than relying on complex algorithms or high-frequency trading, the strategy demonstrates how systematic application of a well-tested RSI variant can capture meaningful crypto upside while maintaining remarkably lower risk metrics.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-contrarian-rsi-strategy-602-returns>`__.

Turn-of-the-Month Seasonality Effect in Cryptocurrency Returns
--------------------------------------------------------------

Research Article #45 from Trading Research Hub. An in-depth exploration of the turn-of-the-month seasonality effect in cryptocurrency returns. Drawing inspiration from well-documented calendar anomalies in traditional equity markets, the study tests whether similar patterns exist in crypto.

The article examines historical crypto price data to determine if returns cluster around specific calendar dates, and whether this effect is statistically significant enough to be exploited by a systematic trading strategy. The practical implications for timing entries and exits based on calendar effects are tested against benchmark buy-and-hold performance.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-45-the-seasonality>`__.

Testing the Sell-in-May Seasonal Pattern in Bitcoin
----------------------------------------------------

Research Article #27 from Trading Research Hub. Tests the "Sell in May and Go Away" seasonal anomaly in Bitcoin. This well-known traditional finance pattern suggests that equity returns are significantly lower during the May-October period compared to November-April, and the article examines whether it holds in cryptocurrency markets.

The article provides a systematic backtesting of seasonal trading rules on Bitcoin data, evaluating whether adjusting exposure based on this calendar effect would improve risk-adjusted returns. The study adds to the body of research exploring which traditional market anomalies transfer to the structurally different cryptocurrency market.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-27-bitcoin-sell>`__.

Evaluating RSI as a Momentum Signal for Bitcoin and Altcoins
-------------------------------------------------------------

An article examining the validity and usefulness of the Relative Strength Index (RSI) as a momentum signal for Bitcoin and altcoin trading models. The article addresses common misconceptions about how RSI should be interpreted and used in systematic trading.

The article measures the actual signal content of RSI through systematic testing, evaluating its effectiveness as a momentum indicator rather than the traditional overbought/oversold interpretation favored by retail traders. By analyzing how RSI values correlate with subsequent returns across crypto assets, the study provides data-driven guidance on whether and how to incorporate RSI into a quantitative crypto trading model.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/measuring-rsi-as-a-momentum-signal>`__.

A Short-Term Breakout Trading Strategy for Cryptocurrencies
------------------------------------------------------------

Research Article #22 from Trading Research Hub. Presents a short-term breakout trading strategy for cryptocurrencies with total returns of $121,950 in backtesting. The strategy focuses on identifying and trading price breakouts from consolidation ranges on shorter timeframes.

The article provides a systematic implementation of breakout detection rules, including entry triggers, position sizing, and exit criteria. The results demonstrate how short-term momentum captured through breakout signals can generate significant returns in crypto markets, though with the important caveat that short-term strategies face higher execution cost challenges.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-21-short-term-breakout-crypto>`__.

Seasonality in Bitcoin Intraday Trend Trading
----------------------------------------------

An investigation into whether Bitcoin exhibits exploitable intraday trend-following dynamics and, critically, whether those dynamics vary by time of week. Concretum Research constructs a high-frequency Bitcoin trend-following benchmark and uncovers a clear intraweek seasonality pattern they call the "Monday Asia Open Effect."

The key finding is that intraday trend-following performance is strongly positive starting Sunday around 7:00 PM New York time, with elevated returns persisting for roughly 24 hours into Monday, aligning with the Monday open of Asian cash equity markets. In contrast, US Sunday morning is associated with negative benchmark performance, consistent with choppier price action and weaker trend persistence. The article demonstrates that incorporating this day-of-week filter can materially improve portfolio performance for intraday crypto trend-following strategies.

By Concretum Research.

Mentioned by Concretum Research in `this discussion <https://x.com/ConcretumR/status/2017289662902272327>`__.

`Read the article <https://concretumgroup.com/seasonality-in-bitcoin-intraday-trend-trading/>`__.

8 Reasons to Stop Using MACD (and Use This Instead) – with Alex Spiroglou
--------------------------------------------------------------------------

MACD is one of the most widely used momentum indicators in technical analysis, but it carries a structural flaw that makes its readings incomparable across markets, securities, and time periods. The traditional MACD measures the gap between two exponential moving averages in absolute price terms, which means a reading of 10 on the S&P 500 tells you something entirely different from a reading of 10 on natural gas or gold. In this post, Alex Spiroglou — who won the 2022 Charles H. Dow Award for his research on MACD-V — walks through eight concrete reasons why the standard MACD misleads traders, and presents MACD-V as a volatility-normalized replacement that solves these problems systematically.

MACD-V divides the traditional MACD reading by the 26-period Average True Range (ATR) and scales by 100: MACD-V = [(12-EMA − 26-EMA) / ATR(26)] × 100. This normalization removes the effect of price level and absolute volatility, making readings genuinely comparable across assets and time. A reading of 1.5 on gold means the same thing as a reading of 1.5 on crude oil or the German Bund — overbought and oversold thresholds become universal across asset classes, timeframes, and decades. The indicator effectively transforms MACD from a price-denominated momentum gauge into a volatility-denominated one, eliminating the market-specific calibration problem that makes standard MACD unsuitable for systematic multi-market trading systems.

By Andrew Swanscott, Better System Trader.

Mentioned by `@bettersystrader <https://x.com/bettersystrader>`__ in `this discussion <https://x.com/bettersystrader/status/2048781012541280395>`__.

`Read the blog post <https://bettersystemtrader.com/8-reasons-to-stop-using-macd-and-use-this-instead-with-alex-spiroglou/>`__.

Time of Day Same Bar Trading
-----------------------------

A straightforward intraday momentum strategy for ES (E-mini S&P 500) futures using 30-minute bars. The approach analyzes absolute price moves (|Close-Open|) for each 30-minute time slot over a 120-day lookback, building historical distributions per slot. A signal triggers when the current bar's movement exceeds the 90th percentile of that slot's history, trading directionally with the impulse: long if Close > Open, short if Close < Open. The position is held for exactly one 30-minute bar, then exited at close.

The strategy deliberately excludes stop losses, profit targets, regime filters, transaction fees, and risk management to focus purely on the "raw tendency." The author emphasizes that this "extreme impulse by time-of-day effect" appears persistent across both long and short sides and multiple markets, positioning it as a foundational building block for systematic trading systems.

By Petr Podhajsky.

`Read the post <https://www.linkedin.com/posts/petr-podhajsky_im-interested-in-systems-built-on-one-simple-share-7427372617675763712-TuwD>`__.

How Often Do Stocks Hit 7-12+ ATR Above SMA50? A 10-Year Study
--------------------------------------------------------------

Denis Hamel measures how far US stocks extend above their 50-day simple moving average, expressed in ATR units — the standard ``(Close - SMA50) / ATR(14)`` distance — and turns the empirical distribution of those extensions into a profit-taking framework. The study spans roughly 10 years of daily bars (2016–2026) across 5,998 US common stocks and over 10 million stock-days, counting each continuous run above the SMA50 as a single "leg" (recorded at its peak ATR-distance) to avoid the double-counting that per-day tallies produce. A "CLEAN" filter removes artifacts that masquerade as trends: gap events (any single day with a >25% move, catching biotech FDA pops, reverse-merger spikes, penny pumps) and post-event "pinning" (acquisitions or post-bankruptcy names trading flat while the SMA50 catches up).

The headline rule is "trim hard at 7 ATR, hold a small runner above 11." Three of every five tradable US stocks reached at least 7 ATR over the decade, two-fifths hit 8, a quarter hit 9, while 15+ ATR is a ~1.2% tail and 20+ is essentially never (4 names in 10 years). Roughly two-thirds of legs that touch 7 ATR die there, which is the math behind an aggressive first-touch trim. The pattern is remarkably stable across liquidity tiers measured by point-in-time dollar volume (heavy $50M+, medium $10–50M, light $1–10M) — the peak-distance distribution has the same steep drop after 7 and a very thin tail past 11 — except that lightly-traded names carry a genuinely fatter right tail and deserve a slightly larger runner. The scale-out logic is elegant: the histogram of leg peaks *is* the sell distribution, so selling proportionally at each level harvests the expected move without leaving anything undefined. Even the most-watched momentum names rarely break 10 ATR (TSLA 10.21 in the 2020 COVID rally, AAPL 10.11, NFLX 10.02, NVDA 8.94 in the 2023–24 AI leg), reinforcing the case for trimming when a position gets there.

By Denis Hamel.

`Read the X article <https://x.com/denis__hamel/status/2056088634382537028>`__.

100 Trading Indicators Tested Across 4,100+ Strategies
------------------------------------------------------

Tomas Nesnidal tests 100 indicator conditions across 4,115 breakout strategies: 3,500 NASDAQ strategies and 615 Bitcoin strategies, both using 60-minute data and in-sample/out-of-sample splits. The study is designed to avoid the usual "one indicator, one hand-picked strategy" trap by applying each filter across many baseline breakout systems and scoring whether it improves net profit, return ratio, win percentage, average trade, and maximum drawdown.

The main result is that simple volatility and participation measures dominate. Bar range relative to ATR is the best overall individual filter, reducing NASDAQ maximum drawdown by 40%, improving net profit by 60%, and carrying the strongest robustness score into unseen data. Volume indicators work especially well on NASDAQ, where volume data is cleaner, while Bitcoin is led by volatility filters such as standard deviation; crypto volume filters are weaker out-of-sample, likely because exchange fragmentation and wash trading make the data noisier. The sharp negative result is on oscillators: RSI, stochastics, and related overbought/oversold tools consistently rank near the bottom for breakout trading because they are built for mean-reversion logic, not continuation after range expansion.

By Tomas Nesnidal.

Mentioned by `Breakout Trading Academy (@onlybreakouts) in this X discussion <https://x.com/onlybreakouts/status/2062596797936075062>`__, where the thread summarizes the article as evidence that bar range relative to ATR, volume, and other simple volatility/participation filters beat more complex indicator conditions across thousands of breakout strategies.

`Read the blog post <https://breakoutos.com/blog/research-indicator-study>`__

Does Bitcoin's January Performance Predict the Rest of the Year?
----------------------------------------------------------------

Research Article #30 from Trading Research Hub. Applies the January Barometer concept to Bitcoin, testing whether January's performance can forecast the remaining eleven months of the year. The author notes that while the original test in equities used a 152-year backtesting period, the Bitcoin data history is more limited.

The article provides a quantitative analysis of Bitcoin's January performance relative to subsequent year returns, including the author's own backtesting results on the S&P 500 for comparison. The study evaluates whether this well-known calendar anomaly from traditional finance translates to cryptocurrency markets with enough statistical significance to be useful for systematic trading.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-30-bitcoin-january>`__.

Testing the Pre-Holiday Return Anomaly in Bitcoin
-------------------------------------------------

Research Article #29 from Trading Research Hub. Tests the pre-holiday effect anomaly in Bitcoin, an effect originally documented in U.S. equity and international stock markets. The strategy based on this anomaly shows historical unleveraged returns of 226% in the backtesting period.

The article examines whether returns in the days leading up to major holidays show a systematic positive bias in Bitcoin, and whether this pattern is exploitable as a trading strategy. The study bridges the extensive academic literature on calendar anomalies in traditional markets with practical application in the cryptocurrency space.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-29-bitcoin-pre-holiday>`__.

The Turn-of-the-Month Effect in Bitcoin Returns
-----------------------------------------------

Research Article #28 from Trading Research Hub. Tests the turn-of-the-month effect in Bitcoin, a well-known calendar anomaly in equities where returns tend to be higher around the end and beginning of each month. The study examines whether this pattern, potentially driven by institutional fund flows and salary-based investing, exists in crypto markets.

The article applies systematic testing methodology to determine if Bitcoin's return distribution shows a statistically significant pattern around month boundaries. If the effect exists, it could serve as a timing signal or regime filter for systematic crypto trading strategies.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-28-turn-of-the-month>`__.

Seasonal Shifts in Crypto: From September's Silence to Q4's Rally
-----------------------------------------------------------------

A short seasonality study of crypto market returns since 2011. September has historically been the weakest month and Q4 the strongest quarter, and two weak Q4s in a row have usually been followed by a strong one.

The post also checks whether a positive first half of the year predicts a positive second half. The author stresses the small sample and uses these statistics as context for being ready to act, not as trading signals.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/seasonal-shifts-in-crypto-from-septembers>`__.

Do Crypto Calendar Effects Actually Work?
-----------------------------------------

dima (@dima_quant) tests 14 pieces of crypto calendar folklore and economically motivated calendar effects on Bitcoin. The tests cover Uptober, the day of the week, Monday undoing the weekend, the 10am New York dump, US hours selling while Asia buys, CME gaps, three red days, the full moon as a control, turn of the month, paydays, the day before scheduled Fed decisions, funding time, option expiry and Fed-day volatility. The rules were written down before running anything. Each claim gets one test against the rest of the same day, week or month, plus a correction for testing many claims at once (corrected p must be below 0.05), and the effect must point the same way in 2017–2021 and 2022–2026. The data is Binance spot hourly Bitcoin from August 2017 to November 2026, Bitstamp daily prices back to 2011 for the monthly test, and an untouched Bitstamp 2013–2017 sample for a final out-of-sample check.

Our summary: none of the ten return effects passes. October was up in 10 of 16 years, but February beats it by the median, and November wins the average only because of +450% in November 2013; at its current size Uptober would need about 185 Octobers to tell apart from luck. The 10am dump was 1.1 bps a day over the whole sample and −4.7 and −6.4 bps in 2024 and 2025, inside the noise and below a 10 bps round trip. The day before the Fed came closest: Bitcoin rose 60% of the time in the 24 hours before 73 scheduled statements, +0.70% on average against +0.12% on other weekdays, but the corrected p is 0.79, it has been flat since 2024 and it was absent in 2013–2017. Funding time shows a real but tiny 1.6 bps move against the paying side in the hour before each payment. What the calendar does predict is volatility: weekends run at 0.81x weekday volatility (0.76x in 2013–2016 too), the 9–11am New York open at 1.29x (about 1.75x since 2024, but not before 2017), and the two hours after a Fed statement at 2.00x since 2020.

Each return claim was then turned into the simplest trade in its claimed direction at 5 bps per side, with a Sharpe ratio above 0.5 after costs in both halves as the bar. Before costs several look tempting (SR 0.59–0.76 while in the market only 2–14% of the time), but none survives. Long on Mondays came closest, with an SR of 0.57 in 2017–2021 and 0.49 since, but it depends on using UTC days (0.26 with a New York midnight) and funding on a long perp drops it further. The author's conclusion is to use the calendar for stops, sizing and risk, not direction. Strategies and Sharpe ratios after costs, decoded from the growth-of-$1 chart in the thread (Bitcoin spot, August 2017 – November 2026, unless noted):

- **Uptober**: long every October; Bitstamp 2011–2026; SR 0.49.
- **Day of the week (Monday pumps)**: long on Mondays; SR 0.53.
- **Monday undoes the weekend**: on Monday, fade the weekend's move; SR −0.80.
- **The 10am dump**: short 9–11am New York; SR −1.21.
- **US hours sell, Asia buys**: long outside US hours; SR 0.26.
- **Full moon (control)**: long around new moons; SR 0.07.
- **Turn of the month**: long the last day and the first three days of the month; SR 0.58.
- **Paydays**: long the 1st–2nd and 15th–16th; SR 0.55.
- **The day before the Fed**: long the 24 hours before scheduled Fed decisions; SR 0.51.
- **Funding time**: against the funding payer in the last hour before payment; September 2019 – October 2026; SR −4.27.
- **For comparison, holding Bitcoin**: SR 0.73.

Split by period in the article, Uptober had an SR of 0.38 in 2011–2018 and 0.68 in 2019–2026, turn of the month 1.28 then −0.31, paydays 0.82 then 0.19, and the day before the Fed 0.63 then 0.36. After costs, that last trade made +0.60% per trade, 8 times a year: +49% over nine years with a 14% maximum drawdown. Shorting the 10am dump every day turns $1 into 7 cents.

The author summarised the article in `this X thread <https://x.com/dima_quant/status/2128182222054175056>`__: "None of the 10 return effects passed", Uptober is not the best month, the 10am dump was noise and smaller than costs, no return claim held up on older data while weekend calm did, and "the calendar predicts volatility, not direction".

By dima (@dima_quant).

`Read the blog post <https://dimaquant.substack.com/p/do-crypto-calendar-effects-actually>`__.
