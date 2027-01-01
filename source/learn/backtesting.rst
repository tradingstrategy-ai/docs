.. meta::
   :description: Research papers and posts on backtesting methodology, overfitting, Sharpe ratio correction, walk-forward validation, and research design for trading strategies.

Backtesting & Research Methodology
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Backtesting — the evaluation of trading strategies on historical data — is both the central tool and the greatest source of self-deception in systematic trading research. When a strategy is tested across many parameter combinations or signal variants, the best-performing configuration is almost certainly a statistical artifact of multiple testing rather than evidence of genuine edge. The probability of finding a spurious strategy rises exponentially with the number of trials, making the methodology for measuring and correcting this bias as important as the signal research itself.

This collection covers the theoretical foundations of backtest overfitting — Combinatorially Symmetric Cross-Validation, the Deflated Sharpe Ratio, and the Probability of Backtest Overfitting — alongside practical frameworks for strategy validation including walk-forward analysis, parameter diversification, and robustness testing against random benchmarks. A recurring message across academic and practitioner sources is that backtests are sanity checks rather than predictions: they can reveal obviously broken strategies but cannot validate genuine edge without controls for data-mining bias. The bar for claiming a real edge requires Sharpe t-statistics closer to 3.0 than the conventional 1.96.

Related topics include :doc:`Machine Learning <./machine-learning>` for ML-specific overfitting concerns including triple-barrier labeling and purged cross-validation, :doc:`Risk Management <./risk-management>` for performance metrics used to evaluate strategies, and :doc:`Algorithmic Trading <./algorithmic-trading>` for the practical transition from backtested strategies to live deployment.

How to Avoid Overfitting Trading Strategies
-------------------------------------------

Running a lossy trading strategy would be a very costly mistake, so we spend a lot of effort on assessing the expected performance of our strategies. This task gets harder when we have limited data for this evaluation or when we experiment with the strategy for a longer time and risk manually overfitting the strategy on the same out-of-sample data.

`Read the Quantlane blog post <https://quantlane.com/blog/avoid-overfitting-trading-strategies/>`__.

AlgoXpert Alpha Research Framework: A Rigorous IS/WFA/OOS Protocol
-------------------------------------------------------------------

Transitioning a strategy from backtest to live trading is a common failure point for quantitative systems due to parameter overfitting, selection bias, and sensitivity to regime changes. This paper presents the AlgoXpert Alpha Research Framework, a standardised three-stage evaluation protocol: In-Sample (IS) analysis that targets stable parameter regions rather than single optima; Walk-Forward Analysis (WFA) with rolling windows and purge gaps to prevent information leakage, governed by majority-pass and catastrophic-veto rules; and Out-of-Sample (OOS) testing under strict parameter lock with no further tuning.

The framework applies a defense-in-depth structure with three layers: structural safeguards (cliff veto), execution controls (spread and leverage guards), and equity protection mechanisms (circuit breakers and a kill switch). A case study on USDJPY M5 intraday data demonstrates how to detect overfitting through performance decay and drawdown behaviour across chronological stages. A post-validation comparison of four alpha variants (v1–v4) reveals rank reversal when the optimisation objective changes from maximising Sharpe ratio to minimising maximum drawdown — illustrating the fundamental trade-off between risk-adjusted performance and tail risk control.

Key metrics: The paper compares four alpha variants in a USDJPY M5 case study. Rank reversal between variants is observed when switching the objective from Sharpe maximisation to max drawdown minimisation. No single aggregate Sharpe/return figure is presented; the framework is methodological rather than a performance report of a specific strategy.

Mentioned by `QFinancePapers <https://x.com/QFinancePapers>`__ in `this discussion <https://x.com/QFinancePapers/status/2031642071665131616>`__.

By The Anh Pham, Bao Chan Nguyen, and Nguyet Nguyen Thi, March 2026.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6303279>`__

The Sharpe Stability Ratio: Temporal Consistency of Risk-Adjusted Performance
------------------------------------------------------------------------------

This paper introduces the Sharpe Stability Ratio, a metric that measures how consistently a strategy delivers its risk-adjusted performance over time rather than simply its average Sharpe ratio over the full sample. A high average Sharpe that comes from a few concentrated periods of outperformance is less reliable than a consistently positive Sharpe across many sub-periods, and this metric quantifies that distinction.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6344658>`__

The 10 Reasons Most Machine Learning Funds Fail
-----------------------------------------------

Marcos López de Prado (Journal of Portfolio Management 2018) distils the ten most common methodological mistakes that cause quantitative ML funds to fail in practice. The paper is the canonical practitioner reference for the methodology family that follows: information-driven bars, triple-barrier labelling, meta-labelling, sample uniqueness, purged K-fold cross-validation, combinatorial purged CV, deflated Sharpe ratio, and probability of backtest overfitting.

Our summary: this is the single most important methodological paper for anyone doing serious machine-learning research on financial time series. It is prescriptive rather than empirical — the value is in the enumeration of pitfalls and the recipes to fix them. The ten pitfalls include: the lone-PM research model, research-through-backtesting, fixed chronological time bars, integer differentiation, fixed-time-horizon labelling, learning direction and size jointly, ignoring the non-IID structure of financial data, leaky cross-validation, walk-forward backtesting, and in-sample-maximised backtests. Every item on this list corresponds to a quantifiable source of bias or overfitting, and every one has a concrete fix.

Key metrics: this is a methodological paper. The operational claim is that the vast majority of quantitative ML strategies fail out-of-sample because of one or more of the ten pitfalls, and that the listed corrections (CPCV, DSR, PBO, triple-barrier, meta-labelling, sample uniqueness) are individually necessary.

`Read the paper <https://www.garp.org/hubfs/Whitepapers/a1Z1W0000054x6lUAA.pdf>`__

The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality
-------------------------------------------------------------------------------------------------

David H. Bailey and Marcos López de Prado introduce the Deflated Sharpe Ratio (DSR) — a closed-form correction to the standard Sharpe ratio that accounts for selection bias under multiple testing when many trial strategies are evaluated, and for non-normal return distributions via higher-moment terms. Published in The Journal of Portfolio Management (2014).

Our summary: the Sharpe ratio is a very unreliable performance metric in any research pipeline that tests more than a handful of candidate strategies. DSR addresses the root problem by computing the probability that the observed Sharpe of the selected strategy exceeds a given benchmark Sharpe, conditional on the number of trials, the cross-sectional variance of trial Sharpes, and the skewness and kurtosis of returns. In practice, DSR is the mandatory deflator for any parameter-sweep or grid-search backtest; without it, reported Sharpes are systematically optimistic.

Key metrics: methodological paper providing the closed-form DSR formula and worked examples. The operational benefit is a probability-valued confidence statement about the true Sharpe, calibrated to the search budget used to find the strategy.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551>`__

The Probability of Backtest Overfitting
---------------------------------------

David H. Bailey, Jonathan M. Borwein, Marcos López de Prado, and Qiji Jim Zhu propose a general framework — Probability of Backtest Overfitting (PBO) — to assess the likelihood that a strategy selected as best in-sample will underperform the median strategy out-of-sample. They introduce Combinatorially Symmetric Cross-Validation (CSCV) as a model-free, non-parametric estimator of PBO. Published in the Journal of Computational Finance (2017).

Our summary: this is the companion paper to the Deflated Sharpe Ratio and the practical workhorse behind any honest evaluation of a multi-trial backtest. The authors demonstrate that standard hold-out and walk-forward evaluations are structurally unreliable for strategy selection — they consistently underestimate the true risk that the selected strategy is a lucky survivor of multiple testing. CSCV fixes this by partitioning the time series into equally-sized blocks and exhaustively evaluating every combinatorially-symmetric assignment of blocks into in-sample and out-of-sample halves. The fraction of configurations in which the IS winner underperforms the OOS median is the PBO estimate.

Key metrics: PBO is defined as the probability that the IS-best strategy underperforms the OOS-median strategy; naive hold-out is shown to be systematically unreliable for strategy selection.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253>`__

Parameter Diversification: Running Multiple Variations to Reduce Overfitting
-----------------------------------------------------------------------------

