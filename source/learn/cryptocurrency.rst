.. meta::
   :description: Research papers and posts on cryptocurrency asset pricing, market dynamics, and crypto-specific investment strategies.

Cryptocurrency
~~~~~~~~~~~~~~

Cryptocurrency markets exhibit distinctive properties that set them apart from traditional financial markets: extreme volatility, 24/7 trading without circuit breakers, rapid market microstructure evolution, fragmentation across exchanges, and a participant base that mixes retail, institutional, and algorithmic traders. Understanding these properties is essential for building strategies that are grounded in the actual mechanics of crypto markets rather than naive applications of equity or futures frameworks.

The research here covers foundational crypto asset pricing — how crypto risk factors are structured, what drives cross-sectional return differences, and how systemic risk propagates across the ecosystem. Topics include the empirical distribution of crypto returns, low-volatility anomalies, factor models tailored to crypto, cryptocurrency contagion dynamics, and the practical implications for institutional investors entering the space.

Related topics include :doc:`DeFi & AMMs <./defi-amm>` for on-chain market mechanics, :doc:`Carry Trade <./carry-trade>` for funding rate strategies, :doc:`Momentum <./momentum>` for crypto momentum strategies, and :doc:`Order Flow <./order-flow>` for microstructure-driven approaches.

For complete worked examples of trading strategies and individual factors, see :doc:`Strategy Examples <./strategy-examples>` and :doc:`Factor Examples <./factor-examples>`.

An Investor's Guide to Crypto
------------------------------

We provide practical insights for investors seeking exposure to the growing cryptocurrency space. Today, crypto is much more than just bitcoin, which historically dominated the space but accounted for just a 21% share of total crypto trading volume in 2021. We discuss a wide variety of tokens, highlighting both their functionality and their investment properties. We critically compare popular valuation methods. We contrast buy-and-hold investing with more active styles. We only deem return data from 2017 representative, but the use of intraday data boosts statistical power. Underlying crypto performance has been notoriously volatile, but volatility-targeting methods are effective at controlling risk, and trend-following strategies have performed well. Crypto assets display a low correlation with traditional risky assets in normal times, but the correlation also rises in the left tail of these risky assets. Finally, we detail important custody and regulatory considerations for institutional investors.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4124576>`__.

Low-volatility strategies for highly liquid cryptocurrencies
------------------------------------------------------------

Managing extreme price fluctuations in cryptocurrency markets are of central importance for investors in this market segment. Using a sample of highly liquid cryptocurrencies from January 2017 to June 2021, this paper proposes a dynamic investment strategy that selects cryptocurrencies based on their historical volatility and is complemented by a simple stop-loss rule. Our results reveal that investing in highly concentrated low volatility cryptocurrency portfolios with six to twelve months volatility look-back and holding period generate statistically significant excess returns. By including a simple stop-loss rule, the downside risk of cryptocurrency portfolios is reduced markedly, and the Sharpe ratios are improved significantly.

`Read the paper <https://www.sciencedirect.com/science/article/pii/S1544612321004116>`__.

Cryptocurrencies: Stylized Facts and Risk Based Momentum Investing
-------------------------------------------------------------------

The motivation of this research is in two folds, to understand the distributional characteristics of cryptocurrencies by means of stylized facts, and also to assess the feasibility of risk based and trend following approaches to investing in this asset class. Cryptocurrencies are more of a recent phenomenon, unlike the traditional asset classes. This poses an explicit constraint on the availability of longer history and also reliability of investment performance. Acknowledging such constraint, I focus my analysis based on the few years of data that is available.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4666898>`__.

Cryptocurrency trading: A systematic mapping study
--------------------------------------------------

A comprehensive literature review mapping the academic research on cryptocurrency trading strategies. The survey covers technical analysis approaches, machine learning methods, market microstructure studies, and quantitative strategies, providing a structured overview of the state of crypto trading research.

`Read the paper <https://doi.org/10.1016/j.jjimei.2024.100240>`__

Optimal Allocation to Cryptocurrencies in Diversified Portfolios
----------------------------------------------------------------

This paper applies four quantitative methods for optimal allocation to Bitcoin and Ether within alternative and balanced portfolios. Using roll-forward historical simulations, all four allocation methods produce a persistent positive allocation to Bitcoin and Ether with a median allocation of about 2.7%, emphasizing the diversification benefits of cryptocurrencies as an asset class.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4217841>`__

Risks and Returns of Cryptocurrency
-------------------------------------

Yukun Liu and Aleh Tsyvinski (Review of Financial Studies, 2021) provide one of the foundational asset-pricing treatments of major cryptocurrencies. Studying Bitcoin, Ripple, and Ethereum, they show that crypto returns are largely distinct from stocks, currencies, and precious metals, and are better explained by crypto-native drivers such as user adoption, network activity, investor attention, and trend effects.

Our summary: this paper is the bridge between "crypto as a weird asset" and "crypto as an asset class that deserves its own factor language." The most important takeaway is not merely that crypto is different, but that the relevant predictors are different in a systematic way. That makes this paper foundational for any crypto momentum or factor research stack: it says you should not expect stock-market factors to do most of the explanatory work.

Key metrics: the paper reports a strong time-series momentum effect in major cryptocurrencies and finds that investor-attention proxies significantly forecast future returns, while exposures to most common stock, currency, commodity, and macro factors are weak or absent.

`Read the paper <https://academic.oup.com/rfs/article/34/6/2689/5912024>`__

Common Risk Factors in Cryptocurrency
--------------------------------------

This paper develops a three-factor model for cryptocurrency returns — market, size, and momentum factors — analogous to the Fama-French model in equities. The factor model explains a substantial portion of the cross-section of crypto returns and provides a framework for evaluating whether trading strategies generate genuine alpha or simply load on common factors.

`Read the paper <https://doi.org/10.3386/w25882>`__

A Factor Model for Cryptocurrency Returns
------------------------------------------

Daniele Bianchi and Mykola Babiak develop a latent-factor model for cryptocurrency returns using Instrumented Principal Component Analysis (IPCA). Rather than relying only on a small set of hand-crafted observable factors, the model extracts latent risk drivers from a large cross-section of cryptocurrency pairs while allowing factor loadings to vary with observable characteristics such as liquidity, size, reversal, and downside risk.

Our summary: this paper is the natural next step after the early crypto factor literature. Whereas Liu-Tsyvinski-Wu establish that crypto has its own factor structure, Bianchi and Babiak ask whether a more flexible latent-factor model can describe that structure better than fixed observable factors. The answer is yes: crypto returns appear to have a richer, time-varying risk architecture than simple bottom-up factor portfolios can capture.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3996160>`__

ASRI: An Aggregated Systemic Risk Index for Cryptocurrency Markets
------------------------------------------------------------------

This paper develops a systemic risk framework for cryptocurrency markets that simultaneously identifies high-risk periods and characterizes the market regime. The ASRI (Aggregated Systemic Risk Index) combines multiple risk indicators to provide an early warning system for periods of elevated contagion risk in crypto ecosystems.

`Read the paper <https://arxiv.org/abs/2602.03874>`__

Crypto Contagion
-----------------

This paper examines how the introduction of Bitcoin ETFs affected the diversification properties of crypto assets within traditional portfolios. The authors find that ETF introduction inverted the diversification relationship — crypto assets became more correlated with equities — demonstrating that institutional adoption changed the fundamental risk characteristics of the asset class.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5630550>`__

The Low-Volatility Factor in Cryptocurrency Asset Selection
------------------------------------------------------------

Research Article #25 from Trading Research Hub. Studies the low volatility factor in cryptocurrency markets. The study examines whether selecting lower-volatility cryptocurrencies produces better risk-adjusted returns than investing in higher-volatility alternatives, as documented in traditional equity markets.

The article provides a factor-based analysis of crypto assets sorted by volatility, testing whether the low volatility premium documented in academic finance literature extends to digital assets. The practical implications for portfolio construction and asset selection in crypto are explored through systematic backtesting.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-25-low-volatility>`__.

Perpetual Contracts Without Spot Markets: A Hidden Delisting Risk
-----------------------------------------------------------------

A cautionary analysis of a recurring pattern in crypto derivatives markets where tokens get listed on Binance with perpetual contracts but no spot market. Without spot trading, there is no natural price discovery — no real supply and demand anchoring the mark price. When funding rates spike negative, systematic strategies flag these as funding rate arbitrage opportunities, but the apparent yield is a trap.

The post describes how, within days or weeks, Binance announces a vote-to-delist, the token dumps sharply, and funding yield gets wiped out by drawdowns that no amount of price-based risk management could have anticipated. The tokens that blow up share a common fingerprint: perp without spot on the listing venue, thin liquidity, and single-exchange dependency. The author advocates for automated screening to filter out these structurally compromised tokens before they enter any trading pipeline.

By Margin Syndicate.

`Read the post <https://www.linkedin.com/posts/a-token-gets-listed-on-binance-with-a-perpetual-share-7427034487001083904-Ky2t/>`__.

Bitcoin Price Formation and Signed Order Flow
----------------------------------------------

Bitcoin prices are strongly shaped by who is aggressively buying and selling — 60% of the variation in its daily returns can be explained by signed order flow. Unlike stocks, which have multiple price anchors beyond trade imbalances, Bitcoin's order flow explains substantially more variance. In this respect, Bitcoin resembles currencies more than equities.

The analysis, using Binance futures data, replicates prior research that found signed flow previously explained 85% of Bitcoin's variability. While order flow's explanatory power has decreased over time, it remains significant at 60% on average, with shorter timeframes revealing ranges from 40% to 80%.

Mentioned by `Lev (@LeafiestParapet) <https://x.com/LeafiestParapet/status/2032226896834863165>`__ in a discussion about Bitcoin's flow-driven price dynamics.

By Lev.

`Read the thread <https://twitter-thread.com/t/2032226896834863165>`__

Optimal Buy-and-Hold Asset Allocation: A Multi-Horizon Drawdown-Constrained Approach
--------------------------------------------------------------------------------------

Yanshu Wang and Luna Wang (Peking University) investigate optimal buy-and-hold portfolio allocation using drawdown-constrained optimization across multiple investment horizons of 5, 10, 20, and 30 years. Using historical ETF data from 1996 to 2026, the paper discovers a remarkably consistent "40/40/20" framework — 40% growth equities, 40% gold, and 20% Bitcoin — that maximizes risk-adjusted returns across all tested time horizons.

Our summary: the paper's main contribution is not the specific weights but the framework: drawdown-constrained optimization consistently lands on assets with genuinely different regime characteristics rather than piling into a single low-volatility bucket. The stability of the 40/40/20 split across horizons from 5 to 30 years is the surprising result.

Key metrics: optimized portfolios deliver Sharpe ratios 2-6x higher than conventional benchmarks. The optimal maximum drawdown constraint converges to -36% to -38% across all horizon lengths.

