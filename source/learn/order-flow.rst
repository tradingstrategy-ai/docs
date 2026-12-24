.. meta::
   :description: Research papers and posts on order flow imbalance, VPIN, LOB alpha, and microstructure-driven trading signals.

Order Flow
~~~~~~~~~~

Order flow — the signed sequence of buyer- and seller-initiated trades — is the most direct reflection of market participants' intentions and the primary driver of short-term price dynamics. Order flow imbalance (OFI), which measures the excess of buy pressure over sell pressure, has been shown to predict short-term returns with remarkable accuracy across asset classes. The research tradition here spans from Evans and Lyons's foundational work on FX order flow explaining over 50% of exchange rate variation, to modern deep learning approaches that extract alpha from multiple levels of the limit order book simultaneously.

The collection covers OFI measurement at different levels of the order book and different time horizons, VPIN (Volume-Synchronized Probability of Informed Neotarding) as a toxicity measure that predicts price jumps, microstructure features specific to cryptocurrency markets, and the relationship between signed order flow and Bitcoin crash risk. Practical posts cover hands-on implementations of OFI calculation and its use as a trading signal component.

Related topics include :doc:`Market Microstructure <./market-microstructure>` for the theoretical foundations of price formation and market making, :doc:`Statistical Arbitrage <./statistical-arbitrage>` for cross-asset applications of order flow signals, and :doc:`Cryptocurrency <./cryptocurrency>` for Bitcoin-specific market dynamics.

Order Flow and Exchange Rate Dynamics
--------------------------------------

The landmark Evans and Lyons paper demonstrating that FX order flow explains more than 50% of daily exchange rate variation, far more than macroeconomic fundamentals. The paper establishes order flow as the primary short-term price-formation mechanism in currency markets and provides the conceptual foundation for all subsequent work on order flow as a price predictor.

`Read the paper <https://www.nber.org/papers/w7317>`__

Order Flow and Cryptocurrency Returns
--------------------------------------

This paper investigates the role of order flow in explaining and predicting cryptocurrency returns. The authors construct an aggregate "world" order flow measure from 11 major fiat currencies across multiple exchanges and test its explanatory power on a cross-section of 82 cryptocurrencies using panel regressions with controls for established return predictors.

World order flow explains approximately 11% of daily and 20% of weekly cross-sectional cryptocurrency returns, with strong evidence of permanent price impact — indicating that order flow carries genuine information rather than transient liquidity effects. The paper demonstrates that order flow dominates macroeconomic fundamentals for out-of-sample prediction, especially when using non-linear machine learning models. Long-short portfolios constructed from ML forecasts conditioning on daily order flow achieve an alpha of up to 0.79% per day with an annualized Sharpe ratio of 3.63.

By Alexia Anastasopoulos, Nikola Gradojevic, Jiaao Liu, Alex Maynard, and Christos Tsiakas. Published in Journal of Financial Markets (2026).

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5020002>`__

Flow Toxicity and Liquidity in a High Frequency World
------------------------------------------------------

Order flow is toxic when it adversely selects market makers, who may be unaware they are providing liquidity at a loss. This paper by David Easley, Marcos López de Prado, and Maureen O'Hara introduces the Volume-Synchronized Probability of Informed Trading (VPIN) — a real-time, high-frequency metric for estimating the probability that order flow is driven by informed participants. Unlike the earlier PIN model, which requires maximum-likelihood estimation of unobservable parameters, VPIN operates in volume time rather than clock time and uses a novel Bulk Volume Classification (BVC) procedure to classify trade volume as buy- or sell-initiated without requiring tick-level quote data. The metric is updated continuously as volume buckets fill, making it directly applicable to high-frequency and algorithmic trading environments.

The paper's central empirical contribution is the application of VPIN to the May 6, 2010 Flash Crash. The authors demonstrate that the cumulative distribution function of VPIN (CDF(VPIN)) reached its 0.97 threshold more than one hour before the crash, signalling historically elevated order flow toxicity well before the market collapsed. As informed traders concentrated activity on the sell side, market makers faced severe adverse selection. The resulting withdrawal of liquidity amplified the crash dynamics. Beyond the Flash Crash, the authors show that VPIN serves as a useful short-term indicator of toxicity-induced volatility. Practitioner-calibrated thresholds place sustained readings above 0.85 (90th–95th percentile) as operationally significant for liquidity risk monitoring. Subsequent debate — notably by Andersen and Bondarenko (2014) — has questioned the precise timing and predictive power of VPIN around the Flash Crash, arguing that elevated readings occurred partly after the event and reflect a mechanical relationship with trading intensity. The original authors have responded and refined their analysis, but the controversy underscores the importance of understanding VPIN's assumptions before deploying it in production.

Published in the Review of Financial Studies, Vol. 25, No. 5, pp. 1457–1493, 2012.

Mentioned by `0xAlcibiades <https://x.com/0xAlcibiades>`__ in `this discussion <https://x.com/0xAlcibiades/status/2040056013189943678>`__: "In 2010 Easley, Lopez de Prado, and O'Hara built a way to measure this. VPIN."

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1695596>`__

The Price Impact of Order Book Events
---------------------------------------

This paper by Rama Cont, Arseniy Kukanov, and Sasha Stoikov demonstrates that a simple linear combination of order book event counts — additions, cancellations, and executions at the best bid and ask — provides a clean measure of order flow imbalance that linearly predicts price changes. The OFI metric defined in this paper became the standard reference for subsequent LOB research.

`Read the paper <https://arxiv.org/abs/1011.6402>`__

Queue Imbalance as a One-Tick-Ahead Price Predictor in a Limit Order Book
--------------------------------------------------------------------------

This paper demonstrates that the imbalance between the bid and ask queue sizes at the best level of the limit order book provides significant one-tick-ahead predictive power for price direction. The metric is computable in real time and provides a valuable signal for high-frequency market making and execution algorithms.

`Read the paper <https://arxiv.org/abs/1512.03492>`__

The Micro-Price: A High-Frequency Estimator of Future Prices
-------------------------------------------------------------

Sasha Stoikov defines the *micro-price* as the limit of a sequence of martingale mid-price estimates conditioned on the order book state. Formally, Pᵗᵐⁱᶜʳᵒ = lim Pᵗⁱ, where Pᵗⁱ = E[M_{τᵢ} | ℱₜ] and τ₁, …, τₙ are the (random) times at which the mid-price next changes. The order book state is summarised by the triple (Mₜ, Iₜ, Sₜ) — mid-price, imbalance Iₜ = Qᵇ/(Qᵇ+Qᵃ), and bid-ask spread Sₜ — and assumed to form a Markov process whose dynamics are independent of the price level. Under these assumptions, the micro-price is a Markovian, martingale, and computationally tractable adjustment to the mid-price.

Our summary: the paper provides a principled answer to the question "what is the fair value of an asset given its order book?" The mid-price is not a martingale because of the bid-ask bounce, and the volume-weighted mid-price *Mʷ = I·Pᵃ + (1−I)·Pᵇ* produces counter-intuitive behaviour (e.g., the "fair" price can move *down* after a cancellation on the ask side). Stoikov's micro-price fixes both issues by iterating the conditional expectation until convergence, yielding a fair value that lives between the bid and ask and reacts smoothly to changes in imbalance and spread. The resulting estimator can be pre-computed as a table indexed by (I, S) and used as a continuous predictive signal rather than a discrete trading trigger. Empirically, it is a better short-term predictor than either the mid-price or the weighted mid-price and serves as a standard building block for high-frequency market making and execution models.

