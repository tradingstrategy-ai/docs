.. meta::
   :description: Research papers and blog posts on trend following strategies, managed futures, and systematic CTA-style approaches.

Trend Following
~~~~~~~~~~~~~~~

Trend following is one of the oldest and most empirically robust systematic trading approaches, with evidence of profitability stretching back over two centuries. The strategy is conceptually simple: buy assets that have been rising and sell those that have been falling. In practice, systematic trend following programs — often called managed futures or CTAs — use diversified portfolios of futures contracts across equities, bonds, currencies, and commodities, applying trend signals at multiple time horizons with volatility-targeted position sizing.

The research here covers the historical evidence for trend following across asset classes and time periods, the theoretical explanations for why trends persist, practical implementation across different markets including cryptocurrencies, and the question of whether trend following remains viable as more capital has flowed into the strategy. Topics include exponential moving average crossovers, Donchian channels, volatility targeting for trend programs, regime-dependent allocation, and the relationship between trend following and managed futures returns.

Related topics include :doc:`Momentum <./momentum>` for cross-sectional and time-series momentum strategies, :doc:`Market Regimes <./market-regimes>` for regime-conditional trend allocation, and :doc:`Portfolio Construction <./portfolio-construction>` for position sizing and risk parity approaches used in trend programs.

For complete worked examples of trading strategies and individual factors, see :doc:`Strategy Examples <./strategy-examples>` and :doc:`Factor Examples <./factor-examples>`.

Catching Crypto Trends: A Tactical Approach for Bitcoin and Altcoins
---------------------------------------------------------------------

In recent years, cryptocurrencies have attracted significant attention from both retail traders and large institutional investors. As their involvement in digital assets grows, so does their interest in active and risk-aware investment frameworks. This paper applies a well-established trend-following methodology, successfully deployed for decades in traditional asset classes, to Bitcoin, and then extends the analysis to a comprehensive, survivorship bias-free dataset covering all cryptocurrencies traded since 2015, to evaluate whether its robustness persists in the emerging digital asset space. We propose an ensemble approach that aggregates multiple Donchian channel-based trend models, each calibrated with different lookback periods, into a single signal, as well as a volatility-based position sizing method. This model, applied to a rotational portfolio of the top 20 most liquid coins, achieved notable net-of-fees returns, with a Sharpe ratio above 1.5 and an annualized alpha of 10.8% versus Bitcoin. While assessing the impact of transaction costs, we propose a straightforward yet effective portfolio technique to mitigate these expenses. Finally, we investigate correlations between crypto-focused trend-following strategies and those applied to traditional asset classes, concluding with a discussion on how investors can execute the proposed strategy through both on-chain and off-chain implementations.

The strategy is long-only. A position opens when the daily close equals the highest close of the last n days (a Donchian channel breakout). It closes on the first close below a trailing stop, which starts at the channel midpoint and is only ever moved up to the latest midpoint. Positions are sized to 25% annualised volatility using 90-day realised volatility, capped at 200% of capital. Nine models with lookbacks of 5, 10, 20, 30, 60, 90, 150, 250 and 360 days are averaged with equal weights into a "Combo" ensemble. The lookbacks are a fixed grid rather than fitted, and the authors argue that exits and risk management matter more than the entry indicator. On Bitcoin from 2015 to March 2025, every lookback beats passive BTC on a risk-adjusted basis, and the short 5 to 30 day models do best. The trade statistics show a convex, positively skewed profile: win rates of 40-49% for the short models, worst trades of about -5% against best trades of 29-69%, and gain-to-loss ratios of 3.7 to 6.7. Volatility targeting stabilises risk but cuts exposure in fast rallies such as late 2020, which the authors name as the main trade-off. A rule that skips volatility-driven rebalances smaller than 20% recovers about 1% a year at 50 bps costs.

The same model is then run on the 40 highest-volume coins individually (a sample the authors admit is selection-biased) and as a diversified program. The diversified program picks the top B coins each month by median daily volume, requiring at least 365 days of listing and at least $2 million median volume, gives each an equal share of capital, and drops coins whose volume or price activity dries up. Sharpe stays near 1.5 for 5 to 50 coins, alpha peaks at 20 coins, and decile portfolios across the 100 most-traded coins show no size effect. The 20-coin program correlates only 7.4% on average with the SG Trend Index of traditional CTAs, with stretches of negative correlation in 2015-2016 and 2022-2023. The appendix extends the BTC model to long-short: shorts on downward breakouts lift alpha to 20% and cut beta to 0.07, but Sharpe falls from 1.58 to 1.31 before costs. The paper does not report skew of returns or up- versus down-market performance. Caveats: it trades spot at CoinMarketCap's aggregated daily close on the same bar that triggers the signal, and the leverage of up to 200% has no financing or funding cost. Some ratios in the tables do not reconcile: the BTC Combo MAR is given as 0.88 although 30% CAGR over a 19% drawdown is 1.58, and its Sortino falls from 2.03 gross to 1.23 at 10 bps while its Sharpe barely changes.

**Data and code.** Survivorship-free daily OHLCV from CoinMarketCap for 21,616 cryptocurrencies, January 2010 to March 2025, aggregated across exchanges, excluding stablecoins, wrapped tokens and NFT tokens. Backtests run from January 2015 to 19 March 2025. Costs are tested at 0, 10, 25 and 50 bps; results after Section 5 use 10 bps and the 20% rebalance threshold. No code is released. This summary is based on the 9 April 2025 version, and the SSRN version was revised in October 2025.

**Key metrics.** BTC long-only, gross of costs: Combo CAGR 30%, volatility 17%, Sharpe 1.58, Sortino 2.03, maximum drawdown 19% (against more than 80% for holding BTC), alpha 14% a year, beta 0.17. Individual lookbacks range from Sharpe 0.99 (150 days) to 1.66 (5 days), with maximum drawdowns of 19-34%. The 5-day model makes 292 trades with a 41% win rate, while the 360-day model makes 5 trades with an 80% win rate. At 50 bps costs the 5-day model's CAGR falls from 34% to 18%. BTC Combo at 10 bps with the rebalance threshold: CAGR 30%, Sharpe 1.56, drawdown 19%. Other coins at 10 bps: ETH Sharpe 1.51, SOL 1.68, AVAX 1.49, down to BSV 0.21 and UNI 0.33. Diversified 20-coin program at 10 bps: cumulative return 443%, CAGR 18%, volatility 9%, Sharpe 1.57, Sortino 1.97, maximum drawdown 11%, alpha 10.8%, beta 0.08. BTC long-short Combo, gross: CAGR 27%, Sharpe 1.31, drawdown 19%, alpha 20%, beta 0.07.

By Carlo Zarattini, Alberto Pagani, Andrea Barbon.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5209907>`__

Does Trend-Following Still Work on Stocks?
-------------------------------------------

This paper revisits and extends the results presented in 2005 by Wilcox and Crittenden in a white paper titled Does Trend Following Work on Stocks? Leveraging a survivorship-bias-free dataset of all liquid U.S. stocks from 1950 through November 2024, we examine more than 66,000 simulated long-only trend trades. Our results confirm a highly skewed profit distribution, with less than 7% of trades driving the cumulative profitability. These core statistics hold up out-of-sample (2005–2024), maintaining strong returns despite a modest decline in average trade profitability following the original publication. In the second part of this study, we backtest a long-only trend-following portfolio specifically aimed at capturing outlier returns in individual stocks. While the theoretical portfolio exhibits exceptional gross-of-fees performance from 1991 until 2024 (e.g., a CAGR of 15.19% and an annualized alpha of 6.18%), its extensive daily turnover poses a significant challenge once transaction costs are considered. Examining net-of-fee performance across various asset under management (AUM) levels, we find that the base trend-following approach is not viable for smaller portfolios (AUM less than $1M) due to the dampening effect of trading costs. However, by incorporating a Turnover Control algorithm, we substantially mitigate these transaction cost burdens, rendering the strategy attractive across all tested portfolio sizes even after fees.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5084316>`__

Following a Trend with an Exponential Moving Average: Analytical Results for a Gaussian Model
----------------------------------------------------------------------------------------------

We investigate how price variations of a stock are transformed into profits and losses (P&Ls) of a trend following strategy. In the frame of a Gaussian model, we derive the probability distribution of P&Ls and analyze its moments (mean, variance, skewness and kurtosis) and asymptotic behavior (quantiles). We show that the asymmetry of the distribution (with often small losses and less frequent but significant profits) is reminiscent to trend following strategies and less dependent on peculiarities of price variations. At short times, trend following strategies admit larger losses than one may anticipate from standard Gaussian estimates, while smaller losses are ensured at longer times. Simple explicit formulas characterizing the distribution of P&Ls illustrate the basic mechanisms of momentum trading, while general matrix representations can be applied to arbitrary Gaussian models. We also compute explicitly annualized risk adjusted P&L and strategy turnover to account for transaction costs. We deduce the trend following optimal timescale and its dependence on both auto-correlation level and transaction costs. Theoretical results are illustrated on the Dow Jones index.

`Read the paper <https://doi.org/10.1016/j.physa.2013.10.007>`__

Trend Following in Strategic Asset Allocation: A Long-Horizon Analysis
-----------------------------------------------------------------------

Traditional portfolio construction frameworks rely on static asset allocation and cross-asset diversification to manage risk and improve long-term outcomes. This paper investigates the role of trend following as a structural component of strategic asset allocation, rather than as a standalone return-seeking strategy. Using long-horizon historical data from 1979 to 2025, the authors examine whether systematic trend-based exposure management can complement traditional diversification by addressing risk from a different dimension: the temporal evolution of market trends.

The results suggest that incorporating trend following as a structural overlay can provide a complementary form of diversification — one based on time and regime dynamics rather than asset classes alone — potentially improving portfolio efficiency and resilience without relying on return forecasting or discretionary market timing. Simple equity trend filters such as 10-month moving averages or 12-1 momentum signals deliver comparable returns to buy-and-hold while substantially reducing maximum drawdown and improving risk-adjusted performance.

By Gabriele Galletta (Investimento Custodito).

Mentioned by Ivan Blanco in `this discussion <https://x.com/iblanco_finance/status/2023797049141964889>`__: "Trend following is not about alpha. It's about risk control."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6177818>`__

A Century of Evidence on Trend-Following Investing
----------------------------------------------------

AQR's landmark study providing a century of evidence on trend following, testing the strategy from 1880 to the present across equities, currencies, commodities, and bonds. The paper shows that trend following has delivered consistent positive risk-adjusted returns with low correlation to traditional asset classes throughout the entire sample, including periods of market stress.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2993026>`__

Two Centuries of Trend Following
----------------------------------

Y. Lempériere, C. Deremble, P. Seager, M. Potters, and J.-P. Bouchaud push the historical evidence even further by studying trend-following strategies across commodities, currencies, stock indices, and bonds using both futures data since 1960 and spot series that go back to 1800 for some assets. The paper's framing is explicitly anomaly-focused: are long-horizon trend returns statistically strong enough to count as one of the major persistent irregularities in financial markets?

Our summary: this paper is the strongest statistical durability argument in the trend-following literature. The long sample lets the authors separate two issues that often get conflated: whether trends exist at all, and whether modern trend strategies have decayed. Their answer is nuanced: long trends remain statistically robust, but shorter trends have weakened in the recent era. The paper also documents signal saturation for very strong trends, consistent with the idea that fundamental traders only start leaning against price moves once the trend becomes extreme.

Key metrics: the paper reports an overall t-statistic of about 5 for excess returns since 1960 and about 10 since 1800, after accounting for the upward drift of markets. The authors describe the effect as stable across both time and asset classes.

`Read the paper <https://arxiv.org/abs/1404.3274>`__

Rethinking Trend Following: Optimal Regime-Dependent Allocation
----------------------------------------------------------------

Valeriy Zakamulin proposes a theoretical and empirical framework for trend following in which detected market regimes are treated as conditioning information and regime-specific exposures are chosen by directly maximizing the unconditional Sharpe ratio. Instead of taking standard time-series momentum and dynamic-speed momentum rules as fixed portfolio policies, the paper separates regime detection from position sizing and studies whether Sharpe-optimal allocation across Bull, Bear, Correction, and Rebound states improves out-of-sample performance. The empirical tests cover U.S. equity portfolios, 14 international equity markets, and 18 diversified portfolio datasets from Kenneth French's data library.

Our summary: the key contribution here is not a new momentum signal but a clean argument that much of the literature hard-codes the economically important part of the strategy: how much to hold once a regime is identified. Zakamulin shows that canonical trend-following rules often overcommit to symmetric long/short exposures, especially full short positions in bear markets, and that much of the performance improvement comes from letting the exposure map itself be estimated from data. That makes this paper especially relevant for practitioners who already have regime labels or momentum signals and want a principled way to translate them into portfolio weights.

Key metrics: the paper reports annualized out-of-sample Sharpe ratios rather than profit, drawdown, or win-rate statistics. On the total U.S. equity market, the two-regime optimal-allocation strategy improves Sharpe from 0.494 to 0.727 over 2004-2025, while the four-regime version improves Sharpe from 0.507 to 0.735 versus Dynamic Speed Momentum. Across 14 international markets, average Sharpe rises from 0.054 to 0.295 in the two-regime comparison and from 0.192 to 0.319 in the four-regime comparison. Across 18 diversified Kenneth French portfolio datasets, average Sharpe improves from 0.208 to 0.506 in the two-regime case and from 0.496 to 0.628 in the four-regime case, with estimated bear-regime weights typically close to zero rather than -1.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6376479>`__

Quantitative Evaluation of Volatility-Adaptive Trend-Following Models in Cryptocurrency Markets
------------------------------------------------------------------------------------------------

Ioannis Karassavidis, Lampros Kateris, and Maximos Ioannidis (SSRN, 2025) present a trend-following framework that adapts to volatility in high-frequency cryptocurrency markets, focusing on Bitcoin and Ethereum. The proposed system uses multi-horizon moving averages to detect trends, employs a multi-timeframe RSI filter to confirm momentum, and uses ATR scaling to manage risk based on current volatility, with trade exits combining ATR-based trailing stops and EMA slope reversal detection.

Our summary: this paper is notable for how closely its architecture maps to the kind of volatility-adaptive trend system that practitioners actually build. The combination of moving-average trend detection, RSI momentum confirmation, and ATR-based position sizing and exits is a design pattern that shows up repeatedly in production crypto trend-following systems. The paper evaluates these components quantitatively on BTC and ETH, addressing the extreme volatility, heavy-tailed return distributions, and structural inefficiencies that make crypto a natural but challenging test bed for momentum-based strategies.

Key metrics: the paper provides quantitative evaluation of the volatility-adaptive trend-following model on BTC and ETH, reporting performance across different configurations of the moving-average, RSI, and ATR components under realistic market conditions.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5821842>`__

Testing the Low-of-Day Stop Loss Rule in Crypto Trend-Following
----------------------------------------------------------------

Research Article #76 from Trading Research Hub. Tests whether observations from discretionary swing traders can be systematically validated and applied to crypto trend-following strategies. The author takes the concept of a low-of-day stop loss rule, commonly discussed by practitioners on social media, and subjects it to rigorous backtesting.

The article bridges the gap between discretionary trading observations and systematic strategy development, demonstrating how to take qualitative market insights from experienced traders and test them quantitatively. This approach of mining practitioner wisdom for testable hypotheses represents a practical research methodology for systematic traders.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-low-of-day-stop-loss-rule-research>`__.

How Relaxing Signal Selection Constraints Doubled Strategy Returns
------------------------------------------------------------------

Research Article #75 from Trading Research Hub. Examines whether a trend-following strategy's signal selection can be improved by relaxing allocation constraints. The author discovered that the strategy was only allocating capital to a small subset of available signals, despite the remaining signals being equally profitable.

The article investigates how widening signal selection criteria affects overall strategy returns, testing whether there is signal decay with lower constraints. The results show that this simple capital allocation improvement led to approximately double the returns, highlighting how portfolio construction decisions can matter as much as the underlying signal quality.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/how-a-simple-improvement-to-signal>`__.

