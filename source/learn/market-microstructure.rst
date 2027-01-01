.. meta::
   :description: Research papers and posts on market microstructure, market making, price formation, bid-ask spreads, and limit order book dynamics.

Market Microstructure
~~~~~~~~~~~~~~~~~~~~~

Market microstructure is the branch of financial economics that studies how asset prices are determined through the trading process — how buyers and sellers interact, how information is incorporated into prices, and how market structure affects the cost and quality of price discovery. Key concepts include the bid-ask spread and its components (order processing, inventory, and adverse selection costs), price impact of trades, the limit order book as the primary mechanism for price formation in modern electronic markets, and the role of market makers as liquidity providers.

The research here spans foundational theory — the Glosten-Milgrom and Kyle models of informed trading, inventory models for optimal market maker quoting, the structure of strategic trading — and empirical applications: how market makers navigate the fill probability versus post-fill returns tradeoff, optimal exchange fee design, Bitcoin price discovery across fragmented venues, and the mechanics of the two-tiered funding rate market. Practical implementations range from the Avellaneda-Stoikov framework for high-frequency market making to order type taxonomy and execution strategy design.

Related topics include :doc:`Order Flow <./order-flow>` for OFI-based signals and flow toxicity, :doc:`Statistical Arbitrage <./statistical-arbitrage>` for cross-venue relative-value strategies, and :doc:`Algorithmic Trading <./algorithmic-trading>` for execution and live deployment topics.

The Market Maker's Dilemma: Navigating the Fill Probability vs. Post-Fill Returns Trade-Off
--------------------------------------------------------------------------------------------

This paper presents results from a live trading experiment on the Binance Bitcoin perpetual futures market, the most liquid crypto market globally. The authors submitted 232,897 minimum-sized maker orders over one week in a continuous quoting mode (always maintaining orders at top-of-book on both sides), of which 127,051 filled and 105,846 were cancelled unfilled. The experiment reveals a fundamental negative correlation between an order's fill probability and its post-fill returns: conditions that make fills more likely (such as adverse order book imbalance where the opposite queue is large and the near-side queue is small) are precisely the conditions that predict poor post-fill returns due to price persistence.

The paper demonstrates the consequences with a naive market making strategy that continuously quotes at the touch and rebalances to zero inventory after each fill. This strategy lost nearly 60% in three days, producing an annualised Sharpe ratio of −109 with an average holding time of 11 seconds and an average loss of 0.44 basis points per roundtrip. The authors then model "reversals" using logistic regression and random forest classifiers. A balanced-inventory strategy that only trades when the model predicts a reversal with probability exceeding the 0.24 threshold improves the Sharpe ratio to 11.97 (logistic regression) while maintaining 327 roundtrips per day.

`Read the paper <https://arxiv.org/abs/2502.18625>`__

Optimal Make-Take Fees in a Multi Market Maker Environment
-----------------------------------------------------------

This paper by Bastien Baldacci (Ecole Polytechnique), Dylan Possamai (ETH Zurich), and Mathieu Rosenbaum (Ecole Polytechnique) studies how an exchange should optimally design make-take fee contracts when multiple market makers compete on its platform. Using a principal-agent framework, the exchange (principal) offers fee contracts to N market makers (agents) who then set their bid-ask quotes in a Nash equilibrium. The exchange's revenue depends on the arrival rate of market orders, which is driven by the aggregate liquidity — the weighted sum of all market makers' spreads relative to an efficient price. The problem is solved as a two-step Stackelberg game: first, each market maker computes best-response spread strategies given others' quotes, yielding a Nash equilibrium characterised via a multidimensional system of BSDEs; second, the exchange solves a Hamilton-Jacobi-Bellman equation to find the optimal contract given these equilibrium responses.

The optimal contract is expressed in quasi-explicit form as a sum of stochastic integrals with respect to market order and efficient price processes, making it readily implementable. The contract is indexed only on aggregated order processes and the efficient price — the platform does not need to monitor cross-incentives between individual market makers. Each market maker's compensation consists of: a base payment calibrated to their reservation utility, per-trade rebates for executed orders (the "make" component), a risk-adjustment term for inventory and price exposure, and a deduction for the certain gains the agent would extract from their own optimisation. Crucially, the exchange can discriminate between market makers through the price-risk component based on their individual risk aversion parameters, while keeping the order-flow-based incentives uniform.

A key counterintuitive finding is that increasing the number of market makers does not necessarily improve the exchange's outcome. The function S(N) measuring platform PnL as a function of the number of market makers has a unique global maximum — numerically found at approximately N=3 for the paper's calibration. Beyond this optimum, adding market makers with comparable risk aversion actually decreases order arrival intensity, increases average spreads, and reduces platform profitability, because each maker receives a shrinking share of incentives (described as "a cake whose size increases slower than the number of people who eat it"). However, adding a market maker with higher risk aversion always reduces the average spread, while adding one with lower risk aversion increases the principal's capacity to offer incentives. Decreasing the taker cost increases platform PnL up to a point, while increasing the weight parameter reduces the best bid-ask spread and increases total order flow and PnL. In the limit as N goes to infinity, the optimal spread converges to the no-contract spread form but with a different value function, and the incentive terms vanish.

Mentioned by `Alcibiades <https://x.com/0xAlcibiades>`__ in `this discussion <https://x.com/0xAlcibiades/status/2041597210433880505>`__: Alcibiades frames exchange design as a principal-agent problem where successful venues must balance maker and taker incentives through carefully structured fee mechanisms. He argues that naive rebate rules create synchronised price patterns across makers, latency races concentrate rents among wealthy incumbents, and points programs are unsustainable bribery. The optimal design uses speedbump access to the book, charges takers a fee, pays a portion back to makers as a rebate per dollar of volume, and moves the two in lockstep — so that makers remain viable when their rebate-per-dollar exceeds adverse selection costs, and takers participate when execution costs fall below their alpha or hedging threshold. Hyperliquid (200ms blocks with tiered taker fees) and Lighter (variable latency speedbumps) are cited as real-world examples of this balanced approach.

`Read the paper <https://arxiv.org/abs/1907.11053>`__

Where Is the Price of Bitcoin Determined? Price Discovery in a Fragmented Market
----------------------------------------------------------------------------------

Riccardo Cosenza and Simon Stalder investigate price discovery for Bitcoin across regulated and unregulated spot and perpetual-futures venues using high-frequency data. They apply Hasbrouck information shares, Gonzalo–Granger component shares, and Putniņš information-leadership shares.

Our summary: this is the reference paper for the question "which venue sets the Bitcoin price?" The answer is blunt: unregulated crypto-native venues (primarily Binance spot and perpetual futures) dominate price discovery during the vast majority of trading hours. Regulated venues like Coinbase gain relative importance around specific fixing windows, notably the NY 4pm fixing used as an ETF NAV reference.

Key metrics: Binance's information share dominates across most hours of the trading day; Coinbase's share rises around the NY 4pm fixing.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4983566>`__

The Two-Tiered Structure of Cryptocurrency Funding Rate Markets
----------------------------------------------------------------

This study builds a high-frequency panel of perpetual funding rates spanning 26 exchanges (11 centralised, 15 decentralised) covering 749 symbols and roughly 35.7 million 1-minute observations over 8 days. It studies price discovery and arbitrage between CEX and DEX funding markets using Hasbrouck-style information share decompositions and transaction-cost-adjusted arbitrage backtests.

Our summary: this is the first paper to rigorously quantify the directional information flow between CEX and DEX funding rates. CEX funding leads DEX funding with no detectable reverse causality — about a 61% higher integration on the CEX side — meaning any cross-venue basis signal should be interpreted as CEX setting the mark and DEX adjusting to it. The paper also documents that roughly 17% of observations exhibit ≥20 basis point arbitrage spreads between venues, but only about 40% of the largest opportunities yield positive PnL after transaction costs. For anyone building a multi-venue funding-rate strategy, this provides both a benchmark (how much alpha is theoretically available) and a sobering check (how much survives execution).

Key metrics: CEX funding markets lead DEX markets with ~61% higher price discovery integration; ~17% of 1-minute observations show ≥20bp cross-venue arbitrage spreads; only ~40% of the top opportunities yield positive transaction-cost-adjusted PnL. High-frequency panel of 26 exchanges and 749 symbols.

`Read the paper <https://www.mdpi.com/2227-7390/14/2/346>`__

Market Microstructure Foundations
----------------------------------

A comprehensive introduction to market microstructure, the branch of financial economics that studies how investors' latent demands are translated into executed trades. The article covers the core building blocks including order-driven versus quote-driven markets, the role of market makers, price discovery mechanisms, and the concept of information asymmetry between market participants.

The post explores foundational theoretical models and their practical implications for trading decisions, risk management, and understanding the forces that shape asset prices. Topics include bid-ask spreads, transaction costs, market efficiency at the microstructure level, and the impact of market structure on price formation.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/market-microstructure-foundations-aabb765d9fd2>`__.

Strategic Trading Models
------------------------

An exploration of strategic trading models that provide rigorous frameworks for executing large orders while minimizing market impact and preserving informational advantages. The article covers foundational concepts including Kyle's Lambda estimation, the mechanics of price impact, and advanced execution tactics such as trade splitting, stealth trading, and the logic behind parent order strategies.

The post delves into how institutional traders balance the trade-off between execution speed and market impact, drawing on Kyle's 1985 seminal model and its extensions. It examines how informed traders optimally reveal their information through trading, and how these theoretical insights translate into practical algorithmic execution strategies used by quantitative trading firms.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/strategic-trading-models-baf99eecdf11>`__.

Information-Based Models in Market Microstructure
--------------------------------------------------

A comprehensive overview of information-based models in market microstructure, providing a framework for understanding how private information is incorporated into asset prices. The article traces the development of these models from Bagehot's foundational insights through to modern metrics like the Probability of Informed Trading (PIN) and Volume-Synchronized PIN (VPIN).

The post explores the theoretical underpinnings of information asymmetry, adverse selection, and the strategic behavior of informed and uninformed traders. It covers the Glosten-Milgrom sequential trade model, the Kyle continuous auction model, and how these frameworks explain the mechanics of price discovery, liquidity provision, and trading costs in modern markets.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/information-based-models-in-market-microstructure-6d8c7b8dbfa9>`__.

Inventory Models in Market Microstructure
-----------------------------------------

A comprehensive overview of inventory models in market microstructure, which provide a systematic framework for understanding how market makers quote bid-ask spreads to control inventory risk and maximize profitability. The article covers foundational models by Garman (1976), Stoll (1978), and Ho and Stoll (1981), as well as advanced topics such as optimal inventory control and the Avellaneda-Stoikov framework.

The post explores how uncontrolled inventory exposes market makers to adverse price movements, and how optimal quoting strategies dynamically adjust spreads based on current inventory levels, risk aversion, and market volatility. The Avellaneda-Stoikov model is presented as the modern standard for high-frequency market making.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/inventory-models-in-market-microstructure-2956ba9b31cb>`__.

Bid-Ask Spread Decomposition
-----------------------------

A detailed guide to decomposing the bid-ask spread into its fundamental components: order processing costs, inventory holding costs, and adverse selection costs. The article covers the theoretical models behind each component, methods for empirical estimation including the Roll (1984) and Madhavan-Richardson-Roomans (1997) approaches, and their behavior across different market conditions.

The post also examines time-varying spread dynamics, cross-sectional variation in spread components across different assets, intraday U-shaped spread patterns, and the impact of electronic versus floor trading on spread composition.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/bid-ask-spread-decomposition-1a5ddfd8f554>`__.

Market Liquidity
----------------

An overview of essential measures of market liquidity, from classic spread-based measures to more advanced model-based indicators. The article covers effective spread, realized spread, quoted depth, Amihud illiquidity ratio, Kyle's Lambda, and other key metrics used to quantify the ease with which assets can be traded without significantly affecting their price.

The post explores the theoretical underpinnings and practical applications of each liquidity measure, explaining how they capture different dimensions of liquidity including tightness, depth, resiliency, and immediacy.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/market-liquidity-c66bd2c8ca5a>`__.

Limit Order Book Structure
--------------------------

A comprehensive overview of the limit order book (LOB), the fundamental data structure representing real-time supply and demand for financial instruments. The article covers key components including price-time priority, pro-rata allocation, order book depth, Level I/II/III market data, order book imbalance as a predictor of short-term price movements, queue position, and visible versus hidden depth.

The post explains how understanding LOB structure provides insights into market sentiment, liquidity, and short-term price dynamics. For traders and portfolio managers, this knowledge informs trading strategies, improves execution quality, and enhances risk management.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/limit-order-book-structure-2aed9971e998>`__.

Understanding Order Types
--------------------------

A detailed guide to the order types that translate trading strategies into executed trades in modern financial markets. The article covers market orders, limit orders, stop orders, stop-limit orders, iceberg orders, and more complex conditional and algorithmic order variants, examining their mechanics and strategic applications within the limit order book framework.

The post emphasizes that understanding order types is fundamental to managing execution costs, controlling market impact, and optimizing portfolio performance.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/understanding-order-types-462f69e62a85>`__.

Why Cumulative Volume Delta Fails Traders
-----------------------------------------

An examination of why Cumulative Volume Delta (CVD), despite its apparent objectivity, consistently misleads traders. The post argues that CVD wins traders over in hindsight — after a session ends, the CVD chart appears to confirm moves cleanly — but in real time, the signal breaks down because CVD measures aggression totals, not who is actually in control of the auction.

The core issue is that CVD assumes aggressive buying should push price up and aggressive selling should push it down, but this ignores the role of passive absorption by limit orders. Instead of relying on CVD as a directional signal, the author advocates examining delta on lower timeframes to observe how aggression is being absorbed or accepted at specific price levels.

By Sierra Trading.

`Read the blog post <https://beyondcandlesticks.substack.com/p/why-cumulative-volume-delta-fails>`__.

TradeFM: A Generative Foundation Model for Trade-flow and Market Microstructure
--------------------------------------------------------------------------------

TradeFM is a 524M-parameter generative Transformer that learns unified trade-flow dynamics directly from billions of trade events across more than 9,000 US equities. The model introduces scale-invariant features and a universal tokenization scheme that map the heterogeneous, multi-modal event stream of order flow into a unified discrete sequence, eliminating asset-specific calibration. Integrated with a deterministic market simulator, TradeFM-generated rollouts reproduce key stylized facts of financial returns including heavy tails, volatility clustering, and absence of return autocorrelation. The model generalizes zero-shot to geographically out-of-distribution APAC markets (Japan and China) with moderate perplexity degradation.

Our summary: the paper's core contribution is demonstrating that the foundation model paradigm — pre-train a large model on massive heterogeneous data, then transfer — works for market microstructure. Rather than calibrating separate models per asset, TradeFM learns a single model across all liquidity regimes and asset types. Practical applications include synthetic data generation for illiquid assets, stress testing under counterfactual scenarios, and training reinforcement-learning-based trading agents.

Key metrics: TradeFM achieves 2-3x lower distributional error than Compound Hawkes baselines across all return intervals.

Mentioned by Iqbal Zainal in `this discussion <https://www.linkedin.com/posts/yllvar_technical-research-publication-ugcPost-7452713814543761408-KFAI/>`__.

`Read the paper <https://arxiv.org/abs/2602.23784v1>`__

Trading Costs
-------------

Frazzini, Israel, and Moskowitz (AQR / Yale, working paper, 2018) measure real-world trading costs and the price impact function of a large institutional money manager using a singular dataset: $1.7 trillion of live executed trades across 21 developed equity markets from August 1998 to June 2016. Where previous academic work largely relied on TAQ (trade-and-quote) data aggregated across all traders or on theoretical models calibrated to daily price-and-spread series, this paper uses actual orders and live executions from a single large manager — including the market price at trade initiation, the amount traded, and the per-share execution price. This lets the authors compute a precise implementation-shortfall measure of price impact and decompose it across trade type (initiate vs. cover, long vs. short), stock characteristics, trade size as a fraction of daily volume, time, and exchange.

The headline empirical finding is that actual trading costs for a patient institutional trader are roughly an order of magnitude smaller than the cost estimates produced by TAQ-calibrated models in the academic literature (e.g., Korajczyk and Sadka, Lesmond–Schill–Zhou, Novy-Marx and Velikov). The price-impact function is non-linear in trade size, well described by a square-root law with exponent ≈ 0.5 — consistent with Kyle (1985), Almgren et al. (2005), and the BARRA models. Price impact rises with market volatility, declines over time across markets, and is larger for smaller stocks and stocks with higher idiosyncratic risk. The authors validate the model out-of-sample by predicting the realised costs of large passive index funds (Vanguard's S&P 500 fund and BlackRock's iShares Russell 2000 ETF) accurately, while TAQ-calibrated models overshoot index-fund costs by several multiples.

Our summary: this is the most important practical reference for whether systematic strategies — momentum, trend following, value, low volatility — survive real-world implementation. The implication for the Hurst–Ooi–Pedersen "Demystifying Managed Futures" framework, and for cross-sectional momentum more broadly, is that the gap between gross and net Sharpe is materially smaller for a patient, sophisticated trader than naive TAQ-based academic backtests suggest. Conversely, the paper is a caution against drawing strong conclusions from any single cost number: the authors explicitly note their estimates apply to a *patient* trader who provides rather than demands liquidity, executes via proprietary algorithms that decide *when* to trade but not *what* to trade, and operates at institutional scale. Retail traders, intra-day strategies, and impatient liquidity demanders face costs much closer to the TAQ estimates. The paper is also notable for separating temporary from permanent price impact and for being one of the few papers to verify cost models against independent broker data (ITG, Deutsche Bank, JP Morgan) and the ANcerno database, which collectively cover 2,000+ institutions and 2,000+ brokers globally.

Data: $1.7 trillion of live executed trades from a single large money manager (AQR) across 21 developed equity markets, August 1998 to June 2016. Out-of-sample validation uses broker-reported costs (ITG, Deutsche Bank, JP Morgan), the ANcerno institutional database, and live cost data from Vanguard's S&P 500 fund and BlackRock's iShares Russell 2000 ETF. The live trade dataset is proprietary and not released. The fitted cost model — a square-root price impact function in trade size with calibrated coefficients for market conditions and stock characteristics — is fully specified in the paper and can be reimplemented by practitioners, but exact replication of the calibration requires the AQR execution database.

Key metrics: average market impact across all trades is 9.97 basis points, mean implementation shortfall is 11.02 basis points (a 1.05 bp gap reflecting timing slippage between order arrival and execution). Median costs are lower at 6.18 and 8.63 basis points respectively; value-weighted means are higher at 15.14 and 16.06 basis points, indicating that the largest trades carry the highest costs. Effective bid-ask spread averages less than 0.015% per year across all trades, because most orders are executed passively as limit orders providing liquidity. The average bid-ask spread at order arrival is 21.33 bps, so the live trader pays well under half the quoted spread by patient execution. Most of the price impact is permanent: only 1.26 bps of the 9 bps average is reversed within the next 24 hours, and only 2.08 bps of total price impact reverses the next day. Large-cap stock trades generate 8.90 bps of market impact versus 18.95 bps for small-cap stocks. Cost as percentage of VWAP is just 4.50 bps on average. The fitted price-impact function has a power-law coefficient close to 0.5 in trade size as a fraction of daily volume. 99.9% of intended trades complete, with average realised completion horizon under one day.

