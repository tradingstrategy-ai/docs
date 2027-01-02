.. meta::
   :description: Research papers and posts on algorithmic trading, execution, strategy development, live deployment, and operational aspects of systematic trading.

Algorithmic Trading
~~~~~~~~~~~~~~~~~~~

Algorithmic trading encompasses the full lifecycle of systematic strategy development: from theoretical research and backtesting through live infrastructure, execution, and ongoing operations. The gap between a profitable backtest and a profitable live system is substantial — execution costs, data pipeline failures, market capacity constraints, and the psychological challenges of trusting systems during drawdowns all require active management. The research here addresses both the theoretical frameworks for optimal execution and the practical realities of running automated trading at scale.

This collection covers optimal execution theory (Gârleanu-Pedersen on alpha decay and transaction costs, Lehalle-Neuman on signal-aware execution), practical case studies in execution cost reduction, infrastructure development for multi-asset portfolios, and the operational wisdom needed to run systematic trading as a business. A recurring theme is that execution-aware portfolio construction and robust live infrastructure are as important as signal research — a strategy that works in theory but generates excessive slippage or fails in production creates no value.

Related topics include :doc:`Backtesting & Research Methodology <./backtesting>` for strategy validation before deployment, :doc:`Portfolio Construction <./portfolio-construction>` for multi-asset capital allocation, and :doc:`Market Microstructure <./market-microstructure>` for the theoretical foundations of price formation and execution.

For complete worked examples of trading strategies and individual factors, see :doc:`Strategy Examples <./strategy-examples>` and :doc:`Factor Examples <./factor-examples>`.

.. _example-can-day-trading-really-be-profitable-evidence-from-opening-r:

Can Day Trading Really Be Profitable? Evidence from Opening Range Breakouts
---------------------------------------------------------------------------

This paper examines the profitability of opening range breakout (ORB) strategies applied to a filtered portfolio of high-activity U.S. stocks over 2016-2023. The study provides rigorous empirical evidence on whether intraday day trading strategies can generate risk-adjusted alpha after accounting for transaction costs.

Key metrics: the study reports a 2.81 Sharpe ratio and 36% annualized alpha for a 5-minute ORB applied to stocks with unusual pre-market activity from 2016-2023.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4729284>`__

151 Trading Strategies
----------------------

We provide detailed descriptions, including over 550 mathematical formulas, for over 150 trading strategies across a host of asset classes (and trading styles). This includes stocks, options, fixed income, futures, ETFs, indexes, commodities, foreign exchange, convertibles, structured assets, volatility (as an asset class), real estate, distressed assets, cash, cryptocurrencies, miscellany (such as weather, energy, inflation), global macro, infrastructure, and tax arbitrage. Some strategies are based on machine learning algorithms (such as artificial neural networks, Bayes, k-nearest neighbors). We also give: source code for illustrating out-of-sample backtesting with explanatory notes; around 2,000 bibliographic references; and over 900 glossary, acronym and math definitions. The presentation is intended to be descriptive and pedagogical. This is the complete version of the book.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3247865>`__.

Dynamic Trading with Predictable Returns and Transaction Costs
--------------------------------------------------------------

Nicolae B. Gârleanu and Lasse H. Pedersen (NBER Working Paper 15205, 2009; Journal of Finance, 2013) derive a closed-form optimal portfolio strategy when security returns are predictable and trading is costly. The optimal policy rests on two principles: "aim in front of the target" and "trade partially towards the current aim." The updated portfolio combines existing holdings with an aim portfolio that is itself a weighted average of the current Markowitz-optimal allocation and expected future allocations, with slower-decaying predictors receiving more weight.

Our summary: this is the canonical paper linking alpha signals, transaction costs, and optimal rebalancing in a tractable multi-period framework. Its most important insight is that with trading costs the optimal response to a signal is never to jump to the frictionless target portfolio; instead the investor trades partially toward a moving aim that already looks past the current signal and anticipates where the portfolio should be once the signal decays. That reframes position sizing as a control problem rather than a single-period optimization.

Key metrics: the authors derive the optimal trading rule in closed form and validate it on commodity futures, showing that the dynamic cost-aware policy produces better risk-adjusted returns than static Markowitz strategies that ignore transaction costs.

`Read the paper <https://www.nber.org/papers/w15205>`__

Incorporating Signals into Optimal Trading
-------------------------------------------

Charles-Albert Lehalle and Eyal Neuman (Finance and Stochastics, 2019) extend the optimal execution literature to include exogenous Markovian predictive signals alongside transient market impact. Building on the framework of Gatheral, Schied, and Slynko, they prove existence of an optimal strategy when a trader must liquidate a position while reacting to a signal that itself follows a Markov process, and they derive explicit solutions for the case of an Ornstein-Uhlenbeck signal.

Our summary: this paper is the natural companion to Gârleanu-Pedersen on the execution side. Rather than treating the trading schedule and the signal as separate problems, Lehalle and Neuman show that once you admit a predictive signal plus market-impact costs, the optimal trading rule is inherently continuous and state-dependent — there is no clean cutoff between "execution" and "alpha capture." It is the standard reference for anyone building signal-aware execution engines.

Key metrics: the authors empirically validate the model on nine months of tick-by-tick data from 13 European stocks, showing that order book imbalance has predictive power for future price moves and exhibits mean-reverting dynamics consistent with the Ornstein-Uhlenbeck assumption.

`Read the paper <https://doi.org/10.1007/s00780-019-00382-7>`__

On the Effect of Alpha Decay and Transaction Costs on the Multi-period Optimal Trading Strategy
-------------------------------------------------------------------------------------------------

Chutian Ma and Paul Smith (2025) study portfolio optimization for a single asset with long and short positions where transaction costs make frequent rebalancing unattractive and historical signal values carry predictive content. They frame the problem as an infinite-horizon Markov Decision Process and contribute a modified value iteration algorithm with a convergence proof, along with first-order approximations and asymptotic expansions for the optimal policy under small transaction costs.

Our summary: this is a recent refinement of the Gârleanu-Pedersen line of work, shifting the frame from closed-form linear-Gaussian solutions to dynamic programming under signal decay. For practitioners this matters because alpha decay is almost always the binding constraint in post-cost portfolio design, and the asymptotic formulas let you reason about how aggressively to trade as a function of the decay rate without simulating the full MDP.

`Read the paper <https://arxiv.org/abs/2502.04284>`__

Saving $200/Day in Execution Costs by Solving Market Capacity Constraints
--------------------------------------------------------------------------

A practical case study in dealing with market capacity constraints when scaling a trading strategy to larger capital allocations. The author describes hitting execution cost walls when increasing allocation to a strategy on a relatively new market, demonstrating the gap between theoretical backtesting and real-world execution.

The article covers the execution improvements built to reduce trading costs, showing savings of $200-400 per day on a single strategy. It reinforces that backtests are merely sanity tests and that managing execution costs is one of the most impactful optimizations a systematic trader can make, especially when scaling into new strategies and markets.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/when-scaling-bites-back-a-200day>`__.

Why Trading is the Wrong Term for Systematic Portfolio Management
-----------------------------------------------------------------

Research Article #72 from Trading Research Hub. Reframes how systematic traders should think about their activity. The piece argues that the common understanding of "trading" as buying and selling misses the deeper reality of what profitable systematic trading actually involves as a business and research endeavor.

The article explores the systematic trading process from a business perspective, examining how the research, development, and risk management aspects of running trading systems are fundamentally different from the popular conception of trading. This reframing has practical implications for how traders allocate their time and build their operations.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/trading-is-the-wrong-term-for-what>`__.

Building Systematic Trading Infrastructure: From Backtests to Live Deployment
------------------------------------------------------------------------------

Research Article #54 from Trading Research Hub. Bridges the gap between theoretical trading strategy research and practical live deployment. The author discusses the transition from generating equity curves in backtests to actually deploying capital on live strategies, addressing the infrastructure requirements for systematic trading.