Mentioned by Ivan Blanco in `this discussion <https://www.linkedin.com/posts/ivanblancosanchez_new-research-ideas-a-drawdown-aware-allocation-share-7451962707194535936-5mQl>`__.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6279178>`__

Shannon's Demon on Shitters: Volatility Harvesting on Crypto Perps
------------------------------------------------------------------

Margin Syndicate describes an execution structure built around constant-mix rebalancing — the mechanism behind Shannon's demon — run at derivatives leverage on netted margin across the crypto altcoin universe. The core position is constant-gross and two-legged, holding both a long and a short simultaneously and rebalancing back to a target ratio at every price threshold. Each rebalance banks the winning leg's profit and reloads it, so the source of return is oscillation rather than direction: at leverage on margin, volatility itself becomes the revenue line. The stated philosophy is explicitly non-predictive — the same structure is run in three configurations, and which configuration applies is a reaction to the current regime, not a forecast of the next one.

The three books share one structure and differ only in the target ratio. **The neutral book (50/50, zero tilt)** is applied to the bulk of alts that are "printing random walks" — violent and directionless. Rather than treating that chop as untradeable noise, it is treated as inventory: a balanced book carries near-zero directional exposure and harvests the oscillation, paid by movement and agnostic to destination. The one binding condition is regime — chop pays, sustained trend charges — so these positions are audited on clip rate (rebalance frequency), not P&L, and a name that stops wiggling and starts trending is removed from the book. **The signal book (tilted ratios, e.g. 60/40)** is used where the desk holds an actual timeframe-based directional view. The tilt *is* the position (conviction sizes it), while the rebalancing wraps a volatility harvest around it and maintains the ratio through any path — with no averaging down and no scheduled adding to a losing thesis. Direction comes from the trader; maintenance comes from the machine. **The depressed-asset book (modest long tilt)** targets names the market has left for dead: cycle lows, crowded shorts, and negative funding that pays the long side to wait. The thesis is asymmetry — remaining downside on something already down 90% is arithmetically small while the upside on a positioning unwind is not — without predicting which specific names recover. The harvest plus the funding carry cover the cost of patience, and the whole thing is sized as one correlated basket with hard exit rules. The summary framing: three books, one structure, different ratios; hold balanced harvesters, tilt only on confirmation, and get paid to wait where the crowd is paying — and when the regime changes, the ratios change.

By Margin Syndicate.

`Read the blog post <https://www.linkedin.com/posts/shannons-demon-on-shitters-weve-spent-share-7481639070234882048-9tlm/>`__.

Systematic BTC Options Report: Performance Model and Forward Projections
------------------------------------------------------------------------

A six-page report from Margin Syndicate documenting a performance model and forward Monte Carlo projection for their systematic BTC options strategy. The system executes systematic short-volatility strategies on BTC options via Deribit — short strangles, iron condors, bear call spreads, bull put spreads, jade lizards, and calendar spreads — selected dynamically from market-regime signals including IV rank, 25-delta skew, gamma exposure (GEX), and proprietary options-flow analysis. Positions are sized at roughly 1.2% capital per trade, delta-hedged via perpetual futures to maintain portfolio delta-neutrality, and run on 5-minute cycles with continuous position monitoring, assignment detection, and orphan recovery. The report is explicit that it contains a modeled track record (parameters observed from live production logs, extrapolated over a two-month window) plus forward Monte Carlo projections, and that neither section represents audited live trading returns.

The modeled parameters are disclosed up front: $50,000 initial capital on Deribit (BTC-settled), 7–21 day target DTE, adaptive IV-rank threshold, observed theta of about $167/day, current DVOL of 81.5%, a maker win rate of 81.73%, and 25-delta skew of +10.1%. Headline figures cited from the model and simulation are a Sharpe ratio of 5.83, a maximum drawdown of -1.33%, and a six-month median projected return of +13%, built from a 10,000-path simulation using fat-tail dynamics (Student-t, df=5) and volatility clustering. The report frames itself as a full methodology disclosure "built for transparency," and repeatedly cautions that past modeled or projected performance is not indicative of future results.

By Margin Syndicate.

`Read the report <https://www.linkedin.com/posts/marginsyndicate_systematic-btc-options-report-activity-7427047791161430018-BtoP>`__.

January 2026 Syndicate API Report: Performance Reporting Update
---------------------------------------------------------------

A three-page investor performance report from Margin Syndicate Limited covering January 2026, when the system traded only half the month due to constrained liquidity and elevated volatility — conditions in which their "Sigma hedging" system dynamically adjusted exposure to control drawdowns. January delivered +12.3%. The report doubles as an announcement that the desk is transitioning its primary performance reporting to Quant.Space, an institutional-grade third-party analytics platform, to align with standardised, independently verifiable risk-adjusted metrics rather than the compound-return methodology used in its earlier Allo reports.

The verified metrics (Quant.Space, reporting period 27 November 2024 to 30 January 2026, ~14 months) are: cumulative return 454.0%, CAGR 329.1%, Sharpe 1.88, Sortino 2.81, Calmar 7.38, maximum drawdown -44.6%, and annualised volatility 113.1%. Trailing returns are +12.3% MTD, +32.1% three-month, and +104.8% six-month, with a best month of +44.1% and worst of -11.2%; execution quality shows a 90.22% exit-maker rate across 221,929 total trades. The narrative emphasises the Calmar ratio as the headline — strong returns without blow-up risk — and includes a methodology note explaining that historical Allo figures used (mathematically correct) compound returns for continuity, while CAGR is presented as the standardised figure for cross-strategy benchmarking.

By Margin Syndicate.

`Read the report <https://www.linkedin.com/posts/marginsyndicate_january-2026-syndicate-api-report-activity-7423618633160880128-ycSl>`__.

Update on the Majors: Moving Grid Capital Off BTC and ETH
---------------------------------------------------------

Steven Paterson (Margin Syndicate) explains a structural, regime-driven reallocation: moving grid-trading capital off BTC and ETH — not pausing it, moving it — while running overlay delta control to wind the existing grids down to completion. The rationale is not performance but market structure: BTC and ETH have started trading identically to ES and Nasdaq futures, with the same flow, operator behaviour, and construction — days of one-sided pressure into short clusters, a managed topside sweep, then distribution into the chasers. Watching all four charts on the same day, he argues, is watching one book.

That regime has a clear winner and loser. Short volatility gets paid because the whipsaw stays inside a managed range and theta collects, while grid strategies get destroyed because they need independent, two-sided price action — a preconstructed up-then-down program fills the entire ladder on the wrong side at each turn. So the allocation follows the structure: options carry the majors, grids trade alts. Alt perpetuals still have independent operators, idiosyncratic funding regimes and genuine two-sided volatility, which is where a mean-reversion system's edge lives. The closing note is a discipline point — the system was built for mean reversion, the majors stopped offering it, and rather than argue with the tape they move the capital to where the structure still pays.

By Steven Paterson.

`Read the post <https://www.linkedin.com/posts/steven-paterson-10a1619_update-on-the-majors-question-were-moving-ugcPost-7483227216928043008-zJGl/>`__.

Systematic Market-Neutral Crypto: A Readable Statistical Signal
---------------------------------------------------------------

Talha Çağrı Kotcioğlu shares a newly deployed market-neutral crypto strategy along with its headline metrics: Sharpe 3.45, Sortino 4.42, profit factor 1.80, and a maximum drawdown of 7.20%. The pitch is deliberately anti-black-box — no machine learning, "a statistical signal you can read top to bottom" — built and validated on two years of tick-level data with every cost baked in (taker fees, conservative slippage, and funding). It is long/short so it does not need the market to rise, uses no leverage, and is explicitly not HFT: the author says it is resistant to up to one hour of execution delay. In his backtest chart (two years, fully costed, validated out-of-sample) the equity curve shows an in-sample Sharpe of about 3.5 and out-of-sample Sharpe of about 3.3, with Sharpe by period of 3.5 (research), 3.9 (validation), 2.8 (2026) and 3.3 (clean out-of-sample), and a drawdown that peaked near 7% but stayed controlled throughout. It rode through every major liquidation cascade in the window, and the author's stated concern is capacity, which is why he deployed it live to measure how it holds up.

How it works, per the post and the author's replies in the comments: the strategy is built from tick-level data (rather than OHLC bars), which lets it measure order-flow and microstructure conditions finely while keeping decisions slow enough to survive a one-hour execution lag — so it can be worked into the market with a TWAP rather than racing for fills. The economic engine is a crash-convex, long-volatility profile: its edge is "pre-sizing and parity choosing", meaning it asymmetrically tilts and sizes the book — heavily onto shorts — ahead of stress, so that liquidation cascades and violent moves are the source of PnL rather than a risk to hedge. The trade-off the author volunteers is that in flat, quiet markets the book bleeds roughly 1-2%, i.e. it pays a small carry to stay positioned for the tails. Capacity is comfortable on major coins (he notes you could TWAP over the hour and target >$10M daily volume), with the constraint coming from the smaller alt coins the portfolio also holds. The specific signal construction is not disclosed, so the "readable, no black box" claim refers to the author's own transparency about the model rather than something a reader can reproduce from the post.

Because the post is a live-deployment announcement rather than a full methodology write-up, the comment thread is worth reading for the standard skeptic's checklist on short crypto backtests. Several quants (Kyrylo Maltsev, Marvin Appiah-kubi) argue a two-year in-sample with a six-month out-of-sample is less than one full market cycle and likely to break under an unforeseen regime, and that the only safe use is to validate once out-of-sample and stop tuning. Mikko Ohtamaa adds the concrete failure mode that backtesting on a young venue like Hyperliquid effectively captures its 2024-2025 bull market and can fall apart afterwards. Treat the reported metrics as promising but preliminary — a live capacity experiment, not a proven multi-cycle track record.

By Talha Çağrı Kotcioğlu.

`Read the post <https://www.linkedin.com/feed/update/urn:li:activity:7475257732896309248/>`__.

Wavelet Analysis of Cryptocurrencies — Non-Linear Dynamics in High Frequency Domains
------------------------------------------------------------------------------------

Kikuchi (2024) applies wavelet analysis to high-frequency cryptocurrency prices to test weak-form market efficiency, reporting cyclical persistence at different frequencies and arguing for causal structure at specific investment horizons rather than uniformly across scales.

Our summary: this is one of the very few high-frequency (rather than daily) crypto wavelet studies, which matters because the intraday bar regime is where a perpetual-futures book actually operates, and most of the wavelet-crypto literature works on daily data. The paper is read here from its abstract; it names neither the specific coins nor the sampling frequency, so the finding is directional — that predictability concentrates at particular horizons — rather than a directly reusable recipe. It complements the daily-scale evidence (Phiri, Bhuiyan et al.) that any crypto wavelet signal tends to live at shorter scales.

`Read the paper <https://arxiv.org/abs/2411.14058>`__

Algorithmic Complexity vs. Market Efficiency: Wavelet–Transformer Architectures for Cryptocurrency Forecasting
--------------------------------------------------------------------------------------------------------------