By Andrea Frazzini, Ronen Israel, and Tobias J. Moskowitz.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3229719>`__

High-Frequency Market-Making with Inventory Constraints and Directional Bets
-----------------------------------------------------------------------------

This paper by Pietro Fodra and Mauricio Labadie extends the classical Avellaneda-Stoikov market-making framework ("High-frequency trading in a limit-order book", Quantitative Finance 2008) and the Gueant-Lehalle-Fernandez-Tapia model ("Dealing with inventory risk", 2011) to a general class of non-martingale mid-price processes. The authors solve for optimal bid and ask quotes under both linear and exponential PNL utility functions, using stochastic control and Hamilton-Jacobi-Bellman equations. A key innovation is an inventory-risk-aversion parameter that penalises the market-maker for ending the day with non-zero inventory, giving her direct control over inventory risk and indirect control over the moments of her PNL distribution (variance, skewness, kurtosis, VaR).

Our summary: the paper's central contribution is enabling a market-maker to place directional bets on price trends while mathematically controlling inventory risk. When the mid-price follows a mean-reverting Ornstein-Uhlenbeck process rather than a martingale, the market-maker places non-symmetric limit orders -- tightening her bid and widening her ask when she expects prices to fall, and vice versa. The framework derives closed-form solutions for optimal quotes under both utility functions and provides explicit formulas for the optimal spread and indifference price as functions of the drift, volatility, mean-reversion speed, inventory risk aversion, and current inventory level. The paper also generalises to arbitrary penalty functions on terminal inventory.

The authors use simulated data with an Ornstein-Uhlenbeck mid-price process (parameters: k=100, A=1500, n=1000 limit orders per day, daily volatility 5%, mean-reversion speed a=1). 100,000 Monte Carlo simulations were run across three directional-bet scenarios (price down 2%, flat, up 2%) and three inventory-penalty levels. No real market data or code is provided; the framework is fully analytical with closed-form solutions that can be implemented by practitioners.

Key metrics: under a mean-reverting mid-price with a correct 2% directional bet, the mean-reverting strategy without inventory penalty achieves a mean PNL of 14.29 versus the martingale benchmark's 11.04 (a 29% increase), but at the cost of enormous inventory risk (inventory std dev 418 vs 33). Adding a small inventory penalty (eta=0.0001) brings inventory std dev down to 1.54 while maintaining a mean PNL of 11.58 and improving the Sharpe ratio to 7.51 (vs 1.04 without penalty). Under the exponential utility with the same penalty, the Sharpe ratio reaches 24.65 with tight inventory control. With higher inventory penalty (eta=0.001), the linear ABM benchmark achieves Sharpe 31.06 and the exponential ABM reaches 27.47, all with inventory 90% quantile of [-3,3]. The paper demonstrates that the market-maker can increase average PNL by more than 15% versus the martingale benchmark while carrying higher risk, or sacrifice 5% of benchmark PNL to more than double her Sharpe ratio.

Mentioned by Ruuj in `this discussion <https://x.com/RuujSs/status/2064055379177492772>`__.

`Read the paper <https://arxiv.org/abs/1206.4810>`__

Why Hyperliquid Lags Binance: Perp DEX Lead-Lag Analysis
---------------------------------------------------------

Arrakis Finance ran a modified Hayashi-Yoshida lead-lag estimator across three crypto perpetual swap venues — Hyperliquid, Binance Futures USDT-M, and Lighter — covering the top 29 crypto assets by market cap over a 16-day window ending 26 February 2026. The method takes two asynchronous trade tapes, shifts one in time across a grid from −2,000 ms to +2,000 ms in 100 ms steps, and reads off the shift where the cross-correlation peaks. Fills are split into bid-side and ask-side streams to suppress bid-ask bounce noise at sub-second resolution.

The results are unambiguous: Binance led Hyperliquid for all 29 assets (median lag ~700 ms), Lighter led Hyperliquid for 27 of 29 assets, and Binance led Lighter for 23 of 29 assets (median lag ~100 ms). The three pairwise lags satisfy transitivity with a median residual of only −33 ms, confirming that the lag is structural rather than an artefact of any single pair. The article traces Hyperliquid's ~700 ms lag to its on-chain matching architecture: every fill waits for HyperBFT consensus finality (~200 ms per block), and a maker-taker round-trip spanning two consecutive blocks adds another ~500 ms. Lighter avoids this by matching off-chain in a Sequencer and enforcing decentralisation at the settlement layer via zk-proofs to Ethereum, buying speed at the cost of relocating the trust boundary from matching to settlement. The article discusses three potential architectural changes Hyperliquid could adopt — tighter BFT pipelining, a pre-confirmation layer, and decoupling matching from consensus — each with its own trust-assumption trade-offs.

Discussed by `ltrd (@ltrd_) in this thread <https://x.com/ltrd_/status/2064064213601923519>`__, who cautions that the 100 ms analysis window is too coarse for HFT-grade conclusions: crypto venue latency is already sophisticated enough that 10/50/100 ms bins measure exchange clock drift more than genuine price discovery. ltrd argues that Lighter does not truly "lead" Hyperliquid in any trading sense — the apparent lead is an artefact of faster matching engine execution rather than independent information arrival — and that Binance's leadership over Lighter on assets like ETH is masked by the coarse binning.

By Arrakis Finance (@web3_pastel).

`Read the blog post <https://arrakis.finance/blog/crypto-price-discovery>`__

The Contemporaneous Power of Dealer Gamma: Why Gamma Positioning Momentum Explains Same-Day Equity Returns Better Than Its GEX Level
----------------------------------------------------------------------------------------------------------------------------------

ALPresi Research investigates how options-dealer gamma positioning shapes intraday S&P 500 price action, drawing a sharp distinction between the *level* of gamma exposure (GEX) and its daily *rate of change*. The thesis is that what moves prices on a given day is the flow — how much hedging pressure dealers are applying right now — rather than the static stock of positioning. The study uses 15 years of daily S&P 500 returns paired with aggregate dealer gamma metrics built on Squeezemetrics' Gamma Exposure framework, constructing the positioning level, a normalized level, and a momentum (daily-change) series.

A stationarity diagnostic is central to the argument: gamma positioning momentum is strongly stationary, while the positioning level is non-stationary, especially after 2020 — which undermines naive regressions on the level. Empirically, momentum explains roughly 17.7% of same-day return variation with a significant positive correlation, versus only ~6.6% for the level. Sorting days into momentum quintiles shows a monotonic pattern, with the strongest-positive-momentum days (Q5) averaging +0.95% and the strongest-negative (Q1) averaging −0.82%. An error-correction/cointegration analysis points to a long-run equilibrium relationship, though regime shifts around 2020 limit firm conclusions. The practical implication is that the change in dealer hedging pressure, not the absolute GEX level, is the better contemporaneous descriptor of same-day equity moves.

By ALPresi Quants, ALPresi Research.

`Read the blog post <https://alpresiresearch.com/blog/the-contemporaneous-power-of-dealer-gamma-why-gamma-positioning-momentum-explains-same-day-equity-returns-better-than-its-gex-level/>`__

Stop Calculating Correlations, Start Calculating Market Curvature
-----------------------------------------------------------------

Nathaniel Brodetsky argues that most quant systems "trade noise and call it a strategy" because the model is flawed from the start: taking raw prices, building a correlation matrix, and feeding it to a machine-learning model throws away the structure that actually matters. In his framing the instruments in a book are not independent scalar variables — they are linked by cross-impact, margin, and order-routing constraints, and are better described as sections of a vector bundle over a curved manifold. A correlation matrix is then only the flat, linear shadow of that curved geometry; the curvature itself is what you are really trading.

The mechanism the post describes is a pipeline from microstructure to differential geometry: the order book is turned into a dynamic graph, which in the continuum limit becomes a Riemannian manifold; order flow on that graph is run through a Hodge decomposition into three orthogonal components, of which only the co-exact part (divergence-free, loop-like flow that is "topologically protected from diffusion") is traded. The claim is that this co-exact circulation is an arbitrage signal — a book-topology invariant rather than an indicator or a pattern — and that when a non-zero holonomy appears the system opens a position before a conventional trader even registers the "correlation breakdown" as noise. The author reports that a full cycle (snapshot of the book to signal) runs in under 1 ms on a single GPU using "pure linear algebra on the device, no ML, no lookahead."

Editorial note: this is a provocative LinkedIn manifesto, not a peer-reviewed result, and its latency and profitability claims are unverified. The underlying idea, however, is not new — that arbitrage is the *curvature* (or *holonomy*) of a connection on a fibre bundle over the market is a genuine, decades-old research program (Ilinski's gauge theory of arbitrage; Farinelli's geometric arbitrage theory), and the Hodge/Helmholtz decomposition of flows on a graph is a well-established technique (HodgeRank). The glossary below links the post's vocabulary to that literature so the terms can be read against their sources.

Key terms and literature:

- **Cross-impact** — Trading one instrument moves the prices of *other* instruments; it is the off-diagonal structure of the price-impact matrix, and one of the reasons the post says instruments are not independent. See Benzaquen, Mastromatteo, Eisler & Bouchaud, `Dissecting cross-impact on stock markets: an empirical analysis <https://arxiv.org/abs/1609.02395>`__ (2016).

- **Order flow** — The signed stream of limit orders, market orders, and cancellations at the book; over short horizons the dominant driver of price changes via order-flow imbalance. The post applies its decomposition to this flow. See Cont, Kukanov & Stoikov, `The Price Impact of Order Book Events <https://arxiv.org/abs/1011.6402>`__ (Journal of Financial Econometrics, 2014).

- **Vector bundle / section / fibre bundle** — A geometric object that attaches a vector space (a "fibre") to each point of a base space; a *section* selects one vector per point. Calling instruments "sections of a vector bundle" means each instrument's state lives in a fibre that varies smoothly across the market rather than being a free-standing scalar. The financial use is developed in the gauge-theory references below; standard text: M. Nakahara, *Geometry, Topology and Physics*.

- **Riemannian manifold / curvature** — A smooth space equipped with a metric (a local notion of distance and angle), whose *curvature* measures how far it bends away from flat Euclidean space. The post's line "correlation is a flat approximation of a geometric curve" is the claim that a correlation matrix is the linearised, zero-curvature shadow of this geometry. Standard text: M. do Carmo, *Riemannian Geometry*.

- **Gauge connection / Yang–Mills curvature** — In gauge theory a *connection* specifies how to parallel-transport (compare) quantities defined at different points, and its *curvature* — the Yang–Mills field strength — measures the path-dependence of that transport. The post computes this curvature directly. Original paper: C. N. Yang & R. Mills, `Conservation of Isotopic Spin and Isotopic Gauge Invariance <https://doi.org/10.1103/PhysRev.96.191>`__ (Phys. Rev. 96, 191, 1954).

- **Gauge theory of arbitrage / holonomy** — The conceptual core, and the part with a real academic lineage: parallel-transporting capital around a closed loop of trades (FX conversions, discounting) and *not* returning to your starting value is a non-zero *holonomy*, which is exactly an arbitrage profit — so arbitrage is the curvature of the market's connection. See K. Ilinski, `Physics of Finance / Gauge Theory of Arbitrage <https://arxiv.org/abs/hep-th/9710148>`__ (1997), and S. Farinelli, `Geometric Arbitrage Theory and Market Dynamics <https://arxiv.org/abs/0910.1671>`__ (2009–2021), which writes arbitrage as the curvature of a principal fibre bundle and parameterises arbitrage strategies by holonomy.

- **Hodge (Helmholtz–Hodge) decomposition — exact, co-exact, harmonic** — Any flow defined on the edges of a graph splits orthogonally into three pieces: a *gradient/exact* part (a pure potential flow), a *co-exact* part (divergence-free rotational/curl flow — closed loops), and a small *harmonic* part. The post keeps only the co-exact loop component. Canonical reference for the discrete, graph version: Jiang, Lim, Yao & Ye, `Statistical ranking and combinatorial Hodge theory <https://arxiv.org/abs/0811.1067>`__ (HodgeRank; Mathematical Programming, 2011), which builds on the graph Helmholtzian / vector Laplacian.

- **Topological invariant / TQFT** — A quantity that does not change under continuous deformation of the underlying object; the author claims his signal is a *book-topology invariant* — robust to noise — rather than a fragile fitted pattern, and his profile headline references *Topological Quantum Field Theory (TQFT)*. Foundational reference: M. Atiyah, `Topological quantum field theories <https://doi.org/10.1007/BF02698547>`__ (Publ. Math. IHÉS 68, 1988).

By Nathaniel Brodetsky (Independent Quant Architect), posted on LinkedIn.

`Read the blog post <https://www.linkedin.com/posts/nathaniel-brodetsky-a08a511b5_most-quant-systems-trade-noise-and-call-it-ugcPost-7475250913813786624-B1y4/>`__

Are Tick, Volume and Dollar Bars Truly Information-Driven? Validating Bar Sampling on SIP Data
----------------------------------------------------------------------------------------------

Ahmed Nabil (Prometheus-IQ) empirically stress-tests the standard claim — following López de Prado — that tick, volume and dollar bars are superior to arbitrary time bars, asking whether they are truly "information-driven" on a modern US equity tape. Using a three-month SIP trade dataset, he shows the trade-size distribution is heavily left-skewed with 70.8% odd-lot prints (noisy transactions with no aggressive trading sign) alongside massive right-tail institutional block trades exceeding one million shares. Standard volume-bar sampling fails on this tape: share rank and dollar rank disagree severely across his portfolio (AAPL ranks 2nd by shares but 5th by dollars with a median print of ~$4,088; ASML ranks 5th by shares but 1st by dollars at ~$6,584 median). Tick sampling fares no better — an AAPL trade carries far less economic value than an ASML trade (median 13 shares / ~$3,859 vs 4 shares / ~$6,735), yet tick bars treat both as exactly "1 tick", measuring pure transaction frequency on an internalized, odd-lot-heavy tape rather than economic or information flow.

Standard dollar bars get a "yes and no": they capture transacted value well — speeding up when the tape is heavy, slowing when quiet — but blindly pool all volume and so fail to isolate asymmetric information flow. The post's answer is the dollar-runs bar, which closes not on total transacted value but when the directional persistence of signed order flow becomes statistically surprising. Compared to standard dollar bars, three properties stand out: dynamic frequency (bars generate only when signed print expectations are exceeded, tracking shifting information density), order-flow direction (runs isolate the true asymmetry between buy and sell sequences), and event detection (runs capture structural order-book changes before a standard dollar bar breaches its threshold, visible in the theta-to-expectation ratio). The post is part of a data-driven series validating the sampling layer of an ML trading pipeline rather than taking textbook prescriptions on faith.

By Ahmed Nabil.

`Read the post <https://www.linkedin.com/posts/ai-ahmed_ticks-volume-and-dollar-bars-are-mathematically-ugcPost-7485089005194166273-UEF-/>`__.

.. _the-volume-clock:

The Volume Clock: Insights into the High-Frequency Paradigm
----------------------------------------------------------

David Easley, Marcos López de Prado, and Maureen O'Hara (Journal of Portfolio Management, 2012) argue that what truly sets high-frequency trading (HFT) apart is not raw speed but a change of paradigm: strategic decisions made in a **volume-clock metric** — event-based time — rather than chronological ("wall clock") time. Their claim is that even if the speed advantage disappeared, HFT would persist because it exploits the structural weaknesses of low-frequency traders (LFTs) who still think in calendar time. This is the conceptual foundation for the whole family of information-driven bars: instead of sampling the tape at fixed time intervals, you divide the session into equal-activity buckets (e.g. 20,000-share or 200,000-contract increments) and let the sampling clock run fast when the market is active and slow when it is quiet.

Our summary: this is the anchor reference for *why* tick, volume, and dollar bars exist, and it traces the lineage explicitly — Mandelbrot & Taylor (1967) proposed a transaction clock, Clark (1970, 1973) a volume clock, and Ané & Geman (2000) showed the trade count recovers normality (all three of which are catalogued alongside this entry). The authors spell out three statistical advantages of working in volume time: it removes most intra-session seasonality, it partially recovers Normality and the IID assumption, and it fixes the random/asynchronous-transaction problem that corrupts correlation estimates on high-frequency data. The paper then connects sampling to microstructure risk: it reviews PIN and introduces the volume-clock reasoning behind VPIN (order-flow toxicity), catalogues predatory HFT species (quote stuffers, quote danglers, liquidity squeezers, pack hunters), and uses the 6 May 2010 flash crash as the cautionary case. A memorable microstructure detail — more than 50% of E-mini S&P 500 trades are for a single contract, and size-100 trades are ~17× more frequent than size-99 or size-101 because of round-number GUI buttons — directly foreshadows the odd-lot and print-size pathologies that later empirical bar-sampling studies (e.g. the SIP-data validation post in this collection) grapple with. It closes with defensive options for LFTs: adopt volume-time sampling, monitor toxicity, and avoid predictable execution footprints.

Used data and code: a conceptual/methodological article rather than a backtest; it draws on the authors' companion empirical work on VPIN and the E-mini S&P 500 futures for its trade-size and toxicity evidence. No code repository accompanies the paper, but the volume-clock and VPIN constructions are widely reimplemented (e.g. in open-source financial-ML libraries).

Key metrics: not a trading-performance paper, so there are no Sharpe/return figures — its contributions are the volume-clock paradigm itself, the statistical case for event-based sampling (seasonality removal, partial recovery of Normality/IID, better high-frequency correlation estimates), and the VPIN toxicity framework. JEL: D52, D53, G02.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2034858>`__

.. _order-flow-transaction-clock-normality:

Order Flow, Transaction Clock, and Normality of Asset Returns
------------------------------------------------------------

Thierry Ané and Hélyette Geman (Journal of Finance, 2000) provide the empirical and theoretical case for *why* sampling by trade count — the tick clock — produces better-behaved returns, which is the statistical justification underneath tick and information-driven bars. The goal is to recover normality of asset returns through a stochastic time change. Clark (1973) had addressed this by representing the price as a subordinated process with volume as a lognormal subordinator; Ané and Geman extend this in three ways: (i) general stochastic time changes are mathematically much less constraining than subordinators (they do not require independent, identically distributed increments, which is unrealistic when sampling at irregular dates); (ii) the **cumulative number of trades is a better stochastic clock than volume** for generating virtually perfect normality in returns; and (iii) the clock can be modelled nonparametrically, letting both the time-change and price processes take the form of jump diffusions to accommodate crashes and intense-activity periods.

Our summary: this is a foundational "business-time / transaction-clock" paper and pairs directly with :ref:`The Volume Clock <the-volume-clock>`, which cites it as part of the Mandelbrot-Taylor → Clark → Ané-Geman lineage behind event-based sampling. The mechanism is the one every information-driven-bar user relies on: calendar-time returns are leptokurtic and skewed (fat-tailed), but once you re-index the series by an activity clock that runs fast in busy periods and slow in quiet ones, the conditional return distribution collapses toward Gaussian. Building on Jones, Kaul and Lipson (1994) — who found that it is the *number* of trades, not their size, that generates volatility — and Easley-O'Hara's information-flow work, Ané and Geman argue the trade count is the economic proxy for the information clock. Any arbitrage-free return process can be written as a time-changed Brownian motion (via Monroe's theorem), so identifying the return process reduces to identifying the time change. The honest caveat, documented by a later comment (Murphy and Izzeldin, 2006), is that the procedure recovers the first two moments well but struggles with third and higher moments of the latent information flow, and that returns conditioned on the recentred trade count are not perfectly Gaussian — so treat "virtually perfect normality" as a strong first-order result rather than an exact one.

Used data and code: tick-by-tick transaction data (from Reuters) on two Nasdaq technology stocks, Cisco Systems and Intel; the method builds empirical distributions of trades and returns with classical kernel density estimators, identifies the distribution of the time change through its moments, and reconstructs the return density in transaction time. No public code accompanies this 2000 paper.

Key metrics: not a trading-strategy paper — the result is distributional. The headline is that returns re-indexed by the cumulative number of trades are "virtually normal," and that the trade-count clock outperforms the volume clock at recovering normality, establishing the number of trades as the economic time change linking order flow to price dynamics.

`Read the paper <https://onlinelibrary.wiley.com/doi/abs/10.1111/0022-1082.00286>`__

