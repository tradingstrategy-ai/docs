.. meta::
   :description: Research papers and posts on risk management, Kelly criterion, position sizing, stop losses, and drawdown control.

Risk Management
~~~~~~~~~~~~~~~

Risk management in systematic trading encompasses the decisions that determine how much capital to risk on each position, how to set stop losses, how to target portfolio volatility, and how to protect against catastrophic drawdowns. The foundational framework is the Kelly Criterion — the bet size that maximizes long-run wealth growth — but practical applications typically use fractional Kelly due to estimation uncertainty and the catastrophic consequences of overbetting. Volatility targeting, which scales position sizes inversely to recent volatility, is the modern standard for multi-asset systematic portfolios.

This collection covers the theoretical foundations of optimal bet sizing (Kelly and its Bayesian extensions), empirical evidence on the practical use of stop losses and their costs, frameworks for position sizing across different risk metrics, and practical case studies in identifying and fixing broken risk targeting implementations. A persistent theme is the gap between theoretically optimal approaches and practically robust ones: Kelly provides the maximum growth rate but its sensitivity to estimation error makes fractional approaches universally preferred.

Related topics include :doc:`Portfolio Construction <./portfolio-construction>` for portfolio-level risk and allocation decisions, :doc:`Volatility Modeling <./volatility>` for the volatility forecasts that feed into risk-targeting formulas, and :doc:`Backtesting & Research Methodology <./backtesting>` for evaluating strategy robustness before deployment.

Risk Beyond Volatility: A Conditional Framework for Downside Harm and Capital Loss
-----------------------------------------------------------------------------------

Volatility remains the dominant operational proxy for risk in portfolio theory, asset pricing, and performance evaluation. Despite its widespread adoption, volatility treats upside and downside deviations symmetrically and abstracts away from the temporal and path-dependent nature of capital loss. This paper argues that these properties reflect not an economic definition of risk, but a modeling convenience rooted in early mean-variance theory.

The authors propose a conditional framework in which risk is defined as cumulative downside exposure relative to an explicit evaluation horizon and constraint set. This formulation captures both the magnitude and persistence of losses while preserving the asymmetry inherent in capital impairment. The paper shows that volatility-based metrics can misrank risk across strategies and assets exhibiting similar dispersion but substantially different drawdown dynamics.

By Ryan Nelson (The University of Tampa).

Mentioned by Ralph Sueppel in `this discussion <https://x.com/macro_synergy/status/2018955197045694601>`__: "Paper proposes an alternative to volatility where risk is defined as cumulative downside exposure relative to an explicit evaluation horizon... It captures both the magnitude and persistence of losses while preserving the asymmetry inherent in capital impairment."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5954796>`__

The Kelly Criterion and the Stock Market
-----------------------------------------

This paper provides a practitioner-accessible introduction to the Kelly Criterion applied to stock market investing, covering the derivation of optimal bet sizing from first principles and the practical modifications needed for continuous-time markets. The paper bridges the gap between the theoretical optimality of Kelly sizing and the pragmatic use of fractional Kelly in portfolio management.

`Read the paper <https://doi.org/10.1080/00029890.1992.11995955>`__

Portfolio Choice and the Bayesian Kelly Criterion
--------------------------------------------------

This paper develops a Bayesian extension of the Kelly Criterion that incorporates uncertainty about the distribution of returns, producing more conservative leverage recommendations than the classical Kelly formula when parameter uncertainty is high. The Bayesian Kelly framework naturally leads to fractional Kelly sizing as the optimal solution under uncertainty.

`Read the paper <https://doi.org/10.2307/1428168>`__

Leverage and Uncertainty
--------------------------

This paper analyzes optimal leverage for investors who face genuine uncertainty (Knightian) about the return distribution, as opposed to risk where probabilities are known. The results show that fat-tailed return distributions and parameter uncertainty jointly imply fractional Kelly as the robust optimal strategy, providing a theoretical justification for the empirical practice of using less than full Kelly sizing.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2925462>`__

Wasserstein-Kelly Portfolios
-----------------------------

Jonathan Yu-Meng Li (2023) proposes a robust version of Kelly portfolio optimization based on Wasserstein distributionally robust optimization. The investor chooses a log-optimal portfolio against the worst-case distribution within a Wasserstein ball around the empirical return distribution, turning the Kelly problem into a tractable convex program that is computationally efficient while explicitly addressing estimation error in the input distribution.

Our summary: this paper is a practical answer to the biggest weakness of Kelly sizing — sensitivity to the input distribution. Rather than asking the user to pick a fractional-Kelly multiplier or a tail exponent by hand, the Wasserstein-Kelly formulation lets the radius of the ambiguity ball do that work automatically, and the resulting program remains convex. It is a good modern reference for anyone who wants to keep the growth-optimal framing of Kelly but cannot accept how aggressively plug-in Kelly bets on noisy estimates.

Key metrics: empirical tests on financial data show that the Wasserstein-Kelly portfolio outperforms the traditional plug-in Kelly portfolio in out-of-sample evaluation across multiple metrics and delivers noticeably more stable allocations over time.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4372148>`__

Credit Spread News and Financial Market Risk
--------------------------------------------

This paper shows that credit spread news, defined by changes and absolute changes in corporate bond credit spreads, predict a substantial share of future variation in financial market risk. The author first documents a strong and robust predictive relationship between credit spread news and financial market risk, then investigates the economic mechanism underlying this relationship.

Both theoretical and empirical evidence highlight a central role for financial intermediaries' risk expectations in driving the predictive power of credit spread changes. The findings establish credit spread news as statistically significant and economically meaningful predictors of financial market risk, offering a practical signal for macro-oriented systematic traders.

By Fabrizio Ghezzi.

Mentioned by Ralph Sueppel in `this discussion <https://x.com/macro_synergy/status/2020764100608004604>`__.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5994074>`__

Debugging a Volatility Target Miss: Realizing 20% When Targeting 40%
----------------------------------------------------------------------

A deep dive into debugging why a systematic crypto trading model was realizing only 20% annualized volatility despite targeting 40%. The author walks through multiple hypotheses tested and rejected, illustrating the diagnostic process of understanding what a trading system is actually doing on the backend versus what it is supposed to do.

The article covers the allocation formula fix that ultimately solved the problem, showing the before-and-after equity curves. It emphasizes that understanding the gap between targeted and realized volatility is critical for systematic traders, as it directly impacts absolute returns even when risk-adjusted metrics like Sharpe ratio look acceptable.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/targeting-40-vol-and-only-getting>`__.