Research Article #64 from Trading Research Hub. Makes the case for parameter diversification as a key technique for building robust trading strategies. Rather than optimizing for a single set of parameters, the approach involves running multiple parameter variations simultaneously and averaging their signals or allocations.

The article demonstrates how parameter diversification reduces the risk of overfitting and creates more stable performance across different market regimes. By blending signals from multiple parameter sets, the strategy becomes less sensitive to any single configuration being optimal, resulting in smoother equity curves and more reliable out-of-sample performance.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/parameter-diversification-the-key>`__.

Backtests Are Sanity Checks, Not Predictions: Rethinking Historical Testing
---------------------------------------------------------------------------

Research Article #51 from Trading Research Hub. Addresses the most commonly asked question in systematic trading: "How do I know my backtest will work?" The article explains why backtesting doesn't serve the purpose most traders believe it does, reframing how systematic traders should think about historical testing.

The article argues that backtests are not predictions of future performance but rather sanity checks that help identify obviously flawed strategies. It presents a more realistic framework for using backtests as part of a broader strategy validation process, helping traders avoid the trap of optimizing for historical performance at the expense of real-world robustness.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-truth-about-backtesting-to-find>`__.

A Single Robust Validation Method Worth More Than 100 Backtests
---------------------------------------------------------------

Research Article #50 from Trading Research Hub. Explores a methodology for building trading strategies with higher confidence in their forward performance. The article argues that a single robust validation method is more valuable than running hundreds of backtests with different parameters.

The article presents a practical framework for strategy development that goes beyond simple backtesting, incorporating techniques for assessing whether a strategy's edge is likely to persist in live markets. It addresses the fundamental challenge of distinguishing real trading signals from noise in historical data, offering a systematic approach to strategy confidence assessment.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/this-1-method-is-worth-more-than>`__.

Vs Random Benchmarking: Detecting Lucky Backtests
--------------------------------------------------

An article presenting the "versus random" benchmarking approach for detecting strategies that appear profitable but are actually lucky data-mining artifacts. The core principle is that if a strategy cannot meaningfully exceed the performance of the best randomly generated strategy, there is a strong chance it is overfit to historical noise rather than capturing real market dynamics.

The article covers common implementation mistakes including comparing against average random performance instead of best random, failing to match constraints between real and random strategy searches, and mismatching the fitness metric used for comparison. It also discusses how Build Alpha v3 automates this test as a pre-generation filter.

Mentioned by Build Alpha in `this discussion <https://x.com/buildalpha/status/2020940208091312594>`__.

`Read the blog post <https://www.buildalpha.com/vs-random-test/>`__.

Distinguishing Genuine Trading Signals from Random Noise
---------------------------------------------------------

An article focused on understanding how to distinguish genuinely insightful trading signals from random noise. The article covers data standardization for accurate signal analysis, the use of Average True Range (ATR) for measuring signal impact, and how random simulations can misleadingly appear as strong signals.

The article provides practical backtesting results comparing common trading triggers and evaluates their true signal strength. It emphasizes the critical importance of benchmarking any signal against random alternatives, connecting to Nassim Taleb's concept of being "Fooled by Randomness" in the context of systematic trading strategy development.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/exploring-signal-strength-in-trading>`__.

A Framework for Separating Market Signal from Noise in Trading
--------------------------------------------------------------

An article deconstructing the concepts of signal and noise in systematic trading. The article defines signal as a component or set of elements that consistently generates a positive skew toward an investment position, while noise represents random data occurrences that appear to trigger market movements but lack a concrete basis.

The article provides a framework for distinguishing between genuine market signals and noise, using practical examples to illustrate how rules that appear profitable may have no fundamental basis. It emphasizes benchmarking supposed signals against random alternatives to test whether observed patterns reflect genuine market dynamics or are merely artifacts of data mining.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/decoding-the-market-understanding>`__.

Data Mining for Trading Alphas: Navigating Overfitting Risks
------------------------------------------------------------

An article navigating the complexities of data mining in trading strategy design. The author examines the paradox of searching for alpha: while the common wisdom is to start from a hypothesis to avoid overfitting, the very process of examining historical data to find effective parameters involves a form of data mining.

The article explores whether data mining is an overlooked virtue or a hidden pitfall in systematic strategy development. It addresses the tension between generalized machine learning approaches and more targeted creative analysis, and discusses how to build confidence in strategies discovered through data-driven exploration while managing the overfitting risks inherent in the process.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/striking-gold-in-the-data-mine-pursuing>`__.

The Overfitting Problem in Quant Finance
-----------------------------------------

A deep dive into why most impressive backtests are statistical illusions, covering the mathematical foundations of overfitting detection in quantitative trading. The post walks through walk-forward analysis and Walk-Forward Efficiency (WFE), explains how serial correlation can inflate annualized Sharpe ratios by over 65%, and introduces López de Prado's Probabilistic Sharpe Ratio and Deflated Sharpe Ratio as tools for accounting for multiple testing bias.

The post then covers Combinatorial Purged Cross-Validation (CPCV) as a more robust backtesting methodology that removes overlapping training data and adds embargo periods to block serial correlation leakage, producing a full distribution of out-of-sample Sharpe ratios instead of a single number. The key takeaway: with 5 years of daily data and more than roughly 45 strategy variations tested, finding a fake winner with a strong Sharpe ratio is virtually guaranteed — and the t-statistic bar for claiming a real edge should be 3.0, not the traditional 1.96.

By Alekzz (@AIexey_Stark).

`Read the article <https://x.com/AIexey_Stark/status/2026373039839936982>`__

Fooled by Randomness, Over-fitting And Selection Bias
-----------------------------------------------------

Software programs that combine technical indicators with entry and exit conditions to design trading strategies can produce impressive equity curves — but due to data-mining bias, it is very difficult to distinguish random strategies from those with genuine predictive power. This article demonstrates how selection bias leads traders astray: when many strategy variations are tested, the best-performing one is almost certainly a statistical fluke rather than evidence of a real edge.

The post offers practical suggestions for minimizing the probability of having found a random strategy, including testing whether the underlying generation process is deterministic, stripping exit logic to evaluate entry timing intelligence, checking if performance degrades with small parameter changes, and comparing strategy results against random entry benchmarks.

By Michael Harris.

Mentioned by `Michael Harris (@mikeharrisNY) <https://x.com/mikeharrisNY/status/2031735775356674454>`__.

`Read the blog post <https://www.priceactionlab.com/Blog/2012/06/fooled-by-randomness-through-selection-bias/>`__

Survivorship Bias in Backtesting
---------------------------------

An explanation of survivorship bias and why it matters in backtesting trading strategies. When historical databases only include stocks that still exist today, backtests can produce misleadingly optimistic results by ignoring companies that went bankrupt or were delisted. The post illustrates the problem with concrete examples and explains how to use survivorship-bias-free data from providers like Norgate Data to get more realistic backtest results.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/survivorship-bias/>`__.

My 7-Step Framework For Accurate Backtesting
--------------------------------------------

A practical guide presenting a seven-step framework for ensuring backtesting accuracy in systematic trading strategy development. The article addresses the gap between traders who discuss backtesting problems and those who actually work to ensure their backtests are as accurate as possible for live deployment.

The framework covers the key pitfalls that lead to misleading backtests, including look-ahead bias, survivorship bias, and improper cost modeling. Each step provides actionable guidance for systematic traders to improve the reliability of their historical testing, ultimately increasing confidence that strategies will perform as expected when deployed with real capital.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/my-7-step-framework-for-accurate>`__.

Robustness Testing Methods to Validate Trading Strategy Integrity
-----------------------------------------------------------------

Research Article #37 from Trading Research Hub. Addresses the fundamental question every systematic trader faces: will a developed trading system actually make money when deployed live? The article focuses on securing model integrity against bad assumptions through systematic robustness testing.

The article presents multiple methods for validating that a trading strategy's edge is real rather than an artifact of overfitting or data mining. It covers practical robustness testing techniques that can be applied to any systematic strategy, helping traders tilt the odds in their favor before committing real capital.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-37-robustness-validation>`__.