.. _clark-subordinated-stochastic-process:

A Subordinated Stochastic Process Model with Finite Variance for Speculative Prices
----------------------------------------------------------------------------------

Peter K. Clark (Econometrica, 1973) is the founding paper of the "business time" / volume-clock idea in finance — the theoretical root beneath tick, volume and dollar bars, cited by both :ref:`The Volume Clock <the-volume-clock>` and :ref:`Ané-Geman <order-flow-transaction-clock-normality>`. Clark takes S. Bochner's concept of a *subordinated* stochastic process and proposes it as a model for speculative prices. The empirical problem he addresses is that daily price changes are leptokurtic (fat-tailed): compared with a normal distribution of the same variance, they have too many small and too many large observations. Mandelbrot (1963) had explained this non-normality with the stable-Paretian family, which has *infinite* variance; Clark offers a competing explanation that preserves finite variance.

Our summary: the central and enduring idea is that calendar time is the wrong clock. In Clark's model the price process is Brownian motion (so price changes are normal) but it is evaluated not in clock time but in a random "operational" or "business" time — a directing process he links to trading volume, modelled as a lognormal subordinator. Because the amount of information/activity per calendar interval varies randomly, the observed unconditional distribution of price changes is a *mixture* of normals with different variances, which is exactly what produces fat tails while keeping variance finite. This is the same mechanism that later work formalises as the volume clock (Easley-López de Prado-O'Hara) and the transaction clock (Ané-Geman), and it is the reason activity-based bars produce better-behaved, more nearly-Gaussian returns than time bars. Read it as the origin of the whole event-based-sampling lineage; the modern refinements mostly argue about *which* activity measure (volume vs. number of trades) is the right subordinator.

Used data and code: Clark tests the lognormal-normal subordinated distribution against members of the stable family on cotton futures price data, using discrete Bayes' tests and Kolmogorov-Smirnov goodness-of-fit tests. A 1973 theoretical/econometric paper with no accompanying code.

Key metrics: not a trading-strategy paper — the result is distributional. The headline finding is that finite-variance distributions subordinate to the normal fit the cotton-futures price data better than the infinite-variance stable family, establishing subordination (a volume-directed time change) as a viable, finite-variance account of fat-tailed returns. Econometrica, Vol. 41, No. 1 (January 1973), pp. 135-155.

`Read the paper <https://www.jstor.org/stable/1913889>`__

.. _example-predictive-order-flow-imbalance-cross-asset-microstructure-a:

Predictive Order Flow Imbalance: Cross-Asset Microstructure Alpha
------------------------------------------------------------------

Kethan S E tests whether Order Flow Imbalance (OFI), constructed from Level-1 NBBO quote data, forecasts intraday returns across twelve U.S. equities, ETFs, and index futures. The study uses 6,991,908 ten-second bars from 249 trading days between 29 April 2024 and 25 April 2025, and evaluates Ridge-regression signals in 84 walk-forward test folds. A two-state Hidden Markov Model separates calm and stressed market regimes, while the research also tests a depth-aware OFI measure using a 40-day NVDA Nasdaq ITCH market-by-order sample.

Our summary: the paper makes the useful distinction between a statistically detectable microstructure effect and a tradeable one. OFI has small but positive forward predictive content, with the strongest cross-asset result at the ten-minute horizon, but the short-horizon edge is overwhelmed by realistic spread-crossing costs. The paper therefore frames longer holding periods, regime filtering, and passive execution as the levers that could turn research alpha into economic alpha, while treating the Level-2 comparison and HMM improvements as exploratory.

Used data and code: the Level-1 data come from Massive.com (Polygon.io) and the depth comparison uses Databento XNAS ITCH Market-By-Order data for NVDA. Neither the raw commercial datasets nor a public code repository accompanies the paper; reproducing the results requires licensed data and reimplementation of the documented feature, walk-forward validation, HMM, and transaction-cost pipelines.

Key metrics: pooled out-of-sample IC is +0.0044 (t = 3.26, p = 0.0016), while the final March--April 2025 holdout has IC +0.0022, gross Sharpe 2.491, and net Sharpe +0.246. The equal-weight cross-asset portfolio's gross Sharpe of +0.981 becomes -1.726 after costs; at ten-second execution, estimated costs are 819 bp per day, 164 times the roughly 5 bp gross edge. In the SPY $1m holding-period sweep, the net Sharpe is -45.5 at ten seconds but +0.114 at 30 minutes, the stated minimum viable holding period; NVDA is the sole instrument with positive mean net Sharpe across all folds (+0.140).

Kethan S shared this working paper in `this LinkedIn discussion <https://www.linkedin.com/posts/kethan-s-654751408_quantresearch-marketmicrostructure-algorithmictrading-share-7487719487975137281-fUpR/>`__.

By Kethan S E.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7053198>`__

HFT Arbitrage in Commodities
----------------------------

Brett Harrison's practitioner explainer on how high-frequency trading firms arbitrage commodity futures, split into two structurally different regimes. Intra-exchange arbitrage is fully hedged, enjoys favorable margin, and is won on sub-microsecond latency; inter-exchange arbitrage is relative-value rather than true arbitrage, latency-sensitive, capital-intensive, and held until the spread mean-reverts. The piece is a compact tour of why a single commodity is really a whole *complex* of instruments and how that structure creates the opportunity set.

For intra-exchange, a product spans outright futures across 20-plus expirations, micro contracts with smaller multipliers on the same underlying, calendar spreads between outrights, and related intercommodity spreads. The exchange matching engine lists order books for all of them while creating implied liquidity in both directions — implying spreads from outrights and outrights from spreads — so the permutations of contracts and spreads present many simultaneous arbitrage opportunities, with low margin thanks to the clearing house's netting of offsets. Competing here requires sub-microsecond tick-to-trade latency, FPGAs across the entire stack, logic that fires orders before all bytes of a tick are even processed, and predictive models of known microstructure idiosyncrasies. Inter-exchange is different in kind: a futures contract is specific to its exchange (DCM) and clearing house (DCO) and is not fungible across venues the way an equity is (equities all clear at NSCC and are held at DTC), so an oil contract on two exchanges carries incompatible clearing and delivery. The edge is statistical/relative-value, requires paying for the fastest data path between venues (microwave, millimeter-wave, or subsea fiber), and is less crowded because holding the spread to mean reversion ties up considerable capital. Harrison closes with the economic point: the HFT profit is compensation for keeping futures curves and related spreads internally consistent, which is what lets commercial hedgers forecast storage, financing, and convenience costs across expirations far into the future.

Posted by Brett Harrison (@BrettHarrison) in `this discussion <https://x.com/BrettHarrison/status/2081735840766595298>`__.

By Brett Harrison.

`Read the post <https://x.com/BrettHarrison/status/2081735840766595298>`__.

Per-Level Toxicity Avoidance Learned from a Market Maker's Public Hyperliquid Wallet
------------------------------------------------------------------------------------

Takopi (@OctopusTakopi) reports live-testing a new market-making model on the Binance SOL perpetual, attaching a five-minute screen recording of the run. Two claims make the post worth more than the usual "my bot is printing" genre. First, the author says they did not write a single line of the code — an AI coding agent produced all of it, primed with a large corpus of their own earlier market-making code. Second, and more substantively, the component the author singles out as working "insanely well" is *per-level toxicity avoidance*, and the model behind it was learned from the publicly visible Hyperliquid wallet of Wintermute, one of the largest professional crypto market makers.

**What toxic flow is.** A resting limit order is a free option written to the rest of the market: whoever crosses the spread chooses when to exercise it. Some of that flow is benign — liquidations, hedges, index rebalances, impatient retail — and paying it the spread is profitable because the mid does not systematically move after the fill. The rest is toxic: the taker knows something, or is simply faster, so the mid keeps travelling in the direction of their trade and the maker is marked to a loss within milliseconds. The standard measurement is the *markout*: value the fill against the mid some interval later (in time or in traded volume) and sign it by side. Positive markout means the fill was benign, negative means the maker was adversely selected. Aggregated versions of the same idea are the classical microstructure metrics — Glosten-Milgrom adverse-selection spread components, Kyle's lambda, PIN, and VPIN (see :doc:`Order Flow <./order-flow>` for the VPIN literature). The operationally important fact is that toxicity is not spread evenly across fills: a small minority of fills carries most of the loss, so the binding question for a market maker is not "what is fair value" but "conditional on this quote being hit right now, what is my expected markout" — with widening, skewing, thinning, or pulling as the available responses. The paper *The Market Maker's Dilemma* catalogued in this same file is the canonical demonstration: a naive always-at-the-touch quoter on Binance BTC perps lost nearly 60% in three days, and the repair was precisely a classifier for post-fill reversals.

**What "per-level" adds.** Quoting is not one decision but a decision per price level and per size, and each level has both a different fill probability and a different conditional markout. The touch fills most often and is the most toxic, because it is the first thing a sweep consumes and the only thing a latency-advantaged taker bothers with. Deeper levels fill only when someone is willing to walk the book, which is itself an informative event — sweeps cluster around news and forced flow — but they also come with more spread compensation, so their net markout can be better or worse than the touch depending on the state. The object to be learned is therefore a surface rather than a scalar: expected markout and fill probability as a joint function of distance from mid (in ticks or basis points), queue position, size, book imbalance, the recent signed-trade signature, funding, volatility regime, and cross-venue lead-lag. "Per-level toxicity avoidance" means the quoting policy declines to post at the specific levels whose expected markout is negative in the current state — pulling the touch while leaving depth, or making the ladder deliberately asymmetric — instead of applying one global spread multiplier to everything.

**Why a market maker's public account is the unlock.** Toxicity modelling is fundamentally a labelling problem, and toxicity labels are per-fill, which means they belong to accounts. On a centralised venue you get the anonymised public tape: price, size, timestamp, aggressor side. From that you can build a proxy by pretending you were the passive side of every public trade and computing markouts — this is what most outside-the-firm research does — but you cannot condition on any actual maker's decisions, cannot observe the resting orders that were *not* filled, cannot see inventory or hedges, and cannot distinguish a hypothetical maker from a professional one. Hyperliquid removes that wall because the order book lives on a public chain. Orders, cancels, fills, positions, margin state, and funding payments are all queryable per address through the info API (``l2Book`` snapshots, ``userFills`` / ``userFillsByTime``, ``clearinghouseState``, plus the archived node data), and the wallets of large participants are labelled by explorers such as HypurrScan and Arkham. A labelled market-maker wallet is thus a complete, timestamped, fill-level record of a professional's behaviour on a venue where the matching order book is available for the same interval.

That yields three distinct and complementary training signals. The first is **supervised labels**: for every one of the market maker's fills you know side, size, price, the distance from mid at the moment of execution, and — by joining to the book and trade history — the entire subsequent mid path, so you can construct a genuine (state, level, fill) → markout dataset from a counterparty who really was being adversely selected, rather than from an assumption about who was passive. The second is **revealed policy**: where a top-tier maker chooses to quote, at what depth and size, and above all when it pulls or skews, is the output of a toxicity model that firm has spent years and considerable money building. Fitting a policy to those observed actions is behavioural cloning — a distillation shortcut that lets you inherit the toxicity surface instead of rediscovering it — and unlike fills, quote placements and cancellations are observed continuously, which makes this by far the higher-frequency signal of the two. The third is **absence as a label**: the moments when the maker is missing from a level, or quoting only one side, are exactly the states its own model has flagged as dangerous. Anonymised CEX data contains no equivalent of that observation.

Hyperliquid's transparency also runs the other way, which the post does not mention but which is the natural extension. Because every aggressor is an address with a full history, taker flow can be scored directly: rank wallets by the markout they inflict on whoever was passive, then regress that identity-derived toxicity label onto flow-signature features — trade-size distribution, inter-arrival timing, order type, whether the taker consistently arrives within milliseconds of an oracle or CEX move. The identities themselves do not transfer to another venue, but the features do, which is how an address-labelled dataset becomes a toxicity classifier usable where you are blind.

**The transfer step, and its cracks.** The poster is running on Binance SOL perpetuals, not on Hyperliquid, so the architecture is: train where the labels exist, infer where they do not. That is a legitimate and clever pattern, but it only holds if the learned features are venue-agnostic (book shape, trade signature, cross-venue lead-lag, volatility and funding state) rather than address-based, and several failure modes deserve naming. A cloned policy is optimal for a different game: the maker's Hyperliquid behaviour is tuned to Hyperliquid's fee schedule, tick and lot structure, queue and cancel semantics, latency profile, and — most importantly — Hyperliquid's own flow composition, which is more leverage- and sniper-driven than Binance's. Worse, the visible leg is only one leg: a cross-venue market maker prices Hyperliquid quotes off a consolidated view and hedges elsewhere, so marking its on-chain fills to Hyperliquid's own mid can systematically mismeasure the economics, and imitating one leg of a multi-venue book as though it were a standalone strategy is the classic error in this style of analysis. Attribution is unverifiable too — nothing guarantees a labelled wallet runs a single strategy, and sub-accounts, delta hedges, inventory unwinds, and OTC-related flow all land in the same fill stream. Finally, toxicity is adversarial and non-stationary by construction, since the profitable side of it consists of traders actively hunting makers; a policy fit to last quarter's snipers decays, and because the underlying data is public, any edge extractable this way is being extracted by many people simultaneously.

Treat the evidence accordingly. A five-minute screen recording of a live run establishes that the system exists and was running, not that it is profitable: there are no markout distributions, no fill counts, no per-level realised adverse selection, no inventory or funding costs, and no cost-aware net Sharpe over a sample long enough to contain a regime change. The genuinely transferable idea in the post is not the "agi is here" framing but the data-engineering insight — that an on-chain order book turns a professional market maker's adverse-selection experience into a labelled training set, and that the hard parts of exploiting it are joining fills to book snapshots, aligning clocks across venues, and designing the markout horizon, all of which are exactly the parts an existing personal codebase would already encode when handed to a coding agent.

Posted by Takopi (@OctopusTakopi) in `this discussion <https://x.com/OctopusTakopi/status/2087212750334459907>`__, where the author says the AI-written model's per-level toxicity avoidance — learned from Wintermute's Hyperliquid wallet — "works insanely well".

By Takopi (@OctopusTakopi).

`Read the post <https://x.com/OctopusTakopi/status/2087212750334459907>`__.

Models for the Impact of All Order Book Events
----------------------------------------------

Zoltán Eisler, Jean-Philippe Bouchaud, and Julien Kockelkoren (Capital Fund Management) propose a general framework to describe the impact of different events in the order book, generalising previous work that focused on the impact of market orders alone. Two different modelling routes can be considered, which are equivalent when only market orders are taken into account. One model posits that each event type has a temporary impact (TIM). The "history dependent impact" model (HDIM), on the other hand, assumes that only price-changing events have a direct impact, itself modulated by the past history of all events through an "influence matrix" that measures how much, on average, an event of a given type affects the immediate impact of a price-changing event of the same sign in the future. The authors find in particular that aggressive market orders tend to reduce the impact of further aggressive market orders of the same sign, and increase the impact of aggressive market orders of the opposite sign. They discuss the relative merits of TIM and HDIM, in particular concerning their ability to reproduce the price diffusion pattern, and find that in spite of theoretical inconsistencies TIM appears to fare better than HDIM against empirical data — a paradox ascribed to an uncontrolled approximation used to calibrate HDIMs.

The starting point is the classical propagator model of market-order impact, in which the mid-price is a linear superposition of the decaying impact :math:`G(\ell)` of all past signed trades. Because trade signs are long-range autocorrelated, :math:`G` must decay as a power law for prices to remain diffusive; this decay is really an effective description of the "liquidity refill" by limit orders that trades trigger. The paper shows that a non-fluctuating :math:`G(\ell)` calibrated on the response function accounts for only about two thirds of the long-term price variance on small-tick stocks, so limit orders, cancellations and impact fluctuations must be modelled explicitly. Six event types are defined at the best quotes — market orders, limit orders and cancellations, each subdivided into price-changing (primed) and non-price-changing (zero) variants — and every event is given a sign according to its expected long-term effect on the price. The TIM assigns a bare propagator :math:`G_\pi(\ell)` to each type and is calibrated by inverting the 6 response functions and 36 signed event-event correlation functions. The HDIM instead writes the return at a price-changing event as the sign times a "gap" (half the distance to the second-best quote), and models that gap as a constant plus a linear regression on the past signed order flow via a lag-dependent :math:`6 \times 3` influence matrix :math:`\kappa_{\pi,\pi'}`. The two models coincide only under a restrictive structure of :math:`\kappa`, and the TIM is strictly inconsistent because it assigns non-zero immediate impact to non-price-changing events; the HDIM is the better-founded description, viewing price dynamics as three intertwined processes — instantaneous jumps from events, events inducing further events, and events exerting pressure on the gaps behind the best quotes. The empirical influence matrix reveals that all price-changing events "harden" the book (subsequent same-side gaps shrink) while small non-aggressive market orders surprisingly "soften" it, and this history-dependent asymmetric liquidity is identified as the dominant mechanism that prevents the persistent trends that long-range sign correlations would otherwise produce.

The data set consists of 14 randomly selected liquid NASDAQ stocks over 53 trading days from 3 March to 19 May 2008, with the first 30 and last 40 minutes of each session excluded; the authors note the results were also verified on CME futures, US Treasury bonds and London Stock Exchange stocks. Stocks are split into large-tick names (spread almost always one tick; price-changing events only about 3% of all events) and small-tick names (spreads of several ticks; up to 40% of events change the price). No code is provided and the underlying order book data is proprietary, but the calibration equations are given explicitly, along with the closed-form expressions for the lag-dependent diffusion :math:`D(\ell)` under both models in an appendix, so the method is reproducible on any full-depth order book feed.

This is a theoretical and empirical microstructure paper, not a trading strategy, so there are no return, Sharpe or drawdown figures. The key quantitative results concern how well each model reproduces the observed price diffusion curve :math:`D(\ell)/\ell` on small-tick stocks. The TIM, when calibrated on returns rather than on response functions directly, matches the empirical diffusion surprisingly well at long lags while underestimating it at short lags where high-frequency noise dominates; the constant-gap approximation (no gap dynamics) overestimates volatility, showing that gap adaptation to order flow reduces price volatility. The naively calibrated HDIM overestimates :math:`D(\ell)` by roughly 15% at large lags; multiplying all calibrated :math:`\kappa` kernels by a factor of three greatly improves the fit to both the response functions and the diffusion curve, and a constant high-frequency contribution of about 0.04 ticks squared is needed at small lags. On large-tick stocks the gap fluctuation terms are around two orders of magnitude smaller, so the constant-gap HDIM alone reproduces both the response functions and the diffusion with very good agreement, while the TIM is numerically unstable there because small errors in :math:`G_\pi` are amplified in the variance.

