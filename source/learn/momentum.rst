.. meta::
   :description: Research papers and blog posts on momentum strategies in equities, cryptocurrency, and multi-asset portfolios.

Momentum
~~~~~~~~

Momentum strategies exploit the tendency for assets that have recently outperformed to continue outperforming, and for recent laggards to continue lagging. This phenomenon is one of the most robust and well-documented anomalies in finance, persisting across asset classes, geographies, and time periods spanning over a century. Researchers distinguish between time-series momentum — where an asset's own past return predicts its future return — and cross-sectional momentum, which ranks assets relative to each other. Both forms have been documented in equities, currencies, futures, commodities, and cryptocurrencies.

The papers and posts collected here span the full range of momentum research: foundational academic work establishing the statistical evidence, practitioner-focused studies on crypto and equity market implementation, and applied frameworks for combining momentum with volatility targeting, regime filters, and risk-adjusted ranking. Key topics include dual momentum, lookback period selection, the relationship between momentum and behavioral biases, and the question of whether momentum is truly a risk premium or an exploitable inefficiency.

Related topics include :doc:`Trend Following <./trend-following>`, which shares conceptual roots but focuses on time-series signals and longer-horizon systematic programs, :doc:`Equity Factors <./equity-factors>` for momentum within factor model contexts, and :doc:`Mean Reversion <./mean-reversion>`, which represents the opposite force and is often combined with momentum for balanced portfolio construction.

Momentum and trend following trading strategies for currencies and bitcoin
--------------------------------------------------------------------------

Momentum trading strategies are thoroughly described in the academic literature and used in many trading strategies by hedge funds, asset managers, and proprietary traders. Baz et al. (2015) describe a momentum strategy for different asset classes in great detail from a practitioner’s point of view. Using a geometric Brownian Motion for the dynamics of the returns of financial instruments, we extensively explain the motivation and background behind each step of a momentum trading strategy. Constants and parameters that are used for the practical implementation are derived in a theoretical setting and deviations from those used in Baz et al. (2015) are shown. The trading signal is computed as a mixture of exponential moving averages with different time horizons. We give a statistical justification for the optimal selection of time horizons. Furthermore, we test our approach on global currency markets, including G10 currencies, emerging market currencies, and cryptocurrencies. Both a time series portfolio and a cross-sectional portfolio are considered. We find that the strategy works best for traditional fiat currencies when considering a time series based momentum strategy. For cryptocurrencies, a cross-sectional approach is more suitable. The momentum strategy exhibits higher Sharpe ratios for more volatile currencies. Thus, emerging market currencies and cryptocurrencies have better performances than the G10 currencies. This is the first comprehensive study showing both the underlying statistical reasons of how such trading strategies are constructed in the industry as well as empirical results using a large universe of currencies, including cryptocurrencies.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2949379>`__.

Momentum trading in cryptocurrencies: short-term returns and diversification benefits
--------------------------------------------------------------------------------------

This paper studies J/K momentum strategies in cryptocurrency markets, examining whether buying recent winners and selling recent losers generates risk-adjusted returns. Using DCC correlation models to analyze portfolio diversification, the authors document positive momentum payoffs in crypto markets and explore how these strategies interact with traditional asset portfolios.

`Read the paper <https://doi.org/10.1016/j.econlet.2019.108728>`__

Pure Momentum in Cryptocurrency Markets
----------------------------------------

Momentum is one of the most widespread, persistent, and puz- zling phenomenon in asset pricing. The prevailing explanation for momentum is that investors under-react to new information, and thus asset prices tend to drift over time. We use a unique fea- ture of cryptocurrency markets: the fact that they are open 24/7, and report returns over the last 24 hours. Thus, the one-day re- turn is subject to predictable fluctuations based on the removal of lagged information. We show that investors respond positively to changes in reported returns that are unrelated to any new release of information, or change in the asset fundamentals. We call this behavioral anomaly “Pure Momentum”.

`Read the paper <https://assets.ctfassets.net/c5bd0wqjc7v0/4RzmvaUG64ixNPXWuZGXbo/7115cc7bef963d2ff5abbacf879f5b1e/SSRN-id4138685.pdf>`__.

Optimizing the Persistence of Price Momentum: Which Trends Are Your Friends?
-----------------------------------------------------------------------------

The traditional wisdom that price momentum which ranks stocks’ raw trailing returns is crash-prone fails to differentiate the various drivers of stocks’ past performances. As such, we compare the persistence of different sources of stocks’ price momentum discerned from applying factor-based performance attribution to their trailing 12-month returns. Our empirical analysis shows that beta- and country-driven price trends were not robust while style and industry momentum persisted both over the intermediate and, more strongly, short-term. Stock-specific momentum persisted over the intermediate term but strongly reverted over the short term; it was subsumed as a stand-alone strategy by both industry and style momentum and should be downweighed when optimizing a momentum signal for persistence. Our results suggest that style momentum is mostly a proxy for static factor tilts while industry and stock-specific momentum appear a separate anomaly that is strongest conditional on low-volatility market regimes. Their premium may reflect investor underreaction to economic shifts to which stocks’ exposures are imperfectly captured by binary industry classifications. Our results corroborate a strand of the extant literature through the novel lens of exactly decomposing the cross-section of stocks’ price momentum; contradicting findings are explained by methodological differences.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5716502>`__

All Days Are Not Created Equal: Understanding Momentum by Learning to Weight Past Returns
-----------------------------------------------------------------------------------------

This paper introduces a flexible framework for weighting past returns when constructing momentum signals, challenging the standard equal-weighting of each month in a formation window. The authors learn optimal past-return weights from data, showing that simple modifications to return weighting can significantly improve momentum signal quality and out-of-sample performance.

`Read the paper <https://doi.org/10.1016/j.jbankfin.2025.107565>`__

Beat the Market: An Effective Intraday Momentum Strategy for S&P500 ETF (SPY)
------------------------------------------------------------------------------

This paper investigates the profitability of a simple yet effective intraday momentum strategy applied to SPY, one of the most liquid ETFs tracking the S&P 500. Unlike academic literature that typically limits trading to the last 30 minutes of the trading session, this model initiates trend-following positions as soon as there is an indication of abnormal demand/supply imbalance in the intraday price action. The strategy introduces dynamic trailing stops to mitigate downside risks while allowing for unlimited upside potential. From 2007 to early 2024, the resulting intraday momentum portfolio achieved a total return of 1,985% (net of costs), an annualized return of 19.6%, and a Sharpe Ratio of 1.33.

By Carlo Zarattini, Andrew Aziz, and Andrea Barbon.

Mentioned by Pasta Capital in `this discussion <https://x.com/Pasta_Capital/status/2008856283387531360>`__.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4824172>`__

Risk-adjusted Momentum Strategy Construction and Industry Heterogeneity Analysis Based on STARR Indicator
----------------------------------------------------------------------------------------------------------

This paper proposes a risk-adjusted momentum strategy using the STARR (Stable Tail-adjusted Return Ratio) indicator — a metric that replaces standard deviation in the Sharpe ratio with Conditional Value at Risk (CVaR) to better capture downside tail risk. The study constructs both Sharpe-based and STARR-based momentum factors across industry-level ETFs from the S&P 500 and Nikkei 225, applying mean-variance optimisation to monthly data spanning 2010–2025.

The STARR-based strategy demonstrates superior downside risk control compared to conventional Sharpe-based momentum, particularly during extreme market conditions such as the COVID-19 crisis. Performance varies significantly across sectors and volatility regimes, confirming meaningful industry heterogeneity in momentum returns. The strategy maintains robustness through alternative parameter configurations and cross-market validation between U.S. and Japanese equities, suggesting that incorporating downside-sensitive metrics like CVaR into momentum signal construction can enhance risk-adjusted returns and improve portfolio stability in diverse market environments.

By Xupeng Zhang (McGill University).

`Read the paper <https://www.researchgate.net/publication/394351939_Risk-adjusted_Momentum_Strategy_Construction_and_Industry_Heterogeneity_Analysis_Based_on_STARR_Indicator>`__

A Tale of Two Anomalies: The Implications of Investor Attention for Price and Earnings Momentum
------------------------------------------------------------------------------------------------

This paper studies how investor attention amplifies both price momentum and earnings momentum, finding that assets receiving less investor attention tend to exhibit stronger momentum effects. The results connect momentum to the gradual information diffusion hypothesis, where attention constraints slow the market's incorporation of fundamental information.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=976394>`__

.. _example-time-series-momentum:

Time Series Momentum
---------------------

Tobias J. Moskowitz, Yao Hua Ooi, and Lasse Heje Pedersen (Journal of Financial Economics, 2012) document a remarkably broad time-series momentum effect across 58 liquid futures and forward contracts spanning equity indices, sovereign bonds, currencies, and commodities. Using a security's own past return rather than its return relative to peers, they show that return persistence is strong from one to twelve months and then partially reverses at longer horizons.

Our summary: this is the canonical modern TSMOM paper. It matters because it separates "trend following" from the usual cross-sectional winner-minus-loser construction and shows that a security's own lagged return has predictive power across very different asset classes. The paper also argues that most of the effect comes from positive auto-covariance rather than lead-lag structure across assets, and it links the profits to speculators effectively riding the trend while hedgers absorb the other side. If you need one foundational citation for multi-asset trend following, this is it.

Key metrics: the paper reports positive 12-month time-series momentum profits for all 58 contracts in the sample. A diversified TSMOM portfolio earns a Sharpe ratio greater than 1 on an annual basis, roughly 2.5x the Sharpe ratio of the equity market, with little correlation to passive asset-class benchmarks or standard pricing factors.

`Read the paper <https://pages.stern.nyu.edu/~lpederse/papers/TimeSeriesMomentum.pdf>`__

Time Series Momentum and Volatility Scaling
--------------------------------------------

This paper decomposes the returns of time-series momentum strategies to show that volatility scaling — adjusting position sizes inversely to recent volatility — is the primary source of their superior risk-adjusted performance. The authors demonstrate that the constant-volatility version of TSMOM outperforms the raw version, providing theoretical and empirical support for volatility-targeted implementation.

`Read the paper <https://doi.org/10.1016/j.finmar.2016.05.003>`__

Is Momentum Really Momentum?
------------------------------

Robert Novy-Marx (Journal of Financial Economics, 2012) argues that the classic momentum effect is driven much more by intermediate-horizon returns than by very recent continuation. In his formulation, what investors usually call "momentum" often looks more like an echo from returns earned roughly 12 to 7 months before portfolio formation than a clean near-term persistence effect.

Our summary: this paper matters because it reframes momentum from a single monolithic anomaly into a term-structure question. If intermediate-horizon returns do the heavy lifting while the most recent month is polluted by reversal, then naive short-lookback momentum rules are badly specified from the start. That is exactly why this paper remains important background for anyone experimenting with very short-horizon trend signals: it explains why some "momentum" setups fail even when the broader anomaly is real.

Key metrics: Novy-Marx finds that strategies based on firms' performance 12 to 7 months before formation are more profitable than strategies based on the recent 6 to 2 months, especially among the largest and most liquid stocks. He also shows that similar intermediate-horizon patterns appear in international equity indices, commodities, and currencies.

`Read the paper <https://www.sciencedirect.com/science/article/pii/S0304405X11001152>`__

Time Series Momentum: Is It There?
------------------------------------

Dashan Huang, Jiangyuan Li, Liyao Wang, and Guofu Zhou (Journal of Financial Economics, 2020) reexamine the Moskowitz-Ooi-Pedersen evidence using the same broad futures data set but a more skeptical statistical lens. They argue that pooled regressions overstate the strength of TSMOM because of fixed-effect issues, persistent predictors, and the interaction between volatility scaling and heterogeneous asset means.

Our summary: this is the main empirical challenge paper in the TSMOM debate. The authors' point is not that trend-following strategies cannot make money, but that the specific claim of statistically reliable return predictability from past 12-month returns is much weaker than it first appears once you examine assets individually and use bootstrap-adjusted inference. Even if one ultimately disagrees with the conclusion, this paper is essential because it raises the methodological bar for what counts as convincing TSMOM evidence.

Key metrics: in asset-by-asset regressions, 47 of 55 assets have t-statistics below 1.65 and only 3 assets deliver significant out-of-sample R^2 at the 10% level. In pooled regressions the headline t-statistic is 4.34, but the paper reports bootstrap critical values of 12.53 and 4.83, implying the pooled result is not statistically significant under their more conservative tests.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3165284>`__

Bitcoin Intraday Time-Series Momentum
---------------------------------------

Dehua Shen, Andrew Urquhart, and Pengfei Wang study whether Bitcoin exhibits an intraday time-series momentum effect despite trading continuously around the clock. Because Bitcoin has no natural exchange open and close like equities, the paper defines effective trading sessions using volume spikes and then tests whether returns early in the trading day predict returns later in the same day.

Our summary: this is the closest academic match for sub-daily BTC trend-following questions. The paper shows that intraday momentum in Bitcoin is not just a stylized-fact curiosity; it has practical trading content and seems strongest when market activity is elevated. Equally important, the authors test competing mechanisms and conclude the effect is more consistent with liquidity provision, disposition effects, and aversion to overnight risk than with a simple late-information story.

Key metrics: the first half-hour of Bitcoin trading significantly predicts the last half-hour in both in-sample and out-of-sample tests. The effect is strongest during sessions with the highest trading volume or volatility, and the authors report substantial economic gains from intraday momentum-based trading, especially during Bitcoin downturns.

`Read the paper <https://centaur.reading.ac.uk/100181/3/21Sep2021Bitcoin%20Intraday%20Time-Series%20Momentum.R2.pdf>`__

Value and Momentum Everywhere
------------------------------

AQR's landmark cross-asset study documenting value and momentum premia across 8 major asset classes including equities, bonds, currencies, and commodities. The paper shows that momentum and value are pervasively positive across all asset classes and that they are negatively correlated with each other, making them natural complements in a diversified systematic portfolio.

By Clifford S. Asness, Tobias J. Moskowitz, and Lasse Heje Pedersen.

`Read the paper <https://pages.stern.nyu.edu/~lpederse/papers/ValMomEverywhere.pdf>`__

Cryptocurrencies and Momentum
------------------------------

This paper tests classic cross-sectional momentum strategies across a large universe of 143 cryptocurrencies from 2014 to 2018. The authors find that for the broad universe, winner-minus-loser returns are close to zero and generally insignificant, challenging the straightforward application of equity momentum strategies to crypto markets. Some trimmed-sample specifications produce negative rather than positive momentum returns.

`Read the paper <https://osuva.uwasa.fi/bitstream/handle/10024/10391/Osuva_Grobys_Sapkota_2019.pdf>`__

Dynamic Time Series Momentum of Cryptocurrencies
--------------------------------------------------

Oliver Borgards (North American Journal of Economics and Finance, 2021) investigates momentum effects across twenty cryptocurrencies relative to US equities using a dynamic modelling framework that evaluates momentum periods following formation periods at both daily and intraday frequencies. The paper documents that formation periods frequently precede momentum periods across all time scales, and that cryptocurrencies exhibit notably stronger and longer momentum periods than equities.