The article covers the key components needed for a production trading system, including data pipelines, signal generation, execution management, and monitoring. It emphasizes that the real challenge of systematic trading is not developing strategies but building the reliable infrastructure needed to run them continuously in live markets with real capital at risk.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/building-systematic-trading-infrastructure>`__.

The Realities and Operational Challenges of Running Algorithmic Trading Systems
-------------------------------------------------------------------------------

An article providing an unvarnished look at the realities and challenges of algorithmic trading as a career. While algorithmic traders are freed from the daily grind of manual execution, the article argues that this freedom comes with its own unique set of challenges that can significantly impact a trader's operations and well-being.

The article covers the practical challenges facing algorithmic traders including system reliability, external risks such as exchange failures, infrastructure management, and the mental toll of monitoring automated systems. It serves as a realistic counterpoint to the glamorous portrayal of automated trading, providing valuable context for anyone considering building a systematic trading operation.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/navigating-the-high-seas-of-algorithmic>`__.

From Market Observation to Testable Hypothesis: Starting Steps of a Trading Model
----------------------------------------------------------------------------------

An educational article covering the foundational steps of building a trading model from an initial idea. The article emphasizes the importance of understanding why a strategy works before implementing it, warning against randomly combining indicators without a coherent thesis.

Using the analogy of an ice cream store misinterpreting seasonal patterns for product quality, the article illustrates how incorrect assumptions about market signals can lead to strategy failure. It provides a practical framework for translating a market observation into a testable trading hypothesis, representing the critical first step in systematic strategy development.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/starting-steps-of-building-a-trading>`__.

Setting Up Automated Email Alerts for Trading Scanners with SMTP
----------------------------------------------------------------

A technical guide on implementing automated email alerts from trading scanners using the Simple Mail Transfer Protocol (SMTP). The article covers the basics of SMTP as an email-sending protocol and its specific application in trading system infrastructure.

The guide provides practical implementation details for setting up real-time market alert systems that notify traders about significant events or conditions detected by their automated scanners. This infrastructure component is essential for systematic traders who need timely notifications without constantly monitoring screens, supporting both fully automated and semi-automated trading operations.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/smtp-for-trading-alerts-a-comprehensive>`__.

Multi-Model Diversification: Balancing Strategy Variety Against Over-Diversification
-------------------------------------------------------------------------------------

An article exploring the optimal approach to combining multiple trading strategies in a systematic portfolio. The piece examines the trade-off between diversification benefits from running many uncorrelated strategies and the operational complexity, research dilution, and diminishing returns that come from over-diversification.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/broadening-the-horizons-the-art-of>`__.

Understanding Directional Edge Decay and System Robustness in Trading
----------------------------------------------------------------------

An article unraveling the complexities of directional trading models, edge decay, and the quest for system robustness. The article explains how directional models willingly embrace directional risk exposure and rely on two foundational assumptions: directional persistence after position entry and sustained price movement triggered by the signal.

The article contrasts directional models with arbitrage approaches and discusses the unique challenges of maintaining a directional edge over time. It covers the concepts of edge decay, system robustness across market regimes, and how to build trading systems that remain profitable even as market dynamics evolve.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/navigating-the-market-maze-understanding>`__.

What Constitutes Genuine Edge in Financial Markets
---------------------------------------------------

An article breaking down the concept of trading edge from first principles, starting with the fundamental nature of markets as venues where buyers and sellers agree on prices. The article explains how the speed of modern financial markets often causes traders to overlook this basic dynamic.

The article provides a framework for understanding what constitutes genuine edge in trading, covering how to identify situations where the odds favor one side of a trade. It connects the fundamental market mechanics of buying low and selling high to the practical implementation of systematic strategies that can consistently exploit these opportunities.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/finding-edge-in-the-financial-markets>`__.

Building a Crypto Market Scanner in Python with Binance API
------------------------------------------------------------

A technical tutorial on building an automated cryptocurrency market scanner in Python using the Binance API. The article covers the practical implementation of a system that monitors a universe of crypto assets in real time, filtering for conditions that meet specific criteria for potential trading opportunities.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/how-to-build-a-crypto-market-scanner>`__.

Key Lessons from The Robot James on Quantitative Trading
--------------------------------------------------------

Research Article #24 from Trading Research Hub. A comprehensive compilation and analysis of key lessons from The Robot James, one of the most respected figures in online quantitative trading. The author spent nearly six hours reviewing publicly available content to distill the most important insights from an experienced practitioner.

The central theme revolves around finding profitable opportunities in uncompetitive niches, summarized by the principle of "doing useful things that suck." The article covers practical wisdom on systematic trading strategy development, risk management, and the business aspects of running a quantitative trading operation.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-24-the-robot-james>`__.

The Signal Types Needed for Trading
-------------------------------------

A comprehensive guide to the three signal types used in systematic trading: Binary, Ensemble, and Continuous signals. The article breaks down each type with practical examples and explains when to use each approach for building robust trading strategies.

Binary signals are the simplest form (ON/OFF), easy to implement but treat all signals equally regardless of conviction. Ensemble signals combine multiple weak learners using methods like Majority Voting, Equal-Weight Scoring, and Weighted Averaging to create stronger, more robust signals—based on Condorcet's Jury Theorem. Continuous signals output values on a spectrum (-1 to +1) that map directly to position size ("bet sizing"), allowing traders to express varying conviction levels and produce smoother equity curves. The article also covers critical concepts including the three sources of error in trading models (Bias, Variance, Irreducible Error), Bagging vs Boosting in financial applications, the Observation Redundancy Problem specific to financial data, and how these signal types connect in a complete trading pipeline.

By Goshawk Trades.

`Read the article <https://x.com/GoshawkTrades/status/2019810833904373805>`__

Building a Crypto Trade Execution Model in Python
-------------------------------------------------

A practical article covering the construction of a trade execution model in Python for cryptocurrency trading. The article moves beyond theoretical strategy development to address the real-world challenge of converting signals into actual market orders.

The article covers common execution challenges including handling API connections, managing order states, dealing with partial fills, and general tips for making execution code as robust as possible. It provides a practical foundation for traders looking to automate their strategy execution, bridging the gap between backtested strategies and live trading systems.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/building-a-simple-crypto-trade-execution>`__.

Transitioning from Discretionary to Systematic Crypto Trading
--------------------------------------------------------------

An article presenting a systematic approach to trading for traders struggling with consistent losses. Drawing from the author's personal experience of nearly two years of consistent monthly losses before turning things around, the article outlines the framework that made the difference.

The article covers the transition from discretionary to systematic trading, emphasizing the importance of having a defined process, proper risk management, and realistic expectations. It provides a practical roadmap for traders looking to adopt a more disciplined, rules-based approach to cryptocurrency trading.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/stop-losing-money-trading-today-a>`__.

The CoinAlg Bind: Profitability-Fairness Tradeoffs in Collective Investment Algorithms
---------------------------------------------------------------------------------------

Collective In vestment Algorithms (CoinAlgs) are increas-
ingly popular systems that deploy shared trading strate-
gies for investor communities. Their goal is to democratize
sophisticated—often AI-based—investing tools.
We identify and demonstrate a fundamental profitability-
fairness tradeoff in CoinAlgs that we call the CoinAlg Bind:
CoinAlgs cannot ensure economic fairness without losing
profit to arbitrage.
We present a formal model of CoinAlgs, with definitions of
privacy (incomplete algorithm disclosure) and economic fair-
ness (value extraction by an adversarial insider). We prove two
complementary results that together demonstrate the CoinAlg
Bind. First, privacy in a CoinAlg is a precondition for insider
attacks on economic fairness. Conversely, in a game-theoretic
model, lack of privacy, i.e., transparency, enables arbitrageurs
to erode the profitability of a CoinAlg.
Using data from Uniswap, a decentralized exchange, we
empirically study both sides of the CoinAlg Bind. We quantify
the impact of arbitrage against transparent CoinAlgs. We show
the risks posed by a private CoinAlg: Even low-bandwidth
covert-channel information leakage enables unfair value ex-
traction.