Implementing Dynamic Stop Losses in a Multi-Signal Trading Strategy
--------------------------------------------------------------------

Research Article #71 from Trading Research Hub. Examines how dynamic stop loss mechanisms can be implemented within a multi-signal trading strategy framework. Rather than using fixed stop loss levels, the approach adjusts stops based on changing market conditions and the interaction between multiple trading signals.

The article tests various dynamic stop loss implementations and their impact on strategy performance, analyzing the trade-off between protecting capital and avoiding premature exits.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/dynamic-stop-losses-in-a-multi-signal>`__.

A Framework for Deliberate Position Sizing and Exposure Control
---------------------------------------------------------------

Research Article #65 from Trading Research Hub. Presents a systematic framework for position sizing that emphasizes controlling portfolio exposures deliberately rather than letting them be determined by market conditions. The core principle is that a trader's exposures should be dictated by their risk management rules, not by market movements.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-4-step-framework-to-size-almost>`__.

Optimal Bet Sizing: From the Kelly Criterion to Trading Position Management
---------------------------------------------------------------------------

Research Article #52 from Trading Research Hub. Explores optimal position sizing through the lens of probability and bankroll management. Using the classic example of a biased coin flip game (60% probability of winning with 2:1 payoff), the article demonstrates why optimal bet sizing is crucial for long-term wealth growth.

The article connects concepts from gambling theory, including Kelly Criterion principles, to practical trading position sizing. It demonstrates through simulation how over-betting can lead to ruin despite having a positive expected value, and how fractional approaches to optimal sizing can balance growth rate with drawdown risk.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-optimal-betting-method-for-responsible>`__.

The Hidden Costs and Return Erosion of Stop Losses in Systematic Trading
------------------------------------------------------------------------

Research Article #48 from Trading Research Hub. A deep dive into the hidden costs and effects of using stop losses in systematic trading strategies. The study examines how different stop loss implementations affect overall strategy performance, using historical market events including Black Monday as context for understanding tail risk management.

The article challenges common assumptions about stop losses by quantifying their impact on both risk reduction and return erosion. Through systematic backtesting, it demonstrates the trade-offs involved in using stops.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/exploring-the-effect-of-stop-losses>`__.

Vol-Based Stops: Stop Leaving Money on the Table
-------------------------------------------------

A practical Python script for calculating volatility-adjusted stop-loss distances for index futures (NQ, ES) and ETFs (QQQ, SPY). The script runs daily, downloading VIX, VXN, VIX9D, and price data to determine the current volatility regime and compute appropriate stop distances and position sizes.

The approach uses a severity score derived from realized volatility, VIX momentum, and VIX acceleration. These features are ranked, weighted, and bucketed into four regimes: LOW VOL, NORMAL, ELEVATED, and EXTREME. For each regime, the script outputs the appropriate stop distance and number of micro contracts to trade at 1% risk, helping traders avoid the common pitfalls of using stops that are too tight in high-volatility environments or too wide in low-volatility environments.

By AlgoFlows.

`Read the article <https://x.com/algoflows/status/2019143439485661382>`__

Degrossing: Systematic Exposure Reduction to Tame Crypto Volatility
--------------------------------------------------------------------

Explores the concept of degrossing as a portfolio risk management technique for cryptocurrency trading. Degrossing involves systematically reducing gross portfolio exposure during periods of high volatility to protect capital.

The article explains how to balance idiosyncratic asset selection with overall volatility control, demonstrating how automatically reducing position sizes during volatile periods can protect a portfolio from catastrophic drawdowns. The technique is particularly relevant for crypto portfolios where unchecked volatility can quickly overwhelm even well-researched individual position decisions.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/crypto-portfolio-management-degrossing>`__.

The Math Needed for Position Sizing (Complete Roadmap)
------------------------------------------------------

A comprehensive guide to the essential math behind position sizing for systematic traders. The article walks through five position sizing methods in order of complexity: Fixed Dollar (almost never recommended), Fixed Percentage (the default starting point at 1-2% risk per trade), Equal Weighting for diversified portfolios, the Kelly Criterion (mathematically optimal but practically dangerous due to extreme sensitivity to estimation errors), and Volatility Targeting (the gold standard for multi-asset systematic trading).

For each method, the author provides the exact formulas, worked examples, and honest assessments of when to use or avoid them. The overarching principle: the best position size is one that lets you execute your strategy without emotional interference, which is often smaller than what the math suggests.

By Goshawk Trades (Mounir).

`Read the article <https://x.com/GoshawkTrades/status/2024873947414904842>`__

Why Volatility-Adjusted Sizing Matters More Than You Think
----------------------------------------------------------

An article on why most traders fail not because of bad signals but because of broken position sizing. The core argument is that trading a fixed number of contracts regardless of market conditions means volatility implicitly decides your risk — when volatility doubles, so does the danger of your position.

The article presents a volatility-adjusted sizing formula: Position Size = (Account × Risk%) / (ATR × Multiplier). This approach automatically scales positions down in high-volatility environments and up in low-volatility ones, keeping risk per trade consistent regardless of market regime.

By Algomatic Trading.

`Read the article <https://x.com/AlgomaticTrade/status/2028899660539281487>`__

A Survival-First Approach to Trading System Development
--------------------------------------------------------

An article framing markets as a survival game where the longevity of a portfolio determines its ability to capture favorable regimes. Using 2020-2021 as an example, the article argues that traders who preserved capital were the ones who profited from the massive bull market.

The article defines what constitutes a robust edge from a survival perspective: one that withstands minor market changes, survives different regimes, and can be exploited over long periods without catastrophic failure.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/survival-approach-to-developing-trading>`__.

Mastering the Calmar Ratio for Risk Analysis
---------------------------------------------

An educational article from Interactive Brokers' Quant News covering the Calmar ratio — a risk-adjusted performance metric that divides annualised return by maximum drawdown. The post explains the ratio's calculation, interpretation, and practical applications for evaluating trading strategies and fund performance.

`Read the blog post <https://www.interactivebrokers.com/campus/ibkr-quant-news/mastering-the-calmar-ratio-for-risk-analysis/>`__

Beyond the Average: Exploring Omega Ratio and Calmar Ratio
-----------------------------------------------------------

An article exploring two sophisticated investment performance metrics that go beyond traditional measures like the Sharpe ratio. The Omega ratio considers the probability of achieving a threshold return level, dividing gains above the threshold by losses below it and capturing the full return distribution without assuming normality. The Calmar ratio compares annualised compound returns to maximum drawdown.