Our summary: this paper provides strong evidence that time-series momentum in crypto is not only present but qualitatively different from the equity version — stronger, longer-lasting, and more exploitable. The author attributes the amplification to the difficulty of valuing intrinsic worth in crypto assets, which attracts more noise traders and delays mean-reversion. A momentum-based trading strategy outperforms buy-and-hold for both asset classes, but only the cryptocurrency strategy delivers superior risk-adjusted returns and diminished downside exposure. The identification of critical price thresholds where volatility spikes temporarily and triggers directional price movements is a useful practical detail for signal design.

Key metrics: the paper reports that momentum strategies outperform buy-and-hold for both cryptocurrencies and the stock market index, but only crypto momentum strategies generate higher risk-adjusted returns and lower downside exposure than a passive investment. Formation periods are followed by momentum periods at both daily and intraday frequencies across all twenty cryptocurrencies studied.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S1062940821000590>`__

A Trend Factor for the Cross Section of Cryptocurrency Returns
---------------------------------------------------------------

Christian Fieberg, Gerrit Liedtke, Thorsten Poddig, Thomas Walker, and Adam Zaremba (Journal of Financial and Quantitative Analysis) propose CTREND, a new trend factor for cryptocurrency returns that aggregates price and volume information across different time horizons. Using data on more than 3,000 coins and machine learning methods to exploit information from various technical indicators, they show that the resulting signal reliably predicts cryptocurrency returns, cannot be subsumed by known factors, and remains robust across different subperiods, market states, and alternative research designs.

Our summary: this is one of the most thorough cross-sectional crypto trend studies to date. The key practical finding is that the signal survives transaction costs and persists in big and liquid coins — answering the perennial concern that crypto momentum results depend on trading micro-caps that cannot actually be traded. By using ML to combine multiple technical indicators across horizons rather than relying on a single lookback, the paper also demonstrates that the crypto trend premium has a richer information structure than simple price momentum. An asset pricing model that incorporates CTREND outperforms competing factor models, making it a strong candidate for any crypto factor framework.

Key metrics: the CTREND factor generates statistically significant returns that survive transaction costs and remain robust in large and liquid coins. The effect persists across different subperiods and market states, and an asset pricing model incorporating CTREND provides a superior explanation of cryptocurrency returns compared to competing factor models.

`Read the paper <https://www.cambridge.org/core/services/aop-cambridge-core/content/view/4C1509ACBA33D5DCAF0AC24379148178/S0022109024000747a.pdf/a-trend-factor-for-the-cross-section-of-cryptocurrency-returns.pdf>`__

Nonlinear Time Series Momentum
------------------------------

We document a persistent nonlinear relationship between price trends and risk-adjusted returns across markets and asset classes that is consistent with asset pricing theory. Nonlinearities in time series momentum are consistent with past returns reflecting information about conditional expected returns, in line with investors using conditioning information to form efficient portfolios. Machine learning techniques are useful in uncovering these relationships and yield economically and statistically significant out-of-sample improvements in time series momentum strategies.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5933974>`__

Simple Crypto Momentum Strategy: Buying Corrections
-----------------------------------------------------

A straightforward crypto trading approach shared by Pavel demonstrating that simple strategies can work effectively in cryptocurrency markets. The strategy involves: buying corrections on the highest momentum coins, holding positions for one day, and applying a basic regime filter to avoid unfavorable market conditions.

The equity curve shown suggests consistent performance with this systematic approach. The strategy exemplifies how basic momentum and mean-reversion concepts can be combined—buying dips in strong trending assets while using regime filtering to stay out during adverse market conditions.

By Pavel (Robuxio).

`See the original discussion <https://x.com/PKycek/status/1966803799278055516>`__

A Delta-Neutral Cross-Sectional Momentum Strategy in Crypto
------------------------------------------------------------

Research Article #73 from Trading Research Hub. Explores a delta-neutral cross-sectional momentum strategy applied to cryptocurrency markets. Cross-sectional momentum ranks assets against each other based on their relative performance, going long the strongest performers and short the weakest to create a market-neutral portfolio.

The strategy aims to capture the momentum premium in crypto while eliminating directional market exposure. By maintaining delta neutrality, the approach seeks to profit from the spread between winners and losers regardless of overall market direction, making it particularly relevant for volatile crypto markets where directional risk can overwhelm individual alpha signals.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/a-delta-neutral-cross-sectional-momentum>`__.

Systematic Momentum in Crypto: 249% Returns with 82% Less Volatility
----------------------------------------------------------------------

Research Article #61 from Trading Research Hub. Presents a systematic momentum strategy that delivered 249% returns with 82% less volatility than the broader crypto market. The article addresses the core challenge of crypto investing: extreme drawdowns exceeding 90% and volatility above 80% that make buy-and-hold approaches impractical for most investors.

The strategy uses a systematic momentum approach with volatility targeting to deliver steady growth while avoiding the worst of crypto's drawdown episodes. The article demonstrates how disciplined risk management can capture a significant portion of crypto's upside while making the return stream suitable for investors who cannot tolerate the asset class's native risk profile.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/249-returns-with-82-less-volatility>`__.

Applying Faber's Relative Strength Framework to Cryptocurrency Markets
-----------------------------------------------------------------------

Research Article #57 from Trading Research Hub. Applies the relative strength investing framework from Mebane Faber's 2010 paper "Relative Strength Strategies for Investing" to cryptocurrency markets. The study tests whether the momentum-based ranking and allocation rules that have worked in traditional markets translate to the unique dynamics of crypto assets.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/relative-strength-in-cryptocurrencies>`__.

Harvesting Risk Premia Through Dual Momentum: Reviewing Antonacci's Framework
------------------------------------------------------------------------------

Research Article #23 from Trading Research Hub. An in-depth review of Gary Antonacci's 2012 paper on dual momentum, which combines relative momentum (comparing assets against each other) with absolute momentum (an asset's own past performance) to harvest risk premia across asset classes.

The article explains how momentum has been documented across equities, currencies, bonds, and other asset classes, while acknowledging that the reasons for its persistence remain debated between rational (risk premia) and behavioral (herding, anchoring) explanations. The dual momentum framework is analyzed for its applicability to cryptocurrency portfolio construction and systematic trading strategies.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-23-risk-premia-harvesting>`__.

A Simple Monthly Momentum Strategy for US Stocks
-------------------------------------------------

A beginner-friendly systematic trading strategy using monthly momentum on Nasdaq 100 stocks. The approach focuses on robustness over complexity, framing the strategy as premium harvesting of beta rather than alpha mining — fewer moving parts mean fewer things that can break compared to overoptimized, datamined strategies.

The exact rules: trade only when NDX is in an uptrend (Close > MA200), filter the Nasdaq 100 universe for stocks also in uptrend with positive 6-month returns, rank by 6-month return once a month, buy the top 5 equally weighted at 20% each, hold for one month, then repeat. No stop loss, no profit target. The author positions this as a solid core sleeve for a systematic portfolio that can be improved by combining it with uncorrelated strategies like long mean reversion or by adding better filters and ranking criteria.

By Petr Podhajsky.

`Read the post <https://www.linkedin.com/posts/petr-podhajsky_not-sure-where-to-start-with-systematic-trading-share-7426649340364046336-3mSb>`__.

Gold Momentum Strategy
-----------------------

A simple dual-momentum approach for timing gold investments. The strategy combines 12-month total return signals from both gold (GLD) and 10-year U.S. Treasuries (IEF) to filter out weak periods and reduce drawdowns.

The trading rules are straightforward: when both gold and Treasury returns are positive at month-end, go long gold; if either is negative, stay in cash. This deliberate simplicity—with minimal parameters—reduces the risk of overfitting. Based on research from Allocate Smartly's "Gold Cross-Asset Momentum," historical backtesting over 50 years shows the strategy has generally reduced exposure during losing phases and outperformed a basic gold-only momentum approach.

By QuantifiedStrategies.com.

`Read the post <https://x.com/QuantifiedStrat/status/2020152068422648277>`__

Backtesting a Community-Sourced Momentum Strategy
--------------------------------------------------

Strategy Backtest #14 from Trading Research Hub. Tests a momentum-based trading strategy through systematic backtesting. Part of an ongoing series designed to make strategy research accessible by collecting backtests of different approaches in one place, saving readers hours of independent research time.

The article tests specific strategy rules from the community, providing honest performance analysis including both the promising and concerning aspects of the results. It emphasizes the importance of working with practitioners who have proven live track records, and the distinction between historical backtest performance and actual trading outcomes.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/strategy-backtest-14>`__.

Systematic Regime Detection for Momentum Strategy Timing
---------------------------------------------------------

An article on the systematic approach to regime targeting for momentum trading strategies. The article argues that trading against the general market direction is one of the most common causes of losses, and presents a framework for identifying favorable market regimes.

The article covers how to define and detect market regimes, how to adjust strategy exposure based on the current regime, and how to avoid trading during unfavorable conditions. The practical framework helps momentum traders align their positions with the broader market trend while knowing when to reduce exposure or "go fishing."

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/optimizing-trading-strategies-mastering>`__.

NDX Momentum
------------

A momentum-based rotational strategy focused on Nasdaq-listed stocks. The system ranks stocks by their momentum scores and rotates into the strongest performers while applying a market regime filter to reduce exposure during unfavorable conditions. The post details the ranking methodology, rebalancing frequency, and historical performance characteristics of this systematic approach to capturing momentum in technology-heavy equities.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/ndx-momentum/>`__.

US Stock Momentum Trading System for Retail Traders
----------------------------------------------------

A comprehensive deep research report on building a US stock momentum trading system suitable for retail traders. The post was generated using ChatGPT Pro's Deep Research functionality and covers extensive academic and practical sources on momentum strategies. It addresses universe selection, momentum measurement, portfolio construction, rebalancing schedules, and risk management, providing a thorough starting point for retail traders looking to implement systematic momentum strategies.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/us-stock-momentum-trading-system-for-retail-traders-deep-research/>`__.

RealTest Code for SPX Momentum Rotational System
-------------------------------------------------

Complete RealTest code for an SPX momentum rotational system, backtested using Norgate Data with commissions and delisted stocks included. The system checks a market regime filter based on the balance between stocks with positive and negative longer-term momentum, then opens up to 10 positions ranked by momentum. The post provides the full implementation code for site supporters.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/realtest-code-for-spx-momentum-rotational-system/>`__.

Dynamic Asset Allocation for Practitioners, Part 3: Risk-Adjusted Momentum
---------------------------------------------------------------------------

A comprehensive study testing 13 different risk-adjusted momentum indicators across 16,116 simulation variations to determine whether accounting for volatility and drawdowns improves momentum-based asset allocation. The metrics tested include Sharpe ratio, Omega ratio, Sortino ratio, Calmar ratio, DVR (Sharpe x R-squared of equity curve), VaR, CVaR, max loss ratio, average drawdown ratio, high-low differential, Ulcer Performance Index, gain-to-pain ratio, and fractal efficiency.

The key finding is that all 13 methods delivered virtually identical median results with an average pairwise correlation of 0.945, suggesting investors inherently exhibit risk awareness when expressing momentum preferences. However, risk-adjusted approaches showed much smaller dispersion than pure price momentum, and aggregating all approaches into a combined index delivered superior risk-adjusted performance with a Sharpe ratio of 1.29 — outperforming any single metric alone. The research demonstrates that diversifying across multiple highly correlated risk-adjusted momentum indicators provides measurable risk-reduction benefits without sacrificing returns.

By ReSolve Asset Management.

`Read the blog post <https://investresolve.com/dynamic-asset-allocation-for-practitioners-part-3-risk-adjusted-momentum/>`__

Dynamic Asset Allocation for Practitioners Part 2: Risk-Adjusted Momentum
--------------------------------------------------------------------------

The second installment in a series on dynamic asset allocation, investigating how 13 risk-adjusted momentum metrics compare to raw momentum for portfolio construction. The research tests across a 10-asset universe spanning commodities, gold, US/European/Japanese/emerging market stocks, international REITs, and treasuries from 1995 onward, using multiple portfolio concentrations (2–5 holdings) and systematic asset removal to minimise selection bias.

The DVR and return-to-max-loss ratio delivered the highest Sharpe ratios, while the Ulcer Performance Index achieved the best return-to-maximum-drawdown performance. A counterintuitive finding: risk-adjusted momentum portfolios exhibited lower Sharpe ratios than raw momentum systems from Part 1, suggesting that disaggregating risk management from momentum signals may produce better results. The gain-to-pain ratio demonstrated the greatest consistency across different asset universes and concentrations.

By Adam Butler, GestaltU.

`Read the blog post <https://www.gestaltu.com/2013/06/dynamic-asset-allocation-for-practitioners-part-2-risk-adjusted-momentum.html/>`__

Risk-Adjusted Momentum Oscillator (RAMO)
-----------------------------------------

An open-source TradingView indicator that combines traditional momentum calculation with real-time risk assessment, addressing a gap in conventional momentum indicators by incorporating drawdown metrics into momentum calculations. The core innovation is a self-regulating system that automatically adjusts signal sensitivity based on current risk conditions using the formula: Risk_Factor = 1 - (Current_Drawdown / Maximum_Drawdown × Scaling_Factor), with a floor of 0.05 to prevent complete signal suppression.

The indicator supports three momentum calculation modes (rate of change, price momentum, log returns) and employs adaptive EMA smoothing where the alpha parameter adjusts based on volatility percentile — faster response during volatile periods, stability during calm markets. Z-score normalisation clamps values to [-3.5, 3.5] for outlier handling. Additional features include momentum acceleration (second derivative) for early trend change detection, linear regression prediction for leading signals, and volume-based exhaustion detection for identifying potential reversals on declining volume. The risk environment classification (low/medium/high based on drawdown depth) filters long signals during high-risk conditions.

By EdgeTools.

`Read the blog post <https://www.tradingview.com/script/EdEL00bP-Risk-Adjusted-Momentum-Oscillator/>`__

Systematic Allocation in International Equity Regimes
------------------------------------------------------

A research article examining systematic tactical allocation between US equities and international markets (EAFE and Emerging Markets) using momentum-based signals. The study uses a 56-year dataset (1969–2025) to test whether a signals-based framework can systematically time exposure to EAFE equities amid changing macroeconomic conditions.

Two strategies are tested: a pure spread momentum approach using rate-of-change signals across 6, 12, 24, and 36-month lookback periods, and a trend-conditioned approach applying simple moving average filters for allocation signals. The research finds intermediate-term windows (12–36 months) generate optimal risk-adjusted returns by balancing signal responsiveness against noise, and that systematic overlays can generate alpha orthogonal to equity-market betas — particularly during major secular market transitions.

By Cyril Dujava, Quantpedia. Mentioned by Radovan Vojtko in `this discussion <https://x.com/quantpedia/status/2026951652809244711>`__.

`Read the article <https://quantpedia.com/systematic-allocation-in-international-equity-regimes/>`__

