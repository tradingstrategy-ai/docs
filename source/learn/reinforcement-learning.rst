.. meta::
   :description: Research papers on reinforcement learning for trading, portfolio construction, order execution, market making, and hedging.

Reinforcement Learning
~~~~~~~~~~~~~~~~~~~~~~

Reinforcement learning offers a fundamentally different approach to trading compared to supervised forecasting: rather than predicting prices and translating predictions into trades, RL agents learn trading policies directly by interacting with market environments and optimising cumulative reward. This end-to-end formulation naturally handles sequential decision-making under uncertainty, transaction costs, inventory constraints, and the non-stationarity of financial markets — problems that supervised models address only indirectly through post-hoc trading rules.

The research here covers RL applied across the full spectrum of trading problems: portfolio construction and dynamic asset allocation, algorithmic trading strategies and signal generation, optimal order execution, market making, and derivatives hedging. A central methodological challenge is the gap between simulated and real markets — RL agents trained in environments with limited data and simplified dynamics often fail to generalise to live trading. The collection includes foundational surveys, key algorithmic contributions (from the Differential Sharpe Ratio to Deep Hedging), open-source frameworks, and practical implementations with realistic transaction cost modelling.

Related RL-relevant papers also appear in :doc:`Machine Learning <./machine-learning>` (DQN for portfolios, continuous-action DRL, Janus-Q event-driven trading), :doc:`Statistical Arbitrage <./statistical-arbitrage>` (RL pair trading, DQN for stat arb), :doc:`Carry Trade <./carry-trade>` (model-free RL for carry allocation), :doc:`Portfolio Construction <./portfolio-construction>` (Markowitz-to-DRL comparison), and :doc:`Signal Decomposition <./signal-decomposition>` (VMD+RL portfolio optimisation).

Reinforcement Learning for Trading
-----------------------------------

John Moody and Matthew Saffell (NeurIPS 1998; IEEE Transactions on Neural Networks, 2001) introduce Recurrent Reinforcement Learning (RRL) and the Differential Sharpe Ratio — a novel online, incremental reward function that enables gradient-based optimisation of risk-adjusted trading performance. Rather than forecasting prices, the RRL agent directly learns a mapping from market features to trading positions by maximising the Differential Sharpe Ratio through backpropagation. The agent outperforms the S&P 500 over a 25-year test period.

Our summary: this is the foundational paper for the entire field of RL applied to trading. The Differential Sharpe Ratio remains one of the most elegant reward formulations — it converts the Sharpe ratio into an online, differentiable objective that can be optimised incrementally as new data arrives. The key insight is that by optimising risk-adjusted returns directly, the agent learns to size positions and time entries in a way that no price-forecasting model can replicate, because the forecast-to-trade translation step is eliminated. Every subsequent paper in the field builds on this foundation.

`Read the paper <https://proceedings.neurips.cc/paper_files/paper/1998/hash/4e6cd95227cb0c280e99a195be5f6615-Abstract.html>`__

Recent Advances in Reinforcement Learning in Finance
-----------------------------------------------------

Ben Hambly, Renyuan Xu, and Huining Yang (Mathematical Finance, 2023) provide the authoritative survey of RL in finance, covering the MDP framework, value-based methods (Q-learning, DQN), policy-based methods (REINFORCE, PPO, A2C), and actor-critic architectures as applied to portfolio optimisation, option pricing, optimal execution, and market making. The paper rigorously contrasts classical stochastic control theory with modern RL approaches, identifying where RL offers genuine advantages (model-free flexibility, high-dimensional state spaces) and where classical methods remain superior (when the model is known and low-dimensional).

Our summary: this is the survey to read if you want to understand where RL fits in the broader landscape of quantitative finance. Published in Mathematical Finance — the top journal in the field — it provides the theoretical depth that practitioner-oriented surveys lack. The most valuable sections are the comparisons between RL and classical solutions for the same problems: optimal execution (RL vs Almgren-Chriss), portfolio allocation (RL vs Merton), and option pricing (RL vs Black-Scholes). These comparisons clarify when RL is genuinely useful versus when it is unnecessary complexity.

Key findings from surveyed papers: RL improves Implementation Shortfall over Almgren-Chriss by up to 10.3% on average for optimal execution; RL market-making agents achieve 20-30% higher terminal wealth while exposing to only ~60% of inventory risk compared to benchmarks; PPO achieves best performance among RL algorithms for European options hedging in terms of both PnL and training time.

`Read the paper <https://arxiv.org/abs/2112.04553>`__

Reinforcement Learning for Quantitative Trading: A Survey
----------------------------------------------------------

Shuo Sun, Rundong Wang, and Bo An (ACM Transactions on Intelligent Systems and Technology, 2023) provide the first comprehensive survey specifically focused on RL-based quantitative trading, systematically reviewing over 100 papers across four problem domains: order execution, portfolio management, market making, and trading strategy design. The survey devises a unified taxonomy, compares algorithmic approaches within each domain, identifies common benchmarks and evaluation methodologies, and highlights open challenges including non-stationarity, partial observability, reward shaping, and sim-to-real transfer.

Our summary: this is the most practically useful RL-in-trading survey for practitioners deciding which algorithm to apply to which problem. The taxonomy is actionable: order execution favours value-based methods (DQN variants) because the action space is naturally discrete; portfolio management favours policy gradient methods (DDPG, PPO) because continuous weight allocation is more natural; market making benefits from actor-critic methods that balance inventory risk against spread capture. The identification of common failure modes — reward hacking, overfitting to specific market regimes, and the gap between simulated and real execution — is particularly valuable.

`Read the paper <https://dl.acm.org/doi/10.1145/3582560>`__

Deep Hedging
------------

Hans Buehler, Lukas Gonon, Josef Teichmann, and Ben Wood (J.P. Morgan and ETH Zurich; Quantitative Finance, 2019) propose Deep Hedging — a framework that learns to hedge portfolios of derivatives under realistic market frictions (transaction costs, liquidity constraints, risk limits) using deep reinforcement learning. The approach is model-agnostic: it does not require specifying the underlying price dynamics, instead learning the optimal hedging policy directly from simulated or historical data. The framework scales to arbitrary portfolio sizes and handles path-dependent options, multiple underlyings, and non-linear transaction costs.

Our summary: Deep Hedging is one of the most influential papers bridging RL and quantitative finance, and one of the few RL-in-finance results adopted by industry. The key innovation is framing hedging as a sequential decision problem where the agent chooses hedge ratios at each time step to minimise a convex risk measure (CVaR, entropic risk) of the terminal P&L. This naturally incorporates transaction costs — unlike classical delta hedging which ignores them and then applies ad-hoc adjustments. The approach outperforms the Black-Scholes delta hedge on S&P 500 options data when transaction costs are non-trivial, precisely because it learns to trade off hedging precision against rebalancing costs.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3355706>`__

DeepTrader: A Deep Reinforcement Learning Approach for Risk-Return Balanced Portfolio Management with Market Conditions Embedding
---------------------------------------------------------------------------------------------------------------------------------

Zhicheng Wang, Biwei Huang, Shikui Tu, Kun Zhang, and Lei Xu (AAAI 2021) propose DeepTrader, a dual-module RL architecture for portfolio management that embeds macro market conditions into the allocation decision. The Asset Scoring Unit uses dilated CNN and attention mechanisms to score individual assets, while the Market Scoring Unit uses a graph convolutional network (GCN) to capture cross-asset relationships and assess overall market conditions. The market score dynamically adjusts long/short fund proportions — increasing cash allocation in bearish regimes and leverage in bullish ones. The reward function uses negative maximum drawdown rather than raw returns, promoting risk-aware behaviour.

Our summary: DeepTrader's main contribution is the market-condition embedding — most RL portfolio agents treat each rebalancing step independently, ignoring whether the market is in a bull or bear regime. By conditioning the policy on a learned market state, the agent can shift between aggressive and defensive allocations. The GCN component is particularly relevant for capturing sector rotations and contagion effects that propagate through asset correlation networks. The negative-max-drawdown reward is a practical improvement over Sharpe-based rewards, which can produce strategies with acceptable Sharpe but catastrophic drawdowns.

`Read the paper <https://ojs.aaai.org/index.php/AAAI/article/view/16144>`__