A Filtering Method that Increased Crypto Trend-Following Win Rate to 60%
------------------------------------------------------------------------

Research Article #74 from Trading Research Hub. Presents a method to increase the win rate of binary trend-following strategies in crypto markets from the 30% range up to 55-60%. The approach is inspired by observations from quasi-systematic and discretionary traders whose ideas haven't been properly backtested in the academic literature.

The article demonstrates how combining real-time practitioner observations with systematic backtesting can produce meaningful strategy improvements. It tests a specific filtering method that significantly improves closed-trade win rates while maintaining the core trend-following approach, showing the value of bridging discretionary insights with quantitative validation.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/this-1-method-increased-crypto-trend>`__.

Applying Traditional Managed Futures Trend-Following to Crypto Markets
-----------------------------------------------------------------------

Research Article #70 from Trading Research Hub. Applies traditional trend-following methodologies, originally developed for commodities and futures markets, to cryptocurrency markets. The study examines whether the core principles that have driven managed futures returns for decades translate effectively to the unique characteristics of crypto assets.

The article tests established trend-following rules on crypto market data, evaluating their performance against benchmarks. It explores how the high volatility, 24/7 trading, and unique market microstructure of crypto markets affect the behavior of classic trend signals, providing insights for traders looking to adapt proven systematic approaches to digital assets.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/traditional-trend-following-in-crypto>`__.

The EWMAC Crypto Strategy: Continuous Trend Signals for Better Position Sizing
-------------------------------------------------------------------------------

Research Article #68 from Trading Research Hub. Implements the Exponentially Weighted Moving Average Crossover (EWMAC) strategy in cryptocurrency markets. EWMAC is a well-established trend-following signal used by systematic macro funds, which measures the difference between fast and slow exponential moving averages to generate continuous position signals.

The article tests EWMAC across crypto assets, demonstrating how this simple yet effective signal captures trending behavior. The continuous nature of EWMAC signals, as opposed to binary on/off signals, allows for more nuanced position sizing that scales with trend strength, potentially improving risk-adjusted returns compared to simpler crossover implementations.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/simple-signals-superior-returns-the>`__.

Combining Trend Signals with Volatility Targeting for 1,127% Return at 67% Less Risk
--------------------------------------------------------------------------------------

Research Article #62 from Trading Research Hub. Demonstrates a systematic trading approach that achieved 1,127% total return while reducing portfolio volatility by 67% compared to the underlying market. The article emphasizes the principle that exposures should be dictated by the trader's risk framework, not by market conditions.

The strategy combines trend-following signals with strict volatility targeting to capture crypto upside while dramatically limiting drawdowns. The article walks through the portfolio construction and risk management methodology that enables such asymmetric risk-return outcomes, showing how systematic risk controls can transform raw crypto exposure into a more investable return stream.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/1127-return-with-67-less-volatility>`__.

2024 Performance Review of a Live Systematic Crypto Trend-Following Portfolio
------------------------------------------------------------------------------

Research Article #56 from Trading Research Hub. An honest performance review of a systematic crypto trend-following portfolio through 2024, analyzing the real-world results of deploying quantitative strategies with actual capital. The article examines both the successes and challenges encountered during a year that included various market regimes.

The review provides transparency into the performance characteristics of systematic trend following in crypto, including drawdown periods, recovery behavior, and the psychological challenges of managing a live portfolio. It serves as a practical reference for how theoretical strategy research translates into real-world trading outcomes across different market conditions.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/heres-my-2024-trading-performance>`__.

Using Volume and Market Cap Rankings to Improve Crypto Trend Signal Selection
------------------------------------------------------------------------------

Research Article #55 from Trading Research Hub. Examines how market capitalization and dollar volume can be used as ranking features to improve crypto trend-following strategies. The study tests whether filtering or weighting trading signals based on these fundamental metrics leads to better execution efficiency and returns.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/crypto-trend-through-the-lens-of>`__.

Diagnosing and Fixing an Underperforming Trend Model
-----------------------------------------------------

Research Article #53 from Trading Research Hub. Documents the process of diagnosing and fixing an underperforming trend model that was generating less return than a simple buy-and-hold benchmark. The author walks through the investigative process of understanding why a systematically developed model was failing to capture available market returns.

The article provides a practical framework for debugging live trading strategies, including how to identify whether underperformance stems from signal quality, position sizing, execution costs, or portfolio construction issues. The diagnostic approach and eventual fix demonstrate the iterative nature of real-world systematic trading development.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/why-was-my-trend-model-underperforming>`__.

Finding the Most Effective Single-Rule Trend Signal for Crypto
--------------------------------------------------------------

Research Article #49 from Trading Research Hub. Explores single-rule trend-following systems to identify the most effective trend signal for cryptocurrency trading. The author, who has spent hundreds of hours backtesting and optimizing strategies, focuses on finding signals that maintain their edge beyond the backtest.

The article tests various trend indicators in isolation to understand their individual performance characteristics before combining them into more complex systems. This reductionist approach helps identify which core signals genuinely capture trending behavior in crypto markets versus those that merely appear profitable due to overfitting.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-best-crypto-trend-signal-research>`__.

Using Lower-Timeframe Exits to Improve Trend-Following Risk Management
----------------------------------------------------------------------

Research Article #47 from Trading Research Hub. Examines how incorporating multiple timeframes into trend-following rules affects strategy performance. Specifically, it tests whether exiting positions based on a lower timeframe signal while maintaining higher timeframe entries improves overall results.

The article uses the analogy of a farmer studying long-term weather patterns before making planting decisions to explain the logic of multi-timeframe analysis. The backtesting results show how combining higher timeframe trend detection with lower timeframe exit signals can improve trade timing and risk management in crypto trend-following strategies.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-47-multi-timeframe>`__.

Basic Trend Following
---------------------

A comprehensive primer on constructing a basic trend following program, shared freely with full transparency. The thread covers both the philosophy and exact implementation steps for building a systematic trend strategy that can be stacked on beta exposure.

The four-step framework includes: (1) Beta/Benchmark Selection, (2) Two-Speed Binary Trend signals, (3) Risk Parity allocation, and (4) Dynamic Leverage with Max Volatility Cap. The author argues that a basic trend program is one of the most defensible things an investor can do—intuitive, empirically backed, and suited to most investor psychology. The goal is to provide both a benchmark for measuring market strategy and an accessible portfolio solution for anyone with a brokerage account.

By Prometheus Macro (@aahan_prometheus).

`Read the thread <https://threadreaderapp.com/thread/2020234019108266368.html>`__

Testing the Turtle Trading System in Cryptocurrency Markets
-----------------------------------------------------------

Research Article #32 from Trading Research Hub. Backtests Richard Dennis's famous Turtle Trading system rules in cryptocurrency markets. The Turtle Trading strategy, which produced legendary returns in commodity futures during the 1980s, is based on Donchian Channel breakouts with specific position sizing and pyramiding rules.

The article implements the original Turtle Trading rules on crypto market data, evaluating how this classical trend-following methodology performs in the high-volatility, high-trending crypto environment. While the strategy rules are straightforward, the article notes the operational complexity involved in properly implementing the full system including the pyramiding and exit rules.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-32-turtle-trading>`__.

Does Adding a Short Book Improve Crypto Trend Following Returns?
----------------------------------------------------------------

Research Article #41 from Trading Research Hub. Examines the performance impact of adding short positions to a simple trend-following strategy in crypto markets. The study aims to determine whether the short side adds enough value to justify the additional exposure cost and complexity.

The article implements a long/short model with volatility targeting and tests whether the short book improves risk-adjusted returns compared to a long-only approach. The results provide data-driven guidance on whether crypto trend followers should invest the effort to incorporate short selling, considering the specific dynamics of perpetual futures markets.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-41-longshort-crypto>`__.

Volatility Targeting: Transforming a -70% Drawdown Strategy into 1,328% Returns
--------------------------------------------------------------------------------

Research Article #39 from Trading Research Hub. A follow-up addressing the -70% drawdown from the previous moving average crossover study by applying volatility targeting techniques. The article provides a practical, detailed walkthrough of how to reduce strategy volatility while maintaining robustness and improving risk-adjusted returns.

The article demonstrates different volatility target levels and their effect on the strategy's equity curve, showing how a moderate risk target can transform a strategy with unacceptable drawdowns into one with more manageable risk characteristics while still capturing 1,328% total returns. The techniques presented are broadly applicable to any systematic trading strategy.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-39-achieving-1328>`__.

Testing Moving Average Crossovers on a Multi-Asset Crypto Portfolio
-------------------------------------------------------------------

Research Article #38 from Trading Research Hub. Tests a simple moving average crossover strategy on a multi-asset crypto portfolio. The author, who deliberately avoids holding strong opinions about any particular approach, tests this fundamental trend-following signal across multiple cryptocurrencies.

The article provides a systematic evaluation of various crossover parameters, analyzing the strategy's performance characteristics including returns, drawdowns, and risk metrics. The honest analysis of both strengths and weaknesses, including significant drawdowns, sets up the follow-up article on volatility targeting improvements.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-38-crypto-moving>`__.

Do Breakouts of Strong Swings Work? Testing 40 Futures Markets
---------------------------------------------------------------

A quantitative study testing whether breakouts of swing highs and lows provide a tradable edge across 40 futures markets over 15 years of historical data. While many traders focus on fading support and resistance levels, the research finds that holding positions mechanically in the direction of the breakout — even for just a few hours — produces a statistically significant edge. The post presents the methodology, results across different asset classes, and discusses why trend continuation at swing points tends to outperform counter-trend approaches.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/do-breakouts-of-strong-swings-work-i-tested-40-futures-markets-and-the-data-is-clear/>`__.

$576K in My First 8 Months Shorting Small Caps, and the Subtle Mistake that Cut It in Half
------------------------------------------------------------------------------------------

An X article by trader Walter Ego (@ItsWalterEgo) drawing on his background of over 10 years as a professional poker player to explain how premature profit-taking — the trading equivalent of skipping "thin value bets" in poker — systematically degrades strategy returns. The core argument is that taking partial profits at fixed R-multiple targets (2:1, 3:1, etc.) truncates a strategy's return distribution at precisely the points where outsized gains compound most. In poker, GTO solvers revealed that checking back marginal hands instead of betting for thin value left significant money on the table; analogously, backtesting showed that early exit rules consistently reduced terminal returns across both short-selling and trend-following strategies, despite producing smoother-looking equity curves.

`Read the article <https://x.com/ItsWalterEgo/article/2024781759498358824>`__

.. _example-leverage-for-the-long-run-a-systematic-approach-to-managing:

Leverage for the Long Run - A Systematic Approach to Managing Risk and Magnifying Returns in Stocks
----------------------------------------------------------------------------------------------------

Using leverage to magnify performance is an idea that has enticed investors and traders throughout history. The critical question of when to employ leverage and when to reduce risk, though, is not often addressed. Michael A. Gayed, CFA and Charlie Bilello, CMT establish that volatility is the enemy of leverage and that streaks in performance tend to be beneficial to using margin. The conditions under which higher returns would be achieved from using leverage are low volatility environments that are more likely to experience consecutive positive returns. The paper finds that Moving Averages are an effective way to identify such environments in a systematic fashion. When the broad U.S. equity market is above its Moving Average, stocks tend to exhibit lower than average volatility going forward, higher daily average performance, and longer streaks of positive returns. When below its Moving Average, the opposite is true: volatility rises, average daily returns are lower, and streaks in positive returns become less frequent. The Leverage Rotation Strategy (LRS) — employ leverage when the market is above its Moving Average, rotate to Treasury bills when below — shows better absolute and risk-adjusted returns than both a comparable buy-and-hold unleveraged strategy and a constant leverage strategy. Results are robust across leverage amounts from 1.25x to 3x, Moving Average periods from 10-day to 200-day, and across multiple economic and financial market cycles. The paper won the 2016 Charles H. Dow Award from the CMT Association.

Our summary: the paper's core insight is that the Moving Average should be treated as a volatility regime indicator rather than a trend-following tool. Above the Moving Average, S&P 500 annualized volatility averages around 14.7%; below it, volatility spikes to 26.5% (data from October 1928 to October 2015). This volatility differential explains the "constant leverage trap" — when daily returns seesaw between positive and negative, daily re-leveraging is mathematically destructive, and the more leverage applied the worse the outcome. The LRS sidesteps this by concentrating leverage in the low-volatility, high-streak regimes identified by the Moving Average. Critically, the paper shows that 67-74% of the worst 1% of trading days since 1928 occurred while the market was already below its Moving Average, which reframes the indicator as a downside protection tool. The Moving Average timing strategy — even without any leverage — beats buy-and-hold on a risk-adjusted basis in 69% of rolling three-year periods, and the unleveraged 200-day timing strategy cuts maximum drawdown from -86.2% to -49.5%.

Data: S&P 500 Total Return Index (Gross Dividends) from Bloomberg, October 1928 to October 2015. Treasury bill data from the Ken French data library. No public code repository identified.

Key metrics: the unleveraged 200-day Moving Average timing strategy achieves an annual return of 10.9% versus 9.1% for buy-and-hold, with a Sharpe ratio of 0.60 versus 0.30, a Sortino ratio of 0.86 versus 0.43, maximum drawdown of -49.5% versus -86.2%, and annual alpha of 5.0%. The LRS using 2x leverage with the 200-day Moving Average delivers an annualised return of 19.1%, Sharpe of 0.51, Sortino of 0.90, maximum drawdown of -78.7%, and alpha of 10.8% — versus 13.7% annual return, Sharpe 0.27, and maximum drawdown -98.8% for constant 2x leverage. Growth of $10,000 from October 1928 to October 2015: buy-and-hold grows to $19 million; LRS 1.25x to $270 million; LRS 2x to $39 billion; LRS 3x to $9 trillion.

Mentioned by `@MatiasScalbi <https://x.com/MatiasScalbi>`__ in `this discussion <https://x.com/MatiasScalbi/status/2049285538096538017>`__.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2741701>`__

How to Manage an Intraday Trend Trade
--------------------------------------

Concretum Research examines how minor implementation details significantly impact trading strategy performance. The team tests an intraday trend-following system based on ATR band breakouts across four distinct exit mechanisms: Session Open, Session Midline, VWAP, and Parabolic SAR. Using the iShares Semiconductor ETF (SOXX) from January 2012 to May 2026, all configurations proved profitable with Sharpe ratios between 0.92-1.16, though exhibiting different risk-return tradeoffs.

Rather than selecting one exit policy, the authors recommend "ensembling" — allocating risk across all logically sound specifications. Annual Sharpe rankings rotate across years with no consistent winner, suggesting that superior performance in one metric often sacrifices performance in another. This approach embraces uncertainty about which configuration performs best going forward, avoiding fragile single-point choices and reducing potential decision points that could require future revision under market pressure.

By Concretum Research.

`Read the blog post <https://concretumgroup.substack.com/p/how-to-manage-an-intraday-trend-trade>`__

.. _example-demystifying-managed-futures:

Demystifying Managed Futures
-----------------------------

Hurst, Ooi, and Pedersen (AQR / NYU Stern, Journal of Investment Management, 2013) argue that the returns of Managed Futures funds and CTAs can be explained by simple, implementable time-series momentum (TSMOM) strategies. They build TSMOM strategies that go long a market when its excess return over the past 1, 3, or 12 months is positive, and short otherwise, sized so that each asset targets a constant ex-ante volatility of 40% (the diversified portfolio is then scaled to 10% portfolio volatility). The economic motivation rests on behavioural under-reaction to news (anchoring, the disposition effect, slow institutional information diffusion) followed by delayed over-reaction (herding, feedback trading, confirmation bias), with eventual long-horizon reversal beyond one year.

