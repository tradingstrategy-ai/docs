Liquidity provision
~~~~~~~~~~~~~~~~~~~

How to become a :term:`liquidity provider` (:term:`market maker`) on :term:`CLMM` and :term:`AMM` :term:`DEXes <DEX>`.

See :doc:`papers <./papers>` for more advanced learning material.

Tools
=====

Revert Finance
--------------

A tool website to watch Uniswap 3 LP positions.

`View website <https://revert.finance/>`__.

Papers
======

What Drives Liquidity on Decentralized Exchanges? Evidence from the Uniswap Protocol
------------------------------------------------------------------------------------

We empirically study liquidity and market depth on decentralized exchanges (DEXs), identifying factors at the blockchain, token pair, and pool levels that predict future effective spreads for fixed trade sizes on Uniswap v3 pools. Introducing the v2 counterfactual spread metric, a novel criterion that assesses the degree of liquidity concentration in pools using the ``concentrated liquidity'' mechanism, we decompose the effect of each factor on market depth into two channels: total value locked (TVL) and concentration. We further explore how external liquidity from competing DEXs and fillers with private inventory on DEX aggregators influence market depth. We find, for moderately-sized swaps, that (i) gas prices, returns, and volatility affect spreads primarily through concentration, (ii) internalization of swaps by private liquidity sources affects spreads primarily through TVL, and (iii) fee revenue, markout, and DEX competition affect spreads through both channels.

`Read the paper <https://arxiv.org/abs/2410.19107>`__

Providing Liquidity in Uniswap V3
---------------------------------

One of the largest :term:`DEX` :term:`Uniswap` released their version v3 in 2021 and introduced
the concept of concentrated liquidity. Now liquidity providers in Uniswap v3
need to choose a range in which they want to provide liquidity. We built a
robust and precise backtester based on the original Uniswap v3 smart contract
and used it to test eleven different strategies for liquidity providers. We analyzed
those strategies on the USDC-ETH pool with 0.05% transaction fee. We found
strategies that performed really well when Ethereum was going up, but most of
these strategies did not perform so well when Ethereum was going down. We
also analyzed the delta of liquidity provision strategies.

`Read the paper <https://pub.tik.ee.ethz.ch/students/2021-HS/BA-2021-21.pdf>`__

Opportunity Costs and Profitability: Insights into LP Behavior
--------------------------------------------------------------

Analysis on which :term:`liquidity providers <liquidity provider>` are profitable on :term:`Uniswap` v3.

`Read the post <https://medium.com/zelos-research/opportunity-costs-and-profitability-insights-into-lp-behavior-953933f65d19>`__

Backtesting Framework for Concentrated Liquidity Market Makers on Uniswap V3 Decentralized Exchange
---------------------------------------------------------------------------------------------------

Decentralized finance (DeFi) has revolutionized the financial landscape, with protocols like Uniswap
offering innovative automated market-making mechanisms. This article explores the development of
a backtesting framework specifically tailored for concentrated liquidity market makers (CLMM). The
focus is on leveraging the liquidity distribution approximated using a parametric model, to estimate
the rewards within liquidity pools. The article details the design, implementation, and insights derived
from this novel approach to backtesting within the context of Uniswap V3. The developed backtester
was successfully utilized to assess reward levels across several pools using historical data from 2023
(pools Uniswap v3 for pairs of altcoins, stablecoins and USDC/ETH with different fee levels). Moreover,
the error in modeling the level of rewards for the period under review for each pool was less than 1%.
This demonstrated the effectiveness of the backtester in quantifying liquidity pool rewards and its
potential in estimating LP’s revenues as part of the pool rewards, as focus of our next research. The
backtester serves as a tool to simulate trading strategies and liquidity provision scenarios, providing a
quantitative assessment of potential returns for liquidity providers (LP). By incorporating statistical
tools to mirror CLMM pool liquidity dynamics, this framework can be further leveraged for strategy
enhancement and risk evaluation for LPs operating within decentralized exchanges.

`Read the paper <https://arxiv.org/pdf/2410.09983>`__

Earning Yield on Bitcoin via Leveraged WBTC/cbBTC Liquidity Provision on Fluid
-----------------------------------------------------------------------------

In this X thread, letsgetonchain walks through what they argue may be one of the best risk-adjusted yields available on Bitcoin: roughly 16% trailing 30-day APY (and more than 11% realized over the trailing year) earned by providing WBTC ↔ cbBTC liquidity on the Fluid DEX. The strategy is a leveraged "looping" position built from Fluid's smart-collateral and smart-debt primitives: the trader supplies a WBTC/cbBTC collateral position and borrows a WBTC/cbBTC debt position against it, recycling the borrow back into more collateral to lever up the underlying liquidity-provision exposure. Because BTC borrow demand on Fluid is low, the spread between supply and borrow APY is only about −0.20%, and a trading-fee APY of roughly 0.1% on the pair offsets most of that bleed — the trader earns fees on both the collateral and the debt legs.

