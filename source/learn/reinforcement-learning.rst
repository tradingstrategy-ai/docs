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

Deep Reinforcement Learning for Cryptocurrency Trading: Practical Approach to Address Backtest Overfitting
----------------------------------------------------------------------------------------------------------

Berend Jelmer Dirk Gort, Xiao-Yang Liu, Jiechao Gao, Shuaiyu Chen and Christina Dan Wang (Columbia University, University of Virginia, Purdue University and NYU Shanghai) ask how to tell whether a deep reinforcement learning (DRL) crypto trading agent is overfitted to its backtest. The paper was first posted to arXiv in September 2022. The version read here is v6 from January 2023, which carries an AAAI copyright line. The companion code repository says it was presented at AAAI '23. DRL agents are very sensitive to hyperparameters. Trying many settings and keeping the best one is a selection process that can produce a lucky winner. The authors treat the choice of agent as a hypothesis test. They estimate the probability of backtest overfitting (PBO) of Bailey, Borwein, López de Prado and Zhu across all hyperparameter trials. An agent is rejected as overfitted if its PBO is 10% or higher.

Our summary: the training period is cut into N = 5 groups. Each choice of k = 2 groups for validation and the other 3 for training gives J = 10 combinatorial splits. Each hyperparameter trial trains and validates an agent on all 10 splits and is scored by its mean validation performance. The validation returns of H = 50 trials are stacked into a matrix. PBO is the share of in-sample/out-of-sample partitions of that matrix in which the best in-sample trial ranks below the median out of sample. The authors tune PPO, TD3 and SAC this way, each with 50 trials from a 2,700-point hyperparameter grid. They compare them with PPO tuned by a single walk-forward split and by 5-fold cross-validation. The best hyperparameters are then used to retrain each agent on the whole training period. All agents lose money in a test period that contains two crypto crashes. The PPO agent picked with combinatorial cross-validation loses the least and has the lowest volatility. It also beats an equal-weight portfolio and the S&P Cryptocurrency Broad Digital Market Index. For a systematic trader, the useful part is the workflow. Score each hyperparameter set across many train/validation splits. Then measure how often the in-sample winner fails out of sample before trusting it. The paper is also a reminder that hyperparameter search is itself a source of backtest overfitting. Caveats: the test covers 58 days of a falling market and one set of 10 coins, and returns get no significance test. PBO does not rank the agents by later performance. The K-fold PPO agent has a slightly lower PBO than the chosen PPO agent (7.9% against 8.0%) but the worst return of the three PPO agents. TD3 passes the test and loses as much as SAC, which fails it. The CVIX stop threshold of 90.1 is the average CVIX over the two crash weeks inside the test period, so the risk filter uses test-period information. Table 2 lists a PPO target step of 5e4, which is outside the range given in Table 1. The theory behind PBO is covered in :doc:`Backtesting & Research Methodology <./backtesting>`.

Data and code: five-minute bars for AAVE, AVAX, BTC, NEAR, LINK, ETH, LTC, MATIC, UNI and SOL from 2 February to 27 June 2022. Training runs from 2 February to 30 April 2022 (25,055 bars) and testing from 1 May to 27 June 2022 (16,704 bars). The paper does not name the data source. The companion repository downloads the data from Binance. The state holds cash, coin holdings, close prices and six features per coin: volume, RSI, DX, Ultimate Oscillator, OBV and the Hilbert transform indicator. These six are what is left of 15 candidate features after dropping one feature from every pair with a correlation above 0.6. The reward is the change in portfolio value net of a 0.3% fee on each trade. Shorting is not allowed. Trades fill at the market price with no slippage. When the CVIX crypto volatility index is above the threshold, the agent stops buying and sells all holdings. The tuned hyperparameters are learning rate, batch size, discount factor, network width, target step and total training steps. PBO uses 14 sub-matrices and a 10% significance level. The code is on GitHub as `FinRL_Crypto <https://github.com/berendgort/FinRL_Crypto>`__. It is built on ElegantRL and has scripts for the walk-forward, K-fold and combinatorial purged cross-validation runs, the backtest and PBO. The paper itself does not link to it.

Key metrics: test-period cumulative returns from $1,000,000 were −50.78% for the S&P BDM Index and −47.78% for the equal-weight portfolio. The PPO agents returned −49.39% with walk-forward tuning, −55.54% with K-fold tuning and −34.96% with combinatorial cross-validation. TD3 returned −59.08% and SAC −59.48%. Volatility, the standard deviation of per-step returns, was 2.01e-3 for the chosen PPO agent, 2.79e-3 for walk-forward PPO, 3.49e-3 for K-fold PPO, 3.51e-3 for TD3, 3.78e-3 for SAC and 4.19e-3 for equal weight. The index figure is 5.81e-2, and the paper does not say whether it uses the same return frequency. PBO was 17.5% for walk-forward PPO, 7.9% for K-fold PPO, 8.0% for PPO, 9.6% for TD3 and 21.3% for SAC. Walk-forward PPO and SAC are rejected at the 10% level. The text says the chosen PPO agent beat the walk-forward and K-fold agents by at least 15%, but the table gap to walk-forward PPO is 14.43 percentage points. The gaps to TD3 and SAC are 24.12 and 24.52 points. The paper reports no :term:`Sharpe` ratio or :term:`Maximum Drawdown`. The selected PPO hyperparameters were a learning rate of 7.5e-3, batch size 512, discount factor 0.95 and network width 1,024.

By Berend Jelmer Dirk Gort and Xiao-Yang Liu (Department of Electrical Engineering, Columbia University), Jiechao Gao (Department of Computer Science, University of Virginia), Shuaiyu Chen (Department of Finance, Krannert School of Management, Purdue University) and Christina Dan Wang (Department of Business and Finance, New York University Shanghai).

`Read the paper <https://arxiv.org/abs/2209.05559>`__

FLAG-Trader: Fusion LLM-Agent with Gradient-based Reinforcement Learning for Financial Trading
----------------------------------------------------------------------------------------------

Guojun Xiong and twelve co-authors (Harvard University, Stevens Institute of Technology, Columbia University, TheFinAI and others) use a small language model as the policy network of a reinforcement learning trader. The paper was first posted to arXiv in February 2025 and published in Findings of the Association for Computational Linguistics: ACL 2025, pages 13921-13934. The version read here is arXiv v3 from 19 February 2025. The market state is written into a text prompt with the task, the allowed actions (buy, hold or sell), recent prices and the account status. The prompt passes through a pretrained LLM whose lower layers are frozen and whose top layers are trained. A policy head outputs probabilities for the three actions and masks invalid ones. A value head shares the same trainable layers. The model is trained with PPO. The reward is the daily change in the running Sharpe ratio of the agent's PnL. The question is whether RL fine-tuning lets a 135-million-parameter model (SmolLM2-135M-Instruct) trade better than much larger LLMs used as prompted agents.

Our summary: the paper is a clear example of an LLM–RL hybrid. The LLM does not give advice to a separate agent. It is the policy, and trading rewards update its weights. On the six assets tested, FLAG-Trader has the highest :term:`Sharpe` ratio on four and the highest cumulative return on three. It beats buy and hold on Sharpe ratio on five of the six. The exception is UVV, where its volatility and drawdown are more than twice those of buy and hold. The authors also report that, after the first training epochs, the learned policy becomes less sensitive to the initial prompt. For a systematic trader, the idea that a tiny RL-tuned model can beat large prompted models is cheap to test. The evidence here is thin, though. Each test covers about seven months of one asset, and the actions are all in or all out. The account equations have no transaction costs. The baselines are buy and hold and the prompted LLM agents from InvestorBench. There is no conventional RL agent, although the conclusion says FLAG-Trader beats "conventional RL-based trading agents". The reported result for each asset is the test run "corresponding to the median of these metrics". The paper does not explain how many runs there were or how training data is kept apart from the test period. The table captions say seven stocks, but there are five stocks and Bitcoin. The abstract says RL training also improves results on other financial tasks, but the paper reports no such results. The state definition includes news sentiment, but the prompt shown has only prices, account values and recent actions and rewards. The Sharpe ratio formula is not annualised in the text.

Data and code: daily trading of Microsoft (MSFT), Johnson & Johnson (JNJ), UVV Corporation (UVV), Honeywell (HON), Tesla (TSLA) and Bitcoin (BTC). For the stocks, the warm-up period is 1 July to 30 September 2020 and the test period is 1 October 2020 to 6 May 2021. For BTC, the warm-up period is 11 February to 4 April 2023 and the test period is 5 April to 5 November 2023. The paper does not name its data source. The baseline agent comes from InvestorBench and is run with 13 proprietary and open-source LLMs at temperature 0.6, served with vLLM on RTX A6000 or A100 GPUs. Cumulative return is the sum of daily log returns. PPO settings include 13,860 total timesteps, 40 steps per rollout, a learning rate of 5e-4, a discount factor of 0.95, a GAE lambda of 0.98, a clip coefficient of 0.2, an entropy coefficient of 0.05, a KL penalty of 0.05 to the reference model and at most 65 steps per episode. The paper links no code.

Key metrics: these are test-period cumulative returns (CR, %) and Sharpe ratios. On MSFT, FLAG-Trader had a CR of 20.11 and a Sharpe of 1.373, against 15.34 and 1.039 for buy and hold. Llama-3.1-8B had a higher CR of 22.70 with a Sharpe of 1.322. On JNJ, FLAG-Trader had 33.72 and 3.344, against 13.90 and 1.343 for buy and hold. The next best Sharpe was 1.611 from Yi-1.5-9B. On UVV, FLAG-Trader had 46.80 and 1.463, against 36.58 and 2.112 for buy and hold, and 49.42 and 2.410 for Yi-1.5-9B. Its annualised volatility was 67.76% and its :term:`Maximum Drawdown` 35.04%, against 29.30% and 15.41% for buy and hold. On HON, FLAG-Trader had 34.34 and 2.429, against 33.26 and 2.347 for buy and hold, and 43.94 and 2.646 for Llama-3.1-70B. On TSLA, FLAG-Trader had 50.39 and 1.362, against 39.24 and 0.869 for buy and hold, and 45.95 and 1.348 for GPT-4o. On BTC, FLAG-Trader had 45.51 and 1.734, against 21.82 and 0.683 for buy and hold, and 34.06 and 1.114 for GPT-o1-preview. Its BTC volatility was 30.90% against 37.43%, but its maximum drawdown was 24.44% against 20.80%.

By Guojun Xiong (Harvard University), Zhiyang Deng, Yupeng Cao, Haohang Li and Yangyang Yu (Stevens Institute of Technology), Keyi Wang (Columbia University), Xueqing Peng, Jimin Huang and Qianqian Xie (TheFinAI), Mingquan Lin (University of Minnesota), Kaleb E Smith (NVIDIA), Xiao-Yang Liu Yanglet (Columbia University and Rensselaer Polytechnic Institute) and Sophia Ananiadou (University of Manchester).

`Read the paper <https://doi.org/10.18653/v1/2025.findings-acl.716>`__

Deep Deterministic Portfolio Optimization
-----------------------------------------