The empirical core of the paper regresses Managed Futures index and individual fund returns on the diversified TSMOM strategy and on the four asset-class TSMOM sub-strategies (commodities, equities, fixed income, currencies). TSMOM produces large R-squares and very significant loadings on Managed Futures returns. Crucially, while CTAs and Managed Futures indices show statistically significant positive alphas against passive stock/bond/commodity benchmarks, those alphas collapse to zero (and in many cases turn negative) once TSMOM is included as a factor — meaning the apparent skill of even the largest, most successful managers is well explained by mechanical trend following. The diversified TSMOM strategy itself also delivers low correlation to traditional assets and exhibits the well-known trend-following "smile": it earns its best returns in sustained bull and bear markets and underperforms in flat, choppy regimes.

Our summary: this is the canonical practitioner reference establishing trend following / time-series momentum as the dominant factor behind Managed Futures returns. It is the bridge between the more academic Moskowitz–Ooi–Pedersen (2012) time-series momentum paper and the practical CTA industry: weekly (rather than monthly) rebalancing, multiple lookback horizons combined in equal-risk fashion, and an explicit accounting of fees and transaction costs. The "alphas-to-zero" result is what makes the paper structurally important — it reframes Managed Futures from an opaque skill-based asset class into a transparent, replicable trend-following premium, and it underpins the subsequent risk-premia / alternative-beta marketing of CTAs by AQR and others. The behavioural mechanisms section is also one of the clearest practitioner writeups of why trends persist.

Data: a liquid global futures and forwards universe — 24 commodity futures, 9 equity index futures, 13 government bond futures, and currency forwards — over January 1985 to June 2012, plus Managed Futures benchmark indices (BTOP50, Credit Suisse Managed Futures Hedge Fund Index, etc.) and the five largest Managed Futures funds in the Lipper/TASS database as of mid-2012. No public source code is released with the paper; the methodology follows Moskowitz, Ooi, and Pedersen (2012) closely enough to be reproducible from the equations in the text.

Key metrics: the diversified TSMOM strategy achieves a gross Sharpe ratio of approximately 1.8 (1985–2012) with realised volatility close to its 10% target, and a near-zero correlation to the S&P 500 (-0.02), modest correlation to the Barclays US Aggregate (0.23) and to the S&P GSCI commodity index (0.05). The 12-month strategy is best, followed by the 3-month, with the 1-month strategy still posting a Sharpe of 1.3. Average pairwise correlation across single-asset strategies is below 0.1 for each trend horizon, driving strong diversification benefits. After applying a simulated 2-and-20 fee structure (averaging ~6% per year given the high gross Sharpe) and 1–4% per year in transaction costs, the net Sharpe ratio of the diversified TSMOM strategy is close to 1.0, comparable to top CTAs. Regressions of Managed Futures index and manager returns on the TSMOM sub-strategies produce R-squares between 0.36 and 0.64, with manager Sharpe ratios in the underlying data ranging between 0.27 and 0.88.

Caveats and reproducibility: the headline 1.8 gross Sharpe is not a deliverable live number. The 1/3/12-month lookback horizons were already published in Moskowitz–Ooi–Pedersen (2012) and the authors themselves note the strategy "benefits from some hindsight" in choosing them. The CTA comparison universe (five largest Lipper/TASS funds as of 06/2012) is survivor-selected, and the sample period 1985–2012 is the historical golden era for trend-following, ending before the long 2011–2019 trend drought. The transaction-cost model is proprietary to AQR and assumes weekly closing-price executions with no scale impact. No source code or replication package is released; the signal definition and vol estimator are fully specified in equations (1)–(5), but the continuous-futures roll methodology is not, and the Lipper/TASS manager analysis is not reproducible without a paid subscription. After-fee (2-and-20, ~6%/yr drag) and after-cost (1–4%/yr) net Sharpe falls to ~1.0; modern cost models such as Frazzini, Israel & Moskowitz (2018) `"Trading Costs" <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2333776>`__ would land somewhere between the gross 1.8 and the paper's 1.0. The structural finding — that TSMOM drives CTA alphas to zero — is robust and independently confirmed by Baltas & Kosowski's `"Demystifying Time-Series Momentum Strategies" <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2140091>`__, while AQR's own out-of-sample retrospective `"You Can't Always Trend When You Want" <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3487134>`__ (Babu, Hoffman, Levine, Ooi, Schroeder, Stamelos, 2020) reports a substantially lower live Sharpe and attributes the post-2012 underperformance to a low-trend market regime rather than to factor decay. The foundational academic parent is the :doc:`Time Series Momentum <./momentum>` entry covering Moskowitz, Ooi & Pedersen (2012).

By Brian Hurst, Yao Hua Ooi, and Lasse Heje Pedersen.

Mentioned by `@MatiasScalbi <https://x.com/MatiasScalbi>`__ in `this discussion <https://x.com/MatiasScalbi/status/2060491224503472178>`__.

`Read the paper <http://docs.lhpedersen.com/DemystifyingManagedFutures.pdf>`__

You Can't Always Trend When You Want
-------------------------------------

Babu, Hoffman, Levine, Ooi, Schroeder, and Stamelos (AQR, *Journal of Portfolio Management*, March 2020) is AQR's out-of-sample retrospective on trend following, written to explain why the strategy underperformed its long-term average after 2010. The authors develop a decomposition framework that splits trend-following Sharpe ratio into three drivers: (1) the magnitude of market moves (measured as the absolute risk-adjusted return of each asset in each year), (2) trend efficacy — the strategy's ability to translate a given market move into profits, captured by an intercept α̂ and slope β̂ in a regression of trend P&L on market move magnitude, and (3) the diversification benefit across markets, captured by a multiplier D that depends on the realised cross-asset correlation of trend P&L.

Applied to a hypothetical 1880–2018 TSMOM portfolio rebalanced monthly across 67 markets, the decomposition shows that recent underperformance is almost entirely explained by factor (1) — the size of global market moves has been unusually muted in the 2010–2018 decade — and not by factor (2) or (3). The fitted α̂ and β̂ for 2010–2018 are statistically similar to the long-run fit, meaning trend following continues to extract roughly the same risk-adjusted profit per unit of underlying market move. The realised diversification multiplier is also broadly in line with history, contradicting the popular narrative that correlations have risen permanently post-2008. The empirical distribution of absolute market moves over 2010–2018 sits visibly to the left of the long-run distribution: 563 observations in the recent decade fall disproportionately into the smaller-move bins versus the 3,841 observations from 1880–2009.

Our summary: this is the definitive AQR response to the post-2010 "is trend dead?" debate and the most important out-of-sample replication of `"Demystifying Managed Futures" <http://docs.lhpedersen.com/DemystifyingManagedFutures.pdf>`__. The Sharpe-ratio numbers it documents — most strikingly the SG Trend Index's 0.05 Sharpe over 2010–2018 versus 0.28 since index inception in 2000 — are exactly the live-deliverable gap that the Hurst–Ooi–Pedersen backtest does not capture. The paper's structural contribution is the three-factor decomposition framework itself, which provides a way to test whether trend's underperformance reflects factor decay (β̂ shifting down) versus regime (lower input volatility of underlying moves). The conclusion that it is regime, not decay, is reassuring for the long-term thesis but is itself debatable: a decomposition done by the asset manager whose business depends on the answer is informative but not independent. Independent replications such as `Baltas & Kosowski (2019) <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2140091>`__ also document the post-2008 underperformance but attribute more of it to rising cross-asset correlations than this paper does.

Data: monthly returns for 67 markets across four asset classes — 29 commodities, 11 equity indexes, 15 bond markets, and 12 currency pairs — using daily futures prices going back as far as 1877 (with futures prices from manual transcription of the "Annual Report of the Trade and Commerce of the Chicago Board of Trade" through 1951), and electronic datasets thereafter. The trend-following strategy itself follows Hurst, Ooi, and Pedersen (2017) with monthly rebalancing. No public source code or replication package is released; the dataset construction is AQR-proprietary, though appendix A documents the per-market data sources.

Key metrics: the SG Trend Index realised an annualised Sharpe ratio of 0.05 from January 2010 to December 2018, versus 0.28 from index inception in January 2000 to December 2018, and -19.7% drawdown from its April 2015 peak through end-2018. The hypothetical trend-following strategy is described net of estimated transaction costs and gross of fees throughout the paper. The α̂ and β̂ fits for 2010–2018 are statistically close to the 1880–2018 long-run fits, with most of the realised Sharpe gap explained by a leftward shift in the empirical distribution of |SR| (absolute risk-adjusted return) across the 563 asset-year observations in the recent decade versus the 3,841 observations from 1880–2009. The diversification multiplier D shows no statistically significant decline in the recent decade.

By Abhilash Babu, Brendan Hoffman, Ari Levine, Yao Hua Ooi, Sarah Schroeder, and Erik Stamelos.

`Read the paper <https://images.aqr.com/-/media/AQR/Documents/Journal-Articles/JPM-You-Cant-Always-Trend-When-You-Want.pdf>`__

.. _is-trend-still-your-friend-paper:

Is Trend Still Your Friend? A Microstructural Account of the Demise of Short-Term Trend-Following
-------------------------------------------------------------------------------------------------

Jutta G. Kurth, Zoltan Eisler, Adam Rej, and Jean-Philippe Bouchaud (Capital Fund Management, Imperial College London, Institut Louis Bachelier / École polytechnique, and Académie des Sciences) investigate why systematic short-term trend-following — profitable for at least two centuries — has ceased to deliver reliable returns since approximately 2009. Using a cross-section of roughly 100 liquid futures contracts spanning 1995–2025 together with an industry-representative CTA proxy, they document the break and characterise its dependence on signal speed and asset class. They evaluate four candidate explanations — capacity constraints, market electronification, a regime change in CTA-versus-order-flow interactions, and a microstructural mechanism — and find that the first three fail on grounds of timing, magnitude, or cross-sectional heterogeneity.

Our summary: the central empirical finding is that the cross-sectional variable separating degraded from surviving trends is the volatility-normalised tick size. Post-2008 trend PnL has collapsed on small-tick contracts across all signal horizons while remaining essentially intact on large-tick ones, a dichotomy that neither asset class nor liquidity reproduces. The authors interpret this through a self-fulfilling feedback loop they place at the heart of the trend anomaly itself: trend signals trigger directional trades whose market impact reinforces the very price moves that generated the signal, so both the profitability and the persistence of trend depend on trend followers being able to execute aggressively at reasonable cost. They argue the post-crisis transition to HFT-dominated market making — whose liquidity-withdrawal behaviour in front of predictable directional flow has sharply different consequences for sparse (small-tick) versus dense (large-tick) limit order books — has broken this loop on small-tick contracts, while large-tick contracts retain enough residual depth for it to keep operating. A complementary price-impact analysis shows that passive execution offers no escape, since it forfeits the self-reinforcement channel while incurring adverse opportunity costs.

Data and reproduction: the study uses roughly 100 liquid futures contracts over 1995–2025, an SG CTA Index series (courtesy of Société Générale Prime Services & Clearing) rebased over 2000–2025, and a liquidity-weighted CTA proxy rescaled to industry AUM from BarclayHedge at ~12% annualised risk. Two volatility-scaled portfolios are built from EWMA-crossover signals (EWM-τ-4τ, clipped at ±2σ): an equal-risk (Type 1) and a liquidity-weighted (Type 2) construction. The paper is an econophysics empirical study rather than a strategy release; no public code or data package is provided, though the signal and portfolio definitions are specified in full. Published on arXiv (2607.01550), submitted 2 July 2026.

Key metrics: this is a diagnostic study, so the headline numbers are Sharpe ratios by signal speed across the break rather than a live strategy track record. For EWM-τ-4τ signals, pre-break (1995–2009) Sharpes are monotonically decreasing in τ — 0.84 (τ=5), 0.83 (τ=10), 0.79 (τ=20), 0.70 (τ=50) — while post-break (2009–2025) the ordering reverses: the fastest signal collapses to 0.12 and the slowest still delivers 0.40 (standard errors ≈0.25). The five-year rolling Sharpe of a fast EWM-5-20 portfolio falls from a historical range of roughly 1.0–2.5 to a level statistically indistinguishable from zero after 2010. By sector, trend has effectively vanished for equity indices (IDX) and currencies (FXR) while yields (YLD) and commodities (CMD) show no appreciable degradation. The CTA industry is estimated at under 1% of futures volume (cross-sectional median daily participation ~0.9%), which the authors use to rule out a naive capacity-crowding explanation.

Mentioned by Jean-Philippe Bouchaud (Capital Fund Management and Académie des Sciences) in `this LinkedIn discussion <https://www.linkedin.com/posts/jean-philippe-bouchaud-bb08a15_is-short-trend-still-your-friend-microstructure-share-7479079220518793216-fx_d/>`__, where he summarises the central result as the volatility-normalised tick size distinguishing degraded from surviving trends, and frames it through a self-fulfilling impact loop broken by the post-crisis shift to HFT-dominated market making on small-tick contracts.

`Read the paper <https://arxiv.org/abs/2607.01550>`__

Is Trend Still Your Friend? — Quantpedia's Review of the Microstructural Trend-Following Study
----------------------------------------------------------------------------------------------

Quantpedia's research write-up of Kurth, Eisler, Rej and Bouchaud's paper :ref:`Is Trend Still Your Friend? A Microstructural Account of the Demise of Short-Term Trend-Following <is-trend-still-your-friend-paper>`, which is catalogued in full above. The post distils the paper's core argument for a practitioner audience: across roughly 100 liquid futures contracts over 1995–2025, the post-2008 collapse in trend-following performance is highly selective, and the decisive variable is not asset class, liquidity, electronification, or crowding but volatility-normalised tick size.

The review restates the paper's mechanism clearly. Trend-following is sustained by a self-reinforcing feedback loop — trend signals generate directional trading, that trading moves prices through market impact, the move strengthens the signal, and later trend followers pile in — so both the persistence of trends and the profitability of trading them depend on aggressive directional flow translating into meaningful price impact. Quantpedia summarises the authors' explanation for the breakdown: on small-tick contracts, where order books are dense and spreads tight, high-frequency market makers increasingly withdraw liquidity in front of predictable directional order flow, choking off the impact channel, while large-tick contracts retain enough residual depth for the loop to keep working. The takeaway for practitioners is that modern trend portfolios are governed by market microstructure rather than by traditional asset classifications, so tick-size regime — not sector or liquidity — is the axis on which surviving trend exposure should be selected. See the entry above for the full data description and Sharpe-by-signal-speed metrics.

By Quantpedia.

`Read the blog post <https://quantpedia.com/is-trend-still-your-friend-a-microstructural-account-of-the-demise-of-short-term-trend-following/>`__.

Momentum Turning Points
--------------------------

Christian L. Goulding, Campbell R. Harvey and Michele G. Mazzoleni (Journal of Financial Economics, 2023) use slow and fast time-series momentum signals to characterise four stock market cycles — Bull, Correction, Bear and Rebound — defined by whether the two signals agree. A turning point is a month in which the slow and fast signals disagree about direction, which is where trend strategies place their worst bets: slow signals react late, while fast signals fire on noise. The paper analyses momentum strategies of intermediate "speed", formed as fixed-proportion blends of the slow and fast strategies, and shows both analytically and empirically that a blend earns a higher Sharpe ratio than the average of its two constituents. It also derives a model-free decomposition of time-series momentum alpha into market timing and volatility timing, and studies dynamic strategies whose speed changes each month with the observed market state.