`Read the paper <https://arxiv.org/abs/1107.3364>`__

Intraday Market Making on Cointegrated Equity Pairs with Avellaneda-Stoikov and Kalman Filter
---------------------------------------------------------------------------------------------

A hands-on walkthrough of building an intraday market-making system that applies the Avellaneda-Stoikov optimal quoting framework to cointegrated equity pairs (WFC/AXP), with dynamic hedge ratio estimation via Kalman Filter on 619K minute bars. The pipeline covers pair selection via cointegration testing across S&P 100 constituents, Kalman Filter with EM calibration for hedge ratios, Avellaneda-Stoikov optimal quoting with fee floors, and out-of-sample validation with phantom fill prevention.

The author emphasises the gap between mathematical elegance and market reality — the first version produced a Sharpe of -11 before six structural bugs were identified and fixed. Out-of-sample results (2024–2026, net of costs) show a Sharpe Ratio of 1.21, net PnL of +$4,870 on $100K notional (peak capital deployed ~$36K, yielding 13.56% over 27 months or ~5.9% annualised), and a maximum drawdown of -2.49% with the model active on 100% of bars. Full source code is available on GitHub.

By `Duarte Abraços <https://www.linkedin.com/in/duarte-abracos>`__.

`Read the post <https://www.linkedin.com/posts/duarte-abracos_quantitativefinance-algorithmictrading-marketmaking-share-7443324306358505472-vSu1>`__

Fat Tails in Crypto Markets and Implications for Market Making
--------------------------------------------------------------

A concise analysis of why standard Gaussian assumptions fail in crypto market microstructure and what this means for market making strategies. Standard financial literature models order arrivals as Poisson, uses Geometric Brownian motion for optimal control, and assumes normally distributed returns — but crypto markets, especially at high frequency, exhibit kurtosis an order of magnitude above Gaussian assumptions.

The post explains how fat-tailed distributions interact with crypto-specific dynamics: in markets with points or liquidity incentives where daily volume runs 10–20x open interest, prices behave like an Ornstein–Uhlenbeck process, which is part of why medium-frequency mean reversion works in perpetual futures. For market makers, fill sizes are extremely fat-tailed with larger fills carrying negative 5-second markouts, meaning naive linear-cost models produce equity curves that only go down. The practical takeaway: market making requires a convex payoff structure with respect to risk — a super-linear premium for taking it on and a sub-linear cost for exiting — along with contrarian treatment of signals like order imbalance by estimating reversal probabilities.

By `Alcibiades <https://x.com/0xAlcibiades>`__.

`Read the post <https://x.com/0xAlcibiades/status/2039679350572728376>`__

Attack of the MM (1): Market Maker Inventory-Based Quoting Systems
------------------------------------------------------------------

A crypto market microstructure explainer on why prices often move against retail traders immediately after they buy or sell illiquid altcoins. The core argument is that this behavior is usually not "whale manipulation" but a natural consequence of inventory-based quoting: when aggressive retail flow pushes a market maker off balance, the maker adjusts quotes to reduce inventory risk and adverse selection exposure.

The post walks through the main mechanics using the Avellaneda-Stoikov framework: quote skewing to attract offsetting flow, spread widening when inventory imbalance worsens, and reservation-price shifts as inventory changes. It also emphasizes why retail traders are especially vulnerable in small-cap markets, where thin liquidity and concentrated market orders make them the dominant source of toxic flow. A practical takeaway is to split entries into smaller increments so you work with the market maker's quoting adjustments instead of paying the full adverse-move cost in one trade.

By `Dave.0xU <https://x.com/bc1qDave>`__.

`Read the post <https://x.com/bc1qDave/status/2004000120132850068>`__

Time to talk about pricing in HFT
---------------------------------

A practitioner note on estimating fair value for high-frequency trading rather than taking mid-price or micro-price at face value. Matthias warns that these prices can be noisy or manipulated, particularly on weekends and in illiquid markets. He recommends waiting for confirmation before reacting to price moves, anchoring estimates to the deeper side of the order book, and keeping estimates closer to the mid when spreads are tight. These are qualitative heuristics, not a specified filter or an empirically validated trading strategy.

The post discusses Kalman filtering for combining a fast but noisy price source with a slower, more reliable one, while warning against using it for lead-lag arbitrage or tight quoting. It points readers to *Algorithmic Trading: Winning Strategies and Their Rationale* and stresses aligning observations by their origin timestamps, with a rewind-correct-replay approach to updating past estimates. It also highlights futures-contract rolls and market-specific oracle rules as places to investigate pricing discrepancies.

Mentioned by matthias (@0xevolve) in `this discussion <https://x.com/0xevolve/status/2110043518697623972>`__, which cites `Ari's commodity-perpetual discussion <https://x.com/AriPingle/status/2042229041923572106>`__ as a historical futures-roll pricing example rather than a claim of a currently available edge.

By `matthias (@0xevolve) <https://x.com/0xevolve>`__.

`Read the post <https://x.com/0xevolve/status/2110043518697623972>`__.

Calibration of Passive Market Impact with a Queue-Sensitive Propagator Model
----------------------------------------------------------------------------

The paper calibrates passive market impact, the price response to liquidity-providing limit orders, in a model combining Hawkes market-order flow with queue-reactive limit orders and cancellations. The price splits into a universal propagator term and a correction for how price sensitivity depends on volume at the best quotes, giving a regression on two observable signals. On E-mini S&P 500 futures the queue term adds explanatory power beyond the propagator, and thicker queues attenuate trade impact.

Passive orders have no signed price term here: they change the queue that later market orders meet. The headline regressions use an unrestricted two-factor dictionary (decay rates 0.003 and 0.1 per second) in place of the fitted Hawkes kernel, so the coefficients are projection coefficients.

The main proxy is the weighted mid-price, (A qb + B qa) / (qa + qb), where A and B are the best ask and bid and qa and qb the best queues, and the queue signal uses the same best-queue state. Section 4.1 concedes that part of the estimated state dependence is "necessarily mechanical": even with fixed quotes, a buy moves the proxy further when the ask is thinner. On the plain mid-price kappa1 keeps its sign and magnitude (*t* from -5.9 to -11.4 for 30 to 300 s). Section 4.1 promises this proxy equal prominence in Section 4.4, yet no R-squared on it appears there, and a decomposition subtracting the mechanical increment is "not reported". Our inference: the weighted mid stays between the quotes, so its mechanical offset from the mid is capped at half the spread and should matter less at horizons of minutes.

The regressors are increments over the same interval as the price change, so they include trades occurring during it. "Out-of-sample" means coefficients fitted on the previous 16 days and applied to the next day's realized flow (our reading of equations 15 and 18). The R-squared thus describes how much of a move is explained once that flow is known. The paper runs no trading rule and reports no costs.

Passive impact is simulated, with no fill model and no feedback from posted liquidity to market-order arrivals. The authors call the queue mean-reversion rate the dominant uncertainty.

**Data and code.** CME order-book messages for E-mini S&P 500 futures in 2025 plus the first days of January 2026: 263 regular trading days, 193 used for testing, front-month contract, 10:00 to 16:00. Comparisons cover NQ, RTY and YM over 2023-2025, ES in 2023 and 2024, and four Treasury futures in 2025. The paper links no code repository or dataset, so results cannot be reproduced from it alone, and its "pair" specification is undefined in the text.

**Key metrics.** The paper reports regression coefficients, mean daily R-squared and simulated impact. It reports no annualized return, Sharpe ratio, drawdown or win rate.

- Queue slope kappa1: -8.1 x 10^-6 index points per AES volume unit per AES queue unit (s.e. 1.7 x 10^-6), ES 2025, weighted mid, 212 s. Section 4.1 and Figure 4 give 116 s for ES 2025 instead.
- Propagator only: in-sample R-squared 0.482, out-of-sample 0.422. Affine model: in-sample 0.500, out-of-sample 0.437 (Table 1, 193 test days).
- Affine out-of-sample gain over the propagator by horizon: +0.021 at 30 s, +0.018 at 60 s, +0.015 at 212 s, +0.012 at 300 s (Table 6).
- With 3 sigma forecast truncation, out-of-sample R-squared on ES 2025: propagator 0.458, affine 0.469, log 0.473, 105-parameter full-dictionary ridge 0.603 (0.597 without truncation).
- Full-dictionary out-of-sample lift over the propagator: 0.06 to 0.19 across twelve equity-index cells over 2023-2025 (Newey West *t* 7 to 13, gains on 85 to 95% of test days), and 0.06 to 0.09 in four 2025 Treasury futures (*t* 7 to 12).
- Control for the anticipation term: kappa1 unchanged at -8.1 x 10^-6, out-of-sample R-squared 0.437 to 0.438.
- Slope stability: negative in every twenty-session rolling window. First-half mean -1.8 x 10^-5 (*t* = -5.8), second-half mean -9.5 x 10^-6 (*t* = -7.1), difference significant (*t* = -2.6).
- Simulated peak for 100 AES posted over 50 s: 1.5 x 10^-2 index points, about 6 percent of a tick. It falls to 1.0 x 10^-2 with a mean-reversion rate of 1.6 per second and 3.0 x 10^-4 with 77 per second.
- Peak impact scales with posted volume: log-log slope 0.98 for V of 10 AES or more (s.e. 0.004). Aggressive execution is 22 times larger at V = 50 AES over 50 s (Figure 8).

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2116455549332042118>`__, who says the main price proxy depends on the explanatory variables and that a high R-squared is different from a tradeable signal; the authors concede the first point in Section 4.1 and report no trading results.

By Yadh Hafsi, Fabrizio Lillo and Grégoire Szymanski.

`Read the paper <https://arxiv.org/abs/2610.38442>`__

Understanding the Inner Workings of a State-Space Foundation Model for Limit Order Books
----------------------------------------------------------------------------------------

This paper, accepted at ICAIF '26, asks what autoregressive foundation models of the limit order book learn about market microstructure. The authors train an 8.2M-parameter Mamba-3 state-space model on the tokenised message stream of eight large-cap US equities, never showing it the book, then probe and steer its internal state. The recurrent state holds a representation of the market: order-flow imbalance (OFI) decodes at R-squared of about 0.59, the representation extends to unseen stocks, and pushing the state shifts next-message beliefs monotonically in dose, which they call consistent with the emergence of a world model.

The 0.59 decodes realised OFI over the 500 messages the model has just read, so it tracks current flow; forecasting is tested separately. Because the Mamba-3 recurrence has an exact attention form, the state can be attributed message by message: across all layers the newest message accounts for 58% of write magnitude, yet it supplies 7% of the decoded OFI signal, half of which takes the last 56 messages. At layer 3, four of eight heads have half-lives of 28-66 messages, and the random-weights twin has none above 10.

The forward tests are weak: a readout of the frozen state is level with the L10 book snapshot on the mid-price move, adds a small signal on future OFI, and shows no signal beyond about 100 messages. The high-frequency trading use in the conclusion is stated as potential and is not tested.

A probe shows only that a quantity is in the state; steering tests whether the model uses it. Replayed through the matching engine, steered beliefs only partly materialise: the volume push carries through, the flow push shifts order flow on the sell side only while the mid stays within the null band, and the volatility push does not carry through. Our reading is that "causally steerable" describes the model's own beliefs, and the paper makes no claim of causal accuracy about real markets.

**Data and code.** Training uses LOBSTER-format message streams, with the book removed, for GOOG, AAPL, NVDA, AMZN, META, TSLA, MSFT and AMD over 2022-01 to 2025-12, in 500-message windows. Probing tests GOOG over January 2026, held out during training, with N = 2,014 windows spanning 20 trading days; generalisation tests add the other seven tickers plus JPM and ORCL, never seen in training. The paper links no code repository, so results cannot be reproduced from its published materials.

**Key metrics.** The paper reports decoding R-squared, attribution shares, belief shifts and directional accuracy, with no annualised return, Sharpe ratio, drawdown, win rate or trading simulation. R-squared values are held-out on January 2026 under day-grouped cross-validation unless marked forward-chaining; horizon H is in messages.

- OFI level 1, window of 500 messages (layer 3, GOOG): R-squared 0.59, forward-chaining 0.53, random-weights twin 0.01, boundary book snapshot 0.12.
- Traded volume: 0.50 (forward-chaining 0.44, twin 0.03, book 0.11). Realised volatility: 0.51 (forward-chaining 0.50, twin 0.15, book 0.23). OFI, volume and volatility all decode at 0.06 or less from the residual stream.
- Touch: 0.83 in the state against 0.26 in the residual stream and 0.43 for the twin. Log L10 depth: 0.38 against 0.64 for the stale window-start snapshot.
- Forward regression: 4% of next-25-message mid-move variance against book R-squared of 0.036 at H=25; at most 5% of future top-5 OFI against book R-squared of 0.013 or less; twin at or below zero at every horizon.
- Binary up-versus-down accuracy on windows where the mid moved: 61.2% at H=25 and 60.0% at H=50, against 61.8% and 60.9% for the book readout, 50.5% for the majority baseline and 50-51% for the twin. It fades to 57.8% at H=100 and 53.0% at H=200, and reaches chance by H=500.
- Three-class macro-F1 at H=10, 25 and 50: 0.33, 0.36 and 0.42 for the state, 0.28, 0.27 and 0.38 for the book, 0.28, 0.23 and 0.37 for the twin. From H=200 the book matches or exceeds the state.
- Steering across the seen dose range: next-message buy probability 0.42 to 0.61; execution probability 0.002 to 0.090, about 1.4 times per unit dose; a turbulence push widens the next-price forecast nine-fold.
- Engine replay over 50 generated messages: median executed volume is 25 shares at dose 0, 187 at +2.4 and 1 at -2.1.
- Cross-stock raw OFI level 1: 0.26 to 0.60 on all stocks but META and MSFT, near zero on those two, which the paper links to extreme bursts the linear readout misses, against book at or below 0.14 and twin at or below 0.04. Winsorised or rank R-squared reaches at least 0.4 for level 1 and 0.5 for top-5 on in-training stocks and on JPM and ORCL.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2114266397031416139>`__, who says that learning a representation of market microstructure is not equivalent to learning a predictive, economically useful or causally accurate model of financial markets; the paper's results fit that caution, since it finds little forward information beyond the visible book and runs no economic test.

By Valentin Mohl, Alexandre Bismuth, Aramis Marti-Shahandeh, George Nigmatulin, Kang Li, Stefan Zohren, Jakob Foerster, Mihai Cucuringu and Anisoara Calinescu.

`Read the paper <https://arxiv.org/abs/2610.28753>`__

Adversarial Attacks on Machine Learning Systems for High-Frequency Trading
--------------------------------------------------------------------------

A 2021 talk by Micah Goldblum and Avi Schwarzschild (University of Maryland) on a paper with Ankit Patel and Tom Goldstein. It asks whether an attacker can fool a machine-learning price predictor by placing orders that change the order book it reads, and what that implies for the definition of spoofing.

Exchanges publish a constant stream of orders, and traders use that stream to inform their own decisions. High-frequency systems act on timescales humans cannot check, and the talk questions whether spoofing, which is prohibited by the Dodd-Frank Act, can be defined by intent when most agents are automated. The valuation model takes a sequence of limit order book snapshots, ten price levels each side so that a snapshot has 40 entries, and predicts the future price movement. The attacker's perturbations are orders. It solves a maximisation of the model's loss over the orders it places, which needs a differentiable trading simulation that propagates the added orders through the book. The authors compare this to the panda-to-gibbon image attack and note domain constraints such as integer-valued orders. Optimised attacks are smaller, cheaper and harder to detect than hand-crafted spoofs.

The first demonstration uses knowledge of the future and of the victim model's parameters, and the model is fooled into predicting an upward move. The transfer attack asks what an attacker can do without the future or the model, and uses universal adversarial perturbations, which can be applied at any time during trading and are not propagated through the book.

**Data and code.** The slides do not name the order book dataset and no code is linked. The related paper is cited on the second slide.

**Key metrics.** None. The slides show perturbed order book heatmaps, not success rates or trading losses.

By Micah Goldblum, Avi Schwarzschild, Ankit Patel, Tom Goldstein.

`Watch the presentation <https://slideslive.com/38960186/adversarial-attacks-on-machine-learning-systems-for-highfrequency-trading>`__.

How Robust are Limit Order Book Representations under Data Perturbation?
------------------------------------------------------------------------

A talk at the ICML 2021 Workshop on Representation Learning for Finance and e-Commerce Applications from J.P. Morgan AI Research. It argues that the representations commonly used for limit order book (LOB) data make deep price-forecasting models fragile.

A standard LOB input keeps ten price levels on each side. The authors perturb it by inserting small orders, with a volume of one each, that push existing levels out of the visible window, so the ten-level view shows a much narrower slice of the market. Ten such orders of volume one move the representation by a Euclidean distance of 344.623. The effect is measured on the FI-2010 benchmark with a history of 10 snapshots as input, for a price-movement task with three classes (up, stationary, down). Four models are compared: logistic regression, a multilayer perceptron, an LSTM and DeepLOB, which combines convolutional layers with an LSTM. They are trained on the same data and tested with and without perturbation on the ask side, the bid side or both.

More complex models perform better in normal conditions but lose more under perturbation, so performance and fragility rise together. The authors conclude that current deep models for LOB tasks are not reliable because the data representation is not robust, and set out four desiderata for representations: smoothness, efficiency, stochasticity and validity.

**Data and code.** FI-2010, the public limit order book benchmark. No code is linked.

**Key metrics.** F-score without perturbation against both-sides perturbation, in percent: MLP 55.6 to 39.3 (a fall of 16.3 points), LSTM 68.2 to 54.8 (13.4) and DeepLOB 75.1 to 22.2 (52.9). Accuracy for DeepLOB falls from 77.2 to 47.5. The logistic regression is much less affected. No trading returns are reported.

By Yufei Wu, Mahmoud Mahfouz, Daniele Magazzeni, Manuela Veloso.

`Watch the presentation <https://slideslive.com/38960190/how-robust-are-limit-order-book-representations-under-data-perturbation>`__.

A Parametric Contextual Online Learning Theory of Brokerage
-----------------------------------------------------------

An ICML 2025 talk by François Bachoc, Tom Cesari and Roberto Colomboni on a theoretical problem in market microstructure. A broker sits between two traders who each hold a secret valuation of an asset they want to trade. At every step the broker sees contextual data about the asset and market conditions and proposes a price. The traders then reveal only whether they accept it. A trade happens when the price falls between the two valuations, and the broker's reward is the gain from trade, the difference between the buyer's and the seller's valuation, if the trade happens and zero otherwise. The broker's goal is to learn from this feedback and to keep regret low against the best price it could have chosen.

The slides walk through the setup with a two-character example, a seller valuing at $0.2 and a buyer at $0.7, whose deal at $0.6 shows the gain split. The results table gives regret rates by feedback type. With two-bit feedback (only the acceptance of each trader) under a bounded-density assumption the regret scales as the square root of L d T, where T is the horizon and L and d are the problem's parameters. With full feedback (valuations revealed) the rate falls to L d log T. In the general case, without the bounded-density assumption, the table gives T for both feedback types, that is, linear regret.