A 46-Year Backtest on a Carhart Momentum Strategy: Why Tiny Edges Compound
--------------------------------------------------------------------------

A LinkedIn post reporting a 46-year (1980–2026) backtest of a cross-sectional Carhart momentum strategy run on a 100-stock S&P 500 universe with monthly rebalancing. The strategy produces a 24.7% CAGR versus the S&P 500's 9.6%, an information ratio of 0.81, and positive returns in 55% of 389 monthly rebalances. The central argument is that a statistically tiny edge — a mean information coefficient (IC) of just 0.013, effectively noise in isolation — compounds into meaningful alpha when applied across many independent bets. Invoking Grinold's Fundamental Law of Active Management (IR ≈ IC × √Breadth), the author shows that 0.013 × √389 ≈ 0.26 per period scales into a strong information ratio, framing systematic investing as a contest won by breadth and discipline rather than by heroic single forecasts.

The momentum factor that this strategy harvests is the same one Mark Carhart added to the Fama-French three-factor model in 1997, building on the cross-sectional winners-minus-losers anomaly documented by Jegadeesh and Titman (1993). Its strengths are well established: momentum is one of the most robust and pervasive anomalies in finance, persisting across asset classes, geographies, and over a century of data, and — as the post illustrates — it offers high breadth, making it well suited to systematic, diversified implementation. Its weaknesses are equally well documented. The factor lacks a clean theoretical foundation (Carhart treated it as an empirical, atheoretical add-on); it suffers rare but catastrophic crashes (e.g. roughly -73% over three months in 2009) that occur during sharp market rebounds and make returns highly non-normal; it carries high turnover, so transaction costs can erode or even eliminate paper profits; and its premium has decayed sharply, averaging only ~2% annually over 2014–2024 versus ~10% in the 1990s, with crowding via factor ETFs frequently blamed. Practitioner remedies include residual/idiosyncratic momentum, volatility scaling, and dynamic crash-risk management.

The post's own discussion surfaces the key caveats. The Grinold framework assumes bets are independent, frictionless, and have constant IC — assumptions that rarely hold. One commenter (Alexander Hübbert) notes that consecutive 12-month momentum signals overlap by eleven months, so the 389 monthly rebalances are far from 389 independent bets, which inflates the effective breadth and overstates the implied information ratio; the 100 S&P 500 names are also highly correlated rather than orthogonal. Other commenters question multi-factor strategies' recent real-world performance and raise survivorship-bias concerns about a backtest restricted to current/historical large-cap constituents. Together these points are a useful reminder that a backtested IR of 0.81 on overlapping, correlated, frictionless bets is an optimistic upper bound rather than a deliverable live result.

By Gilberto Pellerano. Shared in `this LinkedIn discussion <https://www.linkedin.com/posts/gilberto-pellerano-46b4b0174_ran-a-46-year-backtest-on-a-carhart-momentum-share-7464530180594757632-JKGY/>`__.

`Read the post <https://www.linkedin.com/posts/gilberto-pellerano-46b4b0174_ran-a-46-year-backtest-on-a-carhart-momentum-share-7464530180594757632-JKGY/>`__.

Demystifying Time-Series Momentum Strategies: Volatility Estimators, Trading Rules and Pairwise Correlations
-------------------------------------------------------------------------------------------------------------

Baltas and Kosowski (Imperial College / Oxford-Man Institute, 2019) study three methodological levers in the standard time-series momentum (TSMOM) strategy used by managed futures funds — the volatility estimator that scales positions, the trading rule that detects price trends, and the treatment of pairwise correlations across portfolio constituents — and show that each can materially improve net-of-cost performance over the naive Moskowitz–Ooi–Pedersen (2012) and Hurst–Ooi–Pedersen (2013) baseline. The paper is a methodological follow-up that complements `"Demystifying Managed Futures" <http://docs.lhpedersen.com/DemystifyingManagedFutures.pdf>`__: instead of asking "what factor drives CTA returns?", it asks "how should you actually build a TSMOM strategy if you have to pay transaction costs and your assets are correlated?"

The first two contributions are turnover reductions. Replacing the standard close-to-close volatility estimator with the Yang–Zhang (2000) range-based estimator (which uses open-high-low-close prices) reduces strategy turnover by 17% (t-stat 5.33) without statistically significant performance degradation. Replacing the binary sign trading rule with a continuous trading signal derived from the t-statistic of past daily log-returns over 12 months further reduces turnover by 24% (t-stat 8.49). Combined, these two changes cut turnover by 36% (t-stat 13.19) while leaving Sharpe ratios statistically indistinguishable from the standard TSMOM portfolio. The third contribution is a "correlation-adjusted" TSMOM variant that dynamically scales overall portfolio leverage based on the contemporaneous average pairwise signed correlation of constituents, reducing leverage in high-correlation regimes (and raising it in low-correlation regimes). This adjustment safeguards against downside risk and is most valuable in the post-2008 period, when futures-market correlations rose sharply.

Our summary: this is the natural sequel to Hurst-Ooi-Pedersen and the methodological reference for anyone implementing TSMOM. The paper is most useful for three reasons. First, it shows the Sharpe-1.8 gross headline number of the "Demystifying Managed Futures" paper is fragile to standard implementation choices and that careful volatility estimation and trading-rule design recover most of the gap that transaction costs open up. Second, it provides one of the few formal frameworks for handling the rising-correlation problem that has plagued CTAs since 2008 — relevant to the diagnosis offered in :doc:`Babu et al. (2020) "You Can't Always Trend When You Want" <./trend-following>`. Third, it introduces a transaction-cost model for futures-based strategies that separately accounts for roll-over and rebalancing costs, which has since become a standard reference for CTA cost modelling.

Data: 56 futures contracts across four asset classes — 25 commodities, 14 developed-country equity indices, 8 currency pairs, and 9 government bond futures — over December 1974 to February 2013, with the cross-section growing over time. No public source code is released; the volatility estimator and trading rule are fully specified in the paper and Yang–Zhang (2000) is well documented in the literature. Implementation is reproducible given an equivalent futures dataset, though specific results depend on continuous-futures roll methodology, which is not exhaustively documented.

Key metrics: gross annualised performance of the baseline TSMOM strategy is 16.12% over the sample, with transaction costs representing about 10% of that figure. The improved specification reduces transaction costs to roughly 105 basis points (from a higher baseline) without a statistically significant fall in Sharpe ratio. The combined Yang–Zhang + continuous-signal variant cuts turnover by 36.23% (t-stat 13.19); the correlation-adjusted variant outperforms the naive implementation, with the outperformance most pronounced in the 2009–2013 post-crisis sub-period when the default specification exhibits a negative after-cost Sharpe ratio. 49 of the 56 futures contracts have a positive unconditional mean TSMOM excess return.

By Nick Baltas and Robert Kosowski.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2140091>`__

Momentum Factor Investing: Evidence and Evolution
--------------------------------------------------

Baltussen, Dom, Van Vliet, and Vidojevic (Erasmus School of Economics / Northern Trust Asset Management, October 2025) present a comprehensive review and empirical analysis of the momentum factor across domestic and global stock markets spanning up to 159 years of data (1866-2024). The paper establishes momentum as an "eternal feature of financial markets" by demonstrating its robustness across multiple sample periods, 46 countries, and over 4,000 different portfolio construction specifications. Beyond traditional price momentum, the authors document that momentum is fundamentally multi-dimensional — present in firm fundamentals (earnings surprises, analyst revisions, news sentiment), firm-specific residual returns, anchor-based measures (52-week high), industry and network peer returns, and factor returns themselves.

The paper's central contribution is showing that combining these diverse momentum signals into a multi-dimensional composite produces superior risk-adjusted returns that cannot be explained by traditional price momentum alone. The authors also address crash risk — momentum's primary weakness — demonstrating that risk-managed approaches using volatility scaling substantially reduce maximum drawdowns while preserving or enhancing returns. On the question of post-publication decay, the paper finds no statistically significant evidence that momentum profits have diminished since the original Jegadeesh and Titman (1993) publication, further supported by 61 years of pre-CRSP out-of-sample data where arbitrage was impossible. The behavioral explanation — investor underreaction and gradual information diffusion — is favored over risk-based explanations.

Data uses CRSP (1927-2024), a pre-CRSP hand-collected dataset (1866-1926), and JKP international data covering 46 countries (1990-2024). No source code is provided, but the methodology is fully specified and reproducible with standard academic datasets.

Key metrics for the winner-minus-loser long-short portfolio: annualised return of 9.24% VW / 9.75% EW over the full CRSP sample (1927-2024) with t-statistics of 4.31 and 4.66. Over the deepest 159-year sample (1866-2024), returns average 8.83% VW / 8.95% EW with t-statistics around 5. The median Sharpe ratio across 4,096 portfolio design choices equals 0.61 (range 0.38-0.94). Global momentum premium: 7.77% (world), 7.57% (ex-US), 6.20% (emerging markets), positive in all 31 countries with continuous data. Maximum drawdown for standard price momentum is -88.41% VW. Risk-managed momentum (RM_MOM) increases annualised return to 17.87% while reducing max drawdown to -49.37%. The multi-dimensional EW_ALL composite achieves 9.65% EW annualised with a t-statistic of 8.22 and lower volatility (11.62%) versus standard price momentum (20.71%).

Mentioned by Darren (@ReformedTrader) in `this discussion <https://x.com/ReformedTrader/status/2061840582050464215>`__.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5561720>`__

Real-Time Profitability of Published Anomalies: An Out-of-Sample Test
----------------------------------------------------------------------

Jing-Zhi Huang and Zhijian Huang test whether published stock market anomalies remain profitable out-of-sample in real time. The paper constructs a long-only strategy that each year recursively selects the best past-performing anomaly from a pool of published anomalies over a given training period — effectively applying momentum to anomalies themselves.

The key finding is that this recursive best-performer strategy outperforms the equity market even after transaction costs, suggesting that published anomalies exhibit performance persistence. The result is relevant to meta-strategy research: if individual anomalies show momentum, then dynamically rotating capital toward recently profitable strategies has an empirical basis. The paper also addresses data-snooping bias, a critical concern when selecting among many anomalies. Published in the Quarterly Journal of Finance, 2014.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1571706>`__

Time-Series and Cross-Sectional Momentum in Anomaly Returns
-------------------------------------------------------------

Wang, Yan, and Zheng document strong evidence of both time-series and cross-sectional momentum in the long-short returns of a comprehensive sample of stock market anomalies. Strategies that exploit this persistence — going long recently profitable anomalies and short recently unprofitable ones — deliver significant abnormal returns that are robust to the standard stock-level momentum effect and cannot be explained by traditional asset-pricing models.

The momentum in anomaly returns is more pronounced when arbitrage capital is scarcer or market liquidity is lower, consistent with limits-to-arbitrage explanations. This paper provides the direct empirical foundation for the meta-strategy approach of rotating across trading strategies based on recent performance. Published in European Financial Management, Volume 27, 2021.

`Read the paper <https://onlinelibrary.wiley.com/doi/abs/10.1111/eufm.12290>`__

.. _example-factor-momentum-and-the-momentum-factor:

Factor Momentum and the Momentum Factor
-----------------------------------------

Ehsani and Linnainmaa show that momentum in individual stock returns emanates from momentum in factor returns. Most factors are positively autocorrelated: the average factor earns a monthly return of 6 basis points following a year of losses and 51 basis points following a positive year. A factor momentum strategy that goes long recent winner factors and short recent loser factors is highly profitable and subsumes the standard stock momentum factor.

The central implication is that momentum may not be a distinct risk factor — it times other factors. This reframes the meta-strategy question: allocating to recently winning strategies may work because the underlying factors those strategies capture are themselves persistent. Published in the Journal of Finance, 2022.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3014521>`__

Two Centuries of Multi-Asset Momentum
--------------------------------------

Geczy and Samonov extend momentum tests to the longest available histories of global financial asset returns — 215 years (1800–2014) — covering equities, bonds, currencies, commodities, sectors, and individual stocks. The paper confirms the significance of the momentum premium both within and across asset classes over this extended sample, making it one of the most comprehensive out-of-sample validations of momentum as a pervasive market phenomenon.

The breadth of the evidence — spanning multiple countries, asset classes, and two centuries of data — strengthens the case that momentum is a robust empirical regularity rather than a sample-specific artifact. The multi-asset perspective is directly relevant to meta-strategy construction, where the question is whether momentum operates at the strategy level just as it does across individual securities and asset classes.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2607730>`__

Is There Momentum in Factor Premia? Evidence from International Equity Markets
--------------------------------------------------------------------------------

Zaremba and Shemer examine whether momentum exists in the returns of factor premia — market, value, size, momentum, low-risk, and quality — across 24 international equity markets from 1990 to 2016. They find strong evidence that top-performing factors continue to outperform the worst-performing factors, both within individual equity markets and in a cross-country framework.

However, the paper also shows that momentum in factor premia is largely explained by the classic stock-level momentum effect, raising questions about whether factor momentum is a distinct phenomenon or a manifestation of the same underlying force. This is a cautionary result for meta-strategy builders who assume factor-level momentum provides independent diversification. Published in Research in International Business and Finance, Volume 46, 2018.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3332927>`__

Factor Performance 2010-2019: A Lost Decade?
----------------------------------------------

Blitz examines whether the 2010–2019 decade represents a structural break in factor investing, documenting that value, size, and low-volatility factors all underperformed during this period while momentum remained profitable but with elevated crash risk. The paper investigates potential explanations including crowding, changes in market structure, and the prolonged low-interest-rate environment.

The practical implications are significant for meta-strategy builders: factor performance exhibits extended regime dependence, and a momentum overlay that rotates into recently winning factors would have concentrated into the few factors that worked (momentum, quality) while avoiding the many that didn't. The paper serves as a cautionary case study on the risks of performance chasing at the factor level and the importance of understanding whether decay is temporary or permanent. Published in the Journal of Portfolio Management, 2020.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3562242>`__

.. _example-the-intramonth-momentum-cycle:

The Intramonth Momentum Cycle
------------------------------

Nathan, Suominen, and Tasa show that U.S. equity momentum returns are not earned evenly through the month but concentrate in a six-trading-day window — the days nine to four before month-end — which the authors label the pre-turn-of-the-month (PreTOM) period. Across 1980–2025, $1 invested in the value-weighted Winners-Minus-Losers (WML) portfolio only during these six days each month grows to $18.78, versus just $2.37 for a dollar invested only during the rest of the month; the full-sample WML strategy grows to $44.46. Equivalently, 29% of trading days produce 78% of momentum's cumulative return.