Our summary: this is multi-scale momentum reached without any transform, and it is the benchmark any wavelet or filter-based construction should be measured against — it isolates the same fast/slow tension using nothing but two lookback windows and a mixing parameter. Three results transfer directly to a scale-decomposition design. First, the blending gain is analytical, not an artefact of one sample: intermediate speeds beat the average of slow and fast because the two disagree most in exactly the Correction and Rebound states where realised volatility is high, so the combination is doing something a single horizon cannot. Second, the alpha decomposition shows that roughly two-thirds of time-series momentum alpha on the U.S. market over the recent 50-year period comes from market timing and one-third from volatility timing — meaning a trend signal is partly a volatility-management overlay in disguise, a point that connects this entry to the volatility-managed portfolio literature. Third, skewness shifts with speed in the same direction as the Sharpe ratio, so the blend improves the tail rather than trading return for tail risk. The authors also push back on the claim that time-series momentum profitability is mostly a static long tilt: despite positive average tilts, these portfolios need not have positive market betas, and innate volatility timing explains the gap.

Data and reproduction: the core evidence uses monthly U.S. excess value-weighted market returns (Mkt-RF) from the Kenneth French Data Library over an evaluation period of January 1969 to December 2018, with slow signals from trailing 12-month returns and fast signals from trailing 1-month returns, blended as w(a) = (1−a)·w_SLOW + a·w_FAST. Robustness extends to 20 international equity markets. All inputs are public and the signal construction is fully specified, so replication is straightforward; no code release is advertised.

Key metrics: over 1969–2018 the long-only market delivers 5.91% annualised at 15.64% volatility for a Sharpe of 0.38, while pure SLOW gives 6.46% at Sharpe 0.41 and pure FAST 5.30% at Sharpe 0.34. Every intermediate speed beats both endpoints — a = 1/4 reaches Sharpe 0.48 and the equal blend (a = 1/2) peaks at 0.51 with 11.60% volatility, well below either constituent. Annualised alphas rise monotonically with speed from 5.58% (t = 2.55) at a = 1/4 to 6.66% (t = 3.09) at FAST, with the strongest t-statistic at the equal blend (6.12%, t = 3.73). Tail behaviour improves in the middle of the range: maximum drawdown falls from −54.36% for the market and −43.43% for SLOW to −34.43% at the equal blend, and skewness turns from −0.43 (SLOW) to +0.02. The alpha split at the equal blend is 3.96% market timing versus 2.15% volatility timing. Across 20 international markets the intermediate-speed Sharpe exceeds the average of slow and fast uniformly, and the dynamic-speed strategy beats the best static speed in most countries.

`Read the paper <https://doi.org/10.1016/j.jfineco.2023.06.001>`__

.. _example-breaking-bad-trends:

Breaking Bad Trends
----------------------

Christian L. Goulding, Campbell R. Harvey and Michele G. Mazzoleni (Financial Analysts Journal, 2023) quantify how trend breaks — turning points in the trajectory of asset prices — damage trend-following returns, and argue that a rise in turning-point frequency helps explain the weak performance of trend strategies after the global financial crisis. Applying the dynamic speed methodology of their companion Journal of Financial Economics paper to a multi-asset futures universe, they define Bull, Correction, Bear and Rebound states per asset from the signs of slow and fast momentum signals, and blend fast and slow trend returns with state-dependent weights that exploit the return-forecasting properties of corrections and rebounds.

Our summary: where the companion paper makes the analytical case for blending horizons, this one supplies the practitioner evidence and an economic diagnosis of why static trend following decayed. The central empirical relationship is clean: as the number of turning points an asset experiences in a year rises, the distribution of that year's trend-following Sharpe ratios shifts down, and for assets with six or more turning points in a year the median return to static 12-month trend is already negative — at eight or more, the vast majority of returns are negative. The post-GFC expansion saw the turning-point distribution shift upward, which links the mechanism to the performance decline rather than merely correlating with it. Notably, the fix is not to trade faster: the authors are explicit that faster signals increase the tendency to place bad bets because they often reflect noise rather than a genuine turn. What works is state-dependent blending. The turnover figures deserve attention before adopting the design — dynamic trend runs materially higher turnover than static 12-month trend, though far below a 1-month signal, and the paper offsets this against higher average excess return, lower volatility and lower gross leverage.

Data and reproduction: the evaluation covers 43 futures assets across asset classes from January 1990 to December 2022, equally weighted within asset class, with returns scaled to 10% annualised volatility in the main figures (the summary statistics table reports unscaled results). Slow and fast signals use trailing 12-month and 1-month returns, and mixing parameters require a warm-up period of return history before January 1990. The asset list and state definitions are specified in the paper; no code or data release accompanies it.

Key metrics: over the full 1990–2022 sample the dynamic trend strategy earns 4.7% annualised excess return at 5.9% volatility for a Sharpe of 0.80, against 0.64 for static 12-month trend (4.2% at 6.5%), 0.59 for an average of 1-, 3- and 12-month signals, and 0.36 for static 1-month trend. Worst drawdown is −13.2% for dynamic versus −18.8% for static 12-month. The advantage holds in every subsample: Sharpe 1.20 versus 1.07 through the GFC (1990–2008), 0.22 versus 0.06 post-GFC (2009–2022), and 0.34 versus 0.03 in the post-GFC expansion (2009–2019), where static 1-month trend is outright negative at −0.14. The cost is turnover — 399% annualised for dynamic against 229% for static 12-month, though well under the 1135% of static 1-month — partly offset by lower average gross leverage (85% versus 100%). In the COVID year of 2020 dynamic trend returned −4.9% against −8.5% for static 12-month trend.

`Read the paper <https://doi.org/10.1080/0015198X.2023.2270084>`__

The Intraday Seasonality of Market Trends
-------------------------------------------

Concretum Research asks when, during the trading session, the S&P 500 is most likely to generate trend-following profits, and whether that pattern has changed over time. The study was prompted by readers reporting qualitatively that SPY seemed to trend less consistently during certain parts of the session, and it sets out to test that hypothesis empirically. Rather than relying on a single model — whose results could be driven by its own rules — the authors build an ensemble of six intraday trend-following models, all trading SPY, all similar to what they run in their own portfolios. The stated logic for the ensemble is that combining several models which capture intraday trend continuation in slightly different ways gives a better chance of isolating the underlying market behaviour rather than a model artefact. The article then constructs an ensemble portfolio to reduce model-specific noise, evaluates intraday seasonality over the full sample, and checks whether the pattern has shifted in recent years.

The framing places the work in the lineage of Toby Crabel, Linda Raschke, Larry Connors and Monroe Trout from the early 1990s, whose intuition was that a significant intraday move away from a reference price may reflect a genuine supply-demand imbalance. Concretum's stated contribution over that earlier work is empirical rigour: intraday rather than daily data, explicit position-management rules, realistic trading frequencies, and published Python code in many of their previous articles. The headline given in the free preview is that intraday trend-following profits **have not disappeared, but have weakened during certain parts of the trading session** — with the author's own framing being that this may prompt intraday trend traders to revisit position-management assumptions that worked well until 2023.

Our summary: the design choice worth borrowing is the ensemble-as-instrument. Using six models to measure a property of the market, rather than one model to make money, is the right way to separate "this strategy decayed" from "the market changed" — a distinction most decay post-mortems fail to make. The 2023 breakpoint is the claim to watch, since it would place the weakening after the period covered by most published intraday trend research. Note the caveat below on access: the specific model descriptions, the seasonality results by session segment, and the recent-years comparison are all behind the paywall, so the direction of the finding is recorded here but none of the supporting numbers are verified.

Access note: this post is marked "for paid subscribers" on Substack despite the announcement tweet describing it as available to all readers. This entry and the archived PDF cover the free preview only — everything from the section "An Ensemble of Models" onward, including the six model definitions and all results, was not readable.

Mentioned by Concretum Research (@ConcretumR) in `this discussion <https://x.com/ConcretumR/status/2085704768240959929>`__, where they describe intraday trend following as one of the most valuable strategies they run — largely orthogonal to traditional equity exposures, performing well in high-volatility environments, and simple from an execution and infrastructure perspective — while also being one of the hardest to monitor because it is particularly sensitive to changes in market structure. They note having observed weaknesses across several of their intraday trend models over the past few months, which is what prompted the study.

By Concretum Research.

`Read the blog post <https://concretumgroup.substack.com/p/the-intraday-seasonality-of-market>`__.

Testing Larry Williams' Volatility Expansion Strategy in Crypto
---------------------------------------------------------------

Research Article #40 from Trading Research Hub. Tests and improves upon Larry Williams' Volatility Expansion Strategy, a momentum-based approach that enters positions when price volatility expands beyond recent ranges. The study applies this classic trading methodology to cryptocurrency markets with systematic modifications.

The article goes beyond simple implementation to test various improvements to the original strategy, including different parameter settings and additional filters. The in-depth analysis demonstrates how a strategy concept from traditional markets can be adapted and enhanced for the unique characteristics of crypto trading.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-40-larry-williams>`__.

Day Trading Volatility Breakouts Systematically - All Rules Included
--------------------------------------------------------------------

A complete rule set for systematically day trading volatility breakouts. The post provides all the mechanical rules needed to trade intraday breakouts driven by volatility expansion, including entry triggers based on ATR-derived levels, position sizing, stop placement, and exit criteria. The approach is designed to be fully systematic with no discretionary decisions, making it suitable for automation.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/day-trading-volatility-breakouts-systematically-all-rules-included/>`__.

Market Open Trend Strategy: Long Only Nasdaq
--------------------------------------------

A simple yet effective intraday trend-following strategy for Nasdaq futures that captures upward market trends by entering at the 9:30 AM market open. The strategy uses two filters before entry: price must be above yesterday's open (momentum filter) and above VWAP anchored at the 18:00 session open. Position sizing is adaptive, scaled by distance to VWAP — the closer price is to VWAP, the larger the position. Exits occur either at market close (4:00 PM) or on a 5-minute close below VWAP, whichever comes first.

The 15-year NQ backtest with cost and slippage included shows robust performance. The author also presents a compounding variant using percentage-based sizing (33% to 100% of account) instead of fixed contracts, which dramatically improves returns through compounding gains. The post includes a discussion of potential overfitting concerns: whether trading only the long side constitutes overfitting even when both long and short are profitable, and whether delaying entry by 15 minutes to avoid opening volatility is a legitimate filter or curve-fitting.

Mentioned by Rob (@BostonRobTrades) in `this discussion <https://x.com/BostonRobTrades/status/2048141906102845655>`__.

`Read the post <https://x.com/BostonRobTrades/status/2048141906102845655>`__.

Trend-Following Trading Strategies and Financial Market Stability
-----------------------------------------------------------------

A talk at the ICML 2019 AI for Finance workshop by Michael Wellman of the University of Michigan Strategic Reasoning Group, presenting work with Erik Brinkman and Uday Rajan. It asks under what conditions a market shock is amplified when some agents follow trends.

The method is empirical game-theoretic analysis (EGTA): define a strategy space, simulate strategy profiles in an agent-based financial market, induce an empirical game from the simulation data and characterise behaviour at its equilibria. The trend follower is a simple technical strategy, called a high-frequency trend follower on the slides. It continually looks for monotonic trends in transaction prices, takes the best price in the direction of the trend and resubmits at a more extreme price, and withdraws if its order stays untransacted for a long period. Shocks are modelled as the exogenous insertion of a large sell order.

When agents observe the current fundamental value, the market stabilises quickly after a shock. When they observe it with noise, beliefs are influenced by prices and the shock has a more persistent effect. In that noisy-observation model, market frictions contribute to mispricing, and longer trends signal profit opportunities, so a trend-following strategy is present in equilibrium. Trend followers reduce mispricing during trends, but they crowd out the use of transaction price information and increase adverse selection. The slides report the fraction of agents using transaction information as 100% and 54% in the two runs without trend followers against 23% with them. Trend following also amplifies the magnitude of a shock while shortening its duration, which the speakers call representative of flash crashes, and it helps recovery as measured by RMSD. The effects on volatility and price discovery are small and flagged as possibly artifacts.

**Data and code.** Simulation only, with no market data. No code is linked on the slides.

**Key metrics.** The slides report market efficiency of 50.7% and 50.3% without trend followers against 40.6% with them. The maximum price difference after a shock reaches 4,194 with trend followers at 100 shock orders. Volatility is 1,071 and 1,055 without trend followers against 1,013 with them, and mispricing is 573 and 571 against 595. The slides give no returns or Sharpe ratios for the strategy.

By Michael Wellman, Erik Brinkman, Uday Rajan.

`Watch the presentation <https://slideslive.com/38917472/trendfollowing-trading-strategies-and-financial-market-stability>`__.

A Decade of Evidence of Trend Following Investing in Cryptocurrencies
---------------------------------------------------------------------

Cryptocurrency markets have many of the characteristics of 20th century commodities markets, making them an attractive candidate for trend following strategies. We present a decade of evidence from the infancy of bitcoin, showcasing the potential investor returns in cryptocurrency trend following, 255% walkforward annualised returns. We find that cryptocurrencies offer similar returns characteristics to commodities with similar risk-adjusted returns, and strong bear market diversification against traditional equities.

The paper tests moving-average crossover rules on hourly BTCUSD spot prices from Bitstamp, from September 2011 to December 2019, and runs the same tests on the daily S&P 500 for comparison. It uses three trend filters: simple (SMA), exponential (EMA) and double exponential (DEMA) moving averages. A buy signal fires when the short average crosses above the long average, and a sell signal fires on the opposite cross. Short and long windows range from 1 to 1,000 hours for bitcoin and 1 to 50 days for the S&P 500. Each backtest starts with 10,000 USD and buys or sells the maximum volume on each signal. Window pairs are chosen to maximise the Sharpe ratio. The walk-forward test uses the best pair from year Y to trade year Y+1. Fees, spread, slippage and market impact are all assumed to be negligible. The best-performing short windows are generally above 200 hours. The authors find no profitable intraday trend-following strategies for BTCUSD spot. The conclusion says that simple moving averages of about 10 and 40 days work consistently, with yearly Sharpe ratios of about 0.5 to 1.5 and only one losing year. The results section is less upbeat. It reports variable walk-forward Sharpe ratios below 1 for the 2015 to 2018 training slices, some of them negative, and finds "no predictable and attractive Sharpe ratios" from one-year training windows.

The paper does not measure skew or convexity. It also does not split strategy returns into up and down markets. The "bear market diversification" claim rests on the low correlation between bitcoin and US equities. The authors themselves note that the sample covers a long equity bull market with no prolonged recession. The 255% annualised figure compounds parameters fitted in-sample each year, with zero costs, over bitcoin's early growth period. It is best read as an upper bound. The extracted text is complete. The paper is only 8 pages long.

**Data and code.** BTCUSD spot trades from Bitstamp, downloaded from bitcoincharts and resampled to hourly bars from 13 September 2011 to 12 December 2019. That gives 72,299 rows, of which 5,835 were missing and forward-filled (the mean date of the missing rows is March 2012). Daily S&P 500 OHLC data comes from Yahoo! Finance for the same period. Code is published at https://github.com/Globe-Research/bittrends.

**Key metrics.** The combined walk-forward SMA return over 2011 to 2019 is 73,700%, or 255% annualised. These are the best full-period, in-sample results (Table 1): SMA with 141/781-hour windows has a Sharpe of 1.09 and a Sortino of 0.80. EMA with 721/951 hours has a Sharpe of 1.35 and a Sortino of 12.98. DEMA with 791/981 hours has a Sharpe of 1.32 and a Sortino of 2.21. For EMA and DEMA, the optimal short and long window sizes have a correlation above 0.65. Bitcoin and S&P 500 daily returns show a small negative correlation that is not statistically significant. A bottom-up estimate puts maximum strategy capacity at $323m. The paper does not report maximum drawdown, win rate or skew.

By Evans Rozario, Samuel Holt, James West, Shaun Ng.

`Read the paper <https://arxiv.org/abs/2009.12155>`__

Systematic Trend-Following with Adaptive Portfolio Construction: Enhancing Risk-Adjusted Alpha in Cryptocurrency Markets
------------------------------------------------------------------------------------------------------------------------