Ayman Chaouki, Stephen Hardiman, Christian Schmidt, Emmanuel Sérié and Joachim de Lataillade wrote this paper at Capital Fund Management, with École Polytechnique and École Centrale-Supélec. It appeared in The Journal of Finance and Data Science 6, 2020, pages 16-30 (arXiv:2003.06497). They ask whether deep reinforcement learning can find trading strategies whose optimal form is already known. Most RL trading papers compare their agents only with weak baselines. Here the authors build three simulated single-asset environments in which the optimal, or close-to-optimal, policy is known. They test the deep deterministic policy gradient (DDPG) algorithm against it. In each environment the agent sees its current position and a predictor that follows an AR(1) process with ρ = 0.9. The next return is the predictor plus noise. The agent chooses a trade each step. Its reward is the gain from the signal minus a trading cost and minus a risk penalty. The first environment has quadratic cost and quadratic risk. Its optimum is a closed-form linear rule that moves part of the way towards the Markowitz position each step. The second has proportional cost and quadratic risk. Its near-optimal rule is a no-trade band around the Markowitz position. The third has proportional cost and a hard limit on position size ("maxpos"). Its optimum jumps to the limit when the predictor crosses a threshold. The band width and the threshold are found by grid search.

Our summary: DDPG with a prioritised replay buffer recovers the main features of each reference policy. It trades in the direction of the signal and slows down under quadratic costs. Under proportional costs it leaves a no-trade zone of about the right width. The authors find that agents first learn to follow the signal and avoid cost, and only later tune risk control. The reward landscape is flat near the optimum. Learned policies can therefore differ visibly from the reference at little cost in reward. Two results matter more for a practitioner. First, training on rewards that include the return noise lowers mean performance and widens the spread across random seeds. Here the noise-to-signal ratio is 10, or 4 in the maxpos case, and real returns are much noisier. Second, the maxpos environment was the hardest, although its optimal policy is a simple threshold rule. It needed position clipping plus a smooth tanh penalty for exceeding the limit. Without the penalty, half of 16 agents diverged even without return noise. With noise, some agents still diverged. For a systematic crypto trader the lesson is narrow. With tuning, a generic RL algorithm can rediscover textbook cost-aware trading of a known signal. It does not beat the known solution, and it needs many seeds and hand-made fixes to get close. Where a closed-form or grid-searched rule exists, such as a no-trade band around a target position, that rule is simpler and safer. These environments are useful as unit tests for an RL trading pipeline before it is trusted on real data. All results are simulation-only. There is no market data.

Data and code: synthetic data only. The quadratic environment uses cost Γ = 1 and risk aversion λ = 0.3. The proportional-cost, quadratic-risk environment uses Γ = 4 and λ = 0.3. The maxpos environment uses Γ = 4 and a position limit M = 2. ρ = 0.9 throughout. Sixteen agents with different random seeds are trained per setting. Each agent is scored as the mean over ten out-of-sample simulated paths of 5,000 steps. Reward and PnL are scored without return noise in both settings. Code and environments are at `CFMTech/Deep-RL-for-Portfolio-Optimization <https://github.com/CFMTech/Deep-RL-for-Portfolio-Optimization>`__.

Key metrics: figures are reward per step. Each pair gives the result when training without return noise, then with it. In the quadratic cost and risk environment the reference reward is 0.681. The best agent reaches 0.677 and 0.671, the mean agent 0.665 and 0.596, and the worst 0.655 and 0.415. With proportional cost and quadratic risk the reference is 0.254. The best agent reaches 0.248 and 0.225, the mean 0.241 and 0.181, and the worst 0.234 and 0.135. In the maxpos environment the reference is 0.901. The best agent reaches 0.884 and 0.876, the mean 0.856 and 0.842, and the worst 0.815 and 0.803. Some noisy maxpos agents diverged, and the table gives no median or lower quartile for that case. By our arithmetic, the mean agent reaches about 98%, 95% and 95% of the reference reward without noise. With noise it reaches about 88% and 71% in the two quadratic-risk environments. In the quadratic environment, the best noisy agent's PnL of 1.674 is above the reference's 1.298, but its reward is lower. The reward subtracts a risk penalty, so the higher PnL reflects more risk, not a better strategy. The mean l1 distance between agent and reference positions rises from 0.140 to 0.383 with noise in the first environment. In the second it rises from 0.093 to 0.250. In the maxpos environment it rises from 0.198 to 0.246.

By Ayman Chaouki (Capital Fund Management and École Centrale-Supélec), Stephen Hardiman (Capital Fund Management), Christian Schmidt (Capital Fund Management and Chair of Econophysics and Complex Systems, École Polytechnique), Emmanuel Sérié (Capital Fund Management) and Joachim de Lataillade (Capital Fund Management).

`Read the paper <https://doi.org/10.1016/j.jfds.2020.06.002>`__

Dynamic Replication and Hedging: A Reinforcement Learning Approach
------------------------------------------------------------------

Petter N. Kolm and Gordon Ritter (Courant Institute of Mathematical Sciences, New York University; The Journal of Financial Data Science 1(1), 2019, pages 159-171) train a reinforcement learning agent to hedge an option when trading is discrete and costly. In this setting perfect replication is impossible. The best hedge trades off replication error against trading cost. The agent holds one option contract that it cannot trade, and it trades whole shares of the underlying, up to 100 shares per step. The reward per period is δw − (κ/2)(δw)², where δw is the change in wealth. Summed over an episode, this approximates a mean-variance objective. If prices follow a random walk, the problem becomes a trade-off of cost against variance. The state is the stock price, the time to expiry and the current share holding. The agent is not given the strike, the volatility, the price model, the Black-Scholes formula, the payoff or any Greeks. Training uses fitted one-step SARSA with ε-greedy exploration. Batches of simulated state-action pairs and their SARSA targets are fitted with a nonlinear regression learner, and the fits are averaged into the action-value estimate. The authors list random forests, Gaussian processes, support vector regression and neural networks as possible learners.

Our summary: the test world is a geometric Brownian motion with integer share trades. Trading cost is linear plus quadratic in trade size, scaled by a friction multiplier. With no friction, the trained agent's share position tracks the Black-Scholes delta hedge, although it was never given delta. With high friction, the agent trades much less than a baseline that rebalances to the rounded delta every step. Its cost is far lower and its P&L volatility is not significantly higher. The useful idea is the framing. Any position that must track a moving target under costs can be written as an RL problem with a mean-variance reward. The cost function can be anything the simulator supports. For a crypto trader this covers delta-hedging options on crypto exchanges and rebalancing a perp hedge towards a moving target. The authors stress that the method is only as good as the simulator. All results are simulation-only, using one at-the-money call with a 10-day life under constant-volatility GBM. The baseline ignores costs completely. The test therefore shows that RL learns to trade less when trading is expensive. It does not show that RL beats known cost-aware hedging rules such as hedging bands, which the paper does not test. The authors recommend adding Greeks to the state in production, which they left out on purpose to make the problem harder.

Data and code: simulated data only. The daily volatility is 1% and the initial price is 100. The option is at the money with 10 days to expiry. There are 5 periods per day, so 50 steps per episode. The agent hedges one contract (100 shares) with risk aversion κ = 0.1. Trading cost for n shares is multiplier × 0.1 × (|n| + 0.01n²). The tick size is 0.1, and multiplier 1 corresponds to crossing a two-tick spread. The high-friction test uses multiplier 5. Training uses 5 batches of 15,000 episodes, so each regression fits 750,000 state-action pairs. Training took one hour on a single CPU. The paper links no code. The PDF saved here is an author manuscript copy without figures, so the published version may differ in details.

Key metrics: the evaluation uses 10,000 out-of-sample simulated paths at multiplier 5. A Welch two-sample t-test on total cost per path gives a t-statistic of −143.22 in favour of the RL agent against rounded delta hedging. The difference in volatility of total P&L is not significant at the 99% level. The t-statistic of each path's total P&L is much more often close to zero for the RL agent. The paper reports no average cost, P&L or volatility figures in its text. Results are shown as density plots.

By Petter N. Kolm (Courant Institute of Mathematical Sciences, New York University) and Gordon Ritter (Courant Institute of Mathematical Sciences, New York University).

`Read the paper <https://doi.org/10.3905/jfds.2019.1.1.159>`__

Reinforcement Learning with Dynamic Convex Risk Measures
--------------------------------------------------------

Anthony Coache and Sebastian Jaimungal (University of Toronto; Mathematical Finance 34(2), 2024, pages 557-587; arXiv:2112.13414) build a model-free reinforcement learning method for agents that care about risk, not only about average reward. Standard RL maximises expected reward. A common fix applies a risk measure such as CVaR to the total episode outcome. That objective is time-inconsistent: a plan that is optimal at the start may stop being optimal halfway through. The authors instead apply a dynamic convex risk measure recursively. Each period evaluates the one-step risk of that period's cost plus the risk-adjusted value of what follows. This is time-consistent by construction. It also allows non-stationary policies over a finite horizon. They derive a policy-gradient formula for this broad class of risk measures and build an actor-critic algorithm in which neural networks represent the value function and the policy. Estimating each one-step conditional risk needs nested simulation. At every visited state the algorithm draws many extra one-step transitions from the simulator. The risk measures tested are the expectation (the risk-neutral benchmark), dynamic CVaR, and dynamic CVaR with a relative-entropy penalty, which is convex but not coherent. They are tested on three problems: statistical arbitrage on a mean-reverting price, hedging a call option with frictions under stochastic volatility, and a robot cliff-walking task.

Our summary: in the statistical arbitrage example the price follows an Ornstein-Uhlenbeck process. The risk-neutral agent sells above the mean-reversion level and buys below it. It then unwinds towards the end of the episode to avoid the terminal inventory penalty. CVaR agents are less aggressive. They wait for larger deviations from the mean before trading. Their terminal wealth distributions have smaller variance and fewer large losses. Raising the CVaR level α, or the entropy penalty β, moves the distribution back towards the risk-neutral one. In the hedging example the agent sells a call and hedges with the underlying under a Heston model. Volatility is deliberately left out of the agent's state. More risk-averse settings give less variable P&L. The payoff keeps the hockey-stick shape, with extra convexity from discrete trading, costs and unobserved volatility. For a systematic crypto trader, the paper gives a principled objective for tail-aware RL, for example a mean-reversion strategy with inventory limits and a cost for ending with a position. The caveats are practical. The nested simulation needs a simulator that can be restarted from any state and sampled many times. A single historical price path is not enough. Training can take up to 24 hours on these small problems, and the trading example has only five periods. All results are simulation-only. Evidence is shown as plots of policies and outcome distributions, not as tables. There is no numerical comparison with other risk-sensitive RL methods or with an analytical optimum. The authors also note that convergence of the actor-critic algorithm to an optimal policy remains unproven.

Data and code: simulated data only. In the statistical arbitrage example there are T = 5 periods. Inventory stays within ±5 and trades within ±2. The trading cost is 0.005 × trade² and the terminal penalty is 0.5 × inventory². The price follows an OU process with κ = 2, μ = 1 and σ = 0.2. In the hedging example the strike is 10 and the initial price is 10. There are 10 periods, about one month. Heston parameters are drift 0.1, mean-reversion rate 9, long-run variance 0.25², vol-of-vol 1 and correlation −0.5. The initial variance is 0.2², the transaction cost is 0.005 per share, and the interest rate is zero. The initial premium is set so that the dynamic risk equals 0.2. The value network has four layers and the policy network five, each with 16 SiLU nodes. Learning rates are about 1e-3 for the value network and 5e-4 for the policy. Mini-batches contain 300 outer episodes and 1,000 inner transitions. Python code is at `acoache/RL-DynamicConvexRisk <https://github.com/acoache/RL-DynamicConvexRisk>`__. The code also implements mean-semideviation and a mean-CVaR mix.

Key metrics: the paper reports no numerical performance table. The trading policies are compared for the expectation, CVaR with α = 0.2, and penalised CVaR with α = 0.2 and β = 0.1. The trading terminal-wealth distributions add CVaR with α = 0.1 and α = 0.5, and penalised CVaR with β = 0.5. Terminal-wealth and P&L distributions are estimated over 30,000 simulated episodes for the trading, hedging and cliff-walking examples. The hedging payoff scatter uses 3,000 episodes. The hedging example compares CVaR at α = 0.1, 0.2 and 0.5, and penalised CVaR at α = 0.2 with β = 0.003 and 0.01. The reported effect is qualitative: risk-sensitive objectives give narrower outcome distributions with thinner loss tails than the risk-neutral objective.