`Read the paper <https://arxiv.org/pdf/2601.00523>`__

A Quantitative Trading Strategy Based on A Position Management Model
---------------------------------------------------------------------

This paper establishes a quantitative trading strategy based on a position management model, applied to gold and bitcoin trading. The approach combines ARIMA time-series forecasting for price prediction with a position management framework that governs trade sizing and entry/exit rules. The authors develop differential autoregressive moving average models calibrated at different cycle times, finding that a 60-day data window produces the smallest prediction error, with the relative error of the average prediction value controlled at 0.003016. The position management model then uses these forecasts to determine optimal trade timing and allocation.

The strategy achieves an annualized rate of return of 25%, with accumulated income reaching $223,640.58 USD by September 10, 2021. Profitability and risk resistance are evaluated using Principal Component Analysis, and model validation via parameter variation confirms the solution is locally optimal and consistent with the initial parameterization. Sensitivity analysis shows that as initial commission increases or principal decreases, both trade count and returns decline gradually, confirming the model behaves as expected under parameter perturbation.

`Read the paper <https://www.researchgate.net/publication/367593705_A_Quantitative_Trading_Strategy_Based_on_A_Position_Management_Model>`__

Market Data Is Social Data: From Fractals to Topological Data Analysis
----------------------------------------------------------------------

A price is what two strangers agreed on for one instant before they disagreed again. This post argues that market data is fundamentally social data, and any model that ignores the human participants gets the tail behaviour wrong. It walks through four frameworks that all converge on the same conclusion.

First, the Gaussian random walk fails on four counts: real moves are larger than predicted, volatility clusters in time, price changes carry exploitable structure, and the distribution itself drifts across decades. Mandelbrot's multifractal model (1997) keeps the randomness but changes the geometry — the scaling exponent ζ(q) bends into a curve for real markets, meaning small and large moves follow different rules, and heavy tails are baked into the scaling rather than patched on. Second, sentiment analysis (Bollen et al. 2010) showed Twitter mood correlating with DJIA direction at 87.6% accuracy, but the post is properly skeptical: one sample, one period, no transaction costs — the mechanism (attention clusters cause volatility clusters) is more durable than the headline number. Third, topological data analysis (Gidea & Katz 2018) treats price history as a point cloud and measures its shape via persistent homology; persistence landscapes spiked before the 2000 and 2008 crashes, but this is an in-sample demonstration on known events, not a validated forecast. Fourth, Schadner (2021) applies multifractal fluctuation analysis to sentiment itself and finds the same fingerprint: long memory, fat tails, with persistence strongest when fear dominates — crashes are more structured than rallies.

The post's bottom line: all four lenses agree markets are social, fat-tailed, memory-laden, and prone to phase transitions. None of them is selling a forecast. The fractal-to-topology arc is a reason to respect the tails and size for them, not a crystal ball.

Related papers added alongside this post: :ref:`multifractal-model-asset-returns` in :doc:`./time-series`, :ref:`twitter-mood-predicts-stock-market` and :ref:`wisdom-of-twitter-crowds` below, :ref:`tda-landscapes-of-crashes` in :doc:`./time-series`, :ref:`giotto-tda-toolkit` in :doc:`./code-repositories`, and :ref:`persistence-market-sentiment` in :doc:`./volatility`.

By Ali H. Askar (Aligrithm).

`Read the blog post <https://aligrithm.com/market-data-is-social-data-from-fractals-to-topological-data-analysis/>`__.

.. _twitter-mood-predicts-stock-market:

Twitter Mood Predicts the Stock Market
--------------------------------------

Bollen, Mao, and Zeng analyse whether collective mood states derived from Twitter feeds can predict the Dow Jones Industrial Average. They parse tweets through OpinionFinder (positive/negative) and Google-Profile of Mood States (six dimensions: Calm, Alert, Sure, Vital, Kind, Happy), then test Granger causality and a Self-Organizing Fuzzy Neural Network on daily DJIA changes.

The headline result is 87.6% accuracy predicting daily DJIA direction, with a 6% reduction in Mean Average Percentage Error when the "Calm" dimension is included. The result should be treated with appropriate scepticism: it is one sample of one period (Feb–Dec 2008), one market, no transaction costs, and every degree of freedom that sentiment pipelines quietly burn. What survives the scepticism is the mechanism — volatility clusters because attention clusters — not the specific accuracy number. Published in the Journal of Computational Science, Volume 2, Issue 1, 2011.

`Read the paper <https://arxiv.org/abs/1010.3003>`__

.. _wisdom-of-twitter-crowds:

The Wisdom of Twitter Crowds: Predicting Stock Market Reactions to FOMC Meetings via Twitter Feeds
--------------------------------------------------------------------------------------------------

Azar and Lo investigate whether Twitter sentiment contains predictive information about stock market reactions to Federal Open Market Committee (FOMC) meetings. The paper addresses the natural scepticism about social media data quality — anyone can tweet about markets regardless of expertise — and shows that despite the noise, aggregate Twitter sentiment around FOMC announcements does carry signal about subsequent market moves.

The key contribution is demonstrating that the "wisdom of crowds" effect operates even in the noisy, self-selected population of financial Twitter: aggregation across many low-quality signals can still produce useful information. Published in The Journal of Portfolio Management, Volume 42, Issue 5, 2016.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2756815>`__

Forecasting Model Selection by Time Horizon
--------------------------------------------

A practitioner's heuristic for choosing forecasting models in crypto and other fast-moving markets: use XGBoost for horizons of 5 minutes and below, and Ridge regression for 15 minutes and above. The rationale is that short horizons benefit from the non-linear feature interactions XGBoost captures, while longer horizons reward the regularisation and stability of Ridge. As an intermediate approach, fitting non-parametric regressions per feature on top of Ridge can capture non-linearities without the overfitting risk of a full gradient-boosted model. A further refinement is to add a hypothesis test before fitting: only fit the non-parametric model for a given feature if the hypothesis validates, reducing the degrees of freedom burned and keeping the model closer to the simpler Ridge baseline.

This is a concise distillation of practical experience rather than a formal study, but it aligns with a well-known pattern in quantitative finance: simpler models tend to dominate at longer horizons where noise overwhelms complex interactions, while tree-based models can exploit richer structure in high-frequency data where the signal-to-noise ratio is higher.

Mentioned by `Stat Arb (@quant_arb) in this discussion <https://x.com/quant_arb/status/2064277274451697953>`__.

`Read the post <https://x.com/quant_arb/status/2064277274451697953>`__

A London-Session Continuation Model: 9.5 Years, 3 Markets, Frozen Rules
-----------------------------------------------------------------------

Oscar-K-Trader (@OKTrader14), a Netherlands-based day trader, shares a mechanical London-session continuation model summarised as "my whole trading style in one chart" — a single systematic strategy backtested over 9.5 years across three markets (the charts reference EURUSD, NAS100 and GER40). It is an ICT/"smart money"-style intraday setup, but frozen into fixed rules and run as a strategy tester rather than traded discretionarily. The stated appeal is transparency: real backtest trade lists with the equity curves attached, "not a signal service — just the system, with the receipts."

The rules, as described in the thread: take the higher-timeframe bias, wait for a pullback that sweeps liquidity into a 4H/1H fair-value gap, let the 5-minute structure shift back in the direction of the trend, and enter on the retest of that structure shift. The stop goes past the liquidity sweep, the target is a fixed R multiple, and every position is closed flat by night (no overnight risk). The edge is explicitly an asymmetric-payoff, low-win-rate design: across 1,343 trades, 62% move at least +0.5R in favour and 41% reach a full +1R, while the win rate is only 44% "low on purpose" — the winners are larger than the losers, which the author frames as "the whole game." A follow-up notes the indicator and strategy tester are built and a fully mechanical worked example was posted for a trade on 16 July.

