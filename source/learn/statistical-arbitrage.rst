.. meta::
   :description: Research papers and posts on statistical arbitrage, pairs trading, cointegration, and relative-value strategies.

Statistical Arbitrage
~~~~~~~~~~~~~~~~~~~~~~

Statistical arbitrage encompasses a broad family of market-neutral strategies that exploit temporary mispricings between related assets. The classic implementation is pairs trading, where two historically correlated assets are traded when their price spread diverges beyond a statistical threshold, with the expectation of mean reversion. More advanced implementations extend this to baskets of assets, factor residuals, and machine learning-driven signal extraction. Statistical arbitrage differs from simple mean reversion in that it explicitly exploits cross-asset relationships and aims for market neutrality.

This collection covers the full spectrum of statistical arbitrage research: the seminal distance-method papers that established the field, cointegration-based approaches using Engle-Granger and Johansen tests, deep learning frameworks that extract arbitrage signals from factor residuals, reinforcement learning for optimal execution timing, clustering methods for portfolio construction, and applications to cryptocurrency and international markets. The coverage spans from theoretical foundations to practical implementation details including transaction cost modeling and execution mechanics.

Related topics include :doc:`Mean Reversion <./mean-reversion>` for single-asset reversion strategies, :doc:`Order Flow <./order-flow>` for microstructure-driven signals used alongside stat arb, and :doc:`Cryptocurrency <./cryptocurrency>` for digital asset applications.

.. _example-pairs-trading-performance-of-a-relative-value-arbitrage-rule:

Pairs Trading: Performance of a Relative-Value Arbitrage Rule
-------------------------------------------------------------

The paper that established the distance method for pairs trading on U.S. equities. Using data from 1962 to 2002, the authors show that pairs selected by minimum distance between normalized price series deliver approximately 11% annualized excess returns with a Sharpe ratio around 1.5 and near-zero market beta. This is the most-cited empirical foundation for statistical arbitrage and remains a standard benchmark for all subsequent methods.

By Evan Gatev, William N. Goetzmann, and K. Geert Rouwenhorst.

The methodology operates in two stages: a 12-month formation period matching all liquid stocks by minimizing the sum of squared deviations between normalized cumulative total return indices, followed by a 6-month trading period where positions open when prices diverge by more than two historical standard deviations and close upon convergence. The top 5 pairs portfolio earns an average 6-month excess return of 5.98% on committed capital. Pairs portfolio returns have low volatility (4-6% annualized), are uncorrelated with the S&P 500, and exhibit high Sharpe ratios. Fama-French three-factor regressions show intercepts remain significantly positive, indicating returns are not explained by standard risk factors.

`Read the paper <https://doi.org/10.1093/rfs/hhj020>`__

.. _example-statistical-arbitrage-in-the-u-s-equities-market:

Statistical Arbitrage in the U.S. Equities Market
--------------------------------------------------

The foundational paper on modern PCA-based statistical arbitrage. The authors study model-driven statistical arbitrage strategies in U.S. equities, generating trading signals using Principal Component Analysis and sector ETFs. Residual (idiosyncratic) stock returns are modeled as a mean-reverting process, leading naturally to contrarian trading signals. Back-testing over 1997-2007 shows PCA-based strategies generally outperform ETF-based strategies, yielding Sharpe ratios of 1.1-1.5 after transaction costs. This paper established the framework that most subsequent stat arb research builds upon.

By Marco Avellaneda and Jeong-Hyun Lee (NYU Courant, 2008).

Our summary: stock returns are decomposed into systematic and idiosyncratic components, with risk factors taken either from PCA eigenportfolios of the return correlation matrix or from 15 sector ETFs. The residual is fitted as an Ornstein-Uhlenbeck process on a fixed 60-day window (roughly one earnings cycle) and converted into a dimensionless s-score; trades open when the residual deviates 1.25 standard deviations from equilibrium and close at 0.5, uniformly across all stocks with market capitalisation above USD 1 billion at the trade date (avoiding survivorship bias). The paper finds the number of PCA factors needed to explain about 50% of return variance drifts between 10 and 30 and varies inversely with the VIX, and that mean-reversion strategies work best when relatively few factors suffice. A dedicated section reproduces the Khandani-Lo analysis of the August 2007 quant meltdown: sector-level P&L shows Technology and Consumer Discretionary were hit harder than Financials and Real Estate, lending support to the portfolio "unwinding" theory, and at comparable 2+2 leverage the PCA book drew down about 5% versus 10% for the ETF book.

Data: daily end-of-day U.S. equity prices 1996-2007 (some variants start in 2002), universe of stocks above USD 1 billion market capitalisation, with a flat 5 bps per-trade (10 bps round-trip) transaction cost assumption. No code is provided, but the appendix documents the Ornstein-Uhlenbeck estimation and s-score formulas in enough detail for reproduction.

Key metrics: PCA-based strategies average an annual Sharpe ratio of 1.44 net of costs over 1997-2007 but only 0.9 during 2003-2007; sector-ETF strategies reach Sharpe 1.1 over 1997-2007 with a similar post-2002 decay. Weighting signals in "trading time" (inversely proportional to daily volume) lifts the ETF strategy to Sharpe 1.51 over 2003-2007. During the August 2007 liquidity crisis the strategies at 2+2 leverage suffered roughly 5-10% drawdowns within days before recovering.

Mentioned by Matias Scalbi in `this discussion <https://x.com/MatiasScalbi/status/2065214621531902254>`__, and this is what people say about it: the paper "brought serious math to mean reversion" and formalised the strategy behind countless trading bots. The thread highlights the honest reporting — the Sharpe decay from 1.44 to 0.9 after 2003 as the trade got crowded — and the August 2007 chapter as the most valuable parts, concluding that the real risk is not in the formula but in how many people hold the same position when everyone runs for the exit.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1153505>`__

Review of Statistical Arbitrage, Cointegration, and Multivariate Ornstein-Uhlenbeck
-------------------------------------------------------------------------------------

A classic tutorial introducing the multivariate Ornstein-Uhlenbeck process and its relationship to cointegration and statistical arbitrage. The paper provides a geometrical interpretation of the dynamics, illustrates applications to swap contract strategies, and includes fully documented MATLAB code. An essential reference for understanding the mathematical foundations of cointegration-based stat arb.

By Attilio Meucci (ARPM).

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1404905>`__

Statistical Arbitrage Pairs Trading Strategies: Review and Outlook
------------------------------------------------------------------

A comprehensive survey covering more than 90 papers across five categories: distance, cointegration, time-series, stochastic control, and other approaches. The review concludes that cointegration and stochastic control methods often excel in out-of-sample tests. An essential starting point for anyone entering the field, providing a structured map of the entire statistical arbitrage literature up to 2017.

By Christopher Krauss.

`Read the paper <https://www.econstor.eu/bitstream/10419/116783/1/833997289.pdf>`__

A Survey of Statistical Arbitrage Pairs Trading: Non-ML Methods, 2016-2023
---------------------------------------------------------------------------

An updated survey reviewing over 100 non-ML statistical arbitrage papers published between 2016 and 2023, categorizing them into distance, cointegration, stochastic control, and other approaches. The review highlights strengths like simplicity (distance methods) versus adaptability (stochastic control), while noting weaknesses such as spurious pairs or parameter sensitivity.

By Sun (University of Warsaw Working Paper 2025-19).

`Read the paper <https://ideas.repec.org/p/war/wpaper/2025-19.html>`__

Deep Learning Statistical Arbitrage
------------------------------------