This is a theory result in a stylised model with no market data, backtest or code. It matters for trading mainly as a bound on how fast a market maker or broker can learn good prices from accept-or-reject feedback.

**Key metrics.** Regret bounds only: the square root of L d T for two-bit feedback and L d log T for full feedback under bounded density, and linear in T in the general case.

By François Bachoc, Tom Cesari, Roberto Colomboni.

`Watch the presentation <https://slideslive.com/39040359/a-parametric-contextual-online-learning-theory-of-brokerage>`__.

LOB-Bench: Benchmarking Generative AI for Finance - an Application to Limit Order Book Data
-------------------------------------------------------------------------------------------

An ICML 2025 talk on LOB-Bench, a benchmark for generative models of limit order book (LOB) data, by authors from the University of Oxford and J.P. Morgan AI Research. LOB data is high-dimensional, has causal structure and long-range dependencies, so generated message streams need their own evaluation paradigm.

The contributions are a distributional evaluation of generative LOB models using interpretable scoring functions, a model-agnostic framework, a quantification of error divergence during sampling and a framework that transfers to other data with similar characteristics (financial transactions, payment data, forex offers, crypto). Each scoring function projects the data to one dimension, such as spread, ask volume, order imbalance, inter-arrival time or cancellation levels, and the benchmark compares the distribution of real data against generated data with L1 and Wasserstein distances. It evaluates unconditional distributions, conditional distributions (for example ask volume given the spread), and how the divergence grows with the prediction horizon over generated messages. It also compares impact response functions, the price impact of market orders, limit orders and cancellations over event lags, against the real data.

The talk benchmarks autoregressive token-based models (LOB S5, RWKV4, RWKV6), a conditional GAN from Coletta et al. and a parametric statistical baseline, on GOOG and INTC. LOB S5 dominates on all aggregate metrics for both stocks. The conclusion quotes Goodhart's law as a warning that a measure that becomes a target stops being a good one, and says LLM-style autoregressive models appear promising for LOB data while long sequence generation and error accumulation remain open.

**Data and code.** Real LOB data for the tickers GOOG and INTC, with the source not named on the slides. No code link is shown.

**Key metrics.** The talk reports distribution-distance scores (L1 and Wasserstein) and impact response curves in figures rather than trading metrics, so there are no returns or Sharpe ratios.

By Peer Nagy, Sascha Frey, Kang Li, Bidipta Sarkar, Svitlana Vyetrenko, Stefan Zohren, Anisoara Calinescu, Jakob Foerster.

`Watch the presentation <https://slideslive.com/39041706/lobbench-benchmarking-generative-ai-for-finance-an-application-to-limit-order-book-data>`__.

Funding Rate Effectiveness and Price Discovery in Binance Gold Perpetuals (XAU and PAXG)
----------------------------------------------------------------------------------------

A Simplified Chinese working paper by 0xJude (@Jude_Ma_rs), shared as five page screenshots on X and translated here. The pages carry no title, so the one used here is descriptive. Perpetual futures have no expiry or delivery, and in theory rely on periodic funding payments to keep the contract converging to spot. The paper tests that claim with one-minute data for the first three quarters of 2026 on Binance's two gold perpetuals: the XAU perpetual, which tracks traditional FX spot gold (XAU/USD) that closes daily and over weekends, and the PAXG perpetual, which tracks the Paxos gold token trading 24/7. Its four headline findings are that funding has a dead band, basis convergence is linear mean reversion with a 2.6–3.0 hour half-life, spot rather than the perpetual does most of the adjusting, and the funding mechanism fails in three identifiable situations, while the perpetual keeps discovering prices when the spot market is closed.

Our summary: the author first rebuilds Binance's funding formula, F = (P̄ + clamp(I − P̄, −0.05%, +0.05%)) / (8/N), where P̄ is the time-weighted premium index and I the interest term. When the premium is within ±0.05% (10 bp) of I, the clamp cancels P̄ and funding is a fixed interest payment that does not respond to the premium at all. By inferring the exchange's unannounced parameter changes (the XAU interest term cut from 1 bp to 0 on 2026-01-23, a temporary switch to an 8-hour period and tighter caps on 2026-01-30) the author reproduces all 1,636 funding settlements. The paper also spends a lot of effort on data hygiene: HistData's XAU/USD timestamps turn out to follow the European daylight-saving switch (UTC−5 until 2026-03-29, then UTC−4), and treating them as fixed EST would inflate the XAU basis standard deviation from 6.4 bp to 25.0 bp. Six further anomalies, such as a frozen reference index and a missing funding record, are documented and cleaned. The basis is split into a premium (perpetual vs. exchange reference index) and an index basis (reference index vs. external spot), and only the premium is under funding control. A Ridge model with seven feature groups (deviation from the 24-hour mean, noise, premium and index basis, funding, momentum, volatility and liquidity, and the market-closure calendar) forecasts the 4-hour basis change. It modestly beats a mean-reversion baseline, and gradient-boosted trees and an MLP do not improve on it. Decomposing the correction with a third-asset neutralisation (hedging XAU against PAXG and vice versa) shows that, after a 1 bp positive XAU basis deviation, the XAU perpetual moves only −0.092 bp (insignificant) over 4 hours while FX spot moves +0.496 bp. The perpetual takes 16% of the adjustment overall (11% before and 34% after a 2026-05-08 rule change), and the PAXG perpetual takes 40%. Reversion is not significantly faster outside the dead band than inside it, so funding acts mainly as a settlement-time event: when F > I, holders cut the premium by about 2.28 bp in the hour before settlement, and it rebounds 1.83 bp within five minutes afterwards (1.42 bp in the first minute). Funding fails in three cases. In the first, dead-band capture, the PAXG median premium of −4.37 bp sits just inside the −5 bp edge, so annualised funding is only 4.6% and exerts no corrective pull. In the second, spot closure, the reference index used a stale closing price before 2026-05-08 and has been computed from the perpetual's own order book since then, so funding stays at zero. In the third, an index FX mismatch, a USDT/USD conversion added to the index on 2026-07-16 widened the index-basis mean from 0.81 bp to 6.95 bp, beyond funding's reach. During weekends the XAU perpetual becomes the price-discovery venue: its cumulative weekend move predicts the Monday FX opening gap.

Data and code: HistData one-minute XAU/USD FX quotes, and Binance PAXGUSDT spot plus XAUUSDT and PAXGUSDT perpetual one-minute klines, reference index, premium index and funding history, from 2026-01-01 to 2026-10-01. Models are trained on 2026-01-01 to 2026-06-30 and tested out of sample on 2026-07-01 to 2026-09-30 (1,395 XAU and 2,205 PAXG test samples). All data comes from public sources, but no code or dataset is published, and the work is described as ongoing research.

Key metrics: these are forecasting and econometric statistics, not trading returns, as the paper runs no strategy backtest. Funding replication is within 0.1 bp for all PAXG settlements (max error 0.081 bp, RMSE 0.016 bp) and for all but four XAU settlements (max 0.749 bp, RMSE 0.022 bp). Applying end-of-sample parameters to the whole year would produce 89 XAU errors of up to 4.92 bp. Mean-reversion slopes are β = −0.598 (XAU) and −0.659 (PAXG), giving half-lives of 3.0 and 2.6 hours, or 4.0 and 4.8 hours with a 15-minute-lagged instrumental variable. 73% of new deviations close within 4 hours, while deviations older than 4 hours have a 9.4-hour half-life. Out-of-sample 4-hour basis RMSE for XAU is 2.538 bp (zero forecast), 2.275 bp (baseline) and 2.166 bp (Ridge, −4.8%). For PAXG it is 1.530, 1.226 and 1.197 bp (−2.4%). Diebold–Mariano statistics are 3.37 (p = 0.0007) for XAU and 2.17 (p = 0.0301) for PAXG, Clark–West statistics are 5.47 and 6.63, and block-bootstrap 95% confidence intervals for the improvement are [0.054, 0.167] and [0.001, 0.054] bp. The reported XAU gradient-boosting RMSE of 2.128 bp appears lower than the Ridge's 2.166 bp, which conflicts with the claim that it did not beat the linear model. Over 21 weekends after 2026-05-08, the Monday FX gap = −3.2 + 0.91 × the perpetual's weekend move, with R² = 0.72, a slope 95% confidence interval of [0.73, 1.51], an 81% directional hit rate and a residual standard deviation cut from 48.0 bp to 25.4 bp (72% lower variance).

Mentioned by `0xJude <https://x.com/Jude_Ma_rs>`__ in `this discussion <https://x.com/Jude_Ma_rs/status/2122682039929536877>`__, who summarises it as: "perpetual futures are the true price anchor. Everyone thinks perpetuals are pulled toward spot through funding rates, but the research shows spot is pulled toward the perpetual, not the other way round, and the role of funding is negligible." The paper's own numbers are more nuanced: funding still matters around settlement, the perpetual's share of the correction is 16% for XAU but 40% for PAXG, and the strongest perpetual-leads-spot evidence comes from weekends when FX spot is closed.

By 0xJude.

`Read the paper <https://x.com/Jude_Ma_rs/status/2122682039929536877>`__

Fine-Tuning an Order-Flow Foundation Model for Sub-Second Forecasting
---------------------------------------------------------------------

Fedor Shabashev pretrains a 300M-parameter autoregressive generative model on Level-3 order-flow data from two crypto exchanges, Bitstamp and Bitfinex. He then fine-tunes it to predict the microprice return and its realised volatility. The fine-tuned model beats classical baselines, including gradient boosting on handcrafted features, at predicting microprice returns over sub-second horizons. Its predictive ability also transfers zero-shot to assets it was never fine-tuned on. The predicted moves are smaller than the bid-ask spread plus fees, so the author sees the natural applications in execution and market making. Recent generative models such as TradeFM have been pretrained on order flow, but the author says none had yet been fine-tuned for a downstream forecasting task.

Our summary: the backbone is a stock Llama decoder (hidden size 1152, 18 layers, 1024-token context) trained for 4 epochs on 2.76B tokens. The tokens follow the TradeFM recipe: each add or cancel is one token over action, side, price offset from mid, log size and inter-arrival time, a 16,384-token vocabulary. The crypto-specific changes are a reserved bin for zero inter-arrival time (32% of consecutive events share a millisecond timestamp), splitting reprices into cancel plus add, and bin edges frozen across venues. The data is about two weeks of Level-3 events across 73 asset streams. As a generator, the model reproduces book factors (spread, imbalance, resting-order count) and return stylized facts far better than a zero-intelligence stream. However, rare rollouts sweep about 4× deeper into the book than real flow, inflating pooled volatility up to about 15×, and this does not improve with lower next-token loss. So the author reads forecasts off the hidden state rather than simulating rollouts. A small head with a decoupled Huber loss and rank-16 LoRA adapters (0.7% of weights) predicts the BTC/USD microprice return and realised volatility at 200 ms to 30 s. The forecast edge is short-lived: it decays 60–80% within one horizon of lead and is gone by about two horizons. Pretraining does the work. A 17M transformer trained from scratch on the same tokens and labels gets only about half the directional correlation and never beats order-book imbalance, and a 300M model trained from scratch collapses to chance. Beyond a few seconds, the advantage disappears: GARCH wins on volatility from 2 s on, and the LoRA head's direction falls behind order-book imbalance at 10–30 s. The paper is careful about leakage. Targets use true exchange timestamps, because a cumulative-sum clock drifted about 2.25 s and would have leaked future data into the targets. The pretraining corpus ends before the fine-tuning data, and the frozen adapter is re-tested on four later windows while every baseline is refit locally on each one. It also measures latency: with merged LoRA and CUDA graphs, the forecast takes 4.0 ms per event on an H100 (247 events per second, against BTC's median 199).

Data and code: Level-3 feeds collected by the author from Bitstamp and Bitfinex. The pretraining corpus covers 20 September to 2 October 2026. Fine-tuning uses Bitstamp BTC/USD on 3–5 October, and evaluation uses five holdouts from 5 to 17 October (about 37 hours), plus a zero-shot test on Bitstamp ETH/USD and SOL/USD. Neither the paper nor the arXiv page links code, the dataset or model weights. Hyperparameters, tokenizer design and baseline settings are described in enough detail to reimplement, but reproducing it requires collecting your own Level-3 crypto feeds. The author calls the results exploratory, not a benchmark: one instrument, one venue and about four weeks.

Key metrics: these are forecast correlations, not trading results. The paper states that no sub-second forecast clears the roughly 2 bp one-way cost (half the 1–2 bp spread plus a taker fee), so there is no profit, Sharpe or drawdown to report.

- Direction correlation with the forward microprice return at 0.2/0.5/1 s: 0.44/0.45/0.39 for the fine-tuned model, against 0.23/0.24/0.23 for the best order-book imbalance (OBI) baseline, 0.39/0.37/0.31 for gradient boosting on 10-level order-flow imbalance and OBI features, and about 0.20 for the from-scratch 17M model.
- Paired gaps over gradient boosting are +0.05/+0.07/+0.08 on the first holdout and +0.04 to +0.14 across all five windows. The model beats both OBI and gradient boosting in 15 of 15 window-horizon cells, with every confidence interval excluding zero.
- Against the plain mid-price, sign accuracy is 82%/83%/75% at 0.2/0.5/1 s on windows where the touch price actually moves.
- Volatility correlation at 0.2/0.5 s is 0.52/0.46, against GARCH's 0.43/0.37. It beats GARCH in four of five windows; GARCH wins from 2 s onward.
- On data collected 130 minutes after fine-tuning ended, direction correlation is 0.47/0.49/0.46.
- Zero-shot direction correlation is 0.26–0.33 on ETH and 0.13–0.32 on SOL, against OBI's 0.14 or less and 0.05 or less.

Mentioned by `Saeed Amen <https://x.com/saeedamenfx>`__ (Cuemacro, Turnleaf Analytics) in `this discussion <https://x.com/saeedamenfx/status/2123348486657556650>`__ as part of his #QuantLinkADay series, sharing the title and two screenshots from the paper without further commentary.

By Fedor Shabashev.

`Read the paper <https://arxiv.org/abs/2611.14117>`__

Side, Not Price: How On-Chain Market Makers Manage Inventory, and What It Does to Prices
-----------------------------------------------------------------------------------------

Standard market-making models (Avellaneda and Stoikov, 2008; Guéant, Lehalle and Fernandez-Tapia, 2013, GLFT) say a maker manages inventory by shifting both quote prices against its position. The paper tests this on :term:`Hyperliquid`, a fully transparent on-chain :term:`perpetual futures <Perpetual future>` exchange where every order carries its account. It uses 165 million quotes from 230 maker accounts in five coins over 86 days, and nearly every test was written down and frozen before it was run. Makers manage inventory mainly by choosing which side to quote, not by price: one standard deviation of inventory lowers the share of bids by 6.2 percentage points, while prices move by 0.24 of one tick. Three predictions of the model fail, and the behaviour leaves a mark on prices: when makers as a group are long, Hyperliquid trades below Binance, and about a third of the gap closes within an hour.

Our summary: the data is the novelty. Earlier evidence on dealer inventory comes from a handful of FX or London Stock Exchange dealers or from one proprietary Canadian dataset. Here every identified :term:`market maker <Market making>` on a venue can be matched, quote by quote, to its position rebuilt fill by fill. The main test (T1) passes all three of its pre-set criteria. 86% of makers post fewer orders on the side that would add inventory, 88% shade price by less than one tick, and quotes on the unwinding side are about 16% larger. The same tilt shows in the resting :term:`order book` that takers actually see, rebuilt every ten seconds. A very short maker keeps 68% of its resting notional within 5 bps of the mid on the bid, and a very long maker keeps 30%. This test was added after the frozen ones, and the paper labels it as such. GLFT fails in three ways. Price shading *weakens* when volatility is high (+0.054 ticks, p < 0.001), the side response is steepest at small inventory (slope -0.096 for \|q\| < 1) rather than appearing only near a limit, and the small price response that exists is defensive: the quote that would add inventory moves away from the mid about twice as much as the unwinding quote moves towards it. Makers that use side more return to flat sooner (Spearman +0.48 across 202 makers). The robustness checks address the obvious objections. Dropping quotes placed right after a fill makes the effect stronger (-0.065 to -0.086), because makers refill the side that was just hit. Controlling for past returns leaves it unchanged, and makers that do not appear to hedge on Binance show the same pattern.

Three candidate explanations are tested and rejected. The first is coarse ticks: Hyperliquid's five-significant-figure price rule makes the tick ten times larger when SOL crosses $100 or XRP crosses $1, and over 31 boundary crossings this tenfold tick change leaves the side response unchanged (τ = +0.004, randomisation p = 0.42; an effect larger than about a tenth of the baseline is ruled out). The second is queue priority, which predicts the opposite asymmetry from the one found. The third is reaction to toxic fills: the response does not change after the maker's own fills had adverse 10-second markouts. The author leaves the "why" open and points to the "price reading" model of Barzykin, Bergault, Guéant and Lemmel (2026): when every quote is public, a skewed price reveals the maker's position to counterparties who can trade ahead of its rebalancing, while a missing quote reveals less. For a practitioner the price-pressure result is the actionable part, since maker positions on Hyperliquid can be observed in real time. But the gap's reversal runs entirely through the visible gap. Once the current gap is controlled for, inventory adds no further reversal signal, and the paper does no cost or execution analysis. Other caveats the author states: the evidence is descriptive apart from the tick experiment. Inventory is itself the product of the taker flow that also moves the price. Only identified maker firms are covered, and their positions on other venues are not observed. The seven pre-registrations were written over three days as results came in, so only v1 and v3 are fully ex ante. The replication coins share the same firms.

Data and code: order events, fills and resting-order snapshots for identified market-making wallets come from the data vendor 0xArchive (licensed and not redistributable). Whole-market trades and top of book every 0.5 seconds come from its API, and Binance 1-second prices serve as the reference. The main sample covers BTC, ETH, SOL, XRP and HYPE on 1-14 June and 15 August to 25 October 2026, about 4.1 billion rows. A replication sample adds 644 accounts and 53.5 million quotes in 16 further coins. All code, the seven pre-registrations frozen under git tags ``prereg-v1`` to ``prereg-v7``, the deviation notes and the result files are on `GitHub <https://github.com/kethanse66-cyber/market-maker-inventory>`__, together with a script that checks every number in the paper against the result files. Wallet addresses and firm names are not published.

Key metrics (per one standard deviation of inventory):

- Side: P(bid) -6.2 pp [-6.8, -5.7]; replication on 16 coins -10.7 pp, negative and significant in 16 of 16.
- Price: -0.24 ticks [-0.28, -0.20], against a pre-registered one-tick threshold; replication -0.37 ticks.
- Resting quotes: bid share of resting notional -7.6 pp [-8.0, -7.2], from 68% (most short) to 30% (most long).
- Tick experiment: τ = +0.0037, randomisation p = 0.42, on 2.45 million quotes from 65 makers; presence at the best price rises by 11.6 pp when the tick is coarser.
- Price pressure: Hyperliquid-Binance gap -0.70 :term:`bps <Basis point>` [-0.81, -0.59], about 17% of the gap's within-day standard deviation; 36% of it closes within 60 minutes. On 12 further coins: -1.26 bps, 39% closed.
- No trading strategy, Sharpe ratio, PnL or win rate is reported.