Reinforcement-Learning Based Portfolio Management with Augmented Asset Movement Prediction States
-------------------------------------------------------------------------------------------------

Y. Ye, H. Pei, B. Wang, P.-Y. Chen, Y. Zhu, J. Xiao, and B. Li (AAAI 2020) propose SARL (State-Augmented RL), which augments the standard RL portfolio state with predicted asset movement directions from a supervised learning module. The supervised component processes heterogeneous data sources (price, volume, news text) to generate movement predictions, which are then appended to the RL agent's state representation. This bridges the gap between supervised forecasting and RL-based allocation: the RL agent benefits from predictive signals without being constrained by them.

Our summary: SARL addresses a fundamental question — should you forecast first and then allocate, or learn allocation end-to-end? The answer here is "both": the supervised prediction module provides a useful prior about asset movements, but the RL agent retains the freedom to override these predictions based on portfolio-level considerations (transaction costs, correlation, risk constraints). Tested on Bitcoin and HighTech stock markets with 7 years of Reuters news data, the approach outperforms both pure-RL and pure-forecasting baselines.

`Read the paper <https://ojs.aaai.org/index.php/AAAI/article/view/5462>`__

An Application of Deep Reinforcement Learning to Algorithmic Trading
--------------------------------------------------------------------

Thibaut Theate and Damien Ernst (Expert Systems with Applications, 2021) propose TDQN (Trading DQN), a DQN variant adapted specifically for algorithmic trading that maximises the Sharpe ratio as its reward signal. The paper's methodological contribution is a rigorous performance assessment framework: artificial trajectory generation from limited historical data for training, proper train/validation/test temporal splits to avoid lookahead bias, and statistical significance testing of results. The approach is tested on 30 highly-liquid stocks with realistic transaction costs.

Our summary: this is one of the most methodologically careful RL-trading papers. Most RL-trading research suffers from inadequate evaluation — training and testing on the same market regime, ignoring transaction costs, or reporting only cherry-picked assets. Theate and Ernst address all of these: the artificial trajectory generation provides data augmentation without future information leakage, the three-way temporal split prevents overfitting, and the statistical tests determine whether outperformance is genuine or due to chance. The TDQN algorithm itself is straightforward (standard DQN with experience replay and target networks), but the evaluation framework is exemplary and should be the minimum standard for RL-trading research.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S0957417421000737>`__

Deep Direct Reinforcement Learning for Financial Signal Representation and Trading
-----------------------------------------------------------------------------------

Yue Deng, Feng Bao, Youyong Kong, Zhiquan Ren, and Qionghai Dai (IEEE Transactions on Neural Networks and Learning Systems, 2017) propose Deep Recurrent Reinforcement Learning (DRRL), combining deep learning for market condition sensing with recurrent RL for trading decision execution. The deep learning component extracts hierarchical features from raw market data (fuzzy representation of price, volume, and technical indicators), while the recurrent RL component learns a trading policy that accounts for temporal dependencies across decision steps. A task-aware backpropagation through time (BPTT) addresses the vanishing gradient problem in long trading sequences.

Our summary: this is one of the earliest papers to successfully combine deep feature extraction with RL for trading, predating the FinRL wave by several years. The key insight is that RL agents operating on raw price data struggle because the state space is too noisy; the deep learning component compresses market conditions into a low-dimensional, informative representation that makes the RL problem tractable. The fuzzy representation layer is an unusual but effective choice — it discretises continuous indicators into membership functions, providing a form of input regularisation.

`Read the paper <https://ieeexplore.ieee.org/document/7407387/>`__

Market Making via Reinforcement Learning
-----------------------------------------

Thomas Spooner, John Fearnley, Rahul Savani, and Andreas Koukorinis (AAMAS 2018) apply temporal-difference RL to the market-making problem using a high-fidelity limit order book simulation. The RL agent learns to dynamically adjust bid and ask quotes to maximise profit while controlling inventory risk through a custom reward function. The state representation uses tile coding for value function approximation, enabling efficient learning from the high-dimensional LOB state. The agent outperforms both fixed-spread benchmarks and online learning baselines.

Our summary: this paper demonstrates that RL can learn effective market-making policies in realistic environments — a practically important result because market making requires balancing multiple competing objectives (capturing spread, managing inventory, avoiding adverse selection) that are difficult to optimise analytically. The tile-coding approach is notably simpler than deep RL alternatives but achieves strong performance, suggesting that for market making the state representation matters more than the function approximator complexity. The key innovation is the asymmetrically dampened reward function that penalises inventory accumulation directionally, producing dramatically lower mean absolute position (near-zero inventory) compared to all benchmarks while maintaining positive PnL.

Data: 10 equities across 5 European venues (including HSBA.L, GSK.L, VOD.L, ING.AS, SAN.MC) from 4 sectors, 8 months of millisecond-resolution LOB data (January-August 2010), 5 levels of depth. Code: https://github.com/tspooner/rl_markets

Key metrics: the consolidated agent (SARSA + asymmetric dampening + LCTC state) achieves positive normalised daily PnL on 7/10 stocks (e.g. 15.43 on HSBA.L, 7.32 on GSK.L, 5.67 on SAN.MC in units of 10^4) while maintaining near-zero mean absolute position — outperforming both fixed-spread strategies and the MMMW online learning benchmark which suffers from excessive inventory (MAP 4,684-8,865 units).

`Read the paper <https://arxiv.org/abs/1804.04216>`__

Universal Trading for Order Execution with Oracle Policy Distillation
---------------------------------------------------------------------

Yuchen Fang, Kan Ren, Weiqing Liu, Dong Zhou, Weinan Zhang, Jiang Bian, Yong Yu, and Tie-Yan Liu (Microsoft Research; AAAI 2021) propose a teacher-student policy distillation framework for optimal order execution. An oracle teacher policy with access to perfect future information learns the theoretically optimal execution strategy, then distils this knowledge into a student policy that operates only on real-time market states. The framework bridges the gap between the noisy, partial information available in live markets and the optimal execution achievable with hindsight.

Our summary: the oracle distillation approach is elegant — rather than directly training an RL agent on noisy market data (where the reward signal is weak and delayed), the oracle teacher provides a clean supervision signal. The student learns "what would the optimal trader have done in this situation?" which is a much clearer learning objective than maximising long-term cumulative reward from scratch. This technique could be applied beyond execution to any trading problem where a hindsight-optimal policy can be computed.

Data: China A-shares market, minute-level price-volume data. Training: 3,566 instruments with 1,654,385 orders (January 2017-February 2019). Test: 855 CSI 800 instruments with 33,176 orders (May-June 2019). Code: https://seqml.github.io/opd/

Key metrics: OPD achieves 6.17 BPs price advantage (p < 0.01) versus TWAP baseline (0 BPs), outperforming DDQN (4.15 BPs) and PPO (2.52 BPs). Gain-loss ratio of 1.35 versus 1.07 for DDQN. All model-based methods (TWAP, Almgren-Chriss, VWAP) are outperformed by learning-based methods.

`Read the paper <https://arxiv.org/abs/2103.10860>`__

FinRL-Meta: Market Environments and Benchmarks for Data-Driven Financial Reinforcement Learning
------------------------------------------------------------------------------------------------

Xiao-Yang Liu et al. (NeurIPS 2022, Datasets and Benchmarks Track) address the critical infrastructure gap in financial RL research: the lack of standardised, realistic market environments and reproducible benchmarks. FinRL-Meta provides hundreds of market environments through an automated DataOps pipeline from real market data sources, with built-in handling of survivorship bias, data quality issues, and train/test temporal separation. The platform supports community benchmarking of RL algorithms across diverse market conditions.

Our summary: FinRL-Meta solves the reproducibility crisis in financial RL. Most papers use custom environments with undisclosed data processing, making comparison impossible. By providing standardised environments with consistent data pipelines, the platform enables apples-to-apples algorithm comparison — essential for determining whether reported improvements are genuine or artifacts of different data preprocessing. Published at NeurIPS (Datasets and Benchmarks Track), which validates its contribution to the field's infrastructure.

Data: 30 DJIA stocks from Yahoo Finance; training January 2009-June 2020, testing July 2020-March 2022. Supports 30+ data sources including Alpaca, WRDS, Binance, Polygon. Code: https://github.com/AI4Finance-Foundation/FinRL-Meta