Statistical arbitrage exploits temporal price differences between similar assets. This paper develops a unifying conceptual framework for statistical arbitrage and a novel data-driven solution. The approach constructs arbitrage portfolios of similar assets as residual portfolios from conditional latent asset pricing factors, extracts time series signals using a convolutional transformer, and uses these signals to form an optimal trading policy that maximizes risk-adjusted returns under constraints. The comprehensive empirical study on daily US equities shows high compensation for arbitrageurs to enforce the law of one price, with consistently high out-of-sample mean returns and Sharpe ratios that substantially outperform benchmark approaches.

By Jorge Guijarro-Ordonez, Markus Pelger, and Greg Zanotti.

`Read the paper <https://arxiv.org/abs/2106.04028>`__

Attention Factors for Statistical Arbitrage
--------------------------------------------

A framework that jointly identifies similar assets through factors, identifies mispricing, and forms a trading policy maximizing risk-adjusted performance after trading costs. The Attention Factors are conditional latent factors learned from firm characteristic embeddings that allow for complex interactions. Time-series signals are extracted from residual portfolios using a general sequence model. On top-500 U.S. stocks (1998-2021), the model achieves gross Sharpe 3.97-4+, net Sharpe 2.28-2.3 after 5bp costs, annualized returns of 9.5-16%, and low beta.

By Elliot L. Epstein, Rose Wang, Jaewon Choi, and Markus Pelger.

Mentioned by `@quantbeckman in this discussion <https://x.com/quantbeckman/status/2032724928307331339>`__.

`Read the paper <https://arxiv.org/abs/2510.11616>`__

A Deep Learning Approach for Trading Factor Residuals
------------------------------------------------------

A replication and extension of the Deep Learning Statistical Arbitrage methodology, applied to a more recent out-of-sample period from 2016 to 2024. The authors adhere strictly to point-in-time principles and ensure no information leakage, following the same data pre-processing, factor modeling, and deep learning architectures (CNN, LSTM, Transformer). The study examines whether the DLSA framework's strong historical performance persists in more recent market conditions.

By Wo Long and Victor Xiao.

`Read the paper <https://arxiv.org/abs/2412.11432>`__

End-to-End Policy Learning of a Statistical Arbitrage Autoencoder Architecture
-------------------------------------------------------------------------------

This paper studies Autoencoder architectures as a generalization of classical StatArb, first using a standard Autoencoder trained on U.S. stock returns to derive strategies based on the Ornstein-Uhlenbeck process, then introducing a novel end-to-end architecture that jointly learns the latent factor structure and the trading policy. On CRSP daily U.S. equities (2000-2022), the end-to-end AE Policy achieves a best Sharpe ratio of 1.81 with 6.24% mean return and 3.46% volatility (pre-cost).

By Fabian Krause and Jan-Peter Calliess.

`Read the paper <https://arxiv.org/abs/2402.08233>`__

Advanced Statistical Arbitrage with Reinforcement Learning
----------------------------------------------------------

An innovative model-free reinforcement learning framework for statistical arbitrage. For spread construction, the authors establish an empirical reversion time metric and optimize asset coefficients by minimizing mean reversion time. In the trading phase, a reinforcement learning framework identifies optimal mean reversion trading strategies. On 10 S&P 500 pairs (2022-2023), the RL method achieves cumulative P&L of 37.76% on MSFT-GOOGL and 48.82% on OXY-XOM.

By Boming Ning and Kiseop Lee.

`Read the paper <https://arxiv.org/abs/2403.12180>`__

Finding Moving-Band Statistical Arbitrages via Convex-Concave Optimization
--------------------------------------------------------------------------

A new method for finding statistical arbitrages that can contain more assets than just the traditional pair. The problem is formulated as seeking a portfolio with the highest volatility, subject to its price remaining in a band and a leverage limit. On CRSP US stocks (2010-2023), moving-band stat-arbs yield 70% profitable portfolios with average annualized return 15% and Sharpe 0.84.

By Kasper Johansson, Thomas Schmelzer, and Stephen Boyd (Stanford).

`Read the paper <https://arxiv.org/abs/2402.08108>`__

A Markowitz Approach to Managing a Dynamic Basket of Moving-Band Statistical Arbitrages
----------------------------------------------------------------------------------------

Building on the moving-band statistical arbitrage framework, this paper considers the problem of managing a portfolio of MBSAs using Markowitz-inspired optimization. On CRSP US stocks (2010-2023) with realistic costs, the portfolio achieves 19% annualized return, 12% volatility, Sharpe ratio 1.61, maximum drawdown 15%, and very low S&P 500 correlation (15%).

By Kasper Johansson, Thomas Schmelzer, and Stephen Boyd (Stanford).

`Read the paper <https://arxiv.org/abs/2412.02660>`__

Optimal Entry and Exit with Signature in Statistical Arbitrage
--------------------------------------------------------------

This paper explores optimal timing strategies for trading price spreads exhibiting mean-reverting characteristics using a sequential optimal stopping framework and a refined signature optimal stopping method. On simulated OU paths and real U.S. pairs (e.g., UAL-DAL 2022), it achieves higher cumulative returns (e.g., 42% vs. 9.6% baseline) and better Sharpe ratios with fewer but higher-quality trades.

By Boming Ning, Prakash Chakraborty, and Kiseop Lee.

`Read the paper <https://arxiv.org/abs/2309.16008>`__

On Statistical Arbitrage Under a Conditional Factor Model of Equity Returns
---------------------------------------------------------------------------

A conditional factor model for a multivariate portfolio of U.S. equities in the context of statistical arbitrage trading. A state space framework underlies the factor model whereby asset returns are assumed to be a noisy observation of a linear combination of factor values and latent factor risk premia. Filter and state prediction estimates are retrieved online, and large deviations represent candidate mean reversion trades.

By Trent Spears, Stefan Zohren, and Stephen Roberts (Oxford).

`Read the paper <https://arxiv.org/abs/2309.02205>`__

Statistical Arbitrage in Rank Space
------------------------------------

Equity market dynamics are investigated in rank space where stocks are indexed by their capitalization ranks rather than company names. Using PCA residuals and either OU parametric or CNN-Transformer neural networks, rank-space neural networks produced 206% gross annualized returns and Sharpe 9.04 (2007-2022); net of 2bp costs, this fell to 35.68% returns and Sharpe 3.28, vastly outperforming name-space equivalents.

By Y.-F. Li and G. Papanicolaou (Stanford).

Mentioned by Vivek V Rao in `this discussion <https://x.com/VivekVRao1/status/1881003820203360384>`__.

`Read the paper <https://arxiv.org/abs/2410.06568>`__

Correlation Matrix Clustering for Statistical Arbitrage Portfolios
------------------------------------------------------------------

A framework to construct statistical arbitrage portfolios with graph clustering algorithms. Various clustering methods partition the correlation matrix of market residual returns into clusters, then mean-reverting stat arb portfolios are constructed and evaluated within each cluster. Five clustering algorithms are explored, generating profitable trading strategies with over 10% annualized returns and statistically significant Sharpe ratios above one.

By Alvaro Cartea, Mihai Cucuringu, and Qi Jin (Oxford).

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4560455>`__

Statistical Arbitrage in Multi-Pair Trading Strategy Based on Graph Clustering Algorithms in US Equities Market
----------------------------------------------------------------------------------------------------------------

A framework combining graph clustering (SPONGE on residuals) with quantitative and machine learning methods, including the Kelly criterion and an ensemble of ML classifiers. On S&P 500 constituents (2000-2022), the approach delivers 49% annualized returns and information ratio 1.30 out-of-sample after 5bp costs.

By Adam Korniejczuk and Robert Slepaczuk.

`Read the paper <https://arxiv.org/abs/2406.10695>`__

A Hidden Markov Model for Statistical Arbitrage in International Crude Oil Futures Markets
------------------------------------------------------------------------------------------

