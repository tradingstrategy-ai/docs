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