The headline performance, on one account trading all three tickers: +251% trading through news events, or +163% if you sit out every FOMC / CPI / NFP day, with a maximum drawdown of about 12% and a worst single day over the full 9.5 years of −1.61%. As with any single-author, self-reported backtest of a discretionary-style setup rendered mechanical, the usual caveats apply — the numbers are the author's own and the concern is how faithfully the "frozen rules" capture what was historically a judgement-based read of liquidity and structure — but the thread is unusually specific about trade counts, R-distribution and the news-on/news-off split.

Posted by `Oscar-K-Trader (@OKTrader14) in this thread <https://x.com/OKTrader14/status/2079969531133415929>`__.

`Read the thread <https://x.com/OKTrader14/status/2079969531133415929>`__

Why the Optimal Path for a Hedge Fund Ends Up Looking Like a Prop Firm
------------------------------------------------------------------------

A two-post X thread by 0xFaust (@0xFaust12), a quant who describes himself as building a quantitative overlay from scratch inside a fundamental hedge fund, arguing that the hedge fund industry — single-manager long/short funds, the Tiger cubs, and eventually the multi-manager platforms — is structurally outcompeted by vertically integrated proprietary trading firms, Jane Street specifically. The argument is not that prop firms have better alpha but that they already own the risk-model, portfolio-optimisation and execution stack that a fundamental fund would have to build from nothing, and that the build is close to impossible for the fund to justify. The thread grew out of a quote-chain worth reading in order: Ethan Kho's excerpt from Alix Pasquet (Prime Macaya) on the three sources of investment edge — analytical, informational and behavioural — with Kho's gloss that the best hedge funds "sell one behavioural advantage twice: they don't panic sell ... and they can explain the drawdown well enough that you don't either. The fee is for confidence."

**The bearish case.** 0xFaust's first post takes Kho's framing and argues the confidence fee is running out. Most pods are playing a "fundamental mean-reversionary game" that a firm like Jane Street can subsume while extending its holding periods from hours to days and weeks, which puts it in direct competition with incumbent long-only and single-manager funds. The Tiger cubs are, in his view, the best positioned to harvest longer-horizon alpha because of their open mandates, but "so god awful at portfolio construction, market impact, risk management with little desire to change" that he doubts they will. His own experience building the overlay is that "the optimization, risk modelling, and optimal execution edge that the prop firms have is so much larger than most can even appreciate due to lack of technical understanding." The niche he sees is a fund with a Tiger-style mandate plus the technical ability to build risk models, an optimiser and an impact-aware execution layer without the drawdown limits and incremental style of the pods — "that is until the music stops." Asked how Jane Street does this, he offers a working theory: pushing stat-arb into longer horizons ("days → weeks stat arb + VC") and condensing the fundamental research process into an automatable problem, which he thinks is now tractable.

**The build-out argument.** The second post (labelled 1/2; no 2/2 had been posted at the time of cataloguing) walks the transition from the fund's side to show why it fails. A modal L/S fund has at most a data scientist and a software engineer of uncertain quality. To change, it must outlay significant capital for infrastructure and hire 1–2 real quant researchers and 1–2 real engineers — ideally also a risk quant and a microstructure quant — in a market where it will be outbid for top talent and where "mid to low quality is arguably worse than nobody," while convincing its LPs and GPs that the expense is not a red flag or strategy drift. Assuming that succeeds, the team must build or buy a risk model and a portfolio optimiser, only to discover that correct optimisation requires a calibrated market-impact model, which requires a dataset of the fund's own trades and the market's response to them, which will reveal that the fund has been overtrading without ever thinking about TCA, temporary or permanent impact — and that its long-horizon alphas would have a better transfer coefficient with short-term execution alphas overlaid. That leads to three walls: microstructure-scale research needs far more complex infrastructure and expensive data; it effectively needs a dedicated stat-arb signal team inside a medium- to long-term fundamental shop; and even with one, the fund is now trading against market makers and HFT firms with rebates and colocation it cannot afford. "What this optimal path ends up looking like is exactly a prop firm," which is why he expects the prop firms to outcompete "even the Citadels/Millenniums/Balys of the world." In the replies he goes further: on a long enough timeline even the top multi-managers are in trouble, and competing would take "something like Cit Sec needing to merge with Citadel the HF" to produce a vertically integrated risk-taking firm.

**The pushback.** The thread drew substantive disagreement. Loserstar argues the top three or four multi-strats have invested heavily in optimisation and execution research and are willing to change their objective function. @borkborkborkx makes the sharpest structural point: the decent pod shops already execute into a central risk book or market-making arm, so they are already vertically integrated and need no transformation. MatsuiHOF and ctsr reject the premise outright — a long/short fund's reason to exist is a differentiated research process or informational edge, and "long horizon LS HFs do not need any quants, never did and never will." @not_dsr raises corporate access as a fundamental edge that depends on firm type; 0xFaust replies that he is unconvinced, since features can now be extracted from unstructured management data, insider purchases, executives' prior track records, guidance hit rates and conference Q&A. Terminal Value notes some Tiger grand-cubs are trying to be thoughtful about risk and portfolio construction but lack the scale to hire beyond off-the-shelf tooling, and @aanalystbro adds that public equities are "low key dead" for smid-cap fundamental PMs, with the single managers running large private books alongside. On the supporting side, Agustin Lebron (author of *The Laws of Trading*, ex-Jane Street) calls the thesis "entirely correct," adding that the pod structure "induces incentives against tight collaboration" that disadvantages multi-managers against prop firms; Scott Phillips says he is building exactly this stack, "right down to the 2 kwants, 2 devs and one microstructure kwant"; and Hank Rearden suggests the claim is empirically testable — scaled frontier players should crowd out non-frontier alpha in the large-cap opportunities they share.

**Our reading.** The useful content is the dependency chain in the second post, which is a compact statement of why quantitative infrastructure is not modular: an optimiser is only as good as its impact model, an impact model needs the fund's own execution data, and once you have that data the rational next step is execution alpha, which drags a fundamental fund into a game it cannot win on speed or cost. That chain is the practitioner version of the Gârleanu–Pedersen result catalogued above in "Dynamic Trading with Predictable Returns and Transaction Costs" and "On the Effect of Alpha Decay and Transaction Costs on the Multi-period Optimal Trading Strategy" — slow alphas and fast execution signals are jointly optimised, and the transfer coefficient of a long-horizon signal depends on how it is traded — and of the breadth-and-correlation logic in :doc:`Breadth, Correlation, and Sizing <./portfolio-construction>`, where a firm with more independent signals and better sizing compounds a structural advantage. The weaker part is the conclusion. The thread does not distinguish between the cost of building this stack and the cost of renting it (prime brokers, execution vendors and risk-model providers exist precisely so that a fund need not), and the reply that the large pod shops already internalise flow into a central risk book undercuts the claim that they lack vertical integration. Nor does it engage with the behavioural edge that started the chain: if the hedge fund fee is for confidence during drawdowns, that is a product a prop firm trading its own capital does not sell and has no need to, so the two may be competing for alpha but not for the same clients. Read it as a well-argued statement of where the technical frontier sits and how far the median fundamental fund is from it, not as a forecast.

Root of the quote chain: `Ethan Kho (@ethanrkho) <https://x.com/ethanrkho/status/2099947930824098258>`__, September 15, 2026. First 0xFaust post: `"Increasingly secularly bearish on the hedge fund industry" <https://x.com/0xFaust12/status/2100704821108150762>`__, September 17, 2026, with replies. Quote-tweeted with agreement by `Agustin Lebron (@AgustinLebron3) <https://x.com/AgustinLebron3/status/2100842745074004157>`__ and `Scott Phillips (@ScottPh77711570) <https://x.com/ScottPh77711570/status/2100759902415438030>`__.

By 0xFaust (@0xFaust12).

`Read the thread <https://x.com/0xFaust12/status/2100743670651924652>`__.

Designing a Crypto Price Data Dashboard from Scratch
----------------------------------------------------