The Dangers of Parameter Fitting: Generating Profitable Signals on Random Data
------------------------------------------------------------------------------

Research Article #36 from Trading Research Hub. Demonstrates the dangers of parameter fitting by generating trading signals on completely random data. The study provides a practical examination of how easily standard technical analysis tools can appear profitable when applied to noise.

The article is important because financial data contains significant randomness, making it difficult to distinguish real signals from spurious patterns. By showing how standard optimization techniques can produce impressive-looking equity curves on data with no real signal, the article provides a compelling warning against overfitting and a framework for testing whether observed patterns are genuine.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-36-fitting-signals>`__.

Signal Validation Techniques Inspired by Robert Carver's Systematic Trading
---------------------------------------------------------------------------

Research Article #35 from Trading Research Hub. Focused on testing and verifying trading signals effectively, inspired by Robert Carver's book "Systematic Trading." The article addresses the common question of whether a given trading signal actually makes sense, using examples like RSI-based rules.

The article presents a framework for signal validation that goes beyond simple backtesting to assess whether a signal has genuine predictive power. Drawing from established systematic trading literature, it helps traders develop a more rigorous approach to evaluating trading rules before incorporating them into live strategies.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-35-building-robust>`__.

AlphaGlass and the End of Backtest Theater
------------------------------------------

Milos Maricic argues that interpretability is becoming the only honest measure of out-of-sample edge, and that institutional allocators should demand characteristic-level attribution from quant managers pitching ML-driven equity strategies. The post centers on AlphaGlass (Bell, Kakhbod, Lettau, Nazemi; NBER), a characteristic-based portfolio model that forces every expected-return contribution to trace to a firm characteristic or low-order interaction, eliminating the overfitting that black-box optimizers conceal in-sample.

Beyond AlphaGlass, the post reviews an arXiv survey of LLM stock-forecasting papers, identifying three systematic failure modes — illiquidity premia, data leakage from pretrained models, and horizon misspecification — that inflate published signal quality. It also covers multi-agent LLM universe filtering, LLM-driven bubble dynamics, chain-of-thought reasoning that still coordinates on speculative equilibria, and an ECB working paper on architecture-level systemic risk from AI adoption. The overarching message: managers who cannot decompose returns into economically interpretable drivers are selling backtest theater.

By Milos Maricic.

`Read the blog post <https://thespecification.substack.com/p/alphaglass-and-the-end-of-backtest>`__.

Walk Forward Correlation: A Diagnostic for Over-Fitting and Structural Edge in Trading Strategy Optimisation
-------------------------------------------------------------------------------------------------------------

Martyn Tinsley (SSRN working paper, 2025) introduces Walk Forward Correlation (WFC) as a diagnostic for separating genuine structural edge from over-fitting in optimised trading strategies. Whereas the older Walk Forward Efficiency (WFE) metric of Pardo (1992, 2008) compares the in-sample and out-of-sample performance of a single chosen parameter set, WFC evaluates the entire optimisation surface: it computes performance metrics for all parameter combinations on both the in-sample (IS) and out-of-sample (OOS) datasets and reports the Pearson correlation between IS and OOS performance across the full n-dimensional parameter space.

The interpretation is direct. A high positive WFC means the IS performance landscape is predictive of the OOS landscape — the optimiser is detecting something real, and over-fitting has been effectively constrained. A WFC near zero means IS performance contains no information about OOS behaviour, implying either over-fitting or the absence of any structural edge. A negative WFC is a strong rejection signal: the IS-best parameters are systematically the OOS-worst, a classic over-fitting signature that ordinary WFE cannot detect because it collapses to a single number for the chosen parameter set.

Our summary: WFC sits in the same diagnostic family as Bailey, Borwein, López de Prado & Zhu's Probability of Backtest Overfitting (PBO) and Combinatorially Symmetric Cross-Validation (CSCV) — all of them test the optimiser rather than the optimised winner — but it is much cheaper to compute and easier to interpret. Recommended workflow: run walk-forward optimisation, compute WFC on the parameter grid as a first-line filter (reject if WFC is near zero or negative), then follow up with PBO/CSCV for a probability estimate and the Deflated Sharpe Ratio for selection-bias-adjusted significance. Caveats: WFC is sensitive to the choice of performance metric (return vs. Sharpe vs. Sortino can give different answers), depends on a single IS/OOS split unlike CSCV's combinatorial averaging, says nothing about non-stationarity or lookahead-leakage contamination, and lacks published critical values — practitioners should bootstrap a null distribution for their specific parameter grid. The paper is a practitioner SSRN working paper rather than a peer-reviewed academic publication and should be used alongside, not in place of, the established PBO/DSR machinery.

Data: a methodological paper, no proprietary dataset is required. WFC can be computed on any backtest that produces a parameter grid with both IS and OOS performance metrics. No public source code is released, but the metric is a single line of NumPy/Pandas — ``np.corrcoef(is_metric_vector, oos_metric_vector)[0,1]`` across the flattened parameter grid — making it trivially reproducible.

Key metrics: WFC is itself the headline metric. Interpretation guideline from the paper: WFC > 0.5 indicates strong predictive value of the IS landscape for OOS, WFC near zero indicates no edge or severe over-fitting, and WFC < 0 indicates active anti-prediction (over-fitting to in-sample noise). No formal critical-value table is provided; significance should be assessed by bootstrapping a null distribution on shuffled OOS data.

By Martyn Tinsley.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6324079>`__

Algo Advantage 053 — Martyn Tinsley: Walk Forward Correlation, A New Tool for Robust Strategy Design
-----------------------------------------------------------------------------------------------------

Part 2 of a two-part Algo Advantage podcast presentation with Martyn Tinsley, hosted by Simon M. Part 1 (episode 052, "Beyond the BackTest") establishes the foundational principles for disciplined strategy research — data integrity as model risk rather than clerical overhead, restraint in model design ("simple models have an underrated virtue: they fail transparently"), stress testing over optimisation, and implementation realism from inception — and builds toward Part 2's introduction of the Walk Forward Correlation (WFC) methodology that is the subject of Tinsley's `SSRN working paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6324079>`__.

Episode 053 develops WFC in detail. Rather than asking whether a single best-performing parameter set survives out-of-sample testing — which can succeed through pure chance — WFC examines whether the entire optimisation surface demonstrates consistency between in-sample and out-of-sample results. The diagnostic asks whether "the optimisation process itself was informative" across all parameter combinations, not just lucky winners. The methodology computes correlation (Pearson or alternative rank-based measures) between in-sample and out-of-sample performance across the full parameter grid: high positive correlation signals structural stability, low or negative correlations suggest over-fitting or regime instability.

A critical caveat surfaced in the discussion: WFC measures *predictive consistency*, not *profitability* — a system can rank parameters identically across periods yet still lose money. The practitioner heuristic Tinsley emphasises is to evaluate the parameter space geometry holistically: look for "smooth topologies" where parameter changes produce proportional performance shifts, because chaotic surfaces with sharp performance cliffs typically mask over-fitting even when WFC looks acceptable. Genuine edge is signalled by the combination of (1) positive out-of-sample performance, (2) high WFC, and (3) smooth optimisation surfaces — not by any single one of these in isolation. The episode is the most accessible practitioner-level explanation of the WFC framework and pairs naturally with the SSRN paper for anyone implementing it.

Hosted by Simon M with guest Martyn Tinsley. The same episode is mirrored on YouTube at `youtu.be/ji2ms6fCGvI <https://www.youtube.com/watch?v=ji2ms6fCGvI>`__ and as written show notes on `Algo Advantage Substack <https://algoadvantage.substack.com/p/053-martyn-tinsley-walk-forward-correlation>`__.

`Listen to the podcast <https://www.algoadvantage.io/podcast/053-martyn-tinsley-2/>`__

Walk-Forward Optimization (WFO): A Framework for More Reliable Backtesting
---------------------------------------------------------------------------