By Anthony Coache (Department of Statistical Sciences, University of Toronto) and Sebastian Jaimungal (Department of Statistical Sciences, University of Toronto).

`Read the paper <https://doi.org/10.1111/mafi.12388>`__

Model-based Deep Reinforcement Learning for Dynamic Portfolio Optimization
--------------------------------------------------------------------------

Pengqian Yu, Joon Sern Lee, Ilya Kulyatin, Zekun Shi and Sakyasingha Dasgupta (Neuri, Singapore; arXiv preprint 1901.08740, January 2019) ask whether a model-based design makes a deep reinforcement learning portfolio agent more stable and less prone to overfitting than a plain model-free agent. Their agent is a DDPG actor-critic that sets daily weights across seven US stocks and cash. They add three modules. The infused prediction module (IPM) gives the agent one-step forecasts of each asset's close, high and low percentage changes. The forecasts come from an online nonlinear dynamic Boltzmann machine. The data augmentation module (DAM) is a recurrent GAN that appends synthetic price series to each training episode. Its generator loss includes a maximum mean discrepancy term. The behaviour cloning module (BCM) pulls the actor towards a one-step greedy "expert" allocation. The expert is computed in hindsight from next-period prices and transaction costs.

Our summary: the paper is a template for three ideas that come up whenever a trader tries RL for allocation. First, give the agent a forecast as an input. Second, enlarge a small daily data set with synthetic paths. Third, regularise the policy towards a simple expert to cut volatility. The ablation table is the most useful part because it tests each module separately. The forecaster gives the largest gain in return but also raises volatility, which the authors read as overfitting. Adding the GAN data brings volatility back down and costs some Sharpe. Behaviour cloning alone changes almost nothing, but combined with the other two modules it gives the best risk-adjusted result. The gains are small. The full model's :term:`Sharpe` ratio is 0.63, against 0.57 for an equal-weight constantly rebalanced portfolio (CRP). The full model's VaR and CVaR are identical to the CRP's. The test is one 23-month period on one set of stocks, with no repeated runs or confidence intervals. The behaviour cloning expert uses next-period prices. That is acceptable as a training signal, but it means the actor is pulled towards a perfect-foresight allocation. For a crypto trader, two parts transfer: the cost-aware greedy expert and the habit of testing each module by ablation. The evidence that the full model beats a cheap rebalancing benchmark is weak. A PPO version in the supplement reports much larger gains, a Sharpe of 1.26 against 0.37. However, that PPO baseline is far weaker than both the CRP and the DDPG baseline, and the PPO table has no CRP row.

Data and code: tick-level trades from Refinitiv DataScope for Costco, Cisco, Ford, Goldman Sachs, AIG, Amgen and Caterpillar, aggregated to hourly OHLC bars. Cash is an extra asset and the S&P 500 index is an extra feature. The data footnote lists only six of these stocks. Amgen appears in the portfolio-weights figure, and the text counts eight assets including cash. The agent decides daily. Market orders are executed at the open of the next hourly bar. Costs are 20 basis points of fees plus 50 basis points of :term:`slippage <Slippage>`, and fractional shares are not allowed. Training runs from 1 January 2005 to 31 December 2016 and testing from 1 January 2017 to 4 December 2018, starting with $500,000. The baseline is a model-free DDPG in the style of Jiang et al. (2017), with prioritised experience replay and parameter-space noise. The supplement gives the hyperparameters. The price window is 10 periods and the feature layers are bidirectional LSTMs. Each episode gets two months of synthetic data, and the behaviour cloning weight is λ = 0.1. The prediction module builds on IBM's open-source dybm code. No code for the full system is released, and the authors say the data will be made available "later".

Key metrics: test-period results from Table 1. The CRP ends at $574,859, with a 7.25% annual return, 12.65% volatility, Sharpe 0.57, :term:`Sortino` 0.80 and 13.10% :term:`Maximum Drawdown`. The baseline DDPG ends at $570,482, with 7.14%, 12.79%, Sharpe 0.56, Sortino 0.78 and 13.80% drawdown. IPM alone ends at $586,150, with 8.64%, 14.14%, Sharpe 0.61, Sortino 0.87 and 12.20% drawdown. DAM, BCM and DAM+BCM each give Sharpe 0.57 and Sortino 0.79. IPM+DAM gives 7.60%, 12.84%, Sharpe 0.59, Sortino 0.83 and 12.70% drawdown. IPM+BCM gives 7.77%, 12.81%, Sharpe 0.61, Sortino 0.85 and 12.60% drawdown. All three modules together end at $580,899, with 8.09%, 12.77%, Sharpe 0.63, Sortino 0.89, VaR(0.95) 1.27%, CVaR(0.95) 1.91% and 12.40% drawdown. For the PPO version (Table 2), the baseline returns 5.23% with Sharpe 0.37 and 22.8% drawdown. BCM returns 15.79% with Sharpe 1.13 and 12.40% drawdown. IPM+BCM returns 18.25% with Sharpe 1.26, Sortino 1.76 and 11.60% drawdown.

By Pengqian Yu, Joon Sern Lee, Ilya Kulyatin, Zekun Shi and Sakyasingha Dasgupta (Neuri Pte Ltd, Singapore).

`Read the paper <https://arxiv.org/abs/1901.08740>`__

Reinforcement Learning for Optimized Trade Execution
----------------------------------------------------

Yuriy Nevmyvaka (Lehman Brothers), Yi Feng and Michael Kearns (University of Pennsylvania) present what they call the first large-scale empirical application of reinforcement learning to optimised trade execution. The paper appeared in the Proceedings of the 23rd International Conference on Machine Learning (ICML 2006), pages 673-680. The task is to sell, or buy, a fixed number of shares V within a fixed horizon H at the best total price. The state has two parts. The private variables are the time left and the inventory left. The market variables are a few coarse :term:`order book <Order book>` features. The action is a single :term:`limit order <Limit order>` price for all remaining shares. It is set relative to the current ask for sells, or the bid for buys, and revised at T decision points. Any shares left at the end are sent as a :term:`market order <Market order>`. Cost is measured in basis points against the mid-price at the start of the episode. The learning method mixes Q-learning with dynamic programming. It works backwards in time from the forced final market order. During training it assumes the agent's orders do not change how the order book evolves. This lets every historical state be reused for every combination of time and inventory left. The test simulations do keep the effect of the agent's own orders on the book.

Our summary: this is the founding empirical paper for RL execution and still a good mental model. The learned policy is easy to read. It prices more aggressively as time runs out with inventory left. It also crosses further when spreads are wide or when a market order is cheap. Most of the gain comes from conditioning on time and inventory alone. Order book features cut costs by a further 13% at best, and many other variables the authors tried added nothing. They read this as a sign of market efficiency. One lesson is that a variable can predict cost without changing the best action. Bid-ask volume imbalance predicted future trading costs, but the cost-minimising action stayed the same, so it added only 0.13%. Some crypto strategies must work orders over minutes. For a trader running one, the paper shows a fixed "submit and leave" limit order can be beaten by a wide margin. The tools are a small, discretised state and a simulator that replays real order book data. Caveats: the data covers three NASDAQ stocks in the mid-2000s. Orders are 5,000 or 10,000 shares over 2 or 8 minutes. Fees and latency are ignored. Other traders in the simulator do not react to the agent's orders. The main cost comparisons are shown only as charts, and the text gives no absolute costs in basis points.

Data and code: 1.5 years of millisecond order book data from the INET electronic communication network for Amazon (AMZN), Qualcomm (QCOM) and NVIDIA (NVDA). The data is split into 12 months of training and 6 months of testing. A simulator replays the historical order flow and inserts the agent's orders with price-time priority. Experiments cover every combination of the three stocks, V = 5,000 or 10,000 shares and H = 2 or 8 minutes. The 2-minute horizon gives about 45,000 training episodes. State spaces range from about a dozen to over a thousand states. The market variables tested include the bid-ask spread and bid-ask volume imbalance. They also include the immediate cost of a market order for the remaining shares and signed trade volume over the last 15 seconds. Each variable is bucketed into a few levels. No code or data is released, and the data is proprietary.

Key metrics: with only time and inventory in the state, the learned policies cut trading cost by 27.16% to 35.50% relative to the optimised submit-and-leave policy. The range depends on the resolution (T = I = 4 or 8), and higher resolution is always better. Adding market variables gives these further average cost reductions over the private-variable policy. Bid-ask spread gives 7.97% and bid-ask volume imbalance 0.13%. Immediate market order cost gives 4.26% and signed transaction volume 2.81%. Spread plus immediate cost gives 8.69%. Spread, immediate cost and signed volume together give 12.85%. With both private and market variables, the authors report improvements of 50% or more over submit-and-leave and "several times" over a plain market order. NVDA was the most expensive stock to trade and QCOM the cheapest. Larger orders and shorter horizons always cost more.

By Yuriy Nevmyvaka (Lehman Brothers), Yi Feng and Michael Kearns (University of Pennsylvania).

`Read the paper <https://doi.org/10.1145/1143844.1143929>`__

Double Deep Q-Learning for Optimal Execution
--------------------------------------------

Brian Ning, Franco Ho Ting Lin and Sebastian Jaimungal (University of Toronto) adapt double deep Q-learning (DDQN) to optimal liquidation. The paper appeared in Applied Mathematical Finance 28(4), 2021, pages 361-380 (arXiv 1812.06600). The usual approach, as in Almgren-Chriss, fits a price model and solves a stochastic control problem. Here the Q-function is instead learned directly from historical data. A trader must sell a fixed inventory over one hour, split into five periods. At the start of each period the agent chooses how many shares to sell with market orders. These are spread evenly, second by second, through the period. The reward is the inventory times the change in mid-price, minus a quadratic penalty on shares sold per second. The penalty stands in for spread and impact costs. The Q-network is a fully connected network with 6 layers of 20 nodes, taking both the state and the action as inputs. It is trained with experience replay, a separate target network and double-DQN action selection. Several changes handle the constraints of the problem. An extra one-second step at the end liquidates any leftover inventory. The triangular inventory-action region is mapped onto a square. ε-greedy exploration draws random actions from a binomial distribution whose mean is the :term:`TWAP` amount. The network is pre-trained on two extreme policies: sell everything at the start, and sell everything at the end.

Our summary: this paper is the bridge from tabular RL execution (Nevmyvaka, Feng and Kearns, 2006) to neural Q-functions. The learned policies are readable. With time and inventory alone the schedule is deterministic, as stochastic control theory predicts. With price added, the agent sells more when the price is high and as time runs out. With quadratic variation added, it sells faster after high recent volatility. Against TWAP the gains are a few basis points on most stocks. They are about 10 to 15 basis points on INTC, NTAP and VOD, with no improvement on AMZN or GOOG. For a crypto trader, the method carries over directly to slicing a parent order on a spot or perpetual market. Several caveats limit how far the numbers carry over. Only market orders are used. Execution is at the :term:`mid-price <Mid Price>`, and the spread is ignored. The authors justify this for large-tick stocks, but it does not hold for most crypto pairs. Impact is a fixed quadratic penalty (a = 0.01), not a calibrated model. The agent is assumed not to move the price. The order is small, 2,000 shares an hour. The arXiv version does not say how trading days were split between training and testing, so it is not clear whether Table 1 is out of sample. The gains are measured on the paper's own penalised P&L, not on realised execution cost.