The paper traces this concentration to predictable month-end cash demand: investors raise liquidity by selling, and the selling falls disproportionately on losers. The effect is entirely loser-driven — bottom-decile losers underperform the market by 7.9 basis points per day during PreTOM, while winners show no comparable concentration. To explain why losers are sold, the authors introduce the concept of asset dispensability: stocks with embedded tax losses, low foregone dividend income, and salient underperformance are the natural candidates to liquidate when cash is needed, and a direct dispensability measure predicts the concentration better than past returns themselves. Because the underperformance is transitory price pressure rather than fundamentals, roughly 70% of it reverses within a week. The pattern replicates across 19 developed markets, and settlement-cycle reforms (U.S. T+2-to-T+1 and synchronized European T+3-to-T+2 transitions) each shift loser-selling pressure one trading day closer to month-end, providing clean identification that the timing is mechanically tied to settlement. The implication is that much of the momentum premium reflects predictable liquidity demand rather than under-reaction or priced risk.

Key metrics: the baseline panel Loser × PreTOM coefficient is −7.15 bps/day (t = −3.08); the WML PreTOM-minus-Rest difference is −5.46 bps/day (t = −2.80, value-weighted); the cross-market pooled contrast is +11.85 bps/day (t = 2.04, p = 0.042) in 12 of 15 countries; and the Carhart UMD factor earns +5.51 bps/day during PreTOM versus +1.36 bps/day otherwise. During dash-for-cash episodes (September 2008, October 2008, March 2020) losers underperformed winners by 10–18 percentage points; in March 2020 past-loser funds returned −25% against −11% for winner funds while the UMD factor earned +9.4%.

The study is purely empirical, built on CRSP daily decile portfolios (sorted on cumulative returns over months −12 to −2 using NYSE breakpoints), TAQ order-flow data, and Morningstar/CRSP mutual-fund flow data, with an Internet Appendix providing robustness tests. No public code repository is referenced.

Mentioned by Piotr Pomorski (@PtrPomorski) in `this discussion <https://x.com/PtrPomorski/status/2070894673603014898>`__, where the paper was shared as new research on the calendar timing of momentum returns.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6426026>`__

Corrections Within Momentum: A Simple Robust Entry Rule
-------------------------------------------------------

A concise practitioner sketch of a strategy that combines a momentum filter with a mean-reversion entry. The rule has just three conditions: measure momentum on an asset, enter during a correction using a limit order, and exit after a fixed number of days. The design philosophy is to keep the logic simple and robust across asset classes rather than over-fitting a complex signal.

The author lays out the intuition behind each parameter. Stronger momentum makes the signal more reliable, and a deeper correction makes the entry stronger — deeper corrections increase exposure to the mean-reversion effect, while shallower corrections lean more on the underlying momentum factor. In other words, the strategy trades the pullback within an established uptrend, sizing conviction by how far price has retraced. An accompanying equity curve is shown on a universe of the top 50 coins by volume, constructed survivorship-bias-free.

Mentioned by Pavel Kýček (CEO at ROBUXIO) in `this LinkedIn discussion <https://www.linkedin.com/posts/pavelkycek_we-build-our-portfolios-on-simple-robust-share-7486422653424013314-f1b_/>`__, where he frames it as an example of building portfolios on simple, robust ideas and shows the resulting crypto equity curve.

By Pavel Kýček.

`Read the post <https://www.linkedin.com/posts/pavelkycek_we-build-our-portfolios-on-simple-robust-share-7486422653424013314-f1b_/>`__.

A System Behind a +40% Week — Six Years of Trading Experience Compressed Into One Article
-------------------------------------------------------------------------------------------

An X Article by Michael (@MichaelZTrading), an English rendering of an April 2026 piece credited to @kovainvest, that writes out a complete discretionary momentum-breakout process in the William O'Neil / Mark Minervini / Stan Weinstein lineage — stock selection, screening, entry, stop-loss, pyramiding, selling, exposure control and journaling — as a single non-negotiable checklist. The framing device is a letter to the author's earlier self, who lost 40% in two months despite having read the books; the argument is that the missing piece was never theory but a process that removes in-the-moment discretion. The "+40% week" of the title is the account's return in the week before publication, shown as an X portfolio-performance card at the top of the article; no track record beyond that single figure is given.