Key metrics: Stoikov reports empirical results on Nasdaq data for liquid stocks showing that the micro-price dominates both the mid-price and the weighted mid-price as a predictor of future mid-price realisations at horizons of a few ticks. The micro-price adjustment can be material — a significant fraction of the spread for imbalanced books — and is reported as a smooth, bounded function of imbalance that vanishes at the extremes.

`Read the paper <https://www.tandfonline.com/doi/full/10.1080/14697688.2018.1489139>`__

Deep Order Flow Imbalance: Extracting Alpha at Multiple Horizons from the Limit Order Book
-------------------------------------------------------------------------------------------

Petter N. Kolm, Jeremy Turiel, and Nicholas Westray apply deep learning to high-frequency return prediction for 115 Nasdaq-listed stocks using the full depth of the limit order book. Their central finding is that models trained on *order flow* features (stationary increments at each level of the book) significantly outperform models trained on raw order book *states* (volumes at each level). They show that simple LSTM and feed-forward neural network architectures trained on multi-level order-flow imbalance features deliver superior predictive performance to more elaborate architectures fed raw state, and the predictions remain useful across multiple forecasting horizons.

Our summary: the paper generalises the Cont–Kukanov–Stoikov OFI idea by (a) extending order flow imbalance beyond the top of book to all quoted levels, (b) making the features properly stationary so that neural networks can learn from them without collapsing, and (c) comparing forecasting performance across horizons rather than at a single fixed lag. The result is a practical recipe for feature engineering in deep microstructure models: instead of feeding raw book snapshots into a network and hoping it learns the right invariance, construct multi-level OFI features first and let the network focus on the nonlinear dynamics. The authors also document cross-sectional heterogeneity — some stocks are "information-rich" with higher predictability, and useful stock-specific forecasts extend to roughly two average price changes.

Key metrics: across 115 Nasdaq stocks, deep OFI models achieve materially higher out-of-sample R² than models trained on raw book states at short horizons (seconds to tens of seconds). Forecasting performance degrades gracefully with horizon but remains significant out to approximately two average mid-price moves per stock. LSTM variants give a modest lift over feed-forward networks once the input is already stationary OFI, suggesting most of the predictable signal lives in the feature construction rather than the architecture.

`Read the paper <https://ideas.repec.org/a/bla/mathfi/v33y2023i4p1044-1081.html>`__

Cross-Impact of Order Flow Imbalance in Equity Markets
-------------------------------------------------------

Rama Cont, Mihai Cucuringu, and Chao Zhang investigate cross-asset order-flow-imbalance effects in a multi-asset equity setting. They propose a systematic way to combine OFIs at the top levels of the limit order book into an integrated OFI variable and test whether lagged cross-asset OFIs add predictive power for future returns beyond the contemporaneous impact of own-asset OFI.

Our summary: once you have properly integrated multi-level own-OFI, cross-asset contemporaneous cross-impact vanishes — sparse single-asset models explain as much as dense cross-impact models. However, lagged cross-asset OFI does improve short-horizon return forecasting, and that lead-lag information decays rapidly. Practical takeaway: for contemporaneous price-impact modelling, focus on own-asset multi-level OFI; for short-horizon return prediction, a small amount of lagged cross-sectional OFI adds value.

Key metrics: integrated multi-level OFI materially outperforms best-level OFI for contemporaneous impact; lagged cross-asset OFIs add meaningful forecasting power over short horizons with rapid decay.

`Read the paper <https://arxiv.org/abs/2112.13213>`__

Bitcoin Wild Moves: Evidence from Order Flow Toxicity and Price Jumps
---------------------------------------------------------------------

Atiwat Kitvanitphasu et al. study the dynamic relationship between order-flow toxicity (measured via VPIN) and Bitcoin price jumps using high-frequency data in a vector autoregression framework.

Our summary: this is the single most directly relevant paper for "can microstructure features predict future large crypto moves?" Unlike the bulk of the OFI/LOB literature, which is pinned to horizons of seconds to a few price changes, this paper explicitly shows that VPIN predicts future Bitcoin price jumps in a VAR framework — not just contemporaneously. It also documents positive serial correlation in both VPIN and jump size and time-of-day and day-of-week patterns in VPIN levels.

Key metrics: VPIN Granger-causes Bitcoin jump occurrence and size in a bipolar VAR; positive autocorrelation in VPIN and in jump magnitudes; significant time-of-day / day-of-week seasonality in VPIN levels.

`Read the paper <https://www.sciencedirect.com/science/article/pii/S0275531925004192>`__

High-Frequency Jump Analysis of the Bitcoin Market
---------------------------------------------------

Olivier Scaillet, Adrien Treccani, and Christopher Trevisan use the leaked Mt. Gox database — covering June 2011 through November 2013 with trader identifiers at a tick-transaction level — to study the jump dynamics of Bitcoin.

Our summary: this is the foundational jump-clustering paper for Bitcoin and a primary reference for anyone modelling crypto microstructure tail events. The authors document that jumps are frequent and temporally clustered, and they identify specific microstructure precursors — elevated order-flow imbalance, an increased share of aggressive (liquidity-taking) traders, and a widening bid-ask spread — that predict jump arrivals.

Key metrics: jumps are frequent and cluster in time; OFI, aggressive-trader share, and widening bid-ask spread all predict jump arrivals with statistically significant coefficients.

`Read the paper <https://arxiv.org/abs/1704.08175>`__

Good and Bad Self-Excitation in Bitcoin: Asymmetric Self-Exciting Jumps
-----------------------------------------------------------------------

Chuanhai Zhang et al. model asymmetric self-exciting jump clustering in Bitcoin returns using a bivariate Hawkes-type jump process that separates positive ("good") and negative ("bad") jumps. The paper studies how each jump type contributes to subsequent jump intensity.

Our summary: this paper formalises the intuition that Bitcoin's tail risk is skewed — bad news begets more bad news faster than good news begets more good news. The bivariate Hawkes setup allows separate branching ratios for good and bad jumps and tests whether they are different. The empirical answer is clear: negative self-excitation is strictly stronger than positive self-excitation.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S0264999322003613>`__

Nowcasting Bitcoin's Crash Risk with Order Imbalance
-----------------------------------------------------

Dimitrios Koutmos and Wang Chun Wei build an early-warning system for Bitcoin price crashes using generalized extreme value (GEV) and logistic regression models integrating order-flow imbalance with blockchain-activity and network-value controls.

Our summary: this is the clearest-cut empirical study of order imbalance as a crash predictor on Bitcoin at the daily horizon. The best logistic specification reaches a McFadden pseudo-R² of 30.74%, with the GEV variant at 29.95% — both extremely high for a binary daily crash model.

Key metrics: McFadden pseudo-R² of 30.74% (logistic) and 29.95% (GEV) on the best specification; OFI materially improves crash nowcasting versus on-chain and network-value controls alone.

`Read the paper <https://pmc.ncbi.nlm.nih.gov/articles/PMC10040314/>`__

Multi-Level Order-Flow Imbalance in a Limit Order Book
-------------------------------------------------------

Ke Xu, Martin D. Gould, and Sam D. Howison (University of Oxford) define multi-level order-flow imbalance (MLOFI) as a vector quantity that tracks the net buy-sell flow at each quoted price level of a limit order book, not just the best bid and ask.