The core yield comes from DEX trading fees, which have averaged about 0.7% APY on the WBTC ↔ cbBTC pair over the past twelve months; leverage (the thread's trade calculator shows around 18.3x producing a net ~15% APY) multiplies that thin fee stream into a double-digit return. The author argues the risk profile is unusually benign for a leveraged position: both WBTC and cbBTC are marked at 1 BTC by the oracle, so a temporary secondary-market depeg between the two wrapped-BTC tokens never touches the oracle input and cannot by itself force a liquidation. The one genuine risk is a spike in BTC borrow rates on Fluid — which happened in February 2026 when smart debt concentrated into cbBTC and spiked its utilization — but tighter borrow caps have since made a repeat less likely. Entry and exit costs, normally a major drag on high-turnover looping strategies where the amount swapped is large relative to the equity supplied, are near zero here because the LP shares are borrowed in the pool's prevailing ratio, which makes short holding periods feasible.

The thread closes on the capital-efficiency argument for Fluid's design: supplying the same WBTC/cbBTC pair on Uniswap yields under 2% APY, and although Uniswap holds more than $25m of BTC TVL in these pools versus Fluid's under $10m, Fluid generated more than half of the previous day's WBTC ↔ cbBTC volume on Ethereum — evidence that smart-collateral/smart-debt leverage lets much less capital do far more market-making work. Throughout, the author points to the analytics tool Creddit (@credditxyz) for analyzing the sustainability of these looping strategies, inspecting the oracle setup, and simulating entry/exit costs for a given loop.

Posted as a thread by letsgetonchain (@letsgetonchain, whose bio reads "everything onchain capital markets"). One reply from @litocoen jokes, "ffs you just made me deposit now you re diluting my yield," underscoring the thread's remark that only limited spare capacity remains in the strategy.

`Read the thread <https://x.com/letsgetonchain/status/2072659542194688441>`__

Optimal Size in Market Making under State-Dependent Hawkes Process
------------------------------------------------------------------

This paper models executed volume in market making as an average order size times an exponential demand function times a Prony-series multiplier in quote depth, market-order count and state-dependent Hawkes (sdHawkes) intensity. On MSFT limit-order-book data, the authors report that the selected calibration achieves higher terminal utility than a baseline while respecting the inventory bound, in retrospective evaluations conditional on realised order-flow paths.

On a one-second grid, count bins and queue imbalance give twelve event types and five states, for 1452 sdHawkes parameters. Cancellations are omitted. Two Prony terms per side give 16 coefficients, which CMA-ES tunes as policy parameters by maximising the initial value of a backward recursion across training days, under a hard bound of 10,000 shares.

The central caveat is in Section 3.1. On the evaluation day the recursion is solved again on that day's path, so "this policy incorporates order-flow observations subsequent to each decision time", and the experiment evaluates the size parameters "retrospectively, conditional on the observed daily path". The authors offer no further justification and no causal variant, and Sections 5.5 and 6 quote "out-of-sample" values without repeating the caveat. Our reading: out-of-sample applies only to the frozen parameters, and the dollar figures do not measure what a live policy would earn. Intensity inputs do use only records strictly before each grid time (Section 4.4).

The authors flag sensitivity to local optima. CMA-ES first sampled a feasible candidate at generation 6 and its best value stayed there. The headline policy Sopt uses parameters trained without the hard bound, then evaluated under it with a no-post action that went unused. Our reading: the choice between Sopt and the bound-trained Sretr rests on the single evaluation day.

**Data and code.** LOBSTER-format, millisecond-stamped MSFT messages with ten book levels, November 3-7, 2014, 09:30-16:00: approximately 5.4×10^6 messages and 117,000 one-second intervals. November 3-6 is training and November 7 is evaluation. The paper links no code repository, so reproduction needs the data and a reimplementation.

**Key metrics.** The paper reports daily dollar values and inventories for one stock and one evaluation day, plus in-sample values. There is no annualised return, Sharpe ratio, drawdown or win rate. Every November 7 figure is conditional on that day's realised path.

- Sopt on November 7, 2014 (penalty 0.05, bound 10,000 shares): $119,707/day, peak absolute inventory 9,988 shares, terminal inventory -16.5 shares.

- Sretr: $10,460/day, peak 9,992 shares, terminal +7.5 shares. Trivial multiplier S0 (f ≡ 1): $8,559/day, peak 9,944 shares, terminal -12.4 shares.

- Sopt uplift as stated by the authors: 11.4× over Sretr and 14.0× over S0.

- Inventory-blind baselines: fixed quote N1 at -$24,712,461, ending at +222,627 shares, and myopic greedy N2 at -$20,250,905, ending at -201,894 shares. Both breach the bound.

- Intraday cumulative reward: Sopt $100,277 against N2 $103,512, with the value gap attributed to inventory at the close.

- In-sample value: $7,462.80/day against $4,338.39/day for f ≡ 1 under the same bound, a factor of 1.72.

- Soft penalty at 0.01, 0.05, 0.10 under the bound: training value $7,462.80 to $7,462.41, evaluation value $10,516.24 to $10,443.89, with identical coefficients.

- Sopt action mix in active seconds: L+ = 2 in 47.8%, L+ = 1 in 40.7%, L- = 1 in 59.1%, L- = 2 in 36.9%.

- sdHawkes fit: largest self-excitation ratio 0.42 (buy N = 0, neutral state), at most 0.02 for active bins, decay rates from 0.15 to 2.62 per second.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2114605183736967665>`__, who says the authors acknowledge in Section 3.1 that the dynamic program uses the entire realised order-flow path of the evaluation day, including information arriving after each decision, and calls this look-ahead bias. Section 3.1 confirms the mechanism and calls the experiment retrospective, without using that term.

By Jonathan Chávez Casillas and Li Gan.

`Read the paper <https://arxiv.org/abs/2610.31903>`__

HFT for Dummies, Part 1: Basic Intro to Algo-Trading
----------------------------------------------------

Tristan opens a planned 11-part X series on building a low-latency market maker for crypto perpetual futures. The strategy is a delta-neutral, reference-price market maker: stream Binance market data as the fair-price reference, quote a bid and an ask around it on another venue, and hedge inventory. The example venue is Bullet. The author reports $6K PnL in 30 days on $10K of capital over $158M+ of volume, with the strategy built together with Claude as an LLM "quant". These are unaudited, self-reported figures.

Our summary: this first post sets out the economics and the engineering targets rather than code. The edge per fill is under half a basis point per dollar traded, so profit comes from volume. The main risk is adverse selection: if the reference market moves and your quotes are slow to update, takers pick off the stale prices. The stated goal is under 10 ms from tick to order sent, under 1 ms as a stretch target, with a focus on cutting jitter, because the slowest orders lose the most PnL. Bullet's 100 ms speed bump on takers is presented as a buffer that lets small market makers compete with professional HFT firms. The planned agenda moves from "saving seconds" (a simple Rust market maker, telemetry and Amdahl's law, AWS colocation) through "saving millis" (websockets instead of polling, order execution, API rate limits, Linux CPU pinning and IRQ tuning) to "saving micros" (hot-path profiling in Rust, last-mile AWS networking, DeFi nonce quirks). An architecture diagram maps the tick-to-trade loop: Binance websocket, parse, fair price (reference mid or microprice), strategy with inventory skew, non-blocking executor, venue order websocket, and fill acknowledgements feeding inventory state back into the quotes.

The author's development timeline is a useful reality check. A basic harness and venue integrations took days, a semi-competitive version took weeks, and tuning it to proper profitability took months. The author expects one-person quant shops on on-chain venues such as Hyperliquid to become a significant trend as market data and connectivity become open to everyone.

By `Tristan <https://x.com/Tristan0x>`__.