The first article in a series on building a multi-strategy portfolio from scratch, covering the design and implementation of a crypto price data dashboard. The author documents the process of building automated trading infrastructure from the ground up, starting with the most fundamental component: reliable price data.

The article covers practical aspects of connecting to exchange APIs, storing historical price data, and creating visual representations of market data. It serves as a starting point for traders who want to build their own automated systems, demonstrating that the process begins with proper data infrastructure before moving to signal generation and execution.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/designing-a-simple-crypto-price-data>`__.

Comparing Affordable Intraday Data Sources: TradeStation vs. Polygon vs. Alpaca
-------------------------------------------------------------------------------

A practical comparison of three affordable intraday data sources for retail algorithmic traders: TradeStation, Polygon, and Alpaca. The post evaluates each provider on cost, data quality, coverage, API usability, and suitability for backtesting intraday strategies. It helps retail traders navigate the often confusing landscape of market data providers and make an informed choice based on their specific needs and budget.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/comparing-affordable-intraday-data-sources-tradestation-vs-polygon-vs-alpaca/>`__.

Downloading Stock/ETF Market Data with Python and Alpaca API
------------------------------------------------------------

A step-by-step tutorial on downloading stock and ETF market data using Python and the free Alpaca API. The post walks through setting up the API connection, requesting historical price data at various timeframes, handling pagination, and storing the data for backtesting. This is a foundational building block for any Python-based trading research workflow, providing the data pipeline needed before strategy development can begin.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/downloading-stock-etf-market-data-with-python-and-alpaca-api/>`__.

How to Simulate Like a Quant Desk: Every Model, Every Formula, Runnable Code
----------------------------------------------------------------------------

A comprehensive, progressive tutorial on quantitative simulation techniques for prediction markets, structured as a narrative that builds from basic Monte Carlo to production-grade systems. The article starts with a simple coin flip analogy for Polymarket contracts, then develops increasingly sophisticated methods: Monte Carlo estimation of binary contract probabilities with confidence intervals, importance sampling for pricing extreme tail-risk contracts (achieving 100-10,000x variance reduction), and Sequential Monte Carlo particle filters for real-time probability updating during live events like election night.

The article then covers variance reduction techniques (antithetic variates, control variates, stratified sampling) that stack multiplicatively, copula-based dependency modeling for correlated prediction market portfolios (comparing Gaussian, Student-t, Clayton, and Gumbel copulas with vine copula extensions), and agent-based market simulation using zero-intelligence traders and Kyle's lambda for price impact. Each section includes runnable Python code. The final section outlines a five-layer production stack from WebSocket data ingestion through risk management and monitoring.

By gemchanger.

`Read the article <https://x.com/gemchange_ltd/status/2027744530124951831>`__

The Quant Playbook for Polymarket
---------------------------------

A comprehensive guide to six quantitative formulas that hedge funds use to extract edge from prediction markets like Polymarket. The playbook covers the LMSR (Logarithmic Market Scoring Rule) pricing model that powers Polymarket's AMM, the Kelly Criterion for optimal position sizing, Expected Value gap analysis for detecting mispricings, KL-Divergence for scanning correlated market arbitrage, Bregman Projection for multi-outcome arbitrage optimisation, and Bayesian updating for dynamic probability adjustment in fast-moving markets.

Each formula is presented with mathematical definitions, practical examples from real Polymarket contracts, Python code for implementation, and risk warnings. The author also outlines a system integration pipeline covering data setup via Polygon API, backtesting with walk-forward validation, deployment with cron jobs and Telegram alerts, and risk management using fractional Kelly sizing with drawdown stops.

Mentioned by `0xRicker in this discussion <https://x.com/0xRicker/status/2032798292128522327>`__.

`Read the post <https://x.com/0xRicker/status/2032798292128522327>`__

Opening Range Breakout (ORB) Strategy for NQ Futures
----------------------------------------------------

Rob (@BostonRobTrades) shares his implementation of an Opening Range Breakout strategy for NQ (NASDAQ-100) futures. The strategy trades the break of the first 15-minute range after market open at 9:30 AM, using VWAP as a directional filter: long when price breaks above the range and is above VWAP, short when price breaks below the range and is below VWAP. Entry triggers on a 5-minute candle close outside the range, with exits at end of day or on a 5-minute close back through VWAP or the opposite side of the range. Position sizing is 1–3 contracts, scaled by momentum, range size, and VWAP distance. The author claims a 15-year backtest on this logic.

The ORB concept is one of the oldest intraday strategies in the practitioner literature. Its theoretical basis is sound: the opening period concentrates the highest volume and institutional order flow of the day, and the resulting range reflects where the market aggregates overnight information into a price consensus. Breaking out of that range signals directional conviction. Academic support exists: Zarattini, Barbon, and Aziz (SSRN 4729284, 2024) demonstrate that a 5-minute ORB applied to a filtered portfolio of high-activity U.S. stocks achieved a 2.81 Sharpe ratio and 36% annualized alpha from 2016–2023. Earlier work by the same group on SPY intraday momentum (SSRN 4824172, 2024) showed 19.6% annualized returns and a 1.33 Sharpe from 2007–2024. Timely ORB strategies on five major index futures (DJIA, S&P 500, NASDAQ, HSI, TAIEX) achieved statistically significant 8%+ annual returns from 2003–2013 (IEEE Xplore, 2019).

However, several caveats apply to the strategy as described. First, raw ORB without stock or instrument selection filters has largely been arbitraged away on liquid index futures; the strongest recent academic results come from applying ORB to "Stocks in Play" (stocks with unusual pre-market activity), not broad index futures. Second, the 15-minute opening range is sensitive to regime: on low-volatility days the range is tiny and produces frequent false breakouts, while on high-volatility days the range is wide and the risk-reward deteriorates. Third, using a fixed number of contracts rather than volatility-adjusted sizing means outsized losses on small-range sessions and undersized positions on high-conviction setups; the post mentions scaling by range size and momentum but does not describe a formal risk model. Fourth, the VWAP confirmation filter adds value—it aligns the trade with institutional flow direction—but VWAP in the first 15 minutes is dominated by the opening print and is less informative than later-session VWAP. Fifth, no out-of-sample metrics, transaction cost assumptions, or drawdown figures are provided; a 15-year backtest claim without published equity curves, Sharpe ratios, or maximum drawdowns cannot be independently evaluated.

The broader intraday momentum literature provides context: Gao, Han, Li, and Zhou (Journal of Financial Economics, 2018) show that first-half-hour returns predict last-half-hour returns, consistent with the ORB thesis. Rosa (Journal of Futures Markets, 2022) finds intraday momentum strategies across 62 futures markets achieve Sharpe ratios of 0.87–1.73 at the asset-class level, with stronger performance during recessions. This suggests the ORB edge is real but regime-dependent and likely smaller on a single liquid instrument (NQ) than across a diversified futures portfolio.

Mentioned by Rob (`@BostonRobTrades <https://x.com/BostonRobTrades>`__) in `this discussion <https://x.com/BostonRobTrades/status/2046770986599461326>`__: "Here is a profitable trading strategy that works. ORB - Opening Range Breakout. I have seen many people teach strategies and concepts about trading the opening range but rarely a 15 year backtest on their logic."

`Read the post <https://x.com/BostonRobTrades/status/2046770986599461326>`__.

How to HFT
----------

yenwod's X article sets out a step-by-step syllabus for building a minimal high-frequency trading stack and deploying it on decentralised crypto perpetual exchanges, starting with Hyperliquid and later adding Lighter. The author expects it to take a strong programmer who is new to trading a couple of months, and warns it is unlikely to pay right away.

