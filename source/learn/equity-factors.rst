.. meta::
   :description: Research papers and posts on equity factor models, asset pricing anomalies, value, quality, and profitability factors.

Equity Factors
~~~~~~~~~~~~~~

Factor investing — also known as smart beta or systematic equity investing — seeks to capture documented return premia associated with specific stock characteristics. The classical Fama-French framework identified market, size, and value as systematic risk factors. Subsequent research extended this to momentum, profitability, investment, and quality, producing a proliferating "factor zoo." Modern research focuses on understanding which factors are genuine risk premia versus data mining artifacts, how factors interact and diversify each other, and whether factor returns are time-varying or episodic.

This collection covers the foundational factor papers, including quality-minus-junk, episodic factor pricing, R&D as a return predictor, and the value premium's structural source. It also includes practical research on factor timing, combining value and momentum signals, market concentration effects, and how traditional equity factors translate to Japanese markets. A key theme running through the literature is distinguishing genuine economic mechanisms from selection effects, and understanding why factor premia appear and disappear across time periods and geographies.

Related topics include :doc:`Momentum <./momentum>` for momentum factor strategies, :doc:`Portfolio Construction <./portfolio-construction>` for factor portfolio implementation, and :doc:`Machine Learning <./machine-learning>` for ML-based approaches to factor discovery and timing.

For complete worked examples of trading strategies and individual factors, see :doc:`Strategy Examples <./strategy-examples>` and :doc:`Factor Examples <./factor-examples>`.

Quality Minus Junk
------------------

This paper provides a tractable valuation model that shows how stock prices should increase in their quality characteristics: profitability, growth, and safety. A "quality" security is defined as one that is safe, profitable, growing, and well managed. Empirically, the authors find that high-quality stocks do have higher prices on average but not by a large margin, and high-quality stocks have high risk-adjusted returns. A quality-minus-junk (QMJ) factor that goes long high-quality stocks and shorts low-quality stocks earns significant risk-adjusted returns in the United States and across 24 countries.

By Clifford S. Asness, Andrea Frazzini, and Lasse Heje Pedersen.

Mentioned by Kurtis The Quant in `this discussion <https://x.com/Quant_Kurtis/status/2014420038951088341>`__.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2312432>`__

Episodic Factor Pricing
------------------------

This paper challenges conventional factor models by showing that factor pricing power is time varying and frequently switches between active and inactive states. The authors propose a real-time method to identify factor pricing states, showing that conditioning on these states materially improves out-of-sample multifactor portfolio performance, even after transaction costs. A conditional stochastic discount factor with state-dependent risk prices provides a better description of the investment opportunity set. Across a broad set of factors, pricing power is concentrated in active states and largely absent otherwise, implying that factor premia and risk prices are inherently episodic rather than persistent.

By Sophia Zhengzi Li, Peixuan Yuan, and Guofu Zhou.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6083826>`__

A Unified Framework for Anomalies based on Daily Returns
---------------------------------------------------------

Numerous cross-sectional equity anomalies draw on the same underlying information: the sequence of daily returns over the previous month. Using a data-driven approach, the authors estimate the empirical mapping from the distribution of last month's daily returns to future performance without imposing functional forms. The resulting Daily Return Information Factor (DRIF) earns economically large premia, holds across subsamples and research designs, and remains significant after controlling for the modern factor zoo. DRIF subsumes most short-horizon and lottery-style anomalies and emerges as a key factor in asset pricing tests.

By Nusret Cakici, Christian Fieberg, Gabor Neszveda, Robert J. Bianchi, and Adam Zaremba.

Mentioned by Quantitativo in `this discussion <https://substack.com/@quantitativo/note/c-196576483>`__: "The factor zoo isn't crowded. It's redundant. Daily returns already contain the signal — we just kept slicing them the wrong way."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6005614>`__

R&D Alpha: Investment Intensity and Long-Term Stock Returns
-----------------------------------------------------------

This paper tests whether high research and development (R&D) intensity predicts higher subsequent equity returns in a large-cap U.S. universe using methodology designed for portfolio implementability. Each year, S&P 500 stocks are sorted into quintiles by R&D intensity (R&D expense divided by revenue) and subsequent returns are evaluated with timing designed to mitigate look-ahead bias.

The high-minus-low R&D factor averages 3.73% per year, with monthly factor spanning tests confirming a statistically distinct premium (FF5 alpha = 4.37%, p < 0.01). The investable RD20 strategy, a simple long-only portfolio holding the top 20 stocks by R&D intensity equal-weighted, delivers 7.52% annual excess return versus SPY after transaction costs. The paper documents sector tilts, factor exposures, and regime dependence, noting that much of the value comes from sector tilts and regime dependence rather than a clean textbook factor.

By Abhishek Sehgal.

Mentioned by Ivan Blanco in `this discussion <https://x.com/iblanco_finance/status/2019799495723085860>`__: "Worth a read for anyone thinking seriously about intangible capital, innovation exposure, and practical factor implementation."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6002295>`__

Magnificent, but Not Extraordinary: Market Concentration in the US and Beyond
------------------------------------------------------------------------------

This paper examines equity market concentration in the US since 1926 and in several developed markets. The authors find that current index weights of the largest firms align with historical and international patterns, and that valuation concentration moves with earnings concentration. A geometric Brownian motion benchmark with firm-specific shocks reproduces observed concentration, with idiosyncratic volatility identified as the key driver.

The central finding is that high concentration alone does not justify deviations from market weights or policy conclusions about firm breakups. The market portfolio remains optimal in the authors' benchmark framework. Their evidence constrains pure multiple-expansion narratives and behavioral channels by linking valuations to fundamentals, pushing back on the popular narrative that the Magnificent 7 represent an unprecedented anomaly.

By Per Bye, Jens Soerlie Kvaerner, and Bas J.M. Werker.

Mentioned by Ivan Blanco in `this discussion <https://x.com/iblanco_finance>`__: "If you believe today's US equity market is uniquely concentrated because of the Magnificent 7, history may disagree."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6080632>`__

Value Premium: Where Does It Really Come From?
-----------------------------------------------

This paper investigates the sources of the value premium by distinguishing between newly classified and incumbent value and growth stocks. The authors observe that roughly half of value and growth stocks are newly reclassified each year, and explore whether these "style migrants" — stocks that have recently transitioned into value or growth categories — drive the bulk of the value premium.

The key finding is that recent style migrants disproportionately drive the value premium. Newly promoted growth stocks persistently underperform, suggesting that the fresh rotations into style categories matter most for explaining the value effect. Not all value is created equal — the source of a stock's value or growth classification carries significant information about future returns.

The spread between new value and new growth stocks is 0.33% per month, more than double the 0.15% per month spread between incumbent value and growth stocks. Annualized, the new entrant value-growth spread is approximately 4.0%, compared to roughly 1.8% for incumbents, indicating that recent style migration accounts for the dominant share of the aggregate value premium.

By Chen, Huang & Jiang.

Mentioned by Ivan Blanco in `this discussion <https://x.com/iblanco_finance/status/2026337576387289360>`__: "Not all value is created equal. The fresh rotations matter most."

`Read the paper <https://doi.org/10.1080/0015198X.2026.2624532>`__

Multiples for Valuation: Go High, Go Low, Ignore the Middle
------------------------------------------------------------

This paper examines whether valuation multiples such as D/P (dividend-to-price), P/E (price-to-earnings), and CAPE (cyclically adjusted P/E) can forecast stock returns, and under what conditions they are most useful. Using US data spanning 1871–2025, the author finds that multiples are far more useful at predicting forward returns when they are at relatively high or low levels than when they sit in the middle of their historical range.

The key finding is that the predictive power of valuation multiples is concentrated at the extremes. When multiples fall into the top or bottom quartile of their historical distribution, the in-sample correlation with subsequent approximately ten-year returns is substantially higher, with R² reaching up to 0.70. Out-of-sample forecasts generated from extreme multiples also significantly outperform those derived from mid-range multiples. The practical implication is that investors should pay close attention to valuations when they are unusually stretched in either direction, but can largely ignore them when they are near the middle of their historical range.

By Javier Estrada (IESE Business School).