`Read the post <https://x.com/Tristan0x/status/2115509914768687299>`__

From Avellaneda-Stoikov to GLFT: Market Making Models and Regime Switching for HIP-3 Stock Perps
------------------------------------------------------------------------------------------------

路克 (Luke, @0xLUKE777crypt) writes a short Traditional Chinese X post, also readable through X's English auto-translation, that walks through the standard optimal market making models and then argues that the opening for crypto market makers is regime-aware quoting on Hyperliquid HIP-3 stock perpetuals. The post has no title; the one used here is descriptive.

Our summary: the post starts with Avellaneda–Stoikov (2008). The market maker quotes around an inventory-adjusted *reservation price* rather than the mid. The more inventory, volatility and time remaining, the further that price is skewed to shed inventory. The spread is set by risk aversion together with a fill probability that decays exponentially with distance from the mid. The author identifies two reasons the model breaks on crypto: it needs a terminal time T that a 24/7 market does not have, and it puts no cap on inventory, so a one-sided market can run the bot over. The Guéant–Lehalle–Fernandez-Tapia (GLFT, 2013) model fixes both, with inventory bounds and an asymptotic solution as time goes to infinity, so quotes depend only on current inventory. That suits perpetuals, and the parameters can be calibrated: fit fill intensity A and decay k from trade data, then add volatility and risk aversion to get the quote width and skew for every inventory level. Both models still assume a random-walk mid and ignore adverse selection. The Cartea–Jaimungal line of work adds short-term alpha, skewing quotes on order flow imbalance and microprice as well as inventory. Beyond that come Hawkes processes for self-exciting trade arrivals and reinforcement learning.

The practical argument is about HIP-3 equity perps such as SNDK on trade.xyz. During US market hours the oracle tracks the external stock price; outside them it switches to the perp's own order book. The same contract therefore changes regime twice a week, and GLFT parameters (k, volatility) calibrated on weekdays stop working at weekends. The author proposes three adjustments. On weekdays, use the external price as an alpha signal to skew quotes, since the perp chases it. At weekends, when the external signal disappears and fill intensity drops, raise risk aversion and tighten the inventory cap. Around earnings and other gap events, switch parameters ahead of time. The claim is that whoever builds regime switching into a market making model first can earn spreads in these thin books that others cannot. The post cites the `hftbacktest documentation <https://hftbacktest.readthedocs.io/en/latest/>`__ and a `quant67 market making write-up <https://quant67.com/post/quant/25-market-making/25-market-making.html>`__ as sources. It is a conceptual overview with no backtest or PnL figures.

Mentioned by `cryppi <https://x.com/cryppimagic>`__ in `this discussion <https://x.com/cryppimagic/status/2120054913736815033>`__, a list of the best X accounts on HFT, market making and arbitrage, which describes it as part one of "literally a whole series on getting into market making".

By `路克 (0xLUKE777crypt) <https://x.com/0xLUKE777crypt>`__.

`Read the post <https://x.com/0xLUKE777crypt/status/2115621807562821745>`__

Reconstructing the Lighter Liquidity Provider Strategy
------------------------------------------------------

An X article by filo of Quote that reverse-engineers the quoting rules of the Lighter Liquidity Provider (LLP), the public market making vault behind most of the order book depth on the Lighter perpetual DEX. Lighter publishes every LLP fill, every resting order with its owner, and the vault's positions and PnL. The authors recorded this data for 7.7 days in November 2026, together with Binance futures prices, and asked whether the strategy is simple enough to write down and simulate. They find it is.

Our summary: LLP does not recentre its quotes around a fair price like a textbook market maker. It keeps one to four stacked layers of fixed grids per market. Each layer has a fixed dollar size at evenly spaced price levels, for example $666,667 every 2 bps on Bitcoin, more than 70 levels deep. When the anchor price crosses the next grid point, LLP adds a level at the inner edge and drops the deepest one, and every other order stays where it is. For Bitcoin, Ether, Solana and gold the anchor is Binance futures. LLP moves a few hundred milliseconds after Binance, and Lighter's own mid then follows LLP. Equity, index and FX markets track an outside feed. On weekends, when spot gold is shut, LLP nearly stops repricing gold. Inventory control does not change the grid sizes. It shows instead in small touch quotes near the mid, in how far the inner level sits from the mid, and in how much of each ladder is displayed. Arbitrage flow leaves the vault holding offsetting pairs, such as SPY against the S&P 500 perpetual at −0.99 correlation. Written as a short list of rules (step, dollar size, level count and inner offset per layer), the model placed 83% of 1.9 million out-of-sample resting orders within one tick: 96% on BTC/ETH/SOL and 66% on single stocks. The main gap is an occasional "regrid" whose trigger the authors could not identify.

On fills, LLP bought and sold about 6.7 bps from the mid and kept 2.0 bps after five minutes. Weekday fills kept 2.5–3.2 bps, against under 1 bp at weekends and on Thanksgiving. Liquidations, 83% of which landed on LLP's resting levels, were its most profitable flow at about 15 bps. Its own aggressive orders, 4.6% of volume and apparently for inventory control, lost about 5 bps. The vault still lost about $47k over the sample week, because price moves on its $11–15M inventory outweighed the edge on its fills. Since its January 2025 launch it has made $25.6M of cumulative perp trading profit. That includes a $19.9M loss on the 11 October 2025 liquidation cascade, after which it reached a new high in November 2026. Monthly volume has fallen from $118B to $1–3B, while profit per dollar traded rose from 0.3 to 2.7 bps.

Mentioned by `filo <https://x.com/petitfilo>`__ in `this discussion <https://x.com/petitfilo/status/2128888128282796293>`__, who calls LLP "one of the greatest experiments in DeFi" and notes that the strategy is fully replicable.

By `filo (petitfilo) <https://x.com/petitfilo>`__, Quote.

`Read the article <https://x.com/petitfilo/status/2128888128282796293>`__

Testing a BTC Market-Making Ladder on Lighter
---------------------------------------------

Bannedsleeping describes testing a BTC quoting bot on Lighter, modelled on the behaviour of account 744430, which the author identifies as a large market maker on the venue. A short video shows the bot's quotes around the price on Lighter.

The bot uses a ladder of 15 price levels spaced 0.5 :term:`bps <Basis point>` apart. The author says it backs away by 2 bps when the price moves on Binance. This makes the external price move part of the bot's quote adjustment.