Cryptocurrency markets exhibit pronounced momentum effects and regime-dependent volatility, presenting both opportunities and challenges for systematic trading strategies. We propose AdaptiveTrend, a multi-component algorithmic trading framework that integrates high-frequency trend-following on 6-hour intervals with monthly adaptive portfolio construction and asymmetric long-short capital allocation. Our framework introduces three key innovations: (1) a dynamic trailing stop mechanism calibrated to intra-day volatility regimes, (2) a rolling Sharpe-ratio-based asset selection procedure with market-capitalization-aware filtering, and (3) a theoretically motivated asymmetric 70/30 long-short allocation scheme grounded in the empirical positive drift of crypto markets. Through extensive out-of-sample backtesting across 150+ cryptocurrency pairs over a 36-month evaluation window (2022–2024), AdaptiveTrend achieves an annualized Sharpe ratio of 2.41, a maximum drawdown of −12.7%, and a Calmar ratio of 3.18, significantly outperforming benchmark trend-following strategies (TSMOM, time-series momentum) and equal-weighted buy-and-hold portfolios. We further conduct rigorous robustness analyses including parameter sensitivity, transaction cost modeling, and regime-conditional performance decomposition, demonstrating the strategy's resilience across bull, bear, and sideways market conditions.

The strategy trades Binance perpetual swaps on 6-hour candles. An asset enters long when its rate of change over a lookback window L exceeds a threshold, and enters short when it falls below the negative threshold. Each position has an ATR trailing stop: the stop moves to the higher of its previous level and price minus α times ATR, and the position closes when price crosses it. On the first day of each month the universe is rebuilt in two stages. Long candidates are the top 15 assets by market cap, and short candidates are the bottom assets by market cap. The threshold, α and L are then grid-searched on the previous month for each candidate. An asset is kept only if its fitted Sharpe is at least 1.3 for longs or 1.7 for shorts. Capital is split 70% to the long leg and 30% to the short leg, equal-weighted within each leg. The authors justify the long tilt by the positive drift of crypto and by the cost of borrowing for shorts.

The paper motivates its design by crypto's positive skew in bull markets and heavy left tails in crashes, but it does not report the skew of its own returns. The regime split, based on the rolling 60-day BTC return, shows where the money comes from. Bull periods return 68.3% annualised with a Sharpe of 3.42. Bear periods return −4.2% with a Sharpe of −0.31, and the full −12.7% maximum drawdown falls in the bear regime. So the strategy is not crisis alpha. It is close to flat in falling markets, while buy-and-hold BTC lost up to 64.1%, and most of its profit comes from rising markets. The paper has some internal inconsistencies. The text says the trailing stop is the biggest contributor (Sharpe +0.73), yet its own ablation table shows a larger drop (Sharpe −1.07) when monthly re-optimisation is removed. The cumulative return chart runs to October 2025, past the stated December 2024 out-of-sample end. The trailing-stop rule is written out for longs only. The short leg is drawn from the smallest-cap assets, which the authors say limits capacity.

**Data and code.** 6-hour OHLCV bars for 150+ Binance Futures perpetual swaps from January 2021 to December 2024, with daily market-cap data from the CoinGecko API. 2021 is used for initial calibration and January 2022 to December 2024 (36 months) is out-of-sample. The cost model has a 4 bps taker fee, slippage that scales linearly with trade size relative to 5-minute volume, and 8-hour funding charges. Sharpe ratios assume a 4.5% risk-free rate. No code is released.

**Key metrics.** Out-of-sample (Table 1): AdaptiveTrend 70/30 returns 40.5% annualised at 16.8% volatility, with a Sharpe of 2.41, maximum drawdown of −12.7%, Calmar of 3.18 and Sortino of 3.62. The 50/50 variant gives a Sharpe of 2.12 and a drawdown of −14.3%. Vol-scaled TSMOM gives a Sharpe of 1.83 and a drawdown of −16.1%. TSMOM-1M gives 0.65 and −34.8%, and TSMOM-3M gives 0.54 and −38.2%. Equal-weight buy-and-hold gives 0.07 and −72.4%, and BTC buy-and-hold gives 0.17 and −64.1%. Results by regime (bull / sideways / bear): returns of 68.3% / 18.7% / −4.2%, Sharpe of 3.42 / 1.87 / −0.31, maximum drawdown of −7.1% / −9.4% / −12.7%, win rate of 54.2% / 47.8% / 41.3%, and average trade PnL of +1.82% / +0.63% / −0.21%. Ablation Sharpe (drawdown): 1.68 (−22.4%) without the trailing stop, 2.05 (−17.8%) without the market-cap filter, 1.92 (−19.1%) without Sharpe selection and 1.34 (−28.6%) with fixed parameters. Sharpe is 2.87, 2.41, 2.01 and 1.62 at 0, 4, 8 and 12 bps cost. By timeframe, Sharpe is 1.54 on H1, 2.08 on H4, 2.41 on H6, 2.18 on H8, 1.91 on H12 and 1.63 on D1. H6 makes 142 trades per month with 134% turnover. Block-bootstrap p-values are 0.024 against vol-scaled TSMOM and below 0.001 against the other benchmarks. Estimated capacity is about $5 to 10M for the short leg. The long leg is not liquidity-bound up to $50M.

By Duc Bui, Thanh Nguyen.

`Read the paper <https://arxiv.org/abs/2602.11708>`__

The Convexity of Trend Following
--------------------------------

Much has been made recently of crisis alpha or crisis risk offset. And, in particular, of using trend following as a hedge of future downside moves in, mostly, equity markets. We demonstrate that trend following is mechanically convex relative to the underlying upon which one is trending, but, that the overall convexity offered by CTAs is mitigated by implementation steps that improve risk and execution cost adjusted returns. Trend Following should primarily be viewed as a highly statistically significant strategy, while the existence of convexity, albeit weak, should be considered a bonus feature to an investment in Trend Following.

This CFM technical note from February 2018 is subtitled "Protecting your assets but perhaps not as much as you would like!". It is the non-technical companion to the CFM academic paper "Tail protection for long investors: Trend convexity at work". Start with a toy trend follower whose position equals the price change since a start date. Its total P&L is exactly half the squared cumulative move minus half the sum of squared daily moves. In other words, trend P&L is long-timescale variance minus short-timescale variance. With an EMA trend signal the same identity holds after smoothing. An EMA of P&L over τ/2 is proportional to τ times the squared EMA of returns, minus an EMA of squared daily returns. Plot smoothed trend P&L against the smoothed return of the underlying and you get a U-shaped parabola. That parabola appears even for a random walk with zero Sharpe, so the convexity is mechanical and does not depend on trends being profitable. The note also states that the strategy is positively skewed on the trend timescale. It loses more often than it gains, but its gains are larger than its losses. The protection only covers moves that persist over a period comparable to the trend timescale.

The second half shows how standard CTA practice weakens convexity to any single market, such as equities. Diversifying across many instruments blurs the parabola against the S&P 500, though a lower envelope of the original parabola remains. Some equity convexity also survives because bonds tend to rally when equities crash. Capping positions, taken to the extreme of trading only the sign of the trend, flattens the U into a V and trims fat tails. Smoothing the signal with a second EMA to save costs delays trades and blunts the response to sudden moves. Each of these steps improves risk-adjusted or cost-adjusted returns at the expense of convexity. For the SG CTA Index the note uses a trend timescale of about 6 months, taken from an earlier replication. A naive plot of monthly CTA returns against monthly S&P 500 returns shows almost no convexity. Measured at the right timescales, the convexity is clear. The note also compares trend with buying index puts, which it calls a systematically negative strategy. Its conclusion is to hold trend following for its robustness and treat the protection as a bonus.

**Data and code.** Simulated random walks, a synthetic 9-instrument universe of independent random walks, about 35 years of S&P 500 E-mini futures (Bloomberg ESA) and first generic Wheat futures (Bloomberg W 1), and monthly SG CTA Index returns. P&L in the charts is normalised to 1% daily volatility. No code is provided.

**Key metrics.** For SG CTA Index returns against the S&P 500, the parabolic fit has R² = 0.02 using raw monthly returns. It rises to R² = 0.18 with the EMA method at the best-fitting trend timescale of about 6 months. The earlier CFM trend replication of the SG CTA Index reached about 85% correlation. The SG CTA Index was up 13.1% in 2008. The note gives expected Sharpe ratios of 0.3 to 0.4 for equities. It reports no strategy returns, Sharpe ratios or drawdowns of its own.

By Capital Fund Management (CFM).

`Read the paper <https://www.cfm.com/wp-content/uploads/2022/12/266-2018-The-Convexity-of-trend-following.pdf>`__

Making Fat Right Tails Fatter with Trend Following... Most of the Time
----------------------------------------------------------------------

Our prior work has demonstrated the mechanically convex behaviour of trend following that many in the investment industry have enthusiastically embraced as a possible protector of asset portfolios. In this short paper we develop and explain the consequences of these ideas in terms of how this convexity leads to a positively skewed returning strategy, which in turn then becomes a performance chaser's nightmare – selling after prolonged periods of inevitable disappointing performance before missing the next, unpredictable acceleration in positive performance. We contrast this with the P&Ls of most other strategies and assets that are predominantly negatively skewed. This opposing return pattern lures investors into a false sense of security and is equally dangerous to performance chasers. We argue that trend following should form a core and stably allocated component alongside traditional assets in a diversified portfolio. Performance chasers: beware!

This November 2018 CFM technical note follows up "The Convexity of Trend Following". It opens with February 2018, when CTAs failed to protect investors in a sharp equity sell-off. The S&P 500 fell 8.7% over six trading days from 2 February. The authors argue that in a sudden jump a trend follower has a 50% chance of being on either side of the move. Even the fastest signals could not have reacted in time. Trend following protects against long, drawn-out bear markets, and equally against long bull markets, but not against instantaneous crashes. For this reason the note says trend should not be compared with buying options or treated as a substitute for them. It then argues that convexity and positive skew are "one and the same thing". A strategy with infrequent large gains and frequent small losses has a positively skewed return distribution. Most assets and risk premia strategies are the reverse. Being long equities, or short a variance swap, makes many small gains and suffers occasional large losses. Trend is described as having both a positive Sharpe ratio and positive skew, so the investor receives a premium and gets protection, though only statistically.

The key technical point is that skew depends on the measurement timescale. On a random walk, the skew of daily trend returns is exactly zero. The skew rises as returns are sampled weekly, fortnightly and monthly, and peaks near the trend timescale. The note shows this for trend timescales of 2 months, 6 months and 1 year. An investor can therefore choose the timescale on which skew is largest. The note jokes that this might be the allocator's own performance review period. On about 40 real futures, the daily skew of a 100-day trend has moved from positive to negative. The authors link this to the fading of short-term (few-day) autocorrelation rather than to crowding. A 3-day trend on the same pool was historically profitable before costs but loses money after realistic costs. The behavioural conclusion is that positive skew punishes performance chasers, who invest after strong runs and redeem during the long flat periods. The note therefore recommends a stable core allocation with no attempt at timing.

**Data and code.** Random-walk simulations (for example a 50-day EMA of the P&L of a 100-day EMA trend), monthly BarclayHedge CTA Index returns since 1980 (541 programs), the SG CTA Index (20 largest CTAs, daily since 2000), a pool of about 40 futures for the 3-day and 100-day trend examples, and the inverted VIX and the P&L of a short SPX variance swap as the negative-skew example. Skewness is measured with Pearson's second skewness coefficient. No code is provided.

**Key metrics.** In February 2018 the SG CTA Index fell 6.3% and the BarclayHedge CTA Index fell 3.7%, while the S&P 500 fell 3.9%. The S&P 500 lost 2.1% on 2 February and 4.1% on the following Monday, and 8.7% over six trading days. Trend-following assets saw average inflows of nearly 15% per year since 2000. For daily returns with autocorrelation C(u) = q^u, the skew of daily trend returns is 6q + O(q²), which is zero for a random walk. The skew results are shown only as charts, with no numerical values, and the note reports no strategy returns or Sharpe ratios.

By Capital Fund Management (CFM).

`Read the paper <https://www.cfm.com/making-fat-right-tails-fatter-with-trend-following-most-of-the-time/>`__

Tail Protection for Long Investors: Trend Convexity at Work
-----------------------------------------------------------

The performance of trend following strategies can be ascribed to the difference between long-term and short-term realized variance. We revisit this general result and show that it holds for various definitions of trend strategies. This explains the positive convexity of the aggregate performance of Commodity Trading Advisors (CTAs) which – when adequately measured – turns out to be much stronger than anticipated. We also highlight interesting connections with so-called Risk Parity portfolios. Finally, we propose a new portfolio of strangle options that provides a pure exposure to the long-term variance of the underlying, offering yet another viewpoint on the link between trend and volatility.

This is the academic paper behind the two CFM technical notes above. For a toy trend whose position is proportional to the price change since time 0, P&L over T days is exactly λ/2 times the squared T-day move minus λ/2 times the sum of squared daily moves. In expectation this is the gap between long-term and short-term volatility, so trend makes money when returns are autocorrelated and loses when they mean-revert. The authors then derive a new exact identity for a volatility-normalised EMA trend with timescale τ. Averaged over τ' ≈ τ/2, the conditional P&L is Υ(τ)(T² − 1), where T is the normalised past trend. That is a parabola, which means positive convexity. When the position is capped to the sign of the trend, the profile becomes a V, ``λτ(|T| − √(2/π))``. Softer caps such as tanh fall in between. Because T is roughly Gaussian, the P&L on the trend timescale follows a χ² distribution, which is positively skewed even when the trend has zero expected return. Daily skew is only 6q for small autocorrelation q, and zero for a random walk. The paper is explicit about the limits of the hedge. A 6 to 9 month trend system rebalanced weekly cannot protect against a crash that lasts a few days, or against moves shorter than its rebalancing interval.

Empirically, the HFRI hedge fund composite shows a concave relationship with the S&P 500, meaning negative convexity: hedge funds do worse when volatility is high. Naive monthly plots of BTOP 50 and SG CTA returns against the S&P 500 show almost no convexity. A surrogate CTA runs an equal-risk 180-day EMA trend on 20 liquid futures, net of assumed costs and fees. It tracks the SG CTA Index with a correlation above 80% and a Sharpe ratio very close to the index's. Plotted at the right timescales (τ = 180, τ' ≈ 90), SG CTA returns show clear convexity against S&P 500 trends. Diversification reduces convexity against any single asset. However, the authors prove that diversified trend P&L is bounded below by a parabola in the trend of an equal-risk "risk parity" portfolio of the same assets. On that basis they argue trend is a hedge for risk parity or diversified stock-and-bond holders. Finally, an infinite, equally weighted strip of strangles pays exactly the same long-term variance as the toy trend. The strangles pay implied variance up front, while the trend pays realised short-term variance. A straddle protects better against a single-day shock, where trend is flat on average. However, long-volatility portfolios lost money over the previous two decades, apart from 2008. The paper concludes that trend is the cheaper hedge.

**Data and code.** For the single-asset illustration, rolled S&P 500 futures from January 1983 to October 2015, scaled to 1% daily P&L volatility. For the CTA replicator, 20 futures from January 2000 to October 2015: WTI, gold, copper and soybeans; the S&P 500, EuroStoxx 50, FTSE 100 and Nikkei 225; EUR, JPY, GBP, AUD and CHF against the USD; Euribor, Eurodollar and Short Sterling; and US 10Y, Bund, Gilt and JGB. Benchmarks are the SG CTA, Barclays BTOP 50 and HFRI Fund Weighted Composite indices, and the J.P. Morgan risk parity index. Volatility is normalised with a 10-day EMA (γ = 1.05). The replicator assumes 2% flat transaction costs, a 1% management fee, a 20% incentive fee, and the S&P/BGCantor 3-6 Month T-Bill index as the risk-free rate. Full derivations are in the appendix. No code is released.