Mentioned by Ivan Blanco in `this discussion <https://x.com/iblanco_finance/status/2027063861971415486>`__: "Do multiples predict returns? Valuations Only Matter at Extremes."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6152048>`__

Covariance Implied Risk Factors
---------------------------------

This paper examines the role of heteroskedasticity in extracting latent risk factors from asset returns. Standard principal component analysis (PCA) suffers from distortions when assets exhibit heterogeneous idiosyncratic variances, causing estimated factors to reflect clusters of idiosyncratic risk rather than true systematic risk. The author applies heteroskedastic PCA (heteroPCA) to correct for this bias by iteratively replacing the diagonal of the sample covariance matrix with estimates implied by the off-diagonal structure.

HeteroPCA delivers substantially better out-of-sample cross-sectional pricing performance compared to standard PCA across multiple equity portfolio sorts. The identified factors exhibit clearer economic interpretability, and the implied stochastic discount factor achieves lower Hansen-Jagannathan distances. The method trades off slightly worse time-series fit for much stronger cross-sectional pricing power, a tradeoff the author argues is economically favorable.

Key results: On AP-Tree portfolios, heteroPCA achieves out-of-sample Sharpe ratios of 0.46 (Tree10) and 0.55 (Tree40), compared to 0.18 and 0.26 from standard PCA. Across double-sorted portfolios, heteroPCA consistently outperforms: Size & Book-to-Market Sharpe ratio 0.28 vs 0.15, Size & Accruals 0.21 vs 0.13, Size & Investment 0.32 vs 0.20, and Size & Idiosyncratic Volatility 0.35 vs 0.21. Sharpe ratio gains often exceed 50% relative to standard PCA. RMS pricing errors are also lower, with heteroPCA reducing RMS alpha from 0.85-0.90 to 0.72-0.80 on AP-Tree portfolios.

By Mohammed Mehdi Kaebi (Insper Institute of Education and Research).

Mentioned by Ivan Blanco in `this discussion <https://x.com/iblanco_finance/status/2029237686410612736>`__: "Your PCA might be lying to you. Standard PCA distorts latent factors when assets have different idiosyncratic variances. The fix? Heteroskedastic PCA."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6136149>`__

Anomaly Premiums with Dynamic Exits
-------------------------------------

Anomaly premiums are traditionally based on long-short portfolios held passively for a fixed horizon. This paper estimates premiums when exits are instead optimized using machine learning with a computationally light architecture. The authors use randomized kernels to generate high-dimensional representations of time-series inputs. A classifier ingests the inputs and predicts optimal exits. In a conservative universe with only large-cap value-weighted portfolios, dynamic exits generate premiums of about 100 basis points per month for momentum, profitability, and value. These premiums are not replicated with static or random exits, without random re-representations, in non-anomaly portfolios, and are robust to reasonable transaction cost hurdles.

By Nitin Kumar (Nanyang Technological University), Nagpurnanand Prabhala (Johns Hopkins Carey Business School), and Ravi Ranjan (UNC Kenan-Flagler Business School).

Mentioned by Ivan Blanco in `this discussion <https://x.com/iblanco_finance/status/2018712332625445079>`__: "Most anomalies don't decay smoothly; they switch off and rotate. Dynamic exits materially improve Sharpe ratios across many classic anomalies, and drawdowns are meaningfully reduced by avoiding low-signal periods. The gains come more from risk control and timing exits than from boosting raw returns."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6076808>`__

Optimal Factor Timing in a High-Dimensional Setting
----------------------------------------------------

This paper develops a framework for equity factor timing in a high-dimensional setting when the number of factors and factor return predictors can be large. To ensure good out-of-sample performance, the approach is disciplined by shrinkage that effectively expresses a degree of skepticism about outsized gains from timing. In their empirical application, the predictors include macroeconomic variables and factor-specific characteristics spreads between the long and short legs of the factors. They find sizable gains from timing equity factors, including for factors constructed only from large-cap stocks.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4938729>`__

Cross-Sectional Skewness
--------------------------

This paper investigates what distribution best characterizes the time series and cross section of individual stock returns. The authors estimate the degree of cross-sectional return skewness relative to a flexible benchmark that nests many standard models in the literature, including lognormal, stochastic volatility, and jump-diffusion specifications. The central finding is a striking asymmetry across horizons: cross-sectional skewness in monthly returns far exceeds what the benchmark model predicts, while cross-sectional skewness in long-run returns is substantially below what the model predicts.

The resolution lies in fat-tailed idiosyncratic events — rare, firm-specific jumps that generate extreme short-term returns but whose effects attenuate over longer holding periods. The authors show that incorporating power-law-distributed idiosyncratic shocks into the return-generating process is necessary to reconcile both the excess short-horizon skewness and the deficit of long-horizon skewness observed in the data. This has direct implications for asset pricing and portfolio construction: models that ignore fat-tailed idiosyncratic risk will systematically misprice lottery-like payoffs at short horizons and underestimate diversification benefits at longer horizons.

Key metrics: This is a theoretical and empirical asset pricing paper rather than a backtested trading strategy. The primary quantitative results concern the magnitude of cross-sectional skewness relative to model predictions across different return horizons. No annualised return, Sharpe ratio, or drawdown figures are reported. The paper's contribution is to the understanding of return distributions and the role of rare idiosyncratic events in shaping cross-sectional risk.

By Sangmin Oh (Columbia Business School) and Jessica A. Wachter (Wharton / NBER / SEC). Published in Review of Asset Pricing Studies 12(1):155-198, March 2022.

Mentioned by Darren (@ReformedTrader) in `this discussion <https://x.com/ReformedTrader/status/2034719148690087962>`__.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3079715>`__

Expected Returns with Cash Flow Trends and Cycles
--------------------------------------------------

This paper argues that cash flow growth contains a permanent trend component, rendering the price-dividend ratio a noisy proxy for expected returns. Using an Extended Kalman Filter to jointly estimate trend growth, cash flow cycles, and expected returns, the authors demonstrate that cash flow noise generates severe attenuation bias in standard predictive regressions — making valuation ratios appear far weaker than they truly are.

By decomposing the price-dividend ratio into discount-rate variation (the return-predicting signal) and cash-flow dynamics (the noise), and then purging this noise, return predictability is substantially restored. Discount-rate variation dominates price-dividend movements at short and medium horizons, while trend growth dominates at longer horizons.

The cleaned signal delivers out-of-sample R² of approximately 9% at the one-year horizon and 22% at the five-year horizon, where traditional valuation ratios uniformly fall short at every tested horizon.

Mentioned by `Ivan Blanco <https://www.linkedin.com/in/ivanblancosanchez>`__ in `this LinkedIn discussion <https://www.linkedin.com/posts/ivanblancosanchez_new-research-valuation-ratios-arent-share-7442576675743256576-pQjJ/>`__: "Valuation ratios aren't weak predictors. They're noisy ones. There's a difference."

By Sebastian Hillenbrand and Odhrain McCarthy.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6332619>`__

Dynamic Factor Allocation via Momentum-Based Regime Switching
--------------------------------------------------------------

This paper develops a framework for dynamically allocating across equity factors using momentum-based regime switching signals. The approach identifies when each factor is in a favorable regime and adjusts portfolio weights accordingly, generating superior risk-adjusted returns compared to static equal-weight factor allocation.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6333378>`__

Don't Mix What Should Be Separated: Why Combining Value and Momentum Signals Destroys Alpha
--------------------------------------------------------------------------------------------

This paper demonstrates that combining value and momentum signals into a composite ranking — a common industry practice — destroys alpha compared to running separate long-short sleeves. The interaction between value and momentum signals is sufficiently negative that the diversification benefit is better captured through separate portfolios, with allocation between them determined at the portfolio construction level.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6255159>`__

Why Low Beta Improves Value in US Small Caps
--------------------------------------------

A research note examining whether combining low-beta filtering with value factor selection produces superior risk-adjusted returns across US and European equity universes. Using Portfolio123 infrastructure and FactSet data across nine long-only universes segmented by geography and market capitalisation, the study compares top-30 value stock portfolios constructed separately from the low-beta and high-beta halves of each universe over January 2005 to February 2026.

The central finding is that low-beta value portfolios deliver higher Sharpe ratios in 8 of 9 universes tested. The effect is most dramatic in US Small Caps, where Low Beta Value nearly doubles the CAGR of High Beta Value (19.9% vs 10.2%) with a Sharpe of 0.68 vs 0.27.

By Ivan Blanco. Mentioned by Ivan Blanco in `this discussion <https://x.com/iblanco_finance/status/2028513162149155197>`__.

`Read the article <https://www.ivanblanco.ai/notes/low-beta-value-factor>`__

The Concentration Game: Understanding Portfolio Effects of U.S. Equity Market Concentration
--------------------------------------------------------------------------------------------

A research piece from D. E. Shaw examining how rising concentration in the S&P 500 affects equity portfolio management and alpha generation. The ten largest constituents now represent over 40% of the index's weight — the highest level in decades. Unlike the late 1990s dot-com era, today's concentration reflects realized economic growth where both prices and earnings have increased substantially for mega-cap companies.

