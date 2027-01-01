.. meta::
   :description: Research papers and posts on portfolio optimization, hierarchical risk parity, correlation estimation, and allocation frameworks.

Portfolio Construction
~~~~~~~~~~~~~~~~~~~~~~

Portfolio construction is the discipline of combining individual trading signals and assets into a coherent portfolio that optimizes risk-adjusted returns while respecting practical constraints. The field has evolved from Markowitz's foundational mean-variance framework — still the theoretical baseline — through hierarchical risk parity, factor-based allocation, and deep reinforcement learning approaches. A persistent challenge in portfolio construction is that estimated expected returns and covariances are noisy, causing naive optimization to amplify estimation errors and produce unstable, concentrated portfolios.

This collection covers the full portfolio construction toolkit: Markowitz-based optimization with regularization and constraints, hierarchical risk parity (HRP) that avoids matrix inversion, clustering-based approaches for cardinality-constrained portfolios, dynamic Black-Litterman models, and the practical challenges of volatility targeting in multi-asset portfolios. Key themes include the trade-off between model complexity and estimation robustness, the role of correlation in position sizing, and how portfolio construction decisions can matter as much as the underlying signal quality.

Related topics include :doc:`Risk Management <./risk-management>` for position sizing and drawdown control, :doc:`Volatility Modeling <./volatility>` for the covariance inputs to portfolio optimization, and :doc:`Equity Factors <./equity-factors>` for factor-based allocation frameworks.

Building Diversified Portfolios that Outperform Out-of-Sample
--------------------------------------------------------------

The paper introducing Hierarchical Risk Parity (HRP), a portfolio allocation algorithm that uses hierarchical clustering of the asset correlation matrix to create more stable and diversified portfolios than classical mean-variance optimization. HRP avoids the matrix inversion that amplifies estimation errors in standard approaches, producing portfolios that consistently outperform out-of-sample.

By Marcos López de Prado.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2708678>`__

Clustering in Cardinality-Constrained Portfolio Optimization
------------------------------------------------------------

This paper combines cardinality constraints with the classical Markowitz mean-variance model, using spectral clustering to group stocks by their return characteristics. The clustering step reduces dimensionality and achieves an optimal balance of risk and return while keeping the portfolio manageable in terms of number of holdings.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4914246>`__.

Efficient Portfolio Estimation in Large Risky Asset Universes
--------------------------------------------------------------

This paper develops a constrained sparse regression approach for large-dimensional portfolio optimization that produces stable, interpretable portfolio weights without requiring full covariance matrix estimation. The method handles universes of hundreds or thousands of assets while maintaining the convexity properties needed for tractable optimization.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6059635>`__

Asset Allocation: From Markowitz to Deep Reinforcement Learning
---------------------------------------------------------------

This paper benchmarks nine portfolio allocation strategies ranging from classical Markowitz mean-variance optimization to deep reinforcement learning approaches, providing a comprehensive comparison of their risk-adjusted performance across different market environments. The study clarifies when traditional optimization approaches outperform ML alternatives and vice versa.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4148379>`__

Optimizing Portfolio Performance through Clustering and Sharpe Ratio-Based Optimization
----------------------------------------------------------------------------------------

This paper introduces a two-stage portfolio construction framework that combines K-Means clustering with Sharpe ratio-based weight optimisation. In the first stage, a universe of financial assets is segmented into clusters based on historical log-returns, grouping together assets with similar return characteristics. In the second stage, each cluster is treated as a sub-portfolio and Sharpe ratio maximisation is applied within each cluster to derive optimal weights — directly incorporating the return/volatility trade-off rather than relying on mean-variance optimisation's sensitivity to expected return estimates.

The framework is evaluated through a backtesting study across multiple asset classes, comparing the cumulative returns of optimised per-cluster portfolios against a traditional equal-weighted benchmark. The approach allows targeted portfolio construction within homogeneous asset groups while maintaining diversification across clusters.

Key metrics: Optimised portfolios outperform the equal-weighted benchmark in cumulative return terms across the backtest period. Specific Sharpe ratio, max drawdown, and annualised return figures are not reported in the abstract; the primary comparison is cumulative return trajectories per cluster versus the equal-weighted baseline.

Mentioned by `QFinancePapers <https://x.com/QFinancePapers>`__ in `this discussion <https://x.com/QFinancePapers/status/1882220409203962241>`__.

By Keon Vin Park, January 2025.

`Read the paper <https://arxiv.org/abs/2501.12074>`__

Dynamic Black-Litterman
------------------------

This paper generalises the classical Black-Litterman portfolio allocation model from a single-period to a continuous-time dynamic setting, allowing investors to trade continuously while incorporating expert views whose horizons may differ from the investment horizon. Using Bayesian graphical models, the authors derive the conditional distribution of asset returns under geometric Brownian motion, showing that conditioning on forward-looking views transforms the log-returns process from Brownian motion with drift into a mean-reverting process expressible as a multi-dimensional Brownian bridge. The conditional price process becomes an affine factor model where the conditional log-returns serve as factors, and explicit formulas are provided for the optimal dynamic investment policy via Hamilton-Jacobi-Bellman equations solved in closed form through a system of Riccati ODEs.

In Monte Carlo simulations on five S&P/ASX 50 assets with CAPM-derived expected returns and three forward-looking views over a one-year horizon, the Dynamic Black-Litterman (DBL) investor consistently dominates the Rebalanced Classical Black-Litterman (RCBL) investor across all rebalancing frequencies (continuous, daily, weekly, monthly). The efficient frontier generated by DBL lies strictly above RCBL, with the performance gap widening when expert views are more precise (lower view noise). DBL also achieves substantially lower portfolio turnover across all risk aversion levels, because its hedging demand offsets sensitivity to changes in the views covariate. Crucially, DBL performance is insensitive to rebalancing frequency, while RCBL deteriorates rapidly as the rebalancing interval increases. The paper further shows that anticipating view revisions (quarterly or mid-horizon updates) materially improves certainty equivalent returns.

By Anas Abdelhakmi and Andrew Lim. National University of Singapore.

`Read the paper <https://arxiv.org/abs/2404.18822>`__

Dynamic Mean-Variance Portfolio Allocation under Regime-Switching Jump-Diffusions with Absorbing Barriers
---------------------------------------------------------------------------------------------------------

This paper solves the dynamic mean-variance portfolio allocation problem under a regime-switching jump-diffusion model with absorbing barriers representing ruin. The optimal allocation policy depends on the current regime and adapts to regime transitions, providing a rigorous framework for regime-aware portfolio construction under realistic market dynamics.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6534579>`__

Why Mean-Variance Optimization Breaks Down
------------------------------------------

Mean-Variance Optimization (MVO) is a central framework for portfolio construction, yet practitioners quickly encounter a paradox: the mathematically "optimal" portfolio built from estimated inputs is often unstable, highly leveraged, and disappoints out-of-sample. This is not a minor implementation detail—it is a structural consequence of combining a high-dimensional optimizer with noisy estimates of expected returns and covariances.

This article develops MVO from first principles and explains, in a mathematically explicit way, why raw MVO tends to maximize estimation error. It surveys the spectrum of practical fixes organized around two levers: improving or regularizing the inputs, and constraining or regularizing the optimizer. The unifying theme is that almost every successful fix works by injecting bias in exchange for a large reduction in variance of the resulting portfolio weights.

By VertoxQuant.

`Read the post <https://www.vertoxquant.com/p/why-mean-variance-optimization-breaks>`__

Fixing Position Sizing by Accounting for Inter-Asset Correlations
-----------------------------------------------------------------

A practical account of discovering and fixing a crude volatility targeting formula that was causing the portfolio to miss its risk targets. The author found that a simplistic position sizing approach was capping the portfolio too aggressively, resulting in realized volatility at roughly half of the intended target.

The article walks through the correlation fix that resolved the discrepancy, explaining how accounting for inter-asset correlations in the volatility targeting formula allowed the portfolio to properly hit its intended risk profile.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/i-wasted-months-sizing-positions>`__.

How Binary Signals Create Inefficient Capital Allocation in Multi-Asset Frameworks
-----------------------------------------------------------------------------------

An exploration of a bug encountered while building scalable trading infrastructure designed to handle multiple asset classes, exchanges, and strategy types from a centralized codebase. When testing a binary signal implementation, the system was producing a very low gross exposure profile with a mean of just 10.9% and a median of 5%.

The article explains how binary signals (on/off) can create inefficient capital allocation when combined with position sizing rules in a multi-asset framework. The author demonstrates how to rethink signal handling to improve exposure efficiency.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/binary-signal-efficiency-when-scalable>`__.

Strategic Drag: Accepting Lower Returns for Better Risk-Adjusted Performance
----------------------------------------------------------------------------

Research Article #69 from Trading Research Hub. Explores the concept of "strategic drag" in systematic trading, which refers to the intentional acceptance of reduced raw returns in exchange for improved risk-adjusted performance. The article examines how deliberate constraints on a trading strategy can paradoxically improve its overall utility.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-art-of-strategic-drag-research>`__.

Building Uncorrelated Strategy Portfolios and Detecting Edge Decay
------------------------------------------------------------------

An article exploring the author's evolving approach to seeking trading edge and the uncomfortable reality that many carefully constructed strategies will fail in live trading. The article contrasts the comfort of established time-tested strategies like trend-following and mean reversion with the challenges of developing new data-driven approaches. It discusses building robust, uncorrelated trading systems and the importance of rapid edge decay detection.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/in-search-of-alpha-navigating-the>`__.

Using Rolling Correlation to Hit Volatility Targets in Crypto Trend Following
------------------------------------------------------------------------------

A practical discussion on incorporating correlation estimates into position sizing for a long/short crypto trend following portfolio. The author was targeting 40% annualised volatility but consistently hitting only 20%, because the sizing formula assumed perfect correlation among positions.

The fix involved adding a rolling correlation estimate to the sizing formula. The author found R² values of 0.25–0.4 for correlation predictability in crypto — consistent with assumptions in Rob Carver's work — and confirmed that using the rolling correlation estimate allowed the portfolio to consistently hit its volatility target.

By pedma7.

`Read the post <https://x.com/pedma7/status/2020946617344389474>`__.

Portfolio Backtest and Trading Techniques
------------------------------------------

This post explores why combining multiple independent trading strategies into a capital-aware portfolio is more effective than searching for a single "holy grail" strategy. The author argues that over-optimizing, constant tweaking, and adding complex rules create great backtests that fail in live markets.

The real key is building a team of robust strategies that work well together across different market conditions. By mixing strategies across different assets, timeframes, frequencies, and styles, and ensuring they have low correlation, traders can create a portfolio that compounds returns while dramatically reducing drawdowns, referencing Parrondo's Paradox where combining "losing" strategies can create a winning approach.

By Build Alpha.

`Read the blog post <https://www.buildalpha.com/portfolio-backtest-trading/>`__.

Understanding Covariance Matrices for Systematic Portfolio Allocation
----------------------------------------------------------------------

An educational article explaining the covariance matrix and its role in systematic portfolio allocation. The article breaks down this key quantitative concept in accessible terms, explaining why understanding asset correlations is essential for managing portfolio risk.

The article demonstrates how high correlations between portfolio holdings increase the risk that the entire portfolio moves adversely during market stress. It covers how to construct and interpret a covariance matrix, and how this information can be used to build more diversified portfolios.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/what-is-a-covariance-matrix-for-optimal>`__.

Building a Multi-Asset Trading Model from Scratch
-------------------------------------------------

Part of a series on building a multi-strategy portfolio from scratch, this article covers the practical challenges of managing a multi-asset trading model. The author documents the process of developing and deploying an automated strategy portfolio.

The article addresses real-world implementation challenges including data management, signal aggregation across assets, and the operational complexity that grows as more instruments are added to a systematic trading portfolio.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/handling-a-multi-asset-model>`__.

Volatility Drag, the Kelly Criterion, and Portfolio Position Sizing
--------------------------------------------------------------------

A post examining the relationship between volatility drag, the Kelly criterion, and optimal portfolio construction. The key insight is that the highest expected compound growth rate is achieved when portfolio volatility equals the Sharpe ratio — which corresponds to Kelly criterion sizing.

The post also addresses how variance drag diminishes for individual positions within a diversified portfolio. Because the risk penalty to idiosyncratic risk scales with the square of the portfolio weight, a 10% allocation reduces the importance of a component's idiosyncratic variance by a factor of 100.

By Ptuomov.

`Read the post <https://x.com/ptuomov/status/2031639817574834344>`__

Robust Optimization of Strategic and Tactical Asset Allocation for Multi-Asset Portfolios
------------------------------------------------------------------------------------------

Artur Sepp, Ivan Ossa, and Mika Kastenholz present the ROSAA framework — a unified pipeline for strategic and tactical asset allocation of multi-asset portfolios. The paper addresses the practical challenges institutional investors face when constructing portfolios across heterogeneous asset classes with varying liquidity, rebalancing frequencies, and incomplete return histories. The framework integrates factor model covariance estimation, risk-budgeted strategic asset allocation (SAA), alpha signal computation, and tactical asset allocation (TAA) with tracking error constraints into a single coherent pipeline.

Our summary: The key methodological contribution is the Hierarchical Clustering Group LASSO (HCGL) factor covariance estimator, which builds sparse, structured covariance matrices for heterogeneous multi-asset universes by clustering assets and applying group LASSO regularization to factor loadings. For SAA, the framework uses constrained risk budgeting with group allocation limits, avoiding the instability of traditional mean-variance optimization. For TAA, an alpha-over-tracking-error optimization tilts the portfolio toward tactical signals while maintaining a risk budget relative to the strategic benchmark. The framework handles real-world complications including NaN-aware rolling backtesting for assets with missing data, drift-aware turnover accounting that measures trades against drifted holdings rather than stale baselines, and mixed-frequency rebalancing for illiquid positions.

Code: The ``optimalportfolios`` Python package on GitHub (`ArturSepp/OptimalPortfolios <https://github.com/ArturSepp/OptimalPortfolios>`__) is the reference implementation. It includes solvers for minimum variance, constrained risk budgeting, maximum diversification, maximum Sharpe, alpha-over-tracking-error, and CARA utility under Gaussian mixture, with end-to-end backtesting examples.

Published in the Journal of Portfolio Management, 2026, Volume 52, Issue 4, Pages 86-120.

Mentioned by `Artur Sepp on LinkedIn <https://www.linkedin.com/posts/artursepp_quantitativefinance-assetallocation-factorinvesting-ugcPost-7462115172703420416-eS1t>`__.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5250221>`__

From Classical Optimization to Bayesian Integration: A Comprehensive Analysis of Systematic Portfolio Management
-----------------------------------------------------------------------------------------------------------------

This paper compares five portfolio construction approaches — mean-variance optimization, constrained optimization, Fama-French five-factor regression modeling, Monte Carlo simulation, and the Black-Litterman model — using ten U.S. stocks (TSLA, WMT, BAC, GS, LLY, MRK, GOOG, META, AAPL, XOM) over September 2023 to December 2025. The study examines how constraints, risk factors, simulated approximations, and market views affect portfolio allocation, performance, and stability.

The paper provides a structured walkthrough of each method's mechanics and trade-offs. Unconstrained mean-variance optimization produces concentrated "corner portfolios" dominated by AAPL (29%), XOM (28%), and GOOG (22%). Adding a 15% maximum weight constraint redistributes allocations across more assets and, surprisingly, improves out-of-sample performance. Fama-French five-factor regressions (both OLS and robust) characterize the constrained portfolio as defensive large-cap value with a profitability tilt (R² = 0.715). The Monte Carlo section demonstrates that simulation can approximate optimization results but struggles with box constraints due to the curse of dimensionality. The Black-Litterman model, incorporating investor views and market equilibrium, produces the most diversified and stable allocations by anchoring weights to market capitalization and adjusting only where views are strong.

The study uses daily adjusted closing prices from Yahoo Finance. Estimation period is September 2023 to September 2025, with out-of-sample testing from October to December 2025. The optimization is implemented using the ``cvxpy`` library. No code repository is provided.

Key out-of-sample metrics (October–December 2025): the constrained GMV portfolio achieved a 16.77% cumulative return, Sharpe ratio of 5.36, and maximum drawdown of -3.18%, outperforming the unconstrained GMV portfolio (15.85% return, 5.05 Sharpe, -2.76% max drawdown). The constrained portfolio's market beta was 0.81, with statistically significant loadings on value (HML = 0.20) and profitability (RMW = 0.12) factors, and no significant alpha. The estimated market risk aversion coefficient for the Black-Litterman model was δ = 6.79. Note that the reported Sharpe ratios are inflated by the extremely short 3-month out-of-sample window coinciding with a strong bull market; realistic long-term Sharpe ratios for passive large-cap portfolios are typically 0.5–1.0. The paper reads as a graduate-level pedagogical overview of standard portfolio theory rather than novel research, which is consistent with the authors' framing as a beginner review.

Mentioned by `Piotr Pomorski in this discussion <https://x.com/PtrPomorski/status/2061858884575199620>`__.

`Read the paper <https://arxiv.org/abs/2605.29413>`__

Building Meta-Strategies with Quantpedia API
---------------------------------------------

Meta-strategies apply portfolio construction rules to universes of trading strategies rather than individual securities. Instead of allocating capital across stocks or ETFs, a meta-strategy allocates across strategy return streams, treating each strategy's equity curve as a portfolio component. This post demonstrates the approach using the Quantpedia API to filter, retrieve, and allocate across a universe of 118 strategies (filtered for simple implementation, ETF-based instruments, and available QuantConnect source code).

The case study applies cross-sectional momentum to strategies: each month, all strategies are ranked by trailing 6-month cumulative returns, the top 10% are selected with equal weights, and the portfolio rebalances. The momentum meta-strategy is compared against equal-weight allocation and naive risk parity across the same universe. The post notes the core trade-off: broad equal-weight portfolios offer diversification but no responsiveness to performance shifts, while momentum overlays provide dynamism but concentrate exposure and increase drawdown risk during regime changes.

The underlying research question — whether published anomalies exhibit performance persistence — draws on a body of work collected in :doc:`Momentum <./momentum>`: Huang & Huang show recursive selection of the best-performing anomaly outperforms the market after costs; Wang, Yan & Zheng document time-series and cross-sectional momentum in anomaly returns; Ehsani & Linnainmaa demonstrate that stock momentum emanates from factor momentum; Geczy & Samonov confirm momentum across asset classes over 215 years; Zaremba & Shemer find momentum in factor premia across 24 countries (though largely explained by stock-level momentum); and Blitz documents the decade-long underperformance of several factors in 2010–2019, a cautionary case for factor-rotation strategies.

By Quantpedia.

`Read the blog post <https://quantpedia.com/building-meta-strategies-with-quantpedia-api/>`__.

A Levered ETF Anomaly Explained
--------------------------------

Between January 2022 and December 2023, the S&P 500 Index rose 0.076%, yet the ProShares Ultra S&P500 (SSO, 2x leverage) lost 11.09% and the ProShares UltraPro S&P500 (UPRO, 3x leverage) lost 28.24%. This paper by Bianchi and Goldberg decomposes this counterintuitive underperformance into two components: volatility drag from compounding and a timing effect from leverage deviations.

The authors derive a closed-form approximation relating geometric return G to arithmetic return E and volatility V: G ~ (1+E)exp(-V^2/2) - 1. With annualized index arithmetic return of 1.92% and volatility of 19.40%, this formula alone predicts negative geometric returns for levered products. However, this "ideal constant leverage" estimate only explains roughly two-thirds of the actual shortfall. The remaining third arises from the covariance between the ETFs' daily return ratios (realized leverage) and the index return. This covariance is consistently negative for SSO (-2.242) and UPRO (-5.643), meaning leverage tends to decrease when returns are positive and increase when returns are negative -- a detrimental timing drag. The authors emphasize that levered ETFs are path-dependent volatility trades, not simple long-horizon leveraged exposure.

The study uses CRSP daily ETF return data (price returns, excluding dividends) for the S&P 500 Index, VOO, SSO, and UPRO over 501 trading days (January 3, 2022 to December 29, 2023). No code is provided.

Key metrics over the 501-day sample: S&P 500 cumulative return +0.076%, annualized volatility 19.40%, risk-adjusted return 0.099; SSO cumulative return -11.09%, annualized volatility 38.77%, risk-adjusted return 0.043; UPRO cumulative return -28.24%, annualized volatility 58.01%, risk-adjusted return 0.005. The ideal constant leverage model estimated SSO geometric return at -3.625% and UPRO at -10.580%, while the empirical estimate incorporating the covariance term yielded -5.694% and -15.226%, closely matching actual geometric returns of -5.707% and -15.288% respectively.

Mentioned by `Ivan Blanco on LinkedIn <https://www.linkedin.com/posts/ivanblancosanchez_new-research-ideas-sp-flat-2-etfs-share-7467881965510295552-G92N/>`__. He emphasizes that "these are path-dependent volatility trades, not long-horizon leveraged exposure" and cautions against using leveraged ETFs as a simple way to increase beta exposure.

`Read the paper <https://arxiv.org/abs/2604.27287>`__

Yau's Affine Normal Descent: Algorithmic Framework and Convergence Analysis
----------------------------------------------------------------------------

This paper by Yi-Shuai Niu, Artan Sheshmani, and Fields Medal winner Shing-Tung Yau introduces Yau's Affine Normal Descent (YAND), a geometric optimization framework in which search directions are defined by the equi-affine normal of level-set hypersurfaces. Unlike classical methods such as gradient descent or Newton's method that rely on Euclidean or locally quadratic models, YAND derives its search directions intrinsically from the geometry of the objective function's level sets. The resulting directions are invariant under volume-preserving affine transformations and naturally adapt to anisotropic curvature, making the method inherently robust to ill-conditioned coordinate scalings.

The paper establishes that for strictly convex quadratic objectives, affine-normal directions are collinear with Newton directions, implying one-step convergence under exact line search. For general smooth (possibly nonconvex) objectives, the authors characterize when affine-normal directions yield strict descent and develop a line-search-based YAND algorithm. They prove global convergence under standard smoothness assumptions, linear convergence under strong convexity and Polyak-Lojasiewicz conditions, and quadratic local convergence near nondegenerate minimizers. A key theoretical contribution is showing that YAND's search directions are completely unaffected by arbitrarily ill-conditioned affine transformations of the variables -- a property that gradient descent and quasi-Newton methods lack.

The method is directly relevant to portfolio optimization where objective functions (risk measures incorporating skewness, kurtosis, and tail risks) are highly anisotropic and where the number of assets creates severe scaling and conditioning challenges. YAND uses tensor-free computation of the affine normal direction (requiring only first and second derivatives, not full Hessian inversion) and determines optimal step sizes via polynomial line search rather than trial-and-error, addressing the computational scalability barrier in large-scale multi-asset allocation.