A practitioner introduction to walk-forward optimisation that contrasts the rolling-window WFO approach with the static optimise-once / validate-once backtest. The post illustrates WFO with a portfolio allocation example spanning 2010–2025, where a five-year training window advances yearly to create sequential optimisation-validation pairs. The author argues that WFO provides a more realistic assessment of strategy performance by continuously re-optimising on recent data while always validating on truly unseen periods, more closely mirroring how a live trader actually adapts their parameters over time.

The post is balanced about limitations. WFO reduces over-fitting risk and improves data efficiency compared to a single hold-out, but window-size selection itself introduces bias (a form of meta-overfitting), market regime changes are detected only reactively rather than predictively, and the computational cost of running the full sweep at every window step is substantially higher than a single backtest. The piece is a useful first reference for the practical mechanics of WFO before reaching for the heavier statistical machinery of PBO/CSCV or the Deflated Sharpe Ratio.

By Ajay Pawar, QuantInsti.

`Read the blog post <https://blog.quantinsti.com/walk-forward-optimization-introduction/>`__

Walk-Forward Analysis vs. Backtesting: Pros, Cons, and Best Practices
----------------------------------------------------------------------

A Surmount blog post comparing traditional backtesting against walk-forward analysis as validation methodologies. Traditional backtesting offers speed and simplicity but is vulnerable to strategies becoming "exquisitely adapted to past market noise rather than capturing genuine, repeatable patterns." Walk-forward analysis addresses this by repeatedly re-optimising on historical periods and testing on subsequent unseen data, simulating realistic trading conditions, but introduces its own pitfalls — most notably "meta-overfitting" when practitioners iteratively adjust window sizes and fitness functions until results look favourable.

The post advocates a layered validation framework rather than treating WFA as a silver bullet: traditional backtesting for rapid concept elimination, walk-forward analysis for multi-regime robustness confirmation, hold-out testing on permanently reserved data, and finally paper trading in live markets. Specific configuration guidance is given — optimisation windows typically spanning 2–4 years and validation periods 3–6 months — together with a recommendation to document all iterations and maintain an audit trail to prevent unconscious data mining. The piece is short but unusually disciplined about acknowledging that no historical validation fully substitutes for forward testing that reveals execution challenges invisible in backtests.

By Surmount.

`Read the blog post <https://surmount.ai/blogs/walk-forward-analysis-vs-backtesting-pros-cons-best-practices>`__

Backtesting Series – Episode 2: Cross-Validation Techniques
------------------------------------------------------------

A Bocconi Students Investment Club (BSIC) explainer on cross-validation methodologies adapted for trading-strategy evaluation. The post covers K-fold validation with temporal-order preservation to prevent look-ahead bias and walks through why naive K-fold is problematic in finance: serial dependencies in asset returns violate the independence assumption, and repeated model refinement on the same folds tends to produce false discoveries — strategies that appear profitable by chance rather than by genuine predictive power.

The piece then walks through walk-forward backtesting as the standard remedy — training on history, testing on subsequent periods, and expanding the training window forward through time — noting that while this approach respects temporal ordering and eliminates look-ahead bias, it uses less training data per fold and remains vulnerable to over-fitting to specific historical segments. The post closes by introducing Giuseppe Paleologo's Rademacher Anti-Serum methodology as a mathematically rigorous alternative that provides lower bounds on strategy performance by quantifying data-snooping and estimation error directly, offering practitioners a more principled framework than either K-fold or walk-forward alone.

By BSIC (Bocconi Students Investment Club).

`Read the blog post <https://bsic.it/backtesting-series-episode-2-cross-validation-techniques/>`__

Cohort-Level Bid/Ask Depth for Realistic Options Backtests
----------------------------------------------------------

A short practitioner note arguing that most iron condor (and options strategy) backtests overstate returns because they assume execution at the mid price. In reality a multi-leg options structure has to cross the bid/ask spread on every leg, and the fillable price depends on available depth, not the theoretical mid. Cayo Largo backtests against cohort-level bid/ask depth captured across Deribit, Derive, and Thalex, so the fills reflect what a trade of a given size would actually have executed at rather than an idealised midpoint.

The distinction matters most for spread-sensitive, multi-leg structures like iron condors, where four legs each pay half-spread; using mid quietly credits the strategy with liquidity that was never there, and the error compounds across rebalances. Sourcing depth per cohort (grouped by instrument, expiry, or moneyness) across several venues lets a backtest model the realistic top-of-book — and, where depth is thin, the slippage into deeper levels — producing fill assumptions that survive contact with live trading.

Mentioned by Halcyon Waters (@Halcyon_Waters), a crypto options data provider built by ex-bank quants, in `this discussion <https://x.com/Halcyon_Waters/status/2080981156393046040>`__, where they note that "Most iron condor backtests use mid price" and describe testing against cohort-level bid/ask depth across Deribit, Derive and Thalex to model realistic fills.

`Read the post <https://x.com/Halcyon_Waters/status/2080981156393046040>`__.

Why Published Trading Edges Still Work Decades Later
------------------------------------------------------

A short essay on why a strategy whose rules were published in a book decades ago can still be profitable today, and what that implies for how research should be conducted. The author's starting observation is that several strategies in his own portfolio use almost the exact same rules as ones published decades ago, yet still work — which he argues is not a paradox once you ask *why* an edge exists rather than whether it is secret.

The post proposes a four-part taxonomy of durable edge. A **structural edge** exists because of how markets are organised — institutional flows, hedging, rebalancing, execution constraints, and forced buying and selling. A **behavioral edge** exists because investors repeatedly make the same mistakes: underreacting, overreacting, chasing performance, panicking, anchoring, and herding. A **risk premium** compensates you for accepting a risk, drawdown profile, or payoff structure that other investors are unwilling or unable to tolerate. A **capital constrained edge** is profitable at small size but lacks the capacity to matter to institutions managing billions.

Our summary: the practical conclusion is a useful corrective to the secrecy instinct common among retail systematic traders — if an edge rests on any of these four foundations, publishing it does not destroy it, because none of the four mechanisms are undone by more people knowing about them. Institutions almost certainly discovered some version of the underlying effect long before you did, and the ones that could arbitrage it away either already have or are structurally prevented from doing so at the sizes they run. The author's reframing of the research question is the part worth keeping: instead of searching for secret indicators and magical combinations of rules, ask what persistent market behavior or economic phenomenon a strategy is actually harvesting. That question is also a practical overfitting filter — a strategy with no answer to it is far more likely to be a data-mining artifact than one with a clear structural or behavioral mechanism behind it.

Evidence offered: a single chart showing a popular Larry Williams strategy published in the 1990s, traded long and short from 2008-01-01 to 2025-12-31, with a cumulative result of roughly +82R. The equity curve is choppy and roughly flat through 2008–2010 before climbing steadily, with the steepest gains concentrated near the end of the sample. The author attributes its persistence to a behavioral edge. Note the limits of this as evidence: the specific strategy rules are not stated in the post, results are shown in R multiples with no stated risk per trade, trade count, drawdown, or cost assumptions, and the chart is a single illustrative case rather than a systematic test of the taxonomy.

Mentioned by D. Martin (@dmartin_trading), a systematic trader, in `this discussion <https://x.com/dmartin_trading/status/2089351541203562918>`__, where he writes that "for most retail traders, sharing a strategy is unlikely to suddenly make the edge disappear or become 'too crowded'" and that "if you find a system that consistently makes money, it's probably not a secret."

By D. Martin.

`Read the post <https://x.com/dmartin_trading/status/2089351541203562918>`__.