Statistical arbitrage strategies applied to international crude oil futures markets, extending classical pairs trading to three cointegrated futures (Brent, WTI, and Shanghai). The cointegration spread is modeled as a mean-reverting regime-switching process modulated by a hidden Markov chain, with online filter-based parameter estimators enabling adaptive trading strategies.

By Viviana Fanelli, Claudio Fontana, and Francesco Rotondi.

`Read the paper <https://arxiv.org/abs/2309.00875>`__

Diversified Statistical Arbitrage: Dynamically Combining Mean Reversion and Momentum Strategies
-------------------------------------------------------------------------------------------------

A quantitative investment strategy combining mean reversion and momentum strategies to construct a diversified statistical arbitrage approach. The mean reversion strategy decomposes stock returns into market and idiosyncratic components using PCA. The momentum strategy uses technical trading rules to trade at the industry sector level. Dynamic portfolio optimization rebalances exposures as the market environment changes.

By James Velissaris.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1666799>`__

Statistical Arbitrage in Options Markets by Graph Learning and Synthetic Long Positions
----------------------------------------------------------------------------------------

This paper targets options markets using graph learning (RNConv architecture incorporating tree structures on tabular features) and synthetic long-short arbitrage (SLSA) positions neutral to Black-Scholes risks. On KOSPI 200 index options, RNConv outperforms GCN/SAGE/GAT baselines; SLSA delivers consistent positive P&L with average information ratio 0.1627 and hit rates above 57%.

By Hong and Klabjan.

`Read the paper <https://arxiv.org/abs/2508.14762>`__

Graph Learning for Foreign Exchange Rate Prediction and Statistical Arbitrage
-----------------------------------------------------------------------------

Applies graph learning methods to foreign exchange rate prediction in the context of statistical arbitrage. The graph structure captures dependencies between currency pairs, enabling identification of mispricing opportunities in FX markets. On ten of the most traded currencies, the FXSA method achieves a 61.89% higher information ratio and 45.51% higher Sortino ratio compared to benchmark.

`Read the paper <https://arxiv.org/abs/2508.14784>`__

LLMs for Time Series: an Application for Single Stocks and Statistical Arbitrage
----------------------------------------------------------------------------------

Tests the Chronos LLM for single-stock and long/short stat-arb portfolios on large U.S. equities (2002-2016). Pretrained and fine-tuned versions generate gross Sharpe ratios up to 3.97 on PCA residuals, outperforming autoARIMA but trailing specialized CNN-Transformer benchmarks. Alpha is strongest pre-2008, highlighting market-efficiency evolution, yet confirms LLMs can extract signals from near-random time series.

By Valeyre and Aboura.

`Read the paper <https://arxiv.org/abs/2412.09394>`__

Statistical Arbitrage in Polish Equities Market Using Deep Learning Techniques
-------------------------------------------------------------------------------

Adapts the Avellaneda-Lee framework to Polish equities (WIG20/mWIG40, 2017-2020) using PCA eigenportfolios, sector ETFs, or stacked LSTMs for replication. PCA delivers approximately 20% cumulative returns and annualized Sharpe up to 2.63 (2017-2019); ETFs alone remain profitable (approximately 5% annual) during the 2020 COVID recession while PCA/LSTM incur losses.

By Adamczyk and Dabrowski.

`Read the paper <https://arxiv.org/abs/2512.02037>`__

Statistical Arbitrage Risk Premium by Machine Learning
------------------------------------------------------

Investigates whether machine learning methods can identify a statistical arbitrage risk premium in financial markets. On CRSP US equities (1976-2020), the high-SAR minus low-SAR spread earns 1.101% per month, robust to Fama-French factor controls.

By Leung and Tam.

`Read the paper <https://arxiv.org/abs/2103.09987>`__

Harnessing Deep Q-Learning for Enhanced Statistical Arbitrage in High-Frequency Trading
----------------------------------------------------------------------------------------

Applies Deep Q-Learning to statistical arbitrage in high-frequency trading settings. The reinforcement learning agent learns to exploit short-lived mean-reversion opportunities at high frequency, adapting its trading policy dynamically to changing market microstructure conditions.

`Read the paper <https://arxiv.org/abs/2311.10718>`__

Statistical Arbitrage in Cryptocurrency Markets
------------------------------------------------

A landmark high-frequency study applying random forest classifiers to minute-binned cryptocurrency data. Using 40 liquid coins (Jan-Sep 2018), the strategy delivers 7.1 basis points per day net of 15 bps round-trip costs — annualizing to approximately 29% with Sharpe 2.55 and MDD -2.4%. Past 60-minute returns emerge as the strongest predictors.

By Nick Fischer, Christopher Krauss, and Alexander Deinert.

`Read the paper <https://www.mdpi.com/1911-8074/12/1/31>`__

Constructing Cointegrated Cryptocurrency Portfolios for Statistical Arbitrage
------------------------------------------------------------------------------

Foundational work applying cointegration to cryptocurrency markets using Engle-Granger and Johansen tests to form multi-coin portfolios. On daily Coinbase prices (Dec 2017-Jun 2018) for BTC, ETH, LTC, and BCH, the basic strategy at 1.5-sigma threshold produces an annualized Sharpe of 109 (with zero transaction cost assumption).

By Tim Leung and Hung Nguyen.

`Read the paper <https://www.emerald.com/insight/content/doi/10.1108/SEF-08-2018-0264/full/html>`__

Evaluation of Dynamic Cointegration-Based Pairs Trading Strategy in the Cryptocurrency Market
----------------------------------------------------------------------------------------------

Advances high-frequency crypto pairs trading with minute-binned BitMEX data (Sep 2018-Oct 2019). The authors calibrate Ornstein-Uhlenbeck half-lives for optimal look-back windows and test three scenarios: single pairs (Engle-Granger/KSS), multi-coin baskets (Johansen), and all-pairs. Basket trading yields the strongest results: total P&L 1.44 XBT, Sharpe 7.94.

By Jan Tadi and Igor Kortchemski.

`Read the paper <https://arxiv.org/abs/2109.10662>`__

Copula-Based Trading of Cointegrated Cryptocurrency Pairs
---------------------------------------------------------

Introduces non-parametric dependence modeling to crypto stat arb using hourly Binance USDT-margined futures (2021-2023, 20 pairs, 104 monthly cycles). After Engle-Granger/KSS cointegration screening and copula fitting, annualized returns reach 35-37% with Sharpe approximately 0.95.

By Jan Tadi and Jiri Witzany.

`Read the paper <https://arxiv.org/abs/2305.06961>`__

High-Frequency Trading of Cryptocurrencies Through Short-Term Cointegration Pairs-Trading Strategies
------------------------------------------------------------------------------------------------------

A dedicated high-frequency study on 1-minute Binance data resampled to 60-second intervals (May-Sep 2018, 17 USDT pairs). The Johansen-assisted version averages 6.81% weekly returns versus 5.97% for pure Engle-Granger.

By Lennart de Bruijn (Erasmus University, in collaboration with Blocktraders HFT firm).

`Read the paper <https://thesis.eur.nl/pub/47732/Bruijn-de.pdf>`__

Reinforcement Learning Pair Trading: A Dynamic Scaling Approach
---------------------------------------------------------------

Applies actor-critic reinforcement learning agents (A2C, PPO, SAC, DQN) to 1-minute Binance BTC-GBP/EUR pairs, learning timing, direction, and position sizing. Traditional Gatev-style pairs trading yields 8.33% annualized; RL variants reach 9.94-31.53%.

By Harry Yang and Akhtar Malik.

`Read the paper <https://arxiv.org/abs/2407.16103>`__

.. _example-altcoin-bitcoin-arbitrage:

Altcoin-Bitcoin Arbitrage
--------------------------

Focuses on cross-sectional mean-reversion driven by prior-day momentum using daily open-to-close returns. Long low-momentum altcoins versus short Bitcoin produces Sharpe ratios up to 14.65 in illiquid tiers, though capacity is constrained by market impact.

By Zura Kakushadze and Willie Yu.

`Read the paper <https://arxiv.org/abs/1903.06033>`__

Trading and Arbitrage in Cryptocurrency Markets
------------------------------------------------

This paper studies the efficiency and price formation of cryptocurrency markets. The authors document large, recurrent arbitrage opportunities across exchanges, with price deviations much larger across countries than within countries, highlighting the role of capital controls in limiting arbitrage capital flows. The common component of signed volume on each exchange explains approximately 80% of Bitcoin returns, while idiosyncratic components help explain arbitrage spreads between exchanges.

Price deviations across countries co-move and widen during periods of large Bitcoin appreciation, with countries exhibiting higher Bitcoin premia over the US price seeing the largest arbitrage deviations. The paper provides foundational evidence that Bitcoin's price formation is heavily flow-driven, resembling foreign exchange markets more than equities.

By Igor Makarov and Antoinette Schoar. Published in Journal of Financial Economics (2020), vol 135, issue 2, pp 293-319.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3171204>`__

Pairs Trading - Selection via Scoring Systems
---------------------------------------------

Lukas Reichmann develops a cointegration-based pairs trading selection framework that replaces the usual single-factor squared-sum-of-distances ranking with an aggregated score built from statistically significant panel-regression coefficients. The paper estimates which inter-pair characteristics predict future mean-reversion activity, then uses those coefficients to rank candidate stock pairs. Published in Finance Research Letters, Vol. 93, March 2026.

Our summary: the paper is useful because it treats pair selection as a forecasting problem rather than a purely descriptive closeness screen. The score combines training-period mean reversion, squared spread distance, spread volatility, shared industry classification, momentum-rank distance, and volume correlation. The regression score improves returns and risk-adjusted performance versus the SSD benchmark.

Data and code: the study uses Refinitiv Eikon stock-level data for all firms that were S&P 500 constituents at any point between 2010 and 2023.

Key metrics: the best-reported configuration uses lambda = 2 with six-month training and six-month trading periods. Including the COVID period, the updated 20-pair scoring strategy earns a 20.59% cumulative gross return and 11.33% net return after transaction costs, versus 4.06% gross and -5.49% net for the SSD 20-pair benchmark.

`Read the paper <https://www.sciencedirect.com/science/article/pii/S154461232600173X>`__

Short Scamtrash / Long Distinguished Crypto
-------------------------------------------

A practical investigation into the "quality factor" for cryptocurrency perpetuals trading. The core strategy is simple: short scammy, low-quality crypto perps while going long large-cap crypto against it. This works better in crypto than traditional equities because markets are less efficient and there are abundant opportunities to identify low-quality assets.

The post demonstrates how to build a simple "trashmetric" derived from trading volume to sort perpetuals into buckets by quality. Backtests show that trashier assets have worse average returns while more distinguished assets perform better. The strategy trades once a week, going long the least trashy third of the universe and short the most trashy third, with volatility-targeted position sizing.

By Robot James.

`Read the post <https://robotjames.substack.com/p/short-scamtrash-long-distinguished>`__

Pairs Trading and Statistical Arbitrage Across Top Cryptocurrencies
--------------------------------------------------------------------

A comprehensive article on implementing pairs trading and statistical arbitrage strategies across the top 23 cryptocurrencies by market capitalization. The article covers the full implementation including data normalization, the Sum of Squared Differences (SSD) metric for measuring price divergence, and the formation and trading period methodology.

The article addresses practical challenges including the computational complexity of 253 possible pair combinations, the importance of proper price normalization for fair comparison, and the trade-off between data granularity and trading costs.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/strategy-16-cryptocurrency-pairs>`__.

BTC-ETH Pairs Trading: Correlation Analysis and Statistical Arbitrage
----------------------------------------------------------------------

An article exploring statistical arbitrage opportunities between Bitcoin and Ethereum through correlation analysis and linear regression. The study uses Pearson correlation coefficients on 4-hour interval data to understand the dynamic relationship between the two largest cryptocurrencies.

The article demonstrates how the BTC-ETH correlation fluctuates with market conditions, creating trading opportunities when the pair deviates from its historical relationship.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/navigating-the-waves-of-correlation>`__.

Pairs Trading with VectorBT® PRO
----------------------------------

A comprehensive tutorial on designing and developing a pairs trading strategy using VectorBT® PRO, covering four distinct implementation approaches each suited to a specific purpose. Topics include spread construction, signal generation, parameterization, chunking, and infinite parameter search. The tutorial integrates Optuna for strategy optimization and fine-tuning, and includes allocation analysis demonstrating how different parameter configurations affect portfolio outcomes.

By Oleg Polakow (VectorBT® PRO).

`Read the tutorial <https://vectorbt.pro/tutorials/pairs-trading/>`__.

Quickly Make a Pairs Trading Strategy with 500 Stocks
------------------------------------------------------

A practical guide to building a market-neutral pairs trading strategy using VectorBT Pro and the full S&P 500 universe. The article walks through collecting historical price data via VectorBT's YFData, computing cointegration p-values across all pair combinations, selecting the most statistically significant pairs, and running OLS regression to generate z-score-based entry and exit signals. The backtest uses VectorBT Pro's cash sharing and position sizing features.

By PyQuant News.

`Read the article <https://www.pyquantnews.com/the-pyquant-newsletter/quickly-make-pairs-trading-strategy-500-stocks>`__.

Optimal Market-Neutral Multivariate Pair Trading on the Cryptocurrency Platform
---------------------------------------------------------------------------------

This paper by Hongshen Yang and Avinash Malik introduces the Optimal Trading Technique (OTT), a novel arbitrage methodology for multivariate pair trading in cryptocurrency markets. The method creates a bucket of fiat currencies (USD, CAD, GBP, EUR) quoted against ETH on the Kraken exchange to exploit pricing anomalies arising from independent fiat-crypto trades. A bi-objective convex optimization model balances profitability against risk using a tunable volatility penalty parameter (lambda), while maintaining market neutrality by requiring equal ETH quantities bought and sold.

Our summary: the paper demonstrates that cross-currency arbitrage on a single crypto exchange can generate consistent profits without requiring external shorting or margin. The strategy operates within the initial principal, trading the price differences between ETH quoted in different fiat currencies. The 5-minute interval with moderate risk aversion (lambda=1) provides the best risk-adjusted performance, and the strategy remains profitable even during the 2022 bear market when ETH declined 61.84%. The high trading frequency (12,166 trades over the test period) with 54.4% win rate and average 5-hour holding period characterizes it as a high-frequency stat-arb approach.

Data: ETH prices in USD/CAD/GBP/EUR from Kraken, training January 2018 to January 2020, testing January 2021 to October 2022. Published in International Journal of Financial Studies. No code provided.

Key metrics: 15.49% annualized return at lambda=1 (5-min interval), Sharpe ratio 0.68 full-cycle, 2.66 in bull market, 0.16 in bear market. At lambda=0.5: 37.74% annualized return, Sharpe 1.11. Win rate 54.4%, win/loss ratio 1.19, average holding period 5.09 hours. Bear market return +4.99% versus buy-and-hold -61.84%. Portfolio volatility reduced from 0.961 (buy-and-hold) to 0.104 (OTT lambda=2).

`Read the paper <https://arxiv.org/abs/2405.15461>`__

Statistical Arbitrage within Crypto Markets using PCA
------------------------------------------------------