Numerical experiments are conducted in MATLAB on representative 2D problems. On well-conditioned quadratics, YAND-Exact converges in 1 iteration (matching Newton's method). Under affine scaling with condition numbers up to 10^4 (Hessian condition number up to 10^8), YAND-Exact still converges in 1 step while gradient descent with fixed step size hits the 200-iteration cap for condition numbers >= 10. On the Rosenbrock function, YAND converges in 12-20 iterations depending on line-search variant, while gradient descent requires 200+ iterations. On smooth nonconvex problems including saddle regions and multi-well landscapes, YAND follows the curvature of level sets and converges stably. The implementation uses analytic derivatives via automatic differentiation with no external optimization libraries. No code is publicly available.

Mentioned by `Luca Cai in this discussion <https://www.linkedin.com/posts/luca-cai-65a35b377_recently-fields-medal-winner-and-renowned-share-7465969764503351296-M9bT/>`__. Cai highlights that YAND addresses two major problems in portfolio optimization: risk characterization beyond normal distributions (volatility, skewness, kurtosis, tail risks) and computational scalability when the number of assets is large, noting that the method shifts optimization to affine-normal geometry with tensor-free computation and polynomial step-size determination.

`Read the paper <https://arxiv.org/abs/2603.28448>`__

Bayesian Methods in Finance
---------------------------

This handbook chapter by Eric Jacquier and Nicholas Polson ("Bayesian Methods in Finance," in *The Oxford Handbook of Bayesian Econometrics*, 2011) is the anchor survey for Bayesian portfolio construction and the single best map of how Bayesian updating threads through asset allocation. It lays out the canonical lineage: (a) Klein & Bawa (1976) — optimal portfolio choice under parameter uncertainty requires optimizing expected utility over the Bayesian *predictive* density, with plug-in point estimates being provably suboptimal; (b) Jorion (1985/1986) — empirical-Bayes (Bayes-Stein) shrinkage of estimated means toward the global minimum-variance portfolio mean; and (c) Black & Litterman (1991) — building the prior from market-equilibrium-implied returns and combining it with investor views, a scheme the chapter notes is curiously absent a formal likelihood (a gap Zhou 2008/2009 later fills).

Our summary: read this first if you want to understand *why* raw sample means produce unstable, extreme mean-variance weights and how a Bayesian treatment fixes it — by carrying estimation uncertainty into the optimization rather than optimizing a fragile point estimate. It is a theoretical chapter, but it is the connective tissue for the four classic papers indexed below (Klein-Bawa, Jorion, Black-Litterman, Zhou), and it frames the entire predictive-density approach that underlies Bayesian position sizing. High-value full read for anyone building an allocation layer over multiple signals or strategies.

Data and code: a survey/handbook chapter; no data or code. Freely hosted as a PDF on the author's site.

Key metrics: not applicable — this is a methodological survey, valuable for the framework and the literature map rather than any reported performance.

`Read the paper <https://people.bu.edu/jacquier/papers/bayesfinance.2011.pdf>`__

The Effect of Estimation Risk on Optimal Portfolio Choice
---------------------------------------------------------

This paper by Roger W. Klein and Vijay S. Bawa (1976, *Journal of Financial Economics* 3:215-231) is the seminal result on portfolio choice under parameter uncertainty and the theoretical root of Bayesian portfolio construction. Building on Zellner & Chetty (1965), the authors show that when the true return distribution parameters are unknown, the optimal strategy is to compute and then optimize expected utility with respect to the *Bayesian predictive density* — the parameter-uncertainty-integrated distribution of future returns — rather than plugging sample estimates into the utility as if they were the truth. Doing the latter ("estimation risk" ignored) leads to demonstrably suboptimal portfolios.

Our summary: this is the "why Bayesian at all" paper for allocation. The predictive-density argument is the formal justification for every downstream shrinkage and Bayesian-sizing method — including Bayesian Kelly — because it says uncertainty about your edge should change the allocation, not just be acknowledged. Worth knowing as the foundation even though the modern practitioner usually meets it through later shrinkage estimators (Jorion) or the Jacquier-Polson survey above.

Data and code: a theoretical paper; no public code. Behind the Elsevier/ScienceDirect paywall — we were unable to retrieve the full PDF (browser-based capture and Sci-Hub were both unavailable in this run); the abstract and citation are indexed here for completeness.

Key metrics: not applicable — a decision-theoretic result, not an empirical study.

`Read the paper <https://doi.org/10.1016/0304-405X(76)90004-0>`__

Bayes-Stein Estimation for Portfolio Analysis
---------------------------------------------

This paper by Philippe Jorion (1986, *Journal of Financial and Quantitative Analysis* 21(3):279-292), with its international-diversification companion (Jorion 1985, *Journal of Business* 58(3):259-278), is the practical workhorse of Bayesian portfolio estimation: it applies James-Stein/empirical-Bayes shrinkage to the vector of expected returns, pulling each asset's estimated mean toward the mean of the global minimum-variance portfolio. The shrinkage intensity is estimated from the data, so noisier, shorter samples are shrunk harder.

Our summary: this is the most directly usable classic in the Bayesian-allocation set — a few lines of code that materially stabilize mean-variance weights. Because sample means are the dominant source of error in Markowitz optimization, shrinking them toward a sensible target (the min-variance mean) reduces the extreme, error-maximizing positions that plague naive optimizers and produces more stable, better out-of-sample portfolios. Practitioner-relevant; pairs naturally with covariance shrinkage (Ledoit-Wolf) for a fully regularized optimizer.

Data and code: empirical study on international equity indices; no public code. Behind the JSTOR/Cambridge paywall — full PDF not retrievable in this run (browser and Sci-Hub unavailable); citation indexed for completeness.

Key metrics: Bayes-Stein portfolios are shown to dominate raw sample-estimate portfolios out-of-sample, with more stable weights and improved risk-adjusted performance; the paper reports estimation-error and out-of-sample comparisons rather than a single headline Sharpe.

`Read the paper <https://doi.org/10.2307/2331042>`__

Asset Allocation: Combining Investor Views with Market Equilibrium (Black-Litterman)
------------------------------------------------------------------------------------

This paper by Fischer Black and Robert Litterman (1991, *The Journal of Fixed Income* 1(2):7-18) is the canonical Bayesian portfolio model used across the institutional industry. The market-cap-weighted portfolio is reverse-engineered into a set of *equilibrium-implied* expected returns (by inverting the mean-variance first-order condition), and these serve as the Bayesian prior. The investor's own views — with explicitly stated confidences — act as the evidence, and the posterior blends prior and views in conjugate (Gaussian) form. The result avoids the wild, corner-solution weights that mean-variance optimization produces when fed raw return forecasts.

Our summary: this is the most influential applied instance of Bayesian updating in finance and the one a quant is most likely to deploy directly. The key idea worth internalizing is that the equilibrium prior anchors the optimizer, so your views only tilt the portfolio in proportion to your confidence — exactly the behaviour you want when blending uncertain alpha signals. The model's one formal gap, flagged by Jacquier & Polson, is the absence of an explicit likelihood; Zhou (2009) closes it. Essential practitioner reading.

Data and code: a methodological/applied paper (originating as Goldman Sachs research); no public code, but numerous open-source implementations exist. Behind the JFI/Portfolio Management Research paywall — full PDF not retrievable in this run (browser and Sci-Hub unavailable); citation indexed for completeness.

Key metrics: the paper demonstrates well-behaved, intuitively reasonable allocations versus the extreme weights of naive mean-variance optimization rather than reporting a backtested Sharpe/return series.

`Read the paper <https://doi.org/10.3905/jfi.1991.408013>`__

Beyond Black-Litterman: Letting the Data Speak
----------------------------------------------

This paper by Guofu Zhou (2009, *The Journal of Portfolio Management* 36(1):36-45; widely circulated as the 2008 working paper "An Extension of the Black-Litterman Model: Letting the Data Speak") closes the main theoretical gap in Black-Litterman. The original BL model combines an equilibrium prior with investor views but lacks a formal likelihood — it never lets the *historical data* update the posterior. Zhou adds a likelihood so the posterior expected returns reflect three sources at once: market equilibrium (prior), subjective views, and the sample evidence.

Our summary: this is the natural next read after Black-Litterman for anyone who wants their allocation to listen to the data rather than only to equilibrium plus hand-specified views. The "let the data speak" extension makes BL a fully coherent Bayesian updating scheme and is the bridge from the 1991 model back to the Klein-Bawa predictive-density foundation. Practitioner-relevant for systematic books where historical return information should temper both the equilibrium anchor and the trader's views.

Data and code: methodological extension with empirical illustration; no public code. Behind the JPM/Portfolio Management Research paywall — full PDF not retrievable in this run (browser and Sci-Hub unavailable); a working-paper version circulates under the "Letting the Data Speak" title. Citation indexed for completeness.

Key metrics: the paper reports improved out-of-sample portfolio performance from incorporating the data likelihood versus standard Black-Litterman rather than a single headline metric.

`Read the paper <https://doi.org/10.3905/jpm.2009.36.1.036>`__

When Simplicity Beats Optimization: Evidence from Factor Timing, Volatility Management, and the 1/N Benchmark
-------------------------------------------------------------------------------------------------------------

Xuan Feng (EDHEC Business School, forthcoming in Financial Markets and Portfolio Management, 2026) examines whether volatility management and factor-based mean-variance optimization improve out-of-sample portfolio performance relative to simple diversification benchmarks. Using nine equity factors from 1976 to 2025, the study compares recursive factor mean-variance portfolios, volatility-managed factors, equal-weight 1/N portfolios, and volatility-managed 1/N portfolios across multiple rolling windows, subperiods, and VIX regimes.

Our summary: this is a clean out-of-sample re-examination of the recurring "can you beat 1/N?" question, applied specifically to the modern factor-timing and volatility-management toolkit. The headline is negative for optimization: although volatility management improves the Sharpe ratios of several individual factors in isolation, those gains do not survive at the portfolio level once estimation risk and recursive (real-time) implementation are imposed. Optimized factor portfolios generally fail to beat simple diversified benchmarks, and dynamic factor-selection strategies are undermined by parameter instability and look-ahead bias. The mechanism is the familiar one that is easy to forget in a backtest: every optimization step estimates parameters, every estimate carries error, and out-of-sample that estimation error tends to consume whatever edge the in-sample optimization promised. The practical takeaway is that 1/N is not a naive strawman but a genuinely hard benchmark once estimation risk is on the table — which, as the accompanying discussion notes, makes the already-"modest" expected gains from factor timing even harder to bank in practice.

Data and reproduction: nine equity factors, 1976–2025, evaluated over multiple rolling windows, subperiods and VIX regimes; the comparison set is recursive factor MVO, volatility-managed factors, 1/N, and volatility-managed 1/N. Published in Financial Markets and Portfolio Management (DOI 10.1007/s11408-026-00499-8); SSRN preprint abstract 7005278, 44 pages. No public code package is referenced.

Key metrics: this is a horse-race study rather than a single-strategy backtest, so the result is comparative — volatility management raises the Sharpe ratios of several individual factors, but neither recursive factor mean-variance optimization nor dynamic factor timing produces robust portfolio-level Sharpe improvement over the 1/N and volatility-managed 1/N benchmarks out-of-sample, across rolling windows, subperiods and VIX regimes.

Mentioned by Ivan Blanco (Founder & CIO at Noax Capital, Associate Professor of Finance at CUNEF) in `this LinkedIn discussion <https://www.linkedin.com/posts/ivanblancosanchez_new-research-ideas-nine-factors-50-years-share-7488530728323026944-Fy69/>`__, where he frames the result as making the "modest" expected improvements from factor timing even more important, and notes that 1/N "is not a naive baseline — it's a hard one to beat once estimation risk is on the table."

By Xuan Feng.

`Read the paper <https://ssrn.com/abstract=7005278>`__

Breadth, Correlation, and Sizing: What the Strategy Report Does Not Show
------------------------------------------------------------------------

A weekly recap from Build Alpha tying together four separate posts into a single argument about portfolio-level thinking. The four relations are the Fundamental Law of Active Management, IR ≈ IC × √N, where edge comes from breadth rather than signal strength — fifty signals at IC 0.05 deliver roughly three times the risk-adjusted edge of one signal at IC 0.10; the effective-breadth formula N_eff = N / (1 + (N−1)ρ), which caps how much diversification you can actually buy, since effective bets converge to 1/ρ and stop, so at ρ = 0.30 no number of systems gets you past about 3.3 real bets; an admission threshold for new strategies, Sₛ > Sₚ × (√(2 + 2c) − 1), which prices a candidate by its correlation to the existing book rather than by its own backtest; and volatility-based position sizing, Contracts = (Equity × Risk%) / (ATR × PointValue).

Entry discussion: the admission threshold is the one most likely to change behaviour, because it formalises an uncomfortable result — a genuinely profitable strategy can still make the book worse. The worked example is a 0.70 Sharpe candidate at 0.80 correlation to a 1.00 Sharpe book, which drags the combined result down to 0.90 despite being a winner standalone; the threshold says the candidate would have needed roughly 0.90 Sharpe to break even at that correlation, so the decision hinges on a number that appears nowhere on its own strategy report. The sizing point is the same argument applied to risk rather than return: fixed contract counts are implicitly a leveraged bet on calm markets, and when ES ATR moved from 20 to 200 during Q1 2020, an unchanged two-contract position carried ten times the risk it was originally sized for. The thread the author draws through all four is that the quantity determining the outcome is never on the report itself — Sharpe does not tell you portfolio value, strategy count does not tell you breadth, and contract count does not tell you risk, because standalone metrics describe a strategy in isolation and nothing is traded in isolation.

The post is a summary of four posts published over the preceding week; the individual posts are not linked from it.

By Build Alpha (@buildalpha).

`Read the post <https://x.com/buildalpha/status/2085708012161814584>`__.

Dynamic Strategies for Asset Allocation
---------------------------------------

André F. Perold and William F. Sharpe (1988, *Financial Analysts Journal* 44(1):16--27) give a compact framework for choosing how a portfolio should react to moves in its risky asset. The choice is not simply "buy dips" versus "cut losses"; it determines the portfolio's payoff shape and therefore which path of market returns it is designed to tolerate. They compare four rules: buy-and-hold, constant-mix rebalancing, constant-proportion portfolio insurance (CPPI), and option-based portfolio insurance (OBPI).

The mechanics are useful for implementation. Buy-and-hold leaves the initial stock and cash quantities untouched, giving a linear exposure. Constant mix continually restores a fixed risky-asset weight, mechanically selling after rises and buying after falls; it is a contrarian, concave-payoff rule that benefits from oscillating, mean-reverting markets but gives up ground when a market trends persistently. CPPI sets a floor ``F`` and puts ``m * max(V - F, 0)`` dollars into the risky asset, with the balance in the safe asset. It therefore cuts exposure after losses and adds after gains, creating a convex, trend-friendly payoff; OBPI obtains a similar protected payoff by holding the risky asset with a put option.

Our summary: the paper is a decision map, not a horse race with one winner. Constant mix is the appropriate bet when reversals and range trading dominate; CPPI and OBPI exchange that for downside protection and participation in sustained trends. The price of the insurance-style rules is whipsaw in reversals, and CPPI's floor is not a guarantee under discrete price gaps, trading frictions, or an inability to rebalance. In the example highlighted in the linked discussion, a USD 100 portfolio with a USD 75 floor and multiplier two starts with USD 50 in equities; after a 10% equity fall CPPI reduces its equity holding rather than rebalancing it upward.

Data and reproduction: analytical paper with payoff diagrams and stylised path comparisons; no underlying dataset or code. The canonical publisher page is paywalled, but a PDF is available from a Stanford course archive.

Key metrics: no annualised return, Sharpe ratio, or backtest is reported. The key parameters are the constant-mix target weight and, for CPPI, the floor and multiplier; results are conditional on the realised market path and omit implementation costs.

Mentioned by Matias Scalbi in `this X discussion <https://x.com/MatiasScalbi/status/2095669007177101478>`__, which uses a 10% equity decline to contrast constant mix's rebalancing purchase with CPPI's exposure reduction.

`Read the paper <https://doi.org/10.2469/faj.v44.n1.16>`__

.. _example-simple-dynamic-stock-bond-gold-portfolios:

Simple Dynamic Stock/Bond/Gold Portfolios
-----------------------------------------

Nikhil Devanathan, Alexandros E. Tzikas, and Stephen P. Boyd compare familiar annual-rebalanced 60/40 (SPY/AGG) and 50/30/20 (SPY/AGG/GLD) portfolios with monthly, long-only and unlevered allocations across SPY, AGG, GLD, and cash.  The 2006--2026 backtest uses public daily price and macroeconomic data, charges 5 bp for every rebalance, and measures returns, volatility, drawdowns, and turnover net of those costs.

The first modification is volatility control: each month the fixed-weight portfolio is diluted with cash to a 7% ex-ante volatility target.  The paper then considers ``Simple Markowitz'', which forecasts returns from trailing average returns, and a fuller Markowitz model which adds a small set of public macro and market features.  Both solve a constrained monthly mean--variance allocation with an explicit trading-cost term.  The design remains deliberately simple--no shorts, leverage, derivatives, proprietary data, or discretionary regime labels--but its 284% annual turnover is a material implementation and tax consideration.

The full Markowitz portfolio produced 11.6% annualised return at 9.0% volatility, a 1.08 geometric Sharpe ratio, and an 18.1% maximum drawdown.  By comparison, annual-rebalanced 60/40 returned 8.1% at 11.3% volatility (Sharpe 0.56; 33.7% maximum drawdown); the gold-augmented 50/30/20 portfolio returned 9.1% at 10.3% volatility (Sharpe 0.70).  Simple Markowitz remained strong at 10.4% return and a 0.91 Sharpe, while cash-based volatility control improved the fixed benchmarks but did not match the dynamic models.  The result is compelling but is still one three-asset, 20-year backtest, so the published walk-forward, bootstrap, and sensitivity code is especially useful for evaluating robustness.

The authors provide the full replication package, using Yahoo Finance, FRED, and Fama--French public data; running it requires a FRED API key.

`Source code <https://github.com/cvxgrp/simple-portfolio-code>`__

`Read the paper <https://web.stanford.edu/~boyd/papers/stock_bond_gold_portfolios.html>`__

Mitigating Return Drag and Regime Whipsaws in Sector Rotation: An Asymmetric Downside-Aware Nested Clustered Optimization Framework
-----------------------------------------------------------------------------------------------------------------------------------

Supriadi proposes Asymmetric Downside-Risk Nested Clustered Optimization with Sticky Regime Dynamics (Asym-Sticky-NCO) for tactical rotation across the 11 S&P 500 GICS sector ETFs. It replaces symmetric covariance with the Bawa-Lindenberg downside semi-covariance matrix and adds a Sticky Gaussian HMM with a persistence prior (kappa) and a confidence threshold (delta). Over 65 out-of-sample walk-forward months (August 2020 to December 2025), CAGR rises from 10.65% for Plain NCO to 13.41% and regime switches fall from 16 to 4.

Each month, a rolling 24-month window estimates semi-covariances and expected returns, and an expanding window fits a 2-state HMM on the S&P 500 return and standardised VIX. With kappa = 0.30, the regime flips only when the opposite state's posterior reaches delta = 0.65. Bull regimes maximise a Sortino utility and Bear regimes minimise downside variance.

The ablation credits the regime layer. Downside semi-covariance alone adds +44 bps of CAGR and deepens maximum drawdown from -14.48% to -20.32%, while the sticky HMM adds a further +232 bps and brings drawdown to -14.22%. The gains are relative to the NCO baselines: CAGR stays below SPY and Equal-Weight, volatility is the highest tested, and Sharpe and Sortino stay below SPY's. The author places the edge on maximum drawdown, Calmar and turnover, although Table I shows Min-Variance with a smaller drawdown and Plain NCO with lower turnover.

Section V.D applies Combinatorial Symmetric Cross-Validation to the nine-point kappa-delta grid and reports a PBO of 0.85, read as the in-sample best configuration being "not reliably stable out-of-sample". The author calls this economically immaterial, because six of the nine configurations produce identical portfolios, treats it as a warning against selecting hyperparameters by in-sample ranking alone, and says the single-market, 65-month sample limits the power of these diagnostics. Our reading: the grid was swept over the same 65 months reported as out-of-sample, and the paper does not say how kappa and delta were chosen or how tied configurations are ranked.

**Data and code.** Monthly data from August 2018 through December 2025 (89 monthly periods) for the 11 Select Sector SPDR ETFs, SPY, CBOE VIX and 13-week Treasury bill yields, from Yahoo Finance. Code is at `sp500-asymmetric-nco <https://github.com/obo-cloud/sp500-asymmetric-nco>`__, which the paper says holds the price data, backtesting pipelines and figure scripts, so the results should be reproducible. We have not run it.

**Key metrics.** The paper reports CAGR, Sharpe, Sortino, drawdown, Calmar and turnover, with no win rate. Figures are out-of-sample over the 65 months and before costs unless stated.

- CAGR: 13.41% for Asym-Sticky-NCO, against 10.65% for Plain NCO (+276 bps/year), 11.05% for Baseline Regime-NCO (+236 bps), 14.28% for Equal-Weight and 16.36% for SPY.
- Total return: 97.74%, against 72.99% for Plain NCO and 127.26% for SPY.
- Sharpe 0.63 and Sortino 1.07, against 0.86 and 1.47 for SPY and 0.58 and 0.97 for Plain NCO.
- Annualised volatility: 17.71%, against 15.58% for SPY and 14.03% for Plain NCO.
- Maximum drawdown: -14.22%, against -23.93% for SPY, -14.48% for Plain NCO and -13.52% for Min-Variance.
- Calmar: 0.94, the highest tested, against 0.68 for SPY (+38.2%) and 0.51 for Baseline Regime-NCO (+84.3%).
- Regime switches and turnover: 4 switches against 16 for the Baseline 1D-HMM (75.0% fewer), and 30.48%/month turnover against 60.78%/month for Baseline Regime-NCO and 26.99%/month for Plain NCO.
- Net CAGR at 20 bps costs: 12.60%, against 9.94% for Plain NCO and 9.43% for Baseline Regime-NCO.
- Overfitting diagnostics: DSR 0.9976 at K = 15 trials; PBO 0.85 on the nine-point grid (S = 16 groups, 12,870 splits); six grid points give 13.41% CAGR and three give 11.47%.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2117871513831686200>`__, who says the PBO of 0.85 means the in-sample winning configuration is very likely to rank poorly out of sample under the study's cross-validation procedure. The paper reports 0.85 on the hyperparameter grid only and argues the instability is economically immaterial.

By Supriadi.

`Read the paper <https://arxiv.org/abs/2611.05310>`__

Admissible Portfolio Optimization: Information Constraints, Conditional Efficient Frontiers and the Price of Causal Identification
----------------------------------------------------------------------------------------------------------------------------------

The paper makes the conditioning information of mean-variance portfolio choice a decision variable under hard constraints. A contract declared before estimation requires availability at the decision time, no arbitrage, removal of common dependence between assets and, for interventional claims, invariance across regimes. A lexicographic order with no risk-return quantity selects the class, and the classical problem is solved inside it. On market data the condition holds on small sets of individual securities and fails on pre-diversified portfolios and on books of realistic size.

Separation is certified by the screening defect, the maximal absolute residual correlation after conditioning, on a block kept apart from estimation and evaluation. The consequence statistic gives the share of a portfolio's variance that a diagonal residual discards. On large books the maximum over pairs stops discriminating between representations and this statistic becomes the diagnostic. Sorted portfolios fail because a common residual survives averaging inside a basket while idiosyncratic noise cancels. Any rule selecting information by decision loss admits look-ahead information whenever it is offered, and with correctly dated series the same mechanism appears as overfitting.

The stated limits are specific. Moment errors move realized loss at second order and reported risk at first order, so certification changes what a risk model can say about itself and does not change what the portfolio realizes under the standard minimum-variance rule. The representations are contemporaneous: with drivers lagged one session the defect reduction on the twelve-equity panel falls from 50% to 4%. The interventional branch prices stability across observational environments, the primary panel carries survivorship, and the controlled experiments are Gaussian and affine.

**Data and code.** A simulated Gaussian system of eight assets and two common states; 147 S&P 500 constituents, daily, 2010-2024, 3,312 sessions, against 180 candidate series; 12 US equities, 2001-2023; sorted portfolios; 1,336 Spanish bonds, 2014-2018; 17 strategy indices. The paper mentions accompanying code and a repository but links no code repository. The equity, driver, individual-name and hedge-fund panels are licensed and not redistributed, so the market results cannot be reproduced from public data alone.

**Key metrics.** Mostly dependence, risk-calibration and realized-volatility statistics. Annualized return and drawdown appear only for the twelve-equity strategy paths, and there is no win rate. The first three bullets are certification-block values; the rest are out of sample, apart from promised volatility.

- Primary panel: maximal absolute residual correlation over 10,731 pairs of 0.90 before conditioning and 0.71 after twelve drivers, against a pair-calibrated tolerance of 0.34, with no window admissible.

- Across universes, 127 candidates, at most eight drivers, medians over windows, daily 2001-2023: 12 US equities 0.67 to 0.34 with 17% of windows admissible; 48 industries 0.92 to 0.76 and 25 US size/value portfolios 0.98 to 0.93, both with 0% admissible.

- Variance implied by the full residual relative to the diagonal model's prediction, primary panel: 1.14 times with 180 candidates and 2.39 at the median with the 127 macro series alone (interquartile range 1.71 to 3.83).

- Realized over predicted volatility of the held portfolio, primary panel, 180 candidates: 1.50 with the full residual and 1.76 with the diagonal restriction at 189 estimation sessions; 1.22 and 1.34 at 378.

- Loss-based selection of eight drivers: 2.6% promised against 12.0% delivered volatility on the primary panel, a ratio of 4.3; 7.6% against 14.4% on the twelve-equity panel.

- Long-only minimum-variance, primary panel, median realized volatility: least-defect drivers with thresholded residual 11.59% against DCC-NL 11.61% at 378 estimation sessions (p = 0.449); least-defect drivers with diagonal residual 12.48% against Ledoit-Wolf linear 11.57% at 189 (p = 0.755).

- Global minimum variance, twelve equities, 81 windows, medians, conditional against Ledoit-Wolf linear: volatility 14.22% and 14.20%, Sharpe 0.52 and 0.49, turnover 0.35 and 0.44; paired p = 0.007 for realized variance and 0.105 for Sharpe.

- Long-only twelve-equity strategy, 80 rebalances, November 2003 to March 2023, net of 10 basis points per unit of turnover: conditional return 5.24%, volatility 17.27%, Sharpe 0.38, maximum drawdown -50.2%; equal weights 7.51%, 22.42%, 0.44 and -67.3%.

- Price of invariance, primary panel with calendar regimes: 4 of 127 drivers pass, the attained defect rises from 0.83 to 0.90 and out-of-sample variance rises 16% at the median, in 81% of windows; with Federal Reserve target-rate regimes 2 drivers pass, at 17% of variance in 71% of windows.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2115694222409883669>`__, who says the paper defines a separator as information making returns mutually conditionally independent and then ties it to zero maximum absolute conditional correlation, an equivalence he calls false without additional distributional assumptions. His post predates version 2 of the paper. Version 1 states that the defect is "equal to zero exactly for separators" under the mutual independence definition, which fits his objection. Version 2, summarised here, keeps the independence wording in Section 3.2 but limits the claim to a separator "in the second-moment sense", and Definition A.2 defines a separator by diagonal conditional covariance, reserving independence for a structural separator. No Gaussian or other distributional assumption is added for this step.

By Alejandro Rodriguez Dominguez.

`Read the paper <https://arxiv.org/abs/2610.00147>`__

Simple Portfolios that Deliver Consistent Decent Returns
--------------------------------------------------------

An empirical study of established portfolio construction methods under private-investor constraints: 59 liquid US ETFs, monthly trading at a 5 basis point spread, no shorting, no leverage and an 8% target volatility. It backtests fixed weights, volatility control and risk-based methods on small ETF portfolios, plus a Markowitz problem with momentum and moving-average signals on whole asset categories. The authors report that portfolios of as few as three ETFs deliver consistent, decent returns (6% to 10% a year) and outperform the 60/40 over 2005-2025.

Asset selection is in-sample. The authors backtest every equal-weight combination of three, four and five ETFs from a 23-ETF subset over the whole window, rank them by Sharpe and by Sharpe followed by LQ (the lower quartile of annual Sharpe ratios), and read off what the winners share: growth equities, government bonds and gold. The proposed portfolios follow from those findings and are reported on the same window. There is no train-test split or walk-forward re-selection of assets, and no multiple-testing adjustment is reported. "Without tuning" refers to parameters, which are round literature values fixed once. Our reading: the weights are causal, since risk and signals use trailing data, while the asset lists are chosen with hindsight.

The authors flag part of this. The best portfolio found, QQQ/XLP/TLT/GLD/IBIT, is called "a product of hindsight" and is not proposed. The category removals behind the Momentum Universe came from backtest results, so some improvement "is still due to selection". They consider that bias modest because Futures and Countries were argued against on structural grounds; Sectors, also removed, was a result they did not expect. IBIT and ETHA are extended back to 2017 with coin prices, although crypto could not be reached through an ordinary brokerage account before 2024. The universe is survivorship-biased and the bias is not estimated.

The sensitivity check drops the first or last five years, so both windows sit inside the selection period (our reading: no out-of-sample test). Section 6.4 says the ordering holds, yet in 2010-2025 the 60/40 has a higher Sharpe than equal-weight SPY/AGG/GLD. Forecasts are tested out of sample: ridge regression on three price features has negative R-squared at every regularization level, and the authors conclude it has no statistical support.

**Data and code.** Daily adjusted close prices from Yahoo Finance and the federal funds rate from FRED, 2005-01-01 to 2025-01-01, 5,032 trading days, 59 US-listed ETFs. Code is at https://github.com/AlexEmrik/consistent-decent-returns and the risk model package at https://github.com/oskaredenwallberg/covforge. Public data and open code make the results reproducible in principle; we have not rerun them.

**Key metrics.** The paper reports return (r), volatility (sigma), maximum drawdown (MDD), annual turnover (TO), Sharpe ratio (SR) and LQ. Figures are full-window backtests on assets selected over that same window, unless stated.

- Top equal-weight three-ETF portfolio by SR, QQQ/IEF/GLD: SR 0.81, LQ 0.44, MDD 0.22; the best four- and five-ETF portfolios both reach SR 0.84.
- QQQ/XLP/TLT/GLD: SR 0.91 and LQ 0.70 under inverse volatility, against SR 0.84 and LQ 0.62 under equal weights.
- Proposed SPY/AGG/GLD, equal weights: r 0.08, sigma 0.09, MDD 0.24, TO 0.17, SR 0.68, LQ 0.49.
- Proposed SPY/TLT/GLD/IBIT, maximum diversification: r 0.10, sigma 0.09, MDD 0.28, TO 0.42, SR 0.90, LQ 0.54; SR is 0.82 without IBIT.
- Proposed Momentum Universe (26 ETFs), Markowitz: r 0.08, sigma 0.08, MDD 0.16, TO 0.81, SR 0.78, LQ 0.40; SR is 0.43 on the full universe before the category removals, and 0.29 on the full universe without Crypto.
- 60/40 benchmark in Table 25: r 0.07, sigma 0.10, MDD 0.30, SR 0.52, LQ 0.13. Section 6.2 and Table 28 instead give the 60/40 SR 0.51 and MDD 0.36. Our observation: the Table 25 row matches the 50/50 row of Table 28, which may be a labeling error.
- SR in 2010-2025: 60/40 0.78, SPY/AGG/GLD 0.75, Momentum Universe 0.86, SPY/TLT/GLD/IBIT 1.02.
- SR in 2005-2020: 60/40 0.58, SPY/AGG/GLD 0.71, Momentum Universe 0.83, SPY/TLT/GLD/IBIT 1.09.
- Regret bound, using realized future returns with yearly trading and not implementable: SR 1.57, MDD 0.36.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2115332182633750916>`__, who says a portfolio that performed well historically is a different thing from showing that the portfolio-selection process will work out of sample. The paper does not run that test on its selection process, and its authors call their best-found portfolio a product of hindsight.

By Oskar Edén Wallberg and Alexander Karolin.

`Read the paper <https://arxiv.org/abs/2610.36491>`__

Trading Volume Alpha
--------------------

We model the economic consequences of predicting individual stock trading volume by translating volume forecasts into a component of expected trading costs, and analyzing their value via portfolio optimization that trades off tracking error versus net-of-cost performance. Incorporating economic losses directly into the prediction problem yields substantial improvements in out-of-sample performance. Economic losses, unlike statistical losses, are asymmetric and vary with fund size. Applying these insights with machine learning to real data, we find that volume prediction can be as valuable as return prediction for portfolio decisions, highlighting the potential role for predicting non-price-based variables for asset pricing.

Price impact is modelled as linear in the participation rate (the trader's dollar trade divided by the stock's total dollar volume), a simple version of Kyle (1985) calibrated to Frazzini, Israel and Moskowitz (2018). Volume is the one part of that cost that does not depend on who is trading, so a volume forecast is a cost forecast any trader can use. The portfolio takes a pre-cost target position as given and chooses each day how far to trade toward it, balancing price impact against tracking error to the target. Because impact is unbounded as volume approaches zero, overestimating volume costs more than underestimating it over most of the volume distribution, and the cost of errors grows with fund size. The optimal policy therefore trades conservatively, which the authors offer as an additional source of limits to arbitrage. The framework needs no return forecast, so it also applies to hedging, index tracking, constraints such as ESG, and executing an arbitrage.

The prediction target is the log dollar volume shock: today's log dollar volume minus its five-day moving average. The 175 predictors are added in groups: lagged returns and volume, firm characteristics from the Jensen-Kelly-Pedersen (JKP) dataset, calendar dummies (early closes, double and triple witching, Russell rebalancing) and earnings release timing. Models are OLS, a three-layer feed-forward network and an LSTM. Each is first trained on mean squared error and then fine-tuned on the portfolio's economic loss, a form of transfer learning. Fine-tuning makes the forecasts statistically worse, often below the moving-average baseline in R-squared, but cuts the out-of-sample economic loss to 43% to 70% of the way to a perfect forecast.

The revised version (July 2026) adds a test that needs no cost model: forecasting each stock's VWAP from predicted volume, taking prices as given. It then runs two trading experiments. The first is a daily long-short target with a 13.9% before-cost return and a Sharpe ratio of about 7, at fund sizes from $10 million to $10 billion. Trading it every day without regard to volume loses all capital at $1 billion and above. The second is 153 monthly-rebalanced long-short JKP factor portfolios at $10 billion. Factors with high turnover and fast-decaying alpha, such as short-term reversal and momentum, benefit most; low-turnover factors such as profitability benefit least. The authors discuss which assumptions bias the result. A concave (square-root-like) impact function would shrink the benefit, especially at large fund sizes. A longer sample, a larger Kyle's lambda estimated from TAQ data, or intraday and signed volume would likely enlarge it. Price impact is the only cost modelled; bid-ask spreads are left out.

**Data and code.** Daily stock-level dollar trading volume for US stocks, 2018 to 2022 (1,258 days, about 4,700 stocks, 4.4 million stock-days), with JKP firm characteristics and earnings dates from Capital IQ Key Developments. The first three years are used for training and the last two for testing, with a single fit and no rolling re-estimation; hyperparameters are not tuned. No code is published, and the volume and Capital IQ data are commercial.

**Key metrics.** All figures are out of sample, 2021-2022, net of modelled price impact. The baseline (ma5) predicts volume with its five-day moving average; "oracle" knows tomorrow's volume.

- Volume prediction: the five-day moving average explains 93.68% of log dollar volume. Of the shock left over, OLS with all predictors explains 15.99%, the feed-forward network 18.45% and the LSTM 19.86%.
- VWAP forecast error over a month: 1.33% (ma5) to 1.03% (LSTM) equal-weighted across stocks, and 0.58% to 0.43% volume-weighted; micro caps see errors of 4-5% or more.
- Daily strategy, $10 billion AUM: ignoring volume loses more than 100%; return rises from 3.88% (ma5) to 4.68% (LSTM fine-tuned on the economic loss, all predictors) and Sharpe from 2.00 to 2.50, against 6.47% and 3.05 for the oracle.
- Daily strategy, $1 billion AUM: return 6.47% to 8.95%, Sharpe 2.21 to 4.53; oracle 9.89% and 4.97.
- Daily strategy, $100 million AUM: Sharpe 5.47 to 5.85. At $10 million: Sharpe 6.55 to 6.68 (ignoring volume: 2.34).
- Factor portfolios at $10 billion, gain over ma5 by style cluster: 0.23 percentage points a year (size) to 0.94 (short-term reversal), with Sharpe gains of 0.04 to 0.32.

Mentioned by `Ivan Blanco <https://es.linkedin.com/in/ivanblancosanchez>`__ in `this discussion <https://www.linkedin.com/posts/ivanblancosanchez_most-of-what-it-costs-to-trade-a-stock-activity-7527030078086524928-TldR>`__, who summarises the paper as showing that predicting volume is worth about as much as predicting returns. His reading is that execution is not an afterthought in a systematic strategy: it looks like part of the alpha and deserves as much research time as the signals.

By Ruslan Goyenko, Bryan T. Kelly, Tobias J. Moskowitz, Yinan Su and Chao Zhang.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4802345>`__

The Hidden Sharpe Ratio
-----------------------

Mikhail Chernov, Bryan T. Kelly, Semyon Malamud and Johannes Schwab estimate the maximum Sharpe ratio available within a large universe of characteristic-managed portfolios without constructing the efficient portfolio itself. Their November 2026 working paper uses higher-order, bias-corrected Gibbons-Ross-Shanken statistics and random matrix theory to recover contributions from small covariance eigenvalues that ridge regularization suppresses. The method produces lower and upper bounds with asymptotic confidence intervals even when the number of portfolios exceeds the number of observations.

The empirical analysis compares 132 portfolios with weights linear in stock characteristics against 5,000 portfolios formed from nonlinear ReLU random features. Nonlinear weights expand the estimated investment frontier in every size group except mega caps. A separate exercise admits characteristics only after their recorded original publication year; characteristics introduced after 2004 add little further estimated Sharpe ratio. Corporate bonds increase the estimated maximum, but the improvement is not statistically significant. The authors also derive a persistent shortfall for ridge-regularized Markowitz portfolios when the asset universe grows proportionally with the sample size.

Our reading: this is an estimate of a frictionless investment opportunity set, not an executable strategy or an out-of-sample trading track record. Full-sample estimates use the entire historical window, while rolling estimates use 240 months. The upper bound requires an additional, untestable restriction on how much Sharpe ratio lies in small-eigenvalue directions ("subdiagonality"). In 97% of rolling windows for both the combined and micro-excluded universes, the threshold-selection rule makes the upper and lower point estimates equal by construction. Their proximity therefore provides no independent confirmation of precision; the authors emphasize the lower bound, which does not require that additional restriction.

**Data and code.** US NYSE/AMEX/NASDAQ stocks with CRSP share codes 10-12, January 1963 to December 2025, using 132 Jensen-Kelly-Pedersen firm characteristics. Stocks below the first NYSE market-cap percentile are excluded throughout; the micro-excluded universe retains stocks above the 20th percentile. Characteristics are rank-standardized, with missing observations filtered and remaining missing values replaced by the cross-sectional median. The corporate-bond extension uses 65 characteristics over January 1986 to December 2025 from Lehman, BAML/ICE and TRACE, supplemented by equity characteristics. The paper describes the estimator and portfolio construction and provides an `online appendix <https://www.nber.org/data-appendix/w35988>`__, but neither the paper nor the NBER appendix directory links a replication code package. Reproduction requires access to the underlying stock and bond datasets; we have not rerun the estimates.

**Key metrics.** All Sharpe ratios are annualized and gross of trading costs. The paper does not report annualized profit, maximum drawdown or win rate for a constructed efficient strategy.

- Headline maximum Sharpe: approximately 7.4 for all eligible stocks and 5.0 excluding microcaps. Figure 2 gives point estimates of 7.34 and 5.05, with confidence limits of 6.45-8.01 and 4.26-5.62 respectively, formed from the bounds' one-sided 97.5% confidence limits.
- By size, the prose reports approximately 2.2 for mega caps, 3.6 for large caps, 4.9 for small caps and 7.6 for microcaps. Illiquid stocks contribute substantially, and trading costs would lower realizable performance.
- The estimated structural penalty for ridge portfolios is about 1.8 on squared Sharpe, implying Sharpe ceilings near 5.5 overall and 3.7 excluding microcaps, roughly three-quarters of the estimated maxima. These are theoretical ceilings, not achieved backtest results.
- Existing portfolio-based studies cited by the authors report Sharpe ratios around 1.0-4.0; comparisons depend on whether microcaps are included.

Mentioned by `Piotr Pomorski <https://x.com/PtrPomorski>`__ in `this discussion <https://x.com/PtrPomorski/status/2122012754404114576>`__, who highlights direct estimation without constructing portfolios, the 7.4 and 5.0 headline Sharpe ratios, and the systematic shortfall of regularized Markowitz portfolios. His post also shares the figure comparing linear and nonlinear portfolio weights.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7679420>`__ (`NBER version and PDF <https://www.nber.org/papers/w35988>`__).

Beyond Optimization: Testing the Structural Validity of Portfolio Models
------------------------------------------------------------------------

David Quayefio compares ten portfolio construction rules on five ETFs (SPY, EFA, AGG, GLD and VNQ) using 3,519 daily returns from January 2012 to December 2025. The rules are equal weight, long-only GMV, mean–variance, max-Sharpe, capped minimum volatility, Ledoit–Wolf minimum variance, robust mean–variance, risk parity, Black–Litterman and EWMA minimum variance. Alongside a monthly-rebalanced, 504-day rolling walk-forward backtest, the paper scores each rule on five structural-stability measures: weight instability (S1), bootstrap input sensitivity (S2), the gap between in-sample and out-of-sample Sharpe (S3), Sharpe dispersion across volatility regimes (S4) and sensitivity to perturbing the estimated means (S5). It argues that solving the optimisation correctly is a different question from whether the estimated inputs justify the resulting allocation.

Our summary: in this five-asset universe, errors in the estimated means matter much more than errors in the covariance matrix. At N = 5 and T = 504 the theoretical GMV variance inflation from covariance error is only about 0.8%, and Ledoit–Wolf shrinkage intensity stays below 0.17. Swapping the sample covariance for Ledoit–Wolf, OAS or a constant-correlation target leaves bootstrap weight movement essentially unchanged (0.023–0.028), even though Ledoit–Wolf halves the condition number. The four rules that use estimated means (mean–variance, Black–Litterman, robust mean–variance and max-Sharpe) take the four worst composite stability ranks. They have the largest in-sample to out-of-sample Sharpe decay and end the sample piling into gold after its 2024–2025 rally: Black–Litterman puts 100% in GLD and robust mean–variance 81%. Minimum-variance rules collapse into roughly 92–97% bonds with an effective N of about 1.2–1.3. Capped minimum volatility (25% cap per asset) and risk parity are the only optimised rules that are both stable and better than equal weight. The data also show the regime problems these rules face: the SPY–AGG correlation flips from about −0.4 to +0.3 in March 2020, mean pairwise correlation rises from 0.25 in calm periods to 0.52 in bear markets, and Box's M strongly rejects equal covariance matrices in high- and low-volatility regimes. The rankings depend on the backtest design. With a 756-day window or an expanding window, max-Sharpe and mean–variance rise to Sharpe ratios of about 0.92–0.99 and beat equal weight on point estimates. The author is explicit that the study is exploratory, the hypotheses were not pre-registered, and the composite score is not a validated measure.

Data and code: adjusted daily prices from Yahoo Finance via ``yfinance``. The `GitHub repository <https://github.com/davidquayefio/ml-ai-research-portfolio/tree/main/03-portfolio-structural-validity>`__ contains nine Jupyter notebooks (data exploration through final comparison), source code, scripts, tests and results. The author notes that the notebooks and the pipeline script still differ in file names, bootstrap counts and cost grids, so the analysis is not yet end-to-end reproducible. The five-ETF universe is small and survivor-selected.

Key metrics (baseline walk-forward, net of 10 bp per side, zero risk-free rate):

- Capped minimum volatility: 8.62% annual return, 9.57% volatility, Sharpe 0.912, Sortino 1.276, max drawdown −21.1%, Calmar 0.409.
- Risk parity: 6.37% return, 7.07% volatility, Sharpe 0.909, max drawdown −17.9%.
- Equal weight: 8.31% return, 10.72% volatility, Sharpe 0.798, max drawdown −23.5%.
- Max-Sharpe: Sharpe 0.696 net, compared with 1.450 in sample. Black–Litterman is worst at Sharpe 0.465, max drawdown −28.3% and 0.181 turnover per rebalance.
- Capped minimum volatility vs. equal weight: Sharpe difference 0.114 (95% block-bootstrap CI [0.011, 0.223], p = 0.036), annual certainty-equivalent gain 0.8%. No comparison passes the nine-test Bonferroni threshold of 0.0056.
- Composite stability ranks: equal weight 1.4, capped minimum volatility 3.6, max-Sharpe 9.6. The Spearman correlation between stability score and net Sharpe is −0.505 (p = 0.137).
- At costs from 0 to 50 bp, capped minimum volatility and risk parity remain the top two. Mean–variance falls below equal weight from 25 bp.

By David Quayefio.

`Read the paper <https://github.com/davidquayefio/ml-ai-research-portfolio/blob/main/03-portfolio-structural-validity/paper/paper.pdf>`__

(I Can't Get No) Diversification: Why Twenty Stocks Are Not Enough
------------------------------------------------------------------

David Blitz, Matthias X. Hanauer and Harald Lohre (Robeco) challenge the textbook rule that 20-30 stocks are enough for a well-diversified portfolio. They argue that total volatility is the wrong yardstick, because it mixes systematic risk, which cannot be diversified away, with idiosyncratic risk, which can. Measured by :term:`tracking error` against the market, idiosyncratic risk takes hundreds of stocks to remove, not dozens. The same holds for :term:`long-short` factor portfolios, where adding stocks lowers risk but also dilutes the factor exposure. Long-only low-volatility portfolios face a similar trade-off and need at least a hundred stocks. How a portfolio is built matters as much as how many stocks it holds.

Our summary: total volatility flattens quickly because variances add up. With 15% market volatility, a 6% tracking error lifts total volatility to only about 16.2%, so the leftover stock-specific risk is almost invisible. Yet over 20 years that same 6% tracking error implies about ±27% of terminal wealth relative to the market, and an expected maximum relative drawdown above 30%. Because a handful of stocks drive most long-run market returns (Bessembinder), concentrated portfolios are more likely to trail the market than to beat it. The authors use deliberately simple construction instead of an optimiser, so their numbers are an upper bound. For the market they hold the N largest stocks, cap-weighted. For factors they go long the top N and short the bottom N on a :term:`value <Value factor>`, quality, :term:`momentum`, short-term and multi-factor score, equal-weighted. For low volatility they hold the N lowest-volatility stocks, long-only. The most practical finding is that neutralising factor scores by region and sector, a very simple risk model, gives the same risk reduction with about one fifth of the stocks. Information ratios rise sharply up to about 100 names per leg and then flatten. Tracking error keeps falling, but each extra stock comes further down the ranking, so returns fall too. The patterns differ by factor. Value and quality keep improving up to 500 names, because their most extreme scores carry the most stock-specific risk. Momentum peaks at about 20 names per leg and then slowly declines, because its alpha sits in the tail of the ranking. The multi-factor portfolio has a higher information ratio than any single factor. For a :term:`systematic trader <Systematic trading>`, the takeaway is that a ranking edge is captured through breadth, and a concentrated book mostly buys unrewarded idiosyncratic risk. Momentum is the one exception, where concentration can make sense. Caveats: all returns are gross of transaction costs, shorting costs and other limits to arbitrage. The factor portfolios are theoretical constructs and do not measure net profitability. The cap-weighted market is taken as the definition of full diversification, even when the market itself is concentrated.

Data and code: the 1,500 largest developed-market stocks each month (MSCI World and FTSE World Developed constituents; FTSE only before 2001), with returns, market capitalisation, Worldscope and Compustat accounting data and I/B/E/S analyst estimates from LSEG. January 1986 to June 2026, in US dollars, monthly rebalancing, N = 5 to 500. The data is commercial and no code is released, but the factor definitions follow published Robeco papers and are easy to rebuild.

Key metrics:

- Market: the cap-weighted 1,500-stock universe has 15.29% volatility. The equal-weighted universe has 15.76% volatility but still a 4.18% tracking error. The N largest stocks have about 4% tracking error at N = 100 and about 2% at N = 300.
- Multi-factor long-short at 100 names per leg: tracking error about 16% non-neutral and 9% region-sector neutral. At 500 names per leg: about 9% and 5%.
- Information ratios rise up to about 100 names per leg and are broadly flat beyond that for the multi-factor and short-term portfolios. Momentum peaks at about 20 names.
- Low volatility: tracking error falls from 16% at 5 stocks to about 7% at 30. Alpha volatility is about 5% at 100 stocks and 3% at 500. The :term:`Sharpe` ratio is 0.17 at 5 stocks, 0.34 at 20 and about 0.54 at 100 or more, against 0.40 for the equal-weighted and 0.41 for the cap-weighted universe. A 20-stock low-volatility portfolio does not beat its benchmark on a risk-adjusted basis.

Mentioned by Matthias Hanauer, one of the authors, in `this discussion <https://x.com/HanauerMatthias/status/2127759311069712846>`__: "Textbooks claim 20 to 30 stocks are enough for a diversified portfolio. Our new paper shows you need hundreds."

By David Blitz, Matthias X. Hanauer and Harald Lohre.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7771338>`__

Sector Caps in Crypto — Do They Actually Help?
----------------------------------------------

On one day, memecoins caused 74% of a -6% loss in Pedma's volatility-weighted long/short crypto portfolio, while making up over 45% of gross exposure. After that day, the author tests whether sector exposure caps improve risk-adjusted returns. Memecoins and AI have the fattest return tails of all crypto sectors.

On Hyperliquid perpetuals, a blanket 20% cap on every sector cut CAGR from 77.4% to 19.5% and Sharpe from 1.61 to 0.81, because crypto returns come largely from sector rotation. A 20% cap on short memecoin exposure only kept CAGR at 73.8%, nudged Sharpe up to 1.63 and shortened the longest drawdown from 145 to 97 days. A longer Binance spot test going back to 2017 confirmed the pattern.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/sector-caps-in-crypto-do-they-actually>`__.

How I Saved 600 Trades With 1 Simple Filter
-------------------------------------------

Pedma's best live crypto strategy holds a fixed top-20 ranking of signals, and churn at the selection boundary created a 7.7% annual cost drag with a median holding period of two days. Almost 90% of costs came from round trips within three days. 90% of exits happened only because an asset dropped out of the top ranks, and over 900 trades re-entered within three days.

The fix is a buffer band: a new candidate must have a signal at least 50% stronger than the incumbent's to replace it. This removed about 600 trades and 34% of whipsaw events and cut trading costs by around 15%, lowering the annual drag to 6.6%. The median holding period rose to three days, and returns stayed stable or slightly improved.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/how-i-saved-600-trades-with-1-simple>`__.

The Jumpiness Problem
---------------------

An exploratory study of what drives turnover in Pedma's live crypto portfolio, which was running at roughly 300x annual turnover. The author reviews the volatility-targeted position sizing formula and finds that daily changes in signal strength and in volatility forecasts are only weakly related to turnover. About 80% of traded volume comes from entering and exiting positions, and 58% of costs come from positions held for three days or less.

Holding more positions barely helped, and requiring a 50% stronger signal before replacing a position hurt PnL more than it saved. Smoothing the output signal cut total costs by 52%, from $8.7k to $4.2k, but lost more performance than it saved, which shows the jumpy signals carry real information. The open question is how to reduce churn without discarding that information, ideally by comparing expected return after costs before each trade.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-jumpiness-problem>`__.

Top Takes of Giuseppe Paleologo's Interview - Part 1
----------------------------------------------------

A summary of a podcast interview with Giuseppe Paleologo ("Gappy"), a quantitative researcher who has worked at Axioma, Citadel, Millennium and HRT. The interview covers how multi-manager funds support portfolio managers through central services: hedging, factor models, internal alpha capture and portfolio management advice.

The takeaways are:

- A drawdown can't be diagnosed without knowing the portfolio's factor exposures.
- Most PnL comes from being on the right side of bets rather than from sizing skill.
- Hedging factor risk can improve risk-adjusted performance by 10-50%.
- It's unclear whether portfolio managers should be paid for factor exposures such as momentum.
- Scaling to billions at a Sharpe ratio of 2 is harder than running a Sharpe-10 strategy that makes $50 million.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/top-takes-of-giuseppe-paleologos>`__.

Optimal Versus Naive Diversification: How Inefficient is the 1/N Portfolio Strategy?
------------------------------------------------------------------------------------

This paper by Victor DeMiguel, Lorenzo Garlappi and Raman Uppal (*The Review of Financial Studies* 22(5):1915-1953, 2009) asks whether mean-variance optimization beats the naive 1/N rule once its inputs have to be estimated. The 1/N rule puts an equal share of capital in each asset at every rebalance. The authors run 14 models out of sample on seven empirical datasets of monthly returns. The models are sample-based mean-variance, Bayesian shrinkage (Bayes-Stein and Pástor's Data-and-Model), minimum-variance, the value-weighted market, MacKinlay-Pástor, short-sale-constrained versions and mixture portfolios such as Kan-Zhou. Results are reported for 12 of them. They compare each model with 1/N on Sharpe ratio, certainty-equivalent (CEQ) return and turnover. They then derive analytically how long the estimation window must be before sample mean-variance beats 1/N, and check the extensions on simulated data.

Our summary: none of the 14 models consistently beats 1/N on Sharpe ratio, CEQ return or turnover. Estimation error wipes out the gain from optimal diversification. Most of the error comes from estimating expected returns. With weights fitted on 120 months of data, unconstrained optimizers take extreme positions: in the International dataset the sample mean-variance weight on the World index ranges from -148,195% to +116,828%. Bayesian shrinkage helps only a little. Short-sale constraints cut turnover a lot but improve Sharpe ratios only modestly. The best performers ignore expected returns and use only the covariance matrix with constraints (constrained minimum-variance and the new "g-min-c" blend of minimum-variance and 1/N). Even these beat 1/N significantly on Sharpe ratio in only one dataset. The analytical result explains why: the estimation window needed is many times longer than any real data history. For a practitioner, 1/N should be the first benchmark for any allocation layer across strategies, factors or assets. If you optimize, estimate covariances rather than means and use constraints. The authors note 1/N works well here partly because the assets are diversified portfolios, not single stocks. Optimization does better when idiosyncratic volatility is very high, when N is small and when the data history is long. Using stock characteristics (Brandt, Santa-Clara and Valkanov) was the one approach that clearly beat 1/N, with 100 size and book-to-market portfolios.

Data and code: seven datasets of monthly excess returns over the 90-day T-bill: ten S&P 500 sector portfolios plus the market (01/1981-12/2002, from Roberto Wessels); ten industry portfolios plus the market (07/1963-11/2004); eight MSCI country indices plus the World index (01/1970-07/2001); MKT/SMB/HML (07/1963-11/2004); and 20 size and book-to-market portfolios with one, three or four factor portfolios added (07/1963-11/2004). Except for the sector and MSCI data, these come from Kenneth French's website. The main tests use a rolling 120-month estimation window and monthly rebalancing. Results for a 60-month window are in a separate appendix. The simulation uses a one-factor model, N = 10, 25 or 50 assets, estimation windows of 120, 360 and 6,000 months, and 24,000 simulated months. No code is released. Implementation details and robustness checks are in a separate appendix that the authors provide on request. Most of the data is public, so the empirical tests can be reproduced.

Key metrics: all Sharpe ratios and CEQ returns are monthly. The 1/N Sharpe ratio ranges from 0.1277 (International) to 0.2240 (MKT/SMB/HML). On the S&P sectors, the in-sample mean-variance Sharpe ratio is 0.3848 but falls to 0.0794 out of sample, against 0.1876 for 1/N. On the International dataset it falls from 0.2090 to -0.0332, against 0.1277. Sample mean-variance beats 1/N only on the FF 4-factor dataset (0.1841 vs 0.1753, p = 0.45). Constrained minimum-variance reaches 0.3580 on the FF 4-factor dataset, the only dataset where it is significantly better than 1/N. Unconstrained mean-variance CEQ returns are as low as -2.7142 per month (FF 1-factor). Only two CEQ wins over 1/N are significant: constrained mean-variance (0.0090) and constrained Bayes-Stein (0.0088) against 0.0073 on FF 1-factor, with p = 0.03 and 0.05. 1/N turnover is 1.6-3.1% of wealth per month. Sample mean-variance trades 2.83 times as much on MKT/SMB/HML and 606,594 times as much on the industry dataset. At 50 bp proportional costs, the paper also gives the extra monthly return each strategy needs to match the 1/N Sharpe ratio. The analytical model is calibrated to the US stock market (tangency Sharpe ratio 0.15, 1/N Sharpe ratio 0.12). With these values, sample mean-variance needs more than 3,000 months of data to beat 1/N with 25 assets and more than 6,000 months with 50 assets. In practice 60-120 months are used. Even with a tangency Sharpe ratio of 0.40 against 0.20 for 1/N, it needs more than 200 months for 25 assets, about 600 for 50 and more than 1,200 for 100. In the simulation, mean-variance beats 1/N only with 10 assets and a 6,000-month window (0.1416 vs 0.1356). The paper reports no drawdowns, annualized returns or net-of-cost backtests. It reports Sharpe ratios with Jobson-Korkie p-values, CEQ returns, turnover and the cost-adjusted return-loss.

By Victor DeMiguel, Lorenzo Garlappi and Raman Uppal. London Business School; University of Texas at Austin; London Business School and CEPR.

`Read the paper <https://doi.org/10.1093/rfs/hhm075>`__

Honey, I Shrunk the Sample Covariance Matrix
--------------------------------------------

Olivier Ledoit and Michael Wolf argue that nobody should use the sample covariance matrix for portfolio optimization. It contains the kind of estimation error that a mean-variance optimizer is most likely to exploit, which Michaud called "error maximization". As a replacement they propose shrinkage: a weighted average δF + (1 − δ)S of the sample covariance matrix S and a highly structured target F. The paper appeared in the Journal of Portfolio Management in 2004 and as Universitat Pompeu Fabra working paper 691 (the PDF is dated June 2003). Its target is the constant correlation model. F keeps each stock's sample variance and sets every pairwise correlation to the average of all sample correlations. The shrinkage intensity δ is chosen to minimise the expected squared Frobenius distance between the shrunk estimator and the true covariance matrix. The optimal δ is roughly a constant κ divided by the number of observations T. κ = (π − ρ) / γ, where π is the total estimation noise in the sample covariance entries and ρ is the covariance between that noise and the target's own estimation error. γ measures how far the target is from the true matrix. When the sample matrix is noisy, δ goes up. When the target is badly misspecified, δ goes down. The estimate is capped at 0 and 1. The authors test the method by running a long-only, tracking-error-minimising active manager out of sample.

Our summary: this is the practitioner version of the Ledoit-Wolf shrinkage estimator, and a good first read before the more technical papers. The method is simple. It needs no factor model or vendor risk model, and it plugs into an existing optimizer without changing any other step. In the paper's test, shrinkage beats the sample covariance matrix in every scenario on both information ratio and tracking error, and it also lowers turnover. The gain is largest for bigger universes, where the sample matrix has the most error relative to the data. For a systematic portfolio builder the lesson is to never feed a raw sample covariance into an optimizer when the number of assets is large compared to the number of observations. Shrinkage toward a simple target is a cheap default that works. Two caveats apply. The test compares shrinkage only with the sample covariance matrix, not with factor models or other estimators. The alpha forecasts are also simulated by adding noise to realised returns, so the results show how much the risk model contributes, not real stock-picking skill. The constant correlation target suits a single asset class. The authors note it would not fit a mix of stocks and bonds, and crypto baskets with very uneven correlations may need a different target.

Data and code: monthly U.S. stock returns from DataStream. Value-weighted benchmarks of the N largest stocks (N = 30, 50, 100, 225 and 500) are rebuilt every month. The out-of-sample period runs from February 1983 to December 2002, which gives 239 monthly returns. Each covariance estimate uses the last T = 60 monthly returns of the current constituents. The optimizer targets a 300 bp annual expected excess return with a 10% cap on any single stock. Alpha forecasts are tuned to an ex-ante information ratio of 1.5, and every scenario is repeated 50 times. The paper says Matlab code for the estimator can be downloaded free from http://www.ledoit.net, and gives the full formulas in its appendices. In Python, PyPortfolioOpt's ``CovarianceShrinkage.ledoit_wolf(shrinkage_target="constant_correlation")`` implements this target. scikit-learn's ``LedoitWolf`` shrinks toward a scaled identity matrix instead (from the authors' 2004 "well-conditioned estimator" paper), so it is a related method, not this one.

Key metrics: these are annualised means over 50 repetitions with a 300 bp gain, sample covariance first and shrinkage second. Information ratio: 0.97 vs 1.24 (N = 30), 0.79 vs 1.14 (N = 50), 0.59 vs 0.91 (N = 100), 0.37 vs 0.54 (N = 225) and 0.20 vs 0.30 (N = 500). That is an improvement of about 28% to 54%, and the authors call a gain of about 50% typical. Tracking error, measured as the standard deviation of excess return: 2.26% vs 2.03%, 2.44% vs 1.95%, 2.93% vs 2.06%, 6.45% vs 4.97% and 8.53% vs 5.77%. That is a cut of about 10% to 32%. Mean excess return was higher with shrinkage in every case except N = 500 (1.92% vs 1.82%). Average monthly turnover fell from 0.39 to 0.33 at N = 30 and from 0.85 to 0.75 at N = 500. Information ratios fall as N grows for both estimators.

By Olivier Ledoit and Michael Wolf. Equities Division, Credit Suisse First Boston, and Department of Economics and Business, Universitat Pompeu Fabra.

`Read the paper <https://econ-papers.upf.edu/papers/691.pdf>`__

Multi-Period Trading via Convex Optimization
--------------------------------------------

A tutorial monograph by Stephen Boyd and co-authors from Stanford University, BlackRock and the Technical University of Denmark, published in Foundations and Trends in Optimization (Vol. 3, No. 1, 2017). It asks how to turn forecasts into trades when trading and holding cost money. It sets out one simple framework for single-period optimisation, which goes back to Markowitz, and for multi-period optimisation, which goes back to model predictive control. Trades come from solving convex optimisation problems. The paper does not cover forecasting itself. It treats the methods as good ways to use forecasts, however they are made.

Our summary: The model tracks dollar holdings in n assets plus a cash account. Trades happen at the start of each period, and costs are paid from cash under a self-financing condition. The transaction cost per asset is half the bid-ask spread times the trade size, plus a 3/2-power market impact term scaled by volatility and divided by the square root of volume, plus an optional linear term for asymmetry. The holding cost is mainly a borrow fee on short positions. Single-period optimisation (SPO) picks trades that maximise forecast return minus transaction cost, holding cost and a risk term. The risk term is usually a factor-model covariance, but it can also be a worst-case risk over several covariance scenarios or a penalty for forecast error. The problem has holding constraints (long-only, leverage, factor neutrality, liquidation loss) and trading constraints (turnover, a share of volume). It stays convex if every cost, risk and constraint is convex. The authors advise avoiding nonconvex rules such as minimum trade sizes or a cap on the number of names. These can be approximated by solving the convex problem twice. Multi-period optimisation (MPO) plans trades over H periods with a forecast for each period. It executes only the first trade and re-plans at the next step. This is model predictive control. MPO is useful for alpha decay, signals on different time scales, expected changes in volatility or liquidity, and the cost of unwinding positions. A terminal constraint back to the benchmark or to cash stops the plan from moving into positions that are expensive to exit. The practical lesson is that the risk, trading and holding aversion multipliers (γ_risk, γ_trade, γ_hold) are tuning knobs, not literal cost estimates. Set them by back-tests, what-if simulations and stress tests. Judge a forecast inside the full constrained, cost-aware simulation, not only by its Sharpe or information ratio.

Data and code: The examples use S&P 500 members as of December 2016 that traded throughout January 2012 to December 2016, so the sample has survivorship bias. Daily returns and volumes come from Quandl, and cash earns the Fed overnight rate. Volatility is estimated as the absolute log open-to-close move. The bid-ask spread is fixed at 5 bps and the borrow cost at 1 bp. The return forecasts are synthetic: realised returns plus noise with standard deviation of about 14%, scaled down by α = 0.024. The forecast gets the sign right about 54% of the time and has an implied information ratio of about 0.15. The risk model is a 15-factor PCA model fitted on a two-year window and re-estimated monthly. Volume and volatility forecasts are 10-day moving averages. The authors released the companion open-source Python package `cvxportfolio <https://github.com/cvxgrp/cvxportfolio>`__, built on Pandas and CVXPY. It provides return forecasts, risk models, cost models, constraints, SPO and MPO policies, and a MarketSimulator for back-tests. The code for the examples lives in its examples folder.

Key metrics: Rebalancing an equal-weight portfolio daily costs 0.07% a year in transaction costs at $100M and 0.25% at $10B, with 220.53% annual turnover. Buy-and-hold has 1.53% active risk and no trading cost. The SPO examples start at $100M with leverage capped at 3. A coarse grid of 45 back-tests showed γ_trade is critical: some values gave results too poor to plot, and values around 5 to 6 worked best. On the Pareto frontier from 410 SPO back-tests, excess return ranges from 1.33% at 0.39% excess risk to 28.16% at 19.30%. Other points on it are 8.04% at 3.20% and 18.51% at 10.44%. Most frontier points use γ_hold = 10 or 100, well above 1, even though the real borrow cost is only 1 bp. Penalising shorts this way acts as regularisation. MPO with a two-day horizon (390 back-tests) gives a frontier substantially better than SPO. The paper says this is mostly because MPO also sees tomorrow's forecast, but it shows the gap only in a chart, not in a table. Each simulated day takes about 0.25 seconds, of which about 0.15 seconds is the optimisation, so a five-year back-test takes about 5 minutes. On a 32-core machine, 410 back-tests (about half a million convex problems) take about 30 minutes. The authors warn not to read too much into the numbers because the forecasts are synthetic and the test period was entirely a bull market.

By Stephen Boyd, Enzo Busseti, Steven Diamond, Ronald N. Kahn, Kwangmoo Koh, Peter Nystrup and Jan Speth. Stanford University, BlackRock and Technical University of Denmark.

`Read the paper <https://web.stanford.edu/~boyd/papers/cvx_portfolio.html>`__

Multi-Period Portfolio Selection with Drawdown Control
------------------------------------------------------

Peter Nystrup, Stephen Boyd, Erik Lindström and Henrik Madsen (Technical University of Denmark, Stanford University and Lund University; Annals of Operations Research 282, 2019, pages 245-271) use model predictive control (MPC) to manage a multi-asset portfolio day by day and to limit its drawdowns. They ask whether a multi-period optimiser fed by regime-switching forecasts can beat static allocations while keeping the :term:`Maximum Drawdown` under a set limit. The method applies the multi-period framework of Boyd et al. (2017) to forecasts from a multivariate hidden Markov model (HMM) whose parameters change over time. Drawdown control is added by raising risk aversion as the realised drawdown grows. The approach is tested out of sample over 18 years on market indices chosen to stand in for the main liquid asset classes that institutional investors hold.

Our summary: the forecasting model is a two-state Gaussian HMM. It is estimated online with an expectation-maximisation algorithm that uses exponential forgetting, with an effective memory of 130 trading days. The covariance in each state is shrunk towards a scaled identity matrix, by 0.2 in the frequent state and 0.4 in the rare one. Each day the model forecasts the mean and covariance of returns up to 15 days ahead, as a mixture over the forecast state probabilities. These forecasts drift back to long-run values as the horizon grows. MPC then solves a convex mean-variance problem over the 15-day plan, with a linear trading penalty and a small quadratic holding penalty, and executes only the first trade. The next day the model updates and the plan is solved again. One solve takes under 0.02 seconds with CVXPY and the ECOS solver, so large backtests and hyperparameter searches are cheap. Drawdown control follows Grossman and Zhou (1993). Risk aversion is set to γ0 × Dmax / (Dmax − Dt), where Dt is the current drawdown from the high-water mark and Dmax is the drawdown limit. At a new high, risk aversion equals γ0. As the drawdown nears the limit, it rises towards infinity and pushes the portfolio into cash. It reacts only to realised drawdown and is held fixed over the planning horizon. Practical lessons from the paper: fitting the HMM states to all assets gave too many regime switches, high turnover and poor results. So the states are inferred from the developed and emerging stock indices only, while means and covariances are still estimated for every asset. A linear trading penalty of 40 basis points cut turnover well, and adding a quadratic trading penalty only delayed trades. Any γ0 of 3 or more kept drawdowns inside a 10% limit. At γ0 = 1 the limit was breached slightly. Drawdown control needs frequent rebalancing. Weekly updates cut annual turnover by more than one but gave slightly lower return, higher risk and weaker drawdown control. If the drawdown gets too close to the limit, the portfolio can get stuck in cash. The HMM can be swapped for any other return forecast. The HMM's tendency to switch states too often is the problem that Nystrup's later statistical and sparse jump models, covered in :doc:`Market Regimes <./market-regimes>`, set out to solve.

Data and code: in-sample training uses eight indices from 1990 to 1998 (2,316 daily closes), with the first two years used to initialise the model. The out-of-sample test uses ten USD total-return indices from 1997 to 2016 (5,185 daily closes): MSCI World, MSCI Emerging Markets, FTSE EPRA/NAREIT Developed Real Estate, BofA Merrill Lynch U.S. High Yield, Barclays Emerging Markets High Yield, S&P GSCI Crude Oil, LBMA Gold, Barclays U.S. Aggregate Corporate Bonds, Barclays World Inflation-Linked Bonds and Citi G7 Government Bonds (both hedged to USD). The first two years initialise the model, which leaves 18 years (1999-2016) of out-of-sample testing. Trades happen at the daily close with a 10 basis point transaction cost. Short positions pay a fee equal to the :term:`Risk-free rate` (one-month U.S. Treasury bill). Price impact and holding costs are assumed to be zero. Each asset is capped at 40% of the portfolio, and leveraged versions may go up to 2x. All results are in excess of the risk-free rate, and risk figures are adjusted for autocorrelation. No code is released. The paper names only CVXPY and ECOS as tools, and says the weekly-rebalancing results are available on request.

Key metrics: out-of-sample results with γ0 = 5 and annual figures. The long-only MPC portfolio had 10% excess return, 11% excess volatility, a :term:`Sharpe` ratio of 0.97, 19% maximum drawdown, a :term:`Calmar ratio` of 0.56 and annual turnover of 2.93. The leveraged long-only portfolio had 13%, 12%, 1.01, 19%, 0.65 and 3.22. The leveraged long-only portfolio with a 10% drawdown limit had 11%, 11%, 1.00, 10%, 1.07 and 3.24. The long-short portfolio had 12%, 12%, 1.01, 23%, 0.54 and 6.75. A fixed mix rebalanced monthly to the long-only portfolio's average weights had 6%, 12%, 0.51, 38%, 0.16 and 0.16. A monthly rebalanced equal-weight (1/n) portfolio had 6%, 11%, 0.52, 37%, 0.16 and 0.16. The long-only MPC portfolio beat the fixed mix by 445 basis points a year. For comparison, developed-market stocks alone returned 4.2% excess at 18% volatility, with a Sharpe ratio of 0.24 and a 57% maximum drawdown. The dynamic efficient frontiers lie above a static "no-regret" frontier that was built with hindsight. With leverage and shorting allowed, the dynamic approach cut maximum drawdown by 0.25 at the same excess return. The paper does not report a 60/40 or a single-period optimiser benchmark.

By Peter Nystrup (Technical University of Denmark and ANNOX), Stephen Boyd (Stanford University), Erik Lindström (Lund University) and Henrik Madsen (Technical University of Denmark).

`Read the paper <https://web.stanford.edu/~boyd/papers/multiperiod_portfolio_drawdown.html>`__

Integrated Prediction and Multi-period Portfolio Optimization
-------------------------------------------------------------

A 2025 arXiv paper by Yuxuan Linghu, Zhiyuan Liu and Qi Deng. The version read here is v4, dated November 2026. The usual pipeline trains a return forecaster to minimise prediction error and then passes its forecasts to a separate portfolio optimiser. The paper asks whether the forecaster should be trained on the quality of the portfolio decisions it leads to. It proposes IPMO (Integrated Prediction and Multi-period Portfolio Optimization). The forecasts set the inputs of a multi-period mean-variance problem with a turnover penalty, and the forecaster is trained on the realised mean-variance loss of the resulting allocations.

Our summary: The authors compare classic predict-then-optimise against decision-focused (end-to-end) learning. They use a model predictive control setup. Each day a neural network forecasts returns for the next H periods. A long-only, fully invested optimiser plans a path of weights over that horizon, and only the first step is traded. The optimiser includes a smoothed L1 turnover penalty, so trading costs affect training and not just the backtest. The main technical contribution is MDFP (mirror-descent fixed-point differentiation). It computes gradients through the optimiser by differentiating a single mirror-descent step at the solution, using a truncated Neumann series. This avoids factorising the large KKT systems that OptNet, CvxpyLayer and BPQP rely on. The forward pass is still solved with MOSEK. Two predictors are tested: a simple per-asset linear model (RLinear) and a CNN-LSTM. In both cases IPMO gives higher full-period net returns and Sharpe ratios and lower turnover than the same predictor trained on forecast error. Its forecasts have higher mean squared error, so it gives up forecast accuracy for better decisions. Sharpe ratios rise with planning horizon and peak at H = 50 days. They are lowest at H = 1, which is the single-period case. Caveats: the gains do not hold in every regime. In 2022 the two-stage CNN-LSTM did better on return, Sharpe, volatility and drawdown. Over the full ETF test period, CNN-LSTM IPMO also had higher volatility and drawdown than its two-stage version. The CNN-LSTM portfolios are very concentrated and often hold a single asset for long stretches. Hyperparameters, including the horizon, were tuned on the in-sample period using Sharpe and turnover. The gradient also drops the dependence on the previous day's allocation. MDFP only covers the long-only simplex constraint, and the only inputs are historical returns.

Data and code: The main experiment uses daily returns of seven ETFs (VTI, IWM, AGG, LQD, MUB, DBC, GLD) from 2011 to 2024. 2011-2018 is used for tuning and 2019-2024 is the out-of-sample test. Models use 120 days of past returns, are retrained every 20 days on a 250-day window, and rebalance daily. Covariance comes from a 20-day EWMA. Transaction costs are 2 bps one-way. A second experiment uses a changing universe of the 100 largest US stocks from CRSP, reselected every four weeks. It rebalances weekly and charges 20 bps one-way costs, with the same 2011-2018 / 2019-2024 split. Baselines are equal weight (1/N) and a 120-day sample-mean mean-variance portfolio. The paper does not link to any code or replication package.

Key metrics: Seven ETFs, out of sample, net of costs. CNN-LSTM IPMO: 25.58% annualised return, 19.20% volatility, :term:`Sharpe` 1.33, maximum drawdown 22.71%, turnover 0.074. Two-stage CNN-LSTM: 19.43%, 15.66%, 1.24, 18.93% and 0.086. RLinear IPMO: 15.36%, 14.63%, 1.05, 16.68% and 0.554. Two-stage RLinear: 13.63%, 19.19%, 0.71, 31.05% and 0.735. Equal weight: 7.02% return, Sharpe 0.70. Mean-variance: 13.92% return, Sharpe 0.73. Out of sample, costs reduced annual return by 0.33 versus 0.42 percentage points for IPMO versus two-stage CNN-LSTM, and by 2.79 versus 3.67 points for RLinear. Across 100 random training seeds, the mean net return was 25.08% versus 19.37% for CNN-LSTM and 14.96% versus 13.09% for RLinear. A block-bootstrap 95% interval for the Sharpe gain is 0.22 to 0.45 for CNN-LSTM and 0.06 to 0.26 for RLinear. In the first half of 2020, CNN-LSTM IPMO returned 70.93% annualised (Sharpe 2.23) against 9.66% (Sharpe 0.56) for two-stage. In 2022 the two-stage model won: 20.00% (Sharpe 0.97) against 15.24% (Sharpe 0.59). In the 100-stock test, out of sample and net of costs, CNN-LSTM IPMO returned 64.34% with 47.87% volatility, Sharpe 1.34, 42.73% maximum drawdown and 0.40 average weekly turnover. Two-stage CNN-LSTM: 55.56%, 48.17%, 1.15, 55.59% and 0.78. RLinear IPMO had Sharpe 1.02 against 0.61 for two-stage, about the same as mean-variance (1.01). Equal weight returned 16.13% with Sharpe 0.82. On speed: with 100 assets and H = 150, MDFP took 18.19 s per epoch against 48.82 s for BPQP. At H = 30, CvxpyLayer took 442.71 s per epoch, 108.4 times MDFP's runtime.

By Yuxuan Linghu, Zhiyuan Liu and Qi Deng. Georgia Institute of Technology, The University of Chicago and Shanghai Jiao Tong University.

`Read the paper <https://arxiv.org/abs/2512.11273>`__

Machine Learning and the Implementable Efficient Frontier
---------------------------------------------------------

Theis Ingerslev Jensen, Bryan Kelly, Semyon Malamud and Lasse Heje Pedersen (The Review of Financial Studies 39(10):3035-3078, 2026; first circulated in 2022 as Swiss Finance Institute Research Paper 22-63) ask how machine-learning return forecasts should be turned into portfolios when trading is costly. They propose judging a strategy by its "implementable efficient frontier": the risk and expected return it can reach after trading costs. The model generalises the Gârleanu-Pedersen dynamic trading framework in three ways. Expected returns can be any nonlinear function of stock characteristics. The model works with stationary returns instead of price changes. Estimation is built into the optimisation. Trading costs are quadratic market impact, so a large investor's own trades move prices. The optimal policy trades part of the way from the current holdings toward an "aim portfolio". The authors learn this aim portfolio directly with random Fourier features and ridge regression, and the objective is realised utility after trading costs, not forecast error. They call this method Portfolio-ML.

Our summary: the paper is a practical link between machine-learning stock selection and cost-aware portfolio construction. Its main point is that the usual two-step approach, which forecasts gross returns and then optimises, leans on short-lived, small-cap signals such as short-term reversal. These signals cannot be traded at scale. Out of sample, an ML-based Markowitz portfolio has a gross Sharpe ratio of 2.00, but turnover is so high that net returns are strongly negative. A long-short decile sort on ML forecasts also loses money after costs. Adding a static cost penalty (Static-ML) gives a positive net :term:`Sharpe` ratio but negative utility, because the portfolio takes much more risk out of sample than it expects. These benchmarks only become competitive after an extra layer of tuning that rescales expected returns, the covariance matrix and trading costs (Multiperiod-ML* and Static-ML*). Portfolio-ML still beats them, with roughly 20% higher net Sharpe and 60% higher utility. It does this with lower turnover and one tuning layer instead of two. The authors also propose "economic feature importance": the drop in realised utility when a theme of characteristics is randomly shuffled. Net of costs, value, quality and momentum matter most for a large investor. Short-term reversal and low-risk signals, which dominate the frictionless portfolio, add little. Persistence explains much of this: book-to-market has a monthly autocorrelation of 0.94 and quality features about 0.93, while the short-term reversal factor is at −0.04. The frontier also depends on fund size. Larger investors face a lower frontier, because they must trade more slowly and favour liquid names. For a systematic trader the lessons are to put trading costs and signal persistence into the training objective, to check that the portfolio is scaled sensibly out of sample, and to rank signals by their net value to the portfolio, not by their predictive power. The authors warn that fees and other real-world frictions would lower these results. They also note that early-sample investors lacked the computing power and ML methods used here.

Data and code: US common stocks (CRSP share codes 10-12) on NYSE, AMEX and NASDAQ above the NYSE median market cap, which was the largest 1,204 stocks at the end of 2020. Returns and 115 characteristics come from the Jensen-Kelly-Pedersen global factor dataset (CRSP and Compustat). Each characteristic is rank-mapped to [0, 1] each month, and missing values are set to 0.5. The sample runs from 1952 to 2020. Hyperparameter validation backtests start in 1971, and the out-of-sample backtest runs from 1981 to 2020 with monthly rebalancing. Market impact is calibrated to Frazzini, Israel and Moskowitz (2018): trading 1% of a stock's daily dollar volume moves the price by 0.1%, so Λ = 0.2 / expected daily dollar volume (the six-month average). The covariance matrix is a Barra-style model with 13 cluster-characteristic factors. Factor correlations and variances use exponential weights with half-lives of 378 and 126 days. The baseline investor has relative risk aversion 10, and wealth grows with the market to $10 billion by 2020. R code is public at `GitHub <https://github.com/theisij/ml-and-the-implementable-efficient-frontier>`__. It needs WRDS data (JKP characteristics, and Markit short fees for one script) and a SLURM computing cluster. We read the February 2023 working-paper version. The published version may report slightly different figures.

Key metrics: out of sample, 1981-2020, $10B investor, γ = 10, annualised except turnover and leverage (Table 2). Portfolio-ML: excess return 0.20, volatility 0.14, gross Sharpe 1.43, trading cost 0.008, net Sharpe 1.38, utility 0.095, monthly turnover 0.32, leverage 3.60. Multiperiod-ML*: net Sharpe 1.16, utility 0.060, turnover 0.40. Static-ML*: net Sharpe 1.11, utility 0.060, turnover 0.61. Static-ML with one tuning layer: net Sharpe 0.94 but utility −0.106. Multiperiod-ML with one layer: net Sharpe 0.41, utility −0.437. Portfolio sort: trading cost 1.972, net Sharpe −11.87. Markowitz-ML: gross Sharpe 2.00, monthly turnover 56.33, leverage 53.15. The Bayesian probability that Portfolio-ML has higher average utility is 95% against Multiperiod-ML* and 96% against Static-ML*. Portfolio-ML's gross-return correlation with Markowitz-ML is only 0.17. On the frontier, a $10B investor with γ = 10 earns a 19% net excess return at 14% volatility. At $1B, the same volatility gives about 22%.

By Theis Ingerslev Jensen (Copenhagen Business School), Bryan Kelly (Yale School of Management, AQR Capital Management and NBER), Semyon Malamud (Swiss Finance Institute, EPFL and CEPR) and Lasse Heje Pedersen (AQR Capital Management, Copenhagen Business School and CEPR).

`Read the paper <https://doi.org/10.1093/rfs/hhag022>`__

A Transaction-Cost Perspective on the Multitude of Firm Characteristics
------------------------------------------------------------------------

Victor DeMiguel, Alberto Martín-Utrera, Francisco J. Nogales and Raman Uppal (The Review of Financial Studies 33(5):2180-2222, 2020) ask how transaction costs change the number of firm characteristics that matter jointly for an investor's optimal portfolio. Earlier work, such as Novy-Marx and Velikov (2016), tested characteristics one at a time and found that costs reduce the number that survive. This paper tests them all together. It extends the parametric portfolios of Brandt, Santa-Clara and Valkanov (2009) to a mean-variance investor who tilts a value-weighted benchmark toward long-short characteristic portfolios and pays proportional transaction costs. A lasso constraint makes the problem tractable with 51 characteristics. Significance comes from a two-stage "screen-and-clean" test. Lasso with five-fold cross-validation first removes characteristics. A 1,000-sample bootstrap of the unregularised portfolio then tests the ones that remain.

Our summary: the key idea is "trading diversification". Different characteristic portfolios trade the same stocks, so their rebalancing trades often cancel. If momentum wants to buy $3,000 of a stock and value wants to sell $2,000, the combined portfolio buys only $1,000. The authors show that the turnover of an equally weighted mix of K characteristics is about 1/√K of their turnover when traded separately. In the data, turnover falls by 72%. Without costs, a small set is jointly significant. Five characteristics pass at the 5% level: earnings surprise, return volatility, asset growth, one-month return and gross profitability. Beta passes at 10%, giving the "six" in the abstract. With costs, the number significant at 5% rises to 15. Combining characteristics cuts the marginal trading cost of each by about 65% on average. Short-term reversal is the clearest case. It is expensive on its own but stays significant when traded together with the others. The result holds with quadratic costs, with costs estimated from daily prices, and with 100 characteristics. Out of sample, a regularised portfolio using all 51 characteristics, net of costs, has a :term:`Sharpe` ratio about twice that of a size/value/momentum portfolio and 25% higher than a size/value/investment/profitability portfolio. Its alpha of about 1% a month survives the FFC, FF5 and HXZ factor models. For a quant trader the lesson is to combine many signals into one portfolio and judge each signal by its marginal cost inside that combined book. A signal that looks too expensive alone can still be worth trading as part of the whole. The out-of-sample portfolios were rescaled to about 100% monthly turnover because the unscaled versions traded too much for an institution. The cost model is a stylised function of firm size and time, not real trading data.

Data and code: US stocks on NYSE, AMEX and NASDAQ from CRSP, Compustat and I/B/E/S, January 1980 to December 2014. The paper starts from the 100 characteristics of Green, Hand and Zhang (2017) and keeps 51 with good coverage. Firms below the 20th percentile of market capitalisation and firms with negative book-to-market are removed. That leaves 17,930 firms, with 3,071 on average in any month. Characteristics are winsorised and standardised cross-sectionally. Proportional costs follow Brandt et al. (2009). They fall with firm size and over time: about 180 bp for the smallest and 100 bp for the largest firms in the 1980s, and about 60 bp and 35 bp after 2002. Significance tests use May 1988 to December 2014 (319 months), with risk aversion γ = 5 and a value-weighted benchmark. The out-of-sample test uses a 100-month rolling window and re-estimates parameters each January. The paper and the LBS repository copy (the accepted manuscript dated January 8, 2019) do not link to code. An internet appendix contains the robustness checks.

Key metrics: average monthly turnover is 24.09% for a characteristic traded alone and 6.71% for an equally weighted combination of all 51, a 72.15% reduction. The average correlation between rebalancing trades across characteristics is 5.47%. Characteristics significant at 5% rise from 5 without costs to 15 with proportional costs (Table 4). Robustness checks give 5 to 14 with costs estimated from daily prices, 5 to 19 with quadratic costs, and 7 to 15 with 100 characteristics. One at a time, 21 characteristics are significant without costs and 14 with costs. The marginal trading cost of short-term reversal is 0.00857 alone and 0.00211 inside the optimal portfolio. Out-of-sample results, net of costs (Table 5), give monthly turnover, annualised mean, standard deviation and Sharpe ratio. Value-weighted: 0.050, 8.5%, 15.0%, 0.567. 1/N: 0.134, 8.5%, 17.7%, 0.482. Size/value/momentum: 0.754, 14.5%, 21.5%, 0.675. Size/value/investment/profitability: 0.963, 23.6%, 22.0%, 1.072. Regularised with 51 characteristics: 0.979, 24.1%, 17.8%, 1.356. The Sharpe differences are significant at 1% and 5%. Monthly alphas of the regularised portfolio are 1.15% (t = 4.12) for FFC, 1.02% (t = 3.59) for FF5 and 0.95% (t = 2.89) for HXZ. The cost-adjusted generalised alpha is 1.32% (t = 5.56) against the size/value/momentum portfolio and 0.90% (t = 4.21) against the size/value/investment/profitability portfolio.

By Victor DeMiguel (London Business School), Alberto Martín-Utrera (Lancaster University Management School), Francisco J. Nogales (Universidad Carlos III de Madrid) and Raman Uppal (EDHEC Business School and CEPR).

`Read the paper <https://doi.org/10.1093/rfs/hhz085>`__

Integrating Prediction in Mean-Variance Portfolio Optimization
--------------------------------------------------------------

Andrew Butler and Roy H. Kwon (University of Toronto; Quantitative Finance 23(3):429-452, 2023; arXiv 2102.09287) study "integrated prediction and optimisation" (IPO) for mean-variance portfolios. Normally a regression model is fitted to minimise forecast error, and its forecasts are then plugged into the optimiser. Here the regression coefficients are chosen to minimise the realised mean-variance cost of the portfolios the forecasts produce. Each asset's expected return is a linear function of its own features. Covariances come from an exponentially weighted moving average and are not learned. When the portfolio problem is unconstrained or has only linear equality constraints, the authors show that the integrated problem is a convex quadratic program with a closed-form solution. With inequality constraints there is no closed form. The standard approach then puts the optimiser inside a neural network as a differentiable quadratic-programming layer (OptNet-style) and trains it by gradient descent. The authors call this IPO-GRAD.

Our summary: the paper is a clear, small-scale introduction to decision-focused learning for portfolios. Its main practical result is that, for linear models, the integrated coefficients have a closed form. This form explicitly minimises tracking error to the ex-post optimal mean-variance portfolio. The authors also give conditions under which the coefficients are unbiased, along with their variance. In simulations, IPO has lower out-of-sample cost than OLS even when the true model is linear. The gain grows as covariance estimation error grows, because IPO takes the error in the covariance estimate into account. The closed form is roughly 10x to 1000x faster than IPO-GRAD. With box constraints, a heuristic works well: fit the closed form with the inequality constraints dropped, then enforce them when trading. It matches or beats IPO-GRAD except when constraints are very tight. IPO-GRAD tends to overfit, with lower in-sample but more variable out-of-sample costs. On 24 commodity futures with trend and carry signals, IPO roughly halves out-of-sample mean-variance cost and about doubles the Sharpe ratio compared with OLS. It also has lower volatility and drawdowns. Many IPO trend coefficients differ from the OLS ones in size and sometimes in sign. The authors call these experiments a proof of concept. All results are before trading costs, and the model is single-period with no turnover penalty. Single-asset coefficients are mostly not statistically significant. The library's "Integrated Prediction and Multi-period Portfolio Optimization" (Linghu et al.) extends the same idea to a multi-period, cost-aware, long-only setting with neural-network predictors.

Data and code: daily roll-adjusted prices for 24 commodity futures (energy, metals, grains, livestock and softs) from Commodity Systems Inc., March 1986 to December 2020. Initial fitting uses March 1986 to December 1999. The out-of-sample walk-forward test runs from January 2000 to December 2020, and coefficients are refitted every two years on all data so far. The features are 252-day trend and carry, the latter measured as the percent price difference between the two nearest contracts. Covariance is an EWMA with decay 0.94. Risk aversion δ = 50 is set to give 10-20% annualised volatility. Weights are formed at day i's close and executed at the next close. Constrained cases are market-neutral (weights sum to zero), and the inequality cases add a ±12.5% per-market box. Performance is in excess of the risk-free rate and before trading costs. Consistency is measured with 1,000 bootstrap samples of 252 days and a "dominance ratio", the share of samples in which IPO has the lower cost. The software is written in R 4.0.0 with torch 0.2.0. The paper links no code, and we found no public repository. The data is commercial (CSI).

Key metrics: out of sample, 2000-2020, gross of costs, IPO versus OLS. Unconstrained with trend only (Table 5): annual return 10.26% vs 6.44%, :term:`Sharpe` 0.7593 vs 0.3735, volatility 13.52% vs 17.25%, average drawdown −2.75% vs −4.26%, mean-variance cost 0.3544 vs 0.6792. IPO has the lower mean-variance cost in 97% of bootstrap samples and the higher Sharpe ratio in 68%. Unconstrained with trend and carry (Table 7): 14.16% vs 10.34%, Sharpe 0.8835 vs 0.4477, volatility 16.03% vs 23.10%, cost 0.5004 vs 1.2308, dominance 99% and 65%. Market-neutral with trend only: Sharpe 0.7665 vs 0.3803. Market-neutral with trend and carry: 0.8851 vs 0.4784. Market-neutral with box constraints and trend only (Table 6): return 3.24% vs 1.81%, Sharpe 0.6310 vs 0.3421, cost 0.0335 vs 0.0520, dominance 67% and 60%. With box constraints and both signals (Table 10): Sharpe 0.7937 vs 0.6488. Fitting time for 250 simulated assets, unconstrained: OLS 2.89 s, closed-form IPO 17.96 s, IPO-GRAD 123.98 s. With inequality constraints and 10 assets, IPO takes 0.023 s and IPO-GRAD 14.389 s.

By Andrew Butler and Roy H. Kwon, Department of Mechanical and Industrial Engineering, University of Toronto.

`Read the paper <https://doi.org/10.1080/14697688.2022.2162432>`__

End-to-End Risk Budgeting Portfolio Optimization with Neural Networks
---------------------------------------------------------------------

A. Sinem Uysal, Xiaoyue Li and John M. Mulvey (Princeton University; Annals of Operations Research 339, 2024, pages 397-426; arXiv preprint 2021) ask whether a portfolio should be learned end to end, from raw features straight to weights, instead of estimating parameters first and optimising second. They compare two designs. In the model-free design a small neural network outputs the weights directly. In the model-based design the network outputs a risk budget for each asset, and a differentiable convex optimisation layer turns that budget into long-only weights, so that each asset's share of portfolio volatility matches its budget. The network is trained to maximise a portfolio metric such as the Sharpe ratio or cumulative return, with no return forecasts as an intermediate step. The authors also add stochastic gates that can drop assets with poor recent drift, because risk parity tends to over-allocate to low-volatility assets with low returns.

Our summary: the risk budgeting layer uses the convex log-barrier form of the problem (minimise portfolio volatility subject to a weighted sum of log weights), solved with CvxpyLayers in PyTorch. Gradients pass through it via the KKT conditions. Inputs are the past 5 daily returns and the 10, 20 and 30-day average returns and volatilities of each asset. A single hidden layer of 32 neurons feeds a softmax that produces the risk budgets. The covariance is a plain 30-day sample estimate. The network is retrained every 25 days on the previous 150 days. On simulated data and on real ETFs, the model-based network is much more stable than the model-free one. The model-free network overfits and ends up roughly where an unstructured network would. Training on the Sharpe ratio works better than training on cumulative return. The learned budgets let the portfolio track nominal risk parity in calm markets and move away from it in stress. In the June 2013 bond sell-off it held more municipal bonds and fewer corporate and Treasury bonds. After March 2020 it moved from municipal bonds into gold. The practical idea is to keep a robust risk-based allocation rule and learn only its few inputs, which is easier to trust than a black-box weight generator.

Caveats: the universe is just seven ETFs, and the test period is four and a half years. No transaction costs are modelled, although the authors note the learned portfolio switches allocations more often than risk parity. Results depend on the hyperparameters. Across the learning rate and step grid, validation-set Sharpe ratios range from −0.68 to 0.99. The gated version raises return and Sharpe ratio but also raises :term:`Maximum Drawdown` compared with the ungated network. In the planted low-volatility asset test, a naive top-4 risk parity filter gets a higher Sharpe ratio than the gated network. These numbers come from the 2021 arXiv version and may differ from the journal version.

Data and code: daily returns of seven ETFs (VTI, IWM, AGG, LQD, MUB, DBC, GLD) from 2011 to June 2021. 2011-2014 is used for training and 2015-2016 for validation in hyperparameter search. 2017 to June 2021 is out of sample. Benchmarks are nominal risk parity with the same 30-day covariance and an equal-weight (1/N) fixed mix. The simulation study draws i.i.d. multivariate normal returns calibrated to the same ETFs, using 100 random seeds. A second test adds a fake asset with a daily mean of −0.05% and a daily volatility of 0.05%. Long-only, no leverage, no weight limits and no costs. Tools are PyTorch 1.8.1 and CvxpyLayers 0.1.4. No code is released.

Key metrics: out-of-sample results for 2017 to June 2021, annualised. The Sharpe-trained model-based network had a 9.80% return, 7.30% volatility, a :term:`Sharpe` ratio of 1.16, a 9.49% maximum drawdown and return over average drawdown of 5.89. Nominal risk parity had 6.09%, 6.04%, 0.79, 13.62% and 3.30. Equal weight had 9.43%, 9.70%, 0.83, 20.65% and 3.86. The model-free network trained on Sharpe had 5.08%, 11.94%, 0.32, 22.26% and 0.70. The return-trained model-based network had a Sharpe ratio of 0.58. The gated network with asset filtering had a 12.33% return, 8.84% volatility, a Sharpe ratio of 1.24, a 15.07% maximum drawdown and return over average drawdown of 4.80. Risk parity on the top 4 assets by 30-day return had a 10.49% return, a Sharpe ratio of 1.19 and a 12.92% maximum drawdown. In sample (2011-2016) the Sharpe ratios were 1.11 for the network, 0.62 for risk parity and 0.41 for equal weight. In March 2020 the network fell 9.5%, risk parity 13.6% and equal weight about 20%. For 2020 as a whole the network returned 18% and risk parity 7%. From July 2014 to July 2015 the network returned 7.55% a year, against −1.52% for risk parity and −4.34% for equal weight. When the fake low-volatility, losing asset was added, risk parity returned −4.65%. The gated network returned 12.05% with a Sharpe ratio of 0.89, and top-4 risk parity had a Sharpe ratio of 1.12. In simulation, the model-based network averaged 18.98 return over average drawdown, against 7.88 for model-free and 16.90 for risk parity, and it beat risk parity on Sharpe in 60 of 100 seeds.

By A. Sinem Uysal, Xiaoyue Li and John M. Mulvey. Department of Operations Research and Financial Engineering, Princeton University.

`Read the paper <https://doi.org/10.1007/s10479-023-05539-4>`__

Deep Learning for Portfolio Optimization
----------------------------------------

Zihao Zhang, Stefan Zohren and Stephen Roberts (Oxford-Man Institute of Quantitative Finance, University of Oxford; The Journal of Financial Data Science 2(4), 2020, pages 8-20; arXiv 2005.13665) skip the usual forecast-then-optimise pipeline. A neural network outputs long-only portfolio weights directly, through a softmax, and is trained by gradient ascent on the realised Sharpe ratio of the portfolio over the training period. This is supervised end-to-end learning, not reinforcement learning. The idea goes back to Moody and Saffell's direct reinforcement for single assets. The authors apply it to a four-asset portfolio of index instruments: US total stock market (VTI), US aggregate bonds (AGG), commodities (DBC) and the VIX volatility index. The model is compared with fixed-mix allocations, mean-variance, maximum diversification and a diversity-weighted portfolio from stochastic portfolio theory.

Our summary: after testing fully connected, convolutional and LSTM networks, the authors pick a single LSTM layer with 64 units. Fully connected networks overfit and convolutional networks underfit. The inputs are the past 50 daily close prices and returns of the four assets, 400 features in total. The model is retrained every two years on all data up to that point, with 10% held out for validation, Adam, mini-batches of 64 and about 100 epochs. In testing, each asset's position is scaled to a 10% volatility target using a 50-day exponentially weighted volatility estimate, and a proportional cost is charged on changes in the scaled positions. The model ("DLS") has the best Sharpe and Sortino ratios with and without volatility scaling and at both cost levels. In the February-March 2020 COVID crash it had already moved almost entirely into bonds after a small stock dip in early February. Volatility scaling then cut the bond position when bonds also sold off in mid-March. Sensitivity analysis shows the most recent few days of inputs dominate the decisions.

For a systematic trader, this is a compact template for a Sharpe-loss allocator over a handful of liquid, low-correlation instruments, such as a small crypto basket plus stablecoin yield. Caveats: the edge shrinks with costs. The model rebalances daily, and moving from 1 to 10 basis points cuts its Sharpe from 1.962 to 1.403, about level with annually rebalanced fixed mixes, which barely change. Much of the gain over the unscaled results comes from per-asset volatility scaling itself. That scaling alone lifts the 25/25/25/25 fixed mix from a Sharpe of 0.929 to 1.526. The VIX index cannot be held directly, and the paper does not explain how the VIX "ETF" returns are produced. VIX futures-based products lose value to contango roll costs that spot VIX does not have, so any allocation with a large VIX weight may be overstated (our observation). There is a single test path with four assets, no seeds and no significance tests, and no code is released.

Data and code: daily data from 2006 to 2020 for VTI, AGG, DBC and VIX. The test period runs from 2011 to the end of April 2020. The fixed-mix baselines are 25/25/25/25, 50/10/20/20, 10/50/20/20 and 40/40/10/10 (stocks, bonds, commodities, volatility), rebalanced annually. Mean-variance (maximum Sharpe) and maximum diversification use 50-day rolling estimates and are rebalanced daily. Costs are 0.01% (1 bp) in the main test and 0.1% in the stress test. The data source is not named beyond thanks to the Oxford-Man Institute for data access, and no code is linked.

Key metrics: annualised test results for 2011 to April 2020. Without volatility scaling, at 1 bp costs, DLS had a return of 31.3%, volatility of 16.8%, a :term:`Sharpe` ratio of 1.858, a Sortino of 3.135 and an MDD of 10.2%. The best fixed mix, 40/40/10/10, had 15.2%, 12.3%, 1.228 and 8.1%. Mean-variance had a Sharpe of 0.759, maximum diversification 0.882 and the diversity-weighted portfolio 0.493. With a 10% volatility target at 1 bp, DLS had a return of 20.6%, volatility of 10.5%, a Sharpe of 1.962, a Sortino of 3.322, a :term:`Maximum Drawdown` of 12.3% and 55.9% positive days. Fixed mix 40/40/10/10 had 16.4%, a Sharpe of 1.579 and an MDD of 11.2%. Fixed mix 25/25/25/25 had a Sharpe of 1.526, maximum diversification 1.484, mean-variance 1.120 and the diversity-weighted portfolio 0.818. With the 10% target at 10 bp, DLS had a return of 14.8%, a Sharpe of 1.403, a Sortino of 2.327 and an MDD of 12.5%. Fixed mixes 40/40/10/10 and 25/25/25/25 had Sharpe ratios of 1.299 and 1.274, maximum diversification 0.899 and mean-variance 0.191. The diversity-weighted portfolio fell to −0.753 with a 62.7% MDD.

By Zihao Zhang, Stefan Zohren and Stephen Roberts, Oxford-Man Institute of Quantitative Finance, University of Oxford.

`Read the paper <https://doi.org/10.3905/jfds.2020.1.042>`__

What a 3 Sharpe Crypto Book Looks Like: Combining Strategies From a 200-Strategy Research List
----------------------------------------------------------------------------------------------

MAXPAIN (@Mangyek0), a discretionary-turned-systematic crypto trader, shares a backtest of a combined strategy book that he says reaches a :term:`Sharpe` ratio of about 3. He took his live "Book A", itself a blend of four crypto strategies, added the live strategy #52 BTC Monday, and then picked four more strategies from his research list. The equity chart runs from 2022 to 5 July 2026 on a log scale. $100 in the combined book grows to $1,180.3, against $570.2 for Book A alone. That is roughly 73% and 47% a year respectively (our arithmetic from the chart labels). The drawdown panel shows daily and 15-minute intraday drawdowns. The deepest dips reach roughly −12% (read from the chart), compared with Book A's own −16.3% maximum drawdown and −32.4% intraday drawdown in his summary table. The chart legend labels the combined line "20-Strat", which does not match the 4 + 1 + 4 count in the tweet. Neither post explains the difference.

The strategy list comes from a quoted post on his research process. Since late 2025 he has researched over 200 strategies. In his "pre-Carver era" he judged strategies by Monte Carlo percentiles, :term:`Calmar ratio`, t-statistics of the edge, :term:`in-sample <In-sample testing>` and :term:`out-of-sample <Out-of-sample testing>` splits and :term:`walk-forward analysis`, following Kevin Davey's Strategy Factory. He dropped them because they depend heavily on the number of trades, and low-frequency strategies such as calendar effects never produced stable numbers. After reading Robert Carver's *Advanced Futures Trading Strategies* he simplified the process to three checks: the equity curve, Sharpe ratio and drawdown including mark-to-market intraday drawdown; performance by season and :term:`market regime`; and :term:`turnover`. Development data ran from 2020 to 2025, with the first half of 2026 held out. Many strategies looked excellent in development and failed out of sample. He traced this to the unusually strong 2020-2021 bull market and moved the development window to 2022-2025. Every strategy also gets a parameter plateau test before it is marked pass, shelved, parked or rejected. In the replies he confirms that backtests and live trading run on the same engine and code. He says strategy names are internal labels that do not describe the logic.

The quoted post carries a 33-row summary table for 2020-01-01 to 2026-06-30. A reply under it carries the full master list of 71 strategies over three images, covering all 33 under internal keys. The master list does not state its period. For each strategy it gives the status, the trading universe, Sharpe before and after costs, CAGR, maximum and intraday drawdown, the number of trades, and two cost columns. In every row we checked, net Sharpe equals Sharpe before costs plus ``fee_sr`` plus ``fund_sr``. So ``fee_sr`` is the Sharpe lost to trading fees and ``fund_sr`` is the Sharpe gained or lost from perpetual funding payments (our reading). Statuses run from LIVE and PAPER through PASS, PARKED and SHELVED to ARCHIVED, RETIRED, CLOSED and "dead (lab)". Some carry a reviewer's note, such as "Akash: rejected" or "Gemini". HL refers to Hyperliquid, where Book A went live on 7 December 2026, the same day Drop 8, Hare, Tortoise and L/S Model C were retired. The two tables do not always agree. Drop 8 has a Sharpe of 2.29 in the summary table and 1.61 in the master list, and Coinbase close fade has 0.57 and −1.90. The difference probably comes from a different test period or cost model, which neither post states.

The tweets do not explain the strategies, so the one-line descriptions below are our guesses from the names, universes and reported numbers, not the author's specifications. Each item gives the master-list key, the summary-table name in parentheses where the two differ, then the status, universe and net Sharpe from the master list.

- **ref_book_a** (Book A_Crypto4; live on Hyperliquid; Binance top 25 + BTC in 4 sleeves; Sharpe 1.99): the author's reference live book, four strategy sleeves trading the 25 largest Binance coins plus Bitcoin.
- **s80_drop8** (#80 Drop 8; retired; 18 hand-picked coins; 1.61): a dip-buying :term:`mean reversion` trade that buys a coin after a drop of about 8% and expects a rebound.
- **s91_velbot** (#91 v2 Velbot; live on prop capital as a Book A sleeve; BTC ETH SOL; 1.51): probably a short-horizon velocity bot that trades the speed of price moves in the three largest liquid coins.
- **zh_s3b_** (paper trading approved; 18 hand-picked coins; 1.37): unclear from the name; probably variant "b" of strategy 3 in the "zh" research batch, whose original, zh_s3_snapback, was closed, so possibly a reworked snapback trade.
- **s52_btc** (#52 BTC Monday; live at 0.25x weight in Book A; BTC; 1.27): a calendar trade that holds Bitcoin over Mondays, probably to capture the day-of-week effect around the reopening of traditional markets.
- **zp_wick_catcher** (untagged; Binance daily top 30; 1.16): probably rests limit orders far below the market to catch liquidation wicks and sells the bounce, which fits its −75% intraday drawdown.
- **s32_weekend_AB** (#32 Weekend AB Fade; parked; Binance top 50 alts versus BTC as a pair; 1.06): a weekend pair trade that fades altcoin moves against Bitcoin, with A and B probably marking two weekend reference times.
- **s71_barbell** (#71 4D Barbell; parked; BTC; 1.05): unclear from the name; possibly a four-day Bitcoin trade that combines two opposite legs, such as a fast and a slow signal.
- **s33_weekend_PS** (#33 Weekend PS v2; parked; Binance alts versus BTC as a pair; 1.03): a second weekend altcoin-versus-Bitcoin pair trade; the name does not reveal what "PS" stands for.
- **s93_ladder_addon** (#93 Ladder σ-flush add-on; pass; 11 "Ladder" coins; 1.03): probably scales into a position through a ladder of orders after a "flush" of several standard deviations, built as an add-on to another strategy.
- **s74_bpr_fvg** (#74 BTC BPR inverse FVG; parked; BTC; 0.98): a Bitcoin price-action trade using a balanced price range (BPR) and an inverse fair value gap, entering when price breaks through a gap that then flips from support to resistance or the reverse.
- **s73_pump_FS** (#73 Pump fade, short; parked; Binance low-cap alts; 0.97): shorts low-cap altcoins after a sharp pump, betting that the spike reverses; "FS" probably means fade short.
- **s_hare** (Hare; retired; 10 coins; 0.96): probably the fast half of a fast/slow pair, a short-lookback :term:`trend-following` or :term:`momentum` system.
- **s76_cb_drift** (#76 CBP drift; parked; BTC; 0.94): probably trades the drift that follows the Coinbase premium, the price gap between Coinbase's USD Bitcoin market and offshore exchanges, read as a measure of US spot demand.
- **w_crowd_fade** (untagged; Binance perps; 0.90): probably bets against crowded perpetual positioning, such as extreme long/short account ratios; 19,553 trades and fees halve its 1.82 Sharpe before costs.
- **s47_intraday_ewmac** (#47 Intraday EWMAC L+S; shelved; BTC; 0.84): Carver's exponentially weighted :term:`moving average` crossover trend signal, run on intraday Bitcoin bars, long and short.
- **s119_swing_rider_ranked** (#119 Swing Rider, ranked; parked; Binance monthly top 50; 0.83): probably a :term:`swing trading` trend system holding for days, applied only to the coins ranked highest on some score each month.
- **s92_signet** (#92 SIGNET; passed in sample; 7 alts; 0.80): the author says the name refers to sigma, volatility and normalised price values, so probably a volatility-normalised price signal on seven altcoins.
- **s87_rsi_momentum** (#87 RSI momentum 24 h; parked; 11 Ladder coins; 0.69): uses the :term:`Relative strength index (RSI)` on a 24-hour lookback as a momentum signal, buying strength rather than fading it.
- **s_tortoise** (Tortoise; retired; BTC, ETH, HYPE, LIT, gold, S&P 500 and crude oil; 0.66): probably the slow counterpart to Hare, a long-lookback trend follower across crypto and Hyperliquid-listed commodity and index contracts.
- **s94_relapse** (#94 Relapse; passed but thin on trades; BTC ETH; 0.63): unclear from the name; possibly trades a failed recovery, re-entering when price falls back after a bounce.
- **z57c_key_swing** (archived; BTC; 0.61): probably enters on swings from key price levels such as prior swing highs and lows.
- **w_72_sigma_swings** (parked; BTC; 0.61): probably trades Bitcoin swings measured in standard deviations, entering after a move of a set number of sigmas.
- **s67_rvol_box** (#67 RVOL box; parked; BTC; 0.55): probably a :term:`breakout <Breakout trading>` from a price range (box) confirmed by high relative volume (RVOL).
- **s119_swing_rider** (#119 Swing Rider, unranked; parked; Binance monthly top 50; 0.53): the same swing system applied to every coin in the universe, without the ranking filter.
- **s109_digestion_hl** (#109 Digestion_HL; approved for Hyperliquid paper trading; Hyperliquid-listed Binance coins; 0.53): probably waits for a consolidation ("digestion") after a large move and enters for continuation; "HL" marks the Hyperliquid version.
- **zp_premium_conv** (untagged; Binance perps versus spot, BTC-hedged; 0.52): probably trades the convergence of the perpetual-to-spot premium; it loses money on price and fees but earns 2.18 Sharpe from funding.
- **s69_structure_trend** (#69 Structure trend; parked; BTC, ETH, gold, S&P 500 and crude oil; 0.50): probably trend following based on market structure, such as higher highs and higher lows, instead of moving averages.
- **zr_buy_dip** (untagged; Binance monthly top 50; 0.48): a plain dip-buying rule on the 50 largest coins.
- **z86_po10** (parked; BTC; 0.47): unclear from the name; possibly a 10-period pullback or price-oscillator signal on Bitcoin.
- **s70_carver_nine** (#70 Carver Nine, BTC; shelved; BTC; 0.41): probably a Carver-style ensemble of nine trend signals or speeds, applied to Bitcoin only.
- **z65_ny_pullback** (archived; BTC; 0.40): probably buys a Bitcoin pullback during the New York session.
- **zp_liq_rebound** (untagged; Binance perps, BTC-hedged; 0.40): probably buys coins after liquidation cascades, hedged with Bitcoin; fees cut its 1.82 Sharpe before costs to 0.40.
- **s68_swing_midpoint** (#68 Swing midpoint; parked; BTC; 0.36): probably enters on a pullback to the midpoint (50% retracement) of the previous swing.
- **s78_odid_daily** (#78 OD/ID daily, with trend; parked; BTC; 0.35): probably trades outside-day and inside-day candle patterns on daily bars, only in the direction of the :term:`trend`.
- **z66_afternoon_cont** (archived; BTC; 0.30): probably rides the earlier session's move as a continuation into the afternoon.
- **s62_vwap_sfp** (#62 Weekly VWAP SFP; parked; BTC; 0.28): probably trades a swing failure pattern, where price wicks beyond a prior high or low and closes back inside, at the weekly volume-weighted average price.
- **s70_carver_nine_top10** (#70 Carver Nine, top 10; shelved; 10 coins; 0.23): the same Carver ensemble applied to the ten largest coins.
- **zp_extreme_funding** (untagged; Binance perps, BTC-hedged; 0.22): probably takes the other side of extreme funding rates; it earns 1.74 Sharpe from funding but loses on price.
- **s102_slingshot** (#102 Slingshot long; parked, rejected by reviewer Akash; 11 Ladder coins; 0.22): probably a long-only entry when price snaps back after a pullback; its −133.69% intraday drawdown implies leverage.
- **w_118_mn_quant_proxy** (parked; Binance top 150 long/short; 0.21): probably a market-neutral long/short portfolio that mimics a known quantitative factor model across 150 coins.
- **s105_ls_model_c** (#105 L/S Model C; retired; Binance top 50 long/short; 0.16): probably the third variant of a long/short :term:`cross-sectional <Cross-sectional analysis>` model that goes long the highest-ranked coins and short the lowest-ranked.
- **zr_push_above_ma** (untagged; Binance monthly top 50; 0.15): probably buys when a coin pushes above a moving average.
- **s104_riptide** (#104 Riptide_M v2; parked; 10 Ladder coins; 0.11): unclear from the name; possibly a counter-trend trade on sharp reversals ("rip tides"), whose 0.86 Sharpe before costs mostly goes on 11,607 trades.
- **zp_listing_decay** (untagged; new Binance listings, BTC-hedged; 0.08): probably shorts newly listed coins against Bitcoin, betting on the usual post-listing price decay.
- **s41_scalp_v2** (#41 Scalp V2; shelved; BTC ETH SOL BNB; 0.04): a short-horizon scalping strategy, version 2, on the four largest coins.
- **zh_t3_shock_ratio** (closed; 18 hand-picked coins; 0.02): probably trades on the size of a price shock relative to normal volatility.
- **zr_s3_focus** (dead in the lab; BTC; 0.00): unclear from the name; it made only 12 trades.
- **w_90_lowvol_highvol** (closed; Binance top 100 long/short; −0.01): probably the low-volatility anomaly, long low-volatility coins and short high-volatility coins.
- **zms_regime_rider** (untagged; 11 large coins, long only; −0.10): probably holds large coins only while a :term:`regime filter` says the market is favourable.
- **zp_alt_btc_spread** (untagged; Binance perps, BTC-hedged; −0.17): probably trades mean reversion in the spread between altcoins and Bitcoin.
- **z48_m3_divergence** (closed; BTC; −0.25): probably trades divergence between price and an indicator; "m3" may be a timeframe or indicator setting.
- **zr_cross_up** (dead in the lab; Binance monthly top 50; −0.25): probably buys a moving-average cross-up.
- **z103_h4_sfp_long** (archived; BTC; −0.32): probably a long-only swing failure pattern on 4-hour Bitcoin bars.
- **z63_roc_rsi** (closed; BTC; −0.57): probably combines a rate-of-change filter with an RSI trigger.
- **zp_residual_rev** (dead, same as #89; Binance perps, BTC-hedged; −0.95): probably fades each coin's return after removing its Bitcoin beta, a residual reversal trade.
- **zg_h1_rsi40** (untagged and unaudited; BTC ETH SOL; −1.02): probably trades RSI crossing 40 on hourly bars.
- **zh_t2_flow_clock** (closed; 18 hand-picked coins; −1.04): probably trades recurring time-of-day flow patterns.
- **zh_s4_rubber_band** (closed; 18 hand-picked coins; −1.20): probably a mean reversion trade that fades prices stretched far from an average.
- **zh_s5_weekend_gap** (closed; 18 hand-picked coins; −1.21): probably trades the gap between Friday and Monday prices, such as the CME futures gap.
- **zh_s3_snapback** (closed; 18 hand-picked coins; −1.32): probably bets on a snap back after a sharp move.
- **s77_cb_close_fade** (#77 Coinbase close fade; parked, rejected by reviewer Akash; BTC; −1.90): probably fades the move into a Coinbase-linked daily reference time; fees turn 0.89 Sharpe before costs into a loss.
- **zh_t4_dead_box** (closed; 18 hand-picked coins; −2.06): probably trades breakouts from flat, low-volatility ranges.
- **zh_t5_higher_low** (closed; 18 hand-picked coins; −2.43): probably buys when price makes a higher low.
- **zh_s2_beta_lag** (closed; 18 hand-picked coins; −2.60): probably buys altcoins that lag a Bitcoin move, betting they catch up through their beta.
- **s64_gold_breakout** (#64 Gold range breakout; shelved, rejected by reviewer Akash; gold; −2.61): probably a session or opening-range breakout on gold, with fees taking 3.63 Sharpe.
- **zh_t1_absorption** (closed; 18 hand-picked coins; −3.27): probably an order-flow trade that enters when large passive orders absorb aggressive buying or selling at a level.
- **z36_session_breakout** (closed; BTC, ETH and gold; −3.54): probably a breakout from the opening range of a trading session.
- **z88_vwap_scalper** (closed; BTC; −4.96): probably scalps Bitcoin around VWAP.
- **zh_s1_session_sweep** (closed; 18 hand-picked coins; −8.63): probably fades a sweep of the previous session's high or low.
- **z54_pivot_fade** (closed; BTC; −19.55): probably fades pivot-point levels, and 73,880 trades with fees costing 17.44 Sharpe destroy it.

Our analysis: the result is a combination picked after looking at over 200 backtests, which is exactly the setting where :term:`overfitting` and selection bias inflate a portfolio Sharpe ratio. The :term:`probability of backtest overfitting` and the :term:`deflated Sharpe ratio` are the standard tools for judging how much of a 3 Sharpe survives that search. A reply makes the same point. The author answers that every strategy had a cutoff at the end of the first half of 2026, that the months since are the real test, and that he expects a Sharpe of 1 to 1.5 going forward. Another reply recommends setting negative correlations to zero when sizing the blend, so that the optimiser does not lean on hedges that may not persist. The master list also shows how much the cost columns decide. In the bottom half of the list, fees alone turn several strategies with a positive Sharpe before costs into losers, from Coinbase close fade and gold breakout to the 73,880-trade pivot fade. Two strategies, premium convergence and extreme funding, earn their whole return from funding. The high-frequency winners, such as crowd fade and liquidation rebound, lose half or more of their edge to fees, and the author's own replies say the most obvious crypto edges are decaying fast. Diversification still does most of the work. Many individual strategies with a Sharpe near 0.6 to 1.0 can blend into a much smoother book when their returns are close to uncorrelated, which is the core argument of Carver's books. The author says he has also published daily, weekly and monthly correlation tables for the strategies.

By MAXPAIN (@Mangyek0), published 9 December 2026. The heading above is an editorial English title for the untitled post.

Mentioned by MAXPAIN in `this discussion <https://x.com/Mangyek0/status/2131034016291987846>`__, which shares the combined equity curve and asks for feedback. It quotes `the earlier post on his research process <https://x.com/Mangyek0/status/2130559540450250966>`__, which carries the summary table, and `the reply with the full master list <https://x.com/Mangyek0/status/2130563074491048106>`__.

`Read the post <https://x.com/Mangyek0/status/2131034016291987846>`__.

Building a Levered Small-Cap Long/Short Book With AI Factor Models and a Russell 2000 Futures Hedge
--------------------------------------------------------------------------------------------------

A short practitioner post with no title of its own; the heading here is descriptive. Andreas Himmelreich describes a levered long/short small-cap book he is building for a family office. He says he has been cautious with such books before, and in an `earlier post <https://x.com/GfI_Himmelreich/status/2120059829242744856>`__ he argued that leveraged long-short factor books cannot be risk-managed into neutrality. Here the constraints are moderate :term:`leverage`, matching the :term:`beta` of the long and short sides, and a short side made of an index rather than a single-stock shorting strategy, which he says usually hides tail risk in backtests. The long book is 100% of capital, spread over nine long-only strategies. The short side is 30% of capital. The long strategies are Portfolio123 "Rank and Date" AI Factor models that trade only on their predicted rank, with no other buy or sell rules. In the backtest the short is simulated by buying RWM, a −1x Russell 2000 inverse ETF. Live, it is a short in Russell 2000 futures (RTY or the micro M2K). Starting capacity is $5M across 174 stocks. The largest current positions are about $65,000 to $98,000 each, in tickers such as JRSH, PANL, BWM, FENC, PXS, CEPU, USEA and SBC. His takeaway is that financing the short through futures is very efficient: total return barely falls while maximum drawdown shrinks.

The Portfolio123 backtest summary covers 2 December 2021 to 8 December 2026, rebalanced weekly with static weights against the S&P 500. It shows a total return of 388.14% against 69.32% for the benchmark, 37.15% a year, a :term:`maximum drawdown <Maximum Drawdown>` of −9.03% against −24.50%, a :term:`Sharpe` ratio of 2.78, and a correlation of 0.61 with the S&P 500. The cash line is −$145,380.88 on a $488,139.73 portfolio, about −30%, which suggests the simulation borrows to buy the inverse ETF (our reading). A reply asks whether the 0.61 correlation fits a book with a 30% short. Himmelreich answers that rank normalisation by date does not push the models toward high-beta stocks, unlike Z-score normalisation, which loads up on beta and idiosyncratic risk. Many volatility features in the dataset also hold beta down, and the long book's beta on the holdout is about 0.92. The Russell 2000 short matches it roughly. The key assumption is that both sides live in the same small-cap universe, so their betas stay stable against each other across regimes, which he says needs watching. A screenshot of one model shows the setup. It predicts 3-month total return (65-day future price change) with weekly data from September 2004 to September 2024 and 179 features. The universe excludes OTC stocks and applies a 10 million minimum-volume filter. Validation is a basic :term:`holdout <Holdout set>`: 16 years of training, a 52-week gap and a 36-month holdout.

Our analysis: with a 0.92-beta long book and a 30% index short, the book is still roughly 60-70% net long small caps, not :term:`market neutral <Market neutral strategy>`, as another reply points out ("So only 70% net long?"). The short leg is a :term:`beta overlay <Beta overlay>` that trims drawdowns, not a source of alpha. The timing of the backtest also matters. Counting forward from the dataset start, the model shown trains to about September 2020 and holds out roughly September 2021 to September 2024. So the first three years of the backtest sit inside the validation holdout, which is out of sample for training but probably in sample for choosing among models and settings. Only the period from October 2024 onward lies after the training data, about two years. Simulating the short with a daily-reset inverse ETF bought on margin also differs from a futures short. The ETF's path dependence and the margin interest charged in the backtest go away with futures, which is the financing gain he points to. Futures roll costs and margin calls do not show up in the backtest. Finally, $5M in small caps at about $65,000 to $98,000 per name is a capacity question. He notes that some positions will need scaling in and out over time.

By Andreas Himmelreich (Systematic AI Investing Portfolios).

Mentioned by Andreas Himmelreich in `this discussion <https://x.com/GfI_Himmelreich/status/2130782117424710082>`__, with `a follow-up reply on how the long and short betas are matched <https://x.com/GfI_Himmelreich/status/2130790891937808646>`__.

`Read the post <https://x.com/GfI_Himmelreich/status/2130782117424710082>`__.

A Universal End-to-End Approach to Portfolio Optimization via Deep Learning
---------------------------------------------------------------------------

The paper trains a neural network to output portfolio weights directly, skipping the usual step of forecasting returns first. The same framework accepts different objectives, such as the maximum :term:`Sharpe` ratio, minimum variance or mean-variance utility.

Our summary: the main contribution is handling real portfolio rules inside the network. Special output layers enforce long-only weights, a maximum position size, a leverage level, or a fixed number of holdings, so the model never has to be corrected afterwards. The comparison with the two-step approach is also useful. With the same type of network, training on the portfolio objective beats forecasting returns and then optimising in every case.

Data and code: 735 stocks from the Russell 3000, with yearly retraining and a 2001-2021 test period, plus synthetic data where the best weights are known. We did not find an official code release.

Key metrics on US stocks:

- Before costs, the LSTM has a Sharpe ratio of 2.60 and a 1.7% maximum drawdown, against 0.86 for the two-step LSTM and 0.40 for the S&P 500.
- At 2 basis points, it falls to 1.69. The other three end-to-end networks turn negative.
- A traditional maximum diversification portfolio has 1.57 at the same cost, so the lead over the best simple benchmark is small.

The LSTM portfolio returns only 3.9% a year after costs at 2.3% volatility, so it needs :term:`leverage <Leverage>` to be useful. The five-times leveraged version returns 20.0% with a 16.9% maximum drawdown. Costs are not part of the training objective.

By Chao Zhang, Zihao Zhang, Mihai Cucuringu, and Stefan Zohren.

`Read the paper <https://arxiv.org/abs/2111.09170>`__

Cryptocurrency Portfolio Optimization by Neural Networks
--------------------------------------------------------

The paper trains a network on the :term:`Sharpe` ratio to divide capital each hour between two Binance leveraged tokens, BTCUP and BTCDOWN. One gains when Bitcoin rises and the other when it falls, so a long-only portfolio can still profit from a falling market.

Our summary: a network trained only on the Sharpe ratio tends to favour whichever asset did well in the training data. The authors add a penalty that applies when the portfolio drifts too far from a market-neutral mix. Inside an allowed band the penalty is zero and the model is free to take a view. The same idea could be used with other pairs of offsetting positions, such as long and short perpetual futures.

Data and code: hourly Binance data for BTC, BTCUP and BTCDOWN over 19 months from May 2020, tested on three two-month periods in the second half of 2021. We did not find a code release.

Key metrics, after a 0.075% trading fee and a 0.01% daily management fee. The Sharpe ratios are not annualised:

- Average Sharpe ratio of 0.033 for the better penalised version, 0.030 for the plain Sharpe loss and 0.012 for holding Bitcoin.
- In the last period, when Bitcoin lost about 25%, the penalised version lost 0.5% with a 21.4% drawdown. The plain version lost 15.2% with a 47.2% drawdown.

The average improvement is smaller than the variation between training runs (0.003 to 0.007), so it is weak evidence. The better result in the falling period is more interesting, but it is one two-month window.

By Quoc Minh Nguyen, Dat Thanh Tran, Juho Kanniainen, Alexandros Iosifidis, and Moncef Gabbouj.

`Read the paper <https://arxiv.org/abs/2310.01148>`__

Distributionally Robust End-to-End Portfolio Construction
---------------------------------------------------------

The paper joins a return forecast and a portfolio optimiser into one system that is trained on the :term:`Sharpe` ratio. The optimiser is "distributionally robust": it assumes that the forecast errors seen in the past may understate the real risk, and prepares for a worse version of them.

Our summary: two settings that are normally chosen by hand, the risk aversion and the amount of robustness, are learned from data. The experiments switch the learned parts on one at a time, which makes it clear what helps. Adding robustness helps even when nothing is learned, raising the Sharpe ratio from 0.88 to 1.01. Learning the amount of robustness on its own does not help. Robustness matters most when the forecasting model is complex and starts from random weights.

Data and code: weekly returns of 20 large US stocks with eight factor returns as inputs, trained on 2000-2013 and tested to 2021, plus synthetic data. The code is published by the `Iyengar Lab on GitHub <https://github.com/Iyengar-Lab>`__.

Key metrics:

- Sharpe ratio of 1.30 for the robust system, 1.24 for the same system without robustness, 1.05 for equal weights and 0.88 for forecasting then optimising.
- The robust system returns 20.1% at 15.5% volatility. The version without robustness returns more, 23.4%, but at 18.8% volatility.
- Synthetic data with a three-layer network: 2.11 with robustness and 0.08 without.

The universe is only 20 well-known companies, so :term:`survivorship bias <Survivorship bias>` probably flatters every row, including equal weights.

By Giorgio Costa and Garud N. Iyengar.

`Read the paper <https://arxiv.org/abs/2206.05134>`__

Decision by Supervised Learning with Deep Ensembles: A Practical Framework for Robust Portfolio Optimization
------------------------------------------------------------------------------------------------------------

The paper turns portfolio optimisation into ordinary supervised learning. For each month it works out, with hindsight, which portfolio would have had the best :term:`Sharpe` or :term:`Sortino` ratio, and trains a network to predict those weights with a cross-entropy loss. The final portfolio is the average of 100 separately trained models.

Our summary: this is an alternative to training on the Sharpe ratio itself, which can be unstable. Portfolio weights that add up to one look like probabilities, so a standard classification loss fits well. Averaging many models is the other half of the method: returns improve and results become more consistent as the ensemble grows. Using the Sortino ratio as the target generally worked better than the Sharpe ratio.

Data and code: daily US stock data from 2010 to May 2025, with the backtest starting in November 2019, a two-day trading lag and costs of 0.4% per trade. `Code and results are on GitHub <https://github.com/DSLwDE/DSLwDE>`__, but the price data is not included.

Key metrics:

- Fixed list of 30 S&P stocks: best Sharpe ratio of 1.15, against 0.91 for a value-weighted portfolio.
- S&P 500 with monthly membership updates: best Sharpe ratio of 0.47, against 0.45 for value weighting and 0.52 for mSSRM, a sparse Sharpe optimiser.
- NASDAQ 100 with monthly membership updates: best Sharpe ratio of 0.49, against 0.58 for value weighting and 0.82 for mSSRM.

The strongest results come from fixed stock lists, which the authors say may carry :term:`survivorship bias <Survivorship bias>`. With realistic membership, the method leads the other learned approaches on the S&P 500 but not on the NASDAQ 100, and mSSRM beats it on both. The figures above are also the best of six variants.

By Juhyeong Kim, Sungyoon Choi, Youngbin Lee, Yejin Kim, Yongmin Choi, and Yongjae Lee.

`Read the paper <https://arxiv.org/abs/2503.13544>`__

Smart Predict-then-Optimize Paradigm for Portfolio Optimization in Real Markets
-------------------------------------------------------------------------------

The paper tests the SPO+ loss from `Smart "Predict, then Optimize"`_ on real market data. A linear model predicts ETF returns, but it is trained on how good the resulting portfolio is, not on forecast error. The authors add versions that include trading fees, a turnover penalty, or protection against forecast errors.

Our summary: this is a clear test of whether training on the decision helps in practice, because the forecasting model is the same simple one in both cases. It does help here, but the best version depends on the market. The fee-aware and robust versions protected capital in 2020, then lagged in the strong market of 2024. Networks that output weights directly, trained on return or on the Sharpe ratio, did worst of all.

Data and code: daily US ETF data from 2015 to the start of 2025, with technical indicators as inputs, monthly rebalancing, retraining each month on the past year and a 0.5% proportional fee. We did not find a code release.

Key metrics, 2016-2024:

- Plain SPO+: 14.1% annual return, :term:`Sharpe` ratio of 0.79 and a 28.7% maximum drawdown.
- Fee-aware SPO+: 10.5%, 0.72 and 28.5%.
- Forecasting then optimising: 9.0%, 0.66 and 30.2%.
- A network trained on the Sharpe ratio: 1.3%, 0.17 and 38.4%.
- In 2020, the fee-aware version had a Sharpe ratio of 2.17 and a 9.6% drawdown, against 0.80 and 30.2% for forecasting then optimising.

The gap over the full period is modest and the paper compares nine strategies on one history, so the ranking may not hold elsewhere.

By Yi Wang and Takashi Hasuike.

`Read the paper <https://arxiv.org/abs/2601.04062>`__

Decision-focused Sparse Tangent Portfolio Optimization
------------------------------------------------------

The paper looks for the portfolio with the highest :term:`Sharpe` ratio that holds only a limited number of stocks. Choosing which stocks to hold is a yes-or-no decision that a neural network cannot normally learn through. The authors replace it with a smooth approximation, so the return forecast can be trained on the final portfolio.

Our summary: holding fewer stocks lowers trading costs and makes a portfolio easier to run, so this is a practical problem. The benefit grows with the number of stocks to choose from. It is clear in Korea and Japan, while in the smaller European indices a standard forecast followed by an existing optimiser is often as good or better.

Data and code: daily returns from January 2016 to December 2025 for members of the EuroStoxx 50, FTSE 100, KOSPI 200 and Nikkei 225. Stocks that joined or left the index are excluded. The paper says the code is public.

Key metrics, out-of-sample Sharpe ratio when holding 20% of the stocks, against the best forecast-then-optimise method:

- KOSPI 200: 2.10 against 1.79.
- Nikkei 225: 0.95 against 0.89.
- FTSE 100: 1.07 against 1.14.
- EuroStoxx 50: 0.98 against 1.12.

The drawdowns are the important warning. In Korea the average :term:`maximum drawdown <Maximum Drawdown>` is between 92% and 95%, and in the UK between 60% and 71%, higher than for the comparison methods. The portfolios can sell short with no limit on leverage or turnover, so a high Sharpe ratio here does not mean a usable strategy. Leaving out stocks that changed index membership also adds :term:`survivorship bias <Survivorship bias>`.

By Haeun Jeon, Seunghoon Choi, Hyunglip Bae, Yongjae Lee, and Woo Chang Kim.

`Read the paper <https://arxiv.org/abs/2607.00581>`__

Financially Guided Deep Portfolio Optimization
----------------------------------------------

The paper trains networks to output portfolio weights using losses that combine several goals: the :term:`Sharpe` ratio or the Omega ratio (total gains divided by total losses), plus conditional value at risk (:term:`expected shortfall <Expected shortfall>`) and risk parity, which spreads risk evenly across holdings.

Our summary: the care taken in the testing is the best part. Each model is trained with 30 random seeds, costs use actual bid-ask spreads, and models are chosen on both the Sharpe ratio and tail risk using earlier data. The winner is a fairly simple LSTM with attention, trained on the Omega, tail risk and risk parity combination. Several newer architectures did worse than the index with the same kind of loss, so the loss alone does not rescue a poor model.

Data and code: 50 S&P 500 stocks from 2007 to 2023, long only and rebalanced quarterly. The `code is on GitHub <https://github.com/rahulkfernandes/Financially-Guided-Deep-Portfolio-Optimization>`__. The price data comes from CRSP, which needs a licence.

Key metrics for the 2022-2023 test, after costs and averaged over 30 seeds:

- Best model: 7.9% total return, Sharpe ratio of 0.29 and a 20.2% maximum drawdown.
- S&P 500: -4.5%, -0.02 and 25.4%.
- Best traditional method, nested clustered optimisation: -0.6%, 0.05 and 17.2%.
- :term:`Hierarchical Risk Parity`: -7.9%, -0.18 and 19.8%.

The reported significance is across random seeds, not across market periods. It shows that the model trains reliably, not that it would win in other years. The authors note that there is only one test period, and that the 50 stocks were all active throughout, which may introduce :term:`survivorship bias <Survivorship bias>`.

By Rahul Fernandes and Travis Desell.

`Read the paper <https://arxiv.org/abs/2605.28853>`__

Discrete-Time Portfolio Optimization under Maximum Drawdown Constraint with Partial Information and Deep Learning Resolution
----------------------------------------------------------------------------------------------------------------------------

The paper solves a portfolio problem with a hard limit: wealth must never fall below a set fraction of its past peak. The investor does not know the expected returns of the assets and updates their estimate as new returns arrive. The problem is written as dynamic programming and solved with neural networks.

Our summary: most papers in this area add drawdown to the training loss, which discourages large losses but does not rule them out. Here the limit is built into the set of allowed positions, so it always holds in the model. The paper also separates the value of learning from the value of the constraint, by comparing an investor who updates their beliefs with one who sticks to the initial estimate. The first one waits before investing, then sizes up as evidence arrives.

Data and code: simulated data only, with three risky assets and cash, a one-year horizon and 24 rebalancing dates. We did not find a code release.

Key metrics over 1,000 simulated paths with a 30% :term:`maximum drawdown <Maximum Drawdown>` limit:

- With learning: 9.3% average return, :term:`Sharpe` ratio of 0.79, 1.5% average drawdown and 11.7% worst drawdown.
- Without learning: 6.4%, 0.38, 6.5% and 27.2%.
- Constrained equal weights: 3.9%, 0.28, 4.7% and 21.8%.

When the initial estimate is already precise, learning earns slightly less. There are no transaction costs or real market data in the results, and the simulated market matches the model's own assumptions, so these figures are close to a best case.

By Carmine de Franco, Johann Nicolle, and Huyên Pham.

`Read the paper <https://arxiv.org/abs/2010.15779>`__

Smart "Predict, then Optimize"
------------------------------

A widely cited paper on training forecasts for the decisions they feed. The usual approach fits a model to minimise forecast error and then passes the forecast to an optimiser. The authors propose the SPO loss, which measures how much worse the resulting decision is than the best possible one.

Our summary: a forecast error matters only if it changes the decision. Overestimating the return of a stock you would buy anyway costs nothing, while a small error that swaps the ranking of two stocks can be expensive. The SPO loss captures this but is hard to train on, so the paper derives SPO+, a convex substitute, and proves that under certain conditions it leads to the same best forecast. It works for problems with a linear objective, including ones with whole-number constraints. For portfolios, that means maximising expected return under a risk limit, not maximising the :term:`Sharpe` ratio directly.

Data and code: synthetic data only. The portfolio test has 50 assets, five input features, a variance limit and no short selling, repeated 50 times for each setting.

Key metrics: the results are given as charts of decision loss, with no return, Sharpe or drawdown figures. SPO+ is close to the best method or ahead of it in all settings. Its advantage appears when the true relationship is far from the linear model being fitted, and it grows with more data. When the linear model is nearly right, ordinary least squares does just as well. In the portfolio test, stronger non-linearity was needed before SPO+ pulled ahead.

For a test on real ETF data, see `Smart Predict-then-Optimize Paradigm for Portfolio Optimization in Real Markets`_. The paper was later published in Management Science.

By Adam N. Elmachtoub and Paul Grigas.

`Read the paper <https://arxiv.org/abs/1710.08005>`__

Drawdown Measure in Portfolio Optimization
------------------------------------------

The paper introduces conditional drawdown (CDD), also known as conditional drawdown at risk. It is the average of the worst :term:`drawdowns <Drawdown>` over a period, for example the worst 20%. One setting moves it between the average drawdown at one end and the :term:`maximum drawdown <Maximum Drawdown>` at the other.

Our summary: this is a standard reference for optimising a portfolio on drawdown. The maximum drawdown depends on a single event, so a portfolio built to minimise it is fitted to one piece of history. Averaging over the worst 20% uses more information, and the authors find it gives more stable weights. The measure has the same structure as :term:`expected shortfall <Expected shortfall>`, so the portfolio can be found with linear programming, building on `Optimization of Conditional Value-at-Risk <https://sites.math.washington.edu/~rtr/papers/rtr179-CVaR1.pdf>`__.

Data and code: daily returns of a long-term :term:`trend-following <Trend-following>` system on 32 futures and currency markets, from June 1995 to December 1999. The authors create 100 and 300 alternative histories by reshuffling 100-day blocks. No code is provided.

Key metrics:

- With the maximum drawdown measure and 100 resampled paths, the best ratio of return to drawdown is 2.78, at a 41.7% return and a 15% drawdown.
- The best risk-adjusted returns on resampled paths are on average 20-30% lower than those from the single historical path.
- Going from 100 to 300 paths makes almost no difference.

The second result is the practical lesson: optimising on one backtest gives results that are too good. The returns above are optimised and in-sample, not a forecast. A `2003 draft of a related paper <https://www.cis.upenn.edu/~mkearns/finread/drawdown.pdf>`__ by the same authors is also available.

By Alexei Chekhlov, Stanislav Uryasev, and Michael Zabarankin.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=544742>`__

Adding Crypto Trend to the 5-Minute Strategy Raised the Backtest Sharpe from 1.91 to 2.41 at the Same Risk
----------------------------------------------------------------------------------------------------------

A research note from YRT Capital on combining two strategies with low correlation into one book. The first leg is an intraday :term:`momentum <Momentum>` strategy on QQQ that trades in the direction of the first 5-minute candle and is flat every night. The second is a long-only BTC/ETH :term:`trend-following <Trend-following>` strategy that holds each coin above its 140-day average and moves to cash otherwise. The note backtests the two legs alone and combined, with every weight set from past data only, and proposes a side-by-side paper-trading test before any real money.

Our summary: the gain comes from the correlation between the two legs, −0.24, not from either strategy getting better. The note uses the two-leg formula, Sharpe = (S₁ + S₂) ÷ √(2 + 2ρ) for equal-risk legs, to predict the combined :term:`Sharpe` ratio of 2.4 before checking it against the backtest. The legs lose in different months: in crypto trend's five worst months, the QQQ strategy made money in four. Each month the legs are sized by 1 ÷ their trailing 24-month :term:`volatility <Volatility>` (equal risk contribution), and the whole book is then scaled to the QQQ strategy's own trailing risk, so no weight uses future data. The capital works twice: the QQQ leg uses margin during market hours, while the unlevered crypto :term:`sleeve <Sleeve>` sits in the same account around the clock. The note sets a break-even: if the QQQ leg runs at a Sharpe of 1.6 live, crypto trend needs a Sharpe above about 0.37 to improve the book.

Two more legs were tested and kept out. QQQ volatility selling, a delta-hedged short straddle that harvests the :term:`volatility risk premium <Volatility risk premium>`, needs about 7.5× leverage to match the other legs' risk, and it pushed the combined :term:`drawdown <Drawdown>` to −22.5%. A sector-aligned breakout rule was found by slicing a failed test, so it waits for a fresh :term:`holdout <Holdout set>`. The note is candid about the limits. Crypto trend's Sharpe fell from 1.14 over the full sample to 0.53 on the 2022–2026 holdout and about zero in 2025–2026. March 2020 was the one month both legs lost. With about 90 months of data, the Sharpe estimate carries roughly ±0.6, so the gap between 1.91 and 2.41 is suggestive, not proven.

Key metrics, January 2019 – June 2026, monthly returns, both books scaled to the same risk:

- QQQ 5-minute strategy alone: 57.3% annual return, −16.2% worst drawdown, Sharpe 1.91, 72% of months up.
- QQQ + crypto trend: 88.0% annual return, −12.7% worst drawdown, Sharpe 2.41, 78% of months up. The combination beat the QQQ strategy alone in 5 of 8 years. Its worst year, 2022, was still +30%.
- Adding volatility selling: 102.1% annual return, −22.5% drawdown, Sharpe 2.40.
- All four legs: 123.3% annual return, −11.2% drawdown, Sharpe 2.81, but two of the legs are not validated.
- On its own daily backtest over 2016–2026, the QQQ strategy made 55.4% a year with a −21.7% drawdown and a Sharpe of 2.02. Its drawdowns on daily data run about a third deeper than the monthly figures above.

The results are hypothetical backtests. The paper test runs account A (the QQQ strategy alone) against account B (the layered book at 0.83× and 0.62× sizing) from the same start date, judged at 3 and 6 months.

Mentioned by David Hu-Liu in `this LinkedIn discussion <https://www.linkedin.com/posts/d-huliu_quantitativefinance-systematictrading-portfolioconstruction-ugcPost-7541721947374665728-C2pa/>`__. The post lists the research behind the combination and what the authors are not claiming. One commenter noted that six months of paper trading cannot separate a Sharpe of 1.91 from 2.41 given an error of ±0.6, and that the live correlation between the legs may give an answer sooner.

By YRT Capital.

`Read the article <https://yrtcapital.xyz/research/layered-book.html>`__.

Portfolio Selection
-------------------

The founding paper of modern portfolio theory. Markowitz rejects the rule that an investor should simply maximise expected return, because that rule never prefers a diversified portfolio to the single best security. He replaces it with the expected return–variance (E-V) rule: investors want high expected return and dislike variance, and they should hold only portfolios that give the highest expected return for a given variance, or the lowest variance for a given expected return.

Our summary: the paper's key point is that diversification depends on how securities move together, not on how many of them you hold. Because security returns are correlated, adding more holdings cannot remove all risk, and a portfolio's variance depends on the covariances between its securities as much as on their own variances. Markowitz shows, with geometric diagrams for three and four securities, that the efficient portfolios form a connected set of line segments, the efficient frontier. Every later method in this section, from :term:`mean-variance optimisation <Mean-Variance Optimisation>` to risk parity, starts from this framework. Markowitz also separates portfolio choice into two stages: forming beliefs about future returns, then choosing a portfolio given those beliefs. The paper covers only the second.

Data and code: none. The paper is entirely theoretical and has no empirical test.

Key metrics: the paper reports no returns or risk figures. Its lasting result is the formula for portfolio variance as a weighted sum of covariances, which gives the two-leg rule used in `this YRT Capital note <https://yrtcapital.xyz/research/layered-book.html>`__: for two legs with equal risk, the combined :term:`Sharpe` ratio is (S₁ + S₂) ÷ √(2 + 2ρ). A negative :term:`correlation <Pearson correlation>` between the legs is what lifts the Sharpe ratio of the combination above that of either leg.

By Harry Markowitz. Published in *The Journal of Finance* 7(1), 1952.

`Read the paper <https://doi.org/10.1111/j.1540-6261.1952.tb01525.x>`__

The Fundamental Law of Active Management
----------------------------------------

The short paper that links an active manager's skill and number of bets to the risk-adjusted return they can expect. Grinold shows that the information ratio (IR), the active return per unit of active risk, is approximately the information coefficient (IC) times the square root of breadth (BR): IR ≈ IC × √BR. IC is the correlation between forecasts and realised outcomes, and breadth is the number of independent forecasts made per year.

Our summary: the law says there are two ways to a higher information ratio: forecast better, or make more independent forecasts. A small edge applied to many independent decisions can beat a large edge applied to a few, so a stock picker covering hundreds of stocks needs far less skill per forecast than a market timer making a handful of calls a year. Grinold also shows that the value a manager adds is proportional to the square of the information ratio, scaled by the investor's risk aversion. The law depends on the bets being truly independent. Correlated signals count as fewer bets than their raw number, which is why later work focuses on effective breadth. The same idea explains why combining two strategies that :term:`diversify <Diversification>` each other raises the Sharpe ratio for the same skill.

Data and code: none. The paper is a theoretical derivation with stylised examples. Grinold and Kahn develop the ideas at length in their book *Active Portfolio Management*.

Key metrics: none in the empirical sense. The key relation is IR ≈ IC × √BR. As an illustration of the formula, an IC of 0.05 across 400 independent bets a year gives an IR of about 1.0, while an IC of 0.10 on 25 bets gives only 0.5.

Cited in `this YRT Capital note <https://yrtcapital.xyz/research/layered-book.html>`__ as the reason that more independent bets give a higher :term:`Sharpe` ratio for the same skill.

By Richard C. Grinold. Published in *The Journal of Portfolio Management* 15(3), 1989.

`Read the paper <https://doi.org/10.3905/jpm.1989.409211>`__

The Properties of Equally Weighted Risk Contribution Portfolios
---------------------------------------------------------------

The standard reference for risk parity, here called the equally weighted risk contribution (ERC) portfolio. Each asset's risk contribution is its weight times the change in portfolio :term:`volatility <Volatility>` from a small increase in that weight, and the contributions add up to the total volatility. The ERC portfolio makes every asset's contribution equal. Like the minimum-variance and equal-weight (1/n) portfolios, it needs no forecast of expected returns, the input that makes mean-variance optimisation unstable.

Our summary: the paper derives the properties of the ERC portfolio and places it between its two competitors. Its volatility always lies between that of the minimum-variance portfolio and that of the 1/n portfolio. When all correlations are equal, each weight is inversely proportional to the asset's volatility, which is the simple inverse-volatility sizing used in practice. In general, assets with high volatility or high correlation with the rest get lower weights. ERC is equivalent to a minimum-variance portfolio with a constraint that keeps the weights diversified, so it avoids the heavy concentration that makes minimum-variance portfolios fragile. If every asset has the same Sharpe ratio and all correlations are equal, ERC is also the maximum Sharpe ratio (tangency) portfolio. In general the weights have no closed form and are found numerically.

Data and code: three backtests with monthly rebalancing and a one-year rolling covariance matrix estimated from daily returns. They cover ten FTSE-Datastream US equity sectors (January 1973 – December 2008), agricultural commodities (January 1979 – March 2008), and a global multi-asset portfolio of equity, bond and commodity indices (January 1995 – December 2008). No code is provided.

Key metrics (1/n, minimum variance, ERC):

- US sectors: Sharpe 0.62, 0.77 and 0.65. Volatility 16.2%, 12.4% and 15.4%. Maximum :term:`drawdown <Drawdown>` −49.0%, −46.2% and −47.2%. With similar volatilities and high correlations, ERC is close to 1/n.
- Agricultural commodities: Sharpe 0.27, 0.74 and 0.49. Maximum drawdown −44.1%, −30.8% and −36.9%.
- Global multi-asset: return 7.17%, 5.84% and 7.58%. Volatility 10.9%, 3.2% and 4.9%. Sharpe 0.27, 0.49 and 0.67, the best of the three for ERC. Maximum drawdown −45.3%, −19.7% and −22.7%.

ERC sits between the other two methods on risk and is always far less concentrated than minimum variance. `This YRT Capital note <https://yrtcapital.xyz/research/layered-book.html>`__ cites the paper for sizing each strategy leg by its trailing volatility.

By Sébastien Maillard, Thierry Roncalli and Jérôme Teiletche. Published in *The Journal of Portfolio Management* 36(4), 2010.

`Read the paper <https://doi.org/10.3905/jpm.2010.36.4.060>`__

Leverage Aversion and Risk Parity
---------------------------------

An economic argument for why risk parity might earn more than a conventional portfolio. Many investors cannot or will not use leverage, so those who want high returns buy risky assets instead. That pushes up the price of risky assets and leaves safer assets with higher risk-adjusted returns. An investor who can use leverage may benefit by holding more of the safer assets and levering them up.

Our summary: the paper answers a gap in the usual case for risk parity. Balancing risk is not automatically better, because it is optimal only if risky assets do not pay enough to justify a larger share of the risk. Leverage aversion gives a reason why they may not. The risk parity portfolio tested here is simple: each asset class is weighted by the inverse of its three-year :term:`volatility <Volatility>`, without using correlations. Leverage is essential. Without it, risk parity has a better Sharpe ratio but a lower return than 60/40.

Data and code: US stocks and bonds, 1926–2010; a broader set of global stocks, US bonds, credit and commodities, 1973–2010; and stocks and bonds in 11 countries, 1986–2010. No code is provided.

Key metrics:

- US stocks and bonds, 1926–2010: risk parity has a :term:`Sharpe` ratio of 0.53, against 0.40 for 60/40 and 0.25 for the market portfolio. Levered to the market's 15.1% volatility, it earns an excess return of 7.99% a year, against 3.84% for the market.
- Broad sample, 1973–2010: Sharpe 0.61, against 0.43 for the market portfolio. The return difference of 1.84% a year is not statistically significant (t-statistic 1.43).
- Risk parity has a higher Sharpe ratio than 60/40 in all 11 countries, but the return difference is significant only in Japan and the United States.

The results do not deduct financing spreads or the cost of forced deleveraging. The authors were affiliated with AQR, which offers risk parity funds, as the journal's editor notes.

By Clifford S. Asness, Andrea Frazzini and Lasse H. Pedersen. Published in the *Financial Analysts Journal* 68(1), 2012.

`Read the paper <https://www.aqr.com/Insights/Research/Journal-Article/Leverage-Aversion-and-Risk-Parity>`__

Portfolio Constraints and the Fundamental Law of Active Management
------------------------------------------------------------------

An extension of `The Fundamental Law of Active Management`_ to portfolios with real-world constraints. Grinold's law gives the best result a manager could achieve if every forecast were fully reflected in the portfolio. The authors add a transfer coefficient (TC), the correlation between the forecasts and the positions actually taken. The law becomes IR ≈ TC × IC × √BR.

Our summary: the transfer coefficient measures how much of a signal survives portfolio construction. It is close to 1 without constraints and typically 0.3 to 0.8 in practice, so a manager may achieve only that fraction of the theoretical information ratio. The long-only rule costs more than almost any other single constraint, because a stock with a small benchmark weight cannot be meaningfully underweighted. Raising the active risk of a long-only portfolio makes this worse. The paper also shows that performance is a noisy guide to skill: only TC² of the variation in realised performance comes from how well the signal worked. At a TC of 0.3 that is 9%, and the rest is noise from the constraints.

Data and code: worked examples using the S&P 500 as the benchmark, checked with a Monte Carlo simulation. These are expected results from assumed forecasting skill, not a backtest. No code is provided.

Key metrics, at 5% active risk:

- Unconstrained: TC 0.98, information ratio 1.47.
- Long-only: TC 0.58, information ratio 0.87. At 8% active risk they fall to 0.48 and 0.72.
- Turnover limited to 50%: TC 0.73. Limited to 25%: 0.49.
- Several constraints combined: TC 0.31, information ratio 0.46.

The PDF saved here is the November 2001 pre-publication version.

By Roger Clarke, Harindra de Silva and Steven Thorley. Published in the *Financial Analysts Journal* 58(5), 2002.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=290916>`__

Toward Maximum Diversification
------------------------------

The paper that introduced the diversification ratio and the Most Diversified Portfolio. The ratio is the weighted average :term:`volatility <Volatility>` of the holdings divided by the volatility of the whole portfolio. A single asset scores 1, and the score rises as the holdings offset each other. The Most Diversified Portfolio is the one with the highest ratio.

Our summary: this is an alternative to minimum variance and risk parity that also needs no return forecasts. If every asset's expected excess return is proportional to its volatility, the Most Diversified Portfolio is also the maximum Sharpe ratio portfolio. With two assets it gives the same inverse-volatility weights as risk parity. With more assets, correlations matter: in the paper's example of two similar bank stocks and one pharmaceutical stock with equal volatilities, the pharmaceutical stock gets 48.6% and each bank 25.7%.

Data and code: large-cap Eurozone and US stocks, 1992–2008, with the covariance matrix estimated from 250 days of daily returns. No code is provided.

Key metrics, 1992–2008:

- Eurozone: :term:`Sharpe` ratio 0.96, against 0.87 for minimum variance, 0.52 for equal weights and 0.37 for the index. Annual return 17.9% against 11.3% for the index.
- United States: Sharpe 0.66, against 0.59, 0.54 and 0.39. Annual return 12.7% against 9.6% for the S&P 500.
- The result depends on the period. In the US in 1992–2000 the S&P 500 did better, with a Sharpe of 0.83 against 0.61.

The authors worked in quantitative asset management at Lehman Brothers when they wrote the paper.

By Yves Choueifaty and Yves Coignard. Published in *The Journal of Portfolio Management* 35(1), 2008.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4063676>`__

Ranked L/S - Turning a formula into a strategy
----------------------------------------------

An introduction to ranked long/short, a shortcut for turning an :term:`alpha signal` into a tradeable portfolio. It suits researchers who have a formula that seems to predict returns, but who have not yet built forecasting models or a portfolio optimiser.

Our summary: the method ranks assets by the signal, buys the top slice and shorts the bottom slice. It skips two hard steps, forecasting and optimisation, by assuming that a higher score means a higher expected return. If the relationship is not a straight line, the author prefers to reshape the signal rather than use a more complex model. The main weakness is :term:`turnover`: a plain ranking swaps positions even when the gain is smaller than the :term:`transaction cost`. The author sketches a refinement that favours assets already held, by making new entrants clear a cost hurdle. They also use the method as an :term:`overfitting` check, because a real effect should survive a change in the size of the top and bottom slices.

An undisclosed signal is backtested from 2020 to 2022, with assumed taker fees and spreads and only the 10-20 most liquid assets. The ranked version shows a 16.0% annual return, a :term:`Sharpe` ratio of 1.53 and a maximum drawdown of 6.9%. The author's proprietary cost-aware system shows 40.4%, 2.97 and 5.1% on the same signal. They credit most of the gain to handling costs better, not to a fancier model. The signal is not revealed and no split between in-sample and out-of-sample results is given, so the figures cannot be checked.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, February 7, 2023.

`Read the blog post <https://www.algos.org/p/ranked-ls-turning-a-formula-into>`__.

Continuous Trading
------------------

This article compares :term:`Continuous trading` with the common approach of rebalancing at the close of each bar. It is for researchers running medium-frequency portfolios who already know the usual steps from data to signal, forecast, portfolio and orders. It includes a Python example of a cost-aware optimiser.

Our summary: fixed intervals are simple, but they react late and make trades easy to anticipate. Other traders know that many portfolios rebalance on the hour or at the day's close. The alternative is to check the signal very often and trade only when it pays to do so. How often you evaluate and how often you trade become separate choices.

Cost control makes this workable. A new portfolio should replace the current one only if the expected improvement is larger than the :term:`Transaction cost`. Without that rule, constant updating creates excess :term:`Turnover` and drains returns. The author also suggests defining indicators by elapsed time instead of number of bars, keeping models as simple as possible, and netting trades between strategies that disagree.

The article reports no comparison between the two approaches, so the size of the benefit is not shown. The code runs on random numbers and only demonstrates the mechanics. Our reading: check the units before reusing it. The cost setting is described as 10 basis points, but its value equals 1%, or 100 basis points. The risk term also uses standard deviation where variance is normal. The approach needs finer data and more engineering than bar-based trading, which the author accepts can be the better choice when speed of deployment matters.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, November 27, 2023. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/continuous-trading>`__.

Shannon’s Demon and Fixed-Weight Rebalancing in a BTC and Cash Portfolio
------------------------------------------------------------------------

This working paper decomposes the terminal wealth of a 50/50 BTC and cash portfolio into price exposure and the effect of restoring its target weights. Its main comparator starts with the same allocation and holds the original quantities. That comparison measures the effect of rebalancing separately from the decision to hold some cash.

At 10 basis points per side, monthly rebalancing grew one unit of initial wealth to 2.1860, versus 2.0286 for the static portfolio. Annualised compound returns were 16.93% and 15.20%, with maximum drawdowns of 48.52% and 53.65% respectively. The monthly rule beat static holding in 21 of 48 overlapping one-year windows. The average difference across those windows was −1.68 percentage points.

The appendix uses daily opening marks from the Binance BTCUSDT spot archive from January 2021 through December 2025, with zero interest on USDT cash and mark-to-market valuation at the end. The report specifies trade dates, self-financing rules and cost assumptions for reimplementation. Its calendar sensitivity shows how much the result can change with the rebalance day.

By 贤二 (Xian’er, @dominolu), December 2026. The heading is an English translation.

`Read the paper <https://github.com/dominolu/quant-research/blob/main/strategies/STR-003/report.md>`__