The article explores the risk implications: the top ten stocks now contribute over 50% of the S&P 500's total volatility, with aggregate volatility 1.5 times the index itself and betas above 1.0. For active managers, concentration constrains alpha generation through reduced transfer coefficients and narrower breadth.

By The D. E. Shaw Group.

`Read the article <https://www.deshaw.com/library/concentration-game>`__

Finding an Edge in IPOs: Research and a Backtested Mechanical Trading System
-----------------------------------------------------------------------------

Research into whether IPOs offer a tradable edge, backed by a fully backtested mechanical trading system. The post examines the well-documented IPO anomalies — initial underpricing and longer-term underperformance — and develops systematic rules to exploit these patterns. It covers the data challenges unique to IPO trading, the construction of entry and exit signals, and presents backtest results showing how a mechanical approach to IPO trading performs historically.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/finding-an-edge-in-ipos-research-and-a-backtested-mechanical-trading-system/>`__

.. _example-economic-uncertainty-and-the-beta-anomaly-in-g10-countries:

Economic Uncertainty and the Beta Anomaly in G10 Countries
-----------------------------------------------------------

This paper extends the finding that the beta anomaly — whereby low-beta stocks outperform high-beta stocks on a risk-adjusted basis — is conditional on the macroeconomic uncertainty regime. Building on Cao, Wu, and Wu's work published in Management Science showing the effect in US equities, the authors test whether the same mechanism holds across G10 economies. Using the global Economic Policy Uncertainty (EPU) index over 1997–2025, they partition each market into high- and low-uncertainty regimes. Across most G10 markets, the negative relationship between market beta and CAPM alpha is significant only during low-uncertainty periods and weakens or disappears when uncertainty is high.

The core mechanism is that during calm periods, investors are more risk-tolerant and over-allocate to high-beta stocks, bidding up their prices and depressing subsequent returns. When uncertainty rises, risk appetite diminishes, easing this overpricing effect and restoring the risk-return relation closer to CAPM predictions. The original US study found the Fama-French 3-factor alpha of the high-minus-low beta portfolio is -0.95% per month in low-uncertainty periods and insignificantly positive (+0.32%) in high-uncertainty periods. Evidence from mutual fund flows and trade-induced beta changes confirms the investor behaviour channel: actively managed funds reduce market risk exposure during high uncertainty, while index funds show no such pattern. The finding is robust to alternative uncertainty indices, beta estimation methods, and sample periods.

The study uses stock market data from G10 countries (US, UK, Japan, Germany, France, Canada, Italy, Switzerland, Netherlands, and their equivalents) with the macroeconomic uncertainty index of Jurado, Ludvigson, and Ng (2015) and the global EPU index. No code is provided for reproduction.

Key metrics from the US study: low-beta stocks outperform high-beta by roughly 1% per month during calm regimes. The high-minus-low beta portfolio alpha is -0.95% monthly in low-uncertainty periods versus +0.32% (insignificant) in high-uncertainty periods.

By Yigit Atilgan, K. Ozgur Demirtas, A. Doruk Gunaydin, and Aynur Dilan Tosun. Mentioned by Ivan Blanco in `this discussion <https://www.linkedin.com/posts/ivanblancosanchez_new-research-ideas-the-beta-anomaly-only-share-7463217469998985217-BrW3>`__.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6729938>`__.

The Sharpe-Optimal Long-Only Factor Portfolio Ends Up All AQR
-------------------------------------------------------------

A short X thread from Green Lark presenting a striking result from mean-variance optimisation over a universe of ten beta-hedged Fama-French and AQR equity factors (1963-2026). When you solve for the long-only portfolio that maximises the Sharpe ratio (here defined plainly as the mean-to-standard-deviation ratio of returns), every Fama-French factor falls out and the optimiser allocates exclusively to AQR factors: QMJ 37%, HML-Devil 31%, UMD 25%, and BAB 7%. The resulting blend posts a Sharpe of 1.50 (t-stat 11.9) versus 1.00 for the naive equal-weight portfolio of the same components.

A few terms are worth unpacking. *Fama-French (FF)* refers to the academic factor set built by Eugene Fama and Kenneth French (market, size/SMB, value/HML, and later profitability and investment). *AQR* is the quant asset manager AQR Capital, whose research desk publishes refined versions of these factors. *QMJ (Quality Minus Junk)* goes long high-quality, profitable, stable companies and short "junk". *UMD (Up Minus Down)* is the classic momentum factor, long recent winners and short recent losers. *BAB (Betting Against Beta)* goes long low-beta and short high-beta assets, levering up the safer leg. *HML-Devil* is AQR's improved value factor (Asness-Frazzini) that updates the price in the book-to-market ratio more frequently than the original HML, fixing a stale-price flaw. *Beta-hedged* means each factor's market exposure has been stripped out so the comparison is of pure factor premia.

The author's key observation is that HML-Devil earns a large 31% weight despite a weak standalone Sharpe. The reason is correlation, not standalone strength: value is a powerful hedge for momentum. In a momentum crash — the canonical example being spring 2009, when beaten-down "junk" stocks violently rebounded off the GFC bottom and momentum strategies suffered their worst drawdown on record — value rallies hard. An optimiser that is heavily long momentum (UMD) therefore pays up for value as insurance, which is exactly the complement the author says they are hunting for. This is the deeper lesson of the post: in portfolio construction a factor earns its weight from its covariance with everything else, not from its own Sharpe ratio, so a mediocre standalone factor can be indispensable as a hedge.

In the replies, eq (@derimonkeyfin) asks whether "Sharpe-optimal" means a mean-variance optimisation, and Green Lark confirms it is, clarifying the objective is the mean-to-standard-deviation ratio. Posted by Green Lark (@the_green_lark) in `this discussion <https://x.com/the_green_lark/status/2067925013575929937>`__.

`Read the post <https://x.com/the_green_lark/status/2067925013575929937>`__.

.. _example-skewness-managed-portfolios:

Skewness Managed Portfolios
---------------------------

This paper studies whether extreme, positively skewed stock returns drive the performance of cross-sectional anomaly portfolios. Using common-stock data from CRSP, Compustat, and the Open Source Asset Pricing database from July 1963 to December 2024, the authors examine 18 well-known anomalies and show that right-tail outliers systematically help or hurt long-short factors depending on whether high-skewness stocks sit in the long or short leg.

Our summary: the paper turns skewness from a diagnostic into a portfolio-construction rule. Each month, realized skewness is forecast from lagged firm characteristics including realized volatility, prior returns, momentum, size, industry, and exchange indicators. The skewness-managed version of each anomaly keeps the original anomaly sort but selects high-expected-skewness stocks for the long leg and low-expected-skewness stocks for the short leg. The adjustment produces significant abnormal returns even when tested against the original anomaly portfolios and standard factor models, implying that linear factor models miss an interaction between higher moments and firm characteristics.

Data and code: the empirical sample uses CRSP common stocks, Compustat, Chen and Zimmermann's Open Source Asset Pricing database, NBER recession indicators, VIX, credit spreads, Ludvigson-Ng macro factors, and Hasbrouck transaction-cost estimates. The paper describes the construction in detail but does not provide a public code repository.

Key metrics: across the 18 anomalies, skewness management raises annual returns by an average of 5.45 percentage points and Sharpe ratios by 0.12. The largest return gains are Value/BM (+9.75 percentage points) and Investment (+9.04 percentage points); spanning-regression alphas average about 6.7% annually and are significant for 14 of 18 anomalies. After transaction-cost estimates, average improvement falls to 1.58 percentage points but remains significant for Size, BM, and Investment. An equal-weighted managed anomaly portfolio grows $1 to about $530 by December 2024 versus $22 for the standard portfolio, with the incremental premium averaging 20.4% annually in NBER recessions versus 3.7% in expansions.