Our summary: the core design principle is "packets in → state machine → packets out", with all nondeterministic code pushed to the edges. The first steps build a single-threaded connector that logs every TCP connect and close, HTTP request and response, and websocket message to an append-only file with local timestamps. Third-party libraries are used only for "sans-io" parts such as TLS and websocket framing, and async language features are avoided. A state machine consumes events from that file, and a *replay* mode must reproduce the live output exactly; for example, time comes from the event rather than the system clock. Actions (place, cancel, nothing) are logged before they are sent, so a live session can be replayed and its actions checked against the log. Later steps rewrite the networking as an epoll reactor (or mio), add a one-second timer event, kernel timestamps and a queue abstraction (with a TODO to implement a Chronicle-Queue-style transport). The monolithic state machine is then split into three: state tracking (books, own orders, balances), the desired-quote strategy, and a reconciler that compares desired with actual orders, including pending ones. The first strategy is a naive market maker with inventory skew: with x the absolute fraction of maximum inventory held, the quote on the side you were hit on moves away from mid by spread·x/(1−x), and the other side moves closer by spread·x.

The second half turns this into a cross-venue trade: post a maker order on Lighter at the price where it can be hedged as a taker on Hyperliquid plus a margin, and fire an IOC hedge on every fill. The author stresses being meticulous: compute fees correctly, compare account-stream and public-feed latency, test redundant TCP connections, sort fills into good and bad and study the feed around each, and use an LLM-built dashboard to step through logs and spot lost queue priority or needless cancel-replaces. The system should then run for 24 hours, filling tens to hundreds of times an hour. Next comes a simulator calibrated against real sessions, with seeded randomness for latency, to answer what-if questions such as maker versus taker hedging, a faster round trip, or whether paying priority fees is worth it. The last step is signal research on 24-hour captures, pointing to the `deep order flow imbalance paper <https://arxiv.org/pdf/2108.09750>`__ and *The Elements of Statistical Learning*. A short-horizon Hyperliquid mid-price predictor will have decent R² but will not be monetisable on its own, so it should be used to improve fills on the cross-venue trade. The whole stack should be about 5–15k lines, with small core state machines.

By `yenwod <https://x.com/yenwod_>`__.

`Read the article <https://x.com/yenwod_/status/2119896129794126320>`__

Switching a Cross-Venue Arbitrage Bot from Python to Rust: Where the Latency Actually Goes
------------------------------------------------------------------------------------------

Captain (@mycndota) reports, in a Simplified Chinese X post with English auto-translation, the latency effect of rewriting a cross-venue arbitrage bot from Python to Rust. The strategy posts maker orders on Arcus and, as soon as one fills, hedges with an IOC taker order on Lighter, capturing the price difference between the two venues' SPY perpetuals. The post has no title; the one used here is descriptive.

Our summary: the rewrite is about three times faster on the code the author controls. Fill notification to hedge order sent falls from 21.6 ms to 6.5–8.6 ms, and signing to request sent from 5–9 ms to 1.2–1.5 ms. Order sent to exchange acknowledgement barely changes (15–29 ms to 15–18 ms) because it is mostly network. Lighter's matching and execution takes about 300–400 ms whatever language the client uses. The attached breakdown shows the bot's own path falling from about 70 ms (unoptimised Python) to 47 ms (fixed Python) to 26 ms (Rust). End-to-end time to the hedge fill only drops from about 470 to 455 to 419 ms, with Lighter's matching about 90% of the total. The conclusion is a useful Amdahl's-law reality check: Rust saved about 15 ms, only 3–4% of the roughly 420 ms round trip, so venue matching latency rather than client language dominates hedging risk on this pair. The author also notes that the earlier 100% win rate has now been broken (best streak 10 wins), though the win rate is still high.

The quoted earlier post, claiming "stable profitability", shows how small the numbers are. Its configuration table lists 22 rounds over about $263K of Arcus volume for a net −$9.59 (about −$3.6 per $100K). The latest configuration has 7/7 winning rounds on about $69K of volume for +$1.19 (about +$1.7 per $100K). This is a small, early-stage personal experiment, not evidence of a durable edge.

By `Captain <https://x.com/mycndota>`__.

`Read the post <https://x.com/mycndota/status/2119991722323374226>`__

Evology: an Empirically-Calibrated Market Ecology Agent-Based Model for Trading Strategy Search
-----------------------------------------------------------------------------------------------

A work-in-progress talk of 23 July 2022 by Aymeric Vié (Mathematical Institute and Institute for New Economic Thinking, University of Oxford). Evology is an empirically calibrated agent-based model of a financial market with diverse trading strategies, proposed both as a policy laboratory for financial stability and as a training environment for machine-learning trading and investment strategies. The slides ask the audience to help improve it.

The model runs a multi-period, single-asset market. Each period it initialises agents, collects their trading strategies, computes excess demand, clears the market, pays interest and dividends, handles investment flows, evolves strategies and may terminate. A simulation run shows stock price against fundamental value, volume and the wealth shares of noise traders, value investors and trend followers, which change over time. The slides argue for simulation-based training because it can account for the market impact of an adaptive agent, landscape changes from crowding and mutualism, and coevolution, imitation and adaptation, none of which exist in historical time-series training. The cost is that building a good simulation is hard.

The learning tasks are to optimise fund trading strategies, to optimise investor strategies, and to test robustness, interpretability and real-world safety. The baseline is the performance of base strategies and real funds in annual return and Sharpe ratio. Two training environments are planned: a static one with a single adaptive fund and a dynamic coevolution environment that adds hedge and active funds, with variants in initial conditions and enforced policies such as the interest rate.

**Data and code.** The model is calibrated empirically, but the slides do not list the data. Code is at https://github.com/aymericvie/evology.

**Key metrics.** None; the talk presents the design only and a single simulated run.

By Aymeric Vié.

`Watch the presentation <https://slideslive.com/38985923/evology-an-empiricallycalibrated-market-ecology-agentbased-model-for-trading-strategy-search>`__.

The Alpha Advantage: Finding Edge in Modern Markets
---------------------------------------------------

An overview of where trading alpha comes from and how to build a portfolio of alphas. Pedma distinguishes alpha from beta and lists the main sources of edge:

- Pricing inefficiencies in less liquid markets.
- Supply and demand imbalances, such as month-end rebalancing flows and liquidation cascades.
- Providing market services, such as liquidity and risk transfer.
- Informational advantages.

The second half moves to implementation. It covers a positioning-based alpha strategy, an expected value framework for continuously evaluating positions, combining alphas at the portfolio level, and developing and testing alpha strategies by starting simple and adding complexity.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-alpha-advantage-finding-edge>`__.

Outliers - A Deep Dive (PART 2)
-------------------------------

The second of two articles on extreme values in market data. Where part one tries to limit their damage, this part looks at them as a possible source of :term:`alpha`. It is for researchers interested in event-driven and short-term trading.

Our summary: in calm markets many factors affect prices at once. During a shock, one or two can dominate, such as panic, forced hedging or reaction to news, and this can make prices easier to predict for a short time. The author suggests identifying the type of event, working out who is trading and why, and only then choosing conditions that isolate that cause. Volume, :term:`volatility`, the shape of the move, new highs or lows and time since the event are presented as building blocks, not as signals to try at random. A recurring theme is that a relationship may reverse at its extremes, for example when a strong trend becomes exhausted.

The author is open about the difficulties. Samples are small, spreads widen sharply, and trades are rare, so each one needs a large and reliable edge. Adding many conditions leads to :term:`overfitting`. They mention success with simple time-based reversal rules after sudden moves, but show no data, backtest or performance figures. In our reading, this is a way to form hypotheses, and any idea taken from it needs realistic cost assumptions.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, June 8, 2023. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/outliers-a-deep-dive-part-2>`__.

Sentiment & News Data
---------------------

A paid guide to using :term:`alternative data <Alternative data>`, mainly news and social media, in trading. It covers fast reactions to single events as well as slower signals based on overall mood. It is aimed at researchers who are choosing data sources and designing features.

Our summary: the author separates narrow signals, such as posts by one influential person, from broad measures of opinion about an asset. Narrow signals offer more room for original ideas but often become a speed race. Broad signals need better data or better features than the competition has. Raw post counts mislead unless they are adjusted for bots, audience, credibility, the normal level of discussion and mood across the whole sector.