**Key metrics.** Monthly CTA returns against the S&P 500 give a quadratic fit of R² = 0.02 for both the BTOP 50 and the SG CTA Index. With trend-matched averaging, the SG CTA Index gives R² = 0.18. The correlation between the replicator and the SG CTA Index peaks broadly around τ = 180 days, at above 80%. The equal-risk long-only proxy has an 89% correlation with the J.P. Morgan risk parity index. All diversified CTA points lie above the parabola predicted for trend on that portfolio. The paper cites CTA industry assets of about USD 300bn. It gives no numerical Sharpe ratio, return or drawdown figures for the replicator.

By Tung-Lam Dao, Trung-Tu Nguyen, Cyril Deremble, Yves Lempérière, Jean-Philippe Bouchaud, Marc Potters.

`Read the paper <https://arxiv.org/abs/1607.02410>`__

The Effectiveness of Technical Trading Rules in Cryptocurrency Markets
----------------------------------------------------------------------

We analyse various technical trading rules in the form of the moving average-oscillator and trading range break-out strategies to specifically test resistance and support levels and their trading performance using high-frequency Bitcoin returns. Overall, our results provide significant support for the moving average strategies. In particular, variable-length moving average rule performs the best with buy signals generating higher returns than sell signals.

The paper applies the classic Brock, Lakonishok and LeBaron (1992) tests to one-minute BTC/USD prices. It tests three rule families. The variable-length moving average (VMA) rule compares a short simple moving average of 1, 2, 5 or 10 minutes with a long one of 5 to 200 minutes. Every minute is classed as a buy when the short average is above the long one and as a sell when it is below. Each pair is run with no band and with a 1% band, which gives 48 tests. The fixed-length moving average (FMA) rule only looks at crossovers and records the return over the next 10 to 1,440 minutes, which gives 480 tests. The trading range breakout (TRB) rule buys when the price breaks above the high of the previous n minutes and sells when it breaks below the low, with n from 10 to 1,440 minutes and the same holding period, which gives 20 tests. Mean buy and sell returns are tested against the unconditional mean with a Bonferroni-adjusted 0.1% significance level. There is no bootstrap, no out-of-sample period and no transaction costs. The authors say liquidity and trading costs still need to be studied.

The paper covers Bitcoin only. VMA works in-sample: 43 of 48 buy-sell spreads are significant, a 1% band widens the spread, and the best results come from 1- and 2-minute short averages. FMA mostly fails, with negative or insignificant spreads in most of the 480 tests. TRB goes the wrong way for a trend follower. For holding periods up to 3 hours, returns after upside breakouts are lower than after downside breakouts, so short-term breakouts tend to reverse. Only at 720 and 1,440 minutes does the spread turn positive, and it is not significant there. "Buy signals beat sell signals" is a test of the buy-minus-sell spread, not a split of long versus short profit. In VMA, sell minutes are about as negative as buy minutes are positive, so the signal is roughly symmetric and a short side would earn about as much as the long side before costs. The paper does not compare long-only with long-short trading. Raw one-minute returns are strongly positively skewed, but the paper does not measure the skew or convexity of strategy returns and does not split results into up and down markets. Two cautions apply. First, the paper does not state clearly whether the return of a buy minute is measured after the signal or over the same minute that triggers it. With a 1-minute "short average", which is just the price, a 1% band means the price has just jumped, and 94% of those buy minutes are positive. The large banded figures should be read with this in mind. Second, the claim that technical trading earns "100 to 10,000 times" buy-and-hold compares mean returns per signal with the unconditional one-minute mean, not compounded strategy returns.

**Data and code.** One-minute USD close prices for Bitcoin on the Bitfinex exchange, bought from the Kaiko digital asset store. The sample runs from 1 January 2014 to 25 June 2018, which is 2,341,440 minutes. Minutes with no trade take the last traded price. Returns are log returns. This copy is the accepted manuscript from the Dublin City University repository. No code is released.

**Key metrics.** One-minute Bitcoin returns have a mean of 0.000195%, a standard deviation of 0.145%, a maximum of 46%, a minimum of −21.687%, skewness of 12.385 and kurtosis of 5,159.15. VMA (48 tests): 43 buy-sell spreads are significant. The average spread is 0.0224% with no band and 0.2637% with a 1% band. Mean buy returns are significantly positive in 46 tests and mean sell returns significantly negative in 42 tests. The average buy return is 0.072% and the average sell return is −0.071%. The share of positive buy returns ranges from 33% to 94%, and of positive sell returns from 7% to 48%. The best rule, (1, 5, 1% band), has 2,253 buy signals with a mean buy return of 1.0384%, a mean sell return of −1.0114% and a spread of 2.0498%. With a 10-minute short average and a 1% band, the spread is −0.0478% for the 20-minute long average and between 0.0000% and 0.0015% (not significant) for the others. FMA (480 tests): 87 spreads are positive and only 21 are significant at 5%. The average spread is −0.0428% with no band and −0.0135% with a band. TRB (20 tests): 4 spreads are positive and 1 is significant. Of the 16 negative spreads, 11 are significant. The average spread is −0.1245%. It is 0.0138% with no band and −0.2627% with a 1% band. The paper reports no Sharpe ratios, drawdowns or break-even costs.

By Shaen Corbet, Veysel Eraslan, Brian Lucey, Ahmet Sensoy.

`Read the paper <https://doi.org/10.1016/j.frl.2019.04.027>`__

Technical Trading and Cryptocurrencies
--------------------------------------

This paper carries out a comprehensive examination of technical trading rules in cryptocurrency markets, using data from two Bitcoin markets and three other popular cryptocurrencies. We employ almost 15,000 technical trading rules from the main five classes of technical trading rules and find significant predictability and profitability for each class of technical trading rule in each cryptocurrency. We find that the breakeven transaction costs are substantially higher than those typically found in cryptocurrency markets. To safeguard against data-snooping, we implement a number of multiple hypothesis procedures which confirms our findings that technical trading rules do offer significant predictive power and profitability to investors. We also show that the technical trading rules offer substantially higher risk-adjusted returns than the simple buy-and-hold strategy, showing protection against lengthy and severe drawdowns associated with cryptocurrency markets. However there is no predictability for Bitcoin in the out-of-sample period, although predictability remains in other cryptocurrency markets.

The paper follows Hsu, Taylor and Wang (2016) and tests 14,919 daily rules in five families. Moving average rules (7,980 variants) compare the price with one average, or a short average with a long one, using windows of 2 to 200 days. One variant uses three averages and takes a third of the position when two agree. Filter rules buy after a given rise from the most recent low and sell after a given fall from the most recent high. Support-resistance rules trade breaks of the prior high or low. Oscillator rules use the RSI as a contrarian signal. Channel breakout rules trade breaks out of a narrow price channel. Variants add bands of 0% to 5%, require the signal to hold for 1 to 5 days, and in some cases hold for a fixed 3 or 5 days. The position is +1, −1 or 0, and cash earns nothing. The series are two Bitcoin prices (the CoinDesk index and Bitstamp), Litecoin, Ripple and Ethereum, all up to 31 December 2017. Each rule gets a stationary bootstrap p-value from 1,000 resamples. These are then corrected for multiple testing with the Bonferroni, Holm, Benjamini-Hochberg and Benjamini-Yekutieli methods. Returns are gross. Costs are handled through break-even costs, which are compared with an estimated Bitcoin cost of about 50 basis points from Lintilhac and Tourin (2017). For the out-of-sample test, the best in-sample rule for each series is run over January to June 2018, a falling market.

In-sample, every rule family has significant positive average returns on every series. Filter and channel breakout rules do best, and support-resistance rules do worst. The two Bitcoin series give almost the same results. For Bitcoin, about 27% to 34% of rules stay significant after the strictest corrections. Average break-even costs for Bitcoin are 50 to 66 basis points for moving average, filter and channel breakout rules. However, only about 23% to 36% of rules in each family clear 50 basis points, so most rules would not survive costs of that size, and support-resistance rules almost never do. Only about 5% to 6% of Bitcoin rules beat buy-and-hold on return, while about a third beat it on Sortino and Calmar ratios. Out-of-sample, the best Bitcoin rule (a channel breakout rule with a fixed holding period on both series) loses money on both Bitcoin series. The best rules on Litecoin, Ripple and Ethereum stay positive. The authors suggest Bitcoin, as the most watched and liquid coin, is the most efficient. Profit comes from the long side. Average buy-signal returns are positive and significant for every family and coin. Average sell-signal returns are close to zero or slightly negative, and fewer than 1% of rules have a significant sell return. The average rule return is roughly the buy return plus the sell return, so the short side adds nothing. All five series have positively skewed daily returns. The paper does not measure the skew or convexity of strategy returns, and it does not report maximum drawdowns, although it says the higher Sortino and Calmar ratios show protection from drawdowns. The reported annualised returns are about 19 times (the square root of 365) the daily mean, not 365 times. For example, a daily mean of 0.40% is reported as 7.72% a year. Treat the annualised figures as scaled averages, not compounded returns.

**Data and code.** Daily prices to 31 December 2017. The CoinDesk Bitcoin price index starts 18 July 2010 (2,735 observations). The Bitstamp Bitcoin price starts 1 December 2012 (2,217 observations). Litecoin (from 28 April 2013, 1,710 observations), Ripple (from 4 August 2013, 1,624 observations) and Ethereum (from 7 August 2015, 877 observations) come from CoinMarketCap. Weekends and holidays are included. The out-of-sample period is the first six months of 2018. Simple returns are used. The risk-free rate comes from the Kenneth French data library. The paper is open access. No code is released.

**Key metrics.** Average annualised return by family for CoinDesk: moving average 7.72%, filter 10.24%, support-resistance 3.33%, oscillator 7.34% and channel breakout 10.11%. For Bitstamp: 5.82%, 7.97%, 2.63%, 5.07% and 7.89%. The highest family average is 16.45% for Ethereum filter rules. CoinDesk annualised Sharpe ratios by family are 0.03 to 0.10, annualised Sortino ratios 1.66 to 3.11, and Calmar ratios 1.28 to 3.91. The best single rule earns 13.42% a year on CoinDesk and 10.88% on Bitstamp (both channel breakout), and 22.15% on Ethereum (filter). Average break-even costs for CoinDesk are 54.86, 66.41, 11.42, 44.60 and 61.00 basis points for moving average, filter, support-resistance, oscillator and channel breakout rules. For Bitstamp they are 50.40, 57.51, 11.89, 38.74 and 54.12 basis points. Across all series they range from 7.88 (Litecoin support-resistance) to 147.56 (Ethereum filter). The share of rules with break-even costs above 50 basis points is 30.18% to 36.06% for CoinDesk and 22.79% to 28.15% for Bitstamp, excluding support-resistance (0.00% and 0.95%). Share of rules significant at 5% after Bonferroni, Benjamini-Hochberg and no correction: CoinDesk 33.61%, 50.41% and 57.65%; Bitstamp 27.11%, 46.28% and 58.64%; Litecoin 23.26%, 31.84% and 53.23%; Ripple 20.35%, 27.96% and 27.96%; Ethereum 23.37%, 32.68% and 32.68%. Fewer than 1% of rules have a significant sell return on any series. Share of rules beating buy-and-hold: on return, 6.12% for CoinDesk and 4.96% for Bitstamp; on Sortino, 32.83% and 32.14%; on Calmar, 28.58% and 32.72%. Out-of-sample in the first half of 2018 (annualised return, Sharpe, Sortino): CoinDesk −0.0010, −0.0502, −0.3470; Bitstamp −0.0091, −0.0641, −0.0553; Litecoin 0.0775, 1.3553, 2.1900; Ripple 0.0546, 0.7380, 1.2162; Ethereum 0.0631, 1.1900, 1.8500.

By Robert Hudson, Andrew Urquhart.

`Read the paper <https://link.springer.com/article/10.1007/s10479-019-03357-1>`__

Design and analysis of momentum trading strategies
--------------------------------------------------

We give a complete description of the third-moment (skewness) characteristics of both linear and nonlinear momentum trading strategies, the latter being understood as transformations of a normalised moving-average filter (EMA). We explain in detail why the skewness is generally positive and has a term structure. This paper is a synthesis of two papers published by the author in RISK in 2012, with some updates and comments.

The paper separates the skewness of a :term:`trend-following` strategy from its expected return. Positions are a function of an :term:`EMA` momentum signal built from volatility-normalised returns and are divided by volatility. Most of the analysis assumes these normalised returns are independent, with zero mean and zero skew, so the strategy earns nothing on average. Even so, the trading returns of any pure momentum strategy, one whose signal weights on past returns are all positive, are positively skewed. The reason is that momentum runs bigger positions after it has already made money. Skewness is therefore a product of the strategy's design, and positive skew does not imply positive expected return: expected return depends on whether markets actually trend, which the author calls a subjective belief about the future. Skewness has a term structure. It is zero for one-day returns because market returns are symmetric. It rises to a peak at a holding horizon close to the signal's lookback and then decays as the inverse square root of the horizon. Closed-form results are derived by residue calculus for a single EMA (price minus its EMA) and a two-EMA crossover. A hybrid of fast counter-trend and slow trend components keeps positive long-run skew only under a simple linear condition on the two weights, which can be used as a constraint in optimisation. Section 3 writes the trading return of a linear strategy as a sum of quadratic bets on returns. A positively skewed strategy holds a few large long-dated :term:`positive convexity` bets and many small short-dated :term:`negative convexity` bets, which matches Dao et al. and explains why trend suffers in whipsaw markets. In continuous time, the price-minus-EMA signal has infinite path length and so infinite turnover, while a two-EMA crossover does not. Under a turnover-minimising criterion, an EMA of the price minus a double EMA is the optimal filter.

Section 4 turns the normalised signal into a position through a nonlinear "activation function". Sections 4.2 to 4.4 compare three shapes. The sigmoid saturates and caps the position at strong signals. The reverting sigmoid cuts the position back towards zero at very strong signals, on the view that extreme trends are overbought or oversold. The double step ignores signals inside a dead zone and otherwise takes a fixed position of plus or minus one. Any capping lowers skewness, and reverting lowers it further. A reverting sigmoid that is too aggressive turns skewness negative, trades against the trend over much of its range and adds turnover when the trend fades. The common binary bet, a plus or minus one position on the sign of the signal, has zero skewness. It trades full size when no trend exists, so it loses money quickly in trendless markets. A dead zone restores positive skew. Expected return is tested empirically by maximising the average Sharpe ratio across futures contracts and EMA speeds, using the same activation function for all. The Sharpe surface is flat across most shapes, so skewness is used to choose among them. The recommended designs are the double step with a dead zone of about 0.6 and a sigmoid mix with a mild reverting component. Optimising for the best historical Sharpe can still pick a design that misses a key trend: the reverting sigmoid scores better on average but fails to capture the late-2014 oil sell-off. The author suggests a response that is zero inside a dead zone, rises smoothly to a peak and then falls slowly to a level above zero. The paper also criticises CTA fees, arguing that trend following is simple and the SG CTA Index easy to replicate.

**Data and code.** Mostly theory, assuming independent volatility-normalised returns with zero mean and zero skew. The skewness term structure is checked on Bloomberg front-month CHFUSD and S&P 500 futures (SF1, SP1), rolled 10 days before expiry, from 1 January 1990 to 31 December 2009. Volatility is a 20-day EMA of squared price changes and the signal is an EMA crossover with 20- and 40-day periods. The Sharpe ratio tests use an unspecified set of futures on stocks, bonds, FX and commodities with typically 20 or more years of history and EMA crossover pairs such as 5/10 and 10/20 days. The Sharpe ratios are averages over contracts and speeds, not a portfolio, and do not include :term:`transaction costs <transaction cost>`. The oil example uses an EMA crossover with 10- and 20-day periods over about ten years to 2020. No code is released, but the closed-form formulas are enough to recompute the theoretical skewness curves.