By Rui Gong, John Lynch, and Richard Ogden.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6913978>`__

Bank Stocks and Multifactor Models
----------------------------------

James W. Kolari, Wei Liu, Huiling Liao, and Hilal Anwar Butt investigate whether the multifactor models developed to price nonfinancial stocks can also price bank stocks — a question that matters because Fama and French excluded financial firms from their original three-factor work (banks' book equity is very low relative to nonfinancials), leaving a gap in the literature just as banking has grown from roughly $1.4 trillion in assets in 1980 to over $24 trillion by 2025. Using standard Fama-MacBeth cross-sectional regressions on CRSP daily returns from 1986 to 2023, they comparatively test the CAPM plus five well-known multifactor models against the Mean Variance Pricing (MVP) model of Kolari, Huang, Liu, and Liao (2025) — a parsimonious two-factor model whose factors are (1) the cross-sectional excess market return (beta risk) and (2) the cross-sectional standard deviation of returns, i.e. market return dispersion (so-called zeta risk).

Our summary: the headline is that bank stocks are far less anomalous to conventional asset-pricing factors than previously believed. As size, value, profitability, capital-investment, and momentum factors are progressively added to multifactor models, their ability to price bank portfolios markedly improves and average mispricing errors decline — but the two-factor MVP model normally outperforms the larger models on both goodness-of-fit and factor-loading significance, most clearly for size-sorted portfolios. A notable wrinkle is that CAPM market beta is significantly priced in bank returns but carries the "wrong" (negative) sign relative to theory. The authors reconcile MVP's edge by arguing that long/short factors in multifactor models are rough proxies for the cross-sectional distribution (dispersion) of returns and are therefore subsumed within MVP's total-market-dispersion factor. Augmenting models with interest-rate factors (term and credit spreads) helps size-sorted portfolios but not portfolios sorted on other market risks. This is an empirical asset-pricing study, not a trading strategy, so it reports pricing fit rather than backtested P&L.

Used data and code: daily bank-stock returns from CRSP (1,471 RSSD-PERMCO links, June 1986 to September 2023; return sample January 1986 to December 2023), with size, value, momentum, profitability, and investment factors from Kenneth French's data library and the market-dispersion factor computed as the value-weighted cross-sectional standard deviation of all US stock returns each day. Test assets are 25 size-sorted, 25 beta-sorted, 25 zeta-sorted, and 25 beta-zeta sorted equal-weighted bank portfolios. No public code repository is provided.

Key metrics: mean bank returns fall monotonically with size, from about 0.19% per day for the smallest banks to 0.05% per day for the largest. In out-of-sample cross-sectional tests on size-sorted bank portfolios the MVP model reaches an R² of roughly 99% with zeta-risk factor loadings whose t-statistics exceed 4, and it delivers smaller average mispricing errors than the competing multifactor models across the test-asset sets. JEL: G12, C20.

Mentioned by `Darren (@ReformedTrader) <https://x.com/ReformedTrader/status/2079644067231846804>`__ in a discussion where he highlights the paper's finding that "as factors are added to multifactor models, their ability to price bank stocks substantially improves," while "a recently proposed two-factor model outperforms other multifactor models."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6984958>`__

Estimation of Factors Using Higher-Order Multi-Cumulants in Weak Factor Models
--------------------------------------------------------------------------------

Guanglin Huang (SWUFE, Vrije Universiteit Brussel), Wanbo Lu (SWUFE) and Kris Boudt (Ghent, VUB, VU Amsterdam) attack a specific failure mode of statistical factor extraction: when factors are weak — that is, when loadings are spread thinly across the cross-section rather than concentrated — covariance-based methods such as PCA estimate them poorly. Their proposal, Higher-order multi-cumulant Factor Analysis (HFA), replaces the covariance matrix with a higher-order multi-cumulant matrix, estimating factors and loadings from the eigenvalue decomposition of the product of that matrix and its transpose. The asymptotic theory is derived under a weak factor model in which non-Gaussianity originates solely from the latent factors while idiosyncratic errors remain Gaussian, generalising the linear non-Gaussian factor model of Risk et al. (2019). The paper also supplies an Adaptive variant (AHFA) that automates the choice between PCA and HFA, collapsing to PCA when the higher-order structure offers nothing.

Our summary: the useful insight is that non-Gaussianity is an exploitable resource rather than a nuisance. Second moments discard information that third and fourth cumulants retain, and when the factor signal is too weak for the covariance matrix to separate it from idiosyncratic noise, that discarded information is exactly what makes recovery possible. This puts the paper alongside :doc:`Spectral Factor Models <./signal-decomposition>` as a second argument that the standard covariance-eigenvector recipe throws away structure a practitioner can use — one exploiting frequency, this one exploiting higher moments. Two properties make it more practically deployable than most econometric proposals of this kind. AHFA degrades gracefully by design: because it reduces to PCA when higher-order structure is absent, adopting it is close to a free option rather than a bet on non-Gaussianity holding. And the empirical setting is honest about its own applicability — the authors note FRED-MD exhibits both weak factor strength *and* pronounced non-normality in the extracted factors, which is precisely the regime HFA targets, so the result should not be read as evidence that HFA helps everywhere. The important caveat sits in the results table: the advantage over PCA depends on which criterion is used to choose the number of factors, and under the JJR criterion it largely disappears. Factor-count selection and estimation method are not separable decisions here.

Data and reproduction: the empirical work uses FRED-MD (McCracken and Ng, 2016), a monthly panel of 124 US macroeconomic and financial variables after dropping series with more than 30 missing values, spanning January 1959 to December 2018. Equity premium forecasts are one-month-ahead on rolling windows of 310 observations, evaluated over two out-of-sample periods — a pre-crisis window from January 1985 to October 2007, and a crisis-and-post-crisis window thereafter — with Diebold-Mariano tests on forecast differences. Simulations use 500 replications per setting with factor distributions calibrated to FRED-MD. The **R code is publicly available in the** ``hofa`` **package**, and further results sit in an online supplementary appendix. The published version is paywalled at Taylor & Francis; the near-final working paper (same title, dated 10 March 2026) is freely available on SSRN as abstract 3599632, which is the version catalogued here.

Key metrics: for one-month-ahead S&P 500 equity premium forecasts under the AGER factor-selection criterion, HFA4 achieves a full-sample out-of-sample R² of 0.055 (MSE 11.960) and AHFA 0.054 (11.978), against 0.025 for PCA (12.338) and 0.030 for JMCA (12.286), with the MSE ratios significant under Diebold-Mariano. The gap is widest in the crisis-and-post-crisis window, where PCA turns **negative** at −0.006 — worse than the historical-average benchmark — while HFA4 and AHFA both hold 0.044. Under the ER criterion the ordering is preserved (HFA4 0.053 full sample versus PCA 0.029), but under the JJR criterion it collapses: AHFA 0.024 against PCA 0.027, with no significant MSE improvement. In simulations calibrated to FRED-MD, (Adaptive) HFA recovers weak factors more accurately than PCA and improves the proportion of replications selecting the correct number of factors. JEL: G11, G12, G15.

`Read the paper <https://doi.org/10.1080/07350015.2026.2671240>`__

Factor Models and Fama-MacBeth: Explaining Variance vs. Pricing Risk
--------------------------------------------------------------------

A LinkedIn post by Andreas Steiner revisiting a subtle but important distinction in empirical asset pricing: a factor that explains variance in returns is not necessarily priced by the market. The Fama-MacBeth two-pass procedure addresses exactly this distinction and remains one of the most important tools in quantitative finance more than fifty years after its introduction. The first pass estimates each stock's sensitivity to the candidate factors via time-series regression, and the second pass regresses the cross-section of realised returns on those sensitivities period-by-period to extract a factor risk premium, averaged over time and tested with Newey-West standard errors to correct for serial correlation.

The post walks through a worked example using Swiss blue chip stocks. Factors are extracted via PCA from the return covariance matrix, and the Marchenko-Pastur bound provides a principled cutoff for which eigenvalues carry information — six factors clear the noise threshold of 117.24 in this sample. The Fama-MacBeth results are telling: the intercept is negative and significant (a well-documented anomaly), but none of the six factor premia are statistically significant, with large error bars crossing zero in every case. The factors structure the covariance matrix well, but the sample offers no strong evidence that they carry a priced risk premium. The broader lesson is that PCA tells you the directions of maximum variance while Fama-MacBeth tells you whether investors are actually compensated for bearing risk in those directions — two independent questions that only the full two-pass procedure can answer. Exposing yourself to factor risk is necessary but not sufficient to earn factor risk premia, turning the "factor zoo" (Cochrane, 2011) into what Steiner calls a "factor shop".

By Andreas Steiner.

`Read the LinkedIn post <https://www.linkedin.com/posts/andreassteiner_factor-models-are-central-to-empirical-asset-share-7446952080881213440-alFv>`__.

Is Return Seasonality Due to Risk or Mispricing? Evidence from Anomaly Seasonality
----------------------------------------------------------------------------------

Jiaqi Wang reexamines return seasonality in anomaly portfolios using 125 anomaly long-short portfolios and 1,238 corresponding raw portfolios constructed from U.S. equities. The central question is whether the well-documented seasonal patterns in anomaly returns—where certain factors tend to perform well in the same calendar months year after year—reflect genuine time-varying risk premiums or are mechanically inherited from stock-level seasonality through characteristic-based portfolio construction.