Our summary: this is the canonical extension of Cont–Kukanov–Stoikov's top-of-book OFI to the full book depth. The authors find monotonic R² improvements for every one of the 6 stocks tested as levels are added, which is strong evidence that resting liquidity deeper in the book carries real information about the short-term price-formation process.

Key metrics: out-of-sample R² monotonically improves with each additional price level for all 6 Nasdaq stocks tested.

`Read the paper <https://arxiv.org/abs/1907.06230>`__

Deep Limit Order Book Forecasting
----------------------------------

Antonio Briola, Silvia Bartolucci, and Tomaso Aste (University College London) use state-of-the-art deep learning models to forecast short-horizon mid-price moves from limit order book data. They release LOBFrame, an open-source codebase for large-scale LOB processing and deep model benchmarking, and introduce a novel operational evaluation metric based on the probability of accurately forecasting complete transactions.

Our summary: this is the paper to cite whenever someone claims a high-accuracy deep LOB model. The stark headline: "high forecasting power does not necessarily correspond to actionable trading signals."

`Read the paper <https://arxiv.org/abs/2403.09267>`__

Order Flow Analysis of Cryptocurrency Markets
----------------------------------------------

An analysis of Level II order book data from the BitMEX XBTUSD perpetual swap contract, examining how order flow imbalance influences price changes in cryptocurrency markets. The post defines and compares two measures: order flow imbalance (OFI), computed from changes in best bid/ask prices and quantities, and trade flow imbalance (TFI), computed from actual executed trades.

The key finding is that trade flow imbalance explains up to approximately 75% of price changes at hourly horizons — substantially higher than OFI at longer timescales. The analysis notes that crypto order books are particularly noisy due to spoofing and rapid cancellations, making trade-based measures more reliable than order-book-based ones.

By Ed Silantyev.

`Read the blog post <https://medium.com/@eliquinox/order-flow-analysis-of-cryptocurrency-markets-b479a0216ad8>`__

.. _example-order-flow-imbalance-a-high-frequency-trading-signal:

Order Flow Imbalance — A High Frequency Trading Signal
-------------------------------------------------------

A step-by-step walkthrough of calculating order flow imbalance (OFI) from order book data and evaluating it as a high-frequency trading signal. Using Bitcoin data from Coinbase, the post builds a linear regression model to predict short-term returns from OFI.

The OFI metric shows statistical significance in predicting price direction with an out-of-sample R² of approximately 3% and a hit ratio of 53%. However, the standalone Sharpe ratio of 0.12 is far below profitable thresholds. The practical takeaway is that OFI is better suited as an input to market-making or execution algorithms rather than as a standalone directional signal.

By Dean Markwick.

`Read the blog post <https://dm13450.github.io/2022/02/02/Order-Flow-Imbalance.html>`__

Aperiodic: Democratizing Crypto Order Flow, Liquidity & Market Microstructure Metrics
-------------------------------------------------------------------------------------

An announcement and technical overview of Aperiodic, a cryptocurrency data platform designed to democratize access to institutional-grade market microstructure metrics. The authors identify a significant gap in the crypto data market where existing platforms provide incomplete solutions: building quantitative strategies requires point-in-time data, comprehensive liquidity metrics, unique microstructure indicators, full exchange coverage without survivorship bias, and locally-timestamped time series — and existing providers typically offer only one or two of these.

Aperiodic provides over 100 metrics including deep L2 order book imbalances across multiple depth levels, flow entropy (Shannon entropy measuring order flow predictability — low entropy indicates structured, trend-friendly markets; high entropy suggests choppy, mean-reverting conditions), slippage against live order books, Kyle Lambda (price impact per unit of signed order flow), and large trade reversal metrics distinguishing informed flow from uninformed liquidity-driven flow. The platform delivers pre-signed parquet files enabling unlimited concurrent downloads, with a lightweight Python wrapper for simplified access. This eliminates the need for organizations to independently purchase, store, and maintain terabytes of raw tick data.

By Mark Aron Szulyovszky and Daniel Szemerey.

`Read the blog post <https://blog.unravel.finance/p/aperiodic-democratizing-crypto-order>`__

Most-Predictive: Which Microstructure Metric Best Forecasts Short-Term Crypto Returns
-------------------------------------------------------------------------------------

An interactive notebook from Aperiodic that tackles a deceptively simple question: across the full catalog of crypto microstructure metrics — order flow, book imbalance, funding rates, trade size distributions, spread dynamics — which single metric is the most predictive of short-term returns? The notebook provides a reproducible framework for ranking dozens of pre-aggregated metrics by their forecasting power across instruments and horizons, letting users run the same analysis to surface similar signals on their own.

The approach works because crypto perpetual futures have a relatively transparent microstructure where aggressive (taker) order flow is the primary short-term price driver. Market makers continuously adjust quotes in response to net buy/sell pressure, so metrics that capture directional flow imbalance — the difference between taker buy and taker sell volume — tend to carry strong predictive signal over intrabar and multi-bar horizons. Unlike derived indicators built on price alone, order flow metrics observe the cause (aggressive trading activity) rather than the effect (price movement), giving them a structural information advantage. The notebook demonstrates this empirically: flow-based features dominate book-state and derivatives-based features in out-of-sample predictive power, consistent with the broader academic literature on order flow and cryptocurrency returns. For practitioners, the key takeaway is that a single, well-constructed order flow metric can outperform complex multi-factor models for short-horizon alpha, especially in instruments with high taker-driven volume like BTC and ETH perpetuals.