Data and code: limit order book data for AAPL, AMZN, FB, GOOG, INTC, MSFT, NTAP, SMH (Market Vectors Semiconductor ETF) and VOD. It covers all trading days from 2 January 2017 to 30 March 2018. Only the mid-price at the end of each second is used. The hours 11:00-12:00, 12:00-13:00 and 13:00-14:00 are treated separately, to avoid the most volatile times of day and intraday patterns. The initial inventory is 20 lots of 100 shares and the horizon is one hour, with five decision periods. The quadratic penalty is a = 0.01 and the discount factor 0.99. Replay memory holds 10,000 transitions and the target network is refreshed every 15 iterations. The optimiser is RMSprop. One feature set is time, inventory and price (TIP). A second (TIPQV) adds quadratic variation from the previous period. All features are scaled to [−1, 1]. No code is released.

Key metrics: Table 1 reports the improvement over TWAP in basis points of P&L, per day and trading hour. Mean improvements for TIP and TIPQV are as follows. AAPL 2.85 and 2.68, AMZN −0.28 and −0.15, FB 2.52 and 2.26. GOOG 0.21 and 0.05, INTC 11.08 and 11.40, MSFT 5.93 and 5.95. NTAP 9.62 and 9.64, SMH 2.67 and 4.86, VOD 13.99 and 15.43. The probability of beating TWAP ranges from 45.7% (GOOG, TIP) to 99.2% (VOD, TIPQV). It is 50.1% and 49.9% for AMZN, and 95.8% and 97.8% for INTC. Gain-loss ratios range from 0.9 (AMZN, TIP) to 18.6 (VOD, TIPQV). The standard deviation of the improvement ranges from 3.0 (MSFT, TIP) to 11.7 basis points (AMZN, TIPQV). Adding quadratic variation helps most for SMH. Its mean rises from 2.67 to 4.86 basis points, and its probability of beating TWAP from 73.5% to 91.8%. The authors conclude that the method beats TWAP on seven of the nine stocks.

By Brian Ning and Sebastian Jaimungal (Department of Statistical Sciences, University of Toronto) and Franco Ho Ting Lin (Department of Computer Science, University of Toronto).

`Read the paper <https://doi.org/10.1080/1350486X.2022.2077783>`__

Portfolio Choices with Orthogonal Bandit Learning
-------------------------------------------------

Weiwei Shen, Jun Wang, Yu-Gang Jiang and Hongyuan Zha (Proceedings of IJCAI 2015, pages 974-980) ask how a multi-armed bandit can be used to pick portfolios. Standard bandits make several assumptions that do not fit markets. They assume each arm's rewards are independent, they pick a single best arm, they maximise mean reward rather than risk-adjusted reward, and they start with no history. The authors fix this by changing the arms. They take a principal component decomposition of the asset covariance matrix and normalise each eigenvector so that its weights sum to one. The resulting portfolios are uncorrelated, and these become the arms. The arms are split into the first l "significant" components, treated as passive market, industry and sector exposure, and the remaining "insignificant" components, treated as active, idiosyncratic bets. Each period an upper confidence bound (UCB) rule picks one arm from each group. The reward is the arm's Sharpe ratio plus an exploration bonus. The two chosen portfolios are then mixed with weights that minimise the combined variance.

Our summary: the method is simple. Because the eigenportfolios are uncorrelated, the bandit's independence assumption is closer to true. Their variances are the eigenvalues, so mixing two of them by inverse variance has a closed form. The exploration bonus is the UCB1 term with the training window τ added to both the time count and the arm count, so the arms do not start from zero history. The expected return comes from a James-Stein shrinkage estimator and the covariance from a factor model, both over a rolling window of τ = 120 periods. The cut-off l is set by eye, where the sorted eigenvalues drop sharply, and the paper does not report the l used for each dataset. The orthogonal bandit portfolio (OBP) has the highest Sharpe ratio and terminal wealth on all four datasets. It is compared with equal weight, value weight, minimum variance, the online moving-average reversion (OLMAR) portfolio of Li and Hoi, and a naive UCB bandit over single assets. The naive bandit is close to OBP only on the FF48 industry portfolios, which the authors take as evidence that handling correlation matters.

For a systematic trader the useful idea is to run allocation or exploration logic on decorrelated factor portfolios instead of raw assets. Crypto returns have a dominant first principal component, the market factor, so the passive/active split maps naturally onto "market beta plus one idiosyncratic eigenportfolio". Caveats: the model is frictionless, with no transaction costs, turnover figures or position limits. The normalised eigenportfolios can hold large long and short positions. A footnote notes that the normalisation divides by the sum of the eigenvector's weights, which can be close to zero. Only two of the four Sharpe improvements over equal weight are significant at about the 5% level. Out-of-sample periods are short for the weekly data, about two and a half years. In the ETF and equity sets the number of assets (139 and 181) is larger than the 120-period window (our observation), which makes the low-variance eigenvectors unstable.

Data and code: four datasets. FF48 has the 48 Fama-French industry portfolios and FF100 the 100 Fama-French size and book-to-market portfolios. Both are monthly, July 1963 to December 2004, 498 observations. ETF139 (139 ETFs) and EQ181 (181 large-cap US stocks; the paper says they come from the "Russell 200" index, which is likely a typo) are weekly Yahoo Finance data from January 2008 to October 2012, 252 observations. Stocks with missing data are dropped, so the stock set is survivorship-filtered. The first 120 periods are used for training only, and then the window rolls forward one month or one week at a time. Sharpe significance against equal weight uses the Ledoit-Wolf studentised circular block bootstrap, with 1,000 resamples and a block size of 5. No code is released.

Key metrics: Sharpe ratios are per period (monthly or weekly), not annualised, and are reported in percent. On FF48, OBP had a Sharpe of 26.15% (p = 0.64 against equal weight), the naive bandit 25.68%, equal weight 24.30%, value weight 23.37%, minimum variance 22.38% and OLMAR 24.48%. On FF100: OBP 34.89% (p = 0.01), naive bandit 26.09%, equal weight 26.97%, value weight 29.76%, minimum variance 18.01% and OLMAR 23.60%. On ETF139: OBP 25.47% (p = 0.05), naive bandit 15.45% (p = 0.04), equal weight 6.01%, value weight 5.85%, minimum variance 6.82% and OLMAR 7.61%. On EQ181: OBP 18.10% (p = 0.19), naive bandit 11.62%, equal weight 9.03%, value weight 8.95%, minimum variance 13.62% and OLMAR 12.15%. Annualised by √12 or √52 (our calculation), OBP's :term:`Sharpe` ratio is about 0.91 on FF48, 1.21 on FF100, 1.84 on ETF139 and 1.31 on EQ181. Terminal wealth from $1 on FF48 was $61.75 for OBP, $54.77 for equal weight, $48.06 for value weight and $35.23 for the naive bandit. On FF100 it was $626.04 for OBP, $198.32 for value weight, $123.92 for equal weight and $76.91 for the naive bandit. On ETF139 it was $1.42 for OBP against $1.20 for equal weight. On EQ181 it was $1.69 against $1.30 for equal weight and $1.42 for minimum variance. No drawdown or turnover figures are reported.

By Weiwei Shen (GE Global Research Center), Jun Wang (Alibaba Group), Yu-Gang Jiang (School of Computer Science, Fudan University) and Hongyuan Zha (College of Computing, Georgia Institute of Technology).

`Read the paper <https://www.ijcai.org/proceedings/2015/142>`__

MetaTrader: An Reinforcement Learning Approach Integrating Diverse Policies for Portfolio Optimization
------------------------------------------------------------------------------------------------------

Hui Niu, Siyuan Li and Jian Li (Tsinghua University and Harbin Institute of Technology; CIKM 2022, pages 1573-1583; arXiv 2210.01774) ask whether a portfolio agent adapts better to changing markets if it learns several trading styles and switches between them. MetaTrader is trained in two stages. In the first stage it trains four long-short stock policies with the same network. Each is trained on a deterministic policy-gradient loss, which maximises a differential Sharpe ratio reward. Three also have a behaviour-cloning loss that pulls them towards an "expert" dataset: cross-sectional momentum, a buy-losers-sell-winners mean-reversion rule, or a hindsight expert that buys the stocks with the highest future returns and shorts those with the lowest. The fourth has no expert and is pure reinforcement learning. In the second stage the four policies are frozen. A deep Q-network meta-policy then picks one of them each holding period, based on market features and the policies' recent performance.

Our summary: the base network is a temporal convolution block with spatial attention across stocks. It scores every stock, puts softmax weights on the top M for the long book and the bottom M for the short book, and learns a short ratio ρ from an LSTM with attention over market features. This is close to the earlier DeepTrader design. MetaTrader beats AlphaStock, DeepTrader, LightGBM, DA-RNN, momentum, mean reversion and the index on annualised return, Sharpe, Sortino and Calmar ratios in all three markets. Its advantage is mostly higher return, not lower risk. DeepTrader has lower volatility on DJIA and HSI and a lower maximum drawdown on DJIA and HSI. In the ablation, the learned selector beats taking the single best policy, picking at random, and averaging the four policies' weights. On DJIA it picks the best or second-best of the four policies on about 95% of trading dates. The base policies differ clearly in their positions, and their profit rankings change month to month, which is the case for switching.

For a systematic trader the transferable idea is a regime-aware selector over a small library of trained or classic strategies, rather than one monolithic agent. Caveats: the paper models no transaction costs, even though the selector switches policies and the base policies rebalance long-short books every period. It does not state the holding-period length, M, the expert lookback windows, the market features, the number of random seeds or any validation split. "Single-Best" is defined as the policy with the largest ARR, without saying on which period it was chosen. The universe is today's index constituents, minus 7, 12 and 18 stocks dropped for missing data, which introduces survivorship bias. ARR is an arithmetic mean return times the number of periods per year, not a compounded return. The index's Sortino ratios (7.560 on DJIA, 10.966 on CSI100) are higher than any strategy's despite the index having the lowest Sharpe ratios, and the paper does not explain this. No code is linked.

Data and code: constituent stocks of three indices, with price-volume data and technical indicators such as MACD and KDJ computed with StockStats. DJIA has 23 stocks, trained August 1987 to August 2007 and tested September 2007 to December 2018. HSI has 38 stocks, trained June 2005 to April 2015 and tested May 2015 to December 2021. CSI100 has 82 stocks, trained January 2006 to December 2013 and tested January 2014 to December 2020. Short selling is disabled on CSI100 (ρ = 0). LightGBM and DA-RNN baselines are run in Microsoft Qlib. No code or data release is mentioned.

Key metrics: test-period figures, with ARR, MDD and the :term:`Sharpe` ratio (ASR) as reported. On DJIA, MetaTrader had an ARR of 25.61%, volatility of 0.196, a Sharpe of 1.310, a Sortino of 5.602, an MDD of 19.91% and a Calmar of 1.287. DeepTrader had 14.90%, 0.122, 1.122, 4.617, 13.22% and 1.127. AlphaStock had an ARR of 17.86%, a Sharpe of 1.190 and an MDD of 24.51%. The index had 8.66%, 0.491 and 53.78%, and cross-sectional momentum 12.84%, 0.239 and 55.50%. On HSI, MetaTrader had an ARR of 44.12%, volatility of 0.320, a Sharpe of 1.379, an MDD of 27.46% and a Calmar of 1.607. DeepTrader had 21.68%, 0.189, 1.145, 23.24% and 0.933. AlphaStock had an ARR of 18.75% and a Sharpe of 0.969, and the index −1.19% and −0.063. On CSI100, MetaTrader had an ARR of 43.21%, volatility of 0.249, a Sharpe of 1.733, an MDD of 22.45% and a Calmar of 1.924. DeepTrader had 33.55%, 0.280, 1.197, 22.70% and 1.478. AlphaStock had a Sharpe of 1.099 with a 19.08% MDD. Momentum earned a 32.49% ARR, but with a 66.78% :term:`Maximum Drawdown`. In the ablation, Single-Best had Sharpe ratios of 1.210, 0.999 and 1.236 on DJIA, HSI and CSI100, with lower MDDs than MetaTrader in all three (13.10%, 19.08% and 20.40%). Random-Pick had Sharpe ratios of 1.189, 1.191 and 0.499, with a 63.55% MDD on CSI100. Average-Weight had 0.901 on HSI and 0.805 on CSI100.