Our summary: the paper's main contribution is demonstrating an asymmetric spanning relationship that resolves the interpretation of anomaly seasonality. A seasonality factor constructed directly from individual stocks fully spans the seasonality present in anomaly portfolios, but anomaly-based seasonality factors cannot price seasonality strategies in individual stocks. This means the causation runs from stocks to anomalies, not the other way around: when you sort stocks into portfolios based on characteristics like value or momentum, the seasonal patterns of the individual stocks carry through into the portfolio returns, creating the illusion that the anomaly itself has seasonal risk premiums. For practitioners, this is an important diagnostic: if a factor strategy shows strong calendar-month patterns, those patterns may not represent a tradeable seasonal edge in the factor itself but rather a mechanical artefact of which stocks happen to load on that factor. Before adding a seasonal timing overlay to a factor strategy, one should check whether the seasonality survives controls for stock-level seasonal effects.

Data and code: U.S. equity data covering 125 anomaly long-short portfolios and 1,238 raw portfolios. The paper is 72 pages and available on SSRN. No public code repository was identified at time of writing.

Key metrics: the raw seasonality strategy generates 1.45% monthly alpha. After controlling for anomaly-based factors, alpha drops to 0.86–1.23%. After controlling for a proper stock-level seasonality factor, alpha collapses to 0.27%, indicating that most of what appears to be anomaly seasonality is subsumed by individual stock seasonality. Significant seasonality at annual lags is found across anomaly returns, but the spanning tests show this is inherited rather than intrinsic.

Mentioned by Ivan Blanco (`@iblanco_finance <https://www.linkedin.com/in/iblanco-finance/>`__) in `this discussion <https://www.linkedin.com/feed/update/urn:li:activity:7452728873336811521/>`__: "Most anomalies are just seasonality in disguise. A lot of what the literature calls anomaly seems to be the same calendar effect wearing different costumes."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6441120>`__

Det-MASO: Diversity-Regularized Multi-Agent Sequential Optimization for Factor Generation
-----------------------------------------------------------------------------------------

Det-MASO trains several independent neural agents to generate continuous equity alpha factors under one objective, with a differentiable negative log-determinant penalty on the inter-agent correlation matrix so that they do not collapse into one signal. A context-conditioned scheduler reweights the agents across market regimes. Tests use CSI300 and S&P 500. The abstract cites improvements of 1.1% in IC, 6.4% in annualised return and 0.33 in Sharpe ratio without naming the market or baseline behind each figure.

The penalty is computed on each date. Each of n agents, an MLP with its own parameters, scores N assets from the same 34 features. Each score vector goes through the differentiable soft-rank operator of Blondel et al. and is z-scored across assets to form a column of F, and Sigma_t = F'F / N is the n-by-n matrix of soft rank correlations between agents. The objective penalises -log det(Sigma_t) with weight c_div = 0.1, next to the agent ICs, a rolling portfolio Sharpe and scheduler entropy. The determinant is 1 for mutually orthogonal agents and tends to 0 as two agents become linearly dependent, so this log barrier grows without limit as agents collapse. Its gradient, -tr(Sigma_t^-1 dSigma_t/dtheta_k), needs only the n-by-n inverse, giving O(N n^2 + n^3) cost per step against O(N^2) for MMD and SND. It requires continuous outputs, which is why the authors drop symbolic formulas, and soft ranks keep it on the same metric as the Spearman target.

Eq. 10 and 11 show that the penalty ignores the scheduler: the IC gradient to an agent is scaled by its scheduler weight and a regime mask (1 in its own regime, lambda_mask = 0.1 elsewhere), while the diversity gradient carries neither, so every agent is repelled on every date. Silhouette-optimal K-means on market states sets n = 5 on both markets.

The guarantees are narrow. Proposition 1 rules out convergence to identical agents for trajectories with non-decreasing objective at a fixed date, and Remark 2 says this does not imply a good optimum. Proposition 2 assumes det(Sigma) >= epsilon > 0, then gives lambda_min >= epsilon / n^(n-1). Section 4.2 says removing the penalty drops IC below Single-MLP on both markets, but Table 5 shows it above. Our own check, not in the paper: the Figure 3 log-determinants sit close to the two-agent value log(1 - rho^2) and above what five equally correlated agents at those levels would produce, so the figure may not describe the five-agent model. Table 7 names no period, but its default row repeats the test figures, so the tuning scan appears to use test data (our inference). The authors' stated limit is that factor scores stay black-box neural outputs.

**Data and code.** Daily data for CSI300 (300 constituents) and S&P 500 (500 constituents) from the Qlib platform, with a 20-day forward return target. Training runs 2012/01/01 to 2022/12/31, validation 2023/01/01 to 2024/02/28 and test 2024/03/01 to 2026/03/01. The paper links no code repository. Reproduction would need values it omits, including the rolling window T_train, the soft-rank base temperature, the hidden-layer widths and K_max.

**Key metrics.** The paper reports IC, ICIR, annualised return, Sharpe ratio and maximum drawdown for a top-decile long portfolio out-of-sample. It reports no win rate, transaction costs, portfolio turnover or significance tests, and Table 5 gives no spread across seeds.

- Det-MASO on CSI300, out-of-sample: IC 0.081, Sharpe 1.85, annualised return 31.5%, maximum drawdown 8.5%.
- Det-MASO on S&P 500, out-of-sample: IC 0.072, Sharpe 1.58, annualised return 26.8%, maximum drawdown 8.2%.
- AlphaForge, the best formulaic baseline on CSI300: IC 0.070, Sharpe 1.42, annualised return 25.1%, maximum drawdown 10.2%. The authors put Det-MASO 15.7% ahead on IC and 30.3% ahead on Sharpe.
- S&P 500 baselines, out-of-sample: best IC 0.059 (AlphaSage), best Sharpe 1.25 (AlphaForge).
- Single-MLP, out-of-sample: IC 0.055 and Sharpe 1.05 on CSI300, IC 0.048 and Sharpe 0.92 on S&P 500.
- IC by diversity method on CSI300, out-of-sample: no penalty 0.058, SND 0.071, MMD 0.074, log-determinant 0.081. On S&P 500: 0.050, 0.060, 0.064 and 0.072.
- Ablation on CSI300 test period: removing the penalty takes IC from 0.081 to 0.058, ICIR from 0.62 to 0.42 and Sharpe from 1.85 to 1.12. Removing the scheduler gives IC 0.072 and Sharpe 1.48.
- Scan of c_div on CSI300 (Table 7): IC 0.069 and Sharpe 1.40 at 0.01, IC 0.081 and Sharpe 1.85 at 0.1, IC 0.072 and Sharpe 1.55 at 0.5.
- Training-phase diversity (last 40 epochs, 5 seeds): mean absolute pairwise correlation 0.98 with no penalty, 0.75 SND, 0.64 MMD, 0.49 Det-MASO, with log det(Sigma_t) of -3.13, -0.82, -0.52 and -0.28.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2116056655980810472>`__, who says he got an idea from incorporating a differentiable diversity penalty into an ensemble, which matches the log-determinant term the paper places in the joint objective of its scheduler-mixed agents (Eq. 11).

By Tiantian Wu and Peng Yang.

`Read the paper <https://arxiv.org/abs/2610.34936>`__

Disagreement of Disagreement
----------------------------

Christian L. Goulding, Campbell R. Harvey and Hrvoje Kurtović (Journal of Financial Economics, 2026) show that the leading proxies for investor disagreement have near-zero cross-correlation, which makes inferences about how disagreement is priced difficult. They develop a frictionless model that generates overpricing from latent disagreement, jointly rationalises the major proxies and produces new testable predictions. The model's equilibrium relationships motivate a new disagreement measure, DIS, which predicts the cross-section of returns better than the major proxies and more consistently across macroeconomic regimes. DIS also offers a disagreement-based account of the idiosyncratic volatility (IVOL) puzzle.

Our summary: the literature measures disagreement with three families of proxies: analyst forecast dispersion, idiosyncratic volatility and short interest. Their pairwise correlations are close to zero ("disagreement of disagreement"), so results depend on which proxy is chosen. The model is a two-period market with expected-utility investors who hold differing opinions, with no short-sale frictions. Because most stocks have positively skewed payoffs, optimists buy more aggressively than pessimists short, a prudence-driven demand asymmetry. Disagreement therefore pushes prices above fundamentals and lowers subsequent returns. Solving the equilibrium for the latent disagreement scale gives a nonlinear composite: a volatility × short-interest term multiplied by an exponential amplification term in idiosyncratic skewness and analyst dispersion. DIS is the log of 1 plus this composite. Because the composite is multiplicative, it flags high disagreement only when several components are elevated at once.