This paper by Jay Jung (2025) explores the application of Principal Component Analysis to statistical arbitrage trading in cryptocurrency markets. The methodology follows the classical Avellaneda-Lee framework: constructing eigenportfolios from PCA on crypto returns, estimating the Ornstein-Uhlenbeck process for residual mean reversion, and implementing a walk-forward validation framework. The study tests whether the well-documented PCA-based stat-arb approach that works in equities can transfer to the crypto domain.

Our summary: the paper's main finding is negative — the PCA-based eigenportfolio approach may not be robust in the cryptocurrency market. This is a practically important result because it suggests that crypto's factor structure, driven by a dominant market factor (BTC) with rapidly shifting altcoin correlations, does not produce stable mean-reverting residuals the way equity PCA residuals do. The author notes room for improvement, potentially through adaptive PCA windows or alternative factor extraction methods. The result aligns with the broader observation that equity stat-arb frameworks require significant modification for crypto markets.

Data: cryptocurrency market data. Published on SSRN (March 2025). No code availability noted.

Key metrics: the paper reports that performance metrics indicate the approach is not robust in crypto markets. Specific Sharpe ratios and returns are not highlighted as the results are largely negative.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5263475>`__

Deep Reinforcement Learning Applied to Statistical Arbitrage Investment Strategy on Cryptomarket
-------------------------------------------------------------------------------------------------

This paper by Vergara and Kristjanpoller integrates cointegration tests with Deep Reinforcement Learning into a statistical arbitrage framework for cryptocurrency markets. The approach constructs cointegrated long-short portfolios from crypto pairs and trains DRL agents (including Deep Q-Network, PPO, and A2C variants) to detect and act on temporary price divergences. The framework is evaluated on 30-minute interval data and benchmarked against classical cointegration-based and SVM baselines.

Our summary: the paper demonstrates that DRL agents, particularly the Deep Q-Network variant, consistently outperform classical cointegration-based and SVM-based stat-arb baselines in crypto markets, even after incorporating transaction costs. The framework addresses the extreme volatility challenge in crypto by learning adaptive trading policies rather than relying on fixed threshold rules. The positive out-of-sample results across multiple DRL algorithms suggest that the approach captures nonlinear spread dynamics that parametric models miss.

Data: cryptocurrency data at 30-minute intervals. Published in Applied Soft Computing, Vol. 153: 111255 (March 2024). No code availability noted.

Key metrics: DRL agents generate out-of-sample returns ranging from 79.52% to 112.82% without transaction costs, outperforming the Bitcoin benchmark return of 32.51%. Strategies maintain positive returns after transaction costs, with the DRL agent outperforming the standard arbitrage strategy.

`Read the paper <https://doi.org/10.1016/j.asoc.2024.111255>`__

.. _example-cluster-based-pairs-trading-combining-unsupervised-learning:

Cluster-Based Pairs Trading: Combining Unsupervised Learning with Cointegration Filtering
------------------------------------------------------------------------------------------

This paper by Fuwen Gan and Ramy Mizrachi develops a market-neutral pairs trading strategy on a universe of 304 highly liquid ETFs, testing whether statistically robust performance can be achieved under realistic constraints on data availability and computation. Returns are standardized cross-sectionally and decomposed via PCA; the authors compare specifications that keep versus remove the first principal component (market mode). Density-based clustering (HDBSCAN and OPTICS) forms ETF neighborhoods, and within each cluster, candidate spreads are selected via Engle-Granger cointegration together with Hurst exponent filtering, Ornstein-Uhlenbeck half-life bounds, and excursion requirements. A rolling backtest with 12-month formation and 6-month trading windows trades all surviving spreads in an equally weighted, dollar-neutral portfolio using simple z-score entry/exit rules.

Our summary: the paper's central contribution is a fully reproducible, end-to-end empirical pipeline intentionally constrained to free daily ETF data and a single machine — asking how far a careful practitioner can go toward recovering the statistical arbitrage returns documented in the literature. The multi-stage filtering pipeline (ADF cointegration at 5%, Hurst exponent between 0.20-0.48, OU half-life between 3-25 trading days, plus excursion requirements) is particularly well-documented and provides a reusable template for pair selection. All four clustering specifications substantially outperform the S&P 500, Dow Jones, and Nasdaq benchmarks on both cumulative return and Sharpe ratio, with OPTICS on PC1-removed returns delivering the best risk-adjusted performance.

Data: daily adjusted prices from Yahoo Finance for 304 ETFs with common history from November 6, 2013 to November 10, 2025. Trading period: December 16, 2014 to November 24, 2025. Implemented with open-source Python libraries. Mentored at Rice University Department of Statistics by Dr. Michael Jackson, Dr. Elizabeth McGuffey, and Zechariah Zhu.

Key metrics (best specification — OPTICS with PC1 removed): 963.78% cumulative return, annualized Sharpe ratio 2.4935, maximum drawdown -8.74%, win rate 44.21%. HDBSCAN with PC1 removed achieved the highest cumulative return at 1020.34% with Sharpe 2.0755 but deeper drawdown of -28.39%. All specifications beat S&P 500 (302.03% cumulative, Sharpe 0.80), Dow Jones (170.93%, Sharpe 0.61), and Nasdaq (542.53%, Sharpe 0.88) over the same period.

`Read the paper <https://repository.rice.edu/server/api/core/bitstreams/e947dc21-5ed8-4be3-ab2d-40eb833770f1/content>`__

Pairs Trading
-------------

This paper by Robert J. Elliott, John van der Hoek and William P. Malcolm (2005, *Quantitative Finance* 5(3):271-276) is the seminal state-space formulation of pairs trading and the analytical foundation for every Kalman-filter pairs strategy that followed. The authors model the spread between two cointegrated assets as a mean-reverting Gaussian Markov chain — a discrete-time Ornstein-Uhlenbeck process — observed in Gaussian noise. The hidden mean-reverting state is estimated recursively with the Kalman filter, and the model parameters are calibrated by the EM algorithm. The trading rule is Bayesian-predictive: compare the observed spread against the filter's one-step-ahead forecast and trade the divergence (go long the spread when the observation falls below prediction, short when above), optionally beyond a threshold.

Our summary: this is the paper that recast pairs trading from an ad-hoc distance/z-score heuristic into a principled latent-state estimation problem. The contribution is conceptual and methodological rather than empirical — there is no large backtest — but it is short, rigorous and directly implementable, and it gives you the exact recursions (predict/update plus EM) underpinning the dynamic hedge-ratio and spread-filtering machinery that practitioners now treat as standard. For a systematic trader this is essential background reading: every later refinement (probability-triggered signals, nonlinear/non-Gaussian filtering, neural KalmanNet hybrids) is positioned explicitly against this model. It sits in the Bayesian-updating lineage alongside de Moura et al. (2016), Zhang (2020) and Milstein et al. (2024) below.

Data and code: an illustrative empirical example only; no public code. The mathematics (Sections 2-3) is the deliverable.

Key metrics: the paper does not report Sharpe/return/drawdown statistics — it establishes the model and estimation procedure rather than a performance study. Its value is the framework, not a track record.

`Read the paper <https://www.tandfonline.com/doi/abs/10.1080/14697680500149370>`__

A Pairs Trading Strategy Based on Linear State Space Models and the Kalman Filter
---------------------------------------------------------------------------------

This paper by Bernardo de Moura Pizzinga, Adrian Pizzinga and Jorge P. Zubelli (2016, *Quantitative Finance* 16(10):1559-1573) builds a pairs trading strategy entirely on linear state-space models of the spread, with a distinctive Bayesian signal mechanism. Instead of trading a z-score threshold or a time-varying hedge ratio, the Kalman filter is used to compute the *conditional probability* that the spread will revert to its long-term mean, and a position is opened only when that probability is large. The hedge ratio itself is a static cointegration coefficient; the filter models the spread dynamics.