By FasterCapital.

`Read the blog post <https://www.fastercapital.com/content/Omega-Ratio--Beyond-the-Average--Exploring-Omega-Ratio-and-Calmar-Ratio.html>`__

Advanced Trading Metrics: A 2026 Comprehensive Guide
-----------------------------------------------------

A definitive guide examining five essential risk-adjusted metrics for evaluating algorithmic trading strategies: Sharpe ratio, Sortino ratio, Calmar ratio, SQN (System Quality Number), and K-ratio. Each metric is presented with exact formulas, worked examples, professional benchmarks, and honest assessments of when to use or avoid them.

The guide provides a metric selection framework by trading profile: Calmar for conservative traders, Sortino for trend followers, SQN for scalpers, Sharpe for institutional fund managers, and K-ratio combined with SQN for system developers. A key warning: live Sharpe ratios typically run 30–50% lower than backtests.

By Rubén Villahermosa, Algo Strategy Analyzer.

`Read the blog post <https://algostrategyanalyzer.com/en/blog/advanced-trading-metrics/>`__

Optimal Betting Under Parameter Uncertainty: Improving the Kelly Criterion
--------------------------------------------------------------------------

This paper by Rose D. Baker and Ian G. McHale (2013, *Decision Analysis* 10(3):189-199) addresses the single biggest practical flaw in applying the Kelly criterion to real trading: Kelly assumes the edge (win probability / expected return) is known exactly, but in practice it is *estimated* from limited, noisy data. The authors derive the optimal bet fraction under that parameter uncertainty by integrating over the posterior distribution of the edge, and show it is systematically *smaller* than the naive Kelly stake computed from a point estimate — the less data you have, the more you should shrink the bet.

Our summary: this is the Bayesian-Kelly paper a systematic trader actually needs. It formalizes the folklore "use fractional Kelly" by deriving *how* fractional your sizing should be as a function of how uncertain your edge estimate is — turning an arbitrary 1/2- or 1/4-Kelly fudge into a principled shrinkage driven by the posterior. For crypto strategies, where edges are estimated on short, non-stationary samples and overbetting is ruinous, this is exactly the right framing: size from the posterior over your edge, not from the point estimate. Highly practitioner-relevant; pairs conceptually with the predictive-density foundation (Klein-Bawa) in the portfolio-construction file.