Mentioned by `Kethan S. <https://www.linkedin.com/in/kethan-s-654751408/>`__, the author, in `this LinkedIn post <https://www.linkedin.com/posts/kethan-s-654751408_marketmaking-marketmicrostructure-quantitativefinance-share-7530825233797185536-lJxq/>`__, which sums the paper up as "makers manage inventory by choosing which side to quote, not by shifting price". The post asks market-making desks how they weigh pulling a side against shifting price in practice.

By Kethan S E.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7713678>`__.

Execution Costs Eat Into Your PnL: How Lighter Traders Saved $42.7M In 90 Days
------------------------------------------------------------------------------

An X article from the decentralised :term:`perpetual futures <Perpetual future>` exchange Lighter measures what execution costs a taker would have paid on other venues. It takes every eligible Lighter taker trade over 90 days: $157B in volume, 112.6M trades and 41,000 traders. Each one is replayed on Binance, Bybit and :term:`Hyperliquid` with the same side and size, against that venue's real :term:`order book` at the same moment. Execution cost is the trading fee plus :term:`slippage` against the mid price. Lighter's figure is $42.73M saved against Hyperliquid, the next-cheapest venue, $45.59M against Binance and $53.46M against Bybit.

Our summary: the gap comes mostly from fees. Most Lighter users trade at zero fees, and Lighter's average fee is 0.30 :term:`bps <Basis point>` including paid account types. The next-cheapest venue averages 3.19 bps after staking and volume discounts, against base taker rates of 4.5–5.5 bps. All-in, a Lighter trade starts on average 1.53 bps in the red, against 4.26 bps on the next-cheapest venue, or about $273 more per $1M traded. The authors conclude that a strategy earning 1.5–4.3 bps per trade makes money on Lighter and loses money everywhere else they measured. They highlight three zero-fee taker addresses on majors whose PnL would have been $2.08M lower elsewhere; for two of them, Lighter is the only venue where their strategy is profitable. On method, Hyperliquid's book is matched to the exact millisecond, Binance's within about 25 ms and Bybit's within 200 ms. Other venues are charged the taker fee at the tier the trader's volume would earn there, which the authors say favours those venues. Liquidations, maker fills and orders the other book could not fill within 1% of mid are excluded. The authors report that the result holds whether prices are taken at the fill or before Lighter's speed bump (300 ms, 140 ms for Premium), and whether each venue's own mid is used or the usual price gap between venues is adjusted for. Keep in mind that this is a vendor measuring its own venue. Replaying fills assumes the same orders would have been sent and filled the same way elsewhere, with no change to the strategy, and the zero-fee advantage depends on Lighter keeping its current fee policy. The underlying data and a savings leaderboard are public at `app.lighter.xyz/savings <https://app.lighter.xyz/savings>`__.

By Lighter.

`Read the article <https://x.com/Lighter_xyz/status/2125767064162017523>`__.

Market Impact When Everyone Can See Your Wallet
-----------------------------------------------

The fourth and final part of quantyboi's Substack series that tests Bonart's diffusive theory of :term:`market impact <Price impact>` on :term:`Hyperliquid`. Earlier parts found that the square-root law holds once measured properly, that impact builds up during a metaorder's fills and decays faster when an outside price anchors it, and that part of Hyperliquid's measured impact is simply the primary venue's move that Hyperliquid has not yet absorbed. This part drops the last assumption of the theory: that the market reacts to the statistics of order flow, not to who sends it. On Hyperliquid every trade carries a public wallet address, so flow is not anonymous. The post ends by combining the whole series into one execution cost model for Hyperliquid.