Aldan Jay and Rafael Berlanga (Algorithms, 2026) ask whether sophisticated deep learning justifies its cost for short-term crypto forecasting. They evaluate a 2.1M-parameter wavelet-enhanced transformer that decomposes the Crypto Fear and Greed Index with a 4-level Daubechies-4 DWT into five bands (D1–D4, A4) and fuses them with twelve technical indicators, using a leakage-safe rolling decomposition (the transform is recomputed inside each 60-day input window, so no future data touches a coefficient used at time t). Benchmarking is done with Diebold–Mariano tests using HAC-corrected variance against an O(1) naive-persistence baseline.

Our summary: this is the bar any wavelet-crypto trading branch has to clear, and it is a sobering one. No model — the wavelet-transformer, ARIMA, XGBoost, LSTM, or a vanilla Transformer — significantly beats naive persistence at the 1-day horizon (DM = +19.13, p < 0.001, naive preferred). The wavelet-transformer's RMSE is USD 2005 versus USD 1986 for naive (ratio 1.010) at roughly 3909× the inference cost, a negative return on computational investment. Ablation identifies positional encoding as the only critical component (its removal degrades RMSE by 30%); multi-seed CV is 0.77%; the naive advantage shrinks with horizon (DM 19.13 at 1 day to 6.81 at 30 days); and cross-asset transfer fails catastrophically (ETH RMSE USD 421,600, BNB USD 2.8M) because the FGI is Bitcoin-centric. The paper concludes in favour of weak-form efficiency at horizons up to 30 days, and — importantly for this collection — it is *leakage-clean*, which is exactly why its effect size is modest. Code and data are public.

`Read the paper <https://www.mdpi.com/1999-4893/19/2/101>`__

Bitcoin and S&P 500: Co-movements of High-Order Moments in the Time-Frequency Domain
------------------------------------------------------------------------------------

Bouri, Kristoufek and Azoury (PLoS ONE, 2022) apply wavelet coherence and partial wavelet coherence not just to returns but to the volatility, skewness and kurtosis of Bitcoin and the S&P 500, on daily data from 2011-08-19 to 2022-01-14 (2,716 observations).

Our summary: the finding that matters for feature design is that co-movement is both moment- and frequency-dependent. The two markets are essentially disconnected before 2018, materially connected from 2018–19, with volatility linkage spiking during COVID at medium-term scales and skewness/kurtosis linkage strongest at mid-to-long scales; partial coherence conditioning on US economic policy uncertainty shows EPU intermediates the relationship. The practical implication is to build separate scale-band features per moment rather than collapsing everything into one denoised price series.

`Read the paper <https://doi.org/10.1371/journal.pone.0277924>`__

Diversification Evidence of Bitcoin and Gold from Wavelet Analysis
------------------------------------------------------------------

Bhuiyan, Husain and Zhang (Financial Innovation, 2023) combine the continuous wavelet transform (LA(8) filter) with DCC-MGARCH on Bitcoin, gold and six equity indices, on daily data from 2014-01-07 to 2022-05-31 (2,183 observations).

Our summary: the useful, reusable output is an empirically-grounded scale banding for daily crypto features. Bitcoin shows low coherence with all six indices in the 2–16 day band across every sub-period; 16–64 day diversification is conditional and weakens in crises; and 64–256 day behaviour is mixed. That 2–16 / 16–64 / 64–256 day decomposition is a literature-backed default for how to bucket scales when engineering daily wavelet features on crypto.

`Read the paper <https://doi.org/10.1186/s40854-023-00495-1>`__

Can Wavelets Produce a Clearer Picture of Weak-Form Market Efficiency in Bitcoin?
---------------------------------------------------------------------------------

Phiri (Eurasian Economic Review, 2022) embeds a Dickey-Fuller random-walk test into time-frequency space via the complex continuous wavelet transform, on daily Bitcoin from 2010-07-19 to 2022-03-03.

Our summary (from the abstract): predictability concentrates at higher frequencies — 2–16 day cycles — and clusters in November–February, in bubble periods, around halvings, and during COVID announcements. This is the closest thing in the crypto-wavelet corpus to a direct statement of *where in scale space* a signal might live, and it points at short scales rather than the low-frequency trend that most denoise-then-trade papers actually target. That directional finding is worth pairing with Bhuiyan et al.'s scale banding when deciding which bands to feed a model.

`Read the paper <https://doi.org/10.1007/s40822-022-00214-8>`__

Fractal Dynamics and Wavelet Analysis: Deep Volatility and Return Properties of Bitcoin, Ethereum and Ripple
------------------------------------------------------------------------------------------------------------

Celeste, Corbet and Gurdgiev (Quarterly Review of Economics and Finance, 2019/2020) combine rescaled-range (Hurst exponent) analysis with wavelet analysis to study long memory and cyclical persistence across the full histories of Bitcoin, Ethereum and Ripple.

Our summary (from the abstract): the headline is that long memory and cyclical persistence/anti-persistence are found across Bitcoin's history but *not* replicated for Ethereum or Ripple. That is a direct caution against assuming a BTC-fitted scale structure transfers to altcoins — which matters immediately for any cross-sectional perpetual-futures universe, and connects to the argument for channel-clustering models (WaveTS, F8) that let different coins have different scale behaviour rather than sharing one fitted decomposition.

`Read the paper <https://doi.org/10.1016/j.qref.2019.09.011>`__

Crypto Trend Prediction Based on Wavelet Transform and Deep Learning Algorithm
------------------------------------------------------------------------------

Sumesh Eratt Parameswaran, Vidhyalavanya Ramachandran and Swati Shukla (*Procedia Computer Science* 235, 1179–1189, 2024; ICMLDE 2023) use the wavelet transform to split a non-stationary crypto price series into uncorrelated components, extract features from the resulting coefficients, and train a Bi-LSTM to predict the **coefficients** 16 days ahead. The forecast coefficients are then inverse-transformed back into a price path. SHIB is the case study, chosen for its extreme appreciation from launch, with historical data pulled from Yahoo Finance via the ``yfinance`` Python API. Accuracy is reported as RMSE against a non-wavelet baseline.

Our summary: this is a clean example of the forecast-in-coefficient-space design, and of its characteristic failure mode — which is why it is catalogued here as an instructive case rather than as a validated method. Reconstructing a price path from forecast coefficients reintroduces exactly the boundary problem documented in the leakage entries of :doc:`Signal Decomposition <./signal-decomposition>`: the inverse transform near the edge of the window draws on coefficients whose in-sample values were computed from data spanning the forecast region, so the reconstruction can look far more accurate than any causal implementation would be. The 16-day horizon compounds this, since the boundary region of a multi-level decomposition grows with the filter length and level count, and a 16-day-ahead reconstruction sits almost entirely inside it. Two further limits on how far the result travels: SHIB is selected precisely because of an extraordinary historical run, which is survivorship selection at the asset level, and RMSE on a price path is a weak proxy for whether a directional trade would have made money.

Data and reproduction: SHIB daily history from Yahoo Finance via the ``yfinance`` API, with the wavelet decomposition and Bi-LSTM described in the paper but no code release. Published open access under a Creative Commons licence, so the full text is freely available. The paper does not state the boundary-handling scheme for the wavelet transform, which is the detail that would determine whether the result survives a causal reimplementation.

Key metrics: the paper reports a lower RMSE for the wavelet-plus-Bi-LSTM scheme than for the comparison without decomposition, over a 16-day-ahead horizon on SHIB. It reports no directional accuracy, return, Sharpe ratio, drawdown or transaction-cost treatment, so there is no tradable performance figure to cite — the contribution is the architecture, not an evaluated strategy.

`Read the paper <https://doi.org/10.1016/j.procs.2024.04.112>`__

Scott Phillips Quant Q&A: Features, Execution and Finding Edge in Crypto
------------------------------------------------------------------------

In September 2026 Scott Phillips (@ScottPh77711570) ran an open quant `question-and-answer session on X <https://x.com/ScottPh77711570/status/2096760358568628681>`__, inviting specific questions on features, edge, portfolio construction and implementation priorities, with James (@therobotjames) tagged to help field them. His `framing for the session <https://x.com/ScottPh77711570/status/2096764266556862843>`__ was that he would not give away anything that makes money for free, but would "close the gap" for anyone who turned up with a specific, halfway-there question — so the answers are terse, practitioner-level pointers rather than full recipes. What follows organises the substantive trading and research threads by topic; questions purely about the HyperTrend product launch are omitted.

**Overfitting, robustness and knowing when you are fooling yourself.** Asked `how he tests for robustness <https://x.com/PostTradeZen/status/2096765877689647340>`__ given Larry Williams-style checklists, Scott `plays down elaborate machinery <https://x.com/ScottPh77711570/status/2096767273117884664>`__: walk-forward is a fine idea but your most recent data is the most valuable and in crypto it is usually better to "fuckit, we ball"; separate optimisation and old out-of-sample systems are unnecessary; the honest question a robustness test really answers is "am I being a cunt?" Pressed on `when a theory-backed tweak becomes overfitting <https://x.com/Squankulous/status/2096771801552458189>`__ he `defers to friendscallmeap's answer <https://x.com/ScottPh77711570/status/2096971676357734552>`__, and told someone `data-mining directional tendencies plus statistical testing <https://x.com/Metinique1/status/2096944441667760541>`__ is `not enough to build a reliable portfolio "unless you do hft" <https://x.com/ScottPh77711570/status/2096945395540938977>`__. A related `question on the best metrics and methods to avoid overfitting on limited backtest data <https://x.com/Avik_Saikat/status/2097216540194255127>`__ went unanswered.

**Data quality, vendors and survivorship bias.** On `making sure signals are real rather than artefacts of bid-ask bounce <https://x.com/AffectiveAutism/status/2096970322926862688>`__, Scott `says their signals are trustworthy <https://x.com/ScottPh77711570/status/2096972396800643474>`__ mainly because they either work weakly in TradFi and pay more in crypto, or used to work in TradFi and stopped — "nothing even remotely controversial," the book looks a lot like AQR's. He repeatedly warns crypto data vendors are almost universally poor: the cleanest way to `beat survivorship bias <https://x.com/NikolasBohm/status/2096870551239229777>`__ is `to pay for point-in-time data and avoid the ballache <https://x.com/ScottPh77711570/status/2096880080073171363>`__, and `paying up for curated blockchain or fundamental metrics <https://x.com/jxy610/status/2096820078314459415>`__ is `worth it but frustrating, and best done only after you have good trend, momentum, carry and aggression features plus solid execution <https://x.com/ScottPh77711570/status/2096857512041746721>`__.

**Which features carry the edge, and what happens when they die.** He runs `roughly 140 features <https://x.com/ScottPh77711570/status/2096856174876569965>`__, with the `contribution of seasonality features <https://x.com/wiltonhotz/status/2096837747407258039>`__ topping out at about Sharpe 3.0 from his best one — "good but not incredible." Asked `how often a retired feature's flow mechanism truly disappears versus the price response front-running the entry <https://x.com/6enginecig/status/2096909917462442364>`__, he `distinguishes that from a feature merely "stopping working" <https://x.com/ScottPh77711570/status/2096910665730654314>`__ — cross-sectional momentum stopped for a year and then came back, which is "totally normal."