By Hui Niu (Tsinghua University), Siyuan Li (Harbin Institute of Technology) and Jian Li (Tsinghua University).

`Read the paper <https://doi.org/10.1145/3511808.3557363>`__

AllocFlow: End-to-End Portfolio Trading Action Generation from Raw Market Data
------------------------------------------------------------------------------

Annan Wang, Yuchen Xie and colleagues from Nanyang Technological University, Stanford and MIT present AllocFlow, an end-to-end model that generates a complete :term:`long-short` portfolio directly from raw multi-asset price and volume history, instead of first forecasting returns and then building a portfolio from the forecasts. A frozen financial foundation model (Kronos) condenses each asset's hourly OHLCV history into market tokens. A cross-asset flow-matching Transformer then generates continuous, signed target weights for all instruments at once. Training has two stages. Imitation learning on an alpha-based teacher strategy first teaches the model plausible portfolios. Group-relative reinforcement learning (Flow-GRPO) then refines them with a portfolio-level financial reward, anchored to a frozen copy of the imitation policy. On hourly crypto perpetual futures, the RL stage raises annualised net return from 27.79% to 51.38% and the :term:`Calmar <Calmar ratio>` ratio from 0.955 to 4.043, beating the teacher on every metric. The policy reaches a Calmar of 4.90 on six further months of 2026 data without retraining.

Our summary: the portfolio is a 20-asset universe of Binance USD-margined perpetuals, re-selected every week by 60-day volume. Every hour the model samples a weight vector from noise in four Euler steps, removes the mean to make it :term:`dollar-neutral <Dollar-neutral portfolio>`, and lets gross exposure float. The teacher, called AgenticAlpha, combines formulaic alphas mined with AlphaGen and AlphaSAGE on the training period. In the RL stage, the policy samples eight candidate portfolios per historical context. Each is rescaled to 0.85 gross exposure, held fixed over the next 24 hourly bars, and scored by its annualised Sharpe ratio before fees. Candidates are rewarded relative to the group average. The ablations are the most useful part. With the same frozen encoder and RL objective, an MLP head reaches a Calmar of 1.31, a Gaussian Transformer head at most 1.92, and backpropagating the same reward directly through the sampler at most 1.74. RL from a randomly initialised head, without imitation, loses about 75% a year. With more steps it drifts to 4.5x gross exposure. The teacher matters less than expected: RL improves Calmar for all four teachers tried, including a loss-making short-horizon MACD. Kronos's own next-bar forecasts lose money when traded directly. None of 11 pure-RL baselines trained from scratch beats the Sharpe ratio of BTC buy-and-hold. For a practitioner, the transferable idea is to bootstrap an RL portfolio policy from a reasonable rule-based strategy rather than from scratch, and to score candidate portfolios against each other on the same future path. Caveats: training and deployment differ. Training rewards a fixed book held for 24 hours, at fixed gross exposure and before fees. In deployment the policy rebalances every hour, sets its own gross exposure, rounds positions and pays fees on every change of target. This mismatch is the main point of Quant Beckman's critique (below). Putting fees or gross exposure into the reward made the deployed results worse (Calmar 1.98 and 2.76). Turnover is high, about 2 times the book per day. The dollar-neutral constraint does not make the book beta-neutral, and there is no cap on gross exposure. Returns are arithmetic on fixed notional and drawdowns are additive. Funding was only settled explicitly in the 2026 extension. The authors report that it changes the original test within seed variation. The test period is a single 14-month window, and the exact training period is not clearly stated beyond in-sample data starting in 2020.

Data and code: hourly OHLCV for the top 20 Binance USD-M perpetuals by trailing 60-day volume, rebuilt weekly. The out-of-sample test runs from 2 November 2024 to 31 December 2025, after Kronos's pretraining cut-off in June 2024. A further holdout covers January to June 2026. Targets are executed one bar after the signal. Costs are 5 basis points per unit of traded weight, the highest base-tier taker fee among major venues. The median half-spread is 0.24 basis points. Results are means over five random seeds. A `project page <https://allocflow.github.io>`__ exists, but no code is linked. The authors say they will release the teacher alphas.

Key metrics (out-of-sample, net of 5 bps fees):

- AllocFlow (RL), November 2024 to December 2025: annualised return 51.38% ± 2.04, :term:`maximum drawdown` 12.81% ± 1.51, :term:`Sharpe` 2.192 ± 0.086, Calmar 4.043 ± 0.379, average daily :term:`turnover` 1.976.
- AllocFlow (imitation only): return 27.79%, drawdown 29.10%, Sharpe 0.954, Calmar 0.955.
- AgenticAlpha teacher: return 33.92%, drawdown 19.57%, Sharpe 1.472, Calmar 1.733.
- Alpha-mining baselines: AlphaGen Calmar 1.720 (Sharpe 1.242), AlphaSAGE 1.340, R&D-Agent-Quant 1.117, AlphaAgent 1.081.
- BTC buy-and-hold: return 23.8%, drawdown 37.7%, Sharpe 0.55. The best pure-RL baseline (MARS) had a Sharpe of 0.50 and a drawdown of 52.3%.
- January to June 2026 holdout, without retraining: return 62.53%, drawdown 12.77%, Sharpe 2.06, Calmar 4.90.
- Reward ablation: cumulative-return reward gives a 60.62% return but a 16.79% drawdown (Calmar 3.611). A closed-loop variant with current holdings as input reaches a Calmar of 4.59. Adding a no-trade band at execution raises it to a Sharpe of 2.46 and a Calmar of 5.75.

Mentioned by `Quant Beckman <https://substack.com/@quantbeckman>`__ in `this Substack note <https://substack.com/@quantbeckman/note/c-390444687>`__. They point out the gap between training and deployment: "The model generates eight candidate portfolios. Each candidate is: rescaled to 0.85 gross exposure, evaluated using the same weights across the next 24 hourly returns, rewarded according to its before-fee Sharpe ratio over that window. During deployment, the policy instead generates a new portfolio every hour ¿!?, allows its gross exposure to vary, rounds positions, and pays fees when targets change."

By Annan Wang, Yuchen Xie, Yu Cen, Leon Liangyu Chen, Qianyu Julie Zhu, Xin Li, Tianyi Wei and Weisi Lin.

`Read the paper <https://arxiv.org/abs/2611.19937>`__

Reinforcement Learning of Active Weights for Portfolio Optimization
-------------------------------------------------------------------

Joshua Rosaler, Keiko Kimura, Hanyi Chen, Guanchao Feng and Dan Mbanga of BlackRock apply reinforcement learning to :term:`active <Active strategy>` portfolio management. Most RL portfolio work has the agent output complete next-period portfolio weights. Here the agent outputs only tilts (active weights) relative to a given :term:`benchmark`. This lowers the burden on the agent: it only has to learn how to beat the benchmark, not how to build a portfolio from scratch. Because the information ratio is the main out-of-sample measure in active management, the authors introduce the differential information ratio as the reward. It is a direct generalisation of Moody and Saffell's differential Sharpe ratio (see `Reinforcement Learning for Trading`_). They compare the RL agent with an active :term:`mean-variance optimisation <Mean-Variance Optimisation>` (MVO) strategy against the same benchmark. On the 11 S&P 500 sector ETFs, the active RL approach beats both a cap-weighted benchmark (SPY) and an equal-weighted benchmark, as well as the matching active MVO strategies.

Our summary: the agent is a PPO policy from Stable-Baselines3, with 256x256 MLP policy and value networks. It rebalances monthly. Its outputs are added to the benchmark weights and the sum is normalised to 1. The differential information ratio is an online, per-step estimate of how much each period's active return improves the running information ratio, net of a 2 basis point linear transaction cost. This removes the usual mismatch between a reward like "return minus λ × risk" and the metric actually reported. Turnover is capped at 5% of the portfolio per monthly rebalance for both RL and MVO, which keeps the portfolio close to the benchmark. The state has 67 features: short (20-day) and 12-1 :term:`momentum`, 20-day volatility, log benchmark weight as a size proxy, 60- and 252-day beta to the benchmark, and a market volatility regime. Training is walk-forward. Each test window uses the preceding eight years: six for fitting and two for picking the checkpoint with the best validation reward. Three seeds are trained per window and their weights averaged, which the authors found lowers tracking error and raises the information ratio. For SPY, benchmark sector weights are estimated by a 126-day rolling regression of SPY returns on the sector ETFs. The MVO baseline maximises the same net information ratio with the Dinkelbach method, using exponentially weighted means and covariances. Its single time constant was tuned on 2014-2018. For practitioners the main idea is simple and transferable: let the RL agent learn small tilts around a sensible benchmark under a turnover cap, and reward it on the same benchmark-relative metric you will judge it by. Most of the gain over the benchmark comes from Information Technology and Energy tilts. Shapley attribution puts short-term momentum, long-term momentum and volatility as the most important feature blocks. Caveats: the edge is small, about 2% a year of active return, measured on one 8-year test with 11 highly correlated assets. No t-statistics or significance tests are reported. An information ratio of 0.6-0.7 over about 8 years is roughly 1.7-2 standard errors. The MVO baseline relies on a rolling mean as the return forecast, which is a weak comparison. The PPO portfolio also runs slightly higher volatility than the benchmark, so part of the extra return may be extra risk. XLRE and XLC are backfilled with constituent-based proxies before their launch, but only in training and validation data. No code is released.

Data and code: daily adjusted closes of the 11 SPDR sector ETFs (XLB, XLC, XLE, XLF, XLI, XLK, XLP, XLRE, XLU, XLV, XLY) and SPY from Yahoo Finance. Training data start in July 2010. The out-of-sample period runs from 2 July 2018 to 25 September 2026 in nine walk-forward windows (one half-year in 2018, then each calendar year). Pre-launch prices for XLRE (launched October 2015) and XLC (launched June 2018) are rebuilt from sector constituents using S&P 500 sector membership as of 30 December 2016. Features use data up to the previous day. Costs are 2 basis points per unit of turnover. No code or data repository is provided.

Key metrics (out-of-sample, 2018-2026, annualised, net of costs):

- Against the SPY-regression benchmark: PPO information ratio 0.692, active return 2.02%, :term:`tracking error` 2.91%. MVO information ratio 0.204, active return 0.30%.
- Against SPY itself: PPO information ratio 0.587, active return 1.87%, tracking error 3.18%. MVO 0.078 and 0.15%.
- Cap-weighted runs: PPO total return 17.19%, volatility 20.35%, :term:`Sharpe` 0.882. MVO 15.41%, 19.41%, 0.836. SPY 15.30%, 19.16%, 0.839. Cumulative return of +268% for PPO against +222% for SPY.
- Against the equal-weighted benchmark: PPO information ratio 0.686, active return 1.73%, tracking error 2.52%, total return 14.19%, Sharpe 0.805. MVO information ratio −0.098. The benchmark returned 12.37% with a Sharpe of 0.739.
- Monthly active return: mean +0.16 percentage points (positive in 59% of months) against the cap-weighted benchmark, and +0.14 (56%) against equal weight.
- Gross and net figures differ by only about 0.01, because turnover is capped at 5% a month.