Key metrics: ensemble strategy (A2C+PPO+DDPG with quarterly rolling window) achieves 25.9% annual return, Sharpe ratio 1.53, Calmar ratio 2.27, and max drawdown -11.4% on DJIA stocks — outperforming individual agents (A2C Sharpe 1.37, PPO 0.99, DDPG 0.88) and the DJIA index itself (Sharpe 1.32, 19.7% annual return).

`Read the paper <https://arxiv.org/abs/2211.03107>`__

Adversarial Deep Reinforcement Learning in Portfolio Management
---------------------------------------------------------------

Zhipeng Liang, Hao Chen, Junhao Zhu, Kangkang Jiang, and Yanran Li (2018) compare DDPG, PPO, and Policy Gradient for portfolio management on China A-shares and propose an adversarial training method that improves training efficiency and strategy robustness. The adversarial component introduces perturbations to the market environment during training, forcing the agent to learn policies that are robust to distribution shifts — a critical concern in financial markets where the training distribution rarely matches the deployment distribution.

Our summary: the adversarial training contribution is the paper's main value. Financial markets are non-stationary, and RL agents trained on historical data frequently fail when market dynamics change. By training against adversarially perturbed environments (Gaussian noise N(0, 0.002) added to price data), the agent learns strategies that degrade gracefully rather than catastrophically when the market regime shifts. The comparison of DDPG, PPO, and PG on the same Chinese market data also provides a useful practical guide for algorithm selection in Asian equity markets.

Data: China A-shares market, portfolios of 5 randomly selected assets with minimum 1,200 trading days history, ~2015-2018. Transaction cost 0.25% per trade. Code: https://github.com/qq303067814/Reinforcement-learning-in-portfolio-management-

Key metrics: across 25 experiments, adversarial training improves average daily return (t-test p = 0.0076, 99% confidence) and Sharpe ratio (p = 0.0338, 95% confidence) compared to non-adversarial training. PG agent statistically outperforms Uniform Constant Rebalanced Portfolio on both daily return (p = 0.039) and Sharpe ratio (p = 0.013). Best feature combination: closing + high prices.

`Read the paper <https://arxiv.org/abs/1808.09940>`__

No-Trade Bands vs Deep Hedging: Hedging Options Under Transaction Costs
----------------------------------------------------------------------

Under Black–Scholes, continuous rebalancing is theoretically optimal, but once trading frictions are introduced it becomes economically unrealistic: hedging reduces P&L variance while every rebalance incurs transaction costs, and their interplay creates a no-trade region whose width is governed by risk aversion. This post contrasts two ways of solving the problem. The classical Whalley & Wilmott approach analytically derives a no-trade band around the Black–Scholes hedge under GBM and small transaction-cost asymptotics — inside the band the expected variance reduction is too small to justify trading costs, so the hedge is left unchanged, and as maturity approaches Gamma concentration forces reactions to ever-smaller price moves, collapsing the band.

Differentiable Deep Hedging reformulates hedging as an end-to-end differentiable stochastic control problem closely related to reinforcement learning and policy optimization: a neural network learns an inventory-aware hedge policy directly from simulated market states, with transaction costs and terminal P&L accumulated pathwise on the forward pass and gradients of terminal risk backpropagated to optimize the policy. Strikingly, under similar GBM assumptions and a variance-minimization objective, the learned hedge/no-hedge regions resemble the classical Whalley–Wilmott geometry even though the network is never given those boundaries. The deep approach generalises further — the market state can include realized volatility, order flow, liquidity, spreads, and latent regimes; it extends beyond Black–Scholes (e.g. wider no-trade regions in mean-reverting markets); and alternative objectives such as CVaR yield different hedge geometries. The trade-offs are real: it is computationally expensive, sensitive to training assumptions, prone to overfitting, and exposed to the simulation-to-reality gap, though recent work pushes toward ambiguity-averse and distributionally robust policies.

By Sofien Kaabar, CFA (crediting Alexander Nevolin as the source).

`Read the post <https://www.linkedin.com/posts/sofienkaabar_under-blackscholes-continuous-rebalancing-share-7467650816829652992-EVti/>`__

Code Repositories
-----------------

TensorTrade
^^^^^^^^^^^

Open-source RL framework for training, evaluating, and deploying robust trading agents. TensorTrade provides a modular component architecture with pluggable exchanges, action schemes, and reward schemes, enabling rapid prototyping of RL trading strategies. Integrates with Stable Baselines for algorithm selection (PPO, A2C, DQN) and supports both backtesting and live trading on stocks and crypto. The modular design means each component (data feed, broker, reward function, action space) can be swapped independently, which is essential for systematic experimentation.

Our summary: TensorTrade is the most mature general-purpose RL trading framework outside the FinRL ecosystem. Its main advantage is the clean separation of concerns — the environment, agent, and evaluation components are fully decoupled, making it straightforward to test the same agent across different markets or the same market with different reward functions. For practitioners, this is the closest thing to a production-ready RL trading toolkit. The 6,250 stars and active maintenance (last push February 2026) reflect genuine community adoption. Apache-2.0 license.

`View repository <https://github.com/tensortrade-org/tensortrade>`__

ElegantRL
^^^^^^^^^

Massively parallel deep reinforcement learning library that serves as the algorithm layer for the FinRL ecosystem. ElegantRL implements a comprehensive set of single-agent algorithms (DDPG, TD3, SAC, PPO, DQN, Double DQN, D3QN) and multi-agent algorithms (QMIX, VDN, MADDPG, MAPPO, MATD3), with scaling support for hundreds of GPU nodes. The library uses Isaac Gym-style vectorised environments for parallel training, enabling the throughput needed for financial RL where sample efficiency is critical due to limited historical data.

Our summary: ElegantRL addresses the computational bottleneck in financial RL — training agents on realistic market environments requires millions of episodes, and single-threaded simulation is prohibitively slow. The multi-agent support (QMIX, MAPPO) is particularly relevant for market simulation research where multiple RL agents interact in a shared order book. 4,328 stars, active through February 2026. Python, custom license.

`View repository <https://github.com/AI4Finance-Foundation/ElegantRL>`__

Deep Hedging (Official Implementation)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Official implementation of the vanilla Deep Hedging engine by Hans Buehler (J.P. Morgan), the lead author of the seminal Deep Hedging paper. The repository provides sample notebooks demonstrating the framework for hedging derivatives portfolios under market frictions using deep reinforcement learning. This is the reference implementation that practitioners and researchers use to reproduce and extend the Deep Hedging results.

Our summary: this is the canonical codebase for Deep Hedging — written by the paper's author at J.P. Morgan. The Jupyter notebook format makes it accessible for experimentation, though the code is conceptual rather than production-grade. For anyone implementing deep hedging in practice, this is the starting point. 339 stars, GPL-3.0 license, last push January 2026.

`View repository <https://github.com/hansbuehler/deephedging>`__

AlphaTrade (JAX-LOB)
^^^^^^^^^^^^^^^^^^^^

First GPU-accelerated limit order book simulator designed specifically for large-scale reinforcement learning training. AlphaTrade uses JAX to process thousands of order books in parallel on GPU, achieving up to 75x faster per-message processing compared to CPU-based LOB simulators. The simulator supports end-to-end RL training for optimal execution strategies directly on GPU without CPU-GPU data transfer bottlenecks. Published at ACM ICAIF 2023.

Our summary: the computational cost of realistic LOB simulation has been the primary bottleneck preventing RL agents from achieving sufficient training data for order execution and market making. AlphaTrade removes this bottleneck by moving the entire simulation-training loop to GPU. The 75x speedup is transformative — it enables the kind of large-scale experimentation needed to determine whether RL execution agents genuinely outperform TWAP/VWAP baselines or are merely overfitting to specific market conditions. 141 stars, active through March 2026.

`View repository <https://github.com/KangOxford/AlphaTrade>`__

JaxMARL-HFT
^^^^^^^^^^^^

First GPU-accelerated open-source multi-agent reinforcement learning environment for high-frequency trading on market-by-order data. Built on top of JAX-LOB, JaxMARL-HFT enables training multiple interacting agents (order execution + market making) in a shared LOB environment with up to 240x training speedup and 350K environment steps per second. Uses IPPO (Independent Proximal Policy Optimization) for multi-agent training. Published at ACM ICAIF 2024.