Our summary: this is the most direct practitioner expression of "trade on the posterior, not the point estimate." Turning the entry signal into an explicit reversion probability is attractive because it gives a natural, interpretable knob for selectivity — you only act when the model is confident — and it composes cleanly with position sizing. The authors are commendably honest that the empirical evidence is limited (a small number of spreads), so treat the backtest as illustration rather than proof. Worth reading in full for the probability-triggered design, which transfers well to crypto pairs where false reversions are costly.

Data and code: backtests on U.S. (XOM-LUV) and Brazilian (VALE5-BRAP4) equity pairs; no public code. The authors caveat the evidence as limited.

Key metrics: even a single-spread portfolio is reported to outperform major equity benchmarks over the test windows; the paper emphasises the probability-based signal mechanism over a comprehensive performance study, and headline Sharpe/drawdown figures are not the focus.

`Read the paper <https://www.tandfonline.com/doi/abs/10.1080/14697688.2016.1164886>`__

A Kalman Filter Approach to Pairs Trading with Non-Gaussian Heteroskedastic and Nonlinear Mean-Reverting Spread
---------------------------------------------------------------------------------------------------------------

This paper by Yaoge Zhang (2020, arXiv:2005.09794) extends Kalman-filter pairs trading beyond the linear-Gaussian world that Elliott et al. (2005) and de Moura et al. (2016) assume. The latent mean-reverting spread is given two realistic features that break exact Kalman filtering: (1) non-Gaussian, heteroskedastic innovations (Student-t / GED shocks with ARCH/APARCH state-dependent volatility), and (2) nonlinear mean reversion (an Aït-Sahalia-type nonlinear drift). Because exact filtering is no longer available, the author develops a Quasi Monte Carlo Kalman filter that approximates the filtering distribution with a Gaussian mixture, then uses the filtered spread as the live trading indicator and a Monte Carlo procedure to select the optimal trading rule.

Our summary: this is the most directly relevant Kalman variant for crypto, where spreads are fat-tailed, volatility-clustered, and reverting at a state-dependent rate — exactly the conditions that violate the textbook linear-Gaussian assumptions. The QMC-Kalman approximation is the practical contribution: it keeps the recursive-filtering workflow while accommodating the heavy tails and nonlinearity. Caveat: this is an unrefereed preprint, so validate the implementation carefully before trusting it with capital.

Data and code: methodological study with simulated and equity-spread illustrations; no public code released.

Key metrics: the paper centres on the filtering methodology and trading-rule selection rather than a headline Sharpe/return table; its value is the non-Gaussian/nonlinear filter design relevant to high-volatility markets.

`Read the paper <https://arxiv.org/abs/2005.09794>`__

Neural Augmented Kalman Filtering with Bollinger Bands for Pairs Trading (KBPT)
-------------------------------------------------------------------------------

This paper by Amit Milstein, Haoran Deng, Guy Revach, Hai Morgenstern and Nir Shlezinger (arXiv:2210.15448; *IEEE Transactions on Signal Processing*, 2024) is the strongest recent hybrid of Bayesian filtering and deep learning for trading, and a clean illustration of the "model-based deep learning" school applied to stat-arb. It first frames the standard approach — a linear state-space model of the pair processed by a Kalman filter and traded with Bollinger Bands (KF-BB) — as the model-based baseline policy. It then proposes KBPT, which formulates an extended state-space model that assumes only *partial* cointegration and augments the Kalman filter with a KalmanNet neural network (two of the authors are the original KalmanNet inventors), learning the parts of the dynamics that are hard to specify while keeping the interpretable filtering/trading structure.

Our summary: this is the paper to read on how to graft a neural network onto a Kalman filter without throwing away the state-space interpretability that makes pairs trading tractable. The partial-cointegration extended model is the conceptual advance — real pairs drift apart in ways pure cointegration misses — and KalmanNet learns that residual structure from data. It beats both the classic model-based KF-BB policy and a purely data-driven deep-RL (DDQN) benchmark. The main limitation is evaluation scope: only three unique pairs (CHF-EUR, AUD-ZAR, EWC-EWA), so the superiority claim, while consistent, rests on a narrow test bed.

Data and code: evaluated on FX and ETF pairs (CHF-EUR, AUD-ZAR, EWC-EWA); KalmanNet architecture from the authors' prior open-source work.

Key metrics: KBPT is reported to systematically yield higher cumulative revenue than both the model-based KF-BB policy and the data-driven DDQN deep-RL benchmark across the tested pairs; the paper reports relative revenue improvements rather than annualised Sharpe/drawdown tables.

`Read the paper <https://arxiv.org/abs/2210.15448>`__

Crypto Pair Trading, Relative Value, and Basket Short Legs
-----------------------------------------------------------

Flip (@trevor_flipper) discusses the practical risk management of crypto pair trading and relative-value baskets, using HYPE/SOL and LIT/ETH as examples. The post argues that when the short leg is already in a major downtrend, a trader does not necessarily need to close the spread just because it has moved favorably; instead, Flip describes rebalancing when the position drifts two to three standard deviations from entry while keeping the trade on if the relative thesis has not materially changed.

The main implementation advice is to avoid using a single altcoin as the isolated short leg of a pair or basket trade. Because individual altcoins can experience abrupt idiosyncratic moves, the post recommends using a diversified basket of roughly 20 short legs when shorting alts, and points to Pear Protocol and Lighter's atomic orders as tools for putting on these trades. The broader thesis is that as crypto assets with durable revenues continue to compound, relative-value trading should become increasingly useful.

Mentioned by Flip in `this X discussion <https://x.com/trevor_flipper/status/2073754934210695484>`__. The post quotes KoolKrypto, who warns that pairing or shorting HYPE/LIT can be dangerous because single announcements can move either asset sharply, and argues that tokenholder-revenue leaders still represent a small share of total crypto market capitalization.

By Flip (@trevor_flipper).

`Read the post <https://x.com/trevor_flipper/status/2073754934210695484>`__

Can Safety and Profitability Coexist? Performance Analysis of Pairs Trading among S&P 500 Stocks
------------------------------------------------------------------------------------------------

A Master's thesis from the University of Gothenburg (Spring 2025) that examines cointegration-based pairs trading on S&P 500 constituents from 2005 to 2024, with a particular focus on how trading volume drives strategy performance. The methodology uses the Johansen cointegration test to identify statistically related pairs, generates z-score-based entry signals (entry at |z| > 2, exit at |z| < 0.5), and evaluates 270 distinct parameter combinations across lookback periods, holding periods, entry/exit thresholds, and stop-loss settings. The universe is segmented into volume deciles to isolate the effect of liquidity on pairs trading profitability, and performance is validated with a proper train/test split (2005-2014 training, 2015-2024 testing).