Mentioned by `Ralph Sueppel (Macrosynergy) <https://x.com/macro_synergy>`__ in `this discussion <https://x.com/macro_synergy/status/2129840834778689653>`__, who highlights the design choice: "By asking... to learn only tilts... rather than full portfolio weights, this approach reduces the burden placed on the RL agent".

By Joshua Rosaler, Keiko Kimura, Hanyi Chen, Guanchao Feng and Dan Mbanga (BlackRock, Inc.).

`Read the paper <https://arxiv.org/abs/2612.04137>`__

Language Models Trained to Forecast Can Generate Alpha
------------------------------------------------------

Jeffrey Liu, Samantha Marks, Michael Boyko and colleagues at Fundamental Research Labs test whether a large language model (LLM) that forecasts company events better also earns more :term:`alpha`. They backtest LLMs inside a multi-agent investment system that turns forecasts of catalysts, such as earnings results and guidance changes, into factor-neutral US stock portfolios. More accurate forecasters tended to earn higher excess returns. The authors then train an open-weight model, GLM 5.3 Flash (320 billion parameters), on catalyst forecasting with reinforcement learning. Its net excess return over 13-week periods rose from about zero to about 1%, comparable to frontier models such as Claude Opus 5.5. Almost all of the gain came from contrarian positions, where its forecasts departed from the frontier models' consensus.

Our summary: the system has four stages, and only the second changes between tests. A Claude Sonnet 5.5 agent picks 4-5 upcoming catalysts per stock. The model under test forecasts each one, as probabilities for discrete outcomes or 10th, 50th and 90th percentiles for numbers. Sonnet 5.5 then estimates each stock's 91-day return relative to its sector, allowing for what is already priced in. Finally, a fixed rule builds a portfolio that is :term:`dollar-neutral <Dollar-neutral portfolio>` within each of eight sectors, neutral to 20 risk factors on the first day, and capped at 10% of a sector's allocation per stock. Positions are held for 13 weeks without rebalancing. The training reward is forecast accuracy under proper scoring rules, not trading returns, which the authors consider too noisy. Training used a GRPO-style algorithm with DAPO clipping for about 80 updates. The authors also ran 330 simulated forecasters with varying amounts of hindsight. Returns follow an S-curve: negative at no skill, roughly linear at low skill, and up to about 600 basis points per 13 weeks for perfect forecasts. For practitioners, two ideas carry over. Train on a clean intermediate target, such as event outcomes, rather than on noisy returns. Then measure where a model disagrees with the consensus, because agreement earned nothing here. Passing the written rationale along with the numbers also mattered: removing it cut returns by about 80 basis points on average.

Caveats: all results are backtests over about five months. The two 13-week windows overlap by four weeks, so they are not independent. As described, the confidence intervals resample the six repeated runs per window, so in our reading they capture run-to-run variation of the models, not the uncertainty from having only two market periods. Factor neutrality holds only on the first day and can drift. The simulated curve relies on the same Sonnet 5.5 return-estimation step as the real tests. The authors are a company publishing results on its own model, and the paper is self-published, not peer reviewed.

Data and code: 320 US stocks, the 40 largest in each of machinery, aerospace and defense, hospitality, banks, insurance, REITs, energy utilities and specialty chemicals. The trading windows are 6 July to 2 October and 8 September to 4 December 2026, with 1,585 and 1,584 catalysts. Training used 965 catalysts resolving between January and June 2026 on about 600 tickers, and forecast accuracy was tested on 282 held-out catalysts. To limit :term:`look-ahead bias`, the windows start after every model's stated or estimated knowledge cutoff, and research goes through a point-in-time search proxy (Exa Snapshot and time-gated SEC EDGAR). Costs assume a $100M portfolio: 2.5 basis points one-way half-spread and commission, square-root market impact, and borrow fees of 50-200 basis points a year. The authors say they share all 38,400 forecast rationales on their website. The paper links no training code or model weights.

Key metrics (average of the two 13-week windows, net of costs, not annualised unless stated):

- Net excess return: base GLM 5.3 Flash -1 basis point, trained model +108, Claude Fable 5.2 +168 (the highest).
- Annualised information ratio: base 0.09, trained 1.59, Opus 5.5 1.74, GPT-6.3 Astra 1.80, Gemini 4 Neon 1.91, Fable 5.2 2.38.
- Without the 10 largest winners and 10 largest losers, the trained model's information ratio falls to 0.80, against -0.86 for the base model and 1.31 for Fable 5.2.
- Trained model's return by position type: contrarian +116 basis points, consensus -8.
- Held-out forecast score (0% is a naive forecast, 100% is perfect): base 27.3%, trained 36.6%. Giving the base model more reasoning effort reached only 31.7%.
- Market background: an equal-weighted basket of the 320 stocks fell 9.5% in the first window and 1.8% in the second.
- Maximum drawdown and win rate are not reported in the text.

Mentioned by co-author `Misha Boyko <https://x.com/mishhman>`__ in `this discussion <https://x.com/mishhman/status/2132545966528180647>`__: "frontier models, while extremely powerful, will gravitate towards consensus. This is because it's hard to be contrarian when you're trained to please everyone." They were quoting `co-author Robert Yang's announcement <https://x.com/GuangyuRobert/status/2132532609381175735>`__.

By Jeffrey Liu, Samantha Marks, Michael Boyko, Kanak Garg, Alexander Lebedev, Richard Pham, Antony Ramirez, Brett Caughran, Tianhang Zhu and Robert Yang (Fundamental Research Labs).

`Read the paper <https://fundamentalresearchlabs.com/research/catalyst-forecast-training>`__

Residual RL Market-Making Loop on Top of Avellaneda-Stoikov
-----------------------------------------------------------

An X post by Bullmart (@BullmartX) proposing a design for :term:`market making` on :term:`perpetual futures <perpetual future>` with reinforcement learning (RL). The author argues that most public RL trading setups fail live because they train one agent on one :term:`order book` with a static historical replay. Real markets change regime, order flow turns toxic, and risk sits at the portfolio level and not inside one contract. The proposal is residual RL: each book starts from the analytical Avellaneda-Stoikov quote, and the learned policy only outputs bounded adjustments to spread and skew, inside a hard risk wrapper. Because every agent can already quote sensibly at step zero, the author says a reward shared across the whole desk is much easier to stabilise than in multi-agent RL trained from scratch. The post's wider claim is that nobody trusts backtests any more, so credibility will come from a live vault with real capital and verifiable profit. The post has no title; the heading is the title of its diagram.

The diagram shows the loop. Its components are:

- **Order book** (mid, spread, depth). The market state of one contract. It feeds the analytical model directly and, with the risk state, the RL policy.
- **Avellaneda-Stoikov, "step 0"** (analytical base, base bid and ask). The classic closed-form market-making model. It shifts the quote centre away from the :term:`mid price` against current inventory and sets the spread width from volatility, risk aversion and order arrival intensity. This gives a working quote before any learning.
- **Book + desk risk** (local inventory plus desk-wide risk). The second input to the policy: the inventory in this book and the aggregate exposure across all books.
- **Residual RL** (plus or minus spread and skew, bounded, desk reward). The learned part. It does not choose prices. It adds a limited correction to the base spread and skew, and is trained on a reward that includes desk-wide profit and not only its own book's.
- **Sum node**. Final quote = analytical base + learned residual.
- **Hard risk wrapper, "overrides RL"** (post-only, inventory caps, kill-switch). Rules outside the learned policy that it cannot change. Orders can only be posted as :term:`maker orders <maker order>`, position size is capped, and trading stops on a loss or fault condition.
- **Live MM vault, "not backtest"** (real capital, verifiable PnL). Execution with real money in a :term:`vault` whose results outsiders can check.
- **Feedback, dashed line** (fills, toxic flow, desk-wide PnL). Live outcomes flow back into the risk state, and so into the policy's input and reward.

In a reply, the author reports one emergent behaviour with a high shared-reward weight (tau = 0.9) and no hard-coded :term:`covariance matrix`: when the BTC book takes a toxic fill, the ETH and SOL books skew their quotes to offload the desk's :term:`beta` where liquidity is cheaper.

Our reading for high-frequency market making:

- The design limits what learning can break. The usual failure of RL quoting is a policy that does something absurd in a state it never saw in training. Here the worst case is the analytical quote plus a bounded error, inside fixed inventory caps. Exploration is also cheaper, because the agent earns roughly the baseline's results from the first step.
- The residual is aimed at what Avellaneda-Stoikov leaves out. The model assumes symmetric, uninformed order arrivals and constant volatility. It has no notion of adverse selection, queue position, regime change or correlated inventory in other books. Those are the things a learned correction can add: widen when flow looks toxic, and skew for desk exposure and not only local inventory.
- The cross-book behaviour is the practical gain. A desk that quotes correlated contracts holds one net exposure. Shedding BTC inventory by skewing quotes in ETH and SOL is a passive hedge that earns the spread instead of paying it. It carries basis risk if the correlation breaks, and it is slower than a taker hedge.
- The bound cuts both ways. A residual that can only nudge spread and skew cannot fix a badly calibrated base model, and it cannot pull quotes faster than the surrounding system allows. The diagram says nothing about latency, queue priority or fill simulation, which decide most high-frequency results. The loop is better read as a quoting-logic layer than a complete high-frequency system.
- Post-only orders remove taker fees and accidental spread crossing, but they also mean the strategy cannot hedge aggressively when inventory runs away. The inventory caps and kill-switch then carry all the tail risk.
- Learning from live fills means the data depends on the policy's own quotes, and a desk-wide reward makes it hard to tell which book earned what. The post does not say how training is kept stable or how much it relies on simulation first.

The post gives no code, no performance figures and no vault address, and the emergent hedging claim is unverified. It is a design sketch.

By Bullmart (`@BullmartX <https://x.com/BullmartX>`__), published December 21, 2026.

`Read the post <https://x.com/BullmartX/status/2134913062368862277>`__.

Performance Functions and Reinforcement Learning for Trading Systems and Portfolios
-----------------------------------------------------------------------------------

An early paper on training a trading system directly on its trading performance instead of on forecast accuracy. It uses recurrent reinforcement learning, in which the current position is an input to the next decision, so the system can take transaction costs into account.

Our summary: this is where the differential :term:`Sharpe` ratio comes from. The ordinary Sharpe ratio is calculated over a whole period, which makes it awkward as a step-by-step reward. The differential version measures how much each new return changes a running Sharpe ratio, so a model can learn from every trade as it happens. Many later papers that train on the Sharpe ratio build on this idea.

Data and code: simulated markets, and monthly allocation between the S&P 500 and Treasury bills over a 1970-1994 test period. We did not find a code release.

Key metrics: the abstract reports that training on the differential Sharpe ratio gives more consistent results than maximising profit, and that both beat a system trained to minimise squared forecast error. It gives no Sharpe or drawdown figures. We could not get the full text, so this entry is based on the abstract. The authors' open follow-up, `Reinforcement Learning for Trading <https://proceedings.neurips.cc/paper_files/paper/1998/file/4e6cd95227cb0c280e99a195be5f6615-Paper.pdf>`__, covers the same S&P 500 test, with results listed under `Learning to Trade via Direct Reinforcement`_.

By John Moody, Lizhong Wu, Yuansong Liao, and Matthew Saffell.

`Read the paper <https://doi.org/10.1002/(SICI)1099-131X(1998090)17:5/6%3C441::AID-FOR707%3E3.0.CO;2-%23>`__

Learning to Trade via Direct Reinforcement
------------------------------------------