The test ran for about two minutes before the author exhausted the quota. The bot used more than 1,000 quota units per minute and earned back about one unit per $2 traded. At those rates it would take roughly $2,000 or more in executed volume per minute just to replenish the quota as quickly as the bot consumed it. The post describes a constraint on testing the quoting logic.

By Bannedsleeping (@bannedsleepingX), December 6, 2026.

`Read the post <https://x.com/bannedsleepingX/status/2129655365780541708>`__.

Why Market Makers Pay to Get Flat (Even When Inventory Risk Doesn't Exist)
--------------------------------------------------------------------------

An X Article by Rexy (@TrexOpAf) arguing that a :term:`market maker <Market making>` should pay to reduce inventory even when price risk is ignored entirely. The usual reason for skewing quotes against inventory is fear of the price moving against the position. The author shows that a market maker who only maximises expected profit, with no price risk at all, should still accept a smaller edge or a small loss to get flatter. The reason is that hitting the position limit switches off one side of the quotes and so half of the business.

Our summary: the argument builds on a standard result about random walks. For a fair coin walk between two walls at distances H and T, the expected number of steps before hitting either wall is H × T. A circular dinner-table puzzle, credited to @evan_semet, is used as a warm-up. The market maker holds inventory P with a position limit of ±N and earns a half-spread E on every fill. If order flow is random, inventory is such a walk, so the expected number of orders before hitting a limit is (N − P)(N + P) = N² − P². Cutting inventory from P to P − 1 adds 2P − 1 expected orders before the limit. At the limit, half of incoming orders are turned away, so the long-run average profit per order is E × 2N / (2N + 1) rather than E. Each order filled away from the limit therefore earns a bonus of E / (2N + 1) over that average. Multiplying the two gives the indifference edge: it is worth paying up to e = (2P − 1) × E / (2N + 1) to shed one unit. The worked example with N = 2 and E = $1 has five equally likely inventory states and an average of $0.80 per order. By our arithmetic, with N = 10 and E = $1, the value of shedding one unit rises from about $0.05 at P = 1 to about $0.90 at P = 10. The key results are that inventory has an opportunity cost as well as a volatility cost, and that the urgency to get flat grows linearly with inventory. The article ends with how adverse selection changes the picture. Widen the base spread so uninformed flow pays for informed flow. Skew harder against inventory, because a large position is itself a sign that fair value has moved. Pull or widen quotes when one-sided flow or fast moves on other venues signal toxic flow. For practitioners, this gives a simple, intuitive reason for inventory skew that complements Avellaneda-Stoikov-style risk-aversion models, and a closed-form rule that is easy to put in a quoting engine. Caveats: the model assumes balanced, random order flow of one unit per trade and a fixed spread. The author describes the piece as their own study notes, not the work of a professional market maker.

By Rexy (`@TrexOpAf <https://x.com/TrexOpAf>`__).

`Read the article <https://x.com/TrexOpAf/status/2132103114883052009>`__.

Market Making and Informed Trading: Leakage of Information and Adverse Selection
--------------------------------------------------------------------------------

Álvaro Cartea, Adrien Mathieu and Leandro Sánchez-Betancourt (Oxford-Man Institute of Quantitative Finance, University of Oxford) model the equilibrium between an informed trader and a monopolist :term:`market maker <Market making>` who cannot tell informed orders apart from those of price-sensitive uninformed traders. The informed trader knows the drift of the asset's fundamental value (the signal) and responds optimally to the quotes. The market maker anticipates that response when she sets her quotes and decides how much to pay to observe the signal. Without the signal, she reduces adverse selection costs by skewing her quotes against her inventory. When she uses the signal, her quotes leak it to the informed trader. The leak can sharpen his estimate and raise her adverse selection costs. In some cases the cost of the leak exceeds the benefit of better-informed quotes, so she prefers not to use the signal.

Our summary: the market maker posts quotes that are linear in her inventory and, if she buys it, in the signal. The informed trader's optimal trading speeds solve a system of forward-backward stochastic differential equations, which the authors solve numerically with neural networks. This is a Stackelberg game: the market maker leads and the informed trader follows. The value of information is measured as the shadow price of the signal, the most the market maker would pay to observe it. Main findings from the numerical results: the shadow price rises as the signal becomes more informative about future prices, and falls with higher inventory penalties for either side. Without the signal, a more informative signal hurts the market maker even though she widens her spreads, because wider spreads also drive away uninformed flow. Inventory skew, usually justified by inventory risk as in Avellaneda-Stoikov, also deters informed trading. Because the informed trader's own trades move the market maker's inventory, the skew moves the quotes against him. So inventory skew is an imperfect substitute for the signal, and the optimal inventory skew is smaller when the market maker has the signal. With inventory penalties, the half-spread and the inventory skew become close substitutes. When the informed trader observes only a noisy version of the signal, he can extract the market maker's view from her quotes and combine it with his own. The noisier his own view, the more he gains from her quotes and the less she is willing to pay for the signal. If he has no private information at all, the shadow price of the signal is zero even when she could observe it perfectly. For practitioners, the takeaways are qualitative. Skewing on inventory already provides some protection against informed flow. Quoting on a private alpha signal reveals it to anyone who watches the quotes, which can cost more than it earns. Caveats from the authors: the market maker is a monopolist, she does not learn the signal from prices or order flow, and her strategies are linear with constant coefficients.

Data and code: none. This is a theoretical model in continuous time. The numerical results use arbitrary benchmark parameters (for example T = 1, price volatility 1, signal volatility 5, mean reversion 0.3) and neural-network solutions of the equilibrium equations. No code is released.

Key metrics: no trading performance figures. Results are shadow prices and optimal quoting coefficients in model units, reported in tables across inventory penalties and signal noise levels.

Mentioned by `Alon Turing (@chaumian) <https://x.com/chaumian>`__ in `this discussion <https://x.com/chaumian/status/2132447985954926795>`__, who shared the paper without comment.

By Álvaro Cartea, Adrien Mathieu and Leandro Sánchez-Betancourt.

`Read the paper <https://arxiv.org/abs/2612.18365>`__

Composite Market Making on Lighter RWA with Databento US Equities NVDA
----------------------------------------------------------------------

A NautilusTrader tutorial on running its shipped ``CompositeMarketMaker`` strategy live on the Lighter perpetual DEX. The strategy quotes Lighter's NVDA :term:`perpetual <Perpetual future>`, a :term:`real-world asset <RWA>` market that trades around the clock. It uses Databento's US equities feed for Nvidia shares as an outside price signal. A single Rust node connects both venues, and a Python version of the example uses the same Rust strategy.

Our summary: the strategy places one post-only bid and one post-only ask around the Lighter mid price, then shifts both by the same amount. The shift is ``signal_skew_factor × residual − inventory_skew_factor × net position``, where the residual is the percentage move of the Databento mid from a baseline. By default the baseline is the first valid mid seen after startup. The residual therefore measures how far Nvidia has moved since the bot started, not the gap between the share price and the Lighter perpetual. The example uses a half-spread of 25 :term:`bps <Basis point>`, an order size of 0.05 NVDA and a position limit of 0.20. With Lighter at $207, the half-spread is $0.5175. A 30 bps rise in the signal moves both quotes up by $0.165, and a long position of 0.05 moves them down by $0.10. Signal ticks do not trigger orders on their own. On the next Lighter quote, the bot cancels and requotes if it has no open orders, or if the Lighter mid or the signal's price impact has moved by at least 5 bps.

The tutorial is about wiring and quoting mechanics, not profitability. It reports no PnL, fill or backtest results, and its charts use deterministic replay data rather than live fills. The main risk it points out is the trading session. Lighter trades continuously, but the equity signal follows US market hours, and the shipped strategy has no session gate or check for a stale signal. The authors advise adding one before production use, for example cancelling all orders when the signal is more than 30 seconds old or the cash session closes. They also suggest a fair-value variant that anchors quotes directly on the Databento mid. The code defaults to the Lighter testnet, but also to ``DRY_RUN = false``, so it submits orders unless this is changed. Running it needs a Databento API key with live access to the ``EQUS.MINI`` dataset. The page belongs to the nightly documentation, so details may change.

By `NautilusTrader <https://nautilustrader.io/>`__ (Nautech Systems), first published in June 2026.

`Read the tutorial <https://nautilustrader.io/docs/nightly/tutorials/lighter_rwa_composite_mm/>`__.

Levering to the tits - dead simple alpha
----------------------------------------

A paid look back at a simple strategy that the author says worked in 2021 and 2022: :term:`market making <Market making>` between two stablecoins with a lot of :term:`leverage <Leverage>`. It is a good introduction to how a slow, mechanical :term:`order book <Order book>` behaves.

Our summary: a market maker earns the gap between buying and selling prices. In stablecoin pairs, the smallest permitted price step keeps this gap wider than it would naturally be. Traders cannot offer a better price, so they compete by waiting in the queue. Returns therefore pay for patience and risk more than for forecasting skill. As more capital arrives, queues become longer and returns fall. The article also discusses how the distribution of orders can hint at the next price, and why the coins held should match the coins borrowed.

The author's example is BUSD/USDT on Binance. They estimate about 8 :term:`basis points <Basis point>` a day, or 29.2% a year without compounding, and more than 200% with leverage. These are illustrative calculations and recollections; no backtest or trading record is shown. By August 2023 the author put the basic return at about 10%, which prime broker borrowing costs would mostly absorb.

The strategy earns small amounts most of the time, but a stablecoin losing its :term:`peg <Depeg>` can cause a sudden large loss, and leverage increases it. Exchange failure is another risk. Actual returns depend on queue position and on fills that arrive just before the price moves against the trader. Fees, loan rates and the example pair all reflect 2023 conditions and should be checked again before use.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, August 13, 2023. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/levering-to-the-tits-dead-simple>`__.

Finding Fair Value [CODE INSIDE]
--------------------------------

This article explains :term:`fair value <Fair value>`, the price a :term:`market maker <Market making>` quotes around. It covers spot, futures and options, with most of the space given to options and Python code. It is for developers starting in market making, and it is useful background for the author's later four-part series on options market making.

Our summary: fair value does not come from a mysterious new model. It starts from the market's own price, which is then adjusted by the maker's forecasts. For spot and futures, the author says the :term:`mid price <Mid Price>` is a good enough start in nearly all cases. Weighting it by :term:`order book <Order book>` size is a later refinement. Options need a smooth volatility surface that keeps prices consistent across strikes and expiries. The article fits one to Bitcoin options with the public SVI model, then introduces the older Orc Wing model, whose parameters are easier for a trader to adjust by hand.

The edge comes from the next step: using simple regressions to learn how the curve, or a price on a smaller exchange, should move when something else changes. A maker that adjusts faster or more accurately than others avoids always being one step behind.

The article shows fitted curves and surfaces, but no measure of fit quality, forecast accuracy or profit. Spread, inventory skew and quote size are named as separate problems and left out. Claims about which models large firms use rest on the author's word. Our reading: the note about removing out-of-the-money options during data preparation looks like a slip, because the author's later article keeps them and drops the in-the-money ones.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, March 10, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/finding-fair-value-code-inside>`__.

Market Making For Dummies
-------------------------

An introduction to :term:`market making`, the business of quoting both a buy and a sell price and earning the difference. It is written for traders coming from arbitrage or statistical trading, and draws mainly on crypto exchanges. One short Python example is included.

Our summary: the author ranks edge first, spreads second and risk third. Edge means estimating :term:`fair value` well and reacting quickly. On a smaller exchange, much of that estimate comes from larger venues, because their prices tend to move first. Spreads can be steered towards a target share of volume, which is a less noisy guide than profit. Complex inventory models get little praise: correlations that look like hedges can fail exactly when informed traders are on the other side. The article also explains why market makers sometimes take liquidity, how small price improvements win priority, why exchange rebates act like a floor under the spread, and which kinds of delay hurt most.

The author suggests that smaller tokens and unusual venues suit newcomers better than Bitcoin and Ether on major exchanges, but warns of token collapses and insider selling. They put about half of adverse selection costs, meaning losses to better-informed traders, down to cross-exchange arbitrage. No data supports that figure, and there is no :term:`backtest` or profit record. Our reading: treat it as practitioner opinion from 2024. Comments on exchange fees and competition may have dated.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, August 26, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/market-making-for-dummies-code-inside>`__.

Professional Options Market Making & Taking [CODE INCLUDED]
-----------------------------------------------------------

This is the first of four articles on :term:`options <Options>` :term:`market making <Market making>`. It covers pricing: how professional firms fit a volatility curve and trade around it. Part two studies how trades move the curve, part three builds a live pricing service, and part four adds spreads, sizing and risk limits. It suits Python developers who already know basic option terms. An earlier article by the author, Finding Fair Value, is useful background.

Our summary: an exchange lists too many options to model each one separately. A volatility curve solves this by describing :term:`implied volatility <Volatility>` across all strikes with a few parameters, such as overall level, skew (the tilt between puts and calls) and convexity (how expensive the extremes are). The article fits a simple academic model, SSVI, and the older Orc Wing model to Bitcoin options on Deribit. It also shows how to penalise curves that would allow riskless arbitrage. The trading idea is to forecast the parameters instead of individual prices. A maker quotes around its own curve and builds inventory where it disagrees with the market. A taker looks for the largest pricing gaps while keeping net risk small.

On one snapshot, the Wing curve visibly follows market quotes better than SSVI. The author also sees :term:`mean reversion <Mean reversion>` in the skew and convexity parameters. That evidence is a visual reading of about two days of data for a single expiry, and the author says the sample is too short to model. They add that some spikes may only reflect missing quotes. There is no backtest, cost estimate or profit figure. Fits also become harder close to expiry.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, January 26, 2025. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/professional-options-market-making>`__.

Options MM Part 2 - Options Trade Impact Modelling [CODE INSIDE]
----------------------------------------------------------------

This is the second of four articles on :term:`options <Options>` :term:`market making <Market making>`. It asks how a single trade should change the price of every other option on the same curve. It builds on the data and curve fitting from part one. Part three then moves curve pricing to a live system, and part four covers spreads, sizing and risk. It is for researchers who are comfortable with Python and regression.

Our summary: after a trade there is a short delay before all quotes adjust. A market maker that waits for others to react will be left with stale prices. The article compares fitted curve parameters shortly before and after each trade, then regresses the changes on the direction and size of the trade. It also separates in-the-money from out-of-the-money trades. The wider lesson is that copying the market is not enough: a maker needs its own view of where the curve will go next.

The sample is about 3,500 trades in one Bitcoin expiry on Deribit over roughly three days. Changes in skew and in the parameter the author treats as convexity are strongly linked, with an R-squared of 0.652. The other two links between parameters are weak, at 0.121 and 0.100. Buys slightly raise overall :term:`volatility <Volatility>` and sells slightly lower it, but the author calls the trade effects weak and wants more data. The results are in-sample, with no profit or cost test. Our reading: the strongest link may partly come from how the curve is fitted, because in the published code that parameter shifts the curve sideways and can offset skew. The introduction also proposes the Wing model, but the analysis uses the simpler SSVI model.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, March 1, 2025. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/options-mm-part-2-options-trade-impact>`__.

Live Options Market Making Quoter (OMM Pt.3)
--------------------------------------------

This is the third of four articles on :term:`options <Options>` :term:`market making <Market making>`. It turns the curve fitting from part one into a program that runs on live Deribit data for Bitcoin and Ether options. Part two covers how trades move the curve, and part four covers the spreads, skews and sizes that this version leaves out. It is aimed at developers. Most of the article is a full Rust code listing that calls Python for the optimisation.

Our summary: the author splits a trading system into two parts. A pricing server receives the :term:`market data feed <Market data feed>` and works out :term:`fair values <Fair value>`. A separate trading server sends orders. This article builds only the first part. It collects quotes for each expiry, waits until enough strikes have data, and then refits a Wing model volatility curve at regular intervals. Reusing the research code in the live system saves rewriting it, and the author considers the speed acceptable because the numerical library underneath is compiled.

The article shows sample output, but gives no latency measurements, fills or profit figures. The author is clear that this is not a complete market maker. Order execution, portfolio and risk management, data quality checks and connection handling are all missing, and they describe these as the harder part. Our reading: the published code fits the exchange's own mark volatilities and prints the fitted curve, so it does not yet produce independent bid and ask quotes or react to individual trades. Treat it as a learning base, not production software.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, May 21, 2025. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/live-options-market-making-quoter>`__.

Advanced Market Making
----------------------

A follow-up to the author's beginner guide to :term:`market making`. It walks through the parts of a working quoting system and is aimed at developers who already know the basics and want to know which parts drive profit.

Our summary: short-term profit depends mostly on :term:`fair value`, then spreads, then skew, which means shifting quotes to attract or shed inventory. A forecast should be judged on the moments when orders are filled, since fills are not random and often arrive when the forecast is wrong. Skew is presented as a defence against informed traders loading the market maker with bad inventory, so it should be stronger on venues with informed flow and gentler on retail venues. Larger firms also lean their quotes towards slower signals, using cheap execution to profit from ideas too weak to pay normal trading costs. Quoting on a small exchange around a leading exchange's price is described as a form of arbitrage done entirely with :term:`maker orders <Maker order>`.

The article also covers reward programmes, choosing which markets to quote, and how large traders avoid revealing their positions. Rules on order placement and disclosure differ by venue and country, and misleading orders can be illegal.

Numbers in the text are worked examples or rules of thumb, such as rewards sometimes reaching ten times trading profit. The author gives no performance data, and says their idea of success here is closer to a small exchange than to Binance.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, August 2, 2025. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/advanced-market-making>`__.

Advanced Options Market Making
------------------------------

This is the fourth article in a series on :term:`options <Options>` :term:`market making <Market making>`. Part one fits a volatility curve, part two models how trades move it, and part three runs the pricing live. This part explains how to turn a :term:`fair value <Fair value>` into actual quotes. It is mostly conceptual, with no code, and suits readers who already understand the Greeks (measures of option risk).

Our summary: a quote is fair value, plus a skew to manage inventory, plus a spread to pay for risk. Each risk in the book contributes to the skew and the spread. The author prefers to size quotes so that each option offers a similar total expected edge, within limits. Wider quotes then become smaller, and tighter quotes become larger. Spreads should grow with size, but less than proportionally, because larger positions take longer to unwind. Beyond the usual Greeks, the article lists limits on items such as concentration in one strike, expiry or price region.

The article also explains why multi-leg trades are often cheaper through a private quote request: the dealer prices the net risk instead of each leg. For illiquid options it compares hedging with an index against hedging with correlated assets, and warns that informed traders can exploit makers who trust correlations too much. When quoting on several exchanges, margin does not offset between venues, so a balanced book can still suffer a :term:`liquidation <Liquidation>` on one of them.

The advice draws on the author's experience. No data, backtest or performance figures are given. Comments on which crypto venues are liquid date from November 2025.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, November 18, 2025. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/advanced-options-market-making>`__.

Market-Making Bot Fully Exposed: Polymarket Bitcoin and Ethereum Strike Ladders
-------------------------------------------------------------------------------

A Chinese-language X post by 财经老王 (@linda6248130564) from 27 December 2026 on a reverse-engineered :term:`market making <Market making>` bot. The bot trades Polymarket's Bitcoin and Ethereum price markets, such as "Bitcoin above $88,000 on this date". The post says it made $247,900 after fees in 23 months, with 22 of them profitable, and credits most of the profit to very cheap contracts. It warns that copying the published logic does not guarantee a profit, because unsold inventory and sharp price moves can consume it. X's automatic translation calls these "daily futures", which is wrong: they are yes/no contracts that pay $1 or nothing.

The two attached images are in English. They are a strategy specification and a replication guide first posted by `Matys (@herman_m8) <https://x.com/herman_m8/status/2136137635621896343>`__ on 24 December, whom the Chinese post does not name. An `earlier thread by Matys <https://x.com/herman_m8/status/2136030476871581718>`__ has a third page with more detail. The quoting rules are Matys's reconstruction from public trades, not the operator's code.

**Strategy logic**

1. **List the ladder.** Each day has many markets on the same coin at different strike prices. The bot trades 14,667 markets across 2,119 such ladders.
2. **Price each strike.** Yes is valued as a digital :term:`option <Options>`: the probability N(d2) that the price ends above the strike, given the spot price, recent volatility and time left.
3. **Bid on both sides.** The bot bids for Yes and for No around that value. One of the two always pays $1, so an equal number of each bought for 99 cents in total earns 1 cent wherever Bitcoin goes.
4. **Manage inventory.** The guide suggests shifting both quotes against the current position (Avellaneda-Stoikov), pulling quotes when spot moves more than 0.3% in 60 seconds, and risking at most 1% of the bankroll per strike. These settings are suggestions, not observed behaviour.
5. **Repeat in small size.** The median position is $184, over 585,866 fills.

**What the images show**

- **Profit**: $276,849 from trading, minus $58,634 in fees, plus $29,635 in rebates and rewards, gives $247,851 to 22 December 2026.
- **By entry price**: contracts bought under 5 cents cost $118,000 and made $499,500. Contracts bought at 95 cents or more cost $14.0 million and lost $284,800. In between, the result was close to zero. The $499,500 is profit, not money returned as the Chinese post puts it.
- **By pair cost**: the bot held both sides in 9,215 markets at a median cost of 99.2 cents. Pairs under $1 made $174,500. The 3,523 pairs that cost $1 or more lost $77,300.
- **Losses**: the only losing month was June 2026 (-$6,700). The :term:`maximum drawdown <Maximum Drawdown>` was $21,100, in one day, on 19-20 August 2026. The largest loss on a single position was only $3,309.

Our summary: "buy both sides for less than $1" explains less than half of the profit.

- **One-sided markets matter more.** Matys's tables add up to about $202,600 of position profit, of which markets with both sides held made $97,200. By subtraction, about $105,400 came from the 5,452 markets where only one side was filled. Those are directional positions, not a locked spread.
- **Cheap contracts are not a strategy on their own.** They are often the other half of an expensive position. In the worked example, Yes bought at 94.75 cents lost $2,413 while No bought at 0.22 cents made $3,079. Prices that far apart suggest the two sides were filled at different times, as Bitcoin moved towards the strike.
- **Many cheap contracts were probably sold early.** 44.7% of them were profitable, far more than a price under 5 cents implies if they were all held to the end.
- **The main danger is a fast move.** Quicker traders hit the stale quotes. All strikes depend on the same coin, so many small positions can lose together, which fits a $21,100 daily loss when no single position lost more than $3,309.

**Checked against public data**

We compared the claims with Polymarket's public data for `the wallet <https://polymarket.com/@0xdb5>`__ on 28 December 2026. The profit after fees ($250,600 by then), the 22 profitable months, the June loss and the August drawdown all match. The breakdowns by entry price and pair cost are Matys's, and we did not recompute them. Two points need correcting or adding:

- **The "$63.0M volume" counts contracts, not dollars.** The dollar volume is about $36.5 million, so the bot kept about 0.69 cents per dollar traded, not 0.39.
- **The profit is recent.** All of 2025 made about $35,500, while November and December 2026 made about $73,000, or 29% of the total.

**Comments**

- 0x moss (@Y00_Y71) argues that strategies which win every month often just postpone tail risk, and asks about the losing month and the drawdown. `黄东尼 (@donnywongbtc) <https://x.com/donnywongbtc/status/2137118843403153698>`__ also finds the losses more interesting than the gains. The second image answers the question of size: the August loss was about 13% of the profit made up to then.
- One reply calls the post fake without giving a reason. The wallet and its totals are real.
- Under Matys's thread, Jacob (@_Aletheion) asks what happens if the bot skips the 95-cent side and keeps only the cheap one. We saw no answer, and the images do not test it.
- EagleVision (@EagleVisions) asks how the bot survives a crash or a rally without pullbacks. The images offer only the suggested quote-pulling rule.

Our caveats:

- The bot's capital is not disclosed, so there is no percentage return or :term:`Sharpe` ratio, and the drawdown cannot be compared with the money at risk.
- The guide recommends :term:`maker orders <Maker order>` only, but the bot paid $58,600 in fees that the guide says only :term:`takers <Taker order>` pay. The real bot therefore crosses the spread at times, and a maker-only copy is a different strategy.
- The N(d2) formula fits "above" markets. "Reach" and "dip" markets pay if the price touches a level at any time, which is more likely than ending beyond it, so they need a different formula.
- One wallet with a good record was picked after the fact, and the edge depends on speed and queue position that the images do not measure.
- The author's replies under the post include referral links to Polymarket and other trading services, marked as paid partnerships.

By 财经老王 (`@linda6248130564 <https://x.com/linda6248130564>`__). Original analysis by Matys (`@herman_m8 <https://x.com/herman_m8>`__).

`Read the post <https://x.com/linda6248130564/status/2137107475614843233>`__.

30 Days of Market Making
------------------------

An X article by gm (@greedymaximizer) on a first profitable month of :term:`market making <Market making>`, after several earlier attempts that only lost money. The author shares the results, the average profit per fill over time, and the lessons learned. The article does not name the exchange or the market. It links to three learning resources, whose advice is summarised below.

**Results**, 15 November to 17 December 2026:

- Profit of about $5,500 after fees, from starting equity of about $2,500
- $56 million of volume in about 127,000 fills, which is about 1 :term:`basis point <Basis point>` of profit per dollar traded
- 28 of 33 days positive, with a :term:`maximum drawdown <Maximum Drawdown>` of 2.8%
- :term:`Sharpe` ratio of about 14, which the author calls "pointless"

The article also shows *markouts*: the profit on a fill if the position is valued at the market price some time later. For 100,000 :term:`maker <Maker order>` fills, the average after fees was +2.08 basis points at the moment of the fill, +0.84 after one second, and about +1.0 from five seconds to five minutes. The early drop is *adverse selection*: the price tends to move against a market maker just after a fill, because better-informed traders choose when to trade.

**The author's lessons**

1. **Build a simulator first.** It should roughly match live fills and conditions on the exchange. The author calls this the most useful step, because otherwise ideas can only be tested with real money.
2. **Track your own orders and positions.** Waiting for the exchange to confirm open orders and balances is too slow, so the bot must keep its own record, including orders still in flight.
3. **Keep pricing simple.** Take the price from a venue that leads price discovery and quote around it.
4. **Do not expect signals to fix execution.** :term:`Order book imbalance` had an :term:`information coefficient <Information coefficient (IC)>` of +0.14 over one second in the author's test, but better price prediction does not necessarily improve fills. Keeping a good place in the order queue matters as much.

Our summary: the markout chart is the most useful part. More than half of the initial 2.08 basis points is gone within a second, and what remains is the whole business. The numbers are consistent: 0.99 basis points on $49.8 million of maker volume is about $4,900, close to the reported profit. They also show how thin the margin is. One more basis point of fees or adverse selection would have removed nearly all of the profit.

**Advice from the linked resources**

*Jeff Yan, founder of Hyperliquid*, in a `2023 interview on Flirting with Models <https://youtu.be/HqCksxcX49w>`__. Times refer to the video:

- **Choose making or taking by the work you prefer** (from 5:52). Making depends more on infrastructure, taking more on statistical models. A taker may trade once a day and still do well. A maker that is slow 1% of the time can lose what it earned in the other 99%.
- **Expect markouts to fall** (from 8:00). A maker's profit is highest at the moment of the fill and then decays. The aim is that it does not decay below zero, which is the shape of gm's chart.
- **Look at the raw data** (from 10:02). Record everything the exchange sends, look for outliers, and learn what each timestamp means. One exchange once swapped the price and size fields in its feed.
- **Use the most liquid venue as the :term:`fair value <Fair value>`, with care** (from 14:19). It is a good first approximation, but prices can separate when, for example, one exchange stops withdrawals and the gap can no longer be arbitraged.
- **Work on the weakest part** (from 18:29). Results behave like a product of infrastructure and model quality, not a sum, so improving the smallest factor helps most.
- **Start at either extreme** (from 20:38). Choose the largest exchange, or a small one that big firms ignore. Mid-sized venues have similar competition, less volume and fewer retail orders. Getting something small to work live teaches the whole process.
- **Start with simple protection against manipulation** (from 30:12). His team first lost up to a day's profit in a minute to manipulated prices. Their first fix was a rule that switched the strategy off after a specific pattern of losses.

*Annanay Kapila, founder of the exchange QFEX and formerly of Flow Traders and Tower Research*, in the lecture `Greed Makes Markets <https://youtu.be/iqEFMb1aKNU>`__:

- **Know what you are paid for** (from 25:09). Buyers and sellers arrive at different times. The market maker holds the risk in between and earns the spread for it.
- **Price, edge and fill rate trade off** (from 28:00). Edge is the distance between your quote and fair value. A wider quote earns more per trade but fills less often.
- **Queue position matters** (from 29:08). Most exchanges fill the earliest order at a price first. Joining a long queue means fewer fills, while being first at a new price level earns priority but risks being wrong about fair value.
- **You trade most when you are wrong** (from 30:06). Arbitrageurs hit quotes based on a bad fair value, so the average fill is worse than the average quote.
- **Size by confidence** (from 41:34). Quote more where fair value is well known, as in a busy market with a deep :term:`order book <Order book>`, and less in a thin one.

*yenwod*, in `How to HFT <https://x.com/yenwod_/status/2119896129794126320>`__, which gm recommends reading first. It is covered in more detail in :doc:`algorithmic-trading`:

- Log every message, and make a replay of the log reproduce the live decisions exactly.
- Separate state tracking, the desired quotes, and the code that reconciles the two.
- Sort fills into good and bad, and study what happened around each.
- Calibrate the simulator against real sessions, including random latency.
- Do signal research last. A short-term price predictor is unlikely to make money alone, but it can improve fills.

**Where the sources agree and differ**: gm, Jeff Yan and yenwod all advise beginners to get infrastructure and execution right before working on clever prediction. Kapila's lecture gives more weight to prediction: it says that trading firms compete by building a very good fair value model. For the starting price, gm and Jeff Yan use a leading venue, while the lecture uses the mid-price as a first estimate. gm and yenwod both recommend a simulator matched to live trading.

Our caveats:

- One month is a short record, and the author says that it "somehow" started working. Earlier attempts lost money, and no figures are given for them.
- The profit cannot be assumed to scale. It came from a very small account, and both daily volume and profit growth slowed in December.
- The chart shows almost no volume at weekends and on 26 November, which was Thanksgiving. This suggests a market tied to US trading hours, or a bot that was switched off on those days. The article does not explain it, so the results may not carry over to a market that trades around the clock.
- The article gives no code, quoting rules, leverage or inventory limits, and we have not verified the figures.
- Both video speakers run exchanges that benefit from more market makers. The interview dates from 2023, so its comments on specific venues may be out of date. We worked from the automatic captions.

By gm (`@greedymaximizer <https://x.com/greedymaximizer>`__), January 1, 2027.

`Read the article <https://x.com/greedymaximizer/status/2138791249557753988>`__.