Data and code: a decision-theoretic paper with illustrative examples (including sports-betting and investment settings); no public code. Behind the INFORMS/*Decision Analysis* paywall — full PDF not retrievable in this run (browser and Sci-Hub unavailable); citation indexed for completeness.

Key metrics: the contribution is the closed-form/​numerical optimal bet fraction under parameter uncertainty and its shrinkage relative to full Kelly; the paper quantifies the growth-rate penalty of ignoring estimation risk rather than reporting a trading backtest.

`Read the paper <https://doi.org/10.1287/deca.2013.0271>`__

How Much Should We Get Paid for Skew Risk? Not as Much as You Think!
--------------------------------------------------------------------

Rob Carver challenges the long-standing trend-following defence that positive skewness compensates for a lower Sharpe ratio — and the mirror-image claim that negatively-skewed strategies (option selling, carry) must earn a large Sharpe premium. He builds a framework that prices skew in Sharpe-ratio terms by maximising the geometric mean of returns across different quantiles of the outcome distribution, then reads off indifference curves that hold long-run growth constant as Sharpe and skew vary together.

The method is deliberately brute-force: synthetic returns are generated with controlled skewness and kurtosis at a fixed Sharpe ratio, bootstrapped across leverage levels, and the leverage that maximises geometric return is found at the median (for a Kelly investor) and at the 10th percentile (for a conservative investor). The headline result is that skew is worth far less than the industry assumes — at most around 4 Sharpe basis points to move all the way from a skew of -3 to +3, with lower-tail risk worth perhaps 5 basis points and conservative investors valuing skew even less. Optimal leverage does rise with positive skew, but only modestly. The practical takeaway: understanding skew still matters for sizing leverage, but you should not sacrifice meaningful risk-adjusted return chasing it — while remaining wary of strategies (LTCM-style) that hide severe negative skew behind low volatility.

By Rob Carver.

`Read the blog post <https://qoppac.blogspot.com/2025/02/how-much-should-we-get-paid-for-skew.html>`__

The Excess Return Stayed at Home, the Defence Travelled Better
--------------------------------------------------------------

Michael Trequattrini reports on adding a defensive overlay to a balanced portfolio core (built in earlier work with inverse volatility and volatility targeting), motivated by the observation that market crises are not interchangeable: in 2008 treasuries protected the portfolio, in 2022 they became one of its main sources of losses, and during covid the main challenge was the speed of the shock. Because no single defensive signal handles all three, the overlay combines two different types of information — structural fragility, measured through equity-bond correlation, changes in that correlation and equity volatility; and the portfolio trend, measured by comparing the core portfolio's NAV with its moving average. The final rule, called D3, does not try to decide which signal is correct: it simply selects the more defensive exposure suggested by the two.

The empirical arc is a clean walk-forward transferability test. In the US development sample, D3 cut maximum drawdown from approximately -16.2% to -9.6%. The specification was then frozen and tested on other markets without changing the rules: in emerging markets it reduced maximum drawdown from approximately -21% to -12.5% while improving the Sortino ratio from 0.75 to 1.00. By contrast, a more ambitious strategy designed to improve Sharpe failed its test in developed markets outside the US. The headline conclusion — defence transfers better than excess return — is that the ability to reduce deep losses appears more stable across markets than the ability to consistently generate higher CAGR or Sharpe, and a strategy that reduces the probability investors abandon it at the worst moment can be more useful than one with higher average returns. As the author puts it, the most robust result was not a steeper equity curve but an equity curve that was harder to break.

By Michael Trequattrini.

`Read the post <https://www.linkedin.com/posts/mich97_the-excess-return-stayed-at-home-the-defence-ugcPost-7485282498445340672-0E_s/>`__.

Pyramiding Behaves Very Differently Across Trading Models
------------------------------------------------------------

A short LinkedIn post arguing that scaling into a position is not a neutral sizing choice but one whose sign depends on the payoff distribution of the model underneath it. The case against pyramiding a trend follower is that such models live on rare outlier moves, so adding later in a trend means buying at progressively worse prices, concentrating risk after volatility has already expanded, increasing dependence on whatever remains of a rare winner, and losing more when the breakout reverses. Mean-reversion models can respond in the opposite direction, because later entries benefit from a larger overshoot and a better average price.

The evidence offered is a single test on Binance futures, described as a daily portfolio backtest: three long models sharing the same exit, each entering at a deeper level than the last. Staging the entries is reported to improve expectancy in every test and the Sharpe ratio in almost every test. The attached chart gives the per-model numbers — expectancy, defined as mean net return per trade, rises monotonically from 1.09% to 2.51% to 3.94%, while the annualised Sharpe ratio goes 1.28, 1.64, 1.40. The conclusion drawn is that pyramiding should match the model's payoff distribution, since the same position-sizing rule can improve one model and weaken another.

**Our reading.** The chart is more interesting than the headline and quietly qualifies it. Expectancy increases with entry depth without exception, but risk-adjusted return does not: Sharpe peaks at the middle model and falls at the deepest one, which is the concrete content of "almost every test". Selecting on expectancy alone would pick the deepest entry; selecting on Sharpe would pick the middle. That divergence is what you would expect if deeper thresholds fire less often and require a longer adverse excursion before they trigger, so per-trade edge improves while the capital works less and the path gets worse. The underlying asymmetry the post identifies is nonetheless sound and worth stating plainly: in mean reversion the edge is a function of displacement from fair value, so the signal strengthens as price moves against you and a deeper entry is genuinely a better entry; in trend following the edge is conditional on continuation, so each added unit raises the cost basis precisely when the remaining move is shorter.

Two gaps limit how far this travels. Adding at successively deeper levels is martingale-adjacent — it improves the average entry price at the cost of a fatter left tail, because the trade where reversion never arrives is now a larger one — and neither expectancy nor Sharpe captures that well; no drawdown, tail statistic or stop rule is reported. And the chart shows the three entry thresholds compared side by side rather than the combined staged position, so the statistics of the pyramided book itself are not actually shown. Sample period, universe composition beyond "Binance futures", trade counts and cost assumptions are all unstated.

By Pavel Kýček (ROBUXIO).

`Read the post <https://www.linkedin.com/posts/pavelkycek_pyramiding-behaves-very-differently-across-share-7500123164837085184-xTB-/>`__

ML-Optimized Dynamic Position Sizing for Trading Strategies
-----------------------------------------------------------

A practical demonstration of how machine learning can enhance a baseline trading strategy — not by changing the entry/exit logic, but by optimising position sizing. In a walk-forward out-of-sample test, the baseline and ML-optimised versions share a nearly identical 70% win rate and similar trade counts, yet the ML version delivers +83% higher total return (in R-multiples) while cutting maximum drawdown by 46%.

The edge comes from dynamic, conviction-weighted position sizing. The ML model assigns a probability to each trade and scales risk accordingly: 1.0R at 50–60% conviction, ramping to 2.5R above 70%. Crucially, the model also scales *down* in low-conviction environments, staying small during losing streaks and pressing only when the statistical edge is highest. The result is an asymmetric risk profile — bigger bets on the best setups, smaller exposure during drawdowns — demonstrating that ML's value in systematic trading can lie in bet sizing rather than signal generation. Built with a custom Python pipeline using Scikit-Learn.

Mentioned by `@Eddie_Fibonacci <https://x.com/Eddie_Fibonacci>`__ in `this discussion <https://x.com/Eddie_Fibonacci/status/2037875563180741006>`__.

`Read the post <https://x.com/Eddie_Fibonacci/status/2037875563180741006>`__

The Unreasonable Effectiveness of Volatility Targeting — and Where It Falls Short
---------------------------------------------------------------------------------

Part 1 of an investigative series on how quantitative risk management can enhance risk-adjusted returns. The post explores volatility targeting — a technique for maintaining consistent portfolio volatility through active exposure adjustments using inverse volatility scaling, where exposure decreases as an asset becomes more volatile. The author describes it as "among the very few effective, universal techniques in quantitative finance," alongside diversification.

A central paradox emerges: while high-volatility periods historically produce higher forward returns, volatility targeting paradoxically improves risk-adjusted performance by reducing exposure during these periods. The explanation lies in volatility drag — the mathematical distinction between cumulative returns (multiplicative) and average returns (additive). Applying volatility targeting to the S&P 500 typically yields 10–20% improvements in risk-adjusted returns. However, the author identifies critical blind spots: low-volatility regimes can mask systemic risks when market liquidity structurally declines, leverage across the financial system remains elevated, or implied volatility reaches historically suppressed levels. The August 2024 market disruption exemplified how synchronized de-leveraging events can overwhelm volatility-targeting protections. The post proposes incorporating forward-looking, exogenous risk factors alongside historical volatility metrics. An open-source Python package called "risklab" is referenced for transparent implementation.

By Mark Aron Szulyovszky.

`Read the blog post <https://blog.unravel.finance/p/the-unreasonable-effectiveness-of>`__

A Stop Is What Happens When the Loss Budget Runs Out
----------------------------------------------------

D2 Finance, which says it has run stops for ten years across a prop desk, a hedge fund and, since 2023, vaults, replies to a thread by `@DeepDishEnjoyer <https://x.com/DeepDishEnjoyer/status/2117684814073446460>`__ arguing that "calculating a stop loss" is nonsense. That thread allows only two reasons to leave a trade you still believe has positive expectancy: changed margin or value-at-risk concerns, and an orthogonal signal that the trade has gone bad, such as evidence of adverse selection. The rest it dismisses as retail comfort. D2 answers that the first reason already is a stop. A stop says nothing about whether the asset is good. It is what happens when the loss budget runs out, and that decision is made in advance, while you can still think straight.

The argument runs on two constraints. Every dollar of drawdown comes off a finite loss budget, and realised volatility tends to rise as a position moves against you, so the vol-scaled size you may hold shrinks at the same time. The stop is the level where both bind at once, set as sigma times a horizon times a multiplier: the point where the remaining budget no longer covers the next move. The second reason is treated as the same decision taken at design time. A mean reversion thesis that expects the adverse move gets a wider stop, and anything the thesis does not cover fires it. For capital run under a mandate, the post adds that holding on conviction would replace the investors' loss tolerance with the manager's. Its example is the hXXI vault, which stopped its long delta at 76K in the March selloff, a 23% BTC drawdown, and closed the epoch within 30 bps, while the unstopped book would have carried long delta to 66K. The accompanying image shows the sizing rule behind this: below half Kelly, computed on live equity and re-marked daily, with the stop being where that rule fires all at once.

The post also states the costs and limits of a stop. It is not a put, because it pays for the floor in forgone rebounds rather than premium, and it can gap. Both sides agree that chart-level stops with no volatility input are theatre, that a stop inside the bid-ask noise is a donation to the market maker, and that a stop wider than the position's maximum loss is not a stop. D2 concedes the discretionary view works for one person trading their own money with no mandate. The hXXI figures are the vault manager's own and cover a single event, so they illustrate the mechanism and do not measure it.

By `D2 Finance <https://x.com/D2_Finance>`__.

`Read the post <https://x.com/D2_Finance/status/2117977100665696546>`__

Functional Tensor Trains for High-Order Greeks and Exposure Tails of Multi-Asset Structured Products
----------------------------------------------------------------------------------------------------

This JPMorganChase paper replaces Monte Carlo for worst-of Phoenix autocallables with a deterministic backward solve that stores the continuation value as an hp functional tensor train (hp-FTT), with piecewise-polynomial cores split at the barriers. One solve gives Greeks to third order and the potential future exposure (PFE). On monthly notes on three to five assets, Monte Carlo stays cheaper for deltas at 1% accuracy, hp-FTT is cheaper for third-order Greeks, and at 0.1% hp-FTT is cheaper for every Greek the authors could check.

The worst performer is above a barrier exactly when every asset is, so each event is a rank-one product of one-asset indicators, applied exactly because barriers are panel edges. Given one common factor the assets move independently, so a transition smooths each core separately, with 12 Gauss-Hermite nodes as a shared bond. Greeks integrate the derivatives of the first step's density against the stored surface, so the factor s^-k that inflates a sampler's variance multiplies surface error instead, and each extra digit costs a few modes. At three assets the price and five Greeks at 151 spots took 0.6 core-seconds after a solve of 13.

At three assets an uncompressed array on the same mesh is a strong competitor, with cross-speed ratios at 1% of 614 and 95 under the two models, against 336-424 and 155-214 for the tensor; at five assets it would need 269 gigabytes. Nested Monte Carlo wins loose exposure targets because the surface build is a fixed cost, but its inner noise biases the quantile, and with a jackknife its error falls only as cost^-0.40 to cost^-0.47.

Neither model is calibrated, and the authors note that local volatility misprices the forward smile. Stochastic local volatility is their next test, stochastic volatility may favor the sampler, and the solver has run on neither. Vega and vanna are future work. Ratios compare CPU work on one machine, with no GPU timing or hedged profit-and-loss test. Tolerances were chosen with deep Monte Carlo; choosing them from two solves a decade apart multiplies the solver's charge by about four.

**Data and code.** The main results are simulations with no market data: a 3-year note with autocall, coupon and protection levels of 1, 0.8 and 0.7, a 12% annual coupon, rate 3%, sigma = 0.2 and rho = 0.5, under geometric Brownian motion and local volatility sigma(x) = min{max{0.2 exp(-0.6 x), 0.05}, 1}. Appendices measure factors on daily returns of 119 US large caps and price an indicative GOOGL, JPM and WMT term sheet, with no cost comparison. Runs used Julia on one Apple M4 Max laptop. The paper links no code repository, so the timings cannot be reproduced directly, although the contract and model parameters are stated in full.

**Key metrics.** The paper reports compute-cost ratios, Monte Carlo core-seconds over tensor core-seconds at a relative error target, with the tensor charged a full solve for one Greek at one spot; above 1 the tensor is cheaper. There is no annualized return, Sharpe, drawdown or win rate, and no in-sample or out-of-sample split. Unless stated, ratios are against the tuned likelihood-ratio estimator at log-spot -0.10 with monthly observation.

- Geometric Brownian motion, three assets, 1%: delta 0.044-0.056, gamma 1.1-1.2, speed 13-17, cross-gamma 13-14, cross-speed 336-424.
- Geometric Brownian motion, three assets, 0.1%: delta 3.0-3.4, gamma 86-109, speed 928-1,172, cross-gamma 884-1,011; cross-speed is not scored because the reference does not resolve it.
- Geometric Brownian motion, five assets, 1%: delta 0.035-0.045, gamma 0.67-0.92, speed 4.2-6.4, cross-gamma 4.2-7.2, cross-speed 215-323. Costing Monte Carlo from measured runs moves this gamma to 1.7-2.3. Against bump-and-reprice on conditioned paths, cross-gamma is 0.38-0.65.
- Local volatility near the continuum limit, three assets: delta 0.051-0.054 and cross-speed 132-151 at 1%; delta 4.6-5.1 and speed 3,085-3,551 at 0.1%.
- Pathwise delta estimator, five assets, geometric Brownian motion, 0.1%: 0.82-1.2, level with the tensor, which is 3.3 to 18 times cheaper at 0.05%.
- Ten assets, geometric Brownian motion: speed 1.5-2.6 at 1% and delta 0.36-0.63 at 0.1%, with a solve of 1,044 core-seconds at rank 130 and tolerance 10^-8.
- Six observation dates, five assets: Monte Carlo conditioned on the common factor reaches 1% on every Greek in at most 1.1 core-seconds, 2.3 to 7.3 times less than the tensor's charge.
- PFE at 97.5% at month 18, errors in % of PFE - EE, geometric Brownian motion only: Monte Carlo is cheaper at 1% by 10, 13 and 15 times at three, four and five assets; the tensor is cheaper at 0.1% by at least 11, 6.0 and 4.3 times. With a surface already built for the Greeks it is at least 73 to 424 times cheaper at 0.1%.
- Agreement under geometric Brownian motion: 36 comparisons of the tightest solve with the deepest runs, 4.3 x 10^9 to 5.3 x 10^10 samples, give a root-mean-square z-score of 1.05, largest 2.2.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2117506833132732508>`__, who notes that the main experiments assume a stylized local-volatility model with constant equicorrelation and a common market factor, while market autocallables exhibit stochastic volatility, forward-skew dynamics and changing correlations; the paper runs that setup alongside geometric Brownian motion, and the authors themselves flag that neither model is calibrated and that stochastic volatility is untested.

By Javier Lopez-Piqueres, Atithi Acharya, Yue Sun and Niraj Kumar.

`Read the paper <https://arxiv.org/abs/2610.42119>`__

Expected shortfall estimation and capital coverage under overlapping scenarios
------------------------------------------------------------------------------

This paper tests order-statistic expected shortfall (ES) estimators built for independent samples on 250 overlapping 10-day P&L scenarios, the construction used for market risk capital under the Fundamental Review of the Trading Book. Six estimators from the EBA catalogue and a VaR benchmark are compared on simulations and market data. The authors find that overlap shifts ES estimates systematically downward and weakens capital coverage, that serial dependence acts in the same direction and that heavy tails amplify both.

The central metric is the safe confidence threshold (CT), the lowest ES level at which the position plus reserve is acceptable, with a 2.5% target. Aggregating to 10 days also moves the target law closer to Gaussian, so the authors say dependence is isolated only in the Gaussian case. There, 250 overlapping observations match the variance of about 57 independent ones for estimator #1, a figure that covers only the variance penalty.

Serial dependence alone reproduces much of the damage: estimator #1 on non-overlapping GARCH-norm-1 data has a mean bias of -10.7%, worse than the -6.7% on overlapping Normal data. No estimator is best overall, and with heavy tails, dependence and overlap together even the conservative #5 and #6 stay outside the safe zone (CT at or below 5%). The authors judge re-weighting unlikely to suffice and offer no replacement estimator.

On market data, daily CT lies above every i.i.d. curve and below the GARCH curves. Under overlap, the Gaussian and Student-t5 curves stay below the lower end of the market boxes, so the authors advise validation simulations that combine heavy tails with serially dependent volatility. The ES-to-VaR ratio moves little because overlap affects both estimates through the same channel, so clearing the 0.9 floor says little about capital adequacy. True ES is unknown on market data, and dependence and shape effects cannot be separated there.

**Data and code.** Simulations use K = 10^6 samples of n = 250 from Gaussian, Student-t, generalized Pareto and normal-inverse Gaussian laws and four GARCH(1,1) models. Market data are twelve daily risk-factor series across rates, credit, equities, FX and commodities over 2010-2025 (SOFR from 2018) and 4024 daily returns for 99 Fama-French portfolios, from public sources. Anonymised ECB bank P&L data only check tail characteristics. The paper links no code repository, and the public-data results can be rebuilt in principle from the stated design.

**Key metrics.** The paper reports estimation accuracy and capital coverage. It tests no trading strategy, so there is no annualised return, Sharpe ratio, drawdown or win rate.

- Estimator #1 mean bias (SB), non-overlapping to overlapping simulated data: Normal -1.4% to -6.7%, GPD(xi = 1/3) -2.0% to -20.6%, GARCH-t-1 -10.8% to -21.1%.
- Estimator #1 CT, same comparison: Normal 3.0% to 5.5%, GPD(xi = 1/3) 3.5% to 9.3%, GARCH-t-1 6.1% to 9.8%, against a 2.5% target.
- Simulated averages across static distributions and estimators #1-#6: CT from about 2.91% to 6.95%, and UP5, the probability of estimating below 95% of true ES, from about 40.7% to 65.8%.
- Twelve risk factors, median realised CT: 4.0% (#1) to 3.2% (#6) on daily returns, against 8.0% (#1) to 7.2% (#6) on overlapping 10-day returns.
- Excluding SOFR and the US 1M Bill, realised CT spans 2.6-5.7% daily and 3.6-11.6% under overlap. Those two series reach 5.8-16.3% daily and 14.0-20.5% under overlap.
- 99 Fama-French portfolios: CT clusters at 3-5% on daily returns, with medians of 8-9% under overlap and outliers approaching 11%.
- VaR benchmark, median realised CT scaled by 2.5 to the ES target: 2.8% daily to 6.0% under overlap. ES ends at 3.2 times its reference level against 2.4 for VaR.
- ES-to-VaR ratio, median across risk factors of the mean: 0.953 (#1) to 1.022 (#6) daily and 0.958 to 0.995 under overlap, with no series mean below the 0.9 floor.
- Regulatory backtest blind spot: the 1-day VaR estimator has a median exception rate of 1.1% against its nominal 1%, while the 10-day overlapping ES for estimator #1 secures the position only at 8.0% against a 2.5% target.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2117187131089068118>`__, who says the deterioration could be explained by overlap and Gaussian generated data. The experiments support overlap as a driver, alongside serial dependence and heavy tails, and do not support the Gaussian part: Normal data give the lowest overlapping CT and smallest bias of all simulated models, and median CT roughly doubles on market data, where nothing is generated.

By Martin Aichele, Igor Cialenco, Damian Jelito and Marcin Pitera.

`Read the paper <https://arxiv.org/abs/2610.41624>`__

Leveraged Long-Short Factor Bets Cannot Be Managed into Neutrality
------------------------------------------------------------------

A short practitioner post with no title of its own; the heading here is descriptive. Andreas Himmelreich argues that a highly leveraged long-short factor book cannot be risk-managed into true neutrality. The only real levers are sizing it down or paying for tail protection, and both erode the return the product is sold on.

He lists four reasons. "Beta-neutral" and "idiosyncratic" are model labels set before the fact, not stable properties of the market. Betas and hedge ratios estimated in calm periods drift in stress, often faster than the book can be rebalanced. Whether a position counts as idiosyncratic depends on the chosen factor set, universe and covariance estimate, and crowding among many funds holding the same "idio" names turns them into a shared liquidity factor. Finally, OLS correlation describes the conditional mean, not the tail: two legs can look uncorrelated while their joint losses in a sell-off are high, and that tail dependence is exactly the scenario that hurts a long-short book. The post is an argument without data or backtests.

In a `follow-up <https://x.com/GfI_Himmelreich/status/2120124170365173848>`__ he adds that the same limit applies to long-only AI factor models. They can handle most market regimes, but when correlations go to one in a crash, a total-return portfolio falls with the market.

By Andreas Himmelreich (Systematic AI Investing Portfolios).

`Read the post <https://x.com/GfI_Himmelreich/status/2120059829242744856>`__.

Your Returns Aren't What You Think
----------------------------------

Explains the difference between levered beta and true alpha. The examples are the traders who blew up after the 2020-2021 bull market, and Jesse Livermore: their returns came from amplified market exposure rather than skill, so the same leverage magnified their losses when the trend reversed.

Pedma suggests measuring the correlation of strategy returns with market returns to estimate how much of the performance is beta. Traders should understand, measure and manage that exposure so it doesn't destroy them in drawdowns, rather than try to eliminate beta entirely.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/your-returns-arent-what-you-think>`__.

Dynamic Semiparametric Models for Expected Shortfall (and Value-at-Risk)
------------------------------------------------------------------------

Andrew J. Patton, Johanna F. Ziegel and Rui Chen build dynamic models for expected shortfall (ES), the risk measure that Basel III puts at the centre of market risk capital. The paper appeared in the Journal of Econometrics in 2019. ES is not elicitable on its own: no loss function has the true ES as its unique minimiser. The authors use the result of Fissler and Ziegel (2016) that ES and VaR are jointly elicitable. They model the two together, estimate the models by minimising the joint loss, and compare out-of-sample forecasts with GARCH and rolling-window models on four equity indices.

Our summary: the paper uses one member of the Fissler-Ziegel (FZ) loss family, called FZ0. If VaR and ES are both negative, FZ0 is the only FZ loss whose loss differences are homogeneous of degree zero. It therefore has no tuning parameters and suits Diebold-Mariano tests. Its VaR part behaves like the quantile "tick" loss and its ES part like the QLIKE volatility loss. The new models follow the generalized autoregressive score (GAS) framework. The two-factor model lets VaR and ES move separately. The one-factor model drives both with one latent log-scale variable, so ES stays a fixed multiple of VaR. A GARCH(1,1) is estimated by FZ loss instead of maximum likelihood. A hybrid model adds the lagged log absolute return to the one-factor GAS update. Apart from regularity conditions, the models make no assumption about the return distribution. The authors prove consistency and asymptotic normality of the FZ estimator and give a standard-error estimator. In simulations, 95% confidence intervals cover about 0.88 to 0.96 for alpha of 5% and above, but coverage is too low at 1% and 2.5%. In the GAS models a return moves the forecasts only when it breaches VaR. On other days the forecasts revert to their long-run level. This gives smoother paths than GARCH but little information deep in the tail. The authors link this to GARCH variants ranking best at alpha of 1% and 2.5%. Competitors are rolling windows (plain historical simulation) and ARMA-GARCH with Normal, skew t or empirical residuals (filtered historical simulation). For a practitioner forecasting portfolio tail losses, FZ0 gives one score for joint VaR and ES forecasts. The paper shows that fixed rolling windows are clearly worse than any dynamic model, while the best dynamic models are hard to tell apart.

Data and code: the data are daily returns on the S&P 500, Dow Jones Industrial Average, NIKKEI 225 and FTSE 100 from 1 January 1990 to 31 December 2016, with 6,630 to 6,805 observations per series. The first ten years (January 1990 to December 1999) are used for estimation. Parameters stay fixed over the 17-year evaluation period from January 2000 to December 2016. Ten models are compared. They are rolling windows of 125, 250 and 500 days, ARMA-GARCH with Normal, Hansen skew t or empirical residuals, and the four FZ-estimated models. The main tables use alpha = 5%. Results for alpha = 2.5% are in the supplemental appendix and in a rank table. Simulations use a GARCH(1,1) data-generating process with Normal or skew t innovations, sample sizes of 2,500 and 5,000, and 1,000 replications. The paper states that a MATLAB toolbox for the article is available on Patton's research page (www.econ.duke.edu/~ap172/research.html). The paper does not say where the index data came from.

Key metrics: at alpha = 5%, the one-factor GAS model has the lowest out-of-sample average FZ0 loss for the S&P 500 (0.850) and the DJIA (0.791). The hybrid model is lowest for the NIKKEI (1.165) and the FTSE (0.859). The 500-day rolling window is worst on all four indices (1.023, 0.975, 1.318 and 1.056). The gaps between the best models are small. On the S&P 500, both GARCH with empirical residuals and FZ-estimated GARCH score 0.862. The S&P 500 Diebold-Mariano t-statistics show the one-factor GAS model beating all nine rivals. The gains are significant against the 125-, 250- and 500-day windows (3.60, 4.04 and 4.82), Normal GARCH (2.48) and the hybrid (2.05). They are not significant against skew t GARCH (1.79), GARCH with empirical residuals (1.53), FZ-estimated GARCH (1.62) or the two-factor GAS model (1.00). The paper reports no raw VaR hit rates. Instead, its backtests regress standardised VaR and ES residuals on lagged information, in the style of the dynamic quantile test, and the results are mixed at the 10% level. On the S&P 500 and DJIA, no model passes the VaR test. Only the two-factor GAS model passes the ES test (p = 0.170 and 0.319). On the NIKKEI, all seven dynamic models pass both tests and all three rolling windows fail. On the FTSE, all ten models fail both tests. Average ranks across the four indices (1 best, 10 worst) shift with alpha. At 1%, FZ-estimated GARCH (2.25) and GARCH with empirical residuals (2.50) lead. At 2.5%, the Basel ES level, the same two lead (2.00 and 2.25), while the one-factor GAS model averages 4.50 and the hybrid 6.00. At 5%, GARCH with empirical residuals (2.75) and the hybrid (3.00) lead. At 10%, the hybrid (2.00) and the one-factor GAS model (3.00) lead. The 500-day window has the worst average rank at every alpha. In-sample on the S&P 500 at 5%, a test that ES is proportional to VaR within the two-factor model gives p = 0.77. Estimation takes 44.8 seconds for the two-factor model and 0.59 to 1.34 seconds for the one-factor models. In simulations with Normal innovations, FZ estimation gives VaR and ES errors about 30% larger than maximum likelihood, and about 16% larger with skew t innovations. When tail dynamics differ from volatility dynamics, FZ's average error ratio to QMLE falls to 0.41 and 0.61.

By Andrew J. Patton (Duke University), Johanna F. Ziegel (University of Bern) and Rui Chen (Duke University).

`Read the paper <https://public.econ.duke.edu/~ap172/Patton_Ziegel_Chen_ES_dec18.pdf>`__

Optimization of Conditional Value-at-Risk
-----------------------------------------

The standard reference for optimising a portfolio on tail risk. Value at risk (VaR) is the loss that is exceeded only in, say, the worst 5% of cases. Conditional value at risk (CVaR), also called :term:`expected shortfall <Expected shortfall>`, is the average loss in those worst cases.

Our summary: VaR says nothing about how bad the losses beyond it are, and it is hard to optimise because it can have many local minimums. The authors show that CVaR can be minimised with a simple convex function, without knowing the VaR first. When the future is represented by a list of scenarios, the problem becomes a linear program that ordinary solvers handle quickly, even with many instruments. The same formula is now used as a loss function for training neural networks, because it can be averaged over a batch of samples.

Data and code: a three-asset example (S&P 500, long-term US government bonds and small-cap stocks) with normally distributed returns, and a portfolio of Japanese stocks and options for hedging. No code is provided, but the method is short enough to implement directly.

Key metrics:

- With normally distributed returns, minimising CVaR should give the same portfolio as minimising variance. With more than 10,000 quasi-random samples, the results agree to within 1%.
- Hedging the Japanese portfolio with four instruments together cut the 95% CVaR to about 37,000, against about 364,000 for the best single-instrument hedge.

The method is only as good as its scenarios. Few observations fall in the tail, so CVaR estimated from a short history is unreliable. The paper gives no trading returns.

`The authors' manuscript is available here <https://sites.math.washington.edu/~rtr/papers/rtr179-CVaR1.pdf>`__.

By R. Tyrrell Rockafellar and Stanislav Uryasev.

`Read the paper <https://doi.org/10.21314/JOR.2000.038>`__

Entropic Value-at-Risk: A New Coherent Risk Measure
---------------------------------------------------

The paper introduces entropic value at risk (EVaR), a stricter measure of tail risk than value at risk (VaR) or conditional value at risk (CVaR, or :term:`expected shortfall <Expected shortfall>`). It is the tightest upper limit on both that can be derived from the Chernoff inequality, a standard result that bounds the probability of extreme outcomes.

Our summary: for the same confidence level, EVaR is never lower than CVaR, so it is the more cautious choice. It can also be read as the worst expected loss across all probability models that are close enough to the assumed one, where closeness is measured by relative entropy. That makes it a natural fit when you do not fully trust your return model. It is a smooth function of the losses, which helps when it is used as an optimisation target. The cost is that it reacts strongly to extreme losses, and it is infinite for return distributions with very heavy tails.

Data and code: a theoretical paper. We did not find a code release from the author.

Key metrics: the abstract reports no trading results. Its main practical claim is that EVaR can be calculated efficiently for some problems where CVaR cannot. We could not get the full text, so this entry is based on the abstract and the general properties of the measure.

See also `Optimization of Conditional Value-at-Risk`_.

By Amir Ahmadi-Javid.

`Read the paper <https://doi.org/10.1007/s10957-011-9968-2>`__

Sustainable Investing and the Cross-Section of Returns and Maximum Drawdown
---------------------------------------------------------------------------

The paper asks whether the :term:`maximum drawdown <Maximum Drawdown>` of a stock over the next year can be predicted from company characteristics, and whether environmental, social and governance (ESG) scores help. It compares nine models, from linear regression to neural networks.

Our summary: drawdowns turn out to be much easier to rank than returns. The strongest predictors are past :term:`volatility <Volatility>`, stock-specific volatility and beta, so a large part of the result is the familiar low-volatility effect. The choice of model hardly matters, with linear regression nearly as good as the best machine learning model. ESG scores add little to the drawdown forecast.

Data and code: monthly US stock data for 1970-2019, about 2,717 stocks a month and 119 characteristics, tested over 2001-2019. The data is commercial and we did not find a code release.

Key metrics, 2001-2019, for equally weighted portfolios rebalanced once a year:

- The rank correlation between predicted and actual drawdown is 47.7% for the best model (XGBoost) and 47.1% for linear regression. It fell to about 25% in the 2008 crisis but stayed positive.
- The tenth of stocks with the lowest predicted drawdown: 11.2% annual return, 14.7% volatility, 11.8% average drawdown and a :term:`Sharpe` ratio of 0.68.
- The tenth with the highest: 10.5%, 29.0%, 31.4% and 0.27.
- The market: 11.0%, 20.2%, 18.4% and 0.49.

The low-drawdown stocks earned about the same return as the market with much less risk. That makes the forecast useful for screening and position sizing more than for finding higher returns.

By Lisa R. Goldberg and Saad Mouti.

`Read the paper <https://arxiv.org/abs/1905.05237>`__

Estimating the Universal Maximum Drawdown Function Using Deep Learning
----------------------------------------------------------------------

The paper trains a small neural network to estimate the :term:`maximum drawdown <Maximum Drawdown>` to expect from a return series, given its volatility, average return, time horizon and other statistics. Exact formulas exist only for simple random processes, and simulation needs a full model of how returns behave.

Our summary: one network replaces both. Trained with a squared error loss it estimates the average drawdown, and with other losses it can estimate the median or the 10% and 90% levels, which is what you would want for setting a drawdown limit. It could help answer a common question: is a strategy's current drawdown normal for its volatility and return, or a sign that something has broken? :term:`Volatility`, average return and time horizon matter most, followed by mean reversion and other long-term patterns. Skewness and fat tails matter less.

Data and code: simulated price paths and daily returns of Russell 3000 stocks. We did not find a code release.

Key metrics:

- Mean squared error on real stocks of 0.0018 in-sample and 0.0019 out-of-sample, which is a typical error of about 4 percentage points of drawdown (our conversion).
- On simulated Brownian motion the network closely matches the known formula.

The inputs describe the same period as the drawdown, so this is not a forecast. To use it ahead of time you must first predict volatility and return, which is the hard part. The paper also reports that the network reacts implausibly to some inputs and at extreme values. The author wrote it as a high school student, and it is a working paper on SSRN.

By Julia Xu.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5659950>`__

Hedging Crypto Exchange Risk - How/Where
----------------------------------------

This free post looks at how traders can protect themselves if a crypto exchange fails while holding their money. It was written in March 2023, a few months after the FTX collapse. It is useful both for firms that want to hedge and for individuals who want to know how the market prices this risk. The author says it is not a research article and that readers should do their own checks.

Our summary: protection is expensive because failures are rare, severe and hard to model. The author compares the options by cost, size and access. Private insurance can cover large amounts but is not open to individuals. Prime brokers, which stand between a firm and the exchanges, can take on the exchange risk for a fee. Event betting markets are open to smaller traders but usually have little :term:`Liquidity`. Credit default swaps, which pay out on a default, existed only as a small private market.

The post also describes improvised hedges. One example uses futures quoted in different currencies to protect against a :term:`stablecoin <Stablecoin>` :term:`Depeg`, with the difference in :term:`funding rates <Funding rate>` as the cost. For individuals, the main advice is simpler: keep assets that are not needed for trading off the exchange, and take wallet security seriously.

The author recalls one prime broker charging about 5% for major exchanges and 9% for Huobi. These are quotes from memory, already a month or two old at the time. Named firms, prices and availability are likely to have changed. The hedges are not tested with data. Our reading: hedges can fail when needed, because the counterparty may be hit by the same crisis.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, March 8, 2023.

`Read the blog post <https://www.algos.org/p/hedging-crypto-exchange-risk-howwhere>`__.