Our summary: multi-agent RL for HFT is arguably the most realistic formulation of the market making and execution problems — real markets have multiple strategic agents interacting, and single-agent RL ignores the game-theoretic dynamics. JaxMARL-HFT makes this computationally tractable for the first time. The 240x speedup over CPU baselines enables research that was previously infeasible. 56 stars, Apache-2.0 license, active through March 2026.

`View repository <https://github.com/vmohl/JaxMARL-HFT>`__

PGPortfolio
^^^^^^^^^^^

Reference implementation of "A Deep Reinforcement Learning Framework for the Financial Portfolio Management Problem" (Jiang, Xu, Liang, 2017) — one of the most cited papers in DRL portfolio management. The repository implements the Ensemble of Identical Independent Evaluators (EIIE) topology with Policy Gradient optimisation, Portfolio-Vector Memory (PVM), and Online Stochastic Batch Learning (OSBL). Tested on cryptocurrency markets with 30-minute trading intervals.

Our summary: PGPortfolio is the foundational implementation for policy-gradient portfolio management. The EIIE architecture — where each asset is evaluated by an identical but independently parameterised network — became the standard design pattern for DRL portfolio agents. The 1,850 stars reflect its influence. While the code is no longer actively maintained (last push 2021), the architecture and training methodology remain relevant as a baseline. GPL-3.0 license.

`View repository <https://github.com/ZhengyaoJiang/PGPortfolio>`__

TDQN: An Application of Deep Reinforcement Learning to Algorithmic Trading
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Official experimental code for the TDQN (Trading Deep Q-Network) paper by Thibaut Theate and Damien Ernst. The repository implements the complete evaluation framework described in the paper: artificial trajectory generation for data augmentation, proper temporal train/validation/test splits, statistical significance testing, and Sharpe ratio maximisation as the reward function. Tested on 30 highly-liquid stocks with transaction costs.

Our summary: this implementation is valuable not just for the TDQN algorithm but for the rigorous evaluation methodology — it is one of the few RL trading codebases that implements proper temporal validation and statistical testing out of the box. Any researcher building an RL trading system should use this evaluation framework as a minimum standard. 214 stars, Python.

`View repository <https://github.com/ThibautTheate/An-Application-of-Deep-Reinforcement-Learning-to-Algorithmic-Trading>`__

A Tutorial on Thompson Sampling
-------------------------------

This monograph by Daniel Russo, Benjamin Van Roy, Abbas Kazerouni, Ian Osband and Zheng Wen ("A Tutorial on Thompson Sampling," *Foundations and Trends in Machine Learning* 11(1):1-96, 2018; arXiv:1707.02038) is the standard reference for Thompson sampling — the Bayesian algorithm for online sequential decision-making that underlies the multi-armed-bandit framing of strategy selection and capital allocation. Thompson sampling maintains a posterior over each action's payoff and, at each step, samples once from each posterior and plays the best sampled arm, which automatically balances exploiting what is currently known against exploring to gather information. The tutorial covers the core algorithm, why it works, and practical approximate posterior-sampling methods (Laplace approximation, MCMC, and the bootstrap) for the non-conjugate cases that arise in practice.

Our summary: for a systematic trader this is the entry point to treating "which of my strategies should get capital right now?" as a bandit problem. Rather than hard-switching on recent performance, Thompson sampling allocates in proportion to the posterior probability that each strategy is best — naturally exploring uncertain-but-promising strategies while concentrating on proven ones, and gracefully handling non-stationarity. Note the tutorial itself is general (it does not cover trading); the trading/allocation application is developed in companion work such as Zhu et al. (2019) below. Read this for the mechanism and the approximate-sampling toolbox, then adapt the reward model to your P&L.

Data and code: a tutorial monograph with worked examples (news recommendation, shortest path, etc.); accompanying code is referenced in the text. No trading data.

Key metrics: not applicable — a methods tutorial. Its value is the algorithm, the regret intuition, and the practical posterior-approximation recipes.

`Read the paper <https://arxiv.org/abs/1707.02038>`__

Adaptive Portfolio by Solving Multi-armed Bandit via Thompson Sampling
----------------------------------------------------------------------

This paper by Mengying Zhu, Xiaolin Zheng, Yan Wang, Yuyuan Li and Qianqiao Liang (2019, arXiv:1911.05309; IJCAI) applies Thompson sampling directly to portfolio selection by framing classic allocation strategies as the arms of a multi-armed bandit. Because Markowitz mean-variance optimization is fragile to parameter estimation and naive baselines (equal-weight, value-weight) sometimes win in particular periods, the authors treat several classic strategies as "strategic arms" and use Thompson sampling to choose among them online, maximizing reward through the exploration-exploitation trade-off. They add a reward function parameterized by the investor's risk preference so the same machinery adapts to different investment styles.

Our summary: this is the practitioner-facing complement to the Russo et al. tutorial — a concrete instance of Bayesian-bandit capital allocation *across strategies* rather than across assets. The "strategies-as-arms" design is exactly the pattern a systematic desk wants: stop trying to forecast which model is best and instead let posterior sampling rotate capital toward whichever strategic arm is currently winning, adapting as regimes shift. The evaluation is on equity-market datasets rather than crypto, so treat it as a transferable template; whether Bayesian-bandit allocation beats simpler heuristics (equal-weight, momentum-of-strategies) on live crypto books is still an open question worth testing.

Data and code: experiments on representative real-world equity-market datasets; no public code released.

Key metrics: the authors report superiority of the Thompson-sampling portfolio strategy across multiple real-world datasets on a range of evaluation criteria (return and risk-adjusted measures) versus classic single-strategy baselines; specific Sharpe/return tables are dataset-dependent and reported in the paper.

`Read the paper <https://arxiv.org/abs/1911.05309>`__

Multi-Agent Reinforcement Learning for Market Making: Competition without Collusion
-----------------------------------------------------------------------------------

This paper by Ziyi Wang, Carmine Ventre and Maria Polukarov (King's College London), published at ACM ICAIF 2025 (arXiv:2510.25929), asks whether independently trained market-making bots learn to collude when they share a market. The authors build a hierarchical multi-agent reinforcement learning framework with three functional layers: a top-layer adversary that perturbs volatility and order-arrival intensity to simulate external uncertainty; a mid-layer Agent A, a self-interested market maker trained to maximise inventory-penalised PnL under that adversarial stress; and a bottom layer of competitors — Agent B1 (self-interested, maximises its own PnL), Agent B2 (competitive, trained in a zero-sum setting to minimise its opponent's PnL), and a hybrid Agent B* carrying a learnable modulation parameter omega that interpolates between the two objectives. All agents are trained with PPO via Stable-Baselines3 in a synthetic high-frequency environment with stochastic order flow, probabilistic execution and per-side inventory limits, and critically they observe only their own inventory, cash and the global price — never each other's state or actions.

Beyond aggregate PnL, the paper's main contribution is a suite of interaction-level metrics designed to detect emergent coordination: a herding ratio (synchronous quoting), bid/ask quote distances, inventory divergence, joint drawdown ratio and fill overlap ratio. These are what let the authors distinguish genuine tacit collusion from mere co-existence.