The empirical tests support the model on several fronts. Returns fall with DIS, with the alpha coming mostly from the overpriced high-DIS short leg (about 5:1 short to long). DIS absorbs IVOL's return predictability in Fama–MacBeth regressions, which gives a micro-founded resolution of the IVOL puzzle. DIS predicts returns in both high and low states of eight macro, stress and sentiment indicators, whereas IVOL and short interest work mainly in low-uncertainty regimes, which the authors take as a sign of aggregate contamination. Using institutional ownership as an inverse short-sale-friction proxy, IVOL and short interest predict mainly where frictions bind (Miller's 1977 channel), while DIS stays predictive even as institutional ownership approaches 100%. The paper presents this as the first evidence that a frictionless disagreement channel coexists with the friction-based one. Linear combinations, equal-weighted composites and principal components of the same inputs add nothing once DIS is included, so the model-implied nonlinearity matters. High-DIS firms tend to be younger, more financially constrained, R&D-intensive and less searched on Google.

Data and code: CRSP/COMPUSTAT common stocks on NYSE, AMEX and NASDAQ, January 1994 to December 2022 (719,940 stock-months), with price above $5 and at least two I/B/E/S analysts. The measure combines Fama–French three-factor IVOL, COMPUSTAT/NASDAQ short interest, analyst forecast dispersion and Boyer–Mitton–Vorkink expected idiosyncratic skewness (extended through 2022 by its authors), with CRRA risk aversion γ = 2. The original data is deposited on Mendeley Data. The author's free Elsevier share link is valid until December 3, 2026; after that, the SSRN version is `abstract 4647471 <https://papers.ssrn.com/abstract=4647471>`__.

Key metrics:

- Value-weighted low-minus-high DIS decile spread, annualised: CAPM alpha 21.3% (t = 4.95), FF3 alpha 20.3% (t = 5.53), Carhart alpha 17.0% (t = 4.41); all t-statistics exceed the Harvey–Liu–Zhu multiple-testing threshold of 3.0
- Legs: high-DIS decile −1.49% a month CAPM alpha against +0.28% for the low-DIS decile
- Excluding the 20% most illiquid and the 20% most retail-owned stocks removes 9.4% of observations; CAPM alpha stays at 21.5% (t = 4.95)
- DIS spread alpha exceeds the equivalent analyst-dispersion sort by 8.9%, the IVOL sort by 6.1% and the short-interest sort by 13.1% a year
- Fama–MacBeth: DIS coefficient −1.55 (t = −3.98), implying a 1.03% a month (12.4% a year) high-low spread; 7.7% a year marginal contribution net of other predictors and existing disagreement proxies
- Robust to risk aversion γ from 0.5 to 8; p-values are unadjusted for multiple testing, as the authors note

Mentioned by `Campbell Harvey <https://x.com/camharvey>`__ in `this discussion <https://x.com/camharvey/status/2119841460883427394>`__. The co-author notes that disagreement gets far less attention than expectations, that the usual proxies have zero correlation with each other, so the measures of disagreement themselves disagree, and that high-disagreement stocks have low subsequent returns with a large, significant alpha: "it is not just the expectations that matter".

`Read the paper <https://doi.org/10.1016/j.jfineco.2026.104379>`__

Uncertainty-Aware Lookahead Factor Models for Improved Quantitative Investing
-----------------------------------------------------------------------------

A short ICML 2020 talk by Lakshay Chauhan, John Alberg (Euclidean Technologies) and Zachary Lipton (Carnegie Mellon University). Factor models rank stocks on current fundamentals, but returns are driven by future fundamentals. The authors build value factors from forecast fundamentals, estimate the forecast uncertainty and use it to scale the factor, then simulate portfolios on US stocks.

The setup uses EBIT divided by enterprise value (EV) as the value factor. The quantitative factor model (QFM) uses current EBIT. The lookahead factor model (LFM) uses EBIT forecast 12 months ahead by a deep network. The uncertainty-quantified variant divides the forecast by the predicted variance, so that companies with noisier forecasts are weighted less: EBIT forecast over sigma squared times EV. Because financial data is heteroskedastic, the network splits its final layer into a mean head and a variance head and is trained with a Gaussian likelihood, which penalises over-confident predictions. Epistemic uncertainty is added from Monte Carlo draws of the dropout mask. A clairvoyant model given true future fundamentals shows a large advantage, which motivates forecasting them. Models tested are auto-regression, linear, MLP and LSTM, each with and without uncertainty, with multi-task learning on all fundamentals, max norm and dropout, and a genetic-algorithm search for hyperparameters.

The portfolio simulation takes the top 50 stocks ranked by factor, rebalances monthly over 50 simulated years, uses point-in-time data without survivorship or look-ahead bias and includes transaction costs and price slippage. Out-of-sample performance covers 2000 to 2019. The authors conclude that forecasting fundamentals is valuable in quantitative investing and that deep networks that forecast fundamentals and their uncertainty improve return and Sharpe ratio.

**Data and code.** US stocks from 1970 to 2019 on NYSE, NASDAQ and AMEX with market capitalisation above $100 million (about 12,000 stocks). Inputs are five-year series at 12-month steps of fundamentals (revenue, cost of goods sold, EBIT, current and long-term debt), 1, 3, 6 and 9-month relative momentum, short interest, industry group and size category. The first period is split randomly 70/30 into training and validation sets, and 2000 to 2019 is held out. The data source is not named and no code is linked.

**Key metrics.** Out-of-sample 2000 to 2019, compound annual return (CAR) and Sharpe ratio, with forecast MSE in parentheses.

- S&P 500: CAR 6.05%, Sharpe 0.32
- Current-fundamentals QFM: CAR 14.0%, Sharpe 0.52 (MSE 0.65)
- Lookahead auto-regression: CAR 14.2%, Sharpe 0.56 (MSE 0.58)
- Lookahead linear: CAR 15.5%, Sharpe 0.64 (MSE 0.52)
- Lookahead MLP: CAR 16.1%, Sharpe 0.68 (MSE 0.48)
- Lookahead LSTM: CAR 16.2%, Sharpe 0.68 (MSE 0.48)
- Lookahead with uncertainty, LSTM: CAR 17.7%, Sharpe 0.84 (MSE 0.48)
- Lookahead with uncertainty, MLP: CAR 17.3%, Sharpe 0.83 (MSE 0.47)
- Pairwise t-statistics for the Sharpe difference between the uncertainty-aware models and QFM are 5.57 and 6.01. Maximum drawdown is not reported.

By Lakshay Chauhan, John Alberg, Zachary Lipton.

`Watch the presentation <https://slideslive.com/38927599/uncertaintyaware-lookahead-factor-models-for-improved-quantitative-investing>`__.

Time-Varying U.S. Equity Market Integration
-------------------------------------------

Filip Jedmo and Andrew J. Patton study whether the same equity factor exposure earns the same risk premium across the U.S. stock market. They estimate trailing three-year factor exposures and use a variant of k-means to group test portfolios by the prices they earn for those exposures. Cross-validation selects three groups that roughly correspond to the broad market, a small-cap core and a speculative periphery. The authors measure segmentation using the dispersion of factor risk prices across the groups after adjusting for estimation error.

Segmentation rises around episodes of market stress, with different timing and magnitudes across factors. Higher trading volume, illiquidity and recessions are associated with wider dispersion. Tighter funding liquidity is associated with more persistent dispersion. The authors' preferred-habitat model links these patterns to investor demand concentrated in particular segments and to the costs and risks arbitrageurs face when trading across them.

The study uses daily returns on 234 value-weighted U.S. equity portfolios from Kenneth French's data library from January 1963 through December 2024. The baseline uses the five Fama–French factors plus Carhart momentum. The macro-financial analysis starts in 1986 and uses inputs including CRSP trading volume and the FRED TED spread. The authors provide the group assignments and data construction in the `supplemental appendix <https://public.econ.duke.edu/~ap172/Jedmo_Patton_Mkt_Seg_sep26_APP.pdf>`__. A public replication package could not be verified.

Constant segmentation is rejected at p < 0.001, and daily tests reject equal risk prices at the 1% level on 62.2% of dates. In the highest segmentation tercile, allowing group-specific risk prices raises annualised Sharpe from 0.78 to 1.15 at a 10% ex ante volatility target (one-sided bootstrap p = 0.028). The gains in the low and middle terciles are 0.13 and 0.18 and are statistically insignificant. The comparison assumes frictionless trading and uses cluster assignments estimated over the full sample.

Mentioned by Piotr Pomorski in `this discussion <https://x.com/PtrPomorski/status/2126360401524805791>`__, where he highlights the changes in factor risk compensation over time and shares the paper's factor-level and aggregate segmentation indices.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7473221>`__

Characteristics Are Covariances: A Unified Model of Risk and Return
-------------------------------------------------------------------