Good news does not always mean that prices rise. The response depends on the :term:`market regime <Market regime>`, the topic, the size of the asset and what the price has already done. The author therefore prefers hybrid strategies that combine sentiment with a known price effect, such as :term:`momentum <Momentum>` or a reversal after a shock. They are sceptical that a more advanced language model is an edge by itself, and advise testing vendor data on a trial before paying for it.

The article gives no performance statistics. One chart shows price paths after two unnamed events, and other claims, such as unusually quiet assets doing well in a Reddit dataset, come without figures. The author says the advice is anecdotal and that they were not running a sentiment strategy at the time. Spreads widen sharply after news, so apparent profits may not be tradable. Collecting data from private chats or websites can also raise legal and terms-of-service questions.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, July 31, 2023. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/sentiment-and-news-data>`__.

Timeframes & Research Types
---------------------------

A free, reflective essay on how the research process changes with a strategy's :term:`time frame <Time frame>`. It is helpful for new quantitative researchers choosing an area to specialise in, and for anyone unsure how much evidence a trading idea needs.

Our summary: the author describes three types of research. Mechanical work covers :term:`market making <Market making>` and arbitrage, where cause and effect are visible and a few examples can reveal a problem. Statistical work covers medium-frequency strategies, where a researcher weighs probabilities and must guard against luck and :term:`overfitting <Overfitting>`. Hypothesis-driven work covers long-term strategies, where data is scarce and a sound economic reason carries more weight.

The reason for the difference is that forecasts become less accurate as the horizon grows, while the number of independent observations falls. Fast strategies can be tested in live trading, but are hard to simulate. An order book signal may predict prices well and still lose money, because the order is filled only once the advantage has gone. Slower strategies are easier to simulate, but live feedback takes months. For these, the hypothesis should be fixed before looking at the data.

The essay also compares typical fund structures and fees, and argues that firms tend to stay with the timeframe that suits their size and pay model. The fee ranges are the author's own guesses. No strategy results are given, and the author presents the three categories as a useful simplification with many exceptions, not as an established rule.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, May 14, 2024.

`Read the blog post <https://www.algos.org/p/timeframes-and-research-types>`__.

Event-Based Alpha: A Quick Guide
--------------------------------

A free introduction to event-based trading, where a system reacts to news as soon as it appears instead of predicting the outcome. Examples include inflation releases, court verdicts and celebrity posts about tokens. It suits developers who are considering a first news-driven strategy.

Our summary: a good event trade needs a liquid asset that will clearly respond and is cheap enough to trade. This may be a prediction market, a themed token or a basket of shares selected statistically for its past reaction to similar events. What moves the price is the gap between the outcome and what was already expected, so prediction markets can help to measure expectations even when they are too thin to trade.

The author argues that receiving the information quickly matters far more than fast calculation. Simple code is often enough, because delays in news delivery are much larger than delays in computing. News must also be new, relevant and from a source that matters. After the first move, short-term :term:`momentum <Momentum>` and reversals may offer a second opportunity.

The main risk is cost. The author says that BTC spreads, normally below one :term:`basis point <Basis point>`, can reach 50 to 100 before an inflation release, because :term:`market makers <Market making>` protect themselves. Unscheduled events are therefore more attractive. The article gives no backtest or live results, and the author says openly that some ideas are untested. Vendor prices and claims about market speed date from May 2024.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, May 31, 2024.

`Read the blog post <https://www.algos.org/p/event-based-alpha-a-quick-guide>`__.

Where's the edge?
-----------------

A paid essay on the sources of trading profit, drawn from the author's career and accounts from other people in the industry. It is useful for independent traders deciding where they can compete, and for people considering a career in :term:`quantitative finance <Quantitative finance>`.

Our summary: truly original ideas are rare, so the better question is why a particular trader should be paid. The most reliable answer is a constraint that keeps others away. A market may be too small for a large fund, too troublesome to operate in, too risky or too slow to prove itself. A skilled individual can do well in such niches because the profit is meaningful for one person but not for a large firm.

The author also describes edges that have little to do with signals. Large firms can buy expensive data and spread their costs. People gain from working near a profitable team and from good mentors. Firms profit by finding and hiring talent. :term:`Market making <Market making>` improves through many small fixes, so fast and focused iteration matters. By contrast, bringing advanced theory from another field is seen as an inefficient route to :term:`alpha <Alpha>`.

The article contains no performance data. Figures such as an estimated 40% annual return on a Turkish lira currency trade, which the author says they did not place, are anecdotes. Some examples involve capital controls, bribery, questionable data sources or taking strategies from former employers. The author describes these as features of the industry; they can carry serious legal consequences.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, October 12, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/wheres-the-edge>`__.

Real Strategies - The CPI Trade
-------------------------------

A paid case study of a trade the author says they ran with real money: reacting to US economic releases, chiefly the consumer price index (CPI). It is for readers interested in event trading and in how news spreads between crypto exchanges.

Our summary: the signal is the direction of the surprise, meaning whether the figure is above or below the market forecast. Inflation above forecast tended to push ETH down, and lower inflation pushed it up. Prices took several seconds to adjust, so the trade did not need extreme speed. The author describes two further opportunities. One is short-term :term:`momentum <Momentum>` or reversal after the first shock. The other is a lead-lag trade, where a slower exchange has not yet caught up with a faster one.

The main ETH backtest grows from 10,000 to about 24,000 between January 2022 and early 2023, or to about 52,000 when more types of release are added. It uses exchange quote data and assumes a three-second delay, the spread and the lowest fee tier. The follow-through trade grows from 10,000 to about 19,000, with almost all the gain in 2022. The lead-lag charts from 2024 show some dYdX markets reacting seconds later than the leaders.

There are few events; the CPI scatter plots show only about a dozen points. Gains are concentrated in a year when inflation dominated markets, and the author says the edge has since shrunk. The tests may not capture limited :term:`liquidity <Liquidity>` or :term:`slippage <Slippage>` for larger orders. The author also describes signing up many times for the official release emails to get them sooner, which may breach the provider's terms.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, October 17, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/real-strategies-the-cpi-trade>`__.

Beginner Mistakes in Quant
--------------------------

This article describes habits that hold back new quantitative traders. It is aimed at students, junior researchers and self-taught developers who are choosing what to learn or build next.

Our summary: the common thread is effort spent in the wrong place. The author argues that most trading edge sits in the features, meaning the measurable patterns extracted from data. Forecasting models, portfolio optimisers and execution systems mainly multiply an edge that already exists. A large fund gains a lot from a small improvement across hundreds of signals. A small trader usually gains more from finding one more :term:`Alpha signal`. This is why the author is sceptical of neural networks for beginners.

The same logic is applied to :term:`Market making`. The author thinks academic work focuses too much on managing inventory, when estimating fair value and knowing when to step back matter more. They also favour quick, rough tests over precise ones, warn against building dashboards before there is anything to monitor, and advise treating every excellent :term:`Backtest` as a probable mistake.

The article offers no data to support these views. The figures it uses, such as a 10% improvement from better modelling, are illustrations and not measurements. Our reading: the advice fits small teams best, as the author notes that large firms have good reasons to invest in modelling.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, July 12, 2025. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/beginner-mistakes-in-quant>`__.

It's All Alphas
---------------

A paid conceptual article about what medium-frequency trading, high-frequency trading, order execution, arbitrage and options market making have in common. It is best for readers who know the basic terms and want a single way to think about these areas.

Our summary: nearly every trading business depends on :term:`alphas <Alpha>`, meaning measurable signals that say something about future prices. The surrounding system decides how the forecast is turned into money. A slower strategy converts signals into forecasts, then into a portfolio and finally into orders. An execution algorithm uses short-term signals to trade faster or slower. A :term:`market maker <Market making>` uses them to move the fair price around which it quotes. Machine learning and optimisation can multiply a good signal, but cannot rescue one with no value.

The same idea extends further. Arbitrage between exchanges can be treated as quoting around a fair price taken from the more efficient venue, instead of waiting for a fixed gap. In :term:`options <Options>`, a volatility model reduces hundreds of prices to a few parameters, and the edge lies in predicting how those parameters will change.

The article is a framework, not a test. It gives no backtest, data or measured improvement, and its claims rest on the author's experience. Our reading is that it slightly understates cases where speed, fees, :term:`liquidity <Liquidity>` or access decide the result; the author does accept that some fast options trades are won mainly on latency. Arbitrage without a hedge on the second exchange also leaves price risk that must be spread across many trades.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, March 7, 2026. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/its-all-alphas>`__.