I Tested 1,800 Bollinger Bands Breakout Strategies (Here's the Winner)
-----------------------------------------------------------------------

Tomas Nesnidal describes a no-code search over 1,800 intraday Bollinger-Band breakout variants on E-mini Nasdaq, varying the band configuration and ATR-based entry space while restricting the strategy to Mondays and closing positions before midnight. The selected candidate used a 1.8-ATR space multiplier. Rather than presenting its in-sample equity curve alone, the article checks whether the adjacent 1.7 and 1.9 settings also perform, ranks the parameter under walk-forward analysis, applies the platform's proprietary robustness and recent-data-alignment measures, and checks recent performance on YM, ES, and RTY.

The useful methodological point is the insistence that a candidate should occupy a stable region of the parameter surface and survive time- and market-based validation, not merely be the best result from a large search. The reported 86% ``robustness index``, walk-forward rank, and cross-market results are platform-defined, hypothetical backtest claims rather than independently reproducible evidence; the article does not disclose the full parameter grid, sample dates, performance statistics, transaction costs, or the definition of its robustness metric. Its claim that the edge is only three to four years old also makes a genuinely untouched holdout and live forward test especially important.

Mentioned by Breakout Trading Academy (@onlybreakouts) in `this X discussion <https://x.com/onlybreakouts/status/2099958995003797854>`__, which highlights the Monday-only, 1.8-ATR configuration and its neighbor, walk-forward, and recent-data checks.

By Tomas Nesnidal.

`Read the blog post <https://breakoutos.com/blog/bollinger-bands-breakout-strategy>`__.

.. _example-backtesting-biases-and-the-bilbo-box-breakout:

Backtesting, Biases, and the Bilbo Box Breakout
-----------------------------------------------

A plain-English writeup from a retail trader (a former investment professional) covering a specific options breakout strategy, the backtest behind it, the biases that make backtests lie, and how the author uses adversarial AI review to catch them. The strategy is an adaptation of Saty Mahajan's "Bilbo Box": on the hourly chart, wait for the Saty Phase Oscillator to paint grey "compression" candles, draw a box around the first five, and buy a call roughly one strike out of the money with about 28 days to expiry when an hourly candle closes above the box high between 10:00 and 15:00 ET. Three gates must pass — at-least-normal volume for that hour, price above the daily 21 EMA, and a bid-ask spread of 5% of mid or less — and exits are on the stock's price only: a 5-minute close below the box low, a loose trailing stop after a full daily ATR move (giving back up to 75% of open gains), or a 10-trading-day time stop. Every premium-based stop, profit target, and "cut losers on day one" variant tested made results worse, and shorting downside breaks tested at zero to negative.

Across 1,031 trades on 20 megacap names from January 2019 to July 2026, priced against real historical option quotes, the strategy averaged about +11.9% of premium per trade (day-clustered t = 3.56), with a 41% win rate and a median trade of −6.7% — a small number of large winners paying for long strings of small losers. Both halves of the sample were independently profitable (+9.9% in 2019–2022, +13.2% in 2023–2026). Compounding at 4% of account per trade turns $10,000 into roughly $660,000 over 7.5 years with a 43% maximum drawdown; a Monte Carlo resampling of whole trading days shows the median one-year path roughly 1.8x-ing the account and about 1 in 12 paths ending down. The author is candid about the caveats: the exit rule passed a genuine out-of-sample test but the strike and expiry choice was made on the whole record, the ticker list is survivorship-biased, and long-only megacap momentum bleeds in bear markets (2022 was the worst stretch). The strategy is now in a three-month public paper forward test before any real capital is allocated.

The second half is a short primer on what a backtest is — turning a story into a measurable claim with a sample size attached — and the three biases the author sees most: lookahead bias (conditioning on information not available at decision time), survivorship bias (testing on today's winners), and overfitting/data mining (test enough variants and something looks great by chance). The stated goal of a backtest is not to produce a big number but to survive attempts to kill it: year splits, held-out tickers, worst-case fills, cluster-robust statistics, and adversarial code review. On tooling, the author uses Claude Code and Codex for the pipeline work and has each model audit the other's analysis with instructions to hunt for bugs and biases rather than be agreeable, estimating this catches a major flaw at least 90% of the time — including an expiry-anchoring lookahead bug found before the headline number was ever computed.

By Milkman Trades (@MrMilkTrading).

`Read the blog post <https://milkmantrades.com/backtesting-writeup.html>`__.

Monday NQ Shorts When Friday's High Holds
------------------------------------------

Jan (Algo Trader) describes a simple weekday-pattern strategy that shorts NQ futures every Monday when the previous Friday's high was never broken. The post reports a backtest on real tick data from February 2022 through May 2026 and presents the results through a Roboquant backtest dashboard.

The displayed results are strong but concentrated in a small sample: 62 trades produced a reported +573.30% return, +$57,330 net P&L, 2.96 profit factor, 22.6% win rate, 10.13 average reward-to-risk ratio, and -15.2% maximum drawdown. The dashboard also shows a 0.91 Sharpe ratio, 0.10 Sortino ratio, 0.73 Calmar ratio, +$924.68 expectancy, a +$6,189.64 average win versus a -$610.94 average loss, and a maximum losing streak of 11 trades. The low win rate and large average-winner/average-loser asymmetry are central to the payoff profile.

Our reading: this is a useful hypothesis for testing a day-of-week and range-break condition, not yet evidence of a deployable edge. The post does not specify commissions, slippage, contract sizing, margin and leverage, roll treatment, exact entry and exit times, or whether the displayed figures are net of all execution costs. Four years of data yielding only 62 trades also leaves substantial uncertainty around the return and drawdown estimates, while the post provides no untouched holdout or live-forward validation. Any replication should test nearby definitions of ``Friday's high was never broken``, use executable NQ prices, and reserve a post-2026 evaluation period.

The post links to `Roboquant <https://roboquant.dev/?via=algojan>`__, an end-to-end AI quant platform, rather than to a separate research article.

Mentioned by Jan - Algo Trader (@algojan) in `this X post <https://x.com/algojan/status/2103040446411030638>`__.

`Read the post <https://x.com/algojan/status/2103040446411030638>`__.

Building a Backtesting Dashboard for Multi-Strategy Portfolios
--------------------------------------------------------------

Part of a series on building a multi-strategy portfolio from scratch, this article covers the development of a backtesting dashboard interface. The author, who had no coding background, demonstrates that building automated strategy infrastructure is achievable with persistence and systematic effort.

The article walks through the practical implementation of a backtesting tab within a trading dashboard, covering how to visualize strategy performance, compare results across different configurations, and create the research tools needed for ongoing strategy development. It serves as a hands-on guide for traders building their own backtesting infrastructure.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/building-a-backtesting-tab>`__.

Intraday Breakout Strategy - RealTest Analysis Script
-----------------------------------------------------

A RealTest script for importing, filtering, and analyzing raw trades generated by the Python intraday breakout backtester. This script handles portfolio construction, position sizing, market context filtering, and performance analysis. It serves as the analysis layer in a modular research pipeline, taking raw trade data from the Python backtester and evaluating it with proper portfolio-level constraints and realistic execution assumptions.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/intraday-breakout-strategy-realtest-analysis-script/>`__.

Intraday Breakout Strategy Backtester
-------------------------------------

A Python-based backtester for volatility-driven intraday breakout strategies. The tool generates raw trades from 1-minute data using ATR-based breakout levels, designed as one block in a complete modular research pipeline. The backtester handles data loading, signal generation, and trade tracking, outputting raw trade records that can then be fed into RealTest or other analysis tools for portfolio construction and performance evaluation.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/intraday-breakout-strategy-backtester/>`__.

Intraday Volatility Breakout Blueprint
--------------------------------------

A comprehensive guide to building and testing simple intraday breakout systems using free Python tools, Alpaca data, and modular research steps. The blueprint covers the complete workflow from data acquisition through signal generation to backtest analysis, structured as a reproducible research pipeline. Each component is designed to be independent and reusable, allowing traders to swap in different data sources, signals, or analysis tools as their research evolves.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/intraday-volatility-breakout-blueprint/>`__.

Research Bits #1: The Most Underrated Metric in (Factor) Research
-----------------------------------------------------------------

A short research piece highlighting a critical but often overlooked insight in quantitative factor research: portfolio turnover deserves equal consideration alongside information coefficient (IC) when evaluating trading factors. The authors argue that "high IC is essential, but not sufficient by itself" — high-turnover and low-turnover factors operate as fundamentally different instruments and should not be directly compared without accounting for implementation costs and statistical significance.

The team's approach treats turnover as a first-class citizen in their research methodology by standardizing factors to target a specific daily turnover threshold (30–40% for high-turnover factors) before examining performance metrics. This prevents selection bias favoring high-turnover strategies and enables meaningful cross-factor comparisons. The practical example uses their highest-variance factor, Altair, which without smoothing exhibits approximately 100% daily turnover — impractical once transaction costs are included. Applying a 20-day moving average reduces turnover to target levels while preserving the underlying signal. The key takeaway is that enforcing turnover constraints upfront rather than through post-hoc performance analysis helps researchers avoid overfitting and produce comparable, deployable strategies.

By Mark Aron Szulyovszky and Daniel Szemerey.

`Read the blog post <https://blog.unravel.finance/p/research-bits-1-the-most-underrated>`__

Introducing True Backtesting
----------------------------

Rob Carver proposes a backtesting protocol meant to remove the in-sample fitting that survives even a careful walk-forward process. A conventional backtest with forward-looking-free data, rolling-window robust fitting and significance tests still leaves two biases. Tacit fitting means only testing ideas you already know work, because they came from books, papers, market folklore or an LLM trained on recent data. Implicit fitting means killing or selecting ideas after seeing their backtest. Carver's answer is "True Backtesting": backtests that are symmetric, so both the long and the reversed version of every rule are considered, and write-only, so a rule, once added, is never removed and only its weight changes. These ideas are implemented in his private "Autofitter" codebase, which he plans to release with a future book on backtesting.

The worked example uses a single S&P 500 future from 1982. The "old school" version picks EWMAC N,4N trend rules, fits forecast weights with a robust 20-year rolling mean-variance optimisation (Sharpe shrinkage 0.5, correlation shrinkage 0.75), adds carry, and then drops carry because the combined result gets worse. Carver points to three mistakes: the N,4N choice is tacit fitting, killing carry is implicit fitting, and dropping carry overrides the positive weight the robust optimiser gave it. The True Backtesting version replaces N,4N with all 28 EWMAC X,Y pairs from doubling spans 2-256, whose bounds come from theory, fake data or a short burn-in period rather than performance. In each annual refit, any variation that lost money before costs over the rolling window has its forecast sign flipped, the long-only optimisation is run, and flipped rules get negative weights. For S&P 500, 8 of the 28 final weights are negative, mostly faster pairs trading mean reversion. Over the whole period the result is less profitable, with a longer learning phase, but it is more consistent after 1995. Carry stays in with a weight of about 6%, and the overall performance hardly changes. Because nothing is ever thrown away, each new rule creates a new "vintage" of the backtest rather than another test, so Carver argues no multiple-testing correction is needed. He also warns that the True Backtest is good for realistic past performance and for choosing future weights, but not for estimating future turnover, skew, optimal leverage or drawdown, which need a separate backtest with the final weights that is inflated by in-sample fitting.

By Rob Carver, This Blog is Systematic.

`Read the blog post <https://qoppac.blogspot.com/2026/11/introducing-true-backtesting.html>`__.

… and the Cross-Section of Expected Returns
-------------------------------------------

Campbell R. Harvey, Yan Liu and Heqing Zhu (Duke University and NBER, Texas A&M University and the University of Oklahoma; Review of Financial Studies 29(1), 2016, pages 5-68; NBER working paper 20592) ask what t-statistic a newly found return factor should need now that hundreds have been tested on the same data. They catalogue 316 factors from 313 papers (250 published articles and 63 working papers), mostly from top finance, economics and accounting journals from 1967 to 2012. They then apply three multiple-testing corrections, year by year. Bonferroni and Holm control the family-wise error rate, the chance of even one false discovery. Benjamini-Hochberg-Yekutieli (BHY) controls the false discovery rate, the expected share of false discoveries. The authors also estimate how many factors were tried but never published, and build a model that allows the test statistics to be correlated.

Our summary: the paper is the standard reference for raising the significance hurdle when many strategies have been tried. Its conclusion is that a new factor today needs a t-statistic above 3.0 (single-test p-value 0.27%), not 2.0. The authors argue that even 3.0 is lenient, because failed tests rarely get published, so the true number of trials is unknown and larger. In their simulation 71% of tried factors are missing from the literature, and their correlation model puts the total number of tries at about 1,300 to 5,400. Each factor is treated as a long-short strategy scaled to 15% volatility. Under that model the average true factor earns about 6.6% a year, a Sharpe ratio of 0.44, and about 70% of the factors judged true have a Sharpe ratio below 0.5. Of 296 published significant factors, they classify between 80 and 158 as false discoveries, depending on the method. The paper suggests a somewhat lower bar for factors that follow from economic theory, but not 2.0. For a systematic trader the same logic applies to any backtest search. Count every variant tried, including parameter sweeps and discarded ideas. Ask for t-statistics around 3 or more for a rule found by search. Treat a backtest Sharpe ratio with that discount in mind. The method needs only the t-statistics, so it can be applied to a strategy research log. Limits: published t-statistics are taken as given, the tests are unconditional, and the correlation between factors is only roughly identified and has to be calibrated.

Data and code: a hand-collected list of factors with t-statistics, classified as 113 common factors and 202 firm characteristics, split into financial, macro, microstructure, behavioural, accounting and other. The list, with full citations, was published as a spreadsheet on Harvey's Duke page (faculty.fuqua.duke.edu/~charvey/Factor-List.xlsx) and in the paper's Table 6. Benchmarks are projected to 2032 by assuming the 2003-2012 discovery rate continues. The correlation model is fitted by simulated method of moments to the number of discoveries and the 20th, 50th and 90th percentiles of the t-statistics. The authors also use S&P Capital IQ factor returns from 1985-2014 to gauge correlation between factors. An online appendix covers the sampling procedure and the false-discovery-proportion method. No code is released.

Key metrics: factor discoveries rose from about one a year in 1980-1991 to about five in 1991-2003 and about 18 in 2004-2012. 164 factors appeared in those last nine years, against 84 before. Treating the 316 factors as the only tests run, the Bonferroni threshold rises from 1.96 to 3.78 by 2012 and to 4.00 by 2032. Holm at 316 factors is 3.64, or 3.29 if only the 113 common factors are counted. BHY at 1% settles at 3.39 after 2010. BHY at 5% is 2.78 in 2012 and 2.81 in 2032. With 71% of tests missing, the thresholds are 4.01 (Bonferroni), 3.96 (Holm), 3.68 (BHY at 1%) and 3.18 (BHY at 5%). With the lenient BHY constant c(M) = 1 they are 3.05 at 5% and 3.17 at 1%. In a subsample of 124 Fama-MacBeth factors from 2000 or later, the 2012 thresholds are 3.54 (Bonferroni), 3.20 (Holm), 3.23 (BHY at 1%) and 2.67 (BHY at 5%). Controlling the false discovery proportion with γ = 0.10 and α = 0.05 gives 2.70. In the correlation model at ρ = 0.2, which fits best and is close to the 0.15 average correlation in Capital IQ, M is estimated at 1,378 trials with 44.4% nulls. That model needs t-statistics of 3.91 for a 5% family-wise error rate and 2.95 for a 1% false discovery rate. Overall about 3.9 and 3.0 are needed. Of 296 published significant factors, 158 would be false discoveries under Bonferroni, 142 under Holm, 132 under BHY at 1% and 80 under BHY at 5%. Of the famous factors, HML, momentum, durable consumption, short-run volatility and market beta pass every adjustment. Earnings-price, liquidity and consumption volatility pass some, while SMB, default risk, idiosyncratic volatility and long-run volatility pass none.

By Campbell R. Harvey (Duke University and NBER), Yan Liu (Texas A&M University) and Heqing Zhu (University of Oklahoma).

`Read the paper <https://doi.org/10.1093/rfs/hhv059>`__

The Statistics of Sharpe Ratios
-------------------------------

The standard reference on how accurately a :term:`Sharpe` ratio can be measured. Expected return and volatility are both estimated from data, so the Sharpe ratio carries estimation error too. Lo derives its standard error, first for independent and identically distributed (IID) returns and then for more general return series, and gives the correct way to convert a monthly Sharpe ratio to an annual one.

Our summary: there are two practical lessons. First, a Sharpe ratio should be reported with a standard error, which for IID returns is approximately √((1 + ½SR²) ÷ T), where SR is the ratio per period and T is the number of periods. Second, multiplying a monthly Sharpe ratio by √12 is correct only under special conditions. If returns are positively autocorrelated, as with smoothed or illiquid holdings, the usual method overstates the annual figure. If they are negatively autocorrelated, it understates it.

As our own illustration, not a figure from the paper: an annual Sharpe ratio of 1.91 measured over 90 months has a standard error of about 0.39 under the IID formula, so a 95% confidence interval is roughly 1.1 to 2.7.

Data and code: monthly returns of 10 mutual funds and 12 hedge funds. The hedge funds come from the Altvest database, and each has at least five years of history. No code is provided, but the formulas are given in full.

Key metrics:

- Correcting for autocorrelation cuts the annual Sharpe ratio of a mortgage-backed securities hedge fund from 4.03 to 2.44, an overstatement of 65%.
- A convertible and option arbitrage fund falls from 4.35 to 2.99, an overstatement of 45%.
- The mutual funds show little autocorrelation, so their figures barely change.
- With 60 observations, the standard error is 0.188 for a per-period Sharpe ratio of 1.5 and 0.303 for a ratio of 3.0.

By Andrew W. Lo. Published in the *Financial Analysts Journal* 58(4), 2002.

`Read the paper <https://doi.org/10.2469/faj.v58.n4.2453>`__

Data Pre-Processing
-------------------

This article is a checklist of problems to look for in market data before starting research. It covers two goals: making sure the data does not mislead you, and making it small enough to work with quickly. It is useful for beginners, and also for experienced researchers who move into crypto or high-frequency data.

Our summary: many false signals come from how data is recorded, not from wrong values. :term:`Candles <Candle>` built from trades jump between the bid and ask, which can look like :term:`mean reversion <Mean reversion>` in illiquid assets. Mixing prices from several venues has a similar effect. Private trades printed in the public feed, fake volume and quotes that vanish when hit can all make a simulated fill look easier than it would be. Company accounts and other datasets may be corrected later, which creates :term:`look-ahead bias <Look-ahead bias>` unless you keep the original version. The author also warns against ignoring the cost, or the impossibility, of borrowing an asset to sell short.

On efficiency, the author advises using the least detailed data that can answer the question. Regular time bars are enough for most work, with bars based on traded value as the main alternative. They see little benefit in more complex sampling methods. They recommend :term:`Parquet` as a good general file format, and removing repeated quotes that carry no new price.

The advice comes from experience. There are no tests, benchmarks or measured examples of how much each problem distorts results. Handling of outliers is left to two other articles by the author. Our reading: the points about fake volume and vanishing quotes matter most when testing strategies on smaller crypto exchanges.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, January 10, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/data-pre-processing-guide>`__.

Why is my backtest wrong?!
--------------------------

This article collects around twenty reasons why a :term:`Backtest` can look better than live trading. It is written for traders who already run their own simulations and want a list of things to check. Most examples come from crypto, with some notes on equities.

Our summary: the starting point is suspicion. A profit curve that looks too smooth usually means an error, and data from the future is the most common cause. The problems fall into three broad groups. The first is research error, such as :term:`Look-ahead bias`, :term:`Overfitting` and :term:`Survivorship bias`. The second is cost and fill error, such as wrong fees, average spreads used in volatile moments, optimistic limit order fills, and ignored borrowing or :term:`funding <Funding rate>` costs. The third is venue error, where the price existed but could not be traded, for example because withdrawals were closed, an interface was broken or the volume was fake.

The author also ranks the risks by strategy type, which is useful. Survivorship bias matters greatly for long-only momentum over decades, but much less for a balanced long-short book over two years. Latency matters mainly for high-frequency trading. For strategies that depend on passive fills, they argue that a small live test is often the only reliable check.

The article gives no performance figures or measurements of how large each error is. The evidence is the author's experience and a few illustrative charts. Remarks about named exchanges reflect the author's view in March 2025 and may be out of date.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, March 22, 2025. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/why-is-my-backtest-wrong>`__.

Model Market Impact with Measured Data (Aperiodic)
--------------------------------------------------

This NautilusTrader tutorial uses three months of hourly Aperiodic data to model :term:`price impact <Price impact>` in a :term:`backtest <Backtest>` of Binance's tokenized Tesla :term:`perpetual <Perpetual future>`. The custom fill model starts at the recorded best bid or ask. It multiplies a measured price-impact slope by order quantity and uses observed slippage as a floor. It uses only completed hours and compares the same orders against NautilusTrader's default top-of-book fills.

At order sizes of 10,000, 100,000 and 1,000,000 USDT, the custom model produces average impact of 1.04, 3.44 and 31.79 basis points beyond the best quote. Default fills stay between 0.24 and 0.28 basis points. The largest order exceeds median hourly traded volume, so that result illustrates extrapolation risk. The replay assumes immediate fills, leaves historical quotes unchanged and omits perpetual funding.

By NautilusTrader (Nautech Systems).

`Read the tutorial <https://nautilustrader.io/docs/nightly/tutorials/backtest_measured_impact_aperiodic/>`__.

Five Statistical Tests to Run Before Trusting a Backtest Sharpe Ratio
---------------------------------------------------------------------

An X post by 0xQuant (@0xQuantropic) from 28 December 2026 arguing that a high :term:`Sharpe` ratio in a :term:`backtest` means little on its own. If you try 100 strategy variants on historical Hyperliquid, Binance or Polymarket data, the post says, pure noise can produce a Sharpe above 3. It lists five checks to run before deploying a bot. The post has no title; the heading here is ours.

1. **Probabilistic Sharpe ratio (PSR).** The :term:`probability that the true Sharpe exceeds a benchmark <Probabilistic Sharpe ratio>`, given the sample size, skewness and kurtosis of the returns.
2. **Deflated Sharpe ratio (DSR).** :term:`PSR with a higher hurdle <Deflated Sharpe ratio>` that rises with the number of variants tried. The post says a Sharpe of 2.8 picked from 200 variants is often indistinguishable from noise.
3. **Probability of backtest overfitting (PBO).** Split the history into blocks with :term:`combinatorially symmetric cross-validation` and count how often the in-sample winner ranks below the median out of sample. The post treats a :term:`PBO <Probability of backtest overfitting>` above 30-50% as a sign of curve fitting.
4. **Minimum track record length (MinTRL).** The number of observations needed to conclude, at 95% confidence, that the Sharpe is above zero. The post contrasts this with adding capital after a three-week hot streak.
5. **Stationary bootstrap and White's Reality Check.** Resample the history in blocks of random length, so that volatility clustering is not destroyed as it is by plain shuffling, then test whether the best model is better than luck given everything that was searched.

Our summary: this is a useful checklist, but it contains no code, data or worked example. The five tests answer two different questions. PSR and MinTRL ask whether one track record is long enough. DSR, PBO and the Reality Check ask whether the winner was simply the luckiest of many attempts. A strategy found by a parameter sweep needs the second group, because passing PSR alone says nothing about :term:`overfitting`.

**Checking the numbers**

We calculated how often skill-free strategies look good, assuming independent variants and normally distributed returns:

- **100 variants**: the chance that the best one shows an annualised Sharpe of 3 or more is about 82% with six months of data, 13% with one year and 0.1% with two years. The post's claim therefore holds for short histories, not in general.
- **200 variants**: the best one reaches 2.8 about 40% of the time with one year of data, but less than 1% of the time with two years.
- **Track record length**: with daily returns, confirming a positive Sharpe at 95% confidence takes about 2.7 years if the measured Sharpe is 1, and about 3 months if it is 3.5. Changing to skewed, fat-tailed returns (skewness -1, kurtosis 10) adds only about 6% and 22%. The need for years of data comes mostly from a modest Sharpe, not from fat tails.

**Comments**

- Eddie Hopkins (@EdFH1992) prefers block bootstrapping with varied block lengths, and calls the deflated Sharpe more academic.
- quant_rick (@quant_rick\_) considers any Sharpe substantially above 1 to be a temporary fit to the market regime.
- 0xQuant agrees in a reply that a sustained live Sharpe of 3 is rare.

Our caveats:

- The Reality Check compares the best model with a benchmark, such as holding cash, while accounting for all the models tried. It does not show that the best model beats every alternative, as the post words it.
- DSR and the Reality Check are only as honest as the list of trials. Discarded variants must be counted, and similar variants should be reduced to an :term:`effective number of independent trials`.
- A PBO of 50% is roughly what choosing at random would give. The 30% threshold is the post's own rule of thumb. PBO is also relative: a low value does not mean the strategy makes money.
- None of these tests detects look-ahead bias, missing trading costs or unrealistic fills. They complement :term:`walk-forward analysis` rather than replace it.
- The post gives no source for its statement that quant desks run these five tests.

Original papers: `The Deflated Sharpe Ratio <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551>`__ and `The Probability of Backtest Overfitting <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253>`__, both also covered on this page, `The Stationary Bootstrap <https://doi.org/10.1080/01621459.1994.10476870>`__ by Politis and Romano, and `A Reality Check for Data Snooping <https://doi.org/10.1111/1468-0262.00152>`__ by White.

By 0xQuant (`@0xQuantropic <https://x.com/0xQuantropic>`__).

`Read the post <https://x.com/0xQuantropic/status/2137571642788450789>`__.

Reversals and Breakout Continuation After Liquidity Sweeps: An Event Study Design for NQ Opening Paths and iFVG
---------------------------------------------------------------------------------------------------------------

This working paper proposes an event study for the first hour of E-mini Nasdaq-100 futures trading after the US cash open. It fixes reference levels before 09:30 New York time and classifies a breach at the close of the second minute after the breach bar. The study compares the subsequent five-minute signed mid-price movement after a sustained break or a reclaim, with unresolved cases recorded separately.

A second test compares daily net P&L on the same dates for reclaim rules with and without inverse fair value gap (iFVG) confirmation. The rules specify a one-contract position, fixed 1R target, at most two entries per day, and a baseline 250-millisecond delay. A worked example with $100 gross risk and $14 in round-trip friction gives a 57% break-even win rate if every gross outcome is exactly plus or minus $100.

The proposed replay requires timestamped trades and best bid and ask quotes, with chronological holdouts and a separate 252-day forward test. The repository supplies the protocol and two synthetic price-path illustrations. The historical replay and forward test are planned.

By 贤二 (Xian’er, @dominolu), December 2026. The heading is an English translation.

`Read the paper <https://github.com/dominolu/quant-research/blob/main/strategies/STR-005/report.md>`__

Mathematical Foundations of Quantitative Trading: From Per-Trade Expectancy to Detecting Strategy Edge
------------------------------------------------------------------------------------------------------

This working paper separates net per-trade expectancy, the chance of finishing a sample in profit, and the statistical power to detect an edge. It starts with a fixed-payoff model and follows how costs, multiple testing, correlated trades and selective fills change the interpretation of a :term:`backtest <Backtest>`.

With symmetric payoffs, zero costs, a true 53% win rate and 2,500 independent trades, the expected number of wins is 1,325. The exact one-sided test against a 50% win rate at a three-sigma threshold needs at least 1,326 wins and has 49.22% power. With 4,200 trades the exact power is 81.09%. In the same model the probability of finishing 2,500 trades strictly in loss is 0.125%.

These results are analytical calculations. The appendix gives the exact binomial rejection rule and probability recurrence, as well as sample-size approximations for different cost and power assumptions. Reproduction requires the stated payoff and independence assumptions and a binomial calculation.

By 贤二 (Xian’er, @dominolu), December 2026. The heading is an English translation.

`Read the paper <https://github.com/dominolu/quant-research/blob/main/math/MATH-001/report.md>`__

.. _same-bar-execution-error-paper:

Look-Ahead Bias Has No Deflator: Quantifying the Same-Bar Execution Error in Systematic Backtests
-------------------------------------------------------------------------------------------------

This working paper by Ronald Chan and Eric Lopes measures what happens when a :term:`backtest` credits a position with a return that began before the decision that created it. An example is a signal calculated from today's close that also earns today's open-to-close move. This is a form of :term:`look-ahead bias`. The authors argue that it has no "deflator": corrections such as the :term:`Deflated Sharpe ratio` and the :term:`probability of backtest overfitting` address selection among many trials, and cannot repair a wrong timestamp. The fix is to shift the fills and run the backtest again.

The test strategy is deliberately simple. It holds BTC or ETH when 20-day :term:`momentum` is more than 0.5 standard deviations above its 90-day average, and otherwise holds cash. The paper compares seven profit-and-loss ledgers. Five use the same positions and differ only in when a trade is filled and which return it earns. The other two calculate the signal with statistics from the whole sample, which is a different leak.

The paper proposes four checks:

1. **Shift test.** Delay every fill by one bar and run the backtest again. Audit the timing if the result changes by more than 100 :term:`basis points <basis point>` per position change.
2. **Correlation test.** Compare how strongly today's and yesterday's positions correlate with today's open-to-close return. Audit the timing if the first correlation is clearly more than twice the second. This needs only a position log and public prices, so an allocator can run it without the backtest engine.
3. **Timeline audit.** For every position change, record when the data became available and when the order was filled.
4. **Normalisation audit.** Show that every average, scaling factor and universe selection could have been calculated at the time.

Our summary: the practical lesson is that a one-bar timing mistake can look like an excellent strategy, and that the usual :term:`overfitting` checks do not catch it. In the authors' :term:`walk-forward <walk-forward analysis>` test with :term:`purging <purged cross-validation>`, parameter selection looked normal while the faulty ledger stayed inflated. When you review a backtest, write down three times for every trade: when the decision was made, when the order was filled, and when the position started to earn returns. The decision must come first.

**Key metrics**

Daily data from 17 August 2017 to 4 October 2026, with a cost of 10 basis points per unit of :term:`turnover`. "Correct" fills at the next open; "same-bar" fills at the open of the bar that produced the signal.

- **BTC, correct**: 14.41x final wealth, 33.9% a year, :term:`Sharpe` 1.01, :term:`maximum drawdown` 44.7%
- **BTC, same-bar**: 6,094.94x final wealth, 159.7% a year, Sharpe 2.81, maximum drawdown 18.9%. Final wealth is inflated 423 times
- **BTC, buy and hold**: 20.19x final wealth, Sharpe 0.83, maximum drawdown 83.2%
- **ETH**: 16.79x correct against 78,853x same-bar, an inflation of about 4,696 times
- **Error per position change**: about 261 basis points for BTC. On days when the strategy enters, BTC rises 339 basis points from open to close on average, against 12 on all days
- **BTC walk-forward test**: Sharpe 0.81 correct against 3.66 same-bar over the five test periods combined
- **S&P 500, closing prices only**: 1.18x with the signal-close fill against 4.09x same-bar, with buy and hold at 3.18x

Our caveats:

- The 423 times figure is specific to this strategy and nine years of compounding. Across the six BTC parameter settings in the published results, the inflation ranges from 31 to 19,353 times. The error per position change is easier to compare between strategies.
- The error does not always flatter. For a BTC :term:`mean reversion` signal, which buys after falls, same-bar accounting turns a loss into a near-total loss. An unexpectedly bad backtest can therefore have the same bug.
- The 100 basis point threshold is fitted to daily crypto data. The paper's own S&P 500 error is 55 basis points per position change, so the shift test would miss it. The authors say the thresholds need broader calibration.
- The correlation test depends on how the position log is dated. If a log stamps each position with the day of the decision rather than the day it was held, a correctly timed strategy could be flagged as well. This is our reading, not a point made in the paper.
- Whole-sample statistics can help or hurt: one such leak cut final BTC wealth by 53% but raised ETH wealth by 77%. A lower score after a leak is therefore no proof that the backtest is clean.
- The correctly timed BTC strategy ends with less wealth than buy and hold. It is a test case, not a trading recommendation.

Data and code: the code is public under the MIT licence and uses free Binance daily prices. See :ref:`the repository entry <same-bar-execution-error-repository>`. We recalculated the correct and same-bar results for BTC and ETH with our own script, and they matched the published figures. This entry covers the version dated 29 December 2026.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7654039>`__