**The process.** Stock selection is a four-gate filter, all gates mandatory: fundamentals (quarterly EPS growth of 25%+ year-over-year, ideally accelerating, and revenue growth of 20%+ — the C and A of CAN SLIM), technicals (RS Rating 80+ and preferably 90+, price above the 50-day moving average, 10-day above 20-day, within 15–20% of the 52-week high), institutional sponsorship (a rising count of fund holders in 13F filings), and market environment (a confirmed index uptrend with no cluster of distribution days, on the O'Neil premise that three-quarters of stocks move with the market). The weekly screener is disclosed verbatim — price above $10, average daily range above 4%, RS above 90, price above the 50 EMA, 10 EMA above 20 EMA, more than 70% above the 52-week low — and typically returns 50–80 names, which three rounds of chart review cut to a 10–15 name watchlist by discarding "ugly" charts, flagging cup-with-handle, flat and VCP bases, and keeping names where the 10/20 EMA cross or the base contraction is about to complete. The author says the screener has been backtested "hundreds of times on QuantConnect" but reports no statistics from it.

**Entry, stop and sizing rules.** The primary setup is Minervini's Volatility Contraction Pattern, defined strictly as three simultaneous contractions: successive pullbacks shrinking from 25–35% to 15–20% to 5–10%, volume falling well below the 50-day average with several near-dead sessions, and 3–5 consecutive days of sub-1% closes. The trigger is the consolidation high plus 10 cents on a day whose volume is 40–50% above the 50-day average; the buy zone runs from the pivot to 5% above it, beyond which the trade is passed. The preferred entry, though, is the pocket pivot — an up day whose volume exceeds the largest down-day volume of the prior ten sessions — taken late in the contraction and timed on a 60- or 15-minute chart, which the author says accounts for all of his most profitable trades and, in the $RKLB example, got him in roughly 8% below the daily-chart breakout. Stops are a 7–8% hard ceiling with the actual stop the tightest of: just below the pivot, 2–3% under the entry-day low, below the 21 EMA, or 2× ATR; a time stop exits anything going nowhere after 2–3 weeks; and a low-volume intraday pierce that closes back above the pivot is a shakeout to be re-bought, whereas a heavy-volume close below is a failure. Adds are pyramided 50/30/20 at the breakout, +2–3% and +2–5% (or the next pocket pivot), never into a loser, never more than 5% above the pivot and never when the index is weakening, with a 25% cap per name and 3–5 names in total.

**Exits and exposure.** Offensive selling uses O'Neil's 8-week rule (a 20% gain within three weeks of breakout is held at least eight weeks), climax-run diagnostics (25–30%+ in 2–3 weeks, widening ranges, gap-ups on heavy volume, price escaping the trend channel — illustrated with $MU and $SNDK, where he trimmed half and trailed the rest against the 10 EMA), and churning (heavy volume with no progress or weak closes). Defensive selling triggers on a heavy-volume break of the 50-day / 10-week average, a broken uptrend line, five or more distribution days in 4–5 weeks, or a post-earnings gap below the 50 EMA, with the instruction to place the order the moment the signal fires. Portfolio exposure is regime-gated: above the 50 EMA with no distribution cluster, up to 4–5 positions; below it with 5+ distribution days in four weeks, total exposure under 30% in the one or two strongest names. Three consecutive stop-outs halve position size; five stop the trader for a week. The piece closes with a trading-journal template and the claim that the rules take an hour to understand and three years to execute.

**Our reading.** This is a well-organised statement of the growth-stock breakout canon rather than new evidence, and its value is as a fully specified checklist that can be turned into testable hypotheses. Every number is asserted rather than measured: the "decades of CAN SLIM history" behind the 7–8% stop, the 40–50% volume threshold, the 75% index co-movement figure and the 8-week rule are all inherited from O'Neil and Minervini, and none comes with a hit rate, expectancy, drawdown or sample. The two trade examples and the headline week are anecdotes selected after the fact, and the QuantConnect backtests are mentioned without a single result. The process is also less systematic than its presentation suggests: the screener is mechanical, but the three chart-review passes ("ugly shape", "clean base", "about to complete its contraction"), the multi-timeframe pocket-pivot timing and the climax-run judgement are where selection actually happens, and they are not reducible to rules — the checklist disciplines a discretionary trader rather than replacing one. There are internal tensions worth noticing: a fixed 7–8% stop on a universe filtered for an average daily range above 4% is one-and-a-half to two days of ordinary noise, which the "take the tightest stop" rule makes worse, and the shakeout re-entry clause is a standing invitation to be whipsawed twice. The regime rules, the losing-streak circuit breaker, the time stop and the insistence on doing nothing in signal-less weeks are the parts most likely to survive a serious test.

**Related concepts.** Each gate in the selection filter maps onto a documented effect. An RS Rating above 80 with price within 15–20% of the 52-week high is cross-sectional momentum plus the 52-week-high anchor, both of which Baltussen et al. show to be robust across 159 years and 46 countries in "Momentum Factor Investing: Evidence and Evolution" (above), and their finding that momentum is also present in earnings surprises and analyst revisions is the academic counterpart of the EPS-acceleration gate. The "M" gate — trading breakouts only in a confirmed index uptrend and cutting exposure when distribution days pile up — is a hand-rolled version of the regime conditioning in Goulding, Harvey and Mazzoleni's :doc:`Momentum Turning Points and Breaking Bad Trends <./trend-following>`, where Correction and Rebound states are exactly the periods in which trend entries perform worst, and of the timing work in "Systematic Regime Detection for Momentum Strategy Timing" (above). The VCP's three-way contraction followed by a volume-confirmed range expansion has a direct quantitative analogue in :doc:`100 Trading Indicators Tested Across 4,100+ Strategies <./technical-indicators>`, where bar range relative to ATR and volume were the only filters that consistently improved thousands of breakout systems out of sample while oscillators consistently hurt them; the continuation edge after a break of a significant high is what :doc:`Do Breakouts of Strong Swings Work? <./trend-following>` measures across 40 futures markets. The pocket-pivot logic — buying late-contraction days inside an established uptrend rather than the visible breakout — sits between the breakout school and the pullback entries in "Corrections Within Momentum" and "Simple Crypto Momentum Strategy: Buying Corrections" (both above), and the observation that waiting for the daily candle costs 8% of entry price is the same trade-off those entries exploit.

**Validation elsewhere.** The exit and sizing rules are where the collection's evidence pushes back hardest. Fixed-percentage stops are examined in :doc:`The Hidden Costs and Return Erosion of Stop Losses in Systematic Trading <./risk-management>`, which quantifies how much return stops give up for the risk they remove, and volatility-scaled alternatives are argued for in :doc:`Vol-Based Stops <./risk-management>` and :doc:`Why Volatility-Adjusted Sizing Matters More Than You Think <./risk-management>` — the article's 2× ATR stop is the right instinct, but taking the tightest of four stops throws it away. The entry-day-low and time-stop rules, by contrast, are the kind of practitioner rule that :doc:`Testing the Low-of-Day Stop Loss Rule in Crypto Trend-Following <./trend-following>` subjects to a backtest, and the :doc:`Bilbo Box Breakout <./backtesting>` write-up, whose 21 EMA gate, volume gate and 10-day time stop are nearly the same rules on a different instrument, found that every premium-based stop and profit target it tried made results worse. The 50/30/20 pyramid is directly contradicted by :doc:`Pyramiding Behaves Very Differently Across Trading Models <./risk-management>`, whose argument is that adding into a breakout raises the cost basis precisely when the remaining move is shortest and the payoff depends most on a rare outlier; the article's own "never add more than 5% above the pivot" clause is a tacit concession. The elevated crash risk of concentrated momentum books documented in "Factor Performance 2010-2019: A Lost Decade?" (above) is the reason the exposure-cutting rules matter more than the entry rules, and :doc:`Why Published Trading Edges Still Work Decades Later <./backtesting>` supplies the argument for why a process published by O'Neil in 1988 can still carry an edge — the behavioural cost of holding through a 30% base pullback and of sitting in cash for weeks is one most participants will not pay. For a systematic counterpart to this discretionary process, "US Stock Momentum Trading System for Retail Traders" (above) covers the same universe-selection, ranking and rebalancing questions with rules that can actually be backtested.

Published by Michael (@MichaelZTrading) as an X Article on September 17, 2026, crediting @kovainvest as the original author (dated April 17, 2026); it had drawn roughly 360K views within a day.

By @kovainvest, English edition by Michael (@MichaelZTrading).

`Read the article <https://x.com/MichaelZTrading/article/2100596335162380479>`__.

Backtesting Kullamagi's Episodic Pivot Setup in Crypto Markets
--------------------------------------------------------------

Research Article #44 from Trading Research Hub. A deep-dive backtesting Kristjan Kullamagi's Episodic Pivot (EP) trading setup, a strategy the famous swing trader claims made him millions in profits. The setup was originally discovered by Pradeep Bonde (Stockbee) and involves identifying stocks that gap up significantly on catalytic events.

The article systematically defines the EP setup rules, applies them to crypto market data, and evaluates the strategy's performance through rigorous backtesting. This approach of taking a successful discretionary trader's methodology and translating it into systematic rules demonstrates how qualitative trading insights can be quantified and validated.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-44-kristjan-kullamagis>`__.

Building and Using Crypto Momentum Scanners for Systematic Trading
------------------------------------------------------------------

Research Article #31 from Trading Research Hub. Explains the construction and use of crypto momentum scanners for systematic trading. The article answers the frequently asked question of how to build and use tools that systematically identify short-term momentum across a universe of cryptocurrency assets.

The article covers the practical application of momentum scanners for gauging market sentiment and informing position decisions. By monitoring which assets are trending strongly in the short term, traders can gain a better perspective on overall market conditions and adjust their positioning accordingly, supporting both automated and semi-automated trading approaches.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-31-crypto-momentum>`__.

Bimodality Everywhere: International Evidence of Deep Momentum
--------------------------------------------------------------

Chulwoo Han and Chang Qin examine the prevalence of bimodality in momentum returns across 45 countries and evaluate Deep Momentum, a machine learning strategy designed to exploit the bimodal structure of momentum return distributions. The study finds that momentum portfolios do not produce normally distributed returns: past winners either soar or crash, with very few outcomes in between. This bimodal pattern is documented across a wide range of equity markets, is persistent over time, and is negatively correlated with momentum profits, individualism, and disposition effects, while positively correlated with turnover and volatility.

Our summary: this paper connects the well-known momentum crash literature to a concrete distributional explanation. Bimodality is not just a curiosity—it is a systematic property of momentum returns that varies across countries, and that variation predicts where traditional momentum will struggle. The Deep Momentum strategy, which conditions on the shape of the return distribution rather than just past returns, consistently outperforms both standard momentum and naïve machine learning approaches. The finding that a global model pooled across all 45 countries outperforms country-specific models is also practically important: it suggests that sharing information across markets is worth the complexity, particularly for countries with shorter data histories.

Data and code: the study covers equity markets across 45 countries. No public code repository was identified at the time of writing. The paper is available on SSRN.

Key metrics: Deep Momentum outperforms traditional momentum and naïve machine learning strategies consistently across the 45-country sample. Outperformance is strongest in countries with higher bimodality, larger sample sizes, and higher volatility. The global pooled model beats country-specific models for both global and country-level portfolio construction. Results are presented country-by-country rather than as a single aggregate Sharpe ratio or annualized return figure.

Mentioned by Ivan Blanco (`@iblanco_finance <https://x.com/iblanco_finance/status/2046250537914384442>`__) in `this discussion <https://x.com/iblanco_finance/status/2046250537914384442>`__: "Momentum stocks don't just win or lose, they polarize. The distribution shape tells you more than the mean."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7124071>`__

Momentum in the Cryptocurrency Market: A Comprehensive Analysis under Realistic Assumptions
-------------------------------------------------------------------------------------------

Prior studies on cryptocurrency momentum overlook important real-world factors and inadequately assess its profitability. We evaluate time-series and cross-sectional momentum addressing these issues. When daily price fluctuations are considered, many momentum portfolios are liquidated, and portfolios with statistically significant mean returns often earn negative profits. The mean return is insufficient for testing profitability in the cryptocurrency market, where returns are heavily skewed and fat-tailed. Evidence of time-series momentum is strong, whereas evidence of cross-sectional momentum is almost non-existent. Evidence suggests that investor overconfidence and the disposition effect are important drivers of cryptocurrencies' price dynamics.

The authors test two kinds of :term:`momentum`. Time-series momentum trades the value-weighted market portfolio of all liquid coins. It goes long when the look-back return is in the top third of its own history, short when it is in the bottom third, and holds cash otherwise. Cross-sectional momentum buys the top return quintile of coins and shorts the bottom quintile. Look-back and holding periods from 1 to 56 days are first screened with percentile-rank regressions, and the best pairs are then backtested. :term:`Liquidation` risk is central to the method. Portfolios are marked to market daily on close prices whatever the holding period. Weekly returns hide events such as Terra Luna's 349.75% one-day rebound after a 99.99% fall, which can wipe out a short position. Short positions are assumed to run through :term:`perpetual futures <perpetual future>`. A long-short book therefore uses 2x :term:`leverage` (100% of wealth in each leg) under cross-margin with zero maintenance margin. 1x leverage (50% in each leg) and isolated margin are tested as alternatives. To remove day-of-week effects, wealth for a k-day holding period is split into k separate accounts, each started on a different day. An account is liquidated when its loss exceeds 100%. Using daily closes rather than intraday highs and lows still understates liquidation risk, which the authors acknowledge. Section 2 uses diffusion and jump-diffusion models to show that a significantly positive mean return can coexist with a negative mean log return when returns are volatile, skewed and fat-tailed. The paper therefore tests long-term profitability with t-tests on mean log returns.

Time-series momentum is strong but works only in a :term:`bull market`. When the look-back return is in the top third, the regression coefficient is significant for most period pairs. In the bottom third, a :term:`bear market` state, it is never significant. Short-only time-series portfolios lose money in almost every configuration, and adding the short leg lowers returns without lowering risk, so the preferred strategy is long-only. The 28-day look-back, 5-day hold long-only strategy beats the market mainly by cutting downside. It sits in cash during falls and lags in the strongest rallies. Annually it lost much less than the market in 2018 and 2022 and roughly matched it in 2020 and 2021, but it captured only part of the 2017 rally. The paper does not report the skewness of this strategy's returns or analyse its payoff curve, so it does not directly test for :term:`positive convexity`. The evidence is lower volatility and :term:`maximum drawdown` with most of the bull-market upside. The traded asset is the value-weighted market, in which Bitcoin and Ethereum have a 79% average share. Bitcoin alone is not tested. Results are similar across size and volume groups because coins move with Bitcoin. Applied coin by coin in a long-short book, time-series momentum mostly loses money and is often liquidated. Cross-sectional momentum is weak. Across all coins the regressions mostly show reversal, and momentum appears only among the largest 5% of coins. Profits come from the long leg and large winners. The short leg suffers from :term:`shorting` positively skewed, fat-tailed coins whose losers often rebound violently, and most short-only portfolios are liquidated. A time-series overreaction factor explains the time-series momentum alpha, while the Liu, Tsyvinski and Wu three-factor model does not. The authors warn that picking the best period pairs adds data-snooping bias, so the results are a best case. They also conclude that a stable market-neutral momentum strategy appears unattainable.

**Data and code.** Daily CoinMarketCap data (prices, volume, circulating-supply market cap) from 28 December 2013 to 28 August 2023, including inactive coins, so it is free of survivorship bias. Coins must have at least 1 million USD market cap and 1 million USD daily volume on 30-day averages, and 96 stablecoins are removed. The sample grows from 5 coins to a peak of 784 in December 2021 and ends at 433. Cross-sectional tests start in January 2017 because few coins exist before then. A robustness test uses Binance futures data for 239 coins, with backtests starting on 12 February 2020. The :term:`transaction cost` is 15 bps per trade, based on Binance fees (10 bps spot, 4.5 bps futures), a 3.26 bps average tick size and 1.53 bps average slippage measured from 15,661,698 Binance futures market orders. Funding payments are not included in costs. No code is released. The numbers here come from the working-paper draft "Time-Series and Cross-Sectional Momentum in the Cryptocurrency Market: A Comprehensive Analysis under Realistic Assumptions" and may differ from the published version. The draft attributes momentum to overreaction and overconfidence and does not discuss the disposition effect named in the published abstract.

**Key metrics.** Market portfolio, 2013–2023: annualised mean return 62.37%, Sharpe 0.85, maximum drawdown 89.1%. Bitcoin: Sharpe 0.88, maximum drawdown 83.4%. Time-series momentum (28-day look-back, 5-day hold, long-only, after costs): mean 72.85%, volatility 48.34% against 73.63% for the market, Sharpe 1.51, cumulative return 36,686% against 2,696%, maximum drawdown 61.8%, in the market 48% of the time. Its Sharpe beats the market's in 8 of 10 years. In 2018 it lost 41.2% against the market's 82.1%. In 2022 it lost 2.5% against 71.3%. In 2017 it gained 1,521.6% against 2,420.6%. The same pair short-only has a Sharpe of -0.05 and a cumulative return of -74.8%, and long-short has a Sharpe of 1.07. After a top-quintile look-back return, the chance of a top-two-quintile holding return is 52.32% against 40% at random. With a top-10% entry threshold, the Sharpe while invested is 2.14, but it falls to 0.94 over the full period. Rebalancing fully on Mondays gives a Sharpe of 1.40 against 1.09 on Sundays. Cross-sectional momentum, 2017–2023, after costs: 5 of 21 long-short portfolios are fully liquidated. The best are the 1-day/7-day pair (Sharpe 1.31, maximum drawdown 47.3%) and the 14-day/7-day pair (Sharpe 1.28, cumulative 101,218%) against a market Sharpe of 1.01. Both lose 3 of their 7 accounts to liquidation. The 14-day/7-day book at 1x leverage has a Sharpe of 1.42, a cumulative return of 4,786% and no liquidations. Under isolated margin its Sharpe is 1.18. Invested fully on Wednesday, Thursday or Friday it is liquidated. Ten long-short portfolios have mean-return t-statistics above 2.0, but only three have mean log-return t-statistics above 2.0. Six have negative mean log returns despite positive mean returns. Daily returns of a top cross-sectional portfolio have skewness 14.44 and kurtosis 466.27 (log returns: 1.80 and 94.33). Individual coins average daily skewness 2.02 and kurtosis 23.83, against -0.53 and 6.81 for the market. Daily coin returns range from -99.61% to 9,187.42%. Losers that jump to the top quintile have holding-period skewness of 81.54. On Binance futures, the best long-short portfolios have Sharpe ratios of 1.32 and 1.21 against a market Sharpe of 0.82, with most profits earned before 2022. No win rates are reported.

By Chulwoo Han, Byeongguk Kang, Jehyeon Ryu.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4675565>`__

Momentum Earns More the Smaller the Stocks
------------------------------------------

Noax Research No. 3 by Ivan Blanco sorts US stocks on their past 12-month return inside four size groups, from 1966 to 2025. :term:`Momentum` pays in all four groups and much more in small stocks, with a Sharpe ratio rising from 0.39 in mega caps to 1.02 in micro caps. The gap comes mostly from small losers, and most of it is hard to collect after costs.

Our summary: the note revisits an old disagreement in the literature. Hong, Lim and Stein (2000) found momentum weakening as firms get larger, while Israel and Moskowitz (2013) found it in every size group. Both turn out to be right. The premium exists in mega caps, but volatility is about 24-25% a year in every group, so the larger raw premium in small stocks translates directly into higher Sharpe ratios. Splitting the long-short into legs and comparing each with its own size group shows that winners beat their group by a similar 6-9% a year everywhere, whereas losers lag by 3.5% in mega caps and 16.2% in micro caps. About four fifths of the micro-versus-mega gap therefore sits in the short leg, matching the "bad news travels slowly" story for small, thinly covered firms. That is also where the strategy is hardest to implement. After half-spread trading costs (Corwin-Schultz high-low estimate, roughly 35% monthly turnover per leg) the Sharpe gap shrinks sharply. On average 54% of micro-cap losers trade below $5, many of them expensive or impossible to borrow. A borrow fee of 4.9% a year on the micro-cap short leg is enough to bring it down to mega-cap levels, and 8.8% wipes it out. Long-only, the size pattern disappears. The author concludes that a momentum backtest that looks great in small caps should be read with the borrow market in mind. He also notes that residual momentum and volatility scaling, neither tested here, are known improvements over the plain 12-1 signal.

Data and code: Jensen, Kelly and Pedersen (JKP) global factor data for the US, built from CRSP and Compustat, common stocks 1966-2025, monthly rebalancing, price above $1. Momentum is the t-12 to t-1 return. Size groups use NYSE breakpoints (mega above the 80th percentile, large 50-80th, small 20-50th, micro 1-20th). Portfolios are value-weighted top decile minus bottom decile inside each group. No borrow fees or shorting limits are modelled, and no code is released. The data requires WRDS access.

Key metrics: gross long-short returns of 9.3% a year in mega caps (t-stat 3.0), 12.3% in large caps, 17.9% in small caps and 24.8% in micro caps (t-stat 7.9). Compounded, that is 6.5% and 23.8% a year for mega and micro caps. Gross Sharpe ratios are 0.39, 0.50, 0.72 and 1.02. Post-publication (1994-2025) the Sharpe is 0.39 in mega caps and 0.66 in micro caps. Estimated :term:`transaction costs <transaction cost>` are 5.3% a year in mega caps and 15.9% in micro caps. Net Sharpe ratios are 0.16, 0.23, 0.34 and 0.36, and the micro-mega return gap falls from 15.5 to 4.9 points a year. Long-only winners beat their size group by about 2-3% a year after costs, with a Sharpe near 0.2 that is not significantly different from zero. In the 2009 momentum crash the long-short lost 48% in mega caps and 72% in micro caps.

Mentioned by Ivan Blanco in `this discussion <https://www.linkedin.com/posts/ivanblancosanchez_noax-research-no-3-momentum-earns-more-ugcPost-7530572172600401920-pm2x/>`__: "The extra premium in small caps is real in the data and very hard to collect."

By Ivan Blanco, Noax Capital.

`Read the article <https://www.noaxcapital.com/research/momentum-across-size>`__

When Does Momentum Thrive? Business Cycles, Geopolitical Risk, and over 150 Years of UK Equity Returns
------------------------------------------------------------------------------------------------------

This paper asks when momentum thrives and which macroeconomic forces account for its long-run variation. Using a newly assembled monthly dataset covering more than 150 years of UK equity returns, the authors show that momentum persists across radically different market environments but varies systematically with domestic business cycles and external geopolitical risk. Momentum remains profitable in both expansions and recessions and is often stronger in recessions because prior losers underperform more sharply. Lower geopolitical risk predicts stronger subsequent momentum returns after controlling for business-cycle conditions, market returns, and recent market and momentum volatility.

Our summary: The authors, from Queen's Business School in Belfast, build Jegadeesh-Titman decile momentum portfolios (value-weighted, one-month skip) for 16 formation/holding combinations (J, K in 3, 6, 9, 12 months) on UK stocks from 1871 to 2024. They then condition returns on the UK business cycle (Broadberry et al. dating, extended with Chadha-Nolan and OECD data) and the Caldara-Iacoviello UK Geopolitical Risk (GPR) index from 1900. The main finding is that the cyclical behaviour of momentum is a loser-leg story. In recessions, prior losers fall much harder while winners barely move, so the spread widens, and the expansion-recession difference is mostly statistically insignificant. High geopolitical risk works the other way: past losers rebound more strongly the month after a GPR spike, which compresses the spread. Cross-sectional return dispersion falls sharply in high-GPR regimes, so winners and losers become harder to tell apart. The strongest momentum is found in recessions with low GPR during falling markets. The same state turns negative when the market rebounds inside a recession, matching the Daniel-Moskowitz momentum-crash pattern. The low-GPR advantage is clearest for the 12-1 strategy and short-horizon strategies, while longer holding periods are more resilient to high GPR. Momentum survives in all three sub-periods (manual trading 1871-1949, institutional 1950-1996, electronic 1997-2024), although post-1997 results are statistically weaker.

Data and code: The stock data is stitched from the Investor's Monthly Manual (1869-1929), Global Financial Data (1930-1954) and the London Share Price Database (1955-2024), with book values from the Cambridge/DTI Databank, Datastream and Compustat Global. The bottom 10% of stocks by market capitalisation are removed each month. GFD, LSPD, Datastream and Compustat are commercial databases, while the GPR index is free from Matteo Iacoviello's website. No code or assembled dataset is released, and the paper does not model transaction costs, so reproducing it requires licensed data.

Key metrics: The benchmark 12-1 winner-minus-loser portfolio earns 1.16% per month (t = 8.66) over 1871-2024, roughly 14% a year before costs, with a CAPM alpha of 0.94% and a Fama-French three-factor alpha of 1.05% per month. The 12-1 spread averages 1.45% per month in recessions versus 1.15% in expansions (about 17.4% versus 13.8% annualised), and the recession loser leg returns -0.96% per month. A one-unit rise in log GPR predicts a 0.47-0.53 percentage point lower next-month 12-1 return (t between -2.1 and -2.5), driven by the loser leg (coefficient 0.66-0.71, t up to 2.88). Over 1900-2024, the 12-1 spread is 1.88% per month in the lowest GPR quartile versus about 1.0-1.1% in the other quartiles. By joint regime, it is 1.87% per month in recessions with low GPR and 1.05% in expansions with high GPR. In down-market recession months with low GPR it reaches 4.18%, but in up-market months of the same regime it is -1.24%. The full-sample 12-1 market beta is -0.35, falling to -0.68 in low-GPR recessions. The strategy suffers visible drawdowns in the 1930s Great Depression and the 2007-2008 financial crisis, but the paper does not report Sharpe ratios, maximum drawdown or win rate.

Mentioned by Ralph Sueppel in `this discussion <https://x.com/macro_synergy/status/2126217711839756291>`__, where he highlights the short leg's role in recessions and the link between lower geopolitical risk and stronger subsequent momentum returns.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7691978>`__

Same Model, Four Exchanges, Four Different Stories
--------------------------------------------------

Pedma runs the same crypto momentum model on Binance, Kraken, Hyperliquid and Extended and finds large differences between the simulated equity curves, especially between decentralised and centralised exchanges. The author argues the DEX/CEX distinction itself is probably not the root cause. The more likely drivers are second-order effects that newer exchanges create.

The exploratory analysis compares daily returns per exchange, which are mostly aligned. It then drills into early November 2025, when only the Binance book lost over 15% in a day, and traces the divergence to the positions held there. The rest of the analysis is for paid subscribers.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/same-model-four-exchanges-four-different>`__.

Research #20 - Kristjan Kullamägi, an 8-Figure Swing Trader
-----------------------------------------------------------

A profile of Kristjan Kullamägi, who reportedly grew a $9,000 account in 2013 to over $82 million by 2021. It covers his move from day trading to swing trading and his position sizing: positions of about 10-20% of the account, with 0.25-1% of the account at risk per trade.

The article details his breakout setup. It needs a 30-100% move over a few weeks with rising 10, 20 and 50-day moving averages, followed by a two to eight week consolidation. The entry is on the breakout, with a stop at the low of the breakout bar that is never wider than the ATR. The strategy is then backtested on the top 20 cryptocurrencies by market capitalisation, with code for paid subscribers.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-20-kristjan-kullamagi-an>`__.

Traders' Tales #1 - 155% Annual Return Trading Stocks: Mark Minervini
---------------------------------------------------------------------

The first post of the Traders' Tales series, which reviews traders with notable track records. It covers Mark Minervini's results, including 220% a year from 1994 to 2000 and U.S. Investing Championship wins in 1997 and 2021. It also covers his Specific Entry Point Analysis (SEPA) framework, whose five elements are a price uptrend, improving earnings and margins, a catalyst, a low-risk entry base and stop-loss based exits.

The article explains Minervini's four-stage market cycle of neglect, advance, topping and decline, defined relative to the 200-day moving average. He only buys in stage 2, at pivot points such as cup-and-handle breakouts. The article ends with his emphasis on tight stop losses and risk mitigation.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/traders-tales-1-155-annual-return>`__.

Why is the Memecoin Craze Bad for Crypto
----------------------------------------

A data-driven market report arguing that the memecoin boom has weakened crypto momentum. In March 2025, Bitcoin was back at November 2024 price levels and total crypto market capitalisation excluding the top 10 coins was at March 2021 levels. Meanwhile, the number of coins above $100M market capitalisation has grown exponentially, scattering trading volume across many more assets.

Pedma shows how this volume dispersion has made momentum bursts less frequent and less pronounced than in earlier cycles, when attention was concentrated on fewer coins.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/why-is-the-memecoin-craze-bad-for>`__.

Network Momentum across Asset Classes
-------------------------------------

An August 2023 arXiv working paper by Xingyue (Stacy) Pu, Stephen Roberts, Xiaowen Dong and Stefan Zohren of the Oxford-Man Institute of Quantitative Finance. It asks whether momentum spills over between assets in different asset classes and whether that spillover can be traded. Earlier spillover studies needed economic links such as supplier-customer chains or shared analyst coverage, which do not exist between, say, cotton and crude oil. The paper learns the links from prices instead. Each day a graph learning model (Kalofolias, 2016) is fitted to eight momentum features of 64 futures. The model connects assets whose momentum features have moved alike, with non-negative and sparse edge weights. An asset's network momentum is the edge-weighted average of its neighbours' momentum features. A pooled linear regression maps these network features to the next day's volatility-scaled return, and the strategy (GMOM) goes long or short each asset on the sign of the prediction.

Our summary: the eight features follow Lim, Zohren and Roberts (2019). They are volatility-scaled returns over 1 day, 1 month, 3 months, 6 months and 1 year, plus three normalised MACD signals (8/24, 16/48 and 32/96). The graph is solved as a convex problem with CVXPY and MOSEK. Graphs are learned on 1 to 5 years of stacked features and averaged into an ensemble, and the ensemble beats every single lookback. GMOM beats a long-only benchmark, a MACD trend benchmark and the same regression on each asset's own features (LinReg). It does this with the same inputs, so the gain comes from the graph. GMOM and LinReg returns correlate about 65%, and a regression on both feature sets (RegCombo) is slightly better again. The ablations matter most. Links within an asset class contribute more than links across classes, but each kind alone is weaker than both together. A single-class portfolio traded on signals from the cross-class graph beats one whose graph is built from that class alone, in every class. The regressions show a short-term reversal: the 1-month network feature has a negative coefficient. The 1-day feature is positive and significant in every window. For a trader, this is a cheap way to add a cross-asset signal to an existing futures trend book using only prices. The catch is cost. The signal rebalances daily, its turnover is several times that of MACD, and its edge is gone at about 3 basis points per unit of turnover. The headline 22% return and 1.5 Sharpe ratio are before costs, and they come after scaling the portfolio to 15% volatility.

Data and code: daily prices of 64 ratio-adjusted continuous futures from the Pinnacle Data CLC database, 1990-2022. The database lists 33 as commodities, 13 as equity indices, 8 as fixed income and 10 as currencies. The authors note that the Canadian 10-year bond is filed as a currency and keep it there to see whether the graph recovers its bond links, which it does. Models are retrained every five years on an expanding window (first 1990-1999 for training, then 2000-2004 for testing, and so on). The last 10% of each training window is used to grid-search the two graph regularisation parameters. This gives an out-of-sample period of 2000-2022. Positions are volatility-scaled to a 15% target per asset using a 60-day exponentially weighted volatility, then equally weighted. Costs are shown separately as a cost-adjusted Sharpe ratio at 0-5 basis points per unit of turnover. No code is released, and the data is commercial.

Key metrics: out-of-sample 2000-2022, before costs. Raw signals: GMOM had a 7.0% return, 5.2% volatility, a :term:`Sharpe` ratio of 1.36 and a 7.1% :term:`Maximum Drawdown`. LinReg had 4.1%, 4.3%, 0.94 and 8.0%. MACD had 2.5%, 4.8%, 0.52 and 12.1%. Long-only had 3.2%, 5.4%, 0.60 and 20.0%. Rescaled to 15% portfolio volatility: GMOM returned 22.2% with a Sharpe ratio of 1.51, a 19.9% maximum drawdown, a Sortino ratio of 2.42, a Calmar ratio of 1.18 and a daily hit rate of 55.2%. LinReg returned 16.5% with a Sharpe ratio of 1.13 and a 28.5% drawdown. MACD returned 10.3% with 0.70 and 34.2%. Long-only returned 10.8% with 0.73 and 63.3%. RegCombo returned 22.6% with a Sharpe ratio of 1.54. GMOM and LinReg took the same side 72% of the time. GMOM's cost-adjusted Sharpe ratio stays above 0.5 up to 2 basis points and positive up to 3 basis points. At 5 basis points it is −0.67, against −1.05 for LinReg. Average daily turnover is 0.058 for MACD and 0.025 for long-only. GMOM's turnover is shown only in a chart. Graph ablations at 15% volatility: within-class links only gave a Sharpe ratio of 1.21, and cross-class links only gave 0.91 with a 60.7% drawdown. The two correlate 0.51. Each class traded on signals from the cross-class graph, against its own single-class graph: fixed income 1.23 vs 0.78, commodities 0.90 vs 0.81, equities 0.95 vs 0.30 and currencies 0.66 vs 0.16. Single-lookback graphs gave Sharpe ratios from 1.22 (4 years) to 1.44 (1 year), against 1.51 for the ensemble. Across the learned graphs, the Jaccard similarity of edges from one day to the next is generally above 0.99.

By Xingyue (Stacy) Pu, Stephen Roberts, Xiaowen Dong and Stefan Zohren. Oxford-Man Institute of Quantitative Finance and Department of Engineering Science, University of Oxford.

`Read the paper <https://arxiv.org/abs/2308.11294>`__

Residual Momentum
-----------------

David Blitz, Joop Huij and Martin Martens (Robeco, Rotterdam School of Management and Erasmus University Rotterdam; Journal of Empirical Finance 18(3), 2011, pages 506-521) compare ordinary 12-1 month price :term:`Momentum` with :term:`residual momentum <Residual momentum>`. Residual momentum ranks US stocks on the part of their past returns not explained by the Fama-French market, size and value factors. They ask whether removing these factor bets improves the strategy. Ordinary momentum picks up whatever factors did well during the ranking period. After a market rally it is long high-beta stocks, and after a crash it is long low-beta stocks. It therefore loses when the factors reverse. Ranking on stock-specific returns removes most of these exposures.

Our summary: each month the residuals come from a 36-month rolling regression of each stock's excess return on the three factors. The alpha is left out so that returns from 13 to 36 months back cannot slip a long-term reversal into the signal. The signal is the sum of residuals over months t−12 to t−2, divided by their standard deviation over the same window. The portfolio is the equal-weighted top decile minus the bottom decile, held with overlapping 1, 3, 6 or 12-month portfolios. Returns are about the same as ordinary momentum, but volatility is roughly halved, so the Sharpe ratio roughly doubles. The authors attribute about half the risk of ordinary momentum, but only a quarter of its profit, to time-varying factor exposure. Residual momentum also gives up less of its edge over time. It stays profitable in every decade, including 2000-2009, when ordinary momentum lost money. It earns positive returns in recessions. It does not concentrate in small high-beta stocks, and it largely avoids the January loss from tax-loss selling. The two worst episodes for ordinary momentum, 1932 and 2009, were sharp market rebounds that hit its accidental negative beta. For a systematic trader, this paper is the reference for building a momentum signal on factor-model residuals rather than raw returns. The same idea carries to any market with a usable factor model, such as crypto against a market factor. Caveats: there are no transaction costs, results are for an equal-weighted CRSP universe, and the 2000-2009 residual return is positive but not statistically significant.

Data and code: all domestic primary common stocks on NYSE, AMEX and Nasdaq from CRSP, January 1926 to December 2009. Closed-end funds, REITs, unit trusts, ADRs and foreign stocks are excluded, as is any stock-month with a price under $1. Stocks need a full 36-month history. Factor returns come from Kenneth French's data library. Strategy returns run from January 1930 to December 2009. Alphas come from a conditional Fama-French regression that lets factor betas differ after positive and negative formation-period factor returns. Robustness checks cover the Jegadeesh-Titman (J,K) grid, a 6-1 month definition, the largest 10% of stocks, an eight-factor model with five industry principal components, 24 and 60-month estimation windows, and the post-1960 period. No code is released. CRSP needs a subscription.

Key metrics: with a one-month holding period, ordinary momentum returned 10.26% a year with 22.70% volatility and a :term:`Sharpe` ratio of 0.45. Its conditional alpha was 7.98% (t = 4.27). Residual momentum returned 11.20% a year with 12.49% volatility and a Sharpe ratio of 0.90. Its alpha was 10.85% (t = 8.35). For the 3, 6 and 12-month holding periods, ordinary momentum had Sharpe ratios of 0.42, 0.33 and 0.04, against 0.86, 0.73 and 0.42 for residual momentum. At 12 months the ordinary momentum alpha fell to 0.56% a year, while residual momentum still earned 4.13%. Factor regressions explain 34-48% of ordinary momentum's variance and 13-17% of residual momentum's. Ordinary momentum's market beta is −0.34 after down markets and +0.34 after up markets. For residual momentum it is −0.12 after down markets. In 2000-2009 ordinary momentum returned −8.54% a year (t = −1.19) and residual momentum 4.65% (t = 1.18). In the 1930s they returned −0.04% and 13.04%. Ordinary momentum's :term:`Maximum Drawdown` was 85% in the early 1930s, and it took over 19 years to recover. After 2000 it had a drawdown of over 80%, against about 40% for residual momentum. In NBER recessions ordinary momentum returned −8.73% a year and residual momentum 5.62%. In the second half of recessions the figures were −23.91% and 1.24%. Ex-post market betas in 2009 were −0.9 for ordinary momentum and −0.3 for residual momentum. Average January returns were −2.60% for ordinary momentum and −0.32% for residual momentum. Among the largest 10% of stocks, the Sharpe ratios were 0.36 and 0.60. With the 6-1 definition, ordinary momentum had a 5.17% return, 23.22% volatility and a Sharpe ratio of 0.22, against 6.10%, 12.02% and 0.51 for residual momentum. The weakest (J,K) case, J = 6 and K = 9, gave Sharpe ratios of 0.23 and 0.62. Without standardising the residuals, residual momentum returned 11.88% with 13.28% volatility and a Sharpe ratio of 0.89.

By David Blitz (Robeco Quantitative Strategies), Joop Huij (Rotterdam School of Management and Robeco Quantitative Strategies) and Martin Martens (Erasmus University Rotterdam and Robeco Quantitative Strategies).

`Read the paper <https://doi.org/10.1016/j.jempfin.2011.01.003>`__

Understanding Momentum and Reversal
-----------------------------------

Bryan T. Kelly, Tobias J. Moskowitz (both Yale School of Management and AQR Capital Management) and Seth Pruitt (Arizona State University) ask how much of the stock momentum and long-term reversal premia is compensation for time-varying exposure to common risk factors. The paper was published in the Journal of Financial Economics 140(3), 2021, pages 726-743. It starts with a simple fact: past returns forecast a stock's future realised betas. The authors then use the five-factor IPCA model of Kelly, Pruitt and Su (2019), in which each stock's loadings on latent factors are a linear function of 36 characteristics. They compare three return predictors. The first is classic 2-12 month momentum. The second is the model's conditional expected return β'λ, where λ is the average factor return, so all variation comes from changing betas. The third is "residual momentum", the 2-12 month sum of the model's residuals.

Our summary: momentum strongly predicts future market betas. Moving from the 10th to the 90th momentum percentile raises a stock's market beta by about 0.18. With a 6% market premium that explains only about 1.1 percentage points of an 8-9% momentum premium, so a conditional CAPM cannot explain momentum. Momentum also predicts betas on the HML, RMW and CMA factors. Long-term reversal predicts betas with about half momentum's coefficient. Short-term reversal barely predicts betas, which fits the view that it is a liquidity effect. In panel regressions, the model's expected return subsumes momentum and both long-term reversal signals, which lose significance and sometimes change sign. Short-term reversal survives with half its coefficient. Residual momentum is weak and only marginally significant. This is the opposite of Grundy and Martin (2001). The authors show their result comes from rolling 60-month betas on Fama-French factors. Under that misspecified model, residual momentum looks strong. The conclusion holds when momentum, long-term reversal and even all past-return characteristics are removed from the instruments. The model-based long-short portfolio largely avoided the 2009 momentum crash. IPCA saw the momentum and market-beta characteristics become more negatively correlated and adjusted its exposure, while plain momentum stayed short high-beta stocks into the rebound. For a systematic trader, the lesson is that momentum is partly a crude, single-signal proxy for changing factor exposures. A conditional factor model that combines many characteristics extracts that information with more power and smaller tails. Caveats: quintile portfolios are equal-weighted across a universe that includes small stocks, and all returns are gross of costs. The model-based strategy trades three times as much as momentum, and the authors say its gross performance is unlikely to be achieved net of costs. A version without any past-return characteristics trades 10% less than momentum and still earns about 15% a year with a Sharpe of 0.9. The paper explains momentum as exposure to priced factors but does not say what economic risks those factors represent. The underlying method is described in :doc:`Characteristics Are Covariances <./equity-factors>`.

Data and code: the stock returns and 36 characteristics are the Kelly, Pruitt and Su data set from Freyberger, Neuhierl and Weber (2020). The sample runs from 1966 to 2014 and covers 12,813 stocks and 1,403,544 stock-months with all 36 characteristics present. Characteristics are ranked each month and mapped into [-0.5, 0.5]. Daily returns are used to build realised betas. In the out-of-sample tests the model is re-estimated every month on an expanding window, with a first training window of January 1966 to June 1971. The robustness checks use Fama-French five-factor betas, either instrumented with characteristics or from rolling 60-month regressions. Seth Pruitt's `downloads page <https://sethpruitt.net/downloads.html>`__ links to a code and data archive for the paper.

Key metrics: the momentum characteristic predicts one-month realised market beta with a coefficient of 0.23 (t = 11.88). In sample, the equal-weighted Q5-Q1 momentum spread earns 8.29% a year (t = 3.30) with a :term:`Sharpe` ratio of 0.48. Sorting on the model's expected return earns 33.59% a year (t = 16.47) with a Sharpe of 2.39. Residual momentum earns 4.39% (t = 2.09) with a Sharpe of 0.30 (t = 1.88). Out of sample, the three strategies earn 7.30% (Sharpe 0.42), 30.89% (Sharpe 2.29) and 4.74% (Sharpe 0.33, t = 1.96). Monthly panel predictive R² is 0.02% for ranked momentum and 0.32% for the ranked model expected return. It is 0.28% out of sample. Adding momentum to the model does not raise R². In the bivariate regression, the ranked momentum coefficient falls from 0.72 (t = 2.52) to -0.14 (t = -0.42). Short-term reversal's coefficient falls from -2.04 (t = -7.08) to -1.02 (t = -2.76). Momentum's alpha is 9.18% a year (t = 2.95) against the Fama-French five factors and -3.20% (t = -1.23) against the in-sample IPCA factors. Against IPCA factors estimated out of sample it is 2.00% (t = 0.48). Removing momentum and long-term reversal from the instruments leaves an alpha of 5.09% (t = 1.25). Removing all past-return characteristics leaves 0.91% (t = 0.23), while the model strategy still earns 14.97% with a Sharpe of 0.93. With characteristic-instrumented Fama-French betas, residual momentum still earns 7.46% (Sharpe 0.54, t = 3.56). With rolling Fama-French betas, residual momentum has a Sharpe of 0.70 (t = 4.84) and the model-based strategy only 0.23. Out-of-sample IPCA betas predict realised factor betas with slopes close to 1. Over March to May 2009, momentum lost 55.5%, residual momentum 48.7% and the model-based spread 6.8%. The model strategy's worst three-month loss was 11.5%, around the end of the tech boom in early 2000. On quarterly returns, the momentum spread has skewness of -1.32 and the model spread +1.68. Momentum loses money in about one month in three, and in about three Januaries in four. The model strategy loses in about one month in six and never in January.

By Bryan T. Kelly (Yale School of Management and AQR Capital Management), Tobias J. Moskowitz (Yale School of Management and AQR Capital Management) and Seth Pruitt (W.P. Carey School of Business, Arizona State University).

`Read the paper <https://doi.org/10.1016/j.jfineco.2020.06.024>`__

The Cryptocurrency Trend Factor Revisited: Predictive Information, Portfolio Construction, and Pricing Claims
-------------------------------------------------------------------------------------------------------------

Yifei Wang (Hong Kong University of Science and Technology) and Zhenling Pang (Xiamen University) audit the CTREND cryptocurrency trend factor from "A Trend Factor for the Cross Section of Cryptocurrency Returns" by Fieberg, Liedtke, Poddig, Walker and Zaremba, covered above. The paper was posted to arXiv in November 2026 (2611.01951, v1) and also has an SSRN DOI. The authors rebuild the CoinMarketCap data, run the original authors' released MATLAB code and check it line by line. They test five claims: that CTREND predicts returns, has a high Sharpe ratio, adds information beyond the Liu-Tsyvinski-Wu market, size and momentum factors, can replace momentum in a better factor model, and survives in large and liquid coins after trading costs. The authors compare three versions. M0 is the original code. M2 fixes the use of future information and the related settlement rules. M1 is a comprehensive fix that also corrects the indicators, which coins get forecasts, portfolio formation and return accounting.

Our summary: the rebuilt original factor comes close to the published series, with a weekly mean of 3.89% against 3.87% and a correlation of 0.8755 between the rebuilt and released series. The audit found several timing problems. Later observations could leak into earlier weekly fields, and holding-period information affected some formation decisions. Fixing the timing does not destroy the average return. The mean even rises, but volatility rises more and the :term:`Sharpe` ratio falls. The comprehensive fix changes which coins receive a forecast and so which coins end up in the extreme quintiles. The forecasts themselves still correlate about 0.99 on coins both methods cover. The value-weighted extreme legs are very concentrated. In the corrected factor, the largest single short exceeds 25% of the short leg in 217 of 337 weeks. The three largest shorts have a median combined weight of 61.3%. A single coin, INNBCL, has doubtful price quotes and wipes out the corrected factor's average return through two short positions. Excluding it brings back a positive premium with a lower Sharpe ratio. The case for replacing momentum with CTREND weakens sharply and significantly. CTREND still predicts returns in cross-sectional regressions, and some alpha remains in samples that exclude the suspect coins. The practical lessons for anyone trading crypto trend factors are clear. Check point-in-time data and when each coin enters the forecast set. Watch for token redenominations: one COCOS position earned 101 percentage points only because of a 1,000-to-1 unit change. Cap single-name weights in value-weighted quintiles. Treat weekly long-short "net returns" as an upper bound. A rough capacity check puts the median short-leg capacity at about $6,956 at 5% of volume, and borrow availability is not modelled. Four-week holding periods are much weaker than weekly rebalancing.

Data and code: rebuilt CoinMarketCap OHLC, dollar volume and market capitalisation for 10,314 coin IDs from April 28, 2013 to June 11, 2022. The signal combines 28 price and volume technical indicators, which are converted into cross-sectional ranks each week. They feed per-indicator regressions with coefficients averaged over 52 weeks, and an elastic-net combination (CS-C-ENet). The factor is long the top and short the bottom forecast quintile, value-weighted and rebalanced weekly. Stablecoins are excluded, coins need at least $1 million market cap, and the sort needs at least 25 coins. The main comparisons use 337 common weeks from 2015W25 to 2022W22. There are three universes. D0 has no exclusions. D1 drops INNBCL. D2 also drops 27 event-related coins. Costs follow the original long/short fee pairs of 30/40, 40/50 and 50/60 bps on weight changes. Borrow, impact and margin are not modelled. The research code, experiment specifications, selected aggregate results and checks are on `GitHub <https://github.com/msqcxdx/ctrend-revisit-replication>`__. The coin-level CoinMarketCap data are restricted and not included, so a full re-run needs your own data licence and MATLAB.

Key metrics: these are weekly gross returns on 337 common weeks in the full D0 universe. The original version had a 4.07% mean, 14.07% standard deviation and Sharpe 2.08. The timing fix gave 4.25%, 20.73% and Sharpe 1.48. The comprehensive fix gave 0.05%, 39.79% and Sharpe 0.01. Without INNBCL (D1) the three versions give means of 4.05%, 4.07% and 2.66%, with Sharpe 2.08, 1.43 and 1.21. The D2 comprehensive version gives 2.51% and Sharpe 1.10. In D1, the original-to-comprehensive Sharpe change is −0.870 (95% block bootstrap interval −1.433 to −0.255). Weekly alpha against the published market, size and momentum factors goes from 2.77% to 3.06% and then to −1.38% in D0, where it is not significant. In D1 the corrected alpha is 1.455%, with a 95% HAC interval of 0.28% to 2.63%. The maximum squared Sharpe advantage from replacing momentum with CTREND falls from 0.05800 to 0.02398 and then to −0.01850. The total change is −0.07649 (interval −0.12228 to −0.02762, Holm-adjusted p = 0.0036). Rolling 52-week factor allocations give Sharpe ratios of 2.694, 2.522 and 0.873 for the three CTREND models against 1.306 for the market-size-momentum model (D0). In D1 the corrected value is 2.210. The CTREND cross-sectional regression slope is 2.68 (t = 2.98) in D1 and 2.33 (t = 3.14) in D2, against 2.62 (t = 3.93) in the original paper. For the 100 largest coins, mean weekly gross returns go from 2.93% to 3.99% to 1.00% across the three versions. With the comprehensive fix and 30/40 bps fees, mean weekly net returns are −0.87% in D0, 1.77% in D1 (net Sharpe 0.80) and 1.62% in D2. At 50/60 bps, D1 falls to 1.23%, and the confidence interval includes zero. With four-week fixed-member holding in D1, the four starting weeks give weekly means from −0.11% to 1.23%, and no alpha is significant. Weekly rebalancing gives 2.66%. Single positions dominate the extreme weeks. One INNBCL short of 78.92% lost 554.92 percentage points in one week, and one XRP short of 74.53% lost 156.53 points in 2017W50.

By Yifei Wang and Zhenling Pang. Department of Industrial Engineering and Decision Analytics, The Hong Kong University of Science and Technology; School of Management, Xiamen University.

`Read the paper <https://arxiv.org/abs/2611.01951>`__

Up or Down? Short-Term Reversal, Momentum, and Liquidity Effects in Cryptocurrency Markets
------------------------------------------------------------------------------------------

Adam Zaremba, Mehmet Huseyin Bilgin, Huaigang Long, Aleksander Mercik and Jan J. Szczygielski (International Review of Financial Analysis 78, 2021, article 101908, open access) ask whether yesterday's return predicts today's return across cryptocurrencies. Earlier crypto studies disagreed. Studies using broad samples of up to about 1,800 coins found reversal, while studies using about a dozen large coins found :term:`Momentum`. The authors first run daily Fama-MacBeth regressions of returns on lagged returns from 1 to 365 days back. They then sort coins each day into quintiles on the previous day's log return (LRET) and test the long-short spreads against one-, three- and eight-factor crypto models. Finally, they split the universe by market capitalisation and by Amihud illiquidity to find where the sign of the effect changes.

Our summary: almost all of the short-horizon reversal in crypto comes from the most recent day. The t-statistic on the t-1 return is below −120, and other single-day lags show no reliable pattern. Coins that fell most yesterday beat coins that rose most. The effect survives controls for beta, size, the previous week's return, the 20-week return, same-weekday seasonality, idiosyncratic volatility, illiquidity, turnover and three tail-risk measures. It also holds in both halves of the sample and in all 17 Coinpaprika coin categories tested. The sign depends on size and liquidity. Across 50 size buckets the slope is negative for most coins and turns positive only in the largest 2%. That is about 23 coins a day, but on average 94% of total market capitalisation. Small coins have much higher Amihud ratios, and their spreads, estimated from return autocovariance, are several percent. For the largest coins, estimated spreads are close to zero. Splitting on liquidity gives a cleaner result than splitting on size. Among the 2% most liquid coins, yesterday's winners beat yesterday's losers by a statistically significant margin. Among the 2% largest coins, the spread is positive but not significant. The authors attribute the reversal to bid-ask bounce and to temporary price pressure after liquidity shocks, as Medhat and Schmeling (2020) found for stocks. For a systematic crypto trader, the one-day reversal is a microcap and illiquid-coin effect. The very large equal-weighted spreads come from coins with estimated spreads of several percent. Part of the measured reversal is bounce in quoted prices, not a return a trader can capture, and the short leg is often impossible to borrow. The authors themselves say the small market value of these coins limits profits, and they suggest focusing on momentum in tradable coins. Among the most liquid coins, the paper finds a daily continuation of about 0.2-0.3% a day before costs. With only about 23 coins in that group, each quintile holds four or five coins and is rebalanced daily, so fees and spreads would take a large share of that edge. Caveats: the paper reports no transaction costs, turnover, :term:`Sharpe` ratios or drawdowns. All returns are gross, using CoinMarketCap's volume-weighted average price across exchanges. The text calls the big-coin and liquid-coin spreads monthly returns, but the tables label them daily. The share of market capitalisation held by the top 2% is given as more than 90%, 94% and more than 96% in different sections.

Data and code: daily prices, market capitalisations and trading volumes from CoinMarketCap for all listed coins, with returns from 1 January 2015 to 1 March 2021. The start date is when the cross-section first exceeds 150 coins. Coin-days with missing return, volume or market value and zero prices are dropped. Coins need at least 20 weeks of price history, and log returns above 200% in absolute value are winsorised. The final sample has 3,607 coins and 2,700,925 daily return observations, with 1,126 coins a day on average. The risk-free rate is the daily T-bill rate from Kenneth French's data library. Control variables use 20 weeks of daily data. The eight factors are value-weighted univariate quintile long-short portfolios for market, size, 1-week return, 20-week return, seasonality, idiosyncratic volatility, illiquidity and turnover. Spreads are estimated with the Roll (1984) autocovariance method because no spread data exists for such a broad universe. Subperiod, tail-risk, coin-category and split-sample regression results are in the Internet Appendix. No code or data set is released.

Key metrics: all returns are mean daily excess returns. Full sample, value-weighted: the lowest-LRET quintile earned 2.29% a day and the highest −0.67%. The high-minus-low spread was −2.96% a day with a 12.28% daily standard deviation, and alphas ranged from −2.96% to −2.99%. The Patton-Timmermann test found no monotonic pattern (p = 0.84), so the extreme quintiles drive the result. Equal-weighted: 9.69% and −3.30%, for a spread of −12.99% a day with a 4.99% standard deviation and alphas of −12.91% to −12.92%. The equal-weighted spread has a market beta of −0.18. The value-weighted spread loads 0.39 on the 20-week return factor. In equal-weighted bivariate tertile sorts, the spread ranged from −4.39% a day after controlling for illiquidity to −8.33% after controlling for the 1-week return. In Fama-MacBeth regressions the LRET slope is between −0.29 and −0.34. LRET alone explains 9.39% of daily cross-sectional variation on average, and adding all controls raises this only to 14.88%. The previous week's return (−0.36 to −0.49) and the 20-week return (−0.34 and −0.61) also have negative coefficients in the full universe. Smallest 98% by size: the value-weighted spread was −3.84% a day (eight-factor alpha −3.91%), and the equal-weighted spread −13.19%. Largest 2% by size: value-weighted +0.22% (p = 0.171), alpha +0.22% (p = 0.169). Equal-weighted +0.22% (p = 0.115), alpha +0.25% (p = 0.076). Least liquid 98%: value-weighted −1.75% (alpha −1.78%), equal-weighted −7.12% (alpha −7.12%). Most liquid 2%: value-weighted +0.31% (p = 0.007), alpha +0.31% (p = 0.003). The high-LRET quintile earned 0.44% a day against 0.13% for the low quintile. Equal-weighted +0.18% (p = 0.064), alpha +0.20% (p = 0.025). The average Spearman correlation between market capitalisation and the Amihud ratio is −0.83.

By Adam Zaremba (Montpellier Business School and Poznań University of Economics and Business), Mehmet Huseyin Bilgin (Istanbul Medeniyet University), Huaigang Long (Zhejiang University of Finance and Economics), Aleksander Mercik (Wroclaw University of Economics and Business) and Jan J. Szczygielski (Kozminski University and University of Pretoria).

`Read the paper <https://doi.org/10.1016/j.irfa.2021.101908>`__

Reconstructing the Goon Edging Crypto Momentum Strategy
-------------------------------------------------------

Astraeus shares a rule designed to approximate the `Goon Edging vault on Hyperliquid <https://tradingstrategy.ai/vaults/goon-edging>`__. It divides a cross-sectional trend rank and each coin's own trend signal by that coin's volatility raised to the power 1.5, then blends the two in equal proportions. The trend signals use 12- and 120-bar exponential moving averages, about two and twenty days on four-hour bars. A slower 24- and 240-bar basket trend sets the overall direction, with a small standing long bias.

The rule favours lower-volatility coins using inverse-variance weights and applies a 15/N sizing multiplier, where N is the number of coins held. The tilt toward BTC, ETH and HYPE accounts for about 20% of the book before July 2026 and about 35% from then on. Astraeus attributes the small short positions in illiquid altcoins to this tilt. The replica targets 55% annualised portfolio volatility using the book's trailing 60-day realised volatility, with gross leverage capped at 3×.

Astraeus reports a Sharpe ratio of 1.54 for the replica. The attached chart uses Hyperliquid four-hour prices and a 12:00 UTC rebalance. It shows weekly P&L correlations of 0.75 with the vault's flow-adjusted reported P&L and 0.76 with the vault's own positions replayed on Hyperliquid prices. The post leaves trading costs and out-of-sample validation unspecified.

By Astraeus (@AstraeusCap), December 7, 2026.

`Read the post <https://x.com/AstraeusCap/status/2130044169229869403>`__.

Momentum Warns You Before It Crashes
------------------------------------

Noax Research No. 5 by Ivan Blanco replicates Barroso and Santa-Clara (2015), "Momentum has its moments", on the US :term:`momentum` factor from 1927 to October 2026. The rule scales the momentum position each month by the inverse of the factor's own :term:`volatility` over the past six months. At the same overall risk the :term:`Sharpe` ratio rises from 0.45 to 0.87 and the worst month improves from -53% to -27%. The rule still helped in the fifteen years after the original paper's sample, and it does little for the market or the value factor.

Our summary: the note asks why volatility scaling works so well for momentum when it is not specific to momentum. The answer is in how return varies with risk. Sorting all months into fifths by forecast volatility, the market and value earn about the same or more in turbulent months, so scaling down only cuts risk. Momentum earns least when its risk is high: 13.0% a year in its calmest fifth against -2.1% in its most turbulent. Scaling down then removes the months with poor returns as well as the risky ones. This fits Daniel and Moskowitz (2016): a :term:`momentum crash` comes after a bear market, when volatility is high and the losers that momentum is short rebound sharply. Six-month volatility detects that state before the rebound. In August 1932 and April 2009 the rule was already holding between a quarter and two fifths of the plain position. The out-of-sample result is weak statistically, as the author says, but it goes the same way. The market and value results agree with Cederburg, O'Doherty, Wang and Yan (2020), who find that volatility management does not improve most factors out of sample. See `Volatility-Managed Portfolios`_ for the Moreira and Muir (2017) paper that applies the idea across factors.

Data and code: Kenneth French Data Library, monthly and daily, 1927 to October 2026. The momentum factor is built from six value-weighted portfolios sorted on size and on returns from 12 to 2 months before; the market excess return and value (HML) are used for comparison. The forecast is the volatility of the factor's daily returns over the previous 126 trading days, known at the end of the prior month. The managed factor is the plain factor multiplied by target over forecast, rebalanced monthly. Each factor's target is set so the managed version has the same full-sample volatility as the plain one, which changes the scale but not the Sharpe ratio. The fifths of months use the whole sample, so they describe the data and are not a tradable rule. The test covers US stocks only and no code is released.

Key metrics, all gross of costs:

- Full sample, both at 16.3% annual volatility: plain momentum 7.3% a year, Sharpe 0.45; managed momentum 14.2% a year, Sharpe 0.87.
- Worst month -53% plain against -27% managed. Deepest :term:`drawdown` -78% against -40%.
- August 1932: -53% plain, -21% managed. April 2009: -34% plain, -10% managed.
- Original paper's sample (1927-2011): Sharpe 0.49 to 0.94 here, against 0.53 to 0.97 in the paper.
- After the paper (2012 to October 2026): plain 2.3% a year, Sharpe 0.17, worst month -16%; managed 3.9% a year, Sharpe 0.37, worst month -9%. The t-stats are 0.6 and 1.4.
- Momentum by volatility fifth: 13.0% a year and Sharpe 1.64 in the calmest fifth, -2.1% a year in the most turbulent. The market earned 6.5% in its calmest fifth and 10.4% in its most turbulent.
- Same rule on other factors: market Sharpe 0.45 to 0.52, value 0.35 to 0.41, and both slightly worse after 2011.
- Exposure ranged from 0.25 to 4.2 times the plain factor and was above twice in 19% of months. Capping it at twice keeps a Sharpe ratio of 0.83.

Limitations stated by the author: no :term:`transaction costs <transaction cost>` are included, and momentum is expensive to trade. The size changes every month, and :term:`leverage` on a :term:`long-short` portfolio costs money to finance. How much of the gain survives real costs is left open.

Mentioned by Ivan Blanco in `this discussion <https://x.com/iblanco_finance/status/2134952955044360514>`__: "It works for momentum because momentum earns least when its risk is high. The market does not."

By Ivan Blanco, Noax Capital.

`Read the article <https://www.noaxcapital.com/research/momentum-with-managed-risk>`__

Spatio-Temporal Momentum: Jointly Learning Time-Series and Cross-Sectional Strategies
-------------------------------------------------------------------------------------

The paper combines two kinds of momentum in one model. :term:`Time-series momentum` looks at each asset's own past returns, and :term:`cross-sectional momentum <Cross-sectional momentum>` compares assets with each other. One network sees the features of every asset and outputs all positions at once, trained directly on the portfolio :term:`Sharpe` ratio.

Our summary: the simplest model wins. A single layer with a penalty that pushes unhelpful weights to zero beats deeper networks, including an LSTM. The authors' explanation is data scarcity: a model that handles all assets together gets one training example per day, while a model that treats each asset separately gets one per asset per day. The simple model is also easy to inspect, since each weight shows how one asset's feature affects another asset's position.

Data and code: 46 US financial-sector stocks tested over 1995-2022, and 12 equity index futures tested over 2008-2020. We did not find an official code release.

Key metrics, before costs and at 15% target volatility:

- US stocks: Sharpe ratio of 2.61 with a 30.1% maximum drawdown for the single-layer model. A Deep Momentum Network, which treats each asset separately, does better at 2.92. Long only has 0.84.
- Equity index futures: 2.07 with a 24.4% maximum drawdown, against 0.34 for the Deep Momentum Network and 0.46 for long only.
- Costs on US stocks: the Sharpe ratio falls to 1.69 at 5 basis points and 0.76 at 10, which is below long only. Training with a turnover penalty raises these to 1.98 and 1.27.

The futures result varies a lot between training runs, with a standard deviation of 0.50 in the Sharpe ratio.

By Wee Ling Tan, Stephen Roberts, and Stefan Zohren.

`Read the paper <https://arxiv.org/abs/2302.10175>`__

Market Intraday Momentum
------------------------

The paper that documented intraday :term:`momentum <Momentum>` in the US stock market. Using high-frequency data on the S&P 500 ETF (SPY), the authors show that the first half-hour return, measured from the previous day's close to 10:00, predicts the return of the last half-hour of the trading day. The effect is statistically and economically significant and holds out of sample.

Our summary: the first half-hour is when overnight news is absorbed, with high volume and volatility. Activity then quiets down until the last half-hour, when volume and volatility rise again. The return of the second-to-last half-hour adds independent predictive power, and the two predictors together roughly double the fit. Predictability is stronger on days when the first half-hour is volatile, on high-volume days, in recessions, during the 2008–2009 financial crisis, and on days with major macroeconomic news releases. The authors offer two explanations. Institutions that rebalance infrequently may trade in both the first and last half-hours in the same direction. Investors who learn the morning's information late may trade it near the close to avoid overnight risk. The pattern also appears in ten other heavily traded ETFs covering the Dow, Nasdaq, Russell 2000, financials, real estate, bonds and international equities, and is often stronger in the less liquid ones.

Data and code: trade and quote data for SPY from February 1993 to December 2013, excluding days with fewer than 500 trades, plus ten other ETFs. Macroeconomic release dates come from public sources. Results also hold for S&P 500 futures. No code is provided.

Key metrics:

- Predictive R² of the first half-hour return on the last half-hour return: 1.6%, rising to 2.6% with the second-to-last half-hour added. Out-of-sample R² is 1.4% and 2.0%.
- On high-volatility days, the combined R² rises to 3.3%. During the financial crisis (December 2007 – June 2009) the first-half-hour predictor alone reaches 4.1% and the combined R² 6.9%.
- A timing strategy that trades the last half-hour in the direction of the first half-hour returns 6.67% a year with 6.19% volatility, a :term:`Sharpe` ratio of 1.08. Buy-and-hold over the same period returns 6.04% with 20.57% volatility, a Sharpe of 0.29.
- For a mean-variance investor with a risk aversion of 5, the certainty-equivalent gain is 6.02% a year, or 6.18% with both predictors. The outperformance stays significant after reasonable transaction costs.

Cited in `this YRT Capital note <https://yrtcapital.xyz/research/layered-book.html>`__ as the source of the edge in its QQQ 5-minute strategy, which trades in the direction of the opening move.

By Lei Gao, Yufeng Han, Sophia Zhengzi Li and Guofu Zhou. Published in the *Journal of Financial Economics* 129(2), 2018.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2440866>`__

Hedging Demand and Market Intraday Momentum
-------------------------------------------

A follow-up to `Market Intraday Momentum`_ that extends the effect to more than 60 futures markets and offers a mechanism for it. The return from the previous close until 30 minutes before the close predicts the return of the last 30 minutes in equity index, bond, commodity and currency futures. The authors link this to hedging: market makers who are short gamma must buy when prices rise and sell when they fall.

Our summary: the paper changes both the signal and the explanation. Gao et al. use the first half-hour return, while this paper finds that the return over the whole rest of the day is the better predictor in every asset class except currencies. Three pieces of evidence point to hedging. For the S&P 500, the effect is most pronounced when option market makers are net short gamma. It is also linked to the rebalancing needs of leveraged ETFs, which must trade in the direction of the day's move near the close. Finally, the last half-hour's move reverses over the next three days, as expected from temporary price pressure but not from informed trading. The reversal is not significant in currencies.

Data and code: intraday data for 17 equity index, 16 government bond, 21 commodity and 8 currency futures, December 1974 – May 2020. The authors thank SqueezeMetrics for providing data. No code is provided.

Key metrics, for a strategy that trades the last half-hour in the direction of the rest-of-day return:

- Equity index futures: 6.86% a year at 3.96% volatility, a :term:`Sharpe` ratio of 1.73. The first-half-hour signal gives 1.07 and buy-and-hold 0.51.
- Government bonds: Sharpe 1.62. Commodities: 1.42. Currencies: 0.87.
- Success rates are only 53-56%, so the edge comes from many small bets.
- These figures are before trading costs, which matter for a strategy that trades every day. The authors report that the S&P 500 futures strategy keeps a positive net Sharpe ratio at a cost of one tick.

By Guido Baltussen, Zhi Da, Sten Lammers and Martin Martens. Published in the *Journal of Financial Economics* 142(1), 2021.

`Read the paper <https://doi.org/10.1016/j.jfineco.2021.04.029>`__

Breaking Down Momentum Strategies
---------------------------------

A broad guide to improving :term:`momentum` strategies, which buy recent winners and sell recent losers or follow trends. It suits newer systematic traders, as the author considers momentum the best place to start. A reading list is included.

Our summary: simple momentum works to a degree, and the improvements mostly remove unwanted bets. Ranking raw returns can turn into a bet on :term:`beta` that flips between bull and bear markets, so returns should be adjusted for it. Smooth price moves are preferred to sudden jumps, because news-driven moves are more likely to reverse. Volatility targeting and cost-aware rebalancing help to control risk and :term:`turnover`. A market regime filter may reduce exposure to a :term:`momentum crash`. The author's strongest advice is to combine :term:`time-series momentum` with relative momentum, across many lookbacks and markets, rather than search for one best version. Drift after news shocks is treated as a separate and harder trade.

The author estimates that a widely diversified long-term momentum book can reach a Sharpe ratio of about 1.5-2.0, and that going higher is difficult without shorter timeframes. They cite losses of more than 90% for equity momentum around 2008 and warn against backtests that leave such periods out. These figures are stated rather than demonstrated, and the article contains no backtest of its own. The suggested 90-day regime filter for crypto is a rule of thumb.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, April 4, 2023.

`Read the blog post <https://www.algos.org/p/breaking-down-momentum-strategies>`__.

Timeframe Crowding - An Interesting Effect
------------------------------------------

A short experiment, with Python code and free Yahoo Finance data, on whether popular lookback periods work better in :term:`momentum` strategies. It is for readers who want a research idea to extend.

Our summary: much of the momentum literature uses lookbacks of 6, 9 or 12 months. The author asks whether lookbacks that are multiples of three do better simply because many traders use them. The idea is that crowding can support a trade as well as erode it. They run one simple strategy on S&P 500 shares from 2010 to 2022, changing only the lookback from 3 to 36.

The average :term:`Sharpe` ratio was 0.57 for multiples of three, 0.53 for other periods and 0.67 for multiples of twelve. Six months was an exception and did poorly. The author calls the effect very noisy and unproven, and suggests testing other markets and strategies. They also admit that the strategy, largely written by ChatGPT, ignores costs and uses a fixed list of shares, which introduces :term:`survivorship bias`.

We would add a stronger caution. In our reading, the published code applies the lookback to daily returns, so a setting of 12 appears to mean 12 trading days, not 12 months. If the chart was made with this code, it does not test the monthly claim. The gap between 0.57 and 0.53 is also small, and no significance test is given.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, May 19, 2023.

`Read the blog post <https://www.algos.org/p/timeframe-crowding-an-interesting>`__.