The central finding is that trading volume is the dominant driver of pairs trading success. High-volume pairs consistently outperform low-volume pairs across all tested configurations, all weighting methods, and both time periods. The optimised high-volume strategy uses a 2-year lookback, 1-month maximum holding period, entry z-score of 1, exit z-score of 0.1, and a tight -2.5% stop-loss. This configuration achieves a Sharpe ratio of 2.73 in the out-of-sample testing period (2015-2024), with 18.52% annualised return, 80.83% win rate, and a maximum drawdown of only 1.24%. The CAPM analysis reveals a statistically significant annualised alpha of 5.28% with negative market beta (-0.18), confirming the strategy's countercyclical nature — it actually generates positive returns during market downturns including the 2008 financial crisis and the 2020 COVID crash. The Fama-French five-factor model confirms a significant alpha of approximately 5% annually even after controlling for all five factors. Contrary to efficient market expectations, strategy performance improved in the recent period (2015-2024) compared to the earlier period (2005-2014), suggesting that structural market changes or institutional constraints have preserved the strategy's edge despite widespread documentation. Transaction cost analysis shows the strategy remains profitable under institutional-level costs (0.3% borrowing, 0.2% commissions) with a Sharpe ratio of 2.67, though performance degrades significantly under retail-level costs (3% borrowing, 2% commissions), where the Sharpe still remains above 2.0 at 2.12. Trading commissions impact performance disproportionately more than borrowing costs due to the high trade frequency. Five weighting methodologies (equal, value, risk parity, half-life, volume) were tested and all produced Sharpe ratios above 2.0 for high-volume pairs, with risk parity marginally outperforming and equal weighting offering the best balance of simplicity and effectiveness. Notably, stop-loss exits constituted 60-67% of all trades, yet the strategy remained highly profitable because the winning trades (target convergence and end-of-period exits) generated sufficiently high returns to compensate.

Data and code: daily stock price data from CRSP database for S&P 500 constituents, with market benchmarking data from Kenneth French's Data Library. Survivorship bias is mitigated by including stocks only during their S&P 500 membership periods. No public code repository was identified. The thesis is 52 pages including appendices and is freely available from the University of Gothenburg's institutional repository (GUPEA).

Key metrics (optimised high-volume pairs, out-of-sample 2015-2024): annualised return 18.52%, annualised standard deviation 6.79%, Sharpe ratio 2.73, win rate 80.83%, maximum drawdown 1.24%, cumulative return 515%. Under low transaction costs: annualised return 18.10%, Sharpe 2.67. Under high transaction costs: annualised return 14.37%, Sharpe 2.12. Base case (unoptimised, full universe): annualised return 4.11%, Sharpe 0.69, max drawdown 11.27%. CAPM alpha 5.28% (statistically significant), market beta -0.18.

Mentioned by Nam Nguyen, Ph.D. (`@namnguyento <https://www.linkedin.com/in/namnguyento/>`__) in `this discussion <https://www.linkedin.com/posts/namnguyento_arbitrage-trading-quantitativefinance-share-7453094800922275840-Qm_T>`__: "The paper revisits the age-old strategy of pairs trading and incorporates volume analysis into the framework. Trading volume is a dominant performance driver, with high-volume pairs consistently outperforming low-volume counterparts."

`Read the paper <https://gupea.ub.gu.se/items/dc1a29d8-4290-42c7-bf97-ee82eb7251d9>`__

Amortized Neural Filtering for Calibrated Posteriors in Statistical Arbitrage
-----------------------------------------------------------------------------

The paper introduces the Neural Filter Estimator (NFE), a recurrent network trained on simulated mean-reverting paths that returns, in one forward pass, a posterior over the half-life of every residual spread in a cross-section, and sizes positions from it. On Korean equities net of costs the posterior adds no alpha over a point estimate, and its contribution is a correct account of its own uncertainty. Accepted at ICAIF '26 as an oral presentation.

The regime is defined relative to the trade: with a 60-day window and 20-day hold, a spread is converging when its half-life is at most 60 days. No real returns enter network training. Real data choose the simulator's innovation law through a classifier two-sample test, which only stochastic volatility with asymmetric lognormal shocks passes on both cross-sections, and the selected process remains distinguishable from the data.

The largest identification loss comes from estimating the level from the same window as the reversion: a 120-day half-life completes only 29% of its reversion in 60 days, so it resembles the fast state. A point forecast rescaled by one constant reaches the posterior's forecast-realized gap within sampling error, so that reduction is a uniform shrinkage, and the interval is what the posterior adds.

Results come from one training seed and are exploratory unless stated. No strategy outperforms the benchmark in the earlier period, end-of-sample universe selection makes the levels an upper bound, and the Korean transaction tax and short-sale restrictions are not modeled. The AFM row is AFM's residuals under this paper's base rule. AFM's own trading network reaches 0.25 under a convention that is not its own, and the author says this is not a replication.

**Data and code.** Daily data on 120 KRX stocks with complete history, 2010-2026 (4,072 days), with six point-in-time characteristics from 2016. The sample splits at 2018-04, the first 30% of each period trains, and costs are 5 bp per unit of turnover plus 1 bp per day on the short notional. Package, scripts and data pipeline are at https://github.com/minkeymouse/nfe, but vendor prices are not redistributed, so reproduction depends on access to the price data.

**Key metrics.** Table 1 gives out-of-sample results net of costs for the days after the training split of the 2018-04 to 2026-07 period. No win rate is reported.

- NFE: Sharpe 1.49, mean return 10.6%, volatility 7.1%, maximum drawdown 4.1%, turnover 0.055 (one training seed).
- AFM residuals under the base rule: Sharpe 1.45, mean return 10.4%, volatility 7.2%, maximum drawdown 4.2%, turnover 0.055.
- Annualized Sharpe of the daily return difference to the random benchmark: +1.38 for NFE and +1.35 for AFM, with a standard error of 0.41 for either.
- Other Sharpe ratios in the same period: FF3 -0.12, PCA 0.57 (0.68 with posterior sizing, 0.75 with the threshold rule), random benchmark -0.23.
- NFE mean Sharpe over three disjoint seeds, later and earlier period: 1.424 and -0.259 with the training prior, 1.470 and -0.193 with the per-asset prior.
- Forecast-realized gap per holding period at unit gross, held-out PCA residuals: OU point estimate 1084 bp, mixture density net 798 bp, amortized OU-form 588 bp, boosted quantiles 277 bp, amortized direct 137 bp.
- Skill score (CRPSS) against an unconditional baseline: OU point estimate -0.97, mixture density net -0.50, amortized OU-form -0.11, boosted quantiles -0.03, amortized direct 0.00. No method has positive skill.
- Regime identification on simulated draws: 0.61-0.66 AUC for every practical estimator against 0.93 for the fully informed Bayes bound. Separation rises from 0.62-0.64 to 0.79-0.81 when the level is known.
- Control trading the 250-day deviation directly: Sharpe 2.77 in the later period and -0.91 in the earlier one, which the author does not claim as a gain.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2113927025849508066>`__, who says the NFE's Sharpe ratio of 1.49 against 1.45 for AFM on the same residual factors is a 0.04 difference too small to distinguish from sampling noise. The paper agrees in section 4.1, calling the difference not resolvable, although its 0.41 standard error is measured against the random benchmark and it gives no paired test of NFE against AFM.

By Minkey Chang.

`Read the paper <https://arxiv.org/abs/2610.25802>`__

Lead-Lag Detection and Network Clustering for Multivariate Time Series with an Application to the US Equity Market
------------------------------------------------------------------------------------------------------------------

In multivariate time series systems, it has been observed that certain groups of variables partially lead the evolution of the system, while other variables follow this evolution with a time delay; the result is a lead-lag structure amongst the time series variables. The paper proposes a method for detecting lead-lag clusters of time series in multivariate systems. The web of pairwise lead-lag relationships between time series is treated as a directed network, and directed network clustering algorithms then find pairs of clusters with a large imbalance of flow between them. The framework is validated on synthetic data and applied to US equity prices, where it detects statistically significant lead-lag clusters and turns them into a profitable trading signal.