Our summary: the post splits the price drift around a trade into β × (the primary venue's not-yet-absorbed move), which is lead-lag, plus α_w, which is what wallet w knows. A third possible term comes from public identities: :term:`market makers <Market making>` moving the price because of who is trading. Impact of this kind would not grow with trade size and should reverse when the trade turns out to be uninformed. Three predictions are tested:

- **W1, informedness is a lasting property of a wallet.** Wallets are ranked by how the price moved in the 10 seconds after their market orders in the first half of the sample, and the ranking is checked in the second half. It holds strongly at 10 seconds and is pure noise at one hour. This agrees with the wallet-identity paper by Ding and Zhai (2026) in :doc:`Order Flow <./order-flow>`, which finds a rank correlation of 0.52 across ten-day windows. It also explains why "smart wallet" trackers built on hourly PnL do not hold up.
- **W2, the top wallets carry the impact floor and makers lose to them.** Split into quintiles by first-half markout, only the top quintile has a positive impact floor in the second half, at almost the same size on crypto majors and equity perps. Every other quintile has a zero or negative floor: they trade after the move and pay for it. :term:`Market makers <Market making>` earn about 0.7–1.5 :term:`bps <Basis point>` on crypto fills against the bottom three quintiles and lose about 0.7–1.4 bps against the top two. On crypto the top quintile is also where the volume is, with $4.1B of the $5.2B of ranked notional. The author notes that the levels exclude maker rebates and use a mid price reconstructed from trades, so only the ordering across quintiles is robust.
- **W3, prices react to who is trading.** In the 0.07–0.7 seconds after a ranked wallet's first order, the mid moves an extra 0.4–1.3 bps for each standard deviation of better track record. This is after controlling for order size, the order's own 1-hour outcome and, on crypto, the prior-minute Binance move. The author does not treat this as proof that makers price identity. The only control for what the order itself knew is a noisy 1-hour outcome, and the regression errors are not clustered by wallet. The deciding test is whether identity-driven moves revert after uninformed orders, which needs block-by-block order book data the author has only been recording since October 2.

The cost model that closes the series is expected cost ≈ half-spread + Y_c × σ × √(Q / V). It is fitted on the average fill against the mid price before trading, not on the mid-to-mid move. On crypto, V should be Hyperliquid plus Binance volume, because Binance liquidity refills Hyperliquid's book. With combined volume, every coin is consistent with a cost constant of about 0.8, while a single pooled constant on Hyperliquid volume alone overstates DOGE's cost by about 40%. The author's worked examples are about 1.6 bps for $500k of ETH, 2.1 bps for $100k of SOL and 2.8 bps for $5k of DOGE. For equity perps the primary venue's volume is not in Hyperliquid's data, so the model uses Hyperliquid volume with a constant of about 0.31. The practical rules are:

- Keep the number of market-order child orders at or below the typical count; each doubling above it multiplies impact by about 1.4.
- Place equity-perp entries during exchange hours, when about a third of a large order's move reverts within an hour; outside exchange hours none of it does.
- Do not quote passively into flow that follows a Binance move or into wallets with a strong 10-second record.

The series scorecard confirms most predictions. Whether informed flow has less concave impact, and whether makers price identity rather than information, remain open.

How to turn this into a strategy (our reading, not the author's). The edge in wallet identity is a seconds-scale signal with a stable label, and it is most useful to whoever provides liquidity. A maker on Hyperliquid can keep a rolling 10-second markout score for every wallet that sends :term:`taker orders <Taker order>`. It then widens, skews or pulls quotes when a top-quintile wallet is active, and quotes tighter to wallets whose markouts are flat or negative. The full results put a size on this: about 1 bp gained per fill against the bottom quintiles and about 1 bp lost against the top ones. That is large compared with a 0.19 bp half-spread on ETH, and the top quintile carries most of the notional. A taker can use the same score as a short-horizon feature: trade in the direction of recent aggressive orders from top-ranked wallets, together with the lead-lag move on the primary venue. Because the information decays within about a minute, this only works with low latency and low fees. Copying wallets from hourly PnL leaderboards is exactly the variant the data rejects. For your own execution, the cost model gives a pre-trade estimate. If W3 turns out to be identity pricing, a wallet the market reads as informed also pays a size-independent impact floor, so it pays to spread flow across wallets or venues. The post gives no PnL, Sharpe ratio or capacity figures for such a strategy, and the crypto sample is only one week long.

Data and code: Hyperliquid public trades with wallet addresses, split into a crypto-majors universe of 2,933 wallets and an equity-perps universe of 1,546 wallets, plus Binance prices for the lead-lag term on crypto. The crypto sample runs from 25 September to 2 October 2026. Quintiles use wallets with at least 20 child orders in the first half, and the impact floor is estimated with a wallet bootstrap. Code is not published.

Key metrics (crypto majors / equity perps):

- Rank correlation of wallet informedness between the two halves of the sample: 0.43 / 0.47 at 10 seconds, 0.29 / 0.27 at 60 seconds and 0.03 / 0.04 at one hour.
- Impact floor of the top quintile: +0.0074 / +0.0074 daily volatilities; Q1–Q4 are zero or negative.
- Maker realised spread against the worst / best quintile, after 5 minutes: +1.11 / −1.30 bps (crypto); +0.85 / −0.77 bps (equity perps).
- Extra mid move per standard deviation of wallet track record, 10 blocks after the order: 0.0019 / 0.0036 daily volatilities.
- Cost constant with Hyperliquid plus Binance volume (crypto, six coins pooled): 0.82 ± 0.07.

By quantyboi.

`Read the blog post <https://quantyboi.substack.com/p/market-impact-when-everyone-can-see>`__.

When to Cancel or Replace Quotes in HFT Market Making
-----------------------------------------------------

Boywus discusses how a high-frequency market maker can sequence cancellations and replacement orders while quoting both sides of the book. Two events call for different priorities. A sharp fair-value move makes one side of the book vulnerable to adverse selection, while a fill can make the queue position of an inventory-offsetting order more valuable.

After a sharp move in estimated fair value, the author proposes cancelling the exposed orders before posting new quotes. A stale ask is vulnerable when fair value jumps, and a stale bid is vulnerable when it drops. The author notes that bulk cancellation behaviour varies across exchanges.

After a sell quote fills, the author proposes sending a buy order to offset that fill before cancelling the old bid. Placing the new order first can get it into the queue sooner, while the two buy orders can briefly overlap and both fill. The post argues that maker rebates make turnover important. It presents a qualitative execution rationale.

By Boywus (@Boywus), December 1, 2026. The heading is an English rendering of the opening question.

`Read the post <https://x.com/Boywus/status/2127602047306584346>`__.

Proportional Portfolio Adjustment and the Price Impact of Flows
---------------------------------------------------------------

Carter Davis, Mahyar Kargar and Jiacui Li study how institutions resize their positions and what this means for the :term:`price impact` of capital flows. US mutual funds and 13F institutions trade far more dollars in their larger holdings but change positions by similar percentages regardless of size. Mean-variance portfolio choice explains neither this pattern nor how prices react to flow-induced trading. The authors add a relative-entropy (Kullback-Leibler) cost to the investor's objective, so the marginal cost of adjusting a position depends on its percentage change. The model keeps portfolio risk, reduces to mean-variance when the new cost is zero and to the Koijen-Yogo demand system when it dominates, and fits both institutional trading and flow-induced price responses much better than mean-variance demand.

Our summary: the starting puzzle is simple. A fund holding $1M of one stock and $50M of another adjusts both by about the same percentage, so the larger position produces about fifty times as much trading. Within the same fund and quarter, the average trade is just under 0.2% of the portfolio in the smallest stocks and about 0.6% in the largest. Across investor types, a 1% larger position comes with a 0.6-0.8% larger weight change but almost no difference in percentage change. In a mean-variance model, the response to a change in expected returns does not depend on the starting position, so it cannot produce this. Through market clearing, proportional adjustment has a direct consequence for price impact. Large firms make up a large share of investors' portfolios, so more capital is ready to absorb a purchase. Buying 1% of shares outstanding therefore moves prices by a similar amount in small and large firms, while a fixed dollar order moves a small firm much more. The authors test this with flow-induced trading (FIT): the trades mutual funds make when they scale existing holdings up or down with inflows and outflows, a standard proxy for uninformed demand. For a trader the main use is capacity, not a signal. Impact scales with the fraction of the company traded, so a book sized in dollars gets expensive quickly in smaller names. This matches the gap between gross and net momentum returns in small caps in Noax's :doc:`Momentum <./momentum>` note "Momentum Earns More the Smaller the Stocks". Caveats the authors report themselves: demand estimated from holdings data does not agree with demand estimated from prices. The holdings-based coefficients imply price multipliers of 0.03-0.74 against FIT values of 1.65-5.91, so the model rests mainly on the price evidence. The fits to holdings compare the size of trades, not their direction. The relative-entropy cost could come from transaction costs, costly information or the stickiness of allocation decisions, and the paper does not separate these.

Data and code: Thomson Reuters S12 mutual fund holdings and S34 13F holdings, linked with MFLINKS and CRSP prices, returns and volume, plus Chen-Zimmermann characteristics. The holdings sample runs 1991-2023 and is restricted to active portfolios: no ETFs or index funds, at least 50% annual active turnover, at least 40% active share, at least 20 positions and at least $10M AUM. That leaves 124-375 mutual funds and 572-1,218 13F institutions. The FIT regressions use the 2,000 largest US stocks, 2003Q2-2024Q4 (167,226 stock-quarters). The structural model solves market clearing over 91.3 million investor positions, 2008Q1-2024Q4. All data is from WRDS and no code is released.

Key metrics:

- FIT price impact of buying 1% of shares outstanding, across five size groups from smallest to largest: 2.71%, 2.85%, 2.95%, 3.19% and 4.47% over the quarter.
- Fit to the fifteen size-by-volatility price moments (GMM J, lower is better): proportional demand 14.04 (p = 0.263), without the quadratic term 36.70, quadratic adjustment only 54.54, mean-variance 81.32. Without the quadratic term, cross-sectional R² falls from 0.785 to -1.129.
- Fit to holdings: errors in percentage changes are 3-22% of the average observed adjustment, against 86-100% for mean-variance demand.
- No trading strategy, Sharpe ratio or returns are reported.

Mentioned by Ivan Blanco in `this LinkedIn post <https://www.linkedin.com/posts/ivanblancosanchez_a-fixed-dollar-order-moves-a-small-stock-share-7533832947267706880-Yifh/>`__: "My reading is that this is a capacity lesson more than a signal. If impact scales with the share of the company you trade, a book sized in dollars gets expensive quickly as you move down in size."

By Carter Davis, Mahyar Kargar and Jiacui Li.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7721058>`__

Market Impact in Market-on-Close Auctions
-----------------------------------------

Lihong argues that institutional traders can incur :term:`market impact <Price impact>` in a market-on-close auction even when they avoid crossing the displayed bid–ask spread. A concentrated closing imbalance can move the auction's clearing price and make execution more expensive for orders on the crowded side.

The post cites the square-root impact model, in which estimated impact scales with volatility times the square root of the parent order's size divided by average daily volume. Lihong uses the model's lack of an execution-time input to argue that costs should be similar across execution schedules in equilibrium. The argument relies on liquidity providers being able to trade during the session and unwind at the close. Testing it would require comparing actual execution schedules and the liquidity available at the auction.

The attached chart credits @NiklasWebb and shows a hypothetical 2024 strategy using hedged SPX swaps against the final closing imbalance. The plotted value rises from about $10,000 to about $12,500. The post leaves the strategy's sizing, execution assumptions and trading costs unspecified.

By Lihong | Freeport (@Lihong062), December 6, 2026.

`Read the post <https://x.com/Lihong062/status/2129702020613656671>`__.

Settlement Manipulation in Prediction Markets
---------------------------------------------

David Dai, Ruizhe Jia and Shihao Yu study prediction-market contracts that settle on an asset price, which a holder can move by trading the underlying. Their game-theoretic model shows these contracts transfer wealth from prediction-market liquidity traders to manipulators and to the prediction-market maker. They also make the price of the underlying less informative, even as it becomes more liquid. After Polymarket launched its five-minute Bitcoin up/down contract, Binance spot order flow spiked in the seconds before settlement, followed by large price reversals. Manipulators captured a large profit, mostly from retail. Manipulation is largely absent in the fifteen-minute contract, and it disappeared from the five-minute contract once Polymarket began settling on a 60-second average price.

Our summary: this is the classic cash-settlement manipulation of Kumar and Seppi (1992), now on a five-minute clock in a retail product. In the model, a manipulator buys the binary contract and then pushes the spot price just before settlement. The spot :term:`market maker <market making>` cannot tell her late order from an informed one, so it discounts all late buys. This lowers adverse selection, so the spot market gets more liquid, but the settlement price reveals less information. Surprisingly, the prediction-market maker does not need a wider spread. It gains from odds tilted in its favour, and the ordinary contract buyer pays by receiving less than fair value on average. The empirical tests use the launch of the five-minute contract on 12 February 2026 as a natural experiment. Polymarket resolves against a Chainlink :term:`oracle`, and Binance's mid finishes on the same side of the strike as the resolution about 85% of the time. Net Binance order flow in the final ten seconds jumps about 50% after launch. The jump is 3.9 times larger in the roughly 6% of cycles priced near even, where a push is most likely to decide the outcome, and the price then reverts, which information would not do. The authors flag the top decile of cycles by final-ten-second flow, about 1,600 cycles, as manipulated. These cluster in thin overnight and weekend hours. In them, a side given a 90-100% chance just before the close loses 34% of the time when a push runs against it, against 1% normally. The authors rule out hedging by the prediction-market maker: nearly decided contracts have almost no delta to hedge, and a hedge would be built gradually, not in one burst at the end. Two design levers fix the problem: longer horizons and averaged settlement prices. Both are confirmed in the data. For traders, the lessons are that very short-dated binaries on manipulable prices are a negative-expectation retail product, and that settlement-time flow and reversals on the underlying are a measurable footprint. Wallet-level identification of manipulators is based on realised profits, not observed intent.

Data and code: Polymarket's BTC five-minute, fifteen-minute and four-hour up/down contracts, with every trade and wallet traceable on-chain, and Binance BTC spot trades and order books. Three periods are compared: before the fifteen-minute and four-hour contracts launched, with only those two trading, and after the five-minute contract went live on 12 February 2026. The main sample of the five-minute contract covers about two months. The averaged-settlement test compares 79 days before and after Polymarket's switch to a 60-second time-weighted average (announced 30 July, effective 14 August 2026). The paper is 152 pages including appendices. No code repository is mentioned.

Key metrics:

- Median five-minute cycle: about 105,000 one-dollar contracts traded on Polymarket, against $3.15 million of spot volume on Binance.
- Final-ten-second net order flow on Binance rises about 50% after launch, compared with about 7% at the fifteen-minute contract's closes.
- Reversal within ten seconds: about a quarter of the move in near-even cycles, a tenth in others.
- Near-even manipulated cycles: the underdog wins 65% of the time when pushed, against 41% in normal cycles.
- 821 wallets (about 1 in 300 of roughly 243,000) earned $8.2 million in manipulated cycles and broke even elsewhere. Retail lost $7.6 million in those cycles. Market makers earned $3.1 million in normal cycles and lost $0.6 million in manipulated ones.
- After the switch to averaged settlement, a ten-second push moves the settlement price only a sixth as much. The 921 wallets that made $7.4 million in the 79 days before the switch made $8,000 in the 79 days after.

Mentioned by `Aperiodic <https://blog.aperiodic.io/>`__ (Daniel Szemerey and Mark Aron Szulyovszky) in `Quant reads weekly #1 <https://blog.aperiodic.io/p/quant-reads-weekly-1-llm-trading-costs>`__, 27 November 2026. Their framing: "the old FX fixing problem, on a five-minute clock."

By David Dai, Ruizhe Jia and Shihao Yu.

`Read the paper <https://arxiv.org/abs/2606.31675>`__

Which Crypto Price Feed Is Fastest for Polymarket's NEX Cancel Race? Binance, Deribit and Four Other Venues Measured
--------------------------------------------------------------------------------------------------------------------

An X thread and follow-up by tickzero (@0xvacola), who builds arbterminal.net, on which exchange data feed gives the earliest Bitcoin price signal from Europe. The occasion is Polymarket's NEX matching-engine cutover in December 2026, which shortens the taker hold, the delay before a :term:`taker order <Taker order>` executes, from 150 ms to 100 ms on 18 December and then to 50 ms a week later. Bots quoting Polymarket's five-minute and fifteen-minute BTC up/down markets have that long to cancel stale quotes when Bitcoin moves. The author streamed six venues at the same time from one AWS eu-west-1 (Ireland) host for 15 minutes on 12 December 2026 (13:35-13:50 UTC). That gave 1,128,069 ticks with clocks synchronised by chrony to under 2 microseconds and no errors. The argument is that most bots will blame the shorter hold when their real bottleneck is which WebSocket channel they subscribe to.

Our summary: median arrival lag in Ireland was 12.7 ms for Polymarket's own 5-minute markets and 14.7 ms for its 15-minute markets, 18.0 ms for Kraken trades, 18.2 ms for Deribit's ``trades.raw`` channel, 54.6 ms for Coinbase matches and 100.9 ms for Binance aggTrade. The follow-up separates the matching engine from the network. Binance is "the brain": at the engine it moves about 70 ms before Deribit. But Binance packets need about 110 ms (257 ms at the 90th percentile) to reach Europe from Tokyo, against 17.7 ms for Deribit. So in Ireland or London, Deribit ``trades.raw`` still arrives 20-30 ms before the Binance perpetual on most moves. On Bitcoin moves of at least 3 basis points, Deribit was first in 6 of 11 impulses (54.5%), with a lead of up to 640 ms over Binance. Kraken was first in 18.2%, and Coinbase and Binance in none. To test whether Deribit is too noisy to act on, the author found that 33 of 34 Deribit moves were confirmed by Binance within 250 ms. Requiring both Deribit ``trades.raw`` and Kraken (16 ms on the wire) gave no false alarms and was still 13 ms ahead of Binance in Europe. There are two catches. Only Deribit's ``.raw`` trade channel works, because ``book.raw`` and ``ticker.raw`` are batched every 200 ms, so Binance beats them by about 100 ms even from Tokyo. On moves of 5 basis points or more, Deribit's engine lag grows to about 89 ms, which uses up most of its network advantage. The suggested setup for a Europe-hosted quoter: use Deribit ``trades.raw`` (optionally confirmed by Kraken) as the cancel alarm, and Binance perpetual prices to set fair value. Other findings: Polymarket's market rolls caused 6 WebSocket reconnects across 3 rolls in 15 minutes, against none on the other venues. The Chainlink Polygon BTC/USD :term:`oracle` updated on a 33-second heartbeat with a median 996 ms lag, staying within 0.16 basis points (at most 5.65) of the Deribit index. For a latency-sensitive trader, the general lesson is that the venue that leads price discovery is not necessarily the first signal you receive: geography and channel batching can reverse the order, so measure from your own host. Caveats: one 15-minute window, only 11 impulses of 3 basis points or more and 34 checked moves, one AWS region, and no published code or raw data. The author also sells a related product. A reply in the discussion pointed out that Deribit still shows big moves after Binance, which matches the author's second catch. See `Settlement Manipulation in Prediction Markets`_ for why the last seconds of these short Polymarket contracts matter.

Mentioned by tickzero (`@0xvacola <https://x.com/0xvacola>`__) in `this follow-up <https://x.com/0xvacola/status/2131812813819527402>`__, answering a reply that "deribit show big moves after binance anyways": "Binance is the brain. it genuinely moves ~70ms BEFORE Deribit at the matching engine ... practical takeaway for Monday: use Deribit trades.raw as your EU cancel alarm, Binance Perp to set fair price."

By tickzero (`@0xvacola <https://x.com/0xvacola>`__).

`Read the thread <https://x.com/0xvacola/status/2131761498565337336>`__.

Who Loses and Why? Market Microstructure of Perpetual Futures
-------------------------------------------------------------

Ruizhe Jia, Xinmeng Zeng, Ciamac C. Moallemi and Shouqiao Wang ask who loses money trading :term:`perpetual futures <perpetual future>`, and why. Most perp volume trades on offshore venues outside reporting infrastructure, so they use :term:`Hyperliquid`, a :term:`decentralised exchange` whose :term:`order book` and matching engine run on-chain and leave a complete record of every order, cancellation, trade and :term:`liquidation`. They classify wallets by trading behaviour into algorithmic market makers, algorithmic takers and front-end traders, who click market orders through the venue's web interface and whom the authors take to be mostly retail. Over fifteen months, front-end traders lose $1.11 billion. Fees account for $725 million of that, net forced exits $226 million and voluntary trading $154 million. The fees go to the venue, not to the traders on the other side.

Our summary: the striking result is that retail's loss on this venue is mostly not about being outsmarted. Each trade is marked against the midprice two hours later and fees are subtracted separately. On this measure market makers gain $208 million and algorithmic takers roughly break even, so the gap between retail's $1.11 billion loss and everyone else's gains is mostly the fee bill. The loss splits cleanly into three channels. First, voluntary trading: front-end traders demand immediacy with large aggressive orders that barely scale with displayed depth, so their :term:`slippage` is the worst of the three groups. Favourable post-trade drift and some maker income recover part of this. Second, forced exits: :term:`leverage` turns adverse moves into liquidations that fill at prices far worse than any voluntary trade, and auto-deleveraging hands back only a third of the loss. Third, fees: retail crosses the spread on 85% of its volume and sits in the base fee tier, while market makers mostly post :term:`maker orders <maker order>` in discounted tiers. Splitting taker trades by purpose shows where the groups differ. Loss-realising closes chase recent returns and then revert for every group, and gain-realising closes are contrarian for every group. Only openings differ: retail opens in the direction of recent returns while market makers and algorithmic takers open against them. The authors describe a loss-realising close as the voluntary version of a liquidation, since both pay heavily for immediacy. Funding payments are left out, as they are negligible over a two-hour window. For a trader the lessons are concrete: post rather than take, size orders to visible depth, climb the fee tiers, and keep leverage low enough to avoid forced exits. For a :term:`market making` or liquidity-taking strategy, retail front-end flow is the measurable source of edge on the venue.

Data and code: the complete on-chain order and trade record of Hyperliquid's ten highest-volume perpetual contracts from 27 March 2025 to 30 June 2026, with order and fill data from Allium and top-of-book snapshots from Tardis. 729,540 active wallets are classified at the coin-day level; an ambiguous group of 1.7% of volume is excluded. Front-end traders are identified mainly by Hyperliquid's ``FrontendMarket`` order type. The full paper is 56 pages, but SSRN's PDF download was failing when this entry was written, so the summary is based on the authors' three-page `AFT 2026 extended abstract <https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.36>`__. No code repository is mentioned.

Key metrics:

- Net P&L at the 120-minute mark, after fees: front-end traders −$1.11 billion, market makers +$208 million, algorithmic takers about break-even.
- Voluntary trading channel (−$154 million for front-end traders): $501 million execution cost, $299 million recovered through favourable post-trade price movement and $48 million earned as makers.
- Execution cost per dollar of taker volume: 2.43 bps for front-end traders, 0.70 bps for market makers and 1.70 bps for algorithmic takers.
- Forced-exit channel (−$226 million): $344 million liquidation loss, offset by $118 million returned through auto-deleveraging. Front-end traders make up 96.0% of liquidation volume across the three groups (97.6% excluding 10 October 2025). Liquidation trades pay roughly twenty times the voluntary half-spread.
- Fee channel: front-end traders pay $725 million (2.99 bps of volume), market makers $50 million (0.16 bps) and algorithmic takers $55 million (2.17 bps).
- Share of volume taken as taker: 85% for front-end traders, 69% for algorithmic takers and 20% for market makers.

By Ruizhe Jia, Xinmeng Zeng, Ciamac C. Moallemi and Shouqiao Wang.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7270041>`__

A Hyperliquid Wallet Trading the Binance Lead with IOC Orders and Priority Fees
-------------------------------------------------------------------------------

An X post by VietnamPenguin (@VietnamPenguin) about a :term:`Hyperliquid` wallet with one of the best :term:`Sharpe` ratios on the exchange. The author infers a simple latency strategy from its trades. It waits for a token to start pumping or dumping on Binance, hits the Hyperliquid :term:`order book` with an immediate-or-cancel (IOC) order a fraction of a second later, and closes the position about 3 seconds after that. The author reports a Sharpe above 20, a profit factor of 10 and an 80% win rate. The attached screenshot shows $30,526 of all-time perpetuals profit on $99.1 million of volume, earned since about August 2026 with few visible setbacks.

The main lesson is who keeps the edge. According to the post, the wallet made $9,300 gross in the first half of December 2026 but only $1,900 net, because about $7,400 (roughly 80%) went on priority fees to get ahead in the execution queue. When several traders react to the same public signal, they bid the profit away to whoever sells the queue position. A backtest of this kind of strategy that leaves out priority fees would therefore overstate profit several times over. The strategy is also small: all-time profit is about 3 basis points of volume. A Sharpe ratio above 20 says little about how much money such a strategy can absorb. See `Why Hyperliquid Lags Binance: Perp DEX Lead-Lag Analysis`_ for measurements of the underlying lag.

Our check: we queried the wallet on Hyperliquid's public API on 15 December 2026. The latest 2,000 fills, covering about 40 hours, are 97% :term:`taker <Taker order>` fills. They contain 392 complete round trips with a median holding time of 3.2 seconds, a median size of about $300 and an 81% win rate after exchange fees, in line with the post. Over the last 25.6 hours, the fills show a profit of $1,076 after exchange fees, but the exchange's own profit figure for the account is $368. The gap of about $708 (66%) is consistent with large priority fees, although the fill data does not itemise them. The account's perpetuals profit for 1-15 December was about $2,200, close to the claimed net figure. We did not verify the Sharpe ratio, the profit factor after priority fees, or that Binance prices trigger the trades. That last point is the author's interpretation.

By VietnamPenguin (`@VietnamPenguin <https://x.com/VietnamPenguin>`__).

`Read the post <https://x.com/VietnamPenguin/status/2132878978113581467>`__.

Microstructure and Market Dynamics in Crypto Markets
----------------------------------------------------

David Easley, Maureen O'Hara, Songshan Yang and Zhibai Zhang test whether standard market microstructure measures predict short-term price behaviour in five major cryptocurrencies. The measures cover liquidity and price discovery, and include the Roll measure, which is based on serial correlation in price changes, and VPIN, a measure of order flow toxicity.

Our summary: the authors train a random forest, a machine learning method, on these measures. The targets are features of the market that matter for :term:`market making`, hedging and execution, such as volatility and serial correlation, not simply the direction of price. The Roll measure and VPIN do most of the work. Bitcoin's and Ether's readings also help predict the other coins, which points to common drivers across the market. Both measures are high compared with stocks and traditional futures. The results barely change during the 2022–2023 "crypto winter". The practical use is in setting spreads, timing hedges and forecasting volatility, with BTC and ETH as inputs for smaller coins.

Data and code: Binance prices and volumes for five leading cryptocurrencies, January 2021 to July 2023. No code release is mentioned in the parts we read.

Key metrics: average prediction scores (AUC, where 0.50 is a coin toss) are above 0.55, and between 0.54 and 0.61 for individual targets. Skewness is the exception, at 0.50. No trading returns or costs are reported.

The saved PDF is the April 2024 working paper.

By David Easley, Maureen O'Hara, Songshan Yang and Zhibai Zhang.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4814346>`__

Fragmentation, Price Formation, and Cross-Impact in Bitcoin Markets
-------------------------------------------------------------------

Jakob Albers, Mihai Cucuringu, Sam Howison and Alexander Y. Shestopaloff study how price moves travel between the most liquid Bitcoin markets in less than a second. They build :term:`order book` and trade flow features for each market, map which markets lead and which follow, and test whether the lag can be traded.

Our summary: Binance and Huobi perpetuals and quarterly futures lead, while the Bybit and FTX perpetuals lag. Fees explain much of this. Markets with a high taker fee and a large maker rebate tend to lag, because a trader needs a bigger expected move before crossing the spread there. A lagging market is therefore easy to predict but costly to trade with market orders, so a better forecast does not automatically mean more profit. Taker strategies made money only where a market lagged more than its fees would imply. The authors then built a maker version and ran it live on Bybit with real money. The lesson is to judge a lead-lag signal after the fees of the venue where it would be traded.

Data and code: order book and trade data from the largest Bitcoin markets. Models were trained on 22–27 February 2021 and tested on the following two days. No code release is mentioned in the parts we read.

Key metrics: linear models explain between 10% and 37% of the variation in returns 500 milliseconds ahead. The live maker strategy filled about $1.54 million over roughly five days in July 2021. It beat a naive benchmark by about 1 :term:`bp <Basis point>` and was profitable. The test periods are short, the benchmark ran on different days, and FTX no longer exists.

By Jakob Albers, Mihai Cucuringu, Sam Howison and Alexander Y. Shestopaloff.

`Read the paper <https://arxiv.org/abs/2108.09750>`__

Price Discovery in Bitcoin: The Impact of Unregulated Markets
-------------------------------------------------------------

Carol Alexander and Daniel F. Heck ask which Bitcoin markets move first when new information arrives. They compare 21 instruments minute by minute: spot markets, :term:`perpetual futures <Perpetual future>`, and both regulated and unregulated dated futures.

Our summary: unregulated derivatives lead. Perpetuals and futures on Huobi, OKEx and BitMEX set the price, while CME futures and US spot exchanges follow. The authors point to much larger trading volume, informed crypto-native traders who have no access to CME, and possibly manipulation. Leadership also shifts with conditions: in volatile periods the share of Huobi futures falls and that of the BitMEX perpetual rises. For signal research, this suggests that flow in the leading derivatives market carries information that spot flow alone would miss, and that the leader has to be checked again over time.

Data and code: minute-level data on Bitcoin spot and derivatives. No code release is mentioned in the parts we read.

Key metrics: four contracts on Huobi, BitMEX and OKEx account for more than 60% of price discovery, against about 5% for CME futures. No trading strategy is tested. The study predates US spot Bitcoin ETFs and the later changes in which exchanges dominate, so the ranking should not be assumed to hold today.

The saved PDF is the accepted manuscript dated July 2020. Published in the Journal of Financial Stability 50, 2020.

By Carol Alexander and Daniel F. Heck.

`Read the paper <https://doi.org/10.1016/j.jfs.2020.100776>`__

Execution - Without The Fluff
-----------------------------

This free article explains how to turn a trading decision into actual fills at a good price. It is for traders who understand order types and want a practical framework. Most examples come from crypto, and the author says they know high- and medium-frequency execution better than large institutional orders.

Our summary: execution problems lie between two extremes. A small order mainly needs to avoid being filled by better-informed traders. A very large order mainly suffers from its own :term:`Price impact`. Total cost combines fees, spread, impact, bad fills, delay and :term:`Slippage`, and the mix changes with order size and holding period.

The choice between waiting with a :term:`Limit order` and paying to trade at once depends on signal strength, how quickly the signal fades and the chance of a fill. News trades usually justify paying. Slow signals leave time to wait for uninformed traders. The author adds that it is hard to be filled passively when everyone wants the same side, and easier when trading against a recent move. For large orders, they discuss limiting visibility and taking liquidity on several exchanges together. Many smaller venues copy quotes from a larger one, so the visible depth is partly duplicated.

There is no backtest or fill data. The numbers are examples, such as a Binance taker fee of 1.57 basis points and a spread of about 0.5 basis points. Fees and exchange dominance date from April 2023. Our reading: treat this as a way to frame the problem and measure your own costs.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, April 24, 2023.

`Read the blog post <https://www.algos.org/p/execution-without-the-fluff>`__.

Low Latency Dup. Data Aggregation
---------------------------------

A system design article on handling duplicate market data in crypto trading. It is for developers, and for researchers who want to put their own strategies into production.

Our summary: crypto exchanges publish the same information through several addresses, feeds and update speeds, and no single one is always first. A fast system therefore listens to many of them, passes on the first copy of each update and discards the rest. The strategy itself sees one clean stream. Some messages, such as private fills and public trades, normally arrive before the full :term:`order book` update, so the system can estimate the current book before it is officially published.

The second theme is keeping an accurate record of your own orders. Messages can arrive out of sequence, so a cancellation may reach the exchange before the order it refers to. Developers must choose between waiting for confirmation, which is safer but slower, and moving ahead while handling the resulting errors.

The author mentions about 150 microseconds to pass data from a central server to nearby strategies, but provides no benchmarks or trading results. They say the full approach is excessive for most strategies and that a rival with a unique method may still be faster. The Binance addresses, feed speeds and hosting details date from 2023 and should be checked. Our reading: the design principle has aged better than the specifics.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, October 7, 2023. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/low-latency-dup-data-aggregation>`__.

Hide N' Seek Pt.1 - Avoiding Detection
--------------------------------------

This article opens a planned three-part series on hiding and detecting large orders. It is for traders whose orders are big enough to move the market, and for anyone who wants to understand what trade data reveals about others. The examples are mostly from crypto.

Our summary: a large order split into regular pieces leaves a visible pattern. Others can trade ahead of it, because an execution algorithm usually keeps buying or selling even when the price gets worse. This increases :term:`Price impact`. The general answer is to look like the rest of the market, not to look random. Real trading has its own habits, such as round order sizes and busy hours, so uniform randomness can also stand out.

The author also explains when secrecy is unnecessary. If enough :term:`Liquidity` is available to finish at once, detection no longer matters. In markets such as :term:`Options`, telling dealers about a large order can bring better prices. The same study of trade sizes can help to spot wash trading, meaning fake volume created by trading with oneself.

The evidence is descriptive: Binance BTC/USDT charts of trade sizes and hourly volume, with the size data taken from early February 2023. They show clusters at certain sizes and strong daily patterns. There is no test of how much cost the approach saves. Our reading: splitting genuine orders is normal practice, but wash trading, spoofing and other misleading activity are illegal in many markets. Check the rules of each venue and jurisdiction.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, November 19, 2023. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/hide-n-seek-pt1-avoiding-detection>`__.

Hide N' Seek Pt.2 - Detection
-----------------------------

This article continues the series on hidden orders by changing sides. It asks how an observer could tell from public data that a large order is being worked. It is for researchers with some knowledge of market data and signal processing.

Our summary: simple execution algorithms repeat themselves. A :term:`TWAP` algorithm spreads an order evenly over time, and a :term:`VWAP <Volume-weighted average price>` algorithm spreads it according to volume. Both can leave regular traces. The article moves from basic checks for repetition to Fourier analysis, a mathematical method that finds hidden cycles in a series. Trades arrive at uneven times, so a version made for irregular data is needed.

The author considers another idea among the strongest: compare one exchange with the combined :term:`Order book` and volume of all exchanges. Activity that is unusual on one venue, compared with the wider market, may point to a large trader. This suits crypto because the same asset trades in many places. It is harder in equities.

The article presents methods only. It gives no detection rates, false alarm rates or trading profit, and it leaves a complete strategy for a later part. The code provided downloads trades from Binance and is not the detection code. Our reading: regular patterns can also come from market makers and other bots, so false signals are a real concern. Analysing public data differs from :term:`Frontrunning` based on confidential client orders, which is illegal in many markets. Seek advice on the rules that apply to you.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, December 9, 2023. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/hide-n-seek-pt2-detection>`__.

HFT Research For Dummies
------------------------

A hands-on guide to routine research tasks in :term:`high-frequency trading`, with Python examples on crypto order book data. It suits developers who can code and want to see what day-to-day analysis looks like.

Our summary: the article starts with :term:`price impact`, the cost of pushing an order through the :term:`order book`, and compares stored snapshots with a feed of individual changes. It then turns to delay. In cloud-hosted crypto markets the network is slow and variable, so the author sees more value in server location and connection quality than in shaving microseconds from code. Later parts look at how often passive orders at different distances would be filled, and at why trades lose money. A fill that looks bad on its own may still be useful if it cheaply removes unwanted inventory. Heavy parameter optimisation is discouraged.

In a simplified simulation, a trader with 1 millisecond of computing delay still beats one with 0.01 milliseconds about 48.5% of the time, because network noise dominates. This assumes normally distributed delays, which the author admits is unrealistic. Charts reused from earlier arbitrage work show large hypothetical monthly returns, peaking around 60%, but this article does not test them against realistic execution.

Our reading: the impact model is only a demonstration. Its estimate for a large order is lower than the measured cost of a smaller one from the same snapshot, so it needs proper calibration. Details of exchange hosting regions date from 2024 and may have changed.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, September 21, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/hft-research-for-dummies>`__.

Researching HFT Strategies
--------------------------

An essay on how to run research with :term:`high-frequency trading` data, where files are huge, slow and messy. It is for researchers and developers building strategies on tick data, and is about working method rather than a specific signal.

Our summary: speed of iteration is the main asset. The author prefers a few weeks of recent data to several years, because market conditions at this time scale change quickly and strong effects show up in small samples. Logs should be easy to reach, split by type and kept to a sensible size. Data should be collected and cleaned before a project needs it. Three kinds of analysis get most attention: markouts, which track the price before and after a fill; a tool for replaying the market around one moment; and grouping past trades by their characteristics to find what loses money.

The author also argues that some questions can only be answered in live trading. Simulating :term:`limit orders <Limit order>` is hard, because other traders react to your quotes. Researchers should therefore be able to test small changes themselves and should watch the strategy trade.

Evidence is anecdotal, drawn from the author's work at trading firms, and there are no performance figures. Quoted speed gains for data tools are not benchmarked. Our reading: the preference for short samples fits mechanical, very short-term effects. It would raise the risk of :term:`overfitting` in slower strategies.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, July 1, 2025. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/researching-hft-strategies>`__.

Ultimate Crypto Latency Guide
-----------------------------

A catalogue of twelve techniques for cutting latency, the delay between a market event and your response, on crypto exchanges. It is for developers of arbitrage and :term:`market making` systems who already have reasonably fast code.

Our summary: the common theme is that cloud-hosted exchanges are uneven. Two connections to the same feed can differ, and different feeds report the same event at different times. The techniques therefore use redundancy, choose the quickest route, and infer the current price from whichever message arrives first. Private messages about your own fills and public trade messages often arrive before order book updates, so they can reveal a price change early. Others concern the way orders are sent, changed and cancelled. The author stresses rare slow moments over average speed, because that is when most money is won or lost.

Evidence is limited to the author's experience. One example mentions a gain of about 10% from a different connection type on an unnamed exchange. There are no benchmarks or trading results, and exchange details may change without notice.

Some methods send many duplicate requests, rely on quirks in how an exchange handles orders, or place small orders mainly to gain information. The author notes that exchanges can restrict or suspend accounts for poor order-to-trade ratios. They consider the small information orders legal, but we would not rely on that. Check exchange terms and local market abuse rules first.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, February 8, 2026. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/ultimate-crypto-latency-guide>`__.

More Advanced Latency Tricks!
-----------------------------

A short follow-up to the author's crypto latency guide, adding six more ideas for reducing delay. It is for developers already running :term:`high-frequency trading` systems, as most of the ideas make sense only after the basics are in place.

Our summary: the ideas fall into two groups. The first is about finding the fastest route. Accounts, protocol versions and data feeds that should be equivalent can perform differently, so a system should measure them and switch when it pays. The second is about doing less work when markets are busiest. Bursts of trades slow down the trader's own computer as well as the network, so the newest information should be handled first and unnecessary message processing avoided. The author is open about the drawbacks, which include more capital spread over accounts, fragile code and heavy use of request limits.

The only figures concern an undocumented Binance futures data feed. The author says it updates roughly every 30 milliseconds, against 100 milliseconds for the fastest documented one. No tests or trading results are shown, and the claim that none of the tricks had been published before cannot be checked from the article.

Undocumented features can change or disappear without warning. Our reading: using several accounts, undocumented feeds or very frequent requests may breach an exchange's terms, so confirm what is allowed first.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, April 26, 2026. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/more-advanced-latency-tricks>`__.

Analysing Real Fills
--------------------

A short data article on what happens after a passive order is filled. The author ran a simple quoting algorithm on 50 heavily traded Binance futures markets for about four days and collected roughly 35,000 fills. It is useful for anyone deciding between :term:`maker orders <Maker order>` and :term:`taker orders <Taker order>`.

Our summary: the main measure is the markout, the gain or loss on a fill compared with the mid price a little later. Most of the loss to better-informed traders has already happened when the fill arrives, so reacting afterwards helps little. Markouts are similar for tight and wide markets. A wider spread therefore leaves more room to profit, which favours passive execution in less liquid markets. The author finds no clear pattern by hour of day.

The average markout is about -1.1 :term:`basis points <Basis point>` after five seconds and barely changes up to one minute. Quotes placed further from the best price did better, at about -0.42 and -0.23 basis points. Those groups hold only 247 and 774 fills, against about 35,000 at the best price. Median waiting time was 67.6 seconds from the first quote, or 27.3 seconds from the order that was filled, with a long tail.

The sample covers four days on one exchange with one system, and the article does not discuss fees. The waiting-time charts appear to use far fewer fills than the headline sample. Our reading: the results are a useful reference point, not a general rule.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, May 27, 2026. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/analysing-real-fills>`__.

HFT Alpha Research 101
----------------------

A method article on finding short-term :term:`alpha signals <Alpha signal>`, over horizons from about one second to fifteen minutes. It is for quantitative researchers and includes some Python. The author's later series on high-frequency signals uses the same workflow.

Our summary: the main problem is not finding a signal but knowing whether it is new and how long it lasts. Return targets are built so that each horizon is measured separately, and use mid prices so that trades bouncing between bid and ask do not look like reversals. Known strong effects are placed in a small factor model, similar in spirit to a :term:`Barra factor model`. New ideas are then tested only on the returns the model cannot explain, a step called :term:`residualisation`. Simple position rules keep tests fast enough to try many ideas. For forecasting, a plain linear model serves as the benchmark that more complex models must beat.

The author reports that tree-based models usually win at five minutes and below, while linear models become the better choice from around fifteen minutes. No results are shown for this. Tests are deliberately run before costs, and the author says most of these signals are too weak to trade directly. They are mainly useful for adjusting a market maker's quotes. Our reading: testing many ideas quickly also raises the risk of false discoveries, so the final untouched validation sample matters.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, June 2, 2026. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/hft-alpha-research-101>`__.

The Overnight Drift
-------------------

Nina Boyarchenko (New York Fed), Lars C. Larsen and Paul Whelan (both Copenhagen Business School) study when, during the 24-hour trading day, S&P 500 futures earn their returns. The largest positive returns come between 2:00 and 3:00 a.m. New York time, as European markets open. That single hour averaged 3.7% a year between 1998 and 2020, against 5.9% for holding the contract around the clock. The authors call this the overnight drift. It was positive in 20 of the 23 years.

Our summary: the paper explains the pattern through the inventory risk carried by :term:`market makers <Market making>`. When investors sell heavily into the US close, market makers end the day holding contracts they do not want. Overnight trading is thin, so they often cannot pass this inventory on until European traders arrive, and they earn a price recovery for carrying the risk. The effect is lopsided: selling at the close is followed by a strong overnight rebound, while buying at the close is followed by a much weaker reversal. This is why the average drift is positive. The rebound is also larger when the VIX is high. As a test, the authors use the fact that Japan does not change its clocks for summer time, and find that the return pattern around the Tokyo open moves by an hour in New York time, as the explanation predicts. Scheduled macroeconomic news and earnings releases do not explain the drift.

For strategy development, the main lesson is that a statistically strong pattern can still be untradeable. The drift is worth about 1.5 :term:`basis points <Basis point>` a day, which is less than the cost of crossing the :term:`bid-ask spread <Bid-Ask Spread>` twice. Conditioning on :term:`order flow imbalance` at the previous close helps because it skips about half of the days and keeps the better ones. The authors also suggest that investors who must trade anyway can use the pattern to time their orders.

Data and code: the paper uses tick-by-tick trades and quotes for the CME e-mini S&P 500 contract (ES) from Refinitiv, supplemented with CME data, from January 1998 to December 2020. These are commercial datasets, and the paper does not link to any code. The simple hourly pattern can be checked with intraday ES bars, but the order flow signal needs trades matched to quotes.

Key metrics, annualised, for January 2004 to December 2020. Costs here mean the quoted bid-ask spread only, without commissions or market impact:

- Buy and hold: 8.95% return, :term:`Sharpe` ratio 0.42
- 2:00 to 3:00 every day: 3.75% and Sharpe 1.10 before costs, -0.59% and Sharpe -0.54 after costs
- 1:30 to 3:30 every day: 6.21% and Sharpe 1.30 before costs, 1.91% and Sharpe 0.26 after costs
- 1:30 to 3:30 only after net selling at the previous close: 6.07% and Sharpe 1.78 before costs, 4.04% and Sharpe 1.10 after costs

The last strategy turned $1 into about $1.9 after costs, less than buy and hold, but without large losses in downturns. The paper gives no maximum drawdown or win rate. Our reading: the profitable version was tested on the same data that revealed the pattern, so these figures should not be read as a forecast.

The pattern has since faded. In a July 2026 follow-up, `The Disappearing Overnight Drift <https://libertystreeteconomics.newyorkfed.org/2026/07/the-disappearing-overnight-drift/>`__, the same authors report that the 2:00 to 3:00 return averaged close to zero from 2021 to 2025, and that Nasdaq-100 and Dow futures show the same. They link this mainly to smaller order imbalances at the US close, whose spread has more than halved, while volatility and overnight liquidity changed little. Two exchange-traded funds launched in 2022 to capture overnight returns closed fourteen months later.

`Mentioned by AEY Capital in this discussion <https://x.com/AEY_Capital/status/2136008993466360127>`__. The post contrasts the 1.1 Sharpe ratio before costs with -0.5 after the spread. It then reports the author's own backtest of a longer hold in QQQ, from the evening to the European morning, assuming costs of 2 basis points. The average result was -0.7 basis points a night from 2007 to April 2018 and +3.6 since then. After a down day the figures were -1.0 and +6.4. The author concludes that the effect is real, but that what is left depends on the spread and on the year the backtest starts. The post does not mention the paper's order flow version, which stayed profitable after the spread, and it does not explain why the sample is split at April 2018. Its stronger recent result is for a much longer holding period, so it does not contradict the authors' finding that the 2:00 to 3:00 hour has faded.

First published in February 2020 and revised in August 2022. The final version appeared in The Review of Financial Studies in 2023.

`Read the paper <https://www.newyorkfed.org/research/staff_reports/sr917.html>`__.

Gotobi Strategy Explained
-------------------------

A short X post by Quantom (@thequantom_) on a calendar effect in the USD/JPY exchange rate. *Gotobi* is the Japanese name for dates divisible by five: the 5th, 10th, 15th, 20th, 25th and 30th. Japanese companies often settle payments on these days, so importers need to buy US dollars. Banks set their reference rate for the day at 9:55 a.m. Tokyo time, known as the Tokyo fix. The strategy buys USD/JPY at 3:00 a.m. Tokyo time and sells at 9:55. The post reports 60% winning trades on Gotobi days in 2018-2020, against 41% for the same trade on other days.

Our summary: the post does not name its source, but the figures match `Forex Trading Strategy That Might Be Executed Due to the Popularity of Gotobi Anomaly <https://arxiv.org/abs/2301.13204>`__ by Hiroki Bessho, Takanari Sugimoto and Tomoya Suzuki (2023). The paper explains the effect through one-sided demand. Banks know importers' dollar orders in advance and buy ahead of the fix, which pushes the rate up, while exporters have no matching custom of selling dollars on those days. The rate tends to fall back just after 9:55, so the authors also test a short position from 9:55 to noon, taken only if the morning trade was in profit at 9:00.

Key metrics from the paper, for Gotobi days in 2018-2020, after the :term:`bid-ask spread <Bid-Ask Spread>`:

- Buy at 3:00, sell at 9:55: 185 trades, 60% win rate, profit factor 1.46
- The same trade on non-Gotobi days: 185 trades, 41% win rate, profit factor 0.51
- Buy only if the 25-minute :term:`moving average <Moving average>` crosses above the 100-minute one between 2:30 and 3:00: 65 trades, 68% win rate, profit factor 2.62
- Long and short trades combined: 167 trades, 63% win rate, profit factor 2.60

The chart attached to the post shows a different :term:`backtest <Backtest>`: 2,329 long and short trades from 2018 to 2026, with a 53.2% win rate, a profit factor of 1.80 and a maximum drawdown of 4.6%. The post does not give its rules or say whether costs are included. There are only about 70 Gotobi dates a year, so this cannot be the simple one-trade-per-Gotobi-day strategy described in the text, and the chart should not be read as evidence for it.

Our reading: the paper's sample is small, and the rules were chosen and tested on the same three years, so the results need :term:`out-of-sample testing <Out-of-sample testing>`. The paper reports no Sharpe ratio or drawdown. The authors themselves treat the effect as an arbitrage opportunity that exists only while companies keep the payment custom.

By Quantom (`@thequantom_ <https://x.com/thequantom_>`__), December 24, 2026.

`Read the post <https://x.com/thequantom_/status/2136181599448260818>`__.

Printed Volume vs. Resting Liquidity on GRVT
--------------------------------------------

An X article by Klondike (@KlondikeFX) that measures how much of the reported trading volume on :term:`GRVT`, a :term:`perpetual future` exchange, a :term:`market maker <Market making>` could actually trade against. GRVT was reporting over $200 million a day across BTC, ETH, SOL, HYPE, XRP and DOGE, yet the author's test quotes at the best price got almost no fills. The article asks whether each reported trade removes resting orders from the public :term:`order book`, and concludes that the headline volume very likely overstates what the visible book offers.

Our summary: GRVT's trades fall into two groups that behave differently. Small trades mostly remove displayed :term:`liquidity`, as expected. Large trades make up 96.5% of the week's volume, but the book changes after them about as often as when nothing trades at all. They are also almost never split across several resting orders, and their direction is easy to predict from the running balance of earlier buys and sells. The author found the same balancing pattern on only one of the 11 other venues, SoDEX, where public account IDs show that a single pair of accounts generated 79% of BTC volume. The article says this shows what could produce the pattern, not that it is what happens on GRVT.

**Method**

1. **Book depletion.** For each trade at a single price, compare the quantity displayed just before it with the quantity 100 ms later. The level counts as depleted if it fell by at least 90% of what the trade should have removed.
2. **Quiet baseline.** Repeat the measurement at 81,109 similar moments without trades, because market makers cancel and refresh quotes all the time.
3. **Peer comparison.** Apply the same rule to Binance, Bybit and Lighter, with their feeds slowed to GRVT's 50 ms updates.
4. **Signed flow.** Add buys and subtract sells in dollars, and test whether a rolling balance predicts the side of the next large trade.

Large means at least about $80,000 for BTC, $15,000 for ETH and SOL, and $4,500 for HYPE, XRP and DOGE.

**Key metrics**

- **Depletion on GRVT**: 69.7% after small trades and 4.7% after large ones. For the 1,306 trades larger than the displayed quantity it was 5.1%, against 5.6% in quiet periods. The difference is not statistically significant.
- **Depletion after large trades elsewhere**: 93.6% on Lighter, 82.9% on Bybit and 81.6% on Binance.
- **Order splitting**: 0.2% of large GRVT trades filled against more than one order, compared with 72.5-87% on :term:`Hyperliquid`.
- **Direction**: the rolling balance predicted the side of the next large trade 90.8% of the time on days 4-7. Always guessing the opposite of the last side scored 81.2%.
- **Live test**: the author's quotes got no fills from 494 large trades at the quoted price, but 10 fills from 60 small ones (4 of 54 after excluding fills of exactly the author's own size).

For strategy development, the article is a useful template for checking a venue before quoting on it. Reported volume is a poor guide to expected fills. Count only the trades that remove displayed quantity, and confirm the result with small live orders. The same problem affects a :term:`backtest` that assumes a passive order fills whenever a trade prints at its price: on such a venue it would show fills that never happen. The predictable direction is not a trading signal, because the author found no consistent link between large GRVT trades and Binance price moves.

Our caveats:

- The order book evidence covers 12 hours on one day, 28 December 2026, and the trade data one week. The peer samples are shorter, at 2 to 5 hours.
- Public data does not show who traded. The author states that it cannot establish whether accounts are related or whether the exchange is involved, so the article is not proof of wash trading.
- Other explanations are only partly tested. Liquidity that is not shown in the public book, or orders replaced within 50 ms, could also leave the display unchanged. The author argues against fast replacement using the peer feeds, and only 5 of 46,231 large trades were flagged as retail price improvement orders. However, 9.8% of the 12-hour volume traded inside the spread.
- Small-trade results differ by market. Depletion was only 14% for DOGE and 22% for XRP, which the author attributes to tiny repeated trades and an imprecise size cutoff.
- The author publishes no code or data, and we have not reproduced the figures. We found no response from GRVT in the article.

By Klondike (`@KlondikeFX <https://x.com/KlondikeFX>`__), December 30, 2026.

`Read the article <https://x.com/KlondikeFX/status/2138271409654600112>`__.

Settlement Risk and Execution Structure in DEX–CEX Arbitrage
------------------------------------------------------------

This working paper compares four ways to trade a gap between a :term:`decentralised exchange <Decentralised exchange>` and another venue. It follows the cash flows for a spot transfer, a spot purchase hedged with a short perpetual, a borrowed-token short covered after transfer, and a cross-chain DEX trade.

The cash flows depend on which prices are fixed before settlement and how collateral is held. A short perpetual reduces directional exposure, but basis changes, :term:`funding <Funding rate>` and venue-specific margin can determine the outcome. The proposed replay uses executable quotes and account constraints to track net proceeds, tail losses and the time before capital can be reused.

In the hypothetical spot example, buying 10,000 tokens at $1 and selling after settlement at $1.03 produces $235 after $65 in costs. If the executable sell price falls to $1.005, the same trade loses $15. The paper gives formulas and a proposed test design. Empirical validation would require synchronised order books and on-chain liquidity, deposit and bridge status, borrow terms and account-level margin data.

By 贤二 (Xian’er, @dominolu), December 2026. The heading is an English translation.

`Read the paper <https://github.com/dominolu/quant-research/blob/main/strategies/STR-004/report.md>`__