**Key metrics.** With zero expected return, the peak skewness of a price-minus-EMA strategy is about 2.1 to 2.4, reached at a holding period of about 1.1 times the EMA length, after which it decays as the inverse square root of the horizon. For an EMA crossover the peak is about 2.1, reached at about 1.7 times the sum of the two EMA lengths. On CHFUSD and S&P 500 futures, the measured skewness of trading returns follows the theoretical curve, against market-return skewness of about 0.0 and −0.2. At 100 to 200 day horizons, the Sharpe ratio of those returns (not annualised) is about 0.2 and skewness about 2, so the probability of a positive return is about 0.45, which matches the data. A hybrid of 5/10-day counter-trend and 20/40-day trend crossovers needs a fast weight plus 1.476 times the slow weight to be positive for positive long-run skew. The reverting sigmoid stays positively skewed only up to a width parameter of about 1.3. With a double step, the average Sharpe is flat for dead zones below 0.6 and drops for wider ones, while skewness keeps rising with the width. In the sigmoid-mix grid, measured on 100-day returns, average Sharpe ratios range from 0.37 to 0.48 and skewness from −0.23 to 1.77. The top Sharpe of 0.48 comes with skewness of 0.34 to 0.80, and the pure reverting sigmoid's skewness turns negative at λ of 1.5 and above. The highlighted mix (reverting weight 0.71, sigmoid weight 0.30, λ 0.75) gives a Sharpe of about 0.47 with a skewness of about 0.80. No annual returns, drawdowns or win rates are reported.

By Richard J. Martin.

`Read the paper <https://arxiv.org/abs/2101.01006>`__

Intraday Breakout Details That Matter: Exits, Slippage and 0DTE Options
-----------------------------------------------------------------------

A follow-up to the CrackingMarkets live intraday volatility breakout system. Positions are entered when price breaks a level set at the daily open plus or minus a multiple of ATR, only in conditions where a strong trend day is more likely, with a small initial stop. The article tests three practical details that decide whether the edge survives live trading: how to exit, how to enter when slippage grows with position size, and whether the same breakout can be traded with 0DTE (same-day expiry) index options instead of ETFs and futures.

The baseline exit, one trade per market per day held until the initial stop or the close, is the most robust, because the few strong trend days pay for the many small losses. Commissions already eat about 10% of gross profit in the author's live trading. Tight trailing stops are sensitive to their parameters and cut off those trend days, so the author prefers a delayed trail: start trailing only after +2R of open profit, then trail about 1R behind the best price. It earns slightly less than the fixed exit but is easier to hold with real money. For entries, a delayed limit order is compared with the standard stop entry: wait for a one-minute close beyond the level, then work a limit at that close, repriced each minute. At 0.75 ticks of slippage per side the stop entry wins, but at 2 ticks the two are equal, so limit entries become worthwhile as size grows. The same delayed-limit logic is then applied to buying in-the-money 0DTE calls and puts held to the close. Premium caps the loss without a stop, convexity pays on trend days and the capital needed is only a few hundred dollars per contract. The 0DTE version broadly tracks the ETF version since November 2022. The author plans to split risk roughly 50/50 between ETFs and micro futures with the 2R delayed trail, and 0DTE options with a fixed hold to the close.

Data and code: the exit and entry tests use 1-minute data on NQ, ES and MBT (micro Bitcoin) futures from 2016 to mid-2026 at 1% risk per trade, with fees and slippage. The 0DTE test uses SPY and QQQ options from November 2022, with consolidated option prices, measured slippage, $1 per contract per side fees, and $1,500 per trade. A live Interactive Brokers account trading a simpler market-order 0DTE version is shown as a screenshot. The code is not published, and the updated IBKR tools are reserved for the author's paid implementation programme.

Key metrics (NQ + ES + MBT portfolio, 1,433 trades, fees and slippage included):

- Fixed stop-or-close exit: total return +1,285%, CAGR 28.5%, max drawdown 13.5%, Sharpe 1.53, profit factor 1.49, win rate 52.2%.
- Trailing after +2R: +1,092%, CAGR 26.7%, max drawdown 12.9%, Sharpe 1.58, profit factor 1.45, win rate 53.1%.
- Trailing after +1R: +706%, CAGR 22.0%, max drawdown 14.0%, Sharpe 1.45.
- Immediate trailing: +1,064%, CAGR 26.4%, max drawdown 11.7%, Sharpe 1.80, profit factor 1.60. It has the best Sharpe but is the most parameter-sensitive, so the author treats it as less robust.
- Stop vs delayed limit entry with the 2R trail: Sharpe 1.58 vs 1.47 at 0.75 ticks of slippage per side, and 1.31 vs 1.33 at 2 ticks.
- SPY + QQQ from November 2022, at $1,500 per trade and not compounded: cumulative P&L of roughly $110,000 for the ETFs and $93,000 for 0DTE options after slippage.

Mentioned by Petr Podhajsky in `this LinkedIn post <https://www.linkedin.com/posts/petr-podhajsky_if-you-trade-intraday-breakouts-in-the-s-share-7532102957933404160-GaNP/>`__, which compares the breakout traded with ETFs against the same breakout traded with out-of-the-money options. He backtests the options leg with bid/ask data and limit orders, matching how his live automation places orders, and says the convexity shows up on strong trend days, with much larger winners and less capital needed. A commenter replies that such days are rare, and that the price is exposure to outliers and a slow grinding loss from mid-2024 on, adding that equity systems often fail when moved to options.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/intraday-breakout-details-that-matter-exits-slippage-and-0dte-options/>`__.

One Net or Fifteen
------------------

Pedma makes the case for turning a single-signal trend model into a multi-signal continuous model. The analogy is a fisherman choosing between one small net and many nets and boats to harvest a known effect. The article covers converting one of the author's live crypto trend models into a blend of continuous signals selected by information coefficient (IC).

The specific signals are kept proprietary. The focus is on the long-term robustness of the method, including the hedge it gives against construction risk, which the author says nobody quantifies. Full content is for paid subscribers.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/one-net-or-fifteen>`__.

Testing a 2.41 Sharpe Trend Following Strategy — From Paper to Backtest
-----------------------------------------------------------------------

Pedma tries to replicate a trend-following strategy from an academic paper that claims a Sharpe ratio of 2.41, asking how a trend model could reach such a figure. The paper trades intraday while the author's infrastructure rebalances daily. The article therefore starts from the simplest daily implementation with binary signals and iterates from there.

The post documents the gap between paper results and a practitioner's backtest, and the author says the final iteration gives quite decent results. Full results are for paid subscribers.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/testing-a-241-sharpe-trend-following>`__.

Trading Rob Carver's EWMAC in Crypto
------------------------------------

dima (@dima_quant) tests Rob Carver's EWMAC (exponentially weighted :term:`moving average` crossover) :term:`trend-following` rule on crypto. Bitcoin spot is tested over 14 years, and the 909 Binance USDT :term:`perpetual futures <perpetual future>` from January 2020 to October 2026 are tested with delisted contracts kept in and 2.74 million actual :term:`funding rate` payments. The rules were fixed in advance and 2026 was held out untouched. EWMAC subtracts a slow exponential moving average from a fast one, divides by recent price volatility, scales the result so a typical forecast is 10, and caps it at ±20. The author tests Carver's six futures speeds (2/8 to 64/256 days, each slow window four times the fast one), an extra-fast 1/4, all six combined (Canonical 6), and a medium subset of 4/16, 8/32 and 16/64 (Medium 3). The post asks four questions. Does EWMAC beat plain volatility targeting on Bitcoin? Do the textbook speeds survive fees and funding on altcoin perps? Does a dollar-neutral version fix altcoins? Does EWMAC add anything to Carver's breakout rule?

On Bitcoin spot, the framework works. Volatility targeting on its own adds no Sharpe (0.84 versus 0.84 for :term:`buy and hold`). Continuous EWMAC Medium 3 reaches a Sharpe of 1.32 in 2018-2025, at 5 basis points per side and the same 25% annual risk. It halves the equal-risk drawdown to -20.4% from -40.6%, beats a 200-day moving average (0.96) and a binary 8/32 crossover (1.21), and keeps strong positive skew (weekly +2.80 against +0.30). The ordering holds on 2013-2017 Bitstamp data (2.59 against 1.81). In the 2026 holdout, Bitcoin fell 32.3% while EWMAC stayed mostly in cash and finished +2.4% (Sharpe 0.22). The same long-only rule on BTC perps paid 4.7% a year in funding, so use spot. On altcoin perps the textbook breaks at both ends. Carver's "speed limit" correctly rejects the fast 1/4 and 2/8 rules on costs. The slow 32/128 and 64/256 rules lose money even before fees, because altcoin cycles turn faster than a 256-day average can follow. Long/short books end up net short 60% of the time and get run over in rallies. The raw signal points the right way on the 50 most liquid coins (+28.6 basis points a day, top minus bottom quintile) and the wrong way on the 50 least liquid (-10.6). Fading the illiquid coins does not survive costs. No time-series Top 50 portfolio clears the author's bar of a 0.50 Sharpe. A dollar-neutral cross-sectional version first looks strong (0.93 in-sample, 0.87 in 2026). It falls apart under stress tests. Most of the 2026 result is +14.9% a year of funding earned from short squeezes on the long leg. Dropping five coins halves the in-sample Sharpe. Switching from a volume-ranked to a market-cap-ranked universe cuts 2026 to +0.02. The :term:`deflated Sharpe ratio <Deflated Sharpe ratio>` is 0.60, well below 0.95. Finally, EWMAC and Carver's breakout rule are almost the same trade, with a daily correlation of 0.97 on Bitcoin and 0.98 on Top 50 altcoins. Combining them adds nothing measurable.

For a systematic crypto trader, the useful takeaways are these. Medium-speed continuous trend following on Bitcoin spot is robust across three separate periods, and the gain over buy-and-hold comes from the trend rule, not from volatility scaling. Speeds tuned for futures do not transfer to altcoins. Altcoin trend books that look good often hide funding carry from squeezes and a few lucky coins. The post is also a good example of testing a result before trusting it: split the P&L into price and funding, drop the top names, change the universe and deflate for the number of variants. Method details: 60-day dollar volume ranks the universe and all scaling uses past data only. The author checked for look-ahead by scrambling all data after June 2024 and confirming earlier forecasts did not change. Weights are inverse-volatility, capped at 10% per coin and 100% gross. Altcoin costs are 15 basis points per side plus funding, stress-tested at 30 basis points and with a one-day delay. May 2021 to December 2025 is in-sample. The start date matters a lot for altcoins: a binary 8/32 long-only book has a Sharpe of 0.77 from January 2021 but 0.34 from May 2021. Carver's execution buffer cuts turnover from 9.0x to 6.8x a year with a small Sharpe gain. No code is published.

The author announced the post in `this X thread <https://x.com/dima_quant/status/2130435564352516389>`__: "A 1.32 Sharpe Bitcoin trend strategy that halved drawdowns (and stayed positive in 2026)".

By dima (@dima_quant).

`Read the blog post <https://dimaquant.substack.com/p/trading-rob-carvers-ewmac-in-crypto>`__.

Backtesting the VWAP "Holy Grail" Day-Trading Strategy on Nasdaq Futures After Costs
------------------------------------------------------------------------------------

An X thread by Ggwp (@rackscrypto_) that retests the intraday VWAP rule from Carlo Zarattini and Andrew Aziz's SSRN paper `Volume Weighted Average Price (VWAP) The Holy Grail for Day Trading Systems <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4631351>`__ (2023). The rules are simple. On 1-minute bars from 09:30 to 16:00 New York time, anchor VWAP at the open. Go long when a bar closes above VWAP and short when it closes below, flipping on every cross. Close everything at 16:00, with no stop and no target. The author paid $10 for eight years of CME Nasdaq-100 futures (NQ) 1-minute data and backtested the rule from 2019 to 2026. The conclusion: "before costs it's great. then I added the spread".

Our summary: before costs, the rule returns about +28% a year (+224% cumulative, 1x leverage, not compounded) with a -14% :term:`maximum drawdown <Maximum Drawdown>`, close to the paper's picture. It trades about 16 times a day with a median hold of 3 minutes. The average trade earns only 0.68 basis points before costs. Costs of 0.75 index points per round trip (about 0.55 basis points a trade) take almost all of that. Over 32,951 trades they add up to 181% of capital, leaving +42% cumulative (about +5% a year) with a -34% drawdown. The win rate is low (17.5% before costs, 16.6% after) and the average win is 5.3 times the average loss, as usual for a trend-following flip rule that pays for many small whipsaws. The edge also faded after the paper came out in late 2023: after costs it made about +12% a year before publication and -5% a year after. By year, after costs: 2019 -28%, 2020 +35%, 2021 +21%, 2022 +30%, 2023 -11%, 2024 +5%, 2025 +1%, 2026 -11%. Longs made +49% after costs and shorts -6%, so the net result is mostly a long bias in a rising Nasdaq. For an intraday trader, the lessons are the usual ones for high-turnover rules. Compare the average gross edge per trade with the round-trip cost before anything else; at 0.68 against 0.55 basis points, there is almost no margin for slippage. Published intraday anomalies tend to decay after publication. Caveats: the thread does not say how futures are rolled or how VWAP is built from futures volume. Costs are one flat figure with no extra slippage, and returns are simple sums at 1x notional. The data vendor and code are not given.

By Ggwp (`@rackscrypto_ <https://x.com/rackscrypto_>`__).

`Read the thread <https://x.com/rackscrypto_/status/2130357102254358584>`__.

Trading Room Intraday Breakout: An Open ± ATR Volatility Breakout Strategy
--------------------------------------------------------------------------

A Czech-language article by Petr Podhajský, a full-time systematic trader for over 20 years who runs the Finančník.cz Trading Room, describing an intraday volatility breakout strategy developed with its members during 2024. The rules are simple. After the market opens, set volatility bands at the open price plus and minus the average true range (ATR). On days when a filter signals a higher chance of a trending day, trade the first break of either band. Exit at a small :term:`stop loss` or at the end of the session. The system is intended for stock indices, precious metals, energy and crypto, traded through ETFs, CFDs, futures or 0DTE options. The author has traded it live since April 2024 and, as he wrote on X in December 2026, has not tuned it since.

Our summary: the article is mostly a guide for paying Trading Room members. The full rules, the trend-day filter and the code (TradeStation scripts and open Python autotraders for Darwinex Zero, Interactive Brokers futures and ETFs, and 0DTE options) are only available to subscribers, so the public article does not give enough to replicate the strategy. It is still useful for its process. The edge was searched for from scratch in a public forum thread, first tested on crude oil, gold, the Russell 2000, S&P 500, Nasdaq 100 and Dow Jones, and judged by how it fits a portfolio rather than by its stand-alone results. The author's philosophy is to combine simple, deliberately unoptimised systems that work as a whole. He calls intraday strategies the hardest level of the portfolio to build and run, but values them because they do well in high-volatility periods, when slower and beta strategies struggle. He suggests beginners start with simple "smart beta" strategies, test the intraday system on Darwinex Zero without their own capital, then backtest it themselves in TradeStation before trading it live. A trailing stop was added in late 2024 and compared with fixed stops in backtests at 1% risk per trade. In the X post, the author writes that intraday trading can make money but needs patience. His chart shows separate long and short breakout curves on a backtest from 2021, where the short side made more. Caveats: the live results are the author's own and are not independently audited, the filter is not disclosed, and the article promotes a paid service.

Key metrics reported by the author: live trading at Interactive Brokers from April 2024, 584 trades to 28 June 2026, Sharpe ratio 1.43, annualised return about 38.9%, maximum drawdown -12.1%, annualised volatility about 20%. A separate 0DTE options account was up 108% since launch as of 18 December 2026. The chart in the X post shows a combined account growing from $20,000 at the start of 2021 to about $53,000 by December 2026, with backtested and live periods not clearly separated.

Mentioned by `Petr Podhajský (@financnik) <https://x.com/financnik>`__ in `this discussion <https://x.com/financnik/status/2133881471136088234>`__, who writes that his intraday volatility breakout had a good day and the combined equity curve is at a new high: "I often hear that you can't make money day trading. My experience is different, but it takes quite a lot of patience." The article and post are in Czech; the summary above is our translation.