Our summary: the headline result is a negative one, and it is the useful part. Across every pairing tested the herding ratio is exactly 0.000 and quote distances stay wide — there is no evidence of collusion, in sharp contrast to the Calvano et al. (2020) retail-pricing results where Q-learning agents did learn cartel behaviour. The authors attribute this to market structure rather than to agent design: the simulated mid-price follows an exogenous stochastic process, so market makers cannot manipulate price the way retail pricing agents can, and the incentive to collude never materialises. What emerges instead is role differentiation. The zero-sum Agent B2 wins by "paying for priority" — quoting far tighter than its rival (aggressiveness 1.482 vs Agent A's 2.524), sacrificing per-trade margin to capture order flow — and this crowds A down to 16.2% execution share. That aggression tightens the market spread (4.007 vs 4.959 solo), so systemic liquidity improves, but the combined PnL of the pair (342.4) falls well below what A earned alone (506.5): adversarial pressure destroys value even as it improves execution quality. The hybrid B* is the more interesting agent, settling at mean omega ~0.697 (a self-interested lean) and taking 67% market share while leaving its counterpart materially better off than B2 does. For anyone deploying competing RL market makers, the practical read is that reward shaping, not agent capability, determines whether the market ends up efficient-but-fragile or merely crowded.

Two caveats worth weighing. The environment is entirely synthetic with an exogenous price process — the very assumption the authors credit for the absence of collusion — so the no-collusion finding is a property of this market design and does not transfer to venues where market-maker quotes actually move the price. And the reported Sharpe ratios are a per-step PnL mean-over-standard-deviation, not an annualised figure, so they are not comparable to strategy Sharpes quoted elsewhere in this collection.

Data and code: no public code release and no real market data — all results come from the authors' synthetic limit-order-flow simulator (lambda = 400, sigma = 1.1 in the fixed regime; lambda in [300,500] and sigma in [0.2,2.0] under adversarial control). Trained with PPO on Stable-Baselines3.

Key metrics: solo, Agent A earns mean PnL 506.49 (Sharpe 1.749) in a fixed market and 626.42 (Sharpe 1.746) under adversarial control — roughly 24% higher PnL with stable risk-adjusted performance, evidence of genuine generalisation. In head-to-head play, A vs B1 gives 192.70 / 274.56 with market shares 0.373 / 0.627; A vs B2 collapses to 81.48 / 260.95 with shares 0.162 / 0.836 and A's Sharpe dropping to 1.639; B1 vs B2 gives 104.63 / 233.72 with shares 0.243 / 0.756. Against the hybrid, A vs B* is 172.47 / 285.46 (shares 0.329 / 0.671) and B1 vs B* is 215.02 / 218.83 (shares 0.471 / 0.526) — near-parity. Joint drawdown ratio rises from 0.104 (A-B1) to 0.153 (A-B2), and the herding ratio is 0.000 in every heterogeneous pairing, versus 0.467 in the symmetric B1-vs-B1 control.

Added after a search for the two ACM ICAIF 2025 publications claimed by `Stratwise <https://stratwise.ai/#team>`__; those specific papers could not be located in the ICAIF 2025 proceedings, Crossref, OpenAlex, DBLP or arXiv, and this is an unrelated genuine ICAIF 2025 paper on the same topic.

`Read the paper <https://arxiv.org/abs/2510.25929>`__

Financial Context-Rich Strategy for Actor-Critic based Agents: A Deep Reinforcement Learning Approach for Stock Trading
-----------------------------------------------------------------------------------------------------------------------

This paper tests five actor-critic deep reinforcement learning agents (A2C, PPO, DDPG, TD3 and SAC) trading five large Indian stocks under three setups: no sentiment, partial infusion (a FinBERT news sentiment score in the state) and deep infusion (sentiment in both state and reward). The authors report that agents combining policy optimisation with Q-learning improve under deep infusion, led by DDPG, with TD3 as the exception. A first-page note says the paper is in press and received the Best Paper Award at BAMS-ORSI 2024.

The base reward is the change in asset value over the step (Eq. 3). Deep infusion adds r_avg, the mean across stocks of each stock's price change multiplied by its daily inclination score, an average of signed FinBERT headline scores (Eqs. 4-7). Eq. 7 has no position term and no weighting coefficient. Our inference: a flat agent earns the same bonus as a fully invested one, and since the paper describes no market impact, the agent cannot influence this term through its trades. The authors do not discuss this, and attribute TD3's decline to increased variability in the reward signal.

The paper says A2C "remained consistent" from partial to deep infusion, yet its annual return drops from 0.61 to 0.26. The abstract says "significantly", but the paper reports no statistical test or repeated seeds, and covers a single trading year.

The tables and figures disagree, and the paper does not comment on it. In Figure 6, the with-sentiment curves for A2C and PPO end near the 1.8 and 1.6 ticks of a 1e6 axis, from 1 million INR, while Table 4 gives annual returns of 0.26 and 0.25. The without-sentiment curves end near the 1.5 tick for A2C and the 1.1 tick for SAC, against 0.16 and 0.34 in Table 2 (our chart readings). The DDPG and TD3 curves and the SAC with-sentiment curve do match their table values. If the figures are right, the finding that deep infusion mainly helps Q-learning agents does not follow.

**Data and code.** Daily Yahoo Finance data for Reliance, Adani Ports, Bharti Airtel, HDFC Bank and ICICI Bank, January 2019 to June 2024, plus Google RSS news headlines (1 to 10 per day). Trading runs June 2023 to June 2024 from 1 million INR. The paper links no code repository. It gives no training window, hyperparameter values or transaction cost level (Figure 2 lists transaction cost under reward, but Eqs. 3 and 7 have no such term), and does not call the trading year out-of-sample, so results cannot be reproduced from the paper alone.

**Key metrics.** The paper reports annual return, annual volatility, Sharpe ratio, stability and max drawdown per agent as fractions, with no win rate and no buy-and-hold or index benchmark. Sequences below run no sentiment, partial infusion, deep infusion.

- DDPG with deep infusion (Table 4): annual return 0.70, Sharpe ratio 2.75, stability 0.95, max drawdown -0.07, the highest return and Sharpe ratio in the paper's tables.

- DDPG without sentiment (Table 2): annual return 0.31, Sharpe ratio 2.09, stability 0.83, max drawdown -0.09.

- PPO without sentiment (Table 2): annual return 0.45, Sharpe ratio 2.50, stability 0.91, max drawdown -0.06, the best of the five agents on all four.

- PPO with sentiment: annual return 0.26 and Sharpe ratio 1.32 (partial), 0.25 and 1.24 (deep).

- TD3 annual return 0.28, 0.63, 0.33, with Sharpe ratio 1.40, 2.46, 1.78.

- A2C annual return 0.16, 0.61, 0.26, with Sharpe ratio 1.06, 2.36, 1.23.

- SAC annual return 0.34, 0.41, 0.46, with Sharpe ratio 2.14, 2.01, 2.02, so its Sharpe ratio stays below the no-sentiment level.

- Annual volatility ranges from 0.14 (DDPG, SAC) to 0.19 (TD3) without sentiment, and from 0.17 (TD3) to 0.21 (A2C) with deep infusion.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2114969324376957207>`__, who argues that the additional reward depends on price changes and sentiment, rather than on how much of each asset the agent holds or trades. Eqs. 4-7 support this for r_avg, while the base term in Eq. 3 is the change in asset value, which does reflect holdings.

By Hrishikesh Singh, Aarti Sharma and Millie Pant.

`Read the paper <https://arxiv.org/abs/2610.32237>`__

FinRL: A Deep Reinforcement Learning Library for Automated Stock Trading in Quantitative Finance
------------------------------------------------------------------------------------------------

Xiao-Yang Liu, Hongyang Yang, Qian Chen, Runjia Zhang, Liuqing Yang, Bowen Xiao and Christina Dan Wang present FinRL, an open-source Python library for training deep reinforcement learning (DRL) stock trading agents. The paper appeared at the Deep Reinforcement Learning Workshop of NeurIPS 2020 (arXiv 2011.09607). It is aimed at beginners. It asks how to cut the error-prone work of building market environments, training agents and backtesting them. The library has three layers. The bottom layer is a set of OpenAI Gym trading environments built from historical data for NASDAQ-100, DJIA, S&P 500, HSI, SSE 50 and CSI 300, at daily, hourly or minute granularity. The middle layer wraps DQN, DDPG, multi-agent DDPG, PPO, SAC, A2C and TD3 from OpenAI Baselines and Stable Baselines. The top layer has three demonstrations: single stock trading, multiple stock trading and portfolio allocation.

Our summary: the agent's state holds the cash balance, share holdings, open, high, low and close prices, volume and technical indicators such as MACD and RSI. An action is a number of shares to buy or sell, from −k to k. The built-in rewards are the change in portfolio value, the log return and the Sharpe ratio, and users can add their own. Transaction costs can be a flat fee per trade or a per-share rate. The paper calls 0.1% and 0.2% the most common rates. A bid-ask spread can be added to the closing price. A turbulence index, the Mahalanobis distance of current returns from their history, can stop buying and sell holdings once it crosses a threshold. The library uses a train, validation and test split with optional rolling retraining. Backtests run through pyfolio. The baselines are buy-and-hold, mean-variance, minimum-variance, momentum and equal weight. The paper describes software. It does not test whether DRL trading works. The demonstration results come from one test window, January 2019 to September 2020, which includes the COVID-19 crash. The paper does not state the training period, the transaction cost used, the number of training runs or the random seeds, and it reports no significance tests. In the single-stock table, the PPO agent trading SPY earned less than the S&P 500 index, 14.89% a year against 17.81%. Its higher :term:`Sharpe` ratio comes from much lower volatility, 9.63% against 27.00%. The minimum-variance baseline had almost the same volatility as the DJIA index, 26.21% against 28.63%, so it is a weak benchmark. For a systematic trader, FinRL is a quick way to get a working DRL trading loop with standard metrics and baselines. Its headline numbers are examples, not evidence that DRL adds value. The later FinRL-Meta paper in this collection adds standardised data pipelines and benchmarks on top of this library.

Data and code: the single-stock demonstration trades SPY, QQQ, GOOGL, AMZN, AAPL and MSFT with PPO, starting from $100,000. The multiple-stock and portfolio allocation demonstrations trade the 30 DJIA constituents with DDPG and TD3, starting from $1,000,000. The test period is 1 January 2019 to 23 September 2020. The paper does not name the data source or the bar frequency used in these demonstrations. Agents build on OpenAI Baselines and Stable Baselines, and the tutorials are Jupyter notebooks. The code was released as AI4Finance-LLC/FinRL-Library, which now redirects to `GitHub <https://github.com/AI4Finance-Foundation/FinRL>`__.

Key metrics: single-stock PPO results (Table 1), given as annualised return, annualised volatility, Sharpe ratio and :term:`Maximum Drawdown`. SPY: 14.89%, 9.63%, 1.49 and 20.93%. QQQ: 32.33%, 27.51%, 1.16 and 28.26%. GOOGL: 37.40%, 33.41%, 1.12 and 27.76%. AMZN: 44.94%, 29.62%, 1.40 and 21.13%. AAPL: 36.88%, 25.84%, 1.35 and 22.47%. MSFT: 36.49%, 33.41%, 1.10 and 28.11%. The S&P 500 index: 17.81%, 27.00%, 0.74 and 33.92%. The SPY agent ended with $127,044 against $133,402 for the index. Table 2 gives two figures for each DRL agent, which we read as multiple stock trading and portfolio allocation. TD3 returned 21.40% and 17.61%, with volatility of 14.60% and 17.01%, Sharpe ratios of 1.38 and 1.03, and maximum drawdowns of 11.52% and 12.78%. DDPG returned 20.34% and 15.81%, with volatility of 15.89% and 16.60%, Sharpe ratios of 1.28 and 0.98, and drawdowns of 13.72% and 13.68%. The minimum-variance portfolio returned 8.38% with 26.21% volatility, a Sharpe ratio of 0.44 and a 34.34% drawdown. The DJIA index returned 10.61% with 28.63% volatility, a Sharpe ratio of 0.48 and a 37.01% drawdown.

By Xiao-Yang Liu, Hongyang Yang, Qian Chen, Runjia Zhang, Liuqing Yang, Bowen Xiao and Christina Dan Wang. Columbia University, AI4Finance LLC, Ion Media Networks, Imperial College London and New York University Shanghai.

`Read the paper <https://arxiv.org/abs/2011.09607>`__

Deep Reinforcement Learning that Matters
----------------------------------------

Peter Henderson, Riashat Islam, Philip Bachman, Joelle Pineau, Doina Precup and David Meger (AAAI 2018, Proceedings of the AAAI Conference on Artificial Intelligence 32(1); arXiv 1709.06560) ask how far reported deep reinforcement learning results can be trusted. They rerun four widely used policy gradient algorithms, TRPO, PPO, DDPG and ACKTR, on MuJoCo continuous-control tasks from OpenAI Gym. They change one factor at a time: network size and activation function, reward scale, random seed, test environment and code implementation. They then try bootstrap confidence intervals, power analysis and significance tests as reporting tools. The paper contains no finance. It matters for trading research because RL trading papers use the same algorithms, often the same libraries, and the same reporting habits.

Our summary: each configuration is run with five random seeds for 2 million timesteps. The score is the average return over the last 100 trajectories. Network architecture and activation function change results a great deal, and the best choice differs between algorithms and environments. Reward rescaling matters for DDPG. In one example it fails to learn with scales below 0.01, and layer normalisation changes the effect. Random seeds alone can produce different results. Ten TRPO runs with the same hyperparameters, split into two groups of five, gave learning curves that a t-test separated with p = 0.0016. The choice of environment decides which algorithm looks best. DDPG leads on the stable HalfCheetah task but falls behind on the less stable Hopper, where it settles for staying alive until the episode ends. On Swimmer, a return of about 130 comes from a local optimum where the agent curls up and flails, so a rising learning curve does not prove the agent learned the intended behaviour. Public implementations of the same algorithm with the same hyperparameters give very different results. The authors' literature review finds papers that report only the best N of several runs, or average fewer than five runs. Their recommendations are to report every hyperparameter, implementation detail, setup choice and evaluation method. Baseline implementations should match the results of the original code. Many seeds should be run, and gains should be checked with confidence intervals and significance tests. Bootstrap power analysis can help choose how many runs are needed. For anyone considering RL for trading, the point carries over directly. A backtest :term:`Sharpe` ratio from one trained agent is one draw from a distribution over seeds and hyperparameters. A paper that reports one run, or the best of several, against untuned rule-based baselines tells you little. Before believing that one agent beats another, or beats a simple strategy, train it across many seeds, report the spread of out-of-sample results, tune the baselines with the same effort, and test the difference. In markets the problem is probably worse than in simulators, because there is one historical path, the signal-to-noise ratio is low and test windows are short (our inference). Caveat: the experiments are 2017 robotics simulations on the v1 Gym environments. The algorithm rankings say nothing about markets. The lesson is about method.

Data and code: the environments are Hopper-v1, HalfCheetah-v1, Walker2d-v1 and Swimmer-v1 from OpenAI Gym with the MuJoCo simulator. Most experiments use the OpenAI Baselines implementations. The codebase comparison adds the original TRPO code, the rllab TensorFlow TRPO, the rllab Theano DDPG and the rllab++ DDPG. Network sizes are (64, 64), (100, 50, 25) and (400, 300). Activations are tanh, ReLU and Leaky ReLU, with ELU used for ACKTR instead of Leaky ReLU. The supplement lists the hyperparameters, trial counts and metrics reported in earlier papers. The code is on `GitHub <https://github.com/Breakend/DeepReinforcementLearningThatMatters>`__.

Key metrics: with a (400, 300) policy network, PPO scored 61 ± 33 on Hopper against 2,790 ± 62 with (64, 64). On HalfCheetah the figures were −1,180 ± 444 and 2,201 ± 323. With large networks, the KL divergence of PPO policy updates was on average 33.52 times higher than with (64, 64). In the seed experiment, the two groups of five TRPO runs differed with t = −9.0916 and p = 0.0016. Bootstrap means and 95% intervals on HalfCheetah were 5,037 (3,664 to 6,574) for DDPG, 3,888 (2,288 to 5,131) for ACKTR, 1,254.5 (999 to 1,464) for TRPO and 3,043 (1,920 to 4,165) for PPO. On Hopper they were 1,632 (607 to 2,370), 2,546 (1,875 to 3,217), 2,965 (2,854 to 3,076) and 2,715 (2,589 to 2,847). On Walker2d they were 1,582 (901 to 2,174), 2,285 (1,246 to 3,235), 3,072 (2,957 to 3,183) and 2,926 (2,514 to 3,361). On Swimmer they were 31, 50, 214 and 107. With the same (64, 64) policy on HalfCheetah, three TRPO codebases scored 1,939 ± 140, 834 ± 317 and 205 ± 256. Three DDPG codebases scored 4,198 ± 606, 2,771 ± 535 and 1,573 ± 385. On Walker2d, ACKTR beat DDPG on average, but the gap was not significant: t = 1.03 (p = 0.334), KS = 0.40 (p = 0.697), and the bootstrapped difference was 44.47% with a 95% interval of −80.62% to 111.72%. Among the papers reviewed, trial counts included the top 5 runs, 3 to 9 runs, 3 runs, and the top 2 or top 3 runs.

By Peter Henderson, Riashat Islam, Philip Bachman, Joelle Pineau, Doina Precup and David Meger. McGill University and Microsoft Maluuba, Montreal.

`Read the paper <https://doi.org/10.1609/aaai.v32i1.11694>`__

A Review of Reinforcement Learning in Financial Applications
------------------------------------------------------------

Yahui Bai, Yuhe Gao, Runzhe Wan, Sheng Zhang and Rui Song survey reinforcement learning in market making, portfolio management and optimal execution. The paper is published in the Annual Review of Statistics and Its Application 12 (2025), pages 209-232 (arXiv 2411.12746). Besides the survey, it runs a small meta-analysis of published results. Papers use different markets, periods, costs and baselines, so the authors define an "RL Premium" to compare them. It is the RL method's Sharpe ratio minus the Sharpe ratio of the strongest non-RL baseline in the same paper, divided by that baseline Sharpe ratio. For portfolio management, they ask whether the premium depends on the number of state features, the number of assets, the reward design, the length of the training period, whether training covers the Great Recession, and the algorithm (policy gradient against DQN). For market making, they define the premium with PnL instead of the Sharpe ratio.

Our summary: in portfolio management, none of the factors tested has a statistically significant effect on the premium. In places the text reads more into the figures than their p-values support. It says shaped rewards give a "noticeable improvement" (p = 0.120) and that RL models "perform well when the action space is extensive" (p = 0.362). Premiums outside the 5% to 95% quantiles were dropped as outliers, and studies with more than 100 assets were excluded. The authors' disclaimer says each factor is tested on its own, confounders are not controlled, and the results should not be taken as conclusive. The premium is built from what each paper chose to report, against baselines each paper chose, and nothing corrects for papers being published only when RL wins. In our reading of Figure 2, almost every retained experiment shows a positive premium. The analysis therefore describes reported wins. It does not show that RL beats non-RL methods out of sample. A ratio of :term:`Sharpe` ratios is also unstable when the baseline Sharpe ratio is near zero, and it changes meaning when the baseline is negative (our inference). The paper's own example shows the problem. A baseline Sharpe ratio of 0.012 against 0.087 for RL gives a premium of 6.25. The realism check is more useful. In our reading of Figure 3a, about 80% of the surveyed papers assume zero slippage or do not discuss it. The text says the most common transaction cost is 0.2% to 0.3%, but in our reading of Figure 3b the tallest bar is at zero cost. The authors note that replaying historical prices is a valid simulator only if the agent's trades do not move the market. That holds roughly for small portfolio trades but not for optimal execution, where many papers still ignore market impact. Other challenges they list are heavy-tailed returns, non-stationarity (which no surveyed paper treats formally), the Markov assumption, explainability and robustness. Their suggested directions are offline RL, model-based RL, multi-agent RL, risk-sensitive RL and shared benchmarks. For a crypto trader considering RL, the review is a checklist of design choices and reporting gaps. Its main use is as a warning: published RL premiums come from frictionless assumptions and self-chosen baselines.

Data and code: the inputs are the surveyed papers themselves. The appendix tables list 37 papers by state variables, action, reward and algorithm, grouped under portfolio management, optimal execution and market making. They include Jiang et al. (2017), whose EIIE network allocates across cryptocurrencies. The paper treats each experimental setting as a separate data point but does not state how many settings enter each regression. No code or extracted data set is released.

Key metrics: in portfolio management, regressing the premium on the number of state features gives a slope of 0.171 (p = 0.499). On the number of assets the slope is 0.010 (p = 0.362). On training length in years the slope is 0.023 (p = 0.591). A t-test of shaped rewards against plain return rewards gives p = 0.120. Training that covers the Great Recession against training that does not gives p = 0.604. Policy gradient against DQN gives p = 0.640. In market making, regressing the PnL-based premium on the number of state features gives a slope of 0.263 (p = 0.474). The authors call the R-learning premium significantly higher than those of Q-learning and SARSA, but they report no p-value for this. The worked example from Jiang et al. (2017) uses a strongest-baseline Sharpe ratio of 0.012 and an RL Sharpe ratio of 0.087, for a premium of 6.25.

By Yahui Bai and Yuhe Gao (Department of Statistics, North Carolina State University), and Runzhe Wan, Sheng Zhang and Rui Song (Amazon, Seattle).

`Read the paper <https://doi.org/10.1146/annurev-statistics-112723-034423>`__

The Evolution of Reinforcement Learning in Quantitative Finance: A Survey
------------------------------------------------------------------------

Nikolaos Pippas, Elliot A. Ludvig and Cagatay Turkay (University of Warwick) review 167 publications on reinforcement learning in quantitative finance. The survey was published in ACM Computing Surveys 57(11), 2025 (arXiv:2408.10932). The papers were found through Google Scholar keyword searches and by following references ("snowballing"). They span 1996 to 2022, and only 27.5% were published before 2016. The authors take each part of an RL agent in turn: the algorithm family, the environment and state features, the action space and the reward. For each part they collect the choices the literature has made. They then cover applications: portfolio management, options and hedging, order execution, market making, end-to-end trading systems and asset allocation. The paper closes with a critique of evaluation practice and a list of open research directions.

Our summary: this is a map of the literature, not a benchmark. It runs no new experiments. Its most useful part for a practitioner is the Discussion section. There the authors note that RL agents in the surveyed papers "generally exceeded their respective benchmarks", and then explain why those results are hard to trust. Benchmarks are often fed a different information set than the RL agent. Reported Sharpe ratios are sometimes far beyond what is plausible. The authors suggest look-ahead bias as one cause: the agent observes prices at time t and trades at the same time t. Single-stock studies often pick survivors such as Apple. The field also tends to treat RL as an engineering problem and to stack network architectures, which makes it hard to tell which parts matter. Few papers check whether an RL strategy still has alpha after controlling for known factors. Other findings: most papers assume the agent has no market impact. Transaction costs are usually fixed, with certain execution and no varying spreads. Value-based methods allow only a few discrete actions, usually buy, hold or sell. Volatility is rarely used as a state feature. Profit-based rewards are the most common, followed by risk measures such as the Sharpe ratio and the Differential Sharpe Ratio. For a systematic crypto trader thinking about RL, this survey is a good checklist of the design choices and the evaluation traps. It is not evidence that RL works. Crypto appears only in a few of the surveyed papers.

Data and code: a literature survey with no data or code. Appendix tables list the time frequency, assets, features, actions and rewards of the 15 most-cited papers in the sample, as of October 2022. The lead author declares that he works for HSBC Asset Management, which partly funded the research.

Key metrics: 167 publications reviewed, covering 1996 to 2022, with 27.5% from before 2016. Table 1 classifies papers by algorithm, and a paper can appear more than once. The counts are DQN 37, Q-learning 36, SARSA 10, recurrent reinforcement learning (RRL) 31, policy gradient 13, REINFORCE 5, DDPG 14, PPO 14, DPG 6, A2C 4, TRPO 2 and model-based methods 3. Value-based methods are the most studied group, followed by policy-based, actor-critic and model-based methods. The paper gives two examples of implausible reported :term:`Sharpe` ratios: 21.2 in Deng et al. and 217.68 in Xu et al. For comparison, the authors say a Sharpe ratio above 3 is already exceptional.

By Nikolaos Pippas, Elliot A. Ludvig and Cagatay Turkay (University of Warwick). Pippas is also employed by HSBC Asset Management.

`Read the paper <https://doi.org/10.1145/3733714>`__

Benchmarking Robustness of Deep Reinforcement Learning approaches to Online Portfolio Management
-----------------------------------------------------------------------------------------------

Marc Velay, Bich-Liên Doan, Arpad Rimmel, Fabrice Popineau and Fabrice Daniel presented this paper at INISTA 2023, the International Conference on Innovations in Intelligent Systems and Applications (arXiv:2306.10950). They ask whether standard deep RL portfolio agents still look good once they are trained with several random seeds and tested on unseen market data. The agent allocates a long-only portfolio across 20 stocks plus cash. The design crosses four algorithms (SAC, PPO, DDPG and A2C) with four state representations. These are the current day's normalised OHLCV, a sliding window of the last 21 trading days, a sparse "lagged" window (the last five days plus days two, three and four weeks back) and eight technical indicators. Each pair is trained with four rewards: daily net return, total value change over an episode, episodic rate of return and the Sortino ratio. Each of the 64 combinations gets 100 Optuna hyperparameter trials and is then trained with five seeds, which gives 320 agents.

Our summary: the usual performance metrics and the robustness metrics point in opposite directions. The ten best combinations gained about 23-28% over the 2021-2022 backtest. Most combinations beat a monthly-rebalanced mean-variance (MVO) portfolio, which lost about 2%. But the drawdowns of the best agents sit close to the 20% the authors call the usual limit for investors. The robustness metrics are poor. The IR quotient compares the information ratio in the backtest with the one on validation data. It is around 0.6 for most top agents, so performance degrades badly on new data. The monthly IR trend is negative for all ten best agents, which means their edge shrinks as the market moves on. Some agents kept the same allocation whatever the market did. The authors conclude that the agents memorised which assets won during training and did not learn patterns that generalise. They blame the poor sample efficiency of the algorithms. Daily data offers only about 2,500 points per 20 years. Among the design choices, the state representation mattered most. Plain daily prices worked best, the sliding window came close, and indicators and sparse windows were markedly worse. The reward made little difference to average returns, though the rate-of-return reward gave lower variance. The choice of algorithm also had little impact. DDPG was best in most configurations but also produced the single worst result. For a crypto trader, the lesson is to distrust single-seed RL backtests. Report the spread across seeds, and compare validation performance with out-of-sample performance before believing any RL allocation result. Caveats: this is a short conference paper. The test covers only two years. The 20 test stocks were hand-picked from different sectors among names with moderate to high returns. The stock universe is S&P 500 members as of January 2023, so it is survivorship-biased. The paper does not mention transaction costs.

Data and code: daily OHLCV for S&P 500 constituents as of January 2023, from January 2010 to December 2022. Training uses 2010 to 2020 and samples a random 20 stocks per episode. Random, non-overlapping 60-day blocks serve as training and validation sets. The backtest covers 2021 and 2022, starts with 100,000 USD, and uses AAPL, MSFT, GOOG, AMZN, UNH, JNJ, PFE, ABBV, ALLE, AME, BA, CAT, JPM, BAC, WFC, MS, XOM, CVX, NEE and COP. The information ratio is measured against an MVO portfolio set at the start and rebalanced monthly, rather than against the S&P 500 index. The authors say they use freely available public data and open-source DRL implementations, but the paper links no code repository. A single hyperparameter trial took 2 to 5 hours on a 40-core CPU.

Key metrics: these come from Table V, as mean ± standard deviation over five seeds. Final-to-initial portfolio value over the two years was 1.28 ± 0.05 for the best combination, PPO with daily prices and the Sortino reward. Its Sortino ratio was 0.94 and its :term:`Maximum Drawdown` −18.9%. The 10th-ranked combination, DDPG with a sliding window and the rate-of-return reward, reached 1.23 ± 0.04. The MVO baseline reached 0.98, with a Sortino ratio of −0.066 and a maximum drawdown of −21.9%. Among the ten best combinations, Sortino ratios ranged from 0.82 to 0.94 and maximum drawdowns from −18.2% to −20.9%. Their information ratios were 0.04-0.05, their IR trends were all negative (−0.0044 to −0.0071 a month), and their IR quotients ranged from 0.49 to 0.76. The worst combination was DDPG with indicators and the episodic value reward. It ended at 0.80 ± 0.09, with a Sortino ratio of −0.93, a maximum drawdown of −33.1% and an information ratio of −0.04. It was the only one of the 64 combinations to lose money on average.

By Marc Velay, Bich-Liên Doan, Arpad Rimmel and Fabrice Popineau (Université Paris-Saclay, CNRS, CentraleSupélec, Laboratoire Interdisciplinaire des Sciences du Numérique) and Fabrice Daniel (LUSIS, Paris).

`Read the paper <https://doi.org/10.1109/INISTA59065.2023.10310402>`__

Evaluation of Deep Reinforcement Learning Algorithms for Portfolio Optimisation
-------------------------------------------------------------------------------

Lu Chung I (National University of Singapore, Asian Institute of Digital Finance) tests five standard deep RL algorithms on a portfolio problem whose optimal answer is known. The paper is on arXiv (2307.07694): v1 appeared in July 2023 and v3 was revised in August 2025. The algorithms are A2C, PPO, DDPG, TD3 and SAC, all taken from Stable Baselines 3. Prices come from a simulator: three correlated assets follow geometric Brownian motion, and a cash account earns interest. The Bertsimas-Lo model adds temporary and permanent market impact. The agent maximises log utility (the Kelly criterion) and may short assets and borrow cash. Without market impact the optimal policy can be derived analytically: a fixed-weight portfolio that is rebalanced every period. This gives an upper bound against which each algorithm can be measured. A second set of experiments switches the simulator between bull and bear regimes. In that setting a PPO agent receives the regime predicted by a hidden Markov model (HMM).

Our summary: the off-policy algorithms (DDPG, TD3 and SAC) failed. The author shows the cause is reward noise. With noisy rewards, DDPG did not learn the right Q-function even after more than 10 million steps. When the rewards were replaced by their expected values, it converged to a good policy. A larger critic network and a probabilistic loss did not help. The on-policy algorithms used generalised advantage estimation (GAE) to trade bias against variance, and both PPO and A2C got close to the optimum. PPO was the best, with GAE λ between 0.8 and 0.9. PPO's clipping kept the policy from drifting away from the optimum once it had found it. A2C and PPO without clipping did not settle on fixed weights. Sample efficiency is the main finding. PPO needed about 2 million steps to reach a good policy in the easiest setting. At one step per trading day, that is almost 8,000 years of data. With larger starting wealth, market impact rises. PPO then drifted towards scaled-down "fractional Kelly" weights and earned less. Larger networks, recurrent networks and contextual RL did not teach it to build positions gradually. In the regime-switching case, plain PPO learned a single fixed-weight portfolio for both regimes. With the HMM regime as an input, PPO learned a separate policy for each regime. For a systematic crypto trader, the message is that model-free deep RL needs far more data than one market history provides, even when the true optimum is a simple rebalancing rule. If you try RL, prefer on-policy methods with tuned GAE. You will also need a simulator or synthetic data for training, which is the direction the author points to. Caveats: the setting is deliberately simple, with three assets, Gaussian log returns and no fat tails. Results are averages over 10 runs. No trading-performance numbers are reported for the off-policy algorithms.

Data and code: no market data is used for training or testing. The simulator's drifts, volatilities and correlations are estimated from daily log returns of the VUG, VTV and GLD ETFs on Yahoo Finance for 2018 to 2023, with cash at 4%. An episode lasts 5 years of 256 periods each, so 1,280 steps. The market impact parameters are η = 1e-9 (temporary) and γ = 1e-7 (permanent), and the state includes a 60-step price history. The regime-switching parameters for US, German and UK markets come from earlier literature, with the US drift lowered. The appendices list all hyperparameters. The paper links no code repository of its own. It uses Stable Baselines 3 and hmmlearn.

Key metrics: growth rates are annualised log wealth growth, as mean over 10 runs. The theoretical optimum without market impact is 0.114. The PPO table varies the GAE λ. PPO reached 0.100 at λ = 0.80, 0.85 and 0.90, with mean absolute deviation (MAD) of 0.009-0.015. At λ = 1.00 (Monte Carlo returns) it reached 0.079. At λ = 0 (one-step advantage) it reached −0.388 and some runs went bankrupt. A2C's best was 0.089 at λ = 0.90. PPO's growth rate by training steps was −0.133 after 100k steps, 0.065 after 1m, 0.090 after 2m and 0.104 after 4m. With high starting wealth, PPO's growth fell from 0.085 at 100k to 0.061 at 200k and 0.045 at 300k, while the baseline policy stayed near 0.114. In the regime-switching setting, a policy that switches between the two regime-optimal portfolios has an expected growth rate of 0.232 at low wealth. PPO with HMM context reached 0.161 (MAD 0.019), and the HMM identified the regime with 0.971 accuracy. At high wealth, a heuristic baseline reached 0.164 and PPO with HMM 0.088, with individual runs between about 0.091 and 0.129.

By Lu Chung I (National University of Singapore, Asian Institute of Digital Finance).

`Read the paper <https://arxiv.org/abs/2307.07694>`__