The notebook sits within a broader framework described by the same author in `How Speculative Money Flows into Crypto <https://blog.unravel.finance/p/how-speculative-money-flows-into>`__, which maps the full chain of crypto liquidity drivers from the outside in: macro-level speculative flow (measured via Bitcoin's rolling correlation with gold versus tech equities), ecosystem-level capital inflows (stablecoin exchange deposits tracked across 40+ exchanges, spot ETF netflows), and leverage proxies (perpetual funding rates, liquidation volumes, long/short ratios, margin borrow rates). Each layer operates on a different timescale — macro factors are slow-moving regime indicators, stablecoin flows are medium-frequency positioning signals, and microstructure metrics like order flow imbalance update tick-by-tick.

This layered view explains why the "most predictive" metric for short-term returns comes from the innermost ring: at the shortest horizons, the macro and ecosystem layers are essentially constant, so all the predictive variation concentrates in order-level activity. The framework also highlights the risk management application — when ecosystem-wide leverage is elevated and capital inflows are drying up, even a small shock can cascade into forced liquidations. A composite speculative flow index that combines metrics across these layers shows meaningful predictive power for medium-term drawdown risk, complementing the short-horizon alpha signal that the most-predictive notebook isolates.

Mentioned by `Mark Aron Szulyovszky <https://www.linkedin.com/in/almostintuitive/>`__ in `this discussion <https://www.linkedin.com/posts/almostintuitive_its-kind-of-an-open-secret-in-crypto-microstructure-share-7444821512399781888-EEfI>`__: "It's kind of an open secret in crypto microstructure: one metric predicts short-term returns better than almost anything else."

By `Aperiodic <https://aperiodic.io>`__.

`Run the notebook <https://aperiodic.io/notebooks/most-predictive>`__

One-Sided Flow Becomes Toxic When the Market Moves With It
----------------------------------------------------------

A short note from Aperiodic introducing its *flow toxicity score*, a crypto order-flow metric that estimates how likely it is that the aggressive flow hitting the book is informed. The idea comes from VPIN (see *Flow Toxicity and Liquidity in a High Frequency World* earlier in this file), which measures order imbalance in volume time and links it to liquidity providers pulling back. Aperiodic's version is deliberately simpler and works on ordinary time bars, so it can sit alongside other bar-based features without building volume buckets or classifying trades in bulk.

The score is defined as past-normalized signed notional flow multiplied by past-normalized short-horizon realized volatility. Normalizing each input against its own history turns both into z-score-like quantities, and multiplying them means the score only spikes when both are abnormal at once. The author's point is that one-sided trading on its own is not necessarily informative, and neither is volatility, even though the two are correlated. What matters is the moment when aggressive flow is both unusually one-sided and moving the price, the point at which the market struggles to absorb it and market makers are most likely trading against informed or urgent flow. The accompanying chart shows the three series side by side: a burst of signed flow and a volatility spike line up, and the toxicity score rises to around 4σ only where they overlap. Compared with VPIN, this is a signed measure, so it shows which side the toxic flow came from as well as how strong it was. The score is served as one field of Aperiodic's `flow metrics <https://aperiodic.io/catalog/flow>`__, alongside volume delta, flow entropy and taker size-bucket breakdowns, as part of the platform's 100+ point-in-time microstructure, flow and liquidity metrics.

By `Mark Aron Szulyovszky <https://www.linkedin.com/in/almostintuitive/>`__ (`Aperiodic <https://aperiodic.io>`__).

`Read the post <https://www.linkedin.com/feed/update/urn:li:activity:7511449664941064192/>`__

Beyond Anonymous Order Flow: Wallet Identity as a Feature for Short-Horizon Return Prediction
---------------------------------------------------------------------------------------------

Public order-book data summarises trading without identifying the accounts behind it, but Hyperliquid's Level-4 record also exposes persistent pseudonymous wallet addresses. The authors reconstruct full-depth books from consensus-ordered messages and test wallet identity as a feature for short-horizon return prediction, asking whether wallet markout rankings persist across disjoint windows and whether the activity of previously high-ranked wallets improves forecasts beyond a literature-based anonymous benchmark. Accepted at ACM ICAIF '26.

The study scores wallets on July 1-10, 2026, fits models on July 11-20 and evaluates on July 21-27. A wallet's score is its notional-weighted ten-second signed markout on aggressive orders, excluding TWAP and liquidation events, and the 231 top-decile wallets among the 2,314 scored form the "toxic" cohort. The authors stress that this is a descriptive label and not a claim of private information. A ten-variable anonymous block covers prices, quotes and flow. Eleven identity variables then add cohort versions of the quote and flow measures, plus wallet-only measures such as distinct-buyer breadth and the cohort's share of best-quote depth. Ridge and LightGBM forecast forward midpoint returns on a 100 ms grid for BTC, ETH and SOL, chosen to match the venue's block clock (median gap 67.6 ms).

Top-decile markouts keep rising after the trade, from 1.25 bp at half a second to 2.11 bp at ten seconds, and stay elevated at five minutes, which argues against purely transient price pressure. Simple latency arbitrage against the venue's oracle does not explain them either, as top-decile orders trade on the side of the oracle gap only 41.3% of the time against 57.9% for the bottom decile. That check uses an oracle polled every ten seconds, so it cannot rule out sub-second cross-venue arbitrage. Identity features alone reach 10.06% R-squared at one second, close to the anonymous block, while the two combined add only 1.43 points. The authors therefore note that the two blocks largely span each other and that identity may partly be a lower-noise readout of the same flow. Drop-one refits fit this: near-touch imbalance contributes 1.93 points in the anonymous model but only 0.24 once identity is added.

The paper is unusually open about its limits. The top-decile focus, the near-touch volatility scaling and the July evaluation window were all selected after results were available, so the authors call it a chronological out-of-sample comparison and not a prospectively locked test, and treat the *t*-statistics as descriptive. The December 2025 replication is specification-dependent: without the volatility scaling, its one-second ridge increment is -1.17 percentage points. The evaluation covers only seven days, carries states forward across data gaps, and indexes timing by consensus timestamp and not by audited receipt time. The anonymous benchmark is also deliberately non-maximal, and richer predictors may shrink the increment.

**Data and code.** July 1-27, 2026 Hyperliquid Level-4 data collected by the authors through a non-validating node: 17.1 billion messages, 14.3 million aggressive orders by 147,113 wallets and $84.3 billion in taker notional across ten perpetual markets, with estimation on BTC, ETH and SOL only. The December 2025 comparison uses the public release of `An Open Book: Level 4 Order Book Data from the Hyperliquid Exchange <https://doi.org/10.5281/zenodo.18184441>`__. The paper links no code repository and does not state that the July dataset is available, so the headline results cannot be reproduced directly.

**Key metrics.** The paper reports forecasting fit only and no annualised return, Sharpe, maximum drawdown or win rate. It states that it does not establish executable profit, which would still depend on latency, queue priority, fill probabilities, spreads, fees and inventory.

- Score persistence: Spearman rank correlation of 0.52 across adjacent ten-day windows (965 wallets), with an adjusted validation markout of 3.11 bp in the top ventile
- One-second out-of-sample R-squared, ridge: 10.88% to 12.31% (+13.2%, *t* = 9.2)
- One-second out-of-sample R-squared, gradient-boosted trees: 19.48% to 20.65% (+6.0%, *t* = 5.0)
- Horizon decay of the relative gain, 200 ms to 30 s: 18.7% to 3.0% for ridge, 10.7% to 2.7% for trees
- Placebo: the 1.43-point increment compares with 0.88 for the best of 200 activity-matched cohorts, although those cohorts are slightly smaller
- Peer-adjusted score: a smaller one-second ridge gain of 6.8%
- Feature delays of 200 and 300 ms: ridge gains of 10.2% and 9.1%, while the anonymous R-squared falls to 6.40% at 300 ms
- December 2025 sample with the same volatility-scaled specification: 12.36% to 14.16% (+14.6%, *t* = 3.9)

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2118231160841007524>`__, who notes that the study does separate wallet scoring, model fitting and evaluation chronologically, but that the authors disclose choosing the top-decile focus, volatility scaling and evaluation window after results were available.

By Jingqiu Ding and Daojing Zhai.

`Read the paper <https://arxiv.org/abs/2611.05218>`__

Order Book Imbalance and the Direction of the Next Mid-Price Change: Evidence from Nasdaq TotalView-ITCH
--------------------------------------------------------------------------------------------------------

VisualHFT Research tests whether order book imbalance, as computed by the VisualHFT order book visualization application, predicts the direction of the next mid-price change. On four held-out days, under a pre-analysis plan fixed before their outcomes were computed, the sign of the reading matched the next change 55.1% of the time against a base rate of 50.0%, over 7.7 million events among the 100 most active Nasdaq-listed stocks of each day. The relation is stronger at a one-tick spread, for lower-priced stocks and for mid-price changes that arrive soonest, and it survives controls for the last mid-price change and recent signed volume.

Our summary: the paper takes the queue-race model of Avellaneda, Reed and Stoikov and of Cont and de Larrard as its theory. At a one-tick spread the mid price moves only when one of the best queues empties, and the shorter queue tends to lose the race. From this the authors derive five testable predictions: direction, a stronger relation at a one-tick spread, a stronger relation for large-tick (cheap) stocks, information beyond the last price change and recent trades, and a weaker relation the longer the next change takes. The measure is a distance-weighted imbalance over ten book levels per side, with weights that fall with distance from the best quote measured in running-median spreads. It covers more than the two best queues the model uses, so the extra levels act partly as measurement error. The paper's main strength is its discipline. The measure's settings were chosen on a different day in an earlier study. The hold-out days, the six hypotheses, the pass rule (p < 0.01 and at least 3 percentage points, pooled and on each day) and every robustness check were committed before any hold-out day was replayed. The tests use Holm familywise correction with standard errors clustered by stock. All five predictions and the shape test are supported. One-parameter independent-queue calibration fails, however: the data are steeper near zero and flatter at the extremes than the arctan form allows.

The practical conclusion is negative for directional taker trading. The next mid move, signed by the reading, averages 0.186 ticks against a mean half spread of 5.73 ticks (0.15 against 0.50 at a one-tick spread). Crossing the spread to act on the reading pays more on entry than the predicted move. The authors suggest the signal may still be useful for passive decisions such as where to rest orders and when to cancel them, but they do not test this. Their own classification puts the evidence in the middle "mechanism" class, not the "tradeable" class. Two caveats: the book and mid price are Nasdaq-only rather than the consolidated NBBO, and 40.8% of next changes arrive within one millisecond, so the results assume zero reaction latency. Check (f), which keeps only changes at least 1 ms after the reading, still gives a slope of 0.183. VisualHFT builds and sells the software whose measure is studied, a conflict of interest the paper discloses.

Data and code: seven full days of Nasdaq's public TotalView-ITCH 5.0 sample files (2019-01-30 to 2020-01-30, four of them held out), plus a 2023-08-22 packet capture held by VisualHFT that is reported separately. The imbalance code (ImbalanceCalculator.cs, SpreadScaleResolver.cs, P2Quantile.cs) is open source in the `VisualHFT repository <https://github.com/visualHFT/VisualHFT>`__. The replay program, analysis code and pre-analysis plan are available to researchers on request, and their commit hashes and SHA-256 digests are printed in the appendix.

Key metrics:

- Pre-registered hold-out test, 4 days, 7,722,048 events, 183 stocks: hit rate 55.1% against a base rate of 50.0%, difference 5.02 pp (s.e. 0.30, z = 16.9, 99% CI 4.26 to 5.79 pp); each day passes on its own (4.88 to 5.11 pp), and the difference is positive for 99% of stocks
- Linear probability slope of P(up) on the reading, 7 pooled day files, 14.8M events: 0.202 (t = 14.4); 0.180 (t = 18.3) with controls for the last change and signed volume, retaining 89%
- Slope by spread: 0.413 at one tick against 0.134 at 11+ ticks; one-tick hit rate 59.9% (+9.9 pp)
- Price interaction: −0.058 per tenfold increase in price; time-to-change interaction: −0.021 per tenfold increase in time
- Calibration: share of up moves rises from 40.2% in the lowest reading bin to 60.8% in the highest; fitted arctan attenuation λ = 0.302, with gaps of up to 6.6 pp in the tails
- Replication: positive, significant slope on all 7 days (0.179 to 0.234); capture day 0.244, hit rate 56.0%
- Economic magnitude: mean signed move 0.186 ticks against a mean half spread of 5.73 ticks (ratio 0.032); 0.181 against 5.37 (ratio 0.034) on the hold-out days

By VisualHFT Research.

`Read the paper <https://visualhft.com/research/lob-imbalance>`__

Market-Making Practice Notes #6: Order-Flow Intensity under Mutual Excitation
-----------------------------------------------------------------------------

Luke explains how self-exciting and mutually exciting Hawkes processes model
clusters of market buy and sell orders, drawing on Cartea, Jaimungal, and
Ricci (2018) and Hawkes (1971). The post distinguishes market-order arrival
intensity from a resting quote's fill rate: execution also depends on the
conditional probability of an incoming order reaching that quote, which
changes with order-book shape and other market makers' responses. Increased
intensity alone does not establish toxic flow or a change in fair value.
The author's bot uses recent clustering as a risk-control input to review
exposed quotes, reduce size in directions that add risk, and potentially
stop adding inventory, while accounting for cancellation latency.

The post also warns that one aggressive order can generate multiple public
fills, inflating apparent event intensity when each fill is treated as an
independent arrival. Its attached Binance BTCUSDT perpetual chart covers
108 recorded hours from October 30 to November 10, 2026, excluding connection
outages: 43.7% of aggregate trades contain multiple fills and account for
78.4% of raw fills. The chart reports 5,720,735 raw fills versus 2,196,134
aggregate trades (2.60 times in total), with per-second ratios labelled
1.75 overall and 2.54 in the busiest 1% of seconds. These are descriptive
observations from the author's recorded feed, not fitted Hawkes parameters
or evidence of trading profitability.

By Luke (@0xLUKE777crypt), published November 11, 2026. The title is translated
from the Chinese original.

Mentioned by Luke in `this discussion
<https://x.com/0xLUKE777crypt/status/2120355556326330402>`__, which argues for
using clustering to manage quote exposure while separately analysing fill
probabilities and subsequent price moves.

`Read the post <https://x.com/0xLUKE777crypt/status/2120355556326330402>`__.

BTC Rallies 5.2% in 35 Minutes: What Happened?
----------------------------------------------

Bidao interprets Bitcoin's reported rise from $55,130 to $58,016 on November 21, 2026 as a short-covering squeeze after spot selling exhausted itself. The attached chart places the move at 14:16-14:51 Beijing time. The post reports a 2,434 BTC reduction in aggregate open interest across four derivatives venues, including 1,370 BTC on Binance and 566 BTC on OKX, alongside 4,108 BTC of net aggressive buying on Binance perpetuals over 36 minutes. It also reports no large Coinbase sell orders within $600 above the market and an OKX one-hour aggressive buy-minus-sell flow changing from -$19.77 million to +$8.31 million. The author's explanation is that position closures and stop orders swept through thin offers, amplifying the rebound.

The post then connects the move to exchange transfers, options concentrations and trader positioning. Bidao says an earlier 4,069 BTC sell flow had cleared and interprets a subsequent 1,000 BTC Kraken transfer as replenishment rather than renewed selling. The proposed resistance zone combines the previous yearly low at $57,655, the 300-week moving average at $57,765 and a Deribit options concentration at $58,000. After the peak, the reported Binance retail account long/short ratio rises from 2.97 to 3.15 while the large-trader position ratio remains at 1.70. The post uses that divergence to argue that late buyers were chasing an already advanced squeeze. These figures and causal interpretations are the author's observations, not independently verified measurements: the post supplies an infographic, but no underlying order-book, trade or liquidation dataset, sampling method or definition of a "large" order. Falling open interest and aggressive buying are consistent with covering, but do not by themselves identify how much buying was forced liquidation or establish that a transfer generated no subsequent selling. No trading strategy backtest or profitability metrics are provided.

By Bidao (@BidaoOfficial), published November 21, 2026. The heading is an English rendering of the Chinese post's opening question.

Mentioned by Bidao in `this discussion <https://x.com/BidaoOfficial/status/2124034438379995332>`__, which attributes the rebound to exhausted spot selling, short covering and thin liquidity, and warns about chasing the move near $58,000.

`Read the post <https://x.com/BidaoOfficial/status/2124034438379995332>`__.

Bitcoin's Reversal Just Failed - and Now the Real Downside Risk Begins
----------------------------------------------------------------------

An X post by 0xFadistan.eth (@0xFadistan) reading Bitcoin's derivatives positioning on December 21, 2026, after a bounce to $47,000-$48,000 was rejected back to about $45,000. The author makes three claims. First, options dealers are back in negative gamma, so their hedging now amplifies price moves instead of damping them. Second, cumulative volume delta (CVD, aggressive buying minus aggressive selling) split by order size shows small orders buying while large orders sell: +$2.5 billion for orders under $25,000, -$1.75 billion for $25,000-$100,000, -$11.84 billion for $100,000-$500,000 and -$31.67 billion above $500,000. Third, longs are underwater, with average long entries on :term:`Hyperliquid` at $50,350-$50,800. The base case is a range of $43,000-$46,000 with stop and :term:`liquidation` hunts on both sides. A decisive loss of $43,000 is said to open the $42,000-$40,000 liquidation pocket, with $30,000 possible if the structure breaks. The author flags December 25 as a likely window for high volatility.

The post attaches three charts. Their elements are:

- **Chart 1** (TradingView, BTC :term:`perpetual future` on Hyperliquid, 4-hour candles, Alphractal indicators). The top pane is the price over a liquidation-levels heatmap: brighter horizontal bands mark prices where more leveraged positions are estimated to be liquidated. The yellow box marks a dense stack of bands from about $44,000 down to $30,000. Four coloured lines running above the price are the average long entry prices of "smart" traders ($50,750), retail ($50,800), whales ($50,350) and all traders ($50,740). The histogram on the right is the liquidation-levels profile, the same estimate summed by price: red bars above the price are short liquidations and green bars below it are long liquidations, the second yellow box. The second pane is the cumulative liquidations delta across exchanges: $12.45 billion of longs liquidated against $5.14 billion of shorts, a net $7.31 billion. The third pane is the CVD by order size quoted above, with a total of -$42.76 billion. The bottom pane is the Hyperliquid :term:`funding rate`, mostly positive and 0.000727% at the last reading.
- **Chart 2** (CryptoQuant, December 4-21). The price line with each interval labelled by the dominant derivatives flow: blue triangles for new longs, red triangles for new shorts, white diamonds for long liquidations and purple squares for short covering. The yellow box marks December 20-21, where longs opened near $47,000 are followed by a run of long liquidations as the price falls to $45,000.
- **Chart 3**. A longer liquidation heatmap covering the rise to about $125,000 and the fall back to $45,150. The arrow points at the brightest remaining band, at roughly $32,000-$34,000. This is the basis of the $30,000 scenario.

No chart in the post shows the dealer gamma claim.

Our reading for high-frequency :term:`market making`: these charts describe the regime a quoting strategy operates in, not a signal at its own time scale. The numbers are cumulative over weeks, while a market maker holds inventory for seconds to minutes. Four points follow.

- Liquidation clusters are where one-sided, price-insensitive :term:`taker <taker order>` flow will appear. A forced seller pays far more than the normal half-spread, so filling it is profitable on average. The risk is a cascade: each liquidation pushes the price into the next band, and a maker with resting bids buys all the way down. Near a dense band, such as $43,000 and below here, the sensible response is wider and smaller bids, tighter inventory limits and a faster hedge on another venue. The bands are model estimates built from assumed :term:`leverage`, not orders in the :term:`order book`.
- The CVD split is a measure of adverse selection by order size. If large takers have been net sellers, a large fill on the bid carries more information than a small one. A maker can skew quotes downward and treat size as a toxicity feature in its fill model. Two cautions apply. Every aggressive sell was bought by someone, mostly makers who then hedged, so the figure does not prove that whales are "distributing". Large sell flow can also be hedging of spot or options positions.
- Negative dealer gamma, if true, means hedgers trade in the direction of the move. Short-horizon returns then trend more and revert less, which is the bad case for a market maker whose profit depends on prices coming back after a fill. Expect higher realised volatility, wider optimal spreads and more one-sided inventory. Positive gamma gives the opposite, friendlier conditions.
- Positive funding and longs sitting about 10% underwater point the same way. Carrying long inventory costs funding and carrying short inventory earns it, although at this rate, about 6% annualised if paid hourly as on Hyperliquid, the effect is small against spread income. Trapped longs are likely sellers into bounces, as chart 2 shows for December 20-21.

The post is a discretionary market view. Its figures come from the Alphractal and CryptoQuant charts and we have not checked them.

By 0xFadistan.eth (`@0xFadistan <https://x.com/0xFadistan>`__), published December 21, 2026.

`Read the post <https://x.com/0xFadistan/status/2134987498631618671>`__.

Net Volume in Crypto Alphas: Spot, Futures or Both Combined
-----------------------------------------------------------

Two linked X posts by Stat Arb (@quant_arb) on a common mistake in crypto :term:`alpha signals <Alpha signal>` built from net volume, usually defined as aggressive buying minus aggressive selling. The title above is ours.

The first post says that net volume has two very different meanings, depending on whether spot and futures are added together or one is used alone. In small coins, futures net volume alone shows huge spikes when :term:`basis trades <Cash and carry>` are opened or closed, and these vanish in spot plus futures. Modelling futures effects on their own is fine, the author says, but leaving out spot changes what the alpha measures. The second post quotes the first and adds an example: the same net volume alpha built from spot, futures and both combined. Each market alone has a huge spike from extreme values, and the combined version has very little.

**Why the two versions differ.** A basis trader buys spot and sells the same amount of :term:`perpetual futures <Perpetual future>` to collect the premium or the :term:`funding rate`. Futures data alone shows heavy selling, and spot data alone shows heavy buying. Neither is a view on the coin's price, and in the sum they cancel. Spot plus futures therefore approximates net directional demand for the coin. Futures alone mixes that demand with hedging and basis flow. Small coins suffer most, because one basis trade can be large next to their normal volume.

**What the charts show.** All three backtests cover 2022–2024 on the same coins and hours ("Top 200 matched") and are before costs. Profit is additive, not compounded.

.. list-table::
   :header-rows: 1

   * - Net volume from
     - Sharpe 2022–2024
     - Profit 2022–2024
     - Sharpe 2022
     - Sharpe 2023
     - Sharpe 2024
   * - Spot only
     - -0.08
     - -11.36%
     - -0.28
     - 0.31
     - 1.17
   * - Futures only
     - 0.79
     - +143.49%
     - 0.71
     - 5.58
     - 1.38
   * - Spot + futures
     - 1.99
     - +73.28%
     - 0.61
     - 5.26
     - 1.35

Most of the gap comes from one event around 11–12 May 2022, which matches the collapse of Terra's LUNA, although the author does not name it. Reading from the charts, the futures version jumped from about +7% to +116% and settled near +72%. The spot version fell from about +8% to -76% and settled near -27%. The combined version spiked from about +8% to +19% and came straight back. The futures version has the larger profit, but close to half of it is this single event, which is luck rather than a repeatable edge.

Our reading adds a caution. Outside that event, combining made little difference: in 2023 and 2024 the futures-only :term:`Sharpe` was slightly higher than the combined one. These charts show that combining removes a dangerous outlier. They do not show that it predicts better in normal conditions.

**What kind of strategy this is.** It is :term:`cross-sectional <Cross-sectional analysis>` :term:`statistical arbitrage` at medium frequency, driven by order flow. Coins are compared with each other each hour and held long or short by relative signal strength, rather than traded one at a time on a market forecast. The posts do not say whether the signal follows the flow or bets against it. The methods visible in the charts are:

- **Specific return targets.** "Spec 0–1h" is the coin's own return over the next hour, normally what remains after market and other common factors are removed (:term:`residualisation`). The signal is then not rewarded for simply being long Bitcoin's direction.
- **Normalisation, then decay.** The raw flow is scaled first. Its effect then fades with an 8-hour decay and is dropped after 24 hours. This spreads trading over time and lowers turnover.
- **Matched samples.** The three versions use identical coin-hours, so the difference comes from the data definition and not from different coins.
- **A labelled selection sample.** The charts say "not untouched OOS": this period was used to choose the signal, so the results are not a clean :term:`out-of-sample <Out-of-sample testing>` test.

**What it means for strategy development.** These points are ours:

- Decide what a feature should measure before testing it. Use spot plus futures for directional demand. Futures flow alone, or futures minus spot, suits models of the basis, funding, crowding or liquidations.
- Add spot and futures in the same unit, such as dollars, before normalising. If each is scaled separately first, equal and opposite trades no longer cancel.
- Cancellation is only as good as the data. The two legs may trade on different exchanges, against different quote currencies or at different times.
- Plot the profit curve and check how much comes from the best and worst few days. The futures version's +143% looks better in a summary table than it is. Capping extreme signal values and position sizes is a second line of defence.
- Check costs early. The combined version earned about 0.28 :term:`bps <Basis point>` per hour on average, and about 0.14 in 2024. The posts give neither turnover nor the size of the book, so whether it survives :term:`transaction costs <Transaction cost>` is unknown. The fall in Sharpe from 5.26 in 2023 to 1.35 in 2024 may also mean the edge is fading.

The posts do not define "MONV", the signal's label in the charts, or give its formula, data source or code, so the results cannot be reproduced from them.

By `Stat Arb (@quant_arb) <https://x.com/quant_arb>`__, December 24, 2026.

`Read the first post, on the two interpretations <https://x.com/quant_arb/status/2136095481381945478>`__.

`Read the second post, with the example charts <https://x.com/quant_arb/status/2136096242203512911>`__.

Order Imbalance and Individual Stock Returns: Theory and Evidence
-----------------------------------------------------------------

Tarun Chordia and Avanidhar Subrahmanyam study how daily order imbalance, meaning buyer-initiated minus seller-initiated trades, relates to the returns of individual stocks. In their model, large traders split orders over several days and :term:`market makers <Market making>` with limited appetite for inventory absorb the flow. This makes imbalances persist from day to day and pushes prices in the same direction for a while.

Our summary: the sign of the effect depends on what else is in the regression. On its own, yesterday's imbalance predicts today's return positively, because buying tends to be followed by more buying. Once today's imbalance is included, the sign on yesterday's turns negative, as part of the earlier price pressure reverses. The one-day prediction is statistically significant only for the three smaller of four size groups. Imbalances six to ten days old have a weak negative effect, so the pressure unwinds slowly. For anyone building a net volume signal, this is the classic reference on whether to follow or fade the flow. It is the stock market counterpart to the crypto example in `Net Volume in Crypto Alphas: Spot, Futures or Both Combined`_.

Data and code: more than 1,100 New York Stock Exchange stocks over 1988–1998, from the ISSM and TAQ trade databases, with trades signed by the Lee and Ready algorithm. No code is released.

Key metrics: a strategy that buys at the opening ask after a positive imbalance day and sells at the closing bid, or the reverse, earned 0.09% a day on average over 1993–1998. This includes the :term:`bid-ask spread` but not commissions. The average was 0.23% for the smallest quarter of firms and 0.03% for the largest, and 0.55% for small firms after extreme imbalances. The authors say commissions could wipe out the profit for individual investors. No Sharpe ratio or drawdown is reported.

The saved PDF is the October 2002 working paper, so figures may differ from the version published in the Journal of Financial Economics 72(3), 2004.

By Tarun Chordia and Avanidhar Subrahmanyam.

`Read the paper <https://doi.org/10.1016/S0304-405X(03)00175-2>`__

Order Imbalance, Liquidity, and Market Returns
----------------------------------------------

Tarun Chordia, Richard Roll and Avanidhar Subrahmanyam measure daily order imbalance for the whole New York Stock Exchange and relate it to liquidity and market returns. It is the market-wide companion to `Order Imbalance and Individual Stock Returns: Theory and Evidence`_.

Our summary: imbalance explains a large part of what the market does on the same day, but very little of what it does the next day. Investors as a group are contrarian: they buy after declines and sell after rises. Large imbalances in either direction go with lower liquidity. Without knowing the current day's imbalance, the previous day's has no significant power to predict S&P 500 returns. The exception is after days with both heavy selling and large losses, which tend to be followed by a rebound. Heavy buying days show no such pattern. The lesson for signal research is that a strong same-day fit between flow and returns is not evidence of a tradable forecast.

Data and code: S&P 500 stocks on the NYSE over 1988–1998, 2,778 trading days, with trades signed as buys or sells. No code is released.

Key metrics: imbalance and its lag explain about 28% of daily S&P 500 return variation, and 33% with lagged returns added. When only past information is used, the figure falls to about 0.9%. For the 235 days with heavy selling and large losses, a next-day regression explains about 10%. No trading strategy is tested.

By Tarun Chordia, Richard Roll and Avanidhar Subrahmanyam. Published in the Journal of Financial Economics 65 (2002).

`Read the paper <https://doi.org/10.1016/S0304-405X(02)00136-8>`__

Order Imbalance and the Pricing of Index Futures
------------------------------------------------

Joseph K.W. Fung asks whether order imbalance in the stocks of an index explains the gap between index futures and the index itself. The setting is Hong Kong around the Asian financial crisis, when both imbalances and the :term:`futures basis <Spot-forward basis>` moved widely. The test allows for realistic trading costs and actual dividends.

Our summary: the gap between futures and their fair value moves with the imbalance in the underlying stocks. Heavy stock selling goes with futures trading below fair value, and heavy buying with futures above it. Selling has the stronger effect, and the gaps it creates last longer, because closing them means short selling stocks, which is costly and difficult. Fung concludes that index arbitrageurs supply liquidity to the futures market when the stock market is out of balance. For crypto, the useful parallel is that spot flow and the futures basis are linked through arbitrage, so flow in one market should not be read without the other.

Data and code: transaction records with bid and ask quotes for Hang Seng index futures and the index stocks, May 1996 to April 1998. No code is released.

Key metrics: regression evidence only, from daily and one-minute data. No trading returns are reported.

The saved PDF is Hong Kong Institute for Monetary Research Working Paper 13/2006. The published version is in the Journal of Futures Markets 27(7), 2007.

By Joseph K.W. Fung.

`Read the paper <https://doi.org/10.1002/fut.20264>`__

Order Imbalance and the Dynamics of Index and Futures Prices
------------------------------------------------------------

Joseph K.W. Fung and Philip Yu extend `Order Imbalance and the Pricing of Index Futures`_ from the size of the futures-index gap to how that gap closes. They model the two prices as pulling back towards each other and test whether stock order imbalance changes the speed.

Our summary: imbalance slows the correction when it pushes the index the opposite way from arbitrage. This helps explain why an apparent arbitrage can stay open for some time: the flow that created it is still running. Stock imbalance leads index returns by about three minutes, shrinking to one minute in the crisis period. Imbalance and futures returns lead each other in both directions, with the futures lead getting stronger in the crisis. For a basis trader, the practical point is to look at current flow before assuming that a wide gap will close quickly.

Data and code: one-minute data for Hang Seng index futures and the 33 index stocks, May 1996 to December 1998, excluding August 1998 because of unusual conditions. The method is a smooth transition error-correction model. No code is released.

Key metrics: adding order imbalance significantly improves the model's explanatory power. No trading returns are reported.

The saved PDF is Hong Kong Institute for Monetary Research Working Paper 7/2007. The published version is in the Journal of Futures Markets 27(12), 2007.

By Joseph K.W. Fung and Philip Yu.

`Read the paper <https://doi.org/10.1002/fut.20288>`__

The Quarter-Hour Effect: Periodic Algorithmic Trading and Return Predictability in Cryptocurrency Futures
---------------------------------------------------------------------------------------------------------

Chan Kim and Peter Reinhard Hansen study the bursts of volume and volatility that occur in crypto at every minute, five minutes and quarter hour. They link the bursts to trading algorithms that run on standard time bars, and test whether trading at these moments predicts returns.

Our summary: the first ten seconds of each quarter hour carry information that other moments do not. Net :term:`taker <Taker order>` volume in that window, scaled by total volume, predicts returns over the next four to twelve hours. The relation is negative over the first half hour, then turns positive and typically peaks at eight to twelve hours. Order imbalance at ordinary times, or at one-minute openings, has little predictive power. The result holds when funding settlement times are excluded. Separately, the return over those first ten seconds is itself partly predictable from earlier quarter-hour openings and technical indicators. For signal design, this suggests that when flow is measured can matter as much as how much there is, and that the sign can change with the holding period.

Data and code: public Binance aggregate trades for six USDT :term:`perpetual futures <Perpetual future>` (BTC, ETH, XRP, SOL, DOGE and ADA), January 2021 to October 2024. The data can be downloaded from Binance. The authors say replication code will be made available.

Key metrics: the opening-return forecast has an average out-of-sample R² of 3.4%, and gets the direction right 57% of the time. It is worth about 0.5 :term:`bps <Basis point>` per quarter hour, roughly a twentieth of a round trip at Binance's standard 5 bps taker fee, so the authors present it as an aid to execution and quoting, not a standalone strategy. The four-to-twelve-hour imbalance result comes from full-sample regressions, not an out-of-sample test, and covers futures only, without spot volume.

By Chan Kim and Peter Reinhard Hansen.

`Read the paper <https://arxiv.org/abs/2607.09426>`__

Using Order Size For Alpha
--------------------------

An early strategy article by the author, testing whether changes in average trade size predict crypto returns. It is for readers interested in how a simple daily idea is turned into a :term:`backtest`.

Our summary: the strategy asks whether people are suddenly trading in larger amounts than is normal for that asset. The author reads this as rising interest and a reason to buy, and a fall as a reason to sell. A second version looks only at aggressive buying, as a rough proxy for retail demand. Scores are adjusted for :term:`volatility` to limit trading, and the portfolio buys the highest-ranked asset and shorts the lowest each day. It is described as delta neutral, meaning equal money on each side, but the two assets can still move very differently.

The test uses 16 Binance perpetual futures from early 2021 to early 2023, with exchange fees and estimated spreads deducted. The first version returned 5.6% a year with a :term:`Sharpe` ratio of 0.41 and a maximum drawdown of 10.7%. The second returned 10.3% a year, with a Sharpe ratio of 0.78 and a drawdown of 11.6%. Each side used 10% of capital.

The author warns that Sharpe ratios below 1 to 1.5 are often noise and says they would not run this strategy as it stands. Spreads are a single later snapshot, and the fee is the lowest tier, which most traders will not get. Our reading: holding one asset per side makes results depend on a few large moves, and choosing today's liquid assets may add :term:`survivorship bias`.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, February 8, 2023. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/using-order-size-for-alpha>`__.

A Real HFT/MFT Alpha
--------------------

A brief article presenting an hourly signal for ranking cryptocurrencies against each other. It is for researchers working with order book data who trade long-short portfolios.

Our summary: the idea is a refinement of :term:`order book imbalance`, the balance between waiting buy and sell orders. The author splits that liquidity by age, using a simple proxy because true order age is not visible. New and old liquidity turn out to predict returns in opposite directions, so combining them is natural. Assets are then compared with each other at each point in time, and the portfolio is rebalanced every hour. The article gives little explanation of why the two groups behave differently.

The charts run from January 2022 to late 2025. Individual versions show :term:`Sharpe` ratios of 2.12 to 2.30, and the combined versions 2.36 and 2.48. The introduction claims a combined :term:`Sortino` ratio above 3, but only one of the two combined versions reaches this, at 3.21. The other shows 2.83.

The key caveat is cost. The tables report a profit of only 0.4 to 0.5 :term:`basis points <Basis point>` on traded volume, with very high turnover. The author calls it a raw signal, and no fees or :term:`slippage` are deducted. Our reading: it is unlikely to survive ordinary taker fees alone and fits better as an input to execution or market making. No out-of-sample test is shown, and there is a sharp one-off loss in 2022.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, April 6, 2026. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/a-real-hftmft-alpha>`__.

HFT Alphas Pt. 1
----------------

The first part of a planned five-part series that applies the author's research workflow to real data. It tests nine simple price and order book features on Binance perpetual futures for Bitcoin, Ether and Solana during 2025. It is for researchers who want to see a feature study rather than a finished strategy.

Our summary: the features fall into three families: recent price direction, reversal, and :term:`order book imbalance`, which compares the size waiting to buy with the size waiting to sell. Each is compared with returns over the next five seconds, and separately over the following ten seconds. This shows whether an effect lasts or fades at once. Imbalance near the best price is strongest at both horizons. The article ends with seven features kept for the shorter horizon and five for the longer one.

The best feature has an :term:`information coefficient <Information coefficient (IC)>`, the correlation between signal and later return, of about 0.14 at five seconds. This falls to about 0.01 for the later window. Annualised :term:`Sharpe` ratios reach almost 500 at the short horizon and about 40 at the longer one.

These figures are before costs and are not achievable returns. Features are chosen on the same year of data used to measure them, so the results are :term:`in-sample <In-sample testing>`. Only three assets are tested, and the two imbalance features look alike. The charted 15-second reversal feature works only with its sign flipped, so in our reading it behaves as momentum here.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, June 8, 2026. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/hft-alphas-pt-1>`__.

HFT Alphas Pt. 2
----------------

The second part of the author's series on short-term crypto signals. It widens the first study to 30 candidate features on Bitcoin, Ether and Solana futures. It is a brief, chart-led article for readers who have followed the first part.

Our summary: the new candidates cover traded volume, the balance between aggressive buying and selling, volatility, spreads, longer price moves and deeper :term:`order book imbalance`. The aim is to collect a broad set first and remove overlaps later. Imbalance remains the strongest group, and it weakens as orders further from the best price are included. Measures of buying versus selling volume come next among the new ideas. At the longer horizon, volatility and activity measures move up the correlation ranking.

The author keeps 14 features for the five-second horizon and 12 for the later window, using a cut-off :term:`Sharpe` ratio of 5 for the latter. The top features again show annualised Sharpe ratios near 500 at five seconds and about 40 in the later window. Most other features kept for the later window score below 10.

All results are before fees, and selection uses the same 2025 data as measurement, so there is no :term:`out-of-sample <Out-of-sample testing>` evidence yet. Many features are near duplicates, which the author plans to handle in later parts. In the charts, the deeper imbalance series stop around November 2025 while others run to the year end, so the comparison is not perfectly like for like.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, June 17, 2026. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/hft-alphas-pt-2>`__.