The best-known paper on recurrent reinforcement learning for trading. The model learns its positions directly by improving a risk-adjusted return after :term:`transaction costs <Transaction cost>`. It needs neither a price forecast nor an estimate of the value of each state, which is what Q-learning relies on.

Our summary: the argument is that trading gives feedback straight away, so there is no need for methods built for games where the reward comes only at the end. Learning the position directly also gives a much smaller model: a single unit beat a Q-learning network with 30 hidden units, and trained about 150 times faster. The paper adds a second training target, the differential downside deviation ratio, which penalises only losses. That makes it an early example of training on something other than the Sharpe ratio.

Data and code: artificial price series, half-hourly US dollar/British pound quotes for the first eight months of 1996, and monthly S&P 500 and Treasury bill data for 1950-1994 with 84 economic and financial inputs. We did not find a code release.

Key metrics:

- S&P 500 and Treasury bills, 1970-1994, with 0.5% transaction costs: :term:`Sharpe` ratio of 0.83 for the paper's method, 0.63 for Q-learning and 0.34 for buy and hold. Total profits were 5,860%, 3,359% and 1,348%.
- Dollar/pound: 15% annualised return and a Sharpe ratio of 2.3 over about six months, paying the bid-ask spread, with one trade every five hours on average.

The authors warn that the currency quotes were indicative, so the prices may not have been tradeable. The stock result rests largely on being short in a few periods such as 1974 and 1987.

`An author-formatted copy is available here <https://people.idsia.ch/~juergen/rnnaissance2003talks/MoodySaffellTNN01.pdf>`__.

By John Moody and Matthew Saffell.

`Read the paper <https://doi.org/10.1109/72.935097>`__

Deep Reinforcement Learning for Trading
---------------------------------------

The paper tests three deep reinforcement learning methods on 50 liquid :term:`futures <Futures>` across commodities, equity indices, fixed income and currencies: deep Q-learning (DQN), policy gradients (PG) and advantage actor-critic (A2C). The agents see past returns and momentum indicators and choose a position for each contract.

Our summary: the useful idea is the reward. Each day's profit is scaled by recent :term:`volatility <Volatility>`, so positions shrink in turbulent markets and no single contract dominates training. Costs are part of the reward, and a higher cost setting teaches the agent to trade less. The agents maximise volatility-scaled profit, not the Sharpe ratio itself, which the authors leave for future work.

Data and code: daily futures data from Pinnacle, tested from 2011 to 2019. The data is commercial and we did not find an official code release.

Key metrics, after transaction costs and with portfolio volatility targeting, for all contracts together:

- :term:`Sharpe` ratio of 1.29 for DQN, 1.05 for A2C and 0.75 for PG.
- Benchmarks: 0.44 for a rule that follows the sign of the past year's return, 0.09 for a MACD signal and 0.06 for long only.
- DQN and A2C stay profitable with costs up to 25 basis points.

The advantage is not universal. On equity indices, long only had a Sharpe ratio of 0.69 against 0.65 for DQN, because those markets mostly rose during the test.

By Zihao Zhang, Stefan Zohren, and Stephen Roberts.

`Read the paper <https://arxiv.org/abs/1911.10107>`__

Integrating Survival Into Reward Functions for Reinforcement Learning in Financial Trading
------------------------------------------------------------------------------------------

The paper argues that common performance measures each miss something: the :term:`Sortino` ratio can look excellent just before a crash, and the :term:`Calmar ratio` ignores day-to-day volatility. It proposes GRTSS, which is the Sortino ratio divided by one plus the :term:`maximum drawdown <Maximum Drawdown>`, and a second measure, MAIL, which combines win rate with the ratio of average win to average loss.

Our summary: the practical part is Soft-GRTSS, a smooth version of the measure that a reinforcement learning agent can be trained on. The maximum drawdown depends only on the single worst point, which gives a model little to learn from. The smooth version spreads the signal over the whole drawdown path. It also adds a small constant so that the ratio does not blow up when there are almost no losses.

Our analysis: the penalty is milder than the word "survival" suggests. Even a total loss only halves the score, so a high enough Sortino ratio can still outweigh a very deep drawdown. A hard drawdown limit is a safer choice if avoiding ruin is the real requirement.

Data and code: Monte Carlo simulations, daily data for the S&P 500, gold, EUR/USD and Bitcoin for 2020-2024, and one synthetic price path for the training test. We did not find a code release.

Key metrics:

- Gold scores 0.90 on GRTSS against 0.73 for Bitcoin, although Bitcoin returned 51.4% against 13.1%. Bitcoin's maximum drawdown was 76.6%, gold's 20.9%.
- An agent trained with proximal policy optimisation (PPO) ended a 2,000-step synthetic path with sudden falls of 15% and 25% at 1.83 times its starting equity.

The training test is a proof of concept. It uses one synthetic path, leaves transaction costs to future work, and does not compare against agents trained on the Sharpe or Sortino ratio.

By Reza Roshanpour, Mohammadreza Parsanejad, and Mir Saman Pishvaee.

`Read the paper <https://link.springer.com/article/10.1007/s44163-026-01643-z>`__

Beyond Model Capacity: An Empirical Study of PPO for Portfolio Allocation
-------------------------------------------------------------------------

The paper asks why a reinforcement learning agent that picks Taiwanese stocks loses to :term:`buy and hold`. The agent is trained with proximal policy optimisation (PPO, see `Proximal Policy Optimization Algorithms`_) and holds the top 15 of 103 stocks each day. The authors train 100 models under the same protocol and test the usual explanations one by one: too little training, features without signal, and a network that is too small.

Our summary: none of these explanations holds up. Random portfolios that trade as much as the agent do about equally well, so the agent shows no clear stock-picking skill. A simple 60-day :term:`momentum` rule, built from information the network already receives, beats both. The same network can also learn to copy that rule and make money, so its size is not the limit. When PPO continues training from such a copy, results get worse, even on PPO's own training objective. The authors suspect two causes, which they have not proven: random exploration, which adds costly trading, and giving credit to 104 outputs when only 15 stocks are traded.

The tests are a useful checklist for any trading agent. Compare it with random picks at the same :term:`turnover`, with a simple rule at the same cost, and with a portfolio that never trades. Then check whether training improves the objective it is meant to improve.

Data and code: daily closing prices of 103 Taiwanese stocks from January 2016. Training ends in 2021, validation covers 2022-2024, and the test runs from January 2025 to July 2026. A second check uses 98 S&P 100 stocks. Trades cost 0.15% per side. The authors say the analysis code will be published. The price data has vendor restrictions.

Key metrics, test period, after costs:

- Buy and hold returned 240.1%, the momentum rule 308.4%, the median PPO model 189.7% and the median random portfolio with matched turnover 189.1%.
- 29 of 100 PPO models beat buy and hold. Of the 32 networks that copied the momentum rule, 25 did, with a median return of 341.3%.
- The stocks PPO picked earned 1.50 basis points a day more than the universe, but its trading cost 2.81.
- In eight runs where PPO continued from a copied policy, the median return fell from 387.4% to 199.3%.
- The copied policies had :term:`Sharpe` ratios from 1.22 to 3.31 and :term:`maximum drawdowns <Maximum Drawdown>` from 27% to 39%.

Absolute returns are too optimistic. All stocks survived the whole period (:term:`survivorship bias`), the test was a strong bull market, and trades fill at the same closing price used for the decision. With a one-day delay, the momentum rule returned 214.7%, below buy and hold.

By Shun-Wen Lin, Mi-Yen Yeh and Wei-Pang Kao (Academia Sinica).

`Read the paper <https://arxiv.org/abs/2611.35631>`__

M3FT: Micro-Macro-Micro Reasoning for Multi-Agent Cryptocurrency Perpetual Futures Trading
------------------------------------------------------------------------------------------

M3FT combines large language models (LLMs) with reinforcement learning to trade four Binance :term:`perpetual futures <perpetual future>` (BTC, ETH, BNB and DOT) from one shared margin account. The language model turns numerical market data into a written view of the market. A separate trading agent for each contract then uses both the numbers and the text to set its position.

Our summary: the language model gets no news or other extra data, so the test isolates whether describing the same numbers in words helps. The agents for the four contracts exchange views and review the joint risk before trading. The LLM itself is not trained; only the trading policy learns. The account simulation is more realistic than in many crypto studies: it includes fees, signed :term:`funding <Funding rate>` payments, margin and :term:`liquidation`, and trades at the first price of the next day.

Data and code: daily Binance data from January 2021 to July 2026, with the test period starting in June 2025. Fees are 0.04% per trade and positions can reach three times the account value. The paper does not link to code.

Key metrics, average per 120-day test episode, with the standard deviation across four training seeds:

- The best M3FT version (DeepSeek with the MADDPG learning method) returned 9.9% ± 16.2%, with a :term:`Sharpe` ratio of 0.37 and a :term:`maximum drawdown` of 29.2%.
- The most balanced version (GPT with MATD3) returned 5.6% ± 10.9%, with a Sharpe ratio of 0.34 and a maximum drawdown of 19.4%.
- All four agents trained on numbers alone lost money on average, from -0.9% to -9.1%.
- Asking the language model directly for positions, without any training, returned 4.6%.

The evidence is weak. The variation between seeds is larger than the average returns, and Sharpe ratios are low. The best version used 2.7 times :term:`leverage` on average and placed 81% of its positions near the limit. The six test episodes come from about 13 months of data, so they overlap. :term:`Slippage` and order book depth are not modelled.

By Jiashun Wang, Beile Wang, Guangyan Gan, Wentao Zhang, Siguang Li, Shuo Sun, Yunbo Lu and Lin William Cong.

`Read the paper <https://arxiv.org/abs/2611.10586>`__

Certifying Reward Alignment in Portfolio Reinforcement Learning
---------------------------------------------------------------

An investor's goal has to be translated into a reward before a reinforcement learning agent can learn it. This paper shows that an agent can maximise its reward very well and still follow a different goal from the one intended. The authors build a test that separates two kinds of error: a reward that does not match the goal, and an agent that has not learned the reward properly.

Our summary: the goal studied is the classic trade-off between average return and variance at the end of the investment period. A common shortcut is to reward each step's profit minus a penalty on its square. This penalises gains as well as risk, and it ignores how today's position interacts with later ones. The authors correct the reward for both effects. They also calculate an upper limit on how much the agent could gain by changing a single decision, which can serve as an acceptance test before deployment.

The main lesson for practitioners is a limit. Matching the goal more closely did not improve historical investment results. A correct reward makes the agent do what was asked, but it does not fix poor return and risk estimates.

Data and code: simulated markets with two regimes, and monthly US industry portfolios from Kenneth French's data library for 1990-2025 (10, 30 and 49 industries). Code, data and results are in the `Reward-alignment repository <https://github.com/DataismLab/Reward-alignment>`__.

Key metrics:

- In the simulated markets, the corrected reward reduced the distance to the ideal policy by 59.2%, and the possible gain from changing one decision by 81.4%.
- The same correction inside PPO reduced them by 33.3% and 49.8%.
- On ten industries, the corrected reward had a :term:`Sharpe` ratio of 0.570, against 0.573 for the uncorrected one. Equal weights reached 0.622 and the minimum variance portfolio 0.645.
- The acceptance test needs a lot of data. Even with 786,432 fresh observations, an example with a strict tolerance was inconclusive.

The historical test checks a one-period portfolio calculation, not the reinforcement learning agents. Maximum drawdown and annual return are not among the main reported results.

By Matin Tavakoli, Seyedreza Tavakoli, Faezeh Salmani, Amir Amini, Mohammad Hossein Rohban, Gholamali Aminian and Ali Habibnia. Accepted at a workshop of ACM ICAIF 2026.