Our summary: the method has two steps. The first scores every pair of time series with an antisymmetric lead-lag metric, building a skew-symmetric matrix that is read as a directed graph. The authors compare three metrics. *ccf-lag1* is the cross-correlation at lag +1 minus lag -1. *ccf-auc* is the signed area under the cross-correlation function over lags -L to L, using Pearson, Kendall, mutual information or distance correlation, so it can capture non-linear and negative dependence. The *signature* metric is the antisymmetric part of the second-order path signature of the normalised log-prices: a signed area showing which series tends to move first. The second step clusters the graph with directed spectral methods (naive symmetrisation, the bibliometric method, DI-SIM co-clustering and Hermitian random-walk clustering) and ranks the resulting clusters from most leading to most lagging through a "meta-flow" matrix. On synthetic factor data with known lags, ccf-auc with distance correlation and Hermitian RW or DI-SIM clustering recover the true clusters best. The signature metric works well in linear settings but, like ccf-lag1, cannot handle negative associations. On US equities the 10 data-driven clusters are statistically significant (permutation test, p < 0.005). Industry membership, trading volume and market capitalisation do not explain them, and they are only weakly persistent from year to year, with persistence falling after 2012. The trading application regresses each lagging cluster's mean return on an exponentially weighted average (α = 0.4, mostly the last 5 days) of a leading cluster's mean return. Only the top 10% of cluster-to-cluster flows are kept, the sign of the summed forecasts sets the position, and the book is scaled to 10% annualised volatility. Clusters and regressions are refitted every two months on a one-year look-back.

Data and code: daily CRSP closing prices for NYSE stocks from January 2000 to December 2019, filtered to the 500 stocks with the highest average dollar volume and at least 2.5 years of data, which leaves 434 stocks. Restricting to one exchange and liquid names limits spurious lead-lag from non-synchronous trading. The synthetic experiments use a latent-factor generator with linear, cosine, Legendre and Hermite lag functions and heterogeneous variants. No code repository is linked, and CRSP requires a WRDS subscription.

Key metrics: the out-of-sample lead-lag signal earns an annualised Sharpe ratio of 0.62 (one-sided p < 0.004 with the Opdyke test), against 0.40 for the S&P 500 over the same period. Its correlation with the market is 0.04 and its mean daily return is 2.4 bps, against 3.0 bps for the market. The cumulative return chart, at 10% target volatility, shows performance decaying after 2012. In an ablation study, randomly permuting the cluster labels never matched the 0.62 Sharpe in 200 trials (p < 0.005). The results are before :term:`transaction costs <transaction cost>`, which the authors note could be significant given the basis-point daily returns, although turnover is relatively low. Maximum drawdown and win rate are not reported.

Mentioned by matteo (`@0xmattegoat <https://x.com/0xmattegoat>`__) in `this discussion <https://x.com/0xmattegoat/status/2124942032510628239>`__ as an example of how fast trading firms can now turn papers into strategies. A colleague took the signature lead-lag idea from this paper, adapted it to order flow and order book imbalance, and had a proof of concept within 2 hours. A few days later, a bot running on a $5k account with a basic risk layer showed a 4.1 Sharpe and a +14% return net of fees. matteo adds that it is not production-ready because of capacity and risk, but says it shows how far alpha research can be parallelised with the right infrastructure.

By Stefanos Bennett, Mihai Cucuringu and Gesine Reinert (University of Oxford).

`Read the paper <https://arxiv.org/abs/2201.08283>`__

Deep Neural Networks, Gradient-Boosted Trees, Random Forests: Statistical Arbitrage on the S&P 500
--------------------------------------------------------------------------------------------------

A paper by Christopher Krauss, Xuan Anh Do and Nicolas Huck, published in the European Journal of Operational Research in 2017 (volume 259, issue 2, pages 689-702). It first appeared as FAU Discussion Paper 03/2016. The authors build a daily :term:`statistical arbitrage` strategy on S&P 500 constituents and compare four forecasting methods: a deep neural network (DNN), gradient-boosted trees (GBT), a random forest (RAF) and an equal-weighted ensemble (ENS) of the three. Each model gets 31 features: a stock's past returns over 1 to 20 days and over 40, 60, ... 240 days. It predicts the probability that the stock beats the cross-sectional median return the next day. Each day, all stocks are ranked by this probability. The strategy buys the top k stocks and shorts the bottom k, equal-weighted and held for one day, which makes the portfolio dollar-neutral. Models are trained on 750 days and traded on the next 250 days. The window then rolls forward, giving 23 non-overlapping trading years.

Our summary: an early benchmark for machine learning on daily equity cross-sections, and the base for later work by the same group, such as the LSTM study of Fischer and Krauss. Four results matter. First, random forests beat the deep network and boosted trees, and a simple average of the three models beats every single model. Untuned tree models are robust in noisy data, and the authors note the DNN might improve with more tuning. Second, the returns over the last four to five days are the most important features, so much of the edge is short-term reversal. The ensemble loads strongly on the short-term reversal factor and also on momentum. Third, the strategy makes its largest gains in market turmoil: the dot-com bubble and bust, the 2008 crisis and the 2011 European debt crisis. Fourth, and most important for practitioners, profitability decays sharply. After :term:`transaction costs <transaction cost>`, every model loses money from 2010 to October 2015, although returns before costs stay positive. The authors attribute this to wider access to machine learning and cheap computing. The strategy trades its whole book every day, so its result depends heavily on the cost assumption. Drawdowns are very large, and the strategy is not market-neutral: its market beta is about 0.33 in the three-factor regression.

Data and code: daily total return indices for all stocks that were ever in the S&P 500, from January 1990 to October 2015, from Thomson Reuters Datastream. Month-end constituent lists from December 1989 remove :term:`survivorship bias`. The out-of-sample period runs from December 1992 to October 2015, 5,750 trading days. Costs are 0.05% per share per half-turn, following Avellaneda and Lee (2010). The DNN uses a 31-31-10-5-2 architecture with maxout activation, dropout (0.5 hidden, 0.1 input), L1 regularisation and 400 epochs, for 2,746 parameters. GBT uses 100 trees of depth 3 with a learning rate of 0.1. RAF uses 1,000 trees of maximum depth 20. All models run in H2O, with R for data handling. No code is published, and Datastream is a commercial data source.

Key metrics: for k = 10 and before costs, mean daily returns are 0.33% (DNN), 0.37% (GBT), 0.43% (RAF) and 0.45% (ENS). After costs they are 0.13%, 0.17%, 0.23% and 0.25% per day, against 0.04% for the market. The ensemble's Newey-West t-statistic after costs is 7.38. Annualised after costs, the ensemble returns 73.0% with 37.9% volatility, a :term:`Sharpe` ratio of 1.81 and a :term:`Maximum Drawdown` of 73.7%. The random forest returns 67.1% (Sharpe 1.90, maximum drawdown 66.9%) and the DNN 26.9% (Sharpe 0.55, maximum drawdown 95.4%). The market returns 9.3% (Sharpe 0.35, maximum drawdown 54.7%). Before costs, the ensemble and random forest Sharpe ratios are 4.71 and 5.12. The ensemble's daily alpha after costs is 0.14% to 0.24%, depending on the factor model, and its short-term reversal loading is 0.95. Ensemble results by sub-period, after costs: 233.5% a year with Sharpe 6.69 (December 1992 to March 2001), 22.3% with Sharpe 0.51 (April 2001 to August 2008), 405% with Sharpe 4.46 (September 2008 to December 2009) and -18.0% with Sharpe -0.88 (January 2010 to October 2015). In the last period, the ensemble still earned 35.8% a year before costs. The best single years were 1999 (334%), 2000 (545%) and 2008 (681%). A shallow one-hidden-layer network without dropout earns only 0.15% per day before costs, against 0.33% for the deep network. Halving or doubling the number of trees barely changes tree-model returns.

By Christopher Krauss, Xuan Anh Do and Nicolas Huck. University of Erlangen-Nürnberg and ICN Business School - CEREFIGE.

`Read the paper <https://doi.org/10.1016/j.ejor.2016.10.031>`__