By Petr Podhajský (Finančník.cz).

`Read the article <https://www.financnik.cz/clanky/zakulisni-orientace/intradenni-breakout/>`__.

Systematic Futures: 2026 Paper-Trading Run
------------------------------------------

Lucas Joly publishes the daily results of a diversified :term:`futures <Futures>` portfolio built for an MSc thesis at INSEEC. It is a paper portfolio, not real money: 63 markets, a $100 million starting balance, orders decided at the close and filled at the next open. The strategy code, every trade and the daily profit and loss are public, so the record can be checked line by line.

Our summary: the value here is the public record after publication, more than the strategy itself. The portfolio splits its forecast equally between four signals with long histories in the literature:

- **Trend**: half :term:`moving average` crossovers at three speeds (16/64, 32/128 and 64/256 days), half a ranking of markets by 256-day return.
- **Carry**: the roll yield between the front and next contract.
- **Skew**: favours markets whose past-year returns are negatively skewed, meaning prone to sudden falls.
- **Volatility of volatility**: how unstable a market's volatility is, with the direction set by the 64-day price trend.

Positions are sized to a 20% annual volatility target and cut when volatility or drawdown rises. In practice the portfolio runs at about half that risk.

Key metrics:

- **Backtest, 1990 to 2026**: :term:`Sharpe` ratio 0.97, or 0.78 after the author's correction for 118 tested variants. Annual return 15.5%, :term:`maximum drawdown <Maximum Drawdown>` 21.6%.
- **2026 paper trading, to 21 December**: +22.3% including about 4 points of interest on cash, Sharpe ratio 1.78, maximum drawdown -5.6%. The S&P 500 returned +7.8% over the same period on the site's figures.
- **Where the money came from**: oil and gas, and currencies, made about half of the gross profit. Agricultural markets lost the most.

Does the edge fade once the rules are public? It is too early to say. The repository opened on 30 August 2026, so the results before that date were published after the fact. From the site's daily data, we calculate +8.7% from 2 January to 28 August and +12.5% from then to 21 December. The signal and portfolio code has not changed since the day the repository opened. That shows no decay so far, but 81 trading days prove little either way.

Our caveats:

- "Zero fitted parameters" is generous. The volatility-of-volatility direction rule was removed, then restored after tests showed how much it helped, and its 64-day window was the best of those tested.
- The README reports a weaker result for January to May 2026, with a -4.3% drawdown over "145 trading days". The site shows 102 sessions and a -1.9% drawdown for the same dates. We found no explanation for the difference.
- Trading costs are a fixed estimate per contract and ignore market impact.

Code: the `GitHub repository <https://github.com/Lucas-Joly-GH/trends-research>`__ (Python and C++, MIT licence) has the strategy, 45 separately tested signals and the thesis in English. The price data is proprietary and not included, so the backtest cannot be rerun as is.

Mentioned by `Pavel Kycek (@PKycek) <https://x.com/PKycek>`__ of Robuxio in `this discussion <https://x.com/PKycek/status/2135719068602708264>`__, who explains why some published strategies last longer than others. Pavel describes the portfolio as trend, carry and skew, leaving out the fourth signal, and separates two kinds of return:

- **Risk premia**. Carry and skew pay for taking crash risk, and trend comes from people underreacting and then herding. These "survive longer, and they decline more slowly. But they still decline."
- **Market inefficiencies**, such as :term:`statistical arbitrage <Statistical arbitrage>` and very short-term trading. Publishing hurts these much more, and they are often used up before they are shared.

Pavel cites `McLean and Pontiff (2016) <https://doi.org/10.1111/jofi.12365>`__, who found that returns of published stock anomalies drop about 58% after publication, and guesses that AI will widen the gap: it finds inefficiencies faster, "but it can't make anyone want to hold crash risk." The post replies to `Peter of Cracking Markets (@SystematicPeter) <https://x.com/SystematicPeter/status/2135398466306367621>`__, who shared the results to see what happens to an equity curve once all the rules are on GitHub.

By Lucas Joly.

`Read more <https://lucas-joly-gh.github.io/trends-research/index.html>`__.

USDJPY Bollinger Band Breakouts: 15-Year Backtest
-------------------------------------------------

An X post by Roberto Danilo Riccio (@RobertoDRiccio) with complete entry and exit rules for a long-only :term:`breakout <Breakout trading>` strategy on the USD/JPY exchange rate, and a :term:`backtest` from January 2010 to early 2026. The post reports a 270% return with a 14.31% :term:`maximum drawdown <Maximum Drawdown>`. In the replies, another trader rebuilds the strategy, gets similar results for the same years, and finds that it lost money from 2002 to 2009. The post has no title; the heading here is ours.

**Strategy rules**

1. Use 15-minute bars and trade the long side only.
2. Buy when a bar closes above the upper :term:`Bollinger band <Bollinger bands>` (190 bars, 2 standard deviations) and above the 140-day simple :term:`moving average <Moving average>`.
3. Exit when a bar closes below the middle band, which is the 190-bar average, or about two trading days of prices.
4. Set the :term:`position size <Position sizing>` from the 14-day :term:`Average True Range <Average True Range (ATR)>`, so that positions are smaller when the market is volatile. The post does not give the risk per trade.

Our summary: this is a simple :term:`trend-following` system. It waits for an unusually strong move in the direction of the long-term trend and holds until the move fades. Most trades lose, and the profit comes from winners that are on average 2.3 times as large as the losers. The equity curve shows this clearly: long flat stretches are interrupted by a few sharp jumps.

**Key metrics**

- 604 trades, about 38 a year
- Win rate 43.54%, profit factor 1.74. These agree with the stated 2.3 ratio of average win to average loss
- Return +269.90%, or about 8.5% a year by our calculation
- Maximum equity drawdown 14.31%
- :term:`Sharpe` ratio 2.56 as shown on the chart, which we would not rely on. A return of 8.5% a year with a Sharpe of 2.56 implies yearly volatility of only about 3.3%, which is hard to reconcile with a 14% drawdown. The post does not say how it was calculated

**Insights from the discussion**

- **The result can be approximately reproduced.** `Rules Before Data (@RulesBeforeData) <https://x.com/RulesBeforeData/status/2138348287954387150>`__ rebuilt the rules on separate data and got 671 trades and a profit factor of 1.52 since 2010, while having to guess the sizing and costs. This suggests that the rules are described honestly, but with a thinner margin than the post shows.
- **It failed on earlier data.** The same rebuild gives a profit factor of 0.92 for 2002 to 2009, which is a loss. This is the most useful information in the thread, because those years played no part in the design.
- **How the rules were developed.** The author `replies <https://x.com/RobertoDRiccio/status/2138349955727134898>`__ that 2010 to 2017 was the :term:`in-sample <In-sample testing>` period and everything later was :term:`out-of-sample <Out-of-sample testing>`. The original post does not mention this split. Reading the chart, the account roughly doubled after 2017, so the later years were no weaker than the design period.
- **Whether old data matters.** The author considers 15 years enough because markets have changed. Rules Before Data answers that the losing years show what can happen if those conditions return. Both points are fair: old data may not describe today's market, but it does show how the strategy fails.
- **Replace rather than perfect.** The author `argues <https://x.com/RobertoDRiccio/status/2138357549288092099>`__ that strategies surviving every :term:`market regime <Market regime>` are very rare, so it is better to monitor each one and replace it when it leaves its expected range. This only works if the limits are fixed before trading starts, and the thread does not give them.
- **Why this pair.** Bakytzhan A. (@aigelovB) calls USD/JPY one of the best pairs for breakouts. The author agrees, for forex, because it is directional enough. Neither offers data for other pairs.

Our reading of the 2002 to 2009 result: a long-only rule depends on the direction of the market. USD/JPY fell overall during those years, and rose strongly overall from 2010 to 2024. The long-only choice therefore suited the test period, and part of the profit may come from the yen's decline rather than from the breakout signal. Testing the mirrored short rule and other currency pairs, and comparing with simply holding USD/JPY above its 140-day average, would help to separate the two.

Our caveats:

- The post does not say whether spread, commission, slippage or overnight :term:`swap <Swap>` payments are included. Swaps matter here, because positions can be held for days and the interest rate difference between the dollar and the yen changed greatly over the period.
- The gains are uneven. On the chart, the account was roughly flat from 2017 to late 2019, and much of the total profit came between 2020 and 2022.
- The unusual settings, 190 bars and 140 days, look like the result of :term:`optimisation <Overfitting>`. The post does not show how nearby values perform or how many were tried.
- The rebuild was reported in a reply without code, data or an equity curve. We have not run either version ourselves.

By Roberto Danilo Riccio (`@RobertoDRiccio <https://x.com/RobertoDRiccio>`__), December 30, 2026.

`Read the post <https://x.com/RobertoDRiccio/status/2138291310003978318>`__.

Adaptive Trend Quality and Dynamic Pyramiding
---------------------------------------------

This working paper asks whether the path of a rising market adds information beyond its total return. The author proposes a six-factor trend-quality score and rules for adjusting :term:`pyramiding <Pyramiding>` as trend quality changes. The appendix tests a narrower question on BTC spot using path-efficiency regressions and rolling comparisons of equal, discretionary and ridge-fitted score weights.

The controlled regression estimates a change of −1.66 basis points in next-day return per 0.1 increase in path efficiency across 901 upward events. Its 95% confidence interval is [−24.84, 21.52] basis points. Over 815 scoring opportunities, the equal-weight filter averaged +1.43 basis points per opportunity after costs, counting skipped trades as zero. Ridge weights averaged −2.88, a paired difference of −4.31 basis points whose interval also spans zero. Cross-asset selection and dynamic add-on sizing remain open questions.

The appendix uses Binance BTCUSDT spot hourly data from 2021 through 2025 and assumes a 20-basis-point round trip on filled notional. The report provides the features, rolling training schedule, fixed-spacing entry and exit rules, and return attribution needed to reimplement the BTC tests. The repository publishes the specification in Markdown.

By 贤二 (Xian’er, @dominolu), December 2026. The heading is an English translation.

`Read the paper <https://github.com/dominolu/quant-research/blob/main/strategies/STR-001/report.md>`__

Three-Timeframe Trend Selection and Trading at Structural Boundaries
--------------------------------------------------------------------

This working paper combines a daily trend filter, four-hour support and resistance, and an hourly entry trigger. A long trade can trigger on a touch, a close back above support, or consecutive closes above it. The entry must still offer a net reward of at least twice the planned risk. Waiting for confirmation can use up the price room to the target.

At a 20-basis-point round-trip cost, the combined confirmation rule filled 13 trades, averaging −0.809R, where 1R is planned risk. Direct entry on touch filled 15 trades and averaged −0.605R. In a separate paired comparison across all 76 frozen windows, including zero returns for skipped trades, confirmation improved the point estimate by +0.0337R per window. The week-clustered interval of [−0.0217R, +0.0924R] includes zero.

The replay uses 43,810 hourly Binance BTCUSDT spot records from 2021 through 2025. All 13 confirmation fills occurred between 2023 and 2025. The report specifies the timestamp, trigger, cost and exit rules for reimplementation. Its realised performance figures cover spot longs, while the short and cross-asset rules are proposals.

By 贤二 (Xian’er, @dominolu), December 2026. The heading is an English translation.

`Read the paper <https://github.com/dominolu/quant-research/blob/main/strategies/STR-002/report.md>`__

Replicate Me If You Can: How to Clone Institutional Trend Following Funds
-------------------------------------------------------------------------

Concretum Research shows how to imitate large :term:`trend-following` funds using only their published daily returns. These funds are often called CTAs, short for commodity trading advisors. The method is *top-down* replication: a regression works out which :term:`futures` positions would best explain the funds' recent returns, and the replica then holds those positions. The alternative, *bottom-up* replication, tries to rebuild a manager's trading rules, as the authors did in `You Can Trade (Almost) Like Mulvaney <https://concretumgroup.substack.com/p/you-can-trade-almost-like-mulvaney>`__. The approach draws on `In Pursuit of Trend-Following Beta: The Promise and Pitfalls of Replication <https://www.pm-research.com/content/iijaltinv/27/4/22>`__ by Braun, Hoffstein and Jablecki (2024).

The article is partly paywalled. The public part, summarised here, covers the idea, the results and the number of markets needed. The full technical description, and the improvements over plain regression, are for paid subscribers.

**How it works**

1. **Choose a target.** An equal-weighted basket of four large trend-following mutual funds, with almost $8 billion under management together. They charge an average of 1.42% a year and no performance fee, so their daily returns can be used without adjustment.
2. **Choose the markets.** 40 futures: 11 equity indices, 10 interest rate contracts, 9 currencies and 10 commodities.
3. **Infer positions.** Each day, regress the target's recent returns on the returns of the futures. The coefficients are the positions to hold next. Ordinary least squares is the starting point.
4. **Trade with limits.** Orders are filled one day late, and a position is adjusted only when it is more than 25% away from its target. Costs are $10 per contract, covering commissions, fees and slippage. Spare cash earns the US federal funds rate.

Our summary: individual trend funds differ widely, but a group of them mostly shares a few large positions, so a simple model can follow the group without knowing anyone's rules. The attraction is the fee. The replica earned about what the funds would have earned before management fees. Because positions are estimated from past returns, a replica always reacts late to changes, and it follows the group in bad periods as well as good ones.

**Key metrics**, November 2014 to December 2026:

- **Replica, after trading costs**: 5.6% a year, volatility 8.5%, :term:`Sharpe` ratio 0.68, :term:`maximum drawdown <Maximum Drawdown>` -13.0%
- **Target funds, before fees**: 5.7% a year, volatility 9.4%, Sharpe 0.64, maximum drawdown -18.2%
- **Target funds, as published**: 4.3% a year, volatility 9.4%, Sharpe 0.49, maximum drawdown -21.1%
- **Similarity to the published funds**: daily correlation 0.80, :term:`beta` 0.73 and :term:`tracking error` 5.7% a year
- **Alpha**: 2.4% a year, significant only at the 10% level

**Comparison with a real product**: a 10-market version was compared with DBMF, an exchange-traded fund that uses the same idea, from May 2019 to December 2026. The replica returned 9.9% a year, against 10% for DBMF with its 0.85% fee added back. Sharpe ratios were 0.89 and 0.84, and the monthly correlation was 86%.

**How many markets are needed**: tracking error fell from 10.5% with 4 markets to 6.4% with 20 and 5.9% with 28. Beyond about 30 markets it stayed near 5.6-5.7%, even with 72. The Sharpe ratio rose further, to 0.84, but the authors trace two of the jumps mainly to sugar and UK natural gas. Those markets made money themselves and did not make the copy more accurate.

For strategy development, the main lessons are that a small set of liquid futures captures most of what large trend funds do, and that a copy should be judged by tracking error, not by its Sharpe ratio. A higher Sharpe ratio from adding markets can be luck rather than better replication.

Our caveats:

- These are simulated results. The public part does not say how long the regression window is, or whether the figures come from plain least squares or from the improved method behind the paywall. The results cannot be reproduced from the free text.
- The four funds are not named in the public text, and appear to be chosen for their size today. Large surviving funds tend to have done well, which may flatter the target.
- The article links the 2.4% alpha to avoided fees, but the fees average only 1.42%. The rest may come from the replica's lower beta, different positions or chance.
- The Sharpe ratios do not subtract the interest earned on cash, so they are higher than the usual definition would give.
- A tracking error of 5.7% is large next to a volatility of 8.5%. The replica can differ noticeably from the funds in any single year, and on the chart it ran well ahead of them from 2016 to 2020.
- Concretum sells subscriptions to its research.

By Concretum Research, December 18, 2026.

`Read the blog post <https://concretumgroup.substack.com/p/replicate-me-if-you-can>`__.