**Signal combination and portfolio construction.** On `signals that look great in research but fail at the portfolio level because they cluster <https://x.com/Vladimi72981101/status/2096846698643587216>`__, Scott's `answer is that a signal is only valuable to the extent it is uncorrelated with what you already trade <https://x.com/ScottPh77711570/status/2096852561215266963>`__, and that you should build the book "like a food pyramid." On `combining features living across several clocks and horizons <https://x.com/lifeenjoyer___/status/2096866622912794953>`__, he `says the correct sampling method follows your priors <https://x.com/ScottPh77711570/status/2096868327713017896>`__ but in practice time clocks are fine for almost everyone — you need to be very deep in crypto, or trading at ~2-second horizons, before different clocks matter.

**Cross-sectional and market-neutral effects.** Told that `trend and momentum dominate daily-rebalanced cross-sectional books and most other effects die once you neutralise to trend <https://x.com/trad62866/status/2096867385269502412>`__, Scott's `one-word answer for the next strongest effect was "Size." <https://x.com/ScottPh77711570/status/2096968031255851131>`__ On `why cross-sectional long/short performance differs between Binance and Hyperliquid <https://x.com/JstSomeGuy/status/2096985828622836191>`__, he `explains that Binance has more low-quality, extractive names <https://x.com/ScottPh77711570/status/2096986713147281762>`__ where low-capacity features work far better — but you cannot get size on them, so it is irrelevant for a large book and only real for the small trader.

**Momentum under a hard drawdown or vol budget.** Asked `whether a 10% maximum-drawdown mandate rules out momentum <https://x.com/OnlyDeFiGuy/status/2096819703599538540>`__, he `says momentum is still tradable but caps you at roughly 25 vol <https://x.com/ScottPh77711570/status/2096858554498236857>`__.

**Carry and funding-rate strategies.** On `deceleration signals layered onto a funding play <https://x.com/Cyespx/status/2096789683128901814>`__, he `agrees that "almost everything that works will work better that way." <https://x.com/ScottPh77711570/status/2096884023570419806>`__ For `improving a volatile "dirty carry" basket <https://x.com/risk_taker88/status/2096877157234753783>`__ he `recommends common-sense rebalancing <https://x.com/ScottPh77711570/status/2096878331643978186>`__ — a top-3 name slipping to 5 is probably still fine — and notes the negative-funding long leg works better hedged with BTC and HYPE. For `a sub-$50k trader looking for edge <https://x.com/b_ruug/status/2096813994938163585>`__ he `says target carry first, in the sketchiest places <https://x.com/ScottPh77711570/status/2096967129698627997>`__.

**Shorting alts: baskets, squeezes, capitulation and ADL.** On `not getting liquidated shorting a basket of alts <https://x.com/gotRekt1337/status/2096962979011125660>`__, the `rule is to always be hedged long BTC (or BTC/ETH/HYPE), trade many different shorts, and endure the squeezes everyone knows about — that endurance is what you are paid for, which is why the trade persists <https://x.com/ScottPh77711570/status/2096967564077478150>`__. `Quantifying parabolic moves and capitulation for shorting bottom-decile memecoins <https://x.com/DPhantomOfDPits/status/2097184806199005684>`__ does help: `scampump-prone coins have identifiable characteristics you can build a rolling universe around <https://x.com/ScottPh77711570/status/2097185405586338032>`__. On `auto-deleveraging risk for once-a-day market-neutral strategies <https://x.com/BalefulWatcher/status/2096942764575408169>`__, he `has only ever been ADL'd at prices better than he could otherwise have gotten <https://x.com/ScottPh77711570/status/2096943574193762661>`__.

**Intraday momentum, order flow and venue.** On `prioritising local order flow versus cross-exchange confirmation and whether position-transparency data is predictive <https://x.com/HF_Trader/status/2096776915889909864>`__, Scott `says intraday momentum improves by taking price from the discovery venue (mostly Binance) and trading where you are <https://x.com/ScottPh77711570/status/2096777888670605442>`__, while public position and liquidation signals resolve too fast for non-market-makers to profit — "mostly a nerd-knife-fight." Related questions on `maker-versus-taker edges intraday <https://x.com/fin_constructor/status/2097127842924376157>`__ and `how to choose the trading universe for intraday momentum <https://x.com/warp_sys/status/2097024203882971360>`__ were left unanswered.

**Rebalancing frequency: daily to mid-frequency.** Asked `how to move from daily to hourly rebalancing without dying <https://x.com/HerrOak/status/2096858543823421479>`__, the `answer was to just recalculate your existing daily bars every hour — "congratulations, you are now MFT." <https://x.com/ScottPh77711570/status/2096859703800377535>`__

**Execution, market impact and building positions in illiquids.** On `sizing a fast (<1 minute) short-term signal <https://x.com/olvehe/status/2096767796851941591>`__, his `capacity rule of thumb is never more than ~5% of ADV or 10% of open interest (and 10% is degen) <https://x.com/ScottPh77711570/status/2096768963770511552>`__ — if you must get in within a minute it is probably something like liquidations. To `build a big position in an illiquid alt over one to three months <https://x.com/simnmayer/status/2096860164066337130>`__ you `stay patient and wait for a donkey to mash the button on the other side <https://x.com/ScottPh77711570/status/2096968493644263831>`__. `Execution alpha at 15bps round-trip <https://x.com/RobinLi247502/status/2096881445289566696>`__ is `worth chasing, but only after you have five or six decent features <https://x.com/ScottPh77711570/status/2096969257473261965>`__. And on `the progression of his risk modelling and infra <https://x.com/quant_spence/status/2096785011164799422>`__, he `starts from "how much do I want my portfolio to wiggle" on a normal, once-a-quarter, once-a-year and once-in-several-years day, backed out into annualised vol via the square root of trading days <https://x.com/ScottPh77711570/status/2096787603857252634>`__.

**Options and skew.** Asked `what he finds valuable in non-linear / options pricing <https://x.com/AnyonCurve/status/2096892493052657767>`__, he `says skew works much as it did in TradFi "back in the day" <https://x.com/ScottPh77711570/status/2096920845348462913>`__, with the rest reserved for DMs.

**Machine learning versus economic factors.** On `whether ML adds edge over economic factors or just overfits faster <https://x.com/SidKZ0/status/2096855936543670474>`__, he `says ML can work and many do it, but philosophically they prefer to transform the data carefully so the marginal benefit is small; they do not use it except in execution and portfolio construction, and it has genuinely found things mainly in HFT <https://x.com/ScottPh77711570/status/2096970029250289725>`__.

**Mean reversion and regime switching.** Asked for `safety guidelines for mean-reversion strategies and thoughts on regime switching <https://x.com/miquel_malaga/status/2096893556707221572>`__, his `answer ties safety to caps on portfolio percentage per coin and position size versus ADV, tested in the real world rather than "mathland," and grouping similar names — while flatly stating regime switching "doesn't work." <https://x.com/ScottPh77711570/status/2096898868030128457>`__

**Where a small trader should hunt: sketchy venues, memecoins and arb.** For `very low-capacity edge tradable with a four-figure stack <https://x.com/HazeGenesis/status/2097041713088872848>`__, he `points to small coins listed only on tiny fourth-tier exchanges, reading the product docs carefully, and either farming funding or manipulating spot via a long perp plus a max-slippage on-chain buy <https://x.com/ScottPh77711570/status/2097108484349362230>`__. On `overlooked exchanges <https://x.com/wock9000/status/2096766357065154973>`__ the `principle is that the sketchier the venue the more likely you can make money — and the less likely you can withdraw <https://x.com/ScottPh77711570/status/2096769809803595782>`__. `Cross-chain DEX arb <https://x.com/_unyk/status/2096774747279266240>`__ is `lower priority than CEX-DEX arb <https://x.com/ScottPh77711570/status/2096775595447464114>`__. On `edge in Robinhood-chain memecoins and wallet tracking <https://x.com/eyshu_tw/status/2096869856796934549>`__ he `notes memecoins with a multisig are more professional and pump-prone, and to think in terms of the characteristics of winning teams and coins <https://x.com/ScottPh77711570/status/2096870556180365409>`__; on `trading memecoin volatility off abnormal volume <https://x.com/yungp9rple/status/2096809385406439650>`__ he `explains that volume is autocorrelated — rising volume and number-of-trades are "pumpy." <https://x.com/ScottPh77711570/status/2096970597083586706>`__

**The recurring answer: community is the real alpha.** Across several replies Scott insists the highest-return activity for a developing trader is getting into a group chat with people who make money and making yourself either deeply useful or funny — stated `to the small trader looking for edge <https://x.com/ScottPh77711570/status/2096967129698627997>`__ and `to the memecoin hunter asking how to get into those networks <https://x.com/ScottPh77711570/status/2096870556180365409>`__.

**Learning to run execution.** Asked `what he had to learn building out execution and managing people <https://x.com/299792458MaxHH/status/2096930676062740678>`__, he `answers candidly that it is really, really hard, that he "didn't know shit about fuck," and that his friends are very smart <https://x.com/ScottPh77711570/status/2096934002074751450>`__.

By Scott Phillips (@ScottPh77711570), with James (@therobotjames).

People involved in the discussion: `@ScottPh77711570 <https://x.com/ScottPh77711570>`__, `@therobotjames <https://x.com/therobotjames>`__, `@Avik_Saikat <https://x.com/Avik_Saikat>`__, `@Cyespx <https://x.com/Cyespx>`__, `@fin_constructor <https://x.com/fin_constructor>`__, `@wiltonhotz <https://x.com/wiltonhotz>`__, `@dima_quant <https://x.com/dima_quant>`__, `@quant_arb <https://x.com/quant_arb>`__, `@HF_Trader <https://x.com/HF_Trader>`__, `@trad62866 <https://x.com/trad62866>`__, `@HerrOak <https://x.com/HerrOak>`__, `@AnyonCurve <https://x.com/AnyonCurve>`__, `@risk_taker88 <https://x.com/risk_taker88>`__, `@JstSomeGuy <https://x.com/JstSomeGuy>`__, `@olvehe <https://x.com/olvehe>`__, `@PostTradeZen <https://x.com/PostTradeZen>`__, `@SidKZ0 <https://x.com/SidKZ0>`__, `@eyshu_tw <https://x.com/eyshu_tw>`__, `@AffectiveAutism <https://x.com/AffectiveAutism>`__, `@jxy610 <https://x.com/jxy610>`__, `@6enginecig <https://x.com/6enginecig>`__, `@gotRekt1337 <https://x.com/gotRekt1337>`__, `@OnlyDeFiGuy <https://x.com/OnlyDeFiGuy>`__, `@Squankulous <https://x.com/Squankulous>`__, `@yungp9rple <https://x.com/yungp9rple>`__, `@299792458MaxHH <https://x.com/299792458MaxHH>`__, `@NikolasBohm <https://x.com/NikolasBohm>`__, `@b_ruug <https://x.com/b_ruug>`__, `@simnmayer <https://x.com/simnmayer>`__, `@123skely <https://x.com/123skely>`__, `@_unyk <https://x.com/_unyk>`__, `@BalefulWatcher <https://x.com/BalefulWatcher>`__, `@Vladimi72981101 <https://x.com/Vladimi72981101>`__, `@lifeenjoyer___ <https://x.com/lifeenjoyer___>`__, `@Metinique1 <https://x.com/Metinique1>`__, `@derivative_bro <https://x.com/derivative_bro>`__, `@miquel_malaga <https://x.com/miquel_malaga>`__, `@RobinLi247502 <https://x.com/RobinLi247502>`__, `@vndeniable <https://x.com/vndeniable>`__, `@markovschainsaw <https://x.com/markovschainsaw>`__, `@DMTCapital <https://x.com/DMTCapital>`__, `@0xelevenquit <https://x.com/0xelevenquit>`__, `@HazeGenesis <https://x.com/HazeGenesis>`__, `@wock9000 <https://x.com/wock9000>`__, `@DPhantomOfDPits <https://x.com/DPhantomOfDPits>`__, `@quant_spence <https://x.com/quant_spence>`__, `@meurfault <https://x.com/meurfault>`__, `@kwertytwo <https://x.com/kwertytwo>`__, `@Swan_Pineapple <https://x.com/Swan_Pineapple>`__, `@warp_sys <https://x.com/warp_sys>`__, `@etant0x <https://x.com/etant0x>`__, `@idiotek77777 <https://x.com/idiotek77777>`__, `@predictsnfn <https://x.com/predictsnfn>`__.