Lessons from the Desk
---------------------

This free essay describes what makes a quantitative research team productive. The author has worked as head of quantitative research at several funds and trading firms. It is written for team leads, but much of it also applies to a person working alone. Sample Python code for loading and collecting data is included.

Our summary: the central idea is speed of iteration. A team that can test more ideas in the same time has a better chance of finding profitable ones. Shared tools therefore matter: one maintained :term:`Backtest` library, one data loader, and datasets that are collected and prepared automatically each day. The author separates this from building elaborate trading infrastructure too early. A motivated team should need only a few weeks to create useful research tools.

Data should exist before it is needed, be checked for errors, and be stored so that it is quick to read. Timestamps need care, because data that was not truly available at the time breaks a test. :term:`Point-in-time data` is the ideal. On hiring, the author prefers experienced specialists for specialist problems, and finds that remote work suits senior staff better than juniors.

The support is anecdotal. One poorly chosen database cost $30,000 a month and was still unusable. Rewriting a forecasting model in Rust, with help from an AI assistant, cut its run time from 8-12 hours to 15-20 minutes. There are no trading results or team comparisons. Our reading: the praise for working until 2am is a cultural preference, and the article does not show that it improves returns. The author says that an AI tool made light edits to the wording.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, June 29, 2026.

`Read the blog post <https://www.algos.org/p/lessons-from-the-desk>`__.

Building a High-Frequency Trading System from Scratch
-----------------------------------------------------

This illustrated Chinese-language report by 贤二 (Xian’er, @dominolu) reviews Ruuj’s `The Complete Guide to Building an HFT System <https://x.com/RuuOnChain/status/2137928464422613391>`__. It follows a :term:`limit order <Limit order>` from market data and fair-value estimation through submission, partial fills and cancellation. The report proposes sharing strategy logic between live trading and event-driven replay, then using live order acknowledgements, fills and latency measurements to calibrate the simulator.

The practical example is a buy order that can still fill while its cancellation is in flight. A simulator that removes the order when the strategy sends the request misses that exposure. The report also separates the spread captured at execution from the subsequent price move. A positive markout measured from the fill price can coexist with an adverse move in the mid-price. The calibration table uses hypothetical figures, and the proposed models call for testing against live order and fill records.

The `quant-research repository <https://github.com/dominolu/quant-research>`__ collects six strategy working papers and a mathematical note on trading expectancy, statistical evidence and risk budgets. Alongside the HFT report, the papers cover trend-based position sizing, crypto trend selection across three timeframes, fixed-weight BTC and cash rebalancing, DEX–CEX arbitrage and settlement risk, and an event-study design for Nasdaq-100 futures around the open. The first three papers include appendix checks using public Binance BTCUSDT spot data from 2021 to 2025. Those checks cover the specific strategy variants described in each appendix.

By 贤二 (Xian’er, @dominolu), December 2026. The heading is an English translation of the report title.

Mentioned by 贤二 in `this discussion <https://x.com/dominolu/status/2138554133489529234>`__. The author highlights the original guide’s chapters on trade economics and simulation, asking how execution and measurement can turn a small statistical edge into repeatable net profits.

`Read the report <https://github.com/dominolu/quant-research/blob/main/strategies/STR-006/report.md>`__.

Deterministic Replay and Cross-Venue Market Making in High-Frequency Trading Systems: Inventory Control, Hedging Costs, and the Value of Latency Reduction
----------------------------------------------------------------------------------------------------------------------------------------------------------

This Chinese-language working paper by 贤二 (Xian’er, @dominolu) works through yenwod's 15-step syllabus, covered above in `How to HFT`_, and adds the formulas, accounting and tests that the syllabus leaves open. The strategy is cross-venue :term:`market making <Market making>`: post a passive order on Lighter and, when it fills, hedge at once with an aggressive order on :term:`Hyperliquid`. The summary below is our English reading of the report.

Its main question is what evidence you need before paying for a faster hedge, or switching to a cheaper but slower one. An exact replay of past decisions is not enough. Changing the hedge also changes later positions, quotes and fills, so the whole session has to be simulated again and compared on net profit.

**Key learnings**

1. **Replay proves consistency, not profit.** If the same starting state and the same events always give the same orders, bugs can be reproduced. Feed events in the order the strategy received them. Sorting by exchange timestamp leaks information that had not arrived yet.
2. **Orders in flight are part of the state.** An order can still fill until its cancellation is confirmed. Count every pending, cancelling or unknown order against the position limit. With a limit of 20, a position of 10 and 8 units of open buy orders, only 2 more may be bought.
3. **Quote from the price you can hedge at.** Work out the average price for the full hedge size in the other venue's :term:`order book <Order book>`, then subtract fees and a safety margin. This limit can matter more than the inventory adjustment: in the example it moves the bid from 99.97 to 99.88.
4. **A hedged position still carries risk.** With equal and opposite positions, profit still depends on the price gap between the venues. Each venue also holds its own margin, so a gain on one may not arrive in time to prevent :term:`liquidation <Liquidation>` on the other.
5. **A good markout can hide bad fills.** Markout compares the fill price with the market price a short time later. Split it into the edge at the fill and the price move afterwards. A buy with an edge of 0.13 followed by a 0.08 fall still shows +0.05, although the market moved against it.
6. **Passive hedging needs a high enough fill rate.** It saves fees, but a missed fill means chasing the price. With the report's example costs and a small penalty for waiting, the passive hedge must fill more than 60% of the time to beat hedging immediately.
7. **Price speed by net profit per hour.** Run the fast and slow versions on the same market data and random seeds, including hours without trades. Comparing only the trades that both versions made misses those that speed adds or removes. If 2 ms adds $0.60 an hour, fixed costs are $0.12 an hour and there are 120 paid requests an hour, the most worth paying is $0.004 per request.
8. **Test signals on later data.** Compare a short-term price forecast with a simple "no change" forecast, using separate periods for training, validation and testing. When a signal filters out bad fills, also count the good fills it gives up.

**Worked example**

All inputs are hypothetical: 10 units at a price near $100, with fees of 1 :term:`basis point` on Lighter and 4 on Hyperliquid.

- **Price gains**: $0.80 on opening and $0.40 on closing, $1.20 in total.
- **Costs**: $1.00 in trading fees and $0.06 in net :term:`funding <Funding rate>`.
- **Net profit**: $0.14, or about 1.4 basis points of the amount traded on one side.
- **Break-even**: buying back the hedge just $0.02 per unit higher turns the profit into a $0.06 loss.

We recalculated this example and the figures match. The lesson is that an attractive opening spread says little until the exit, fees and funding are included.

Our caveats:

- There are no live or historical trading results. The author did not connect to either exchange, and says that real profits and the value of speed still need to be measured.
- The example assumes that both passive orders on Lighter fill. In practice fills are uncertain and tend to come when the price is moving against you.
- The simulator assumes other traders do not react to your orders, which is only reasonable for small sizes. Public order book data also does not show your exact place in the queue.
- No code or data comes with the report. It proposes 20 days of training, 5 of validation and 5 of testing, rolled forward, but this has not been run.

For a related review by the same author, see `Building a High-Frequency Trading System from Scratch`_.

By 贤二 (Xian’er, @dominolu), January 2027. The heading is the report's own English title.

`Read the report <https://github.com/dominolu/quant-research/blob/main/strategies/STR-008/report.md>`__.