Bryan Kelly, Seth Pruitt and Yinan Su introduce Instrumented Principal Components Analysis (IPCA) and use it to ask whether stock characteristics predict returns because they measure exposure to common risk factors or because they are "anomalies" that earn returns without risk. The paper was published in the Journal of Financial Economics 134(3), 2019, pages 501-524. It first circulated as NBER working paper 24540 in April 2018, and that draft is the version read here. In IPCA, each stock's factor loadings are a linear function of its characteristics, β = z'Γβ. The factors are latent and are estimated together with the mapping Γβ by least squares on the panel of individual stock returns. An optional intercept, α = z'Γα, also depends on characteristics. A bootstrap test of Γα = 0 checks whether a characteristic's return effect is fully explained by factor exposure or leaks into an alpha. A similar test measures each characteristic's contribution to the loadings while controlling for all the others.

Our summary: the method has three practical advantages. First, it needs far fewer parameters, because loadings come from characteristics rather than from per-stock time-series regressions. For the four-factor model the paper estimates 2,688 parameters, against 57,260 for the Fama-French five-factor model and 53,648 for four-factor PCA. Second, loadings change as soon as characteristics change, without rolling windows. Third, each month's factor return is a cross-sectional regression of returns on characteristic-implied betas, so the factor weights are known in advance like those of a sorted portfolio. The paper separates total R² (how much realised return variation the model explains) from predictive R² (how much of the cross-section of expected returns it explains). Standard PCA on individual stocks explains the most variation but has negative predictive R², so it describes risk well and expected returns badly. Instrumenting the betas of the Fama-French factors with characteristics roughly doubles their predictive R². With one IPCA factor the test rejects zero alphas. With two or more factors it does not, so the authors conclude that characteristics act as risk loadings rather than alphas. Only a few characteristics matter. Market beta, short-term reversal, size, 12-2 momentum and closeness to the 52-week high are significant at the 1% level. Long-term reversal, 12-7 momentum and total assets are significant at 5%. Value measures such as book-to-market and earnings-to-price are not significant, even after excluding financial stocks. For a systematic trader the paper offers a ready template: rank-transform a panel of characteristics, let IPCA learn a few factors from them, and use β'λ as the expected-return signal. Caveats: the factor tangency Sharpe ratios are gross of costs, and the authors note the tangency portfolio has high turnover because it relies on fast-moving signals such as momentum and short-term reversal. Risk prices are held constant, so all predictability comes through the loadings. "Risk factor" here means a source of common return variation; the model does not say whether its premium is rational compensation or common mispricing. The published version differs from the draft read here: its abstract reports five factors and ten characteristics significant at the 1% level. Its baseline also enters each characteristic directly and moves the split into mean and deviation to a robustness section. The published version uses 599 months from July 1964 to May 2014. A 2024 corrigendum corrects the published Table 14 only. The same method is applied to crypto in :doc:`A Factor Model for Cryptocurrency Returns <./cryptocurrency>`, and :doc:`Understanding Momentum and Reversal <./momentum>` uses these IPCA factors to study momentum.

Data and code: monthly US stock returns and 36 characteristics from Freyberger, Neuhierl and Weber (2017). The working paper's sample runs from July 1962 to May 2014 and covers 12,813 firms. Only stock-months with all 36 characteristics present are kept. Characteristics are ranked each month and mapped into [-0.5, 0.5]. In the working paper each characteristic enters twice, as its time-series mean and as its deviation from that mean, which gives 72 instruments plus a constant. The out-of-sample tests re-estimate the model every month from the midpoint of the sample using only past data. Seth Pruitt's `downloads page <https://sethpruitt.net/downloads.html>`__ links to the authors' Matlab code and data for the paper and to the 2024 corrigendum. Python implementations are available at `bkelly-lab/ipca <https://github.com/bkelly-lab/ipca>`__ (MIT licence) and Pruitt's own `sjpsjpsjp/ipca <https://github.com/sjpsjpsjp/ipca>`__.

Key metrics: all figures are from the April 2018 NBER working paper. Individual stocks, in sample, with zero alphas imposed: total R² is 15.1%, 17.0%, 18.5%, 19.4%, 19.9% and 20.3% for one to six factors. Predictive R² is 0.44%, 1.64%, 1.70%, 1.83%, 1.82% and 1.82% a month. Bootstrap p-values for zero alphas are 0.00% at one factor, then 15.4%, 32.9%, 38.2%, 59.4% and 13.0%. In a matched sample, the Fama-French five-factor model has a total R² of 21.9% but a predictive R² of only 0.29%. IPCA with five factors has 20.0% and 1.76%. Four-factor PCA has 29.0% total R² and negative predictive R². With characteristic-instrumented betas, the Fama-French five factors reach a 0.71% predictive R². On the 73 characteristic-managed portfolios, four-factor IPCA explains 97.7% of variation with a predictive R² of 2.97%. Only 4 of the 73 portfolios have significantly positive unconditional alphas against four IPCA factors. Out of sample, four-factor IPCA has 17.6% total and 0.57% predictive R² for stocks. The out-of-sample tangency :term:`Sharpe` ratio of IPCA factors is 2.55 with four factors, 3.54 with five and 3.60 with six. Observable models reach 1.29 (Fama-French five) and 1.37 (with momentum added). The first IPCA factor alone has a Sharpe of 0.48 against 0.46 for the market over the same period. Size and 12-2 momentum each add about 2 percentage points of total R². A model with only the eight significant characteristics reaches 18.9% total and 1.63% predictive R², against 19.4% and 1.83% with all 36. For the 1,000 largest stocks, four-factor IPCA has 30.0% total and 1.70% predictive R² in sample. Its out-of-sample tangency Sharpe ratio is 2.64 when estimated on large stocks only. With annual returns, four-factor predictive R² is 10.9% in sample and 3.33% out of sample.

By Bryan Kelly (Yale School of Management and NBER), Seth Pruitt (W.P. Carey School of Business, Arizona State University) and Yinan Su (University of Chicago Booth School of Business).

`Read the paper <https://doi.org/10.1016/j.jfineco.2019.05.001>`__

Shrinking the Cross-Section
---------------------------

Serhiy Kozak (University of Maryland), Stefan Nagel (University of Chicago) and Shrihari Santosh (University of Colorado Boulder) ask whether the stochastic discount factor (SDF) can be summarised by a few characteristic-based factors, as three-, four- and five-factor models assume. The paper was published in the Journal of Financial Economics 135(2), 2020, pages 271-292, and first circulated as NBER working paper 24070 in 2017. The SDF is linear in many long-short characteristic portfolios, all orthogonalised to the market. Its coefficients b are also the weights of the mean-variance efficient (MVE) portfolio. Estimating b by regression with dozens or thousands of factors overfits badly. So the authors use a Bayesian prior in which factor means are tied to their covariances. A factor can earn a high premium only if it is a major source of return variance. The posterior mean is b̂ = (Σ + γI)⁻¹μ̄. This equals maximising the cross-sectional R² with a penalty on the model's implied maximum squared Sharpe ratio. It also equals minimising the Hansen-Jagannathan distance with a ridge (L2) penalty. In principal-component space, the coefficient on each PC is shrunk by d/(d + γ), where d is that PC's variance, so low-variance PCs are shrunk the most. An extra lasso (L1) penalty, as in an elastic net, allows sparse solutions. Penalty strengths are chosen by three-fold cross-validation of the out-of-sample cross-sectional R². The L2 strength is expressed as κ, the prior root expected maximum squared Sharpe ratio.

Our summary: three findings stand out. First, there is little redundancy among published anomalies. For 50 anomaly portfolios, the best out-of-sample fit needs substantial L2 shrinkage but almost no sparsity, because nearly all 50 factors are needed. Forcing the SDF down to a few characteristics clearly hurts out-of-sample fit. Second, sparsity does exist in principal-component space. A few high-variance PCs of the same portfolios price them almost as well as the full model. Third, pure lasso performs poorly because the signals are correlated. Ridge-style shrinkage averages correlated measures, for example several valuation ratios, instead of picking one. On the 25 Fama-French size and book-to-market portfolios, the method recovers an SDF close to SMB plus HML, which serves as a sanity check. In a true hold-out test from 2005 to 2017, the MVE portfolio estimated on pre-2005 data has large alphas against the CAPM, the Fama-French six-factor model and a sparse five-characteristic model. For a quant combining many factor signals, the estimator is one line of linear algebra, with one economically interpretable tuning parameter chosen by cross-validation. It is a disciplined alternative both to hand-picking a few factors and to unconstrained mean-variance weights. A related shrinkage idea for covariance matrices is in :doc:`Honey, I Shrunk the Sample Covariance Matrix <./portfolio-construction>`. The authors point out the differences: here the covariance matrix is treated as known, being estimated from daily data, and the shrinkage handles uncertainty in means. Caveats: the cross-validated R² is biased upward because the penalties are chosen on the full sample, which the authors acknowledge. Market betas used for orthogonalisation are full-sample except in the hold-out test. Individual SDF coefficients have low t-statistics. There are no transaction costs. The hold-out alpha against the Fama-French six-factor model is significant for only two of the three portfolio sets.