`Read the X Q&A thread <https://x.com/ScottPh77711570/status/2096760358568628681>`__

Bitcoin Beta De-noising: Isolating Altcoin-Specific Trading Signals
-------------------------------------------------------------------

Research Article #34 from Trading Research Hub. Presents a step-by-step guide to isolating asset-specific signals by removing Bitcoin's dominant influence from altcoin price movements. The technique of "beta de-noising" separates the idiosyncratic component of an altcoin's returns from its correlation with Bitcoin.

The article demonstrates how this de-noised signal can improve predictive accuracy for trading strategies on assets like Ethereum. By stripping away the market-wide factor (Bitcoin's influence), traders can identify cleaner asset-specific signals that may provide genuine alpha rather than simply proxying for Bitcoin momentum.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-34-trading-strategies>`__.

Cross-Sectional Alpha Factors in Crypto: 2+ Sharpe Ratio Without Overfitting
----------------------------------------------------------------------------

An in-depth examination of how traditional quantitative finance factor models — originally developed for equities by Fama and French — can be adapted to cryptocurrency markets to generate alpha. The authors argue these factors still qualify as alpha in crypto because the market hasn't fully arbitraged them away. The methodology involves constructing long/short factor portfolios across the top 50 digital assets by market cap: ranking tokens daily by a chosen metric, going long the top 20% and short the bottom 20% to isolate factor exposure while maintaining zero directional market exposure.

The research focuses on two primary factors: cross-sectional momentum (which operates on ~30-day horizons in crypto, much shorter than the 6–12 months typical in equities) and carry (exploiting perpetual futures funding rate differentials using open-interest-weighted composite rates across exchanges). By combining momentum and carry into a multi-factor portfolio, the researchers achieve a 2+ Sharpe ratio. Key practical challenges addressed include survivorship bias from delisted tokens, extreme volatility dispersion between Bitcoin and memecoins, and limited reliable data before 2020. The authors apply inverse volatility weighting and volume filters to manage these issues, and find that diversification benefits plateau at roughly six factors with achievable Sharpe ratios around 2.5 for single portfolios.

By Mark Aron Szulyovszky and Daniel Szemerey.

`Read the blog post <https://blog.unravel.finance/p/cross-sectional-alpha-factors-in>`__

How Speculative Money Flows into Crypto
---------------------------------------

A framework for understanding and predicting speculative capital flows into cryptocurrency markets, structured across three concentric layers. The outermost layer examines macro/global factors including momentum spillover effects from other asset classes — particularly cloud computing sector momentum as a leading indicator for Bitcoin — and Bitcoin-Gold correlation as a proxy for institutional safe-haven perception. The middle layer tracks ecosystem entry points via stablecoin market capitalization, stablecoin exchange inflows (capital "parked for purchasing"), and Bitcoin spot ETF netflows representing institutional interest.

The innermost layer monitors internal leverage metrics: perpetual futures funding rates, liquidation volumes, long/short position ratios, and margin borrowing rates. The author recommends reducing directional exposure when speculative flows decelerate and proactively cutting positions during over-leveraged periods before liquidation cascades. These signals prove even more effective on smaller-cap, more speculative assets like Ethereum. The key insight is that traditional volatility-based risk management is insufficient given crypto's leverage concentration and lack of circuit-breakers — incorporating exogenous money-flow and liquidity metrics provides a superior risk framework for digital asset portfolio management.

By Mark Aron Szulyovszky.

`Read the blog post <https://blog.unravel.finance/p/how-speculative-money-flows-into>`__

.. _what-drives-crypto-returns-pit-barra-factor-model:

What drives crypto returns over time? A PIT Barra Factor Model
--------------------------------------------------------------

Astraeus builds a :term:`Barra-style factor model <Barra factors>` for crypto perpetual futures and uses it to ask how much of a coin's daily move is shared with other coins and which shared traits paid. The universe is Binance and Bybit USDT perpetuals, a point-in-time top 100 by average daily volume with delisted coins kept, evaluated from January 2022 to October 2026. Daily coin returns are explained by the market, sectors and nine style factors: size, beta, volatility, liquidity (turnover), carry (funding rate), short-term reversal over 1, 2-3 and 4-5 days, and momentum over 8-14 days. For each factor the post shows a dollar-neutral portfolio with funding included and before trading costs, together with its Sharpe ratio, the share of return variance the model explains, factor correlations and year-by-year results.

The post explains well why a factor differs from a simple sort. Going long the top third and short the bottom third by market cap returned +67% with a 53% maximum drawdown, while the model's size factor, which holds the other traits neutral, returned +47% with only a 19% drawdown. The explained-variance chart is the most useful result for anyone hunting coin-specific edge: the median coin has 62% of its daily variance explained by the model, rising from 49% in the smallest size quintile to 70% in the largest, so residual signals have far more room in small caps. The lookback chart shows the sign of past-return predictability changing with the horizon. One-day returns continue (reversal Sharpe -0.89), 2-5 days revert (0.58 and 0.88), 6-7 days continue again (-0.41), 8-14 days show momentum (0.53), and longer windows are weak (0.10 and 0.21). Factor returns are mostly uncorrelated, with a median pairwise correlation of 0.06, apart from size, volatility and liquidity, which correlate at about 0.5 in absolute terms.

The results are weaker than the cumulative-return charts suggest. Everything is before trading costs, and the factors that paid are the short-horizon reversal and momentum portfolios, which turn over the most. The author says costs will be the subject of the next post. The Sharpe chart's own plus-or-minus one standard error bars, about 0.45 over the sample, leave every positive factor within two standard errors of zero. By our reading of the chart, the best, 4-5 day reversal, is just under two standard errors from zero and momentum about 1.2. The post calls the results out of sample but does not say what was held out, and the chosen windows (2-3, 4-5 and 8-14 days) look as though they were picked from results over the same 2022-2026 period, especially since the 6-7 day window between them is negative. Premia also come and go: momentum had Sharpe ratios of -1.20 and -1.49 in 2022 and 2023, then 1.01 and 2.30, and size was -0.84 in 2023. The text gives the size years as 2013 and 2020, but the chart shows 2023 and 2025, and the text's 94% reversal return appears as +96% in the chart. Neither sector definitions nor estimation details (exposure standardisation, regression weights) are given, and no code or data is released.

Key metrics, gross of costs with funding included, January 2022-October 2026: BTC perpetual long only returned +22% (Sharpe 0.33, +4% a year, maximum drawdown 68%), and the equal-weight top 50 returned -94% (Sharpe -0.33, -44% a year, drawdown 95%). The dollar-neutral factors returned: 4-5 day reversal +96% (Sharpe 0.88, +15% a year, drawdown 24%); size +47% (0.60, +8% a year, 19%); 2-3 day reversal +56% (0.58, +10% a year, 36%); 8-14 day momentum +44% (0.53, +8% a year, 35%); beta -0.17 (-6% a year, 49%); volatility -0.26 (-13% a year, 57%); carry -0.40 (-6% a year, 33%); liquidity -0.82 (-11% a year, 48%); and 1-day reversal -0.89 (-18% a year, 70%). Long-only baskets lost 78% for the largest third and 96% for the smallest. The rolling 12-month Sharpe of 2-3 day reversal peaked above 4 in 2026. No win rates are reported.

By Astraeus (`@AstraeusCap <https://x.com/AstraeusCap>`__).

Mentioned by `Trading Strategy <https://x.com/TradingProtocol>`__ in `this discussion <https://x.com/TradingProtocol/status/2119532508169543921>`__, which summarises the nine factors and notes that premia were inconsistent across years and all results are before trading costs. The figures it quotes match the article, with four corrections. The values given as loadings (-0.89, -0.82, -0.26 and -0.17) are gross Sharpe ratios of the factor portfolios. The 67% size return is the simple sort, while the model's size factor returned 47%. The reversal premium comes from 2-5 days, because one-day returns continue. Of the three factors described as earning a clear premium, momentum is only about 1.2 standard errors from zero.

`Read the article <https://x.com/AstraeusCap/status/2117314412587483565>`__.

Hedging with Bitcoin Futures: The Effect of Liquidation Loss Aversion and Aggressive Trading
--------------------------------------------------------------------------------------------

We consider the hedging problem where a futures position can be automatically liquidated by the exchange without notice. We derive a semi-closed form for an optimal hedging strategy with dual objectives – to minimise both the variance of the hedged portfolio and the probability of liquidations due to insufficient collateral. The optimal solution depends on the statistical characteristics of the spot and futures extreme returns and parameters that characterise the hedger by loss aversion, choice of leverage and collateral management. An empirical analysis of bitcoin shows that the optimal strategy combines superior hedge effectiveness with a reduction in the probability of liquidation. We compare the performance of seven major direct and inverse hedging instruments traded on five different exchanges, based on minute-level data. We also link this performance to novel speculative trading metrics, which differ markedly between venues.

The hedger holds one bitcoin and shorts a static amount of BTC :term:`perpetual futures <perpetual future>` for a set horizon. The objective is the variance of the hedged portfolio plus a penalty on the probability that the exchange :term:`liquidates <liquidation>` the short. The penalty weight is a loss-aversion parameter. The liquidation probability depends on how much collateral the hedger posts, which sets the :term:`leverage`. Because the hedger is short, the danger is the right tail: the largest price rise during the hedge. The authors fit a generalised extreme value (GEV) distribution to that maximum return, which gives a semi-closed-form hedge ratio. With no margin limit or no loss aversion, it reduces to the classic minimum-variance ratio. For inverse (coin-margined) contracts, the ratio must also be multiplied by the futures price, and the authors warn that leaving this out is catastrophic. The paper does not test dated futures. It argues for perpetuals instead: they match any hedge horizon exactly and need no rolling. The :term:`funding rate` keeps them close to spot, so there is little basis risk and no roll-cost uncertainty from contango and backwardation. They are also more liquid than any single dated contract. CME futures are left out because they close at weekends. Before solving the model, the paper shows how dangerous naive leverage is. On Bybit USDT perpetuals, more than 95% of 100X positions are liquidated within a day. Over 30 days, even 5X shorts are liquidated 63% of the time, against 14% for 5X longs. The authors call ignoring liquidations "almost suicidal". They also find that "fair mark price" liquidation rules barely reduce liquidations, except in extreme crashes.

The fitted right-tail index is positive in every case, so the maximum returns follow a heavy-tailed Fréchet distribution. A heavier right tail makes the optimal short smaller. Inverse perpetuals have lighter right tails than USDT-margined (direct) perpetuals and spot, but heavier left tails. With enough collateral, the optimal hedge removes over 95% of variance in most cases. With tight collateral, high loss aversion and a 5-day horizon, effectiveness falls to about 8-21%. Inverse perpetuals hedge a little better than direct ones, and the gap grows with the horizon. The authors link this to their new speculation measures: liquidations and leverage-weighted liquidations as a share of :term:`open interest`. On these measures, direct perpetuals are far more aggressive, especially on OKEx and Binance. Deribit's inverse perpetual is the least speculative, but its lower correlation with Coinbase spot makes it the weakest hedge. Under the optimal hedge, the liquidation probability stays at or below about 3%. Implied leverage stays at 8X or less, while exchanges allow 100X. Caveats: most products have only 11 months of data, from July 2020 to May 2021. Funding payments are left out of the hedged P&L because they are small and tend to net out. The liquidation probabilities under the optimal hedge come from the fitted GEV model, not from counting real liquidations. The collateral and loss-aversion levels are chosen by the authors, not estimated.

**Data and code.** The spot price is Coinbase. The inverse (USD, coin-margined) perpetuals are BitMEX, Bybit, Deribit and OKEx. The direct (USDT-margined) perpetuals are Binance, Bybit and OKEx. Prices are 1-minute data from CoinAPI, 1 July 2020 to 31 May 2021 (482,400 observations). Coinbase and BitMEX go back to 1 November 2017, for 3-year rolling GEV estimates; the other contracts reuse those tail estimates as proxies. Variances and covariances use a 4-month rolling window. Hedge horizons are 8 hours, 1 day and 5 days. Volume, open interest and liquidation data are 4-hourly from Coinalyze, 1 January to 31 May 2021, and include the Binance inverse perpetual. No public code; Matlab code is available from the authors on reasonable request.

**Key metrics.** Historical liquidation probability on Bybit USDT perpetuals, 8 hours to 30 days: 5X long 0.09% to 13.96%, 5X short 0.03% to 63.21%, 20X short 8.89% to 93.90%, 100X 94.57% to 99.89%. Hedge effectiveness at 50% collateral is above 95% in most cases. At 20% collateral, loss aversion 20 and a 1-day horizon, the best inverse contract is BitMEX at 93.3% and the best direct one is Binance at 90.1%. At 10% collateral, loss aversion 40 and 5 days, it falls to 7.6-21.2%. The optimal liquidation probability ranges from 0.1% to 2.7%. Optimal implied leverage ranges from 0.4X to 8.1X. The right-tail index of the daily maximum return is 0.446-0.503 for Coinbase spot, 0.471-0.511 for Bybit USDT and 0.395-0.449 for Bybit inverse. The left-tail index for Bybit inverse is 0.566-0.589. The 3-year rolling tail index averages about 0.6, except BitMEX at 5 days (0.46). Correlations with Coinbase spot are 0.93-0.94, except Deribit at 0.89. The aggressiveness index is 36.37% for OKEx direct, 28.05% for Binance direct and 2.01% for Deribit inverse. Liquidated traders' leverage-weighted average is about 10-22X. 1-minute return kurtosis runs from 56.9 (Coinbase) to 146.8 (Binance USDT). For a 50X long held one hour during the March 2020 crash, mark-price liquidation cuts the probability from 33.38% to 22.07%. On 19 May 2021, $8.6 billion was liquidated across all products and exchanges.

By Carol Alexander, Jun Deng, Bin Zou.

`Read the paper <https://arxiv.org/abs/2101.01261>`__

Bitcoin Balanced Price Explained: Zero-Parameter Formula, 5810-Day Audit & CVDD Corridor
----------------------------------------------------------------------------------------

A guide from Origin Research on Balanced Price, an :term:`onchain <Onchain>` Bitcoin valuation line from David Puell, defined as Realized Price minus Transferred Price. Realized Price is the aggregate cost basis of all coins, each valued at the price of its last onchain move. Transferred Price is the lifetime USD value of coin-days destroyed, normalised by network age and circulating supply. The guide audits 5,810 daily closes from January 2011 to November 2026 and compares Balanced Price with three other "bear-market floor" lines: True Market Mean, Realized Price and CVDD (cumulative value-days destroyed divided by a fitted constant of 6,000,000).

Our summary: the selling point is that Balanced Price has no fitted constants, unlike CVDD's 6,000,000 divisor or the AHR999 power-law slope. Bitcoin closed below Realized Price on 13.32% of days, below Balanced Price on 2.22% and below CVDD on none. Each breach of Balanced Price was shorter and shallower than the last: 81 days and -50.3% in 2011, 34 days and -29.0% in the 2015 Mt. Gox bear, 13 days and -9.9% in 2018, none on a daily close in March 2020, and one day at -2.1% during the FTX collapse in November 2022. Every breach came during a systemic liquidity or credit shock, never in a calm decline. The guide then argues that the 2025-2026 bear market has broken the old pattern through a "dual squeeze". Late buyers selling at a loss pull Realized Price down, while old coins moving push Transferred Price up. Balanced Price has therefore fallen from about USD 43,575 in November 2025, while CVDD keeps rising. CVDD crossed above Balanced Price on 22 November 2025, and the two lines are now more than USD 10,000 apart. The author warns against waiting for an exact touch of Balanced Price, since the cycle may bottom at Realized Price or CVDD instead, and treats CVDD as the main bear-market zone and Balanced Price as a stress floor for contagion events.

How it is meant to be traded: this is a slow, long-only spot accumulation framework for cycle allocation, not a trading signal with a defined exit. The four-step playbook is: (1) while spot is above True Market Mean, ignore the lower lines; (2) once spot nears Realized Price, size spot exposure so that a fall to CVDD or Balanced Price stays survivable; (3) only scale in aggressively when five other onchain and derivatives indicators agree (AHR999 below 0.30, short-term-holder supply in loss of 90-95% or more, long liquidation dominance above 22%, a realised-cap liquidity cycle index of 0 and a sell-side risk ratio of at most 0.001); (4) avoid leveraged perpetual longs until price recovers above pre-set invalidation levels. Caveats that the post does not stress: the 129 breach days are four clusters (81 + 34 + 13 + 1), so the "100% one-year win rate" is effectively four bear-market bottoms, and the 365-day forward returns of days within a cluster overlap almost completely. "Zero parameters" applies to the formula, not to the data: the guide's own FAQ says Balanced Price can differ by USD 3,000 between data platforms because of how network age is calculated, and history is "dynamically calibrated". The confluence thresholds in step 3 bring back exactly the kind of fitted constants the method claims to avoid, and are open to :term:`overfitting`. The 2025-2026 divergence also means the historical audit says little about where the current cycle will bottom.

Data and code: Bitcoin onchain data (UTXO cost basis and coin-days destroyed) and daily UTC closes, 1 January 2011 to 27 November 2026, as computed by Origin Research's own terminal. No code or raw data is published. Origin Research sells data and research, so this is also a product guide.

Key metrics: closes below Realized Price 774 of 5,810 days (13.32%), below Balanced Price 129 (2.22%), below CVDD 0. Median 365-day forward return after a close below Balanced Price is +205.5%, ranging from +60.9% to +474.8%, with all 129 positive. Maximum discount to Balanced Price per cycle is -50.3% (2011), -29.0% (2015), -9.9% (2018), +12.4% above it at the March 2020 close and -2.1% (2022). At the November 2022 low, Balanced Price (USD 15,526) and CVDD (USD 15,190) were only USD 336 apart. No Sharpe ratio, drawdown or strategy backtest is reported.

Mentioned by Gavin Wang, the author, in `this LinkedIn post <https://www.linkedin.com/posts/a998771_bitcoin-balanced-price-explained-16-year-share-7533507727235604480-mZhP/>`__, which calls Balanced Price "one of the few Bitcoin onchain valuation models with zero curve-fitted constants" and adds: "Zero curve-fitting is a strength — but waiting rigidly for an exact touch is a trap."

By Gavin Wang, Origin Research.

`Read the article <https://www.originresearch.pro/en/guides/bitcoin-balanced-price/>`__.

Research Harness: A No-Code Workspace for Crypto Factor Research
----------------------------------------------------------------

An X post by Astraeus showing a screenshot of "Research Harness", a no-code workspace they are building for crypto quant research. It is meant to take a user from idea to research, signal, portfolio and simulation in one place, with the computation hidden behind rules the user sets. The post asks less technical traders which features they would consider non-negotiable. The author says every number in the screenshot is a placeholder, so the post is useful for its factor set and research workflow, not its results. The post has no title; the one used here is descriptive.

Our summary: the dashboard opens with a strip of six cross-sectional long-short factor returns on the top 100 coins by volume, net of costs, with 1d/7d/30d/YTD windows. The factors are **momentum** (top minus bottom 20% by 30-day return), **carry** (short high funding rates), **size** (small minus large market cap), **low vol** (low minus high 30-day volatility), **reversal** (1-day short-term) and **OI crowding**, a user-defined factor promoted from an "OI squeeze" workspace. Below the strip are research workspaces, each with a universe, a construction and a "best Sharpe across N variants" figure. Examples are funding reversal on memecoins (long-short, inverse-vol, BTC-neutral), weekend momentum on majors (long-only, vol-targeted), funding term structure (sector-neutral), vol-compression breakout, 12m–1m momentum with vol-matched legs, and OI to market cap on $50M–500M caps (short-only). The sidebar shows the data model behind it: coins, fields, universes, sectors and tags, labels, benchmarks and baskets, returns and bars, data quality, costs, events, and factor and risk models.

Our analysis of the factors: the strip is essentially the Liu–Tsyvinski–Wu set (see `Common Risk Factors in Cryptocurrency`_: market, size and momentum) without its market factor, plus crypto-native carry and positioning factors. Several of them overlap, so their correlations matter more than any single return. Coins with high funding are usually the recent winners. As a result, the short leg of carry sits largely in the long leg of momentum, and the two factors will often move in opposite directions. Momentum, 1-day reversal and the two funding workspaces are also mostly bets on the same price path at different horizons. Without a market or BTC-beta factor, size and low vol are partly hidden beta bets. Small caps and high-volatility coins have higher beta, so dollar-neutral "small minus large" is net long beta and "low minus high vol" is net short beta, which makes it lose in alt rallies. Neutralising beta, as the funding reversal workspace does, would separate the true premia (see `The Low-Volatility Factor in Cryptocurrency Asset Selection`_ and `Bitcoin Beta De-noising: Isolating Altcoin-Specific Trading Signals`_). The 1-day reversal factor is the one most sensitive to the "net of costs" assumption, because of its turnover and of bid-ask bounce in daily closes. Even in a top-100 universe, the small-cap leg of size bears the highest costs and delisting risk (see `Perpetual Contracts Without Spot Markets: A Hidden Delisting Risk`_). OI crowding maps to the open-interest divergence, crowding and position-pressure factors on :doc:`Factor Examples <./factor-examples>`. On the workflow side, a "best Sharpe" picked from up to 12 variants is biased upwards by multiple testing. A deflated Sharpe ratio, or the full distribution across variants, would be a more honest headline metric for a no-code tool aimed at less technical users.

Mentioned by `Astraeus <https://x.com/AstraeusCap>`__ in `this discussion <https://x.com/AstraeusCap/status/2128954367440990491>`__. They describe the tool as "a workspace to go from idea -> research -> signal -> portfolio -> sim in one place with no/very little code", built primarily for their own workflow.

By `Astraeus (AstraeusCap) <https://x.com/AstraeusCap>`__.

`Read the post <https://x.com/AstraeusCap/status/2128954367440990491>`__

Failure of Cross-Sectional Alpha Screening on Cryptocurrency Perpetual Futures: A Quantitative Post-Mortem Using OHLCV and Funding Rate Signals
-----------------------------------------------------------------------------------------------------------------------------------------------

Azka Fayez Junior, an independent researcher, tests whether short-horizon price, volume and :term:`funding rate` signals can rank ten large-cap Binance USDT-margined :term:`perpetual futures <perpetual future>` against each other every eight hours. The paper is dated 3 May 2026 and is written as a post-mortem of a strategy that failed. Three composite scores are built from the same eight features and traded as a long-short portfolio in a purged :term:`walk-forward <walk-forward analysis>` backtest. All three lose almost all their capital after costs. The author publishes the failure, including a :term:`look-ahead bias` leak found during development, as a counterweight to the bias towards publishing only positive results.

Our summary: the features are 8-hour momentum, 24-hour reversal, 20-period realised volatility, volume surge, where the close sits in the bar's high-low range, a cumulative volume delta proxy signed by candle colour, the funding rate, and a VIX z-score multiplied by the funding rank. Each is ranked cross-sectionally. Model A, the "canary", adds the ranks with their hypothesised signs and has no estimated parameters. Model B is the same, but first removes the part of volume delta and volume surge explained by momentum and funding, using a regression at each timestamp. Model C is an XGBoost pairwise ranker with hyperparameters fixed in advance. The portfolio is long the top two and short the bottom two contracts, equally weighted and rebalanced every eight hours. The canary's :term:`Rank IC` is slightly negative and not significant. The author reads this as proof that the signal set has no cross-sectional edge, so anything a fitted model finds is likely noise. Orthogonalising the features changes nothing. XGBoost has a small, statistically significant positive IC but loses as much money as the others. The equity curves fall steadily across all folds rather than in one crash. The author blames weak signals, high correlation among ten large caps (average pairwise 8-hour return correlation above 0.5), costs from rebalancing three times a day, and the narrowing of funding-rate dispersion since the 2024 Bitcoin ETFs and Ethena. The suggested next steps are time-series momentum with funding filters, delta-neutral cash-and-carry, or a larger and more varied universe. For a systematic perp trader, the two most useful lessons are general. Test a parameter-free baseline before fitting any model. Recompute rolling features inside each fold: without this, the XGBoost IC was about 0.64. The result also fits other evidence that crypto cross-sectional premia live mainly in smaller coins, not in a handful of majors. Caveats: two contracts per leg gives very little breadth, and a rank IC over ten names is noisy. The out-of-sample period is only about 18 months. Gross returns are not reported, so signal and costs cannot be separated. By our arithmetic, the stated 50% turnover at 10 basis points per unit of turnover costs about 5 basis points per period, or roughly 55% a year over 1,095 periods, which alone could explain much of the loss. Funding payments are not in the return formula, although the strategy holds perps and is meant to short high-funding contracts. Total net returns below -100% mean that period returns were summed, not compounded. The paper is not fully consistent with itself. It gives two theoretical estimates from the same IC: a Sharpe of about 2.5 and an information ratio of about 0.80. The text on the IC histogram gives a Model C mean of +0.0103, against +0.0243 in Table 1. The jump from 0.64 to 0.024 is first blamed "entirely" on leakage, but later partly on a degenerate two-asset test. As described, daily VIX values are mapped to all three 8-hour bars of the same day, which could leak a little future information. MATIC was renamed POL in September 2024, during the test period, and the paper does not say how this was handled. No per-signal ICs are reported, so the result rejects this fixed combination and its signs, not each signal on its own.

Data and code: 8-hour OHLCV candles for BTC, ETH, BNB, SOL, XRP, DOGE, ADA, AVAX, LINK and MATIC USDT perpetuals from the Binance public data archive (data.binance.vision), and funding rates from the Binance Futures REST API. Daily VIX comes from Yahoo Finance through yfinance. The sample runs from 1 July 2022 to 27 April 2026. Open interest and long/short ratio data were planned but dropped because the history was too short. Data are aligned to the 00:00, 08:00 and 16:00 UTC funding times with a backward as-of merge. The walk-forward design uses a 2-year training window, a 1-month embargo and a 3-month test window, moved forward 3 months at a time. This gives six folds with test periods from August 2024 to February 2026. XGBoost settings: learning rate 0.01, 200 trees, maximum depth 4, row and column subsampling 0.7, L1 and L2 regularisation 1.0. Costs are a 4 basis point taker fee plus 1 basis point of slippage. The paper calls this a 5 basis point round trip, but its formula charges 5 basis points on each side of a position change. Sharpe ratios are annualised with 1,095 periods a year. No code is released. All data are free.

Key metrics, net of costs, six folds: Model A (naive) had a mean Rank IC of -0.0097 (t = -1.54), a positive IC in 48.1% of periods, a :term:`Sharpe` ratio of -3.22, a :term:`Maximum Drawdown` of -94.0%, a Calmar ratio of -0.95 and a total net return of -269.2%. Model B (orthogonal) had an IC of -0.0102 (t = -1.61), a positive IC in 47.3% of periods, a Sharpe ratio of -3.60, a drawdown of -95.4%, a Calmar ratio of -1.03 and a return of -295.7%. Model C (XGBoost) had an IC of +0.0243 (t = 3.55), a positive IC in 52.3% of periods, a Sharpe ratio of -2.91, a drawdown of -95.6%, a Calmar ratio of -1.01 and a return of -290.4%. Turnover averaged about 50% per period. The largest feature correlations were 0.57 between momentum and close position, and 0.46 between momentum and reversal. Before purging, the XGBoost IC was about 0.64. In an early two-asset test it was about 0.6.

By Azka Fayez Junior, independent researcher.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6701738>`__

Path-Independent Deleveraging Rules
-----------------------------------

Christoph Schlegel (Flashbots) and Akaki Mamageishvili (Offchain Labs) take an axiomatic approach to :term:`auto-deleveraging <Automatic deleverage>` (ADL) on :term:`perpetual futures <perpetual future>` exchanges. When a losing account is liquidated past its bankruptcy price and the insurance fund cannot cover the shortfall, ADL forcibly reduces profitable positions on the other side. The authors show that path-independent ADL rules form an extended log-exponential family. Requiring immunity to account splitting, merging and reopening narrows the class further. Adding homogeneity leaves a one-parameter family that runs from proportional division (fairest) to water-filling (lowest platform risk). A counterfactual replay of :term:`Hyperliquid`'s ADL episode on 10 October 2025 finds that a range of intermediate parameters improves on the observed allocation in both burden dispersion and subsequent risk.

Our summary: the starting axiom is path independence. Cutting the target surviving :term:`open interest` in two stages, or restoring it in two stages, must give the same result as doing it at once. Together with continuity, equal treatment of equal accounts and consistency, this pins down the family of rules. Each account gets a residual-position curve that depends on its position and equity, cleared at a common level. Proportional division is the only member that is both split-proof and merge-proof. Preventing traders from improving their ADL treatment by closing and immediately reopening a position is equivalent to ignoring entry prices. This argues against the common practice of ranking accounts by unrealised P&L, which Hyperliquid's documented ranking does. Within the homogeneous family, the parameter θ scales leverage. θ = 0 is proportional division, and θ → −∞ is water-filling, which cuts every position whose leverage exceeds a common threshold down to that threshold. Lowering θ reduces risk but makes percentage reductions less equal. Proportional division uniquely gives the fairest allocation in the position-weighted Lorenz order, and water-filling minimises platform risk state by state. Positive θ is dominated by proportional division on both fairness and risk. The authors suggest a platform calibrate θ on historical data: choose the fairest rule that still meets a stated risk bound. The replay shows how badly the actual allocation did. Hyperliquid fully closed 12,333 of the 12,378 positions it reduced, concentrating the burden on a few accounts while leaving the rest untouched. Even water-filling spread the burden more evenly than this and left much less risk. For a perp trader, the practical point is that ADL on current venues tends to wipe out profitable hedges completely rather than trim everyone a little, and that the ranking can depend on entry price. Caveats the authors note: one stress episode, positions held passively afterwards, equity split across positions by notional (so cross-margin liquidation is not reproduced), reconstructed three-second marks, and fixed maintenance margin rates. Only the first ADL batch in each market is reallocated, not the whole cascade.

Data and code: ADL fills, market data and clearinghouse snapshots from Hyperliquid's public archive, through ConejoCapital's `HyperMultiAssetedADL <https://github.com/ConejoCapital/HyperMultiAssetedADL>`__ and HyperReplay repositories with support from Hydromancer. The replay covers 18 markets, using the first ADL batch per market with at least 1% of that market's ADL volume (21:16-21:19 UTC). The sample is 39,915 account-market observations with $5.219 billion of initial short notional. Observed ADL removed $534.6 million (10.24%) and the sample covers 99.79% of ADL notional in those batches. The three-second mark price is rebuilt from Hyperliquid's documented formula using its archived order books, trades and Binance prices, with a median error of 0.9% against the batch prices. Price paths run to 17 October 2025, plus 300 bootstrap paths from Binance minute returns. The paper refers to reproduction files but gives no repository link.

Key metrics (24-hour horizon unless noted):

- Burden Gini of percentage reductions: Hyperliquid 0.834, water-filling 0.735, θ = −1 0.386, proportional 0.000.
- Share of surviving notional breaching maintenance margin within 24 hours: Hyperliquid 1.176%, water-filling 0.540%, θ = −1 0.563%, θ = −1.25 0.558%, proportional 1.398%.
- Excess peak loss above water-filling: Hyperliquid $1,099,349, θ = −1 $159,684, θ = −1.25 $101,729, proportional $1,324,800. Water-filling's total peak loss is $3.579 million, almost all from the Zcash and Worldcoin markets.
- Every evaluated θ ≤ −0.5, including water-filling, beats Hyperliquid's allocation on every fairness and risk statistic.
- At three days, the observed breach share is 3.67%, worse even than proportional division at 2.44%.
- Bootstrap paths: expected 24-hour breach share for θ = −1 is 0.174% versus 0.270% for Hyperliquid (prior 30 days), and 0.253% versus 0.451% (following week).
- No trading strategy returns are reported.

Mentioned by `Aperiodic <https://blog.aperiodic.io/>`__ (Daniel Szemerey and Mark Aron Szulyovszky) in `Quant reads weekly #1 <https://blog.aperiodic.io/p/quant-reads-weekly-1-llm-trading-costs>`__, 27 November 2026. The authors note that Hyperliquid's own allocation is less fair than every rule in the paper's family.

By Christoph Schlegel and Akaki Mamageishvili.

`Read the paper <https://arxiv.org/abs/2611.26623>`__

Anatomy of a Run: The Terra Luna Crash
--------------------------------------

Jiageng Liu, Igor Makarov and Antoinette Schoar reconstruct the collapse of the Terra ecosystem in May 2022, which wiped out about $50 billion in value in three days. They combine Terra blockchain records with exchange trading data to show who left, when and how.

Our summary: the authors find a classic run, not a targeted attack by one party. Terra's :term:`stablecoin`, UST, was backed only by the right to swap it for $1 worth of the LUNA token. Demand for UST came largely from Anchor, a lending protocol that paid a subsidised 19.5% on deposits. On 7 May two large addresses withdrew 375 million UST from Anchor, and others followed. As UST fell below $1, holders swapped it for new LUNA and sold that, which pushed LUNA down and diluted it further. Because everyone could watch the withdrawals on-chain, the run sped up. Larger and more sophisticated investors left first and lost far less, while some smaller ones bought the dip.

For backtesting, this is background on one of the most extreme events in crypto data. LUNA's price and volume in those days came from a collapsing swap mechanism, so a strategy result that depends on trading it says little about normal conditions. The dates match the outlier in the charts of :doc:`Net Volume in Crypto Alphas <order-flow>`, although that post does not name the cause.

Data and code: Terra blockchain data and exchange trading data from Kaiko, with help from Nansen and Flipside data. No code release is mentioned in the parts we read.

Key metrics: $4.65 billion of UST was swapped for LUNA between 7 and 13 May. UST fell to $0.75 on 9 May and below $0.20 by the end of 13 May. LUNA had peaked at $119.18 on 5 April. Subsidies on Anchor had reached $6 million a day by April 2022. No trading strategy is tested.

The saved PDF is an NBER conference version, so details may differ from later versions.

By Jiageng Liu, Igor Makarov and Antoinette Schoar.

`Read the paper <https://www.nber.org/papers/w31160>`__

A Novel Approach to Frontrunning Drunk Brits
--------------------------------------------

This short research note tests whether football club fan tokens fall in price around match days. It is for readers interested in event-driven trading and unusual data. Despite the title, it is not about :term:`frontrunning <Frontrunning>` customer orders or blockchain transactions; it concerns taking a position before a known date.

Our summary: published research has reported falls in listed football club shares around matches, and the author looks for the same effect in crypto. The test sells a club's token short on the day before a match and closes the position at the end of match day. An improved version adds a long Bitcoin position to offset general market moves. The author suggests that market makers may cut their inventory before the event, or that fans may sell, but tests neither explanation. Average traded prices are used instead of closing prices, because wide spreads can make closing prices misleading.

For the Manchester City token, the hedged simulation gains about 80% without leverage between late 2021 and September 2022. Much of the gain comes from one jump in May 2022. The two other tokens tested had only a few trades and much weaker results, which the author attributes to poor match-date data.

The author is open about the practical limits. Trading 50,000 US dollars of the token cost about 1%, and borrowing enough to sell short was very difficult. Our reading: the author considers the effect genuine, but the evidence is thin. It rests mainly on one token and one season, with no clear deduction of trading or borrowing costs. It is best read as a hypothesis for further testing.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, March 1, 2023. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/a-novel-approach-to-frontrunning>`__.

Easy Alpha Portfolio - 5 Strategies That Just Work
--------------------------------------------------

A paid overview of five strategy families that the author considers simple enough for a first working version. It is an ideas list for small traders, mostly in crypto, and refers to other articles for detail.

Our summary: the five are earning perpetual futures funding with offsetting positions, long-only stock :term:`momentum <Momentum>`, calendar effects, arbitrage during unusual events and earning exchange incentives through :term:`market making <Market making>`. What connects them is that the source of return is easy to name. It may be demand for leverage, slow investor behaviour, forced selling, broken links between markets or a subsidy paid by an exchange. Several come and go, so the author recommends monitoring them and having the tools ready before conditions improve.

The author says that unlevered BTC :term:`funding <Funding rate>` yields reached 130% for two to three weeks, about four months before the May 2025 article. They also cite cross-exchange price gaps of over 20% around the Ethereum merge, and returns above 100% in under a day during the 2022 LUNA collapse. The momentum backtest from 2009 to 2024 is said to beat the S&P 500 on Sharpe ratio and annual growth. Other claims have no supporting data in the post.

These are peak conditions, not typical returns. Offsetting positions still carry exchange, :term:`liquidation <Liquidation>` and funding risk, and buying assets in a collapse can lead to total loss. Reward programmes change quickly, and the author warns against wash trading, which is trading with oneself to create volume. The author's view on seasonality has also changed: the end-of-month effect is now said not to work well in equities, unlike in their 2023 survey.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, May 19, 2025. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/easy-alpha-portfolio-5-strategies>`__.

Distilling Hyperliquid Wallets: Top 20 Weekend Strategy Variants by Sharpe
--------------------------------------------------------------------------

An X post by kirua (@aquipongoalgo2) with one bar chart and no explanation of its labels. The title above is ours. In the replies, kirua describes the project as finding systematic trading wallets on :term:`Hyperliquid` that do not depend on VIP fee tiers, and working out how they trade. The chart, "Top 20 by Sharpe (shipped research dumps)", ranks 20 variants of what looks like one strategy, with :term:`Sharpe` ratios from about 6.5 to 7.7. The trades are "mainly weekend trades" and, kirua says, not high-frequency.

Our summary: the labels suggest a trade on how far each market moves over the weekend, mostly measured relative to a stock index. XYZ100 is trade.xyz's :term:`perpetual future <Perpetual future>` on an index similar to the Nasdaq-100, which trades on Hyperliquid through the weekend. The traded markets may therefore be stock perpetuals, but the post does not list them. The type of strategy is also not stated. It could bet on weekend moves reversing or continuing, and it could be market-neutral or directional.

The author's history gives little help. Keyword searches of kirua's X posts turned up casual chat and some posts on crypto market data, trading infrastructure and market making, but no earlier post on this strategy or its labels. The strategies also belong to the wallet owners, not to kirua, who says they discussed details with one of them.

**What the labels likely mean.** The author does not define any of the labels. The meanings below are our interpretation, based on the chart and on a small results table kirua posted in a reply. The last column is how confident we are in each.

.. list-table::
   :header-rows: 1
   :widths: 20 65 15

   * - Label
     - Likely meaning
     - Confidence
   * - W
     - The weekend move of a market, used as the raw signal. kirua says these are "mainly weekend trades", and the turnover fits about one round trip per weekend. The letter itself is not explained.
     - Medium
   * - Wres
     - The residual of W: the part of the move left after removing the index's own move (see :term:`residualisation`). The top label spells this out as "Residual signal vs XYZ100".
     - High
   * - XYZ100
     - trade.xyz's perpetual future on an index similar to the Nasdaq-100. It is used both to calculate the residual and as the hedge.
     - High
   * - k2, k3, k5, k10
     - Trade only the k markets with the strongest signals. In the reply table, the number of legs divided by :term:`turnover` is exactly 2, 5 and 10 for the k2, k5 and k10 rows. This fits k markets with entry and exit counted as separate legs, but also k longs plus k shorts, so it does not show whether the trade is market-neutral.
     - High
   * - hedged / unhedged
     - With or without an offsetting XYZ100 position.
     - High
   * - 5bp
     - A flat trading cost of 5 :term:`basis points <Basis point>`.
     - High
   * - liquid, sp<=10bp
     - Only liquid markets, with a bid-ask spread of at most 10 basis points.
     - High
   * - z
     - All markets, weighted by z-score, instead of a fixed number of names. These rows have the most legs, 1,990.
     - Medium
   * - WF
     - :term:`Walk-forward analysis`.
     - Medium
   * - res_h
     - "Residual, hedged". The chart cuts this label off. The reply table shows it as "\|Wres\|≥50", so it probably trades only when the residual is at least 50 basis points.
     - Medium
   * - impact, impact-spread costs
     - Costs based on the :term:`price impact <Price impact>` of a realistic order size instead of a flat 5 basis points.
     - Medium
   * - +2h
     - A two-hour delay or shift in the trade time. The reference time is not given.
     - Medium
   * - MAIN
     - The main test setup, as opposed to the "robustness" variants.
     - Medium
   * - J4
     - Unknown. It may be an internal name for another setup.
     - Low

Key metrics from the reply table:

- res_h hedged, \|Wres\|≥50: Sharpe 7.69, turnover 108.2x, 1,016 legs
- WF +2h hedged Wres, k10: Sharpe 7.48, turnover 90x, 900 legs
- WF +2h unhedged Wres, z: Sharpe 7.44, turnover 106x, 1,990 legs
- WF +2h hedged Wres, z: Sharpe 7.38, turnover 106x, 1,990 legs
- WF +2h hedged Wres, k5: Sharpe 7.02, turnover 104x, 520 legs
- WF +2h unhedged W, z: Sharpe 6.64, turnover 106x, 1,990 legs
- WF +2h hedged Wres, k2: Sharpe 6.58, turnover 108x, 216 legs

Residual signals fill the top seven places and 15 of the 20. The index hedge changes little for the z version (7.38 with it, 7.44 without) but more for k10 (7.48 against about 6.6). Eight "robustness" variants, with different cost and liquidity settings, score about 6.5 to 6.9, but any that did worse would not appear in a top-20 chart.

Our reading: treat the numbers with caution. kirua says the turnover covers the whole period and that weekend turnover is typically about 2x. If that is per weekend, a total of 90x to 108x implies only about 45 to 54 weekends, or roughly one year. With so few observations, the gaps between the 20 variants are well within noise. The chart shows only the best 20 of an unstated number of tests, and the wallets were presumably picked because they did well, which adds :term:`survivorship bias <Survivorship bias>`. kirua also says these are the wallets' "live sharpes not my sims", but labels such as walk-forward, flat 5bp costs and hedged versus unhedged look like backtest settings. The post does not explain the difference. It gives no returns, drawdowns, capacity, wallet addresses or code.

By kirua (`@aquipongoalgo2 <https://x.com/aquipongoalgo2>`__), December 25, 2026.

`Read the post <https://x.com/aquipongoalgo2/status/2136570626576208342>`__.