`Read the paper <https://arxiv.org/abs/2610.34153>`__

FinRL-X: An AI-Native Modular Infrastructure for Quantitative Trading
---------------------------------------------------------------------

FinRL-X is an open-source trading framework from the AI4Finance Foundation, the group behind FinRL. It covers data, strategy, :term:`backtesting <Backtest>` and live order execution. Its central idea is that every strategy component outputs the same thing: a list of target portfolio weights. The backtest and the broker connection both read those weights, so the strategy does not have to be rewritten for live trading.

Our summary: a strategy is built in four steps: choose the stocks, allocate between them, adjust for market timing, and apply a risk limit to the whole portfolio. Each step can be a simple rule or a trained model. This makes it easy to swap one part and measure its effect. The paper's own comparison shows why that matters: most of the improvement came from the timing rule, not from reinforcement learning.

Data and code: US stocks and ETFs, January 2018 to October 2025, with costs of 0.10% per side, followed by paper trading at Alpaca from October 2025 to March 2026. The code is in the `FinRL-Trading repository <https://github.com/AI4Finance-Foundation/FinRL-Trading>`__ under the Apache 2.0 licence.

Key metrics, backtest:

- Reinforcement learning without timing: 12% a year, :term:`Sharpe` ratio 0.55, :term:`maximum drawdown` 31%.
- Reinforcement learning with timing: 17% a year, Sharpe ratio 0.89, maximum drawdown 27%.
- Equal weights with the timing step: 14% a year, Sharpe ratio 0.87, maximum drawdown 23%.
- Minimum variance with the timing step: 16% a year, Sharpe ratio 0.90, maximum drawdown 27%.
- SPY: 14% a year with a Sharpe ratio of 0.84. QQQ: 19% a year with a Sharpe ratio of 0.95.
- A separate weekly rotation strategy returned 22.3% a year with a Sharpe ratio of 1.10, a maximum drawdown of 21.5% and a win rate of 54.8%.

In paper trading, a combined strategy gained 19.8% while SPY lost 2.5%, with a maximum drawdown of 12.2%. The period is under five months, and the authors say it is not meant as evidence of an edge. The rotation strategy comes from a separate results table, which starts at a different date and gives different figures for SPY and QQQ, so do not compare it directly with the other results.

By Hongyang Yang, Boyu Zhang, Yang She, Xinyu Liao and Xiaoli Zhang (AI4Finance Foundation).

`Read the paper <https://arxiv.org/abs/2603.21330>`__

Optimizing Portfolio with Two-Sided Transactions and Lending: A Reinforcement Learning Framework
------------------------------------------------------------------------------------------------

The paper trains a reinforcement learning agent to manage 12 cryptocurrencies on the Binance :term:`perpetual futures <perpetual future>` market. Unlike most earlier work, the agent can go short as well as long, and it can lend or borrow USDT. It :term:`rebalances <Rebalance>` every four hours using the last 48 hours of prices.

Our summary: the agent uses Soft Actor-Critic, a method suited to continuous choices such as portfolio weights. The key design choice is the reward. It counts profits and losses for each asset separately and weighs losses 25 times more than profits, with a smaller penalty on trading costs. An agent trained on plain returns did not learn a stable policy in the same setup. The way the paper writes long, short and cash weights into one action is useful for anyone building a similar agent.

Data and code: hourly prices from CryptoDataDownload in two 16-month periods, each with 12 months of training and 4 months of testing. The tests cover May to September 2022 and June to October 2023. Trading fees are 0.05%, lending earns 3% a year and borrowing costs 5%. The paper does not link to code.

Key metrics, after trading fees, for each four-month test:

- 2022: total return 575.6%, :term:`maximum drawdown` 65.5%, :term:`Sortino` ratio 14.4, win rate 52.8%. The return-only agent made 33.6%, and the traditional portfolio methods lost 25% to 28%.
- 2023: total return 145.6%, maximum drawdown 18.4%, Sortino ratio 5.4, win rate 51.7%. The return-only agent made 20.4%, and the traditional methods lost 1% to 5%.
- Reported :term:`Sharpe` ratios are 10.5 and 3.6. The paper does not explain how they are scaled.

Treat these returns with caution. Two short tests are little evidence, and a 65.5% drawdown would be unacceptable to most investors. The paper does not mention :term:`funding <Funding rate>` payments, which are a real cost or income on perpetual futures. It assumes that every trade fills instantly without moving the price and that loans need no collateral. `Certifying Reward Alignment in Portfolio Reinforcement Learning`_, which shares an author, later tested a restricted long-only version of this reward on US industry portfolios, where its Sharpe ratio was 0.449 against 0.622 for equal weights.

By Ali Habibnia and Mahdi Soltanzadeh.

`Read the paper <https://arxiv.org/abs/2408.05382>`__

Reinforcement Learning with Maskable Stock Representation for Portfolio Management in Customizable Stock Pools
--------------------------------------------------------------------------------------------------------------

Most reinforcement learning agents for portfolios are trained on a fixed list of stocks and must be retrained when the list changes. This paper presents EarnMore, which is trained once on a large pool and can then trade any subset of it. Investors can add or remove stocks while it runs.

Our summary: stocks outside the chosen pool are replaced with a learned "masked" placeholder, so the input keeps the same size. During training, random stocks are hidden and the model has to reconstruct their prices, which teaches it how stocks relate to each other. A final step concentrates the portfolio in the strongest candidates and pushes small weights towards zero. The idea is useful wherever the tradable universe changes over time, for example with crypto listings and delistings. One limit is that a stock must already be in the large training pool.

Data and code: daily Yahoo Finance data for US stocks from 2007 to 2022, with pools of 420 S&P 500 stocks and 28 Dow Jones stocks, plus three smaller pools from each. Results average three test periods between January 2018 and June 2022, with three seeds each. The code is in the `EarnMore repository <https://github.com/DVampire/EarnMore>`__.

Key metrics, full stock pools:

- S&P 500: 97.2% a year, :term:`Sharpe` ratio 2.03 and :term:`maximum drawdown` 28.1%. The best competing method, DeepTrader, had 60.3%, 1.98 and 28.6%. The market had 9.3%, 0.56 and 26.2%.
- Dow Jones: 47.3% a year, Sharpe ratio 1.45 and maximum drawdown 21.7%. DeepTrader had 32.2%, 1.34 and 21.2%.
- On the six smaller pools, EarnMore returned 43% to 123% a year without retraining.

The gain over DeepTrader on the S&P 500 is mostly higher risk: :term:`volatility` was about three quarters higher, and the Sharpe ratio rose by only 2.6%. The paper's portfolio formula has no trading cost, and we found no cost assumption in the text. Returns this high from daily trading should be tested again with costs.

By Wentao Zhang, Yilei Zhao, Shuo Sun, Jie Ying, Yonggang Xie, Zitao Song, Xinrun Wang and Bo An. Published at the ACM Web Conference 2024.

`Read the paper <https://arxiv.org/abs/2311.10801>`__

Proximal Policy Optimization Algorithms
---------------------------------------

This is the original paper on proximal policy optimisation (PPO), one of the most widely used reinforcement learning algorithms and the basis of many trading agents on this page. PPO learns by trying actions in an environment, then adjusting its policy towards the actions that worked better than expected.

Our summary: learning several times from the same batch of experience saves data, but it can change the policy too much and ruin it. PPO solves this with a simple limit, called clipping. Once an action has become about 20% more or less likely than before, the algorithm gains nothing from pushing it further. An earlier method, TRPO, had a similar aim but was harder to implement.

For trading, two points matter. PPO needs fresh experience from its current policy, so in practice it learns in a market simulator. A simulator that replays history does not react to the agent's own orders, and repeated training on the same history invites :term:`overfitting`. Clipping also limits the size of each update, not the risk of the resulting portfolio. Position and loss limits still have to be added separately.

Data and code: simulated robot control tasks and 49 Atari games, with no financial data. A maintained open-source version is available in `Stable-Baselines3 <https://github.com/DLR-RM/stable-baselines3>`__.

Key metrics (game and control scores, not trading results):

- On seven robot tasks, clipping at 20% scored 0.82 on average, where 0 is a random policy and 1 the best result. Without any limit the score was -0.39.
- On Atari, PPO learned fastest in 30 of 49 games, against 18 for ACER and 1 for A2C.
- By performance at the end of training, ACER won 28 games and PPO 19.

By John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford and Oleg Klimov (OpenAI).

`Read the paper <https://arxiv.org/abs/1707.06347>`__

Offline Reinforcement Learning with Implicit Q-Learning
-------------------------------------------------------

Offline reinforcement learning learns from a fixed record of past decisions, without trying anything new. The difficulty is that an algorithm may overestimate actions that do not appear in the record, because nothing in the data corrects it. Implicit Q-learning (IQL) avoids this by never evaluating an action that is not in the data.

Our summary: IQL looks at the range of outcomes for the recorded actions in similar situations and estimates what the better ones achieve. It then copies the recorded actions, giving more weight to those that did better than expected. It can combine good parts of different mediocre records into a better overall policy. It is also simple and fast to train.

For trading, the natural use is learning from logged orders or past portfolio decisions. The log must contain enough variety. If it comes from one strategy that always acts the same way, there is little to learn about alternatives. The results of actions that were never taken remain unknown.

Data and code: D4RL, a standard benchmark of simulated robot tasks, with no financial data. The code is in the `implicit_q_learning repository <https://github.com/ikostrikov/implicit_q_learning>`__.

Key metrics (benchmark scores, not trading results; higher is better):

- Maze tasks, which require combining parts of different records: 378.0 in total, against 303.6 for CQL, the best earlier method.
- Movement tasks: 692.4, about the same as CQL at 698.5.
- Training took about 20 minutes, against 80 for the authors' own fast version of CQL.
- With further live practice, the maze score rose from 370.1 to 473.7. CQL went from 151.5 to 231.1.

By Ilya Kostrikov, Ashvin Nair and Sergey Levine (University of California, Berkeley).

`Read the paper <https://arxiv.org/abs/2110.06169>`__

Deep Reinforcement Learning at the Edge of the Statistical Precipice
--------------------------------------------------------------------

Reinforcement learning results change from one training run to the next, even with the same settings. Most papers report an average or median of only three to ten runs and ignore this uncertainty. The authors show that several published comparisons of algorithms are therefore unreliable, and they propose better ways to report results. The paper received an Outstanding Paper Award at NeurIPS 2021.

Our summary: there are three recommendations.

- Report a confidence interval, not a single number. The paper uses the bootstrap, which resamples the existing runs.
- Show the full distribution of scores across runs and tasks.
- Use the interquartile mean, which is the average of the middle half of the results. Outliers affect it less than the mean, and it needs fewer runs than the median.

The same problem applies to trading agents: one good :term:`backtest` from one random seed says little. Report all seeds and the spread between them. More seeds do not replace more market history, however. Every seed is tested on the same past prices, so this method measures the uncertainty of training, not whether the strategy will work in a new market.

Data and code: Atari games, the DeepMind Control Suite and Procgen, with no financial data. The methods are available in the open-source `rliable library <https://github.com/google-research/rliable>`__.

Key metrics (not trading results):

- The case study trained five algorithms 100 times each on 26 Atari games.
- Reliable conclusions from the median needed about 50 to 100 runs, far more than the three to ten that are common.
- With the interquartile mean, confidence intervals were already reasonable with about 10 runs.
- In the DeepMind Control Suite, most algorithms did not consistently beat the ones they claimed to improve on.

By Rishabh Agarwal, Max Schwarzer, Pablo Samuel Castro, Aaron Courville and Marc G. Bellemare.

`Read the paper <https://arxiv.org/abs/2108.13264>`__