Data and code: daily CRSP returns. The 25 Fama-French portfolios cover July 1926 to December 2017. There are 50 anomaly characteristics, built by the authors from standard definitions, from November 1973 to December 2017. The WFR set has 80 characteristics, made of 68 WRDS financial ratios and 12 lagged monthly returns, from September 1964 to December 2017. The interaction sets cover February 1974 and September 1968 to December 2017 and contain 1,375 and 3,400 portfolios. Each characteristic is ranked, centred and scaled by the sum of absolute deviations, so every portfolio is a zero-net long-short book with fixed gross exposure. Stocks below 0.01% of total market capitalisation are excluded, for example under $2 billion when the market is worth $20 trillion. Portfolios are rebalanced monthly. The interaction sets use two-fold cross-validation. The authors publish Matlab code at `serhiykozak/SCS <https://github.com/serhiykozak/SCS>`__ and daily and monthly managed-portfolio data on `Kozak's website <https://www.serhiykozak.com/data-code>`__.

Key metrics: the out-of-sample R² is maximised at κ ≈ 0.23 for the Fama-French 25 portfolios, κ ≈ 0.30 for the 50 anomalies and κ ≈ 1 for the WFR set. For anomalies, the method reaches an out-of-sample cross-sectional R² of about 30%. Level-only shrinkage in the style of Pástor and Stambaugh stays below 5%. Two PC factors capture about two-thirds of the maximum out-of-sample R², and ten PC factors get close to the maximum. Ten characteristic factors get less than a third of it. The strongest anomaly coefficients are industry relative reversals in low-volatility stocks (t = 3.53) and industry momentum-reversals (t = 1.94). Among PCs, PC4 (t = 4.25), PC1 (3.08), PC2 (2.65) and PC9 (2.51) are significant. In the WFR set, free cash flow to operating cash flow (t = 5.49) and accruals to average assets (t = 4.13) lead. A five-PC model (PCs 1, 2, 6, 7 and 19) gets close to the maximum R². With interactions, about 100 of the 1,375 or 3,400 factors suffice. Hold-out alphas for 2005-2017 are annualised in %, with the MVE portfolio scaled to the market's volatility and standard errors in brackets. 50 anomalies: 12.35 (5.26) against the CAPM, 8.71 (4.94) against Fama-French six factors, 9.55 (3.95) against a five-characteristic sparse model and 4.60 (2.22) against a five-PC sparse model. 80 WFR portfolios: 20.05 (5.26), 19.77 (5.29), 17.08 (5.05) and 3.63 (2.93). 1,375 anomaly interactions: 25.00 (5.26), 22.79 (5.18), 21.68 (5.03) and 12.41 (3.26).

By Serhiy Kozak (University of Maryland), Stefan Nagel (University of Chicago, NBER and CEPR) and Shrihari Santosh (University of Colorado at Boulder).

`Read the paper <https://doi.org/10.1016/j.jfineco.2019.06.008>`__

Does Academic Research Destroy Stock Return Predictability?
-----------------------------------------------------------

A landmark study of what happens to stock return anomalies after they are discovered and published. The authors replicate 97 variables that published studies found to predict cross-sectional stock returns. They compare each predictor's long-short returns in three periods: the original study's sample, after the sample ends but before publication, and after publication.

Our summary: the paper separates two reasons why a published anomaly weakens. The decline after the sample ends but before publication is an upper bound on data mining: returns are 26% lower out of sample. The further decline after publication reflects investors trading on what they read: returns are 58% lower after publication, so about 32 percentage points of the decline come from publication. Most anomalies do not disappear entirely. Predictors with stronger in-sample returns and higher t-statistics decay more. Decay is smaller in stocks that are costly to arbitrage, those with high idiosyncratic risk and low liquidity. After publication, a predictor's returns become more correlated with already published predictors and less correlated with unpublished ones, and trading volume and short interest in the affected stocks rise. This is the standard reference for haircutting a backtest's returns before trading it, alongside :term:`out-of-sample testing <Out-of-sample testing>`.

Data and code: CRSP and Compustat data for US stocks, with each predictor rebuilt following its original paper. The sample ends in 2013. Each predictor is a long-short portfolio of the extreme quintiles, and the declines are estimated with panel regressions that allow for correlation across portfolios.

Key metrics:

- The average in-sample monthly long-short return across the 97 predictors is 0.582%.
- 85 of the 97 predictors (88%) have in-sample t-statistics above 1.5.
- Returns are 26% lower out of sample and 58% lower after publication, both relative to the in-sample mean.
- The average correlation between predictor portfolios is only 0.033.

Cited in `this YRT Capital note <https://yrtcapital.xyz/research/layered-book.html>`__ to justify planning on a live Sharpe ratio of about 1.6 for a strategy that backtests at 2.0.

By R. David McLean and Jeffrey Pontiff. Published in *The Journal of Finance* 71(1), 2016.

`Read the paper <https://doi.org/10.1111/jofi.12365>`__

Replicating Anomalies
---------------------

One of the largest replication studies in finance. The authors rebuild 447 published stock market anomalies using one consistent method and find that most of them fail. Their explanation is microcaps: tiny stocks that make up about 60% of all listed companies but only 3% of total market value.

Our summary: many original studies weight all stocks equally, so their results are dominated by tiny stocks that are expensive to trade. This paper weights by market value and sets portfolio boundaries using NYSE stocks only, which limits the influence of microcaps. Most anomalies then lose their statistical significance, and those that survive are often much smaller than first reported. Anomalies based on liquidity and trading frictions do worst. The lesson for backtests is to check whether a result survives value weighting and the removal of the smallest stocks.

Data and code: US stocks, January 1967 – December 2014. The anomalies cover momentum, value, investment, profitability, intangibles and trading frictions. No code is included in the paper.

Key metrics:

- 286 of the 447 anomalies (64%) are not significant at the 5% level. With a stricter t-statistic cutoff of 3, 380 (85%) fail.
- 95 of the 102 trading friction variables (93%) fail.
- Repeating the test on the original studies' own sample periods gives a similar failure rate of 66%, so the longer sample is not the cause.
- The authors' q-factor model explains 115 of the 161 anomalies that remain significant.

The figures come from the June 2017 working paper saved here. The published version differs in details such as the number of anomalies. For the opposing view, see `Is There a Replication Crisis in Finance?`_

By Kewei Hou, Chen Xue and Lu Zhang. Published in *The Review of Financial Studies* 33(5), 2020.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2961979>`__

Is There a Replication Crisis in Finance?
-----------------------------------------

A direct reply to claims that most published stock market factors are false. The authors rebuild 153 factors across 93 countries and analyse them together with a Bayesian model. They conclude that most factors do replicate.

Our summary: the disagreement with `Replicating Anomalies`_ is largely about method, and the paper shows step by step how its choices raise the success rate from 35% to 82.4%. The biggest step is testing CAPM alpha instead of raw return, since a factor such as low beta is expected to have alpha but little raw return. The authors also use a longer sample, less extreme portfolio sorts, and exclude factors the original studies never claimed were significant. Many factors turn out to be versions of the same idea, so the 153 factors fall into 13 themes. The paper also reinterprets `Does Academic Research Destroy Stock Return Predictability?`_: some decline after publication is what a careful investor should expect, and does not show that a factor was false.

Data and code: 153 factors in 93 countries. The authors have released both the data set and the code.

Key metrics:

- Replication rate with raw returns: 55.6%, against 35% in Hou, Xue and Zhang. Excluding factors that were never significant: 61.3%. With CAPM alphas: 82.4%.
- With the Bayesian adjustment for multiple testing the rate is still 82.4%, with a standard error of 2.8%. It is also 82.4% in the global data.
- More than half of the factors replicate in 11 of the 13 themes. The exceptions are low leverage and size.
- 10 of the 13 themes have significantly positive weights in the best combined portfolio.

A factor that replicates is not necessarily profitable after trading costs. Two of the authors are affiliated with AQR Capital Management.

By Theis Ingerslev Jensen, Bryan Kelly and Lasse Heje Pedersen. Published in *The Journal of Finance* 78(5), 2023.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3774514>`__
