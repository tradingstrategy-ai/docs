.. meta::
   :description: Research papers and posts on volatility modeling, GARCH, HAR models, realized volatility forecasting, and stochastic volatility.

Volatility Modeling
~~~~~~~~~~~~~~~~~~~

Volatility modeling sits at the intersection of financial econometrics and practical risk management. From Engle's ARCH model through the HAR cascade to modern deep learning approaches, the field has progressively improved its ability to forecast the volatility that directly determines position sizes, risk capital allocations, and option prices. A central stylized fact — that volatility clusters, mean-reverts, and exhibits long memory — constrains the class of useful models and explains why simple GARCH(1,1) remains competitive with far more complex alternatives.

This collection spans the core modeling traditions: the ARCH/GARCH family and its extensions for conditional heteroskedasticity, the Heterogeneous Autoregressive (HAR) model as the standard realized-volatility benchmark, neural-network approaches from LSTM to convolutional architectures, regime-switching models including Markov-switching GARCH for Bitcoin, and stochastic volatility frameworks. Practical entries cover log-return normalization for options pricing and the volatility paradox in systematic crypto trading. The connecting theme is that volatility forecasting is high-stakes: getting it wrong by a factor of two has a direct and proportional impact on strategy returns.

Related topics include :doc:`Risk Management <./risk-management>` for volatility-targeting position sizing frameworks, :doc:`Market Regimes <./market-regimes>` for regime-switching volatility models, and :doc:`Portfolio Construction <./portfolio-construction>` for covariance estimation and portfolio volatility control.

For complete worked examples of trading strategies and individual factors, see :doc:`Strategy Examples <./strategy-examples>` and :doc:`Factor Examples <./factor-examples>`.

Volatility-Managed Portfolios
------------------------------

Alan Moreira and Tyler Muir (Journal of Finance, 2017) show that managed portfolios which scale down exposure when volatility is high and scale up when volatility is low produce large alphas, higher Sharpe ratios, and large utility gains for mean-variance investors. They document the effect across the market factor, value, momentum, profitability, return on equity, investment, and betting-against-beta factors, as well as the currency carry trade. The mechanism is simple: changes in volatility are not offset by proportional changes in expected returns, so volatility timing adds value even without forecasting returns.

Our summary: this is the canonical reference for the idea that cutting risk in high-volatility regimes improves risk-adjusted performance almost universally across equity and macro factors. What makes the result powerful is its breadth — the same volatility-scaling overlay helps nearly every standard factor portfolio. For practitioners, the paper justifies the common CTA and risk-parity practice of volatility targeting as an ex-post optimal behaviour, and it is the natural companion to the Kim-Tse-Wald paper on TSMOM and volatility scaling, which asks how much of trend-following alpha is really the vol-scaling overlay rather than the direction signal.

Key metrics: volatility-managed versions of the market, value, momentum, and other factor portfolios produce statistically significant alphas relative to their unmanaged counterparts, with material improvements in Sharpe ratios. The effect is robust across the full sample (1926–2015 for equity factors) and across international markets and asset classes.

`Read the paper <https://conference.nber.org/confer/2016/LTAMs16/Moreira_Muir.pdf>`__

Early Birds Get the Vol: Morning Volatility Uncertainty and Variance Risk Premium
----------------------------------------------------------------------------------

This paper documents that morning volatility-of-volatility (VVIX), measured at 10:00 EST during the U.S.–European market overlap, strongly predicts next-day variance asset returns. The predictive power peaks with t-statistics reaching 5.6 and adjusted R-squared of 2.6%, but diminishes after 11:00 EST. The authors attribute this to limited attention and slow-moving beliefs: elevated morning VVIX signals heightened uncertainty, yet prices do not fully adjust until the following day, making variance assets temporarily "too cheap". Conversely, low morning VVIX makes the usual negative variance risk premium more pronounced. Intraday returns show a flat relationship with morning VVIX on high-uncertainty days, while close-to-close returns exhibit strong predictability — consistent with delayed price adjustment rather than a standard risk premium.

A long-short trading strategy that buys variance assets following high morning VVIX and sells following low morning VVIX achieves annualised Sharpe ratios of 1.51 to 2.87 across SPX straddles, VIX straddles, variance swaps, and VIX futures (using the 75th percentile threshold). VIX futures deliver a Sharpe of 2.09, nearly four times the unconditional benchmark of 0.54. The long-only leg is particularly strong, with Sharpe ratios of 2.52 (SPX straddles), 2.41 (VIX straddles), and 3.24 (VIX futures) at the 75th percentile. The short-only leg generates Sharpes of 1.46 to 2.37. Results remain economically meaningful after transaction costs.

Mentioned by `Piotr Pomorski (@PtrPomorski) <https://x.com/PtrPomorski>`__ in `this discussion <https://x.com/PtrPomorski/status/2037954400719626309>`__: "this one is good".

By Rodrigo Hizmeri and Mattia Bevilacqua.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6212458>`__

A Simple Approximate Long-Memory Model of Realized Volatility
-------------------------------------------------------------

Fulvio Corsi proposes the Heterogeneous Autoregressive model of Realized Volatility (HAR-RV), an additive cascade of volatility components defined over daily, weekly, and monthly horizons. The model captures the empirically observed long-memory behavior of realized volatility through a parsimonious structure — a constrained AR model with three regressors: yesterday's daily RV, last week's average daily RV, and last month's average daily RV. Despite having no true long-memory mechanism, the HAR-RV successfully reproduces slow hyperbolic decay in the autocorrelation function, fat tails, and multi-scaling properties of financial returns. Published in the Journal of Financial Econometrics, Vol. 7, No. 2, 2009.

Our summary: this is the single most important baseline paper for anyone forecasting realized volatility. The HAR-RV is the benchmark that every subsequent model — HARNet, regime-switching HAR, machine-learning volatility forecasters — must beat. Its power comes from the Heterogeneous Market Hypothesis insight that traders operating at different frequencies (daily, weekly, monthly) create a cascade of volatility components. The model's practical appeal is that it requires only simple OLS estimation, is trivially reproducible, and still outperforms many far more complex alternatives.

Key metrics: the HAR-RV model outperforms standard AR, ARFIMA, and GARCH models in out-of-sample realized-volatility forecasting for the S&P 500 across daily, weekly, and monthly horizons.

`Read the paper <https://academic.oup.com/jfec/article-abstract/7/2/174/856522>`__

A Multiple Regime Smooth Transition Heterogeneous Autoregressive Model for Long Memory and Asymmetries
------------------------------------------------------------------------------------------------------

Michael McAleer and Marcelo C. Medeiros extend the HAR-RV model to a nonlinear multiple-regime framework using logistic smooth-transition functions. The resulting model simultaneously captures long-memory behavior through the HAR cascade structure and asymmetric, nonlinear volatility dynamics through regime-dependent coefficients. The paper develops a sequence of specification tests to determine the number of regimes and presents an estimation procedure for the smooth-transition HAR model. Published in the Journal of Econometrics, Vol. 147, No. 1, 2008.

Our summary: this is the first systematic extension of HAR to nonlinear regimes, and it answers whether adding regime-dependent behavior to HAR improves on the linear version. The smooth-transition mechanism allows model coefficients to change gradually as a function of an observable transition variable, which is more realistic than abrupt switching for capturing how markets transition between calm and turbulent states.

Key metrics: the multiple-regime smooth-transition HAR model improves in-sample fit relative to the linear HAR baseline, particularly for capturing sign and size asymmetries in volatility dynamics.

`Read the paper <https://www.sciencedirect.com/science/article/pii/S0304407608001280>`__

Forecasting Realised Volatility Using Regime-Switching Models
-------------------------------------------------------------

Yi Ding, Dimos S. Kambouroudis, and David G. McMillan extend standard AR and HAR models for realised-volatility forecasting to include nonlinearity through smooth transition and Markov-switching approaches. Using daily data for eight international stock markets over 2007-2021, the paper provides a comprehensive comparison using both statistical forecast evaluation metrics and economic (risk management) metrics including Value-at-Risk and Expected Shortfall. Published in the International Review of Economics & Finance, Vol. 101, 2025.

Our summary: this is the most up-to-date comparison of regime-switching approaches applied to HAR-style realized-volatility forecasting. The headline finding is nuanced: regime-switching models do improve both in-sample fit and out-of-sample forecasts, but the out-of-sample gains are less clear-cut at the daily horizon and become stronger at longer horizons. The paper also finds that Markov switching is preferred to smooth transition.

Key metrics: regime-switching HAR models outperform linear HAR in-sample and generally out-of-sample, with Markov-switching preferred over smooth transition. Daily-horizon gains are less clear-cut than weekly and monthly.

`Read the paper <https://www.sciencedirect.com/science/article/pii/S105905602500334X>`__

Realized Volatility Forecasting with Neural Networks
----------------------------------------------------

Andrea Bucci compares feed-forward and recurrent neural-network architectures for realized-volatility forecasting, with particular emphasis on LSTM and NARX models against more traditional econometric baselines. The paper argues that volatility is a natural fit for neural methods because the target exhibits both long memory and nonlinear dependence, and evaluates whether those properties can be captured more effectively by recurrent architectures than by classical linear or semiparametric alternatives.

Our summary: this is one of the cleaner early references showing that neural nets can be genuinely useful for volatility forecasting rather than just fashionable. The important point is not simply that an LSTM beats a benchmark once, but that architectures designed to retain long-range temporal information consistently help when the volatility process becomes more unstable.

Key metrics: recurrent neural networks outperform the traditional econometric competitors in realized-volatility forecasting, with LSTM and NARX delivering the strongest results. The advantage is especially visible in highly volatile periods.

`Read the paper <https://academic.oup.com/jfec/article/18/3/502/5856840>`__

A Machine Learning Approach to Volatility Forecasting
-----------------------------------------------------

Kim Christensen, Mathias Siggaard, and Bezirgen Veliyev study realized-variance forecasting for Dow Jones Industrial Average constituents using a broad set of machine-learning methods, including regularized regressions, tree models, and neural networks, benchmarked against the HAR family. A key design choice is that the ML models are not given an unfair advantage through exhaustive tuning: the authors deliberately keep implementation simple and then ask whether generic ML still improves materially on the standard realized-volatility toolkit.

Our summary: the paper is useful because it shows that the gains from ML do not have to come from exotic feature sets or aggressive optimisation. Even with only daily, weekly, and monthly realized-variance lags, ML competes strongly and often wins, which suggests the main edge comes from learning a richer persistence structure than linear HAR models can express.

Key metrics: ML beats the HAR lineage even when the predictor set is restricted to daily, weekly, and monthly realized-variance lags, and the gains become larger at longer forecast horizons.

`Read the paper <https://academic.oup.com/jfec/article/21/5/1680/6612759>`__

Volatility Forecasting with Machine Learning and Intraday Commonality
---------------------------------------------------------------------

Chao Zhang, Yihuang Zhang, Mihai Cucuringu, and Zhongmin Qian forecast intraday realized volatility by pooling information across stocks and explicitly exploiting commonality in intraday volatility together with a market-volatility proxy. The paper moves beyond single-series forecasting and tests whether cross-sectional structure can be used to train models that generalize not just within a stock, but across previously unseen names as well.

Our summary: this is one of the more practically interesting volatility papers because it treats volatility as a partially shared phenomenon rather than a completely separate process for each asset. That framing matters in production settings where you want a single model to transfer across a universe instead of maintaining one bespoke forecaster per stock.

Key metrics: neural networks outperform linear regressions and tree-based models for intraday realized-volatility forecasting and the gains remain robust when applied to stocks absent from the training set.

`Read the paper <https://academic.oup.com/jfec/article/22/2/492/7081291>`__

HARNet: A Convolutional Neural Network for Realized Volatility Forecasting
--------------------------------------------------------------------------

Rafael Reisenhofer, Xandro Bayer, and Nikolaus Hautsch introduce HARNet, a convolutional architecture designed as a structured deep-learning extension of the classic HAR model. The model uses a hierarchy of dilated convolutions so the receptive field grows quickly without a comparable blow-up in parameters, and it is initialized so that before training it reproduces the corresponding HAR forecast exactly, making the transition from econometric baseline to neural refinement unusually transparent.

Our summary: HARNet is compelling because it does not ask practitioners to abandon the HAR intuition that has worked well for realized-volatility forecasting. Instead it starts from HAR, then adds learnable nonlinear filters on top of the same multi-horizon logic. That makes it one of the better examples of a finance-aware deep architecture: the gains come from extending a sensible domain prior rather than replacing it with an unconstrained network.

Key metrics: across three stock-market indexes, HARNet improves meaningfully on its HAR baselines in realized-volatility forecasting. Code and data available at `GitHub <https://github.com/mdsunivie/HARNet>`__.

`Read the paper <https://arxiv.org/abs/2205.07719>`__

DeepVol: Volatility Forecasting from High-Frequency Data with Dilated Causal Convolutions
------------------------------------------------------------------------------------------

Fernando Moreno-Pino and Stefan Zohren propose DeepVol, a dilated-causal-convolution model that forecasts next-day volatility directly from raw high-frequency intraday data rather than relying on precomputed realized measures alone. The paper is motivated by the idea that once the data are compressed into handcrafted realized-volatility features, some predictive information may already have been discarded, especially in the shape and timing of intraday volatility bursts.

Our summary: this is the closest match to the "raw input" version of volatility forecasting. The main contribution is not just a different architecture, but the end-to-end stance that the model should learn directly from intraday sequences instead of from manually aggregated volatility proxies.

Key metrics: using two years of NASDAQ-100 intraday data, DeepVol delivers more accurate day-ahead volatility forecasts and more accurate risk measures than traditional benchmarks. A one-day receptive field with 5-minute sampling gives the best overall forecasting accuracy.

`Read the paper <https://arxiv.org/abs/2210.04797>`__

Comparing Deep Learning Models for the Task of Volatility Prediction Using Multivariate Data
---------------------------------------------------------------------------------------------

Wenbo Ge, Pooia Lalbakhsh, Leigh Isai, Artem Lensky, and Hanna Suominen compare several deep-learning forecasters for multivariate volatility prediction across five assets: the S&P 500, NASDAQ 100, gold, silver, and oil. The paper benchmarks multilayer perceptrons, recurrent networks, temporal convolutional networks, and the Temporal Fusion Transformer against GARCH-style baselines, with the goal of understanding whether newer sequence architectures actually justify their added complexity.

Our summary: the value of this paper is comparative rather than methodological. It is useful when you already accept that deep models can forecast volatility and instead want to know which class of architecture tends to work best once you move from univariate to multivariate inputs.

Key metrics: the Temporal Fusion Transformer delivers the strongest overall performance among the tested deep-learning models, with temporal convolutional architectures typically next best.

`Read the paper <https://arxiv.org/abs/2306.12446>`__

Introducing NBEATSx to Realized Volatility Forecasting
------------------------------------------------------

Hugo Gobato Souto and Amir Moradi apply NBEATSx, a neural basis expansion model with exogenous variables, to daily stock realized-volatility forecasting over multiple horizons. They compare the architecture with LSTM, TCN, HAR, GARCH, and GJR-GARCH models across six stock indexes, three error measures, four statistical tests, and several robustness checks, making the paper unusually systematic for a single-model introduction.

Our summary: this is one of the stronger "modern forecasting architecture" papers in the volatility literature because the evaluation is broad and the results are reported in both accuracy and robustness terms. NBEATSx is attractive here not simply because it is newer than LSTM or TCN, but because its basis-expansion structure appears to work well when volatility persistence and exogenous effects both matter.

Key metrics: across six stock indexes, NBEATSx produces statistically more accurate and more robust forecasts than the competing models. On average, 13% and 8% better accuracy for medium- and long-term forecasts, plus robustness improvements of 43%, 60%, and 59% for short-, medium-, and long-term horizons respectively.

`Read the paper <https://www.sciencedirect.com/science/article/pii/S0957417423033043>`__

The Hybrid Forecast of S&P 500 Volatility Ensembled from VIX, GARCH and LSTM Models
-------------------------------------------------------------------------------------

Natalia Roszyk and Robert Ślepaczuk compare four approaches to forecasting S&P 500 volatility: a standalone GARCH model, a standalone LSTM, a hybrid LSTM-GARCH specification, and a hybrid model that also incorporates the VIX. The paper uses daily S&P 500 and VIX data from January 3, 2000 through December 21, 2023 and asks whether combining a classical volatility model with a neural sequence model and an implied-volatility signal produces a more useful risk forecast.

Our summary: the paper is a good example of the hybrid direction in current volatility research. Rather than framing ML and econometrics as mutually exclusive choices, it treats them as complementary components: GARCH supplies a disciplined volatility structure, LSTM adds nonlinear sequence modelling, and VIX contributes a market-implied state variable.

Key metrics: over the 2000-2023 sample, the hybrid LSTM models outperform the standalone GARCH benchmark, and adding VIX further improves forecasting performance beyond the plain LSTM-GARCH combination.

`Read the paper <https://arxiv.org/abs/2407.16780>`__

Realized Volatility and HAR Models: A New Paradigm for Volatility Forecasting
------------------------------------------------------------------------------

A comprehensive guide to realized volatility and the Heterogeneous Autoregressive (HAR) model for volatility forecasting. The article explains how high-frequency intraday data can be used to construct realized volatility measures that are more precise than traditional close-to-close estimators, and how the HAR framework captures the multi-scale, long-memory properties of volatility through a hierarchical cascade of daily, weekly, and monthly components.

The post covers key extensions of the base HAR model, including handling jumps (HAR-J), leverage effects, and realized semi-variance decomposition. It also discusses practical considerations such as microstructure noise, kernel-based estimators, and model evaluation using QLIKE and MSE loss functions. A Python implementation is provided for fitting HAR models and generating forecasts.

By Simone Menaldo.

Mentioned by Ralph Sueppel in `this discussion <https://x.com/macro_synergy/status/2021129224879288810>`__.

`Read the article <https://medium.com/@simomenaldo/realized-volatility-and-har-models-a-new-paradigm-for-volatility-forecasting-4a660f2530f3>`__.

Using Log Returns and Volatility to Normalize Strike Distances
--------------------------------------------------------------

A foundational tutorial on why log returns matter in financial and derivatives modeling. The article starts from first principles, explaining how the constant e represents continuous compounding and how the natural logarithm measures the time needed to reach a certain level of growth. This mathematical foundation is then applied to understanding why upside and downside price moves are not symmetric in compounded return space.

The practical application focuses on normalizing option strike distances. For a $100 stock, $150 and $50 are not equidistant in the world of compounding — $150 is closer. The article shows how to compute equivalent distances using log returns and extends this to normalizing for volatility, allowing traders to compare strikes across different assets with different volatility profiles.

By Kris Abdelmessih.

`Read the article <https://x.com/KrisAbdelmessih/article/2018698687665312013>`__.

The Volatility Paradox: How Lower Risk Produces Superior Returns in Crypto
--------------------------------------------------------------------------

Research Article #58 from Trading Research Hub. Examines the counterintuitive relationship between risk and return in cryptocurrency markets. The study explores how systematic approaches that target lower volatility can actually achieve superior risk-adjusted returns, challenging the traditional finance assumption that higher risk always correlates with higher returns.

The article presents a systematic trading framework that demonstrates how strategic risk management generates substantial risk-adjusted returns in crypto. By deliberately targeting lower portfolio volatility through position sizing and signal filtering, the strategy achieves better overall outcomes than unconstrained approaches, illustrating the volatility paradox in practice.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/the-volatility-paradox-cryptocurrency>`__.

Stochastic Volatility Models
-----------------------------

An in-depth exploration of stochastic volatility models, which offer a more sophisticated and realistic framework for capturing market dynamics than simpler constant-volatility assumptions. The article covers the foundational concepts of the basic stochastic volatility model, the widely used Heston model, and methods for their estimation and calibration.

The post explains how stochastic volatility models treat volatility as a latent random process driven by its own source of uncertainty, allowing them to capture key features of financial markets such as volatility clustering, mean reversion, and the leverage effect. Applications to derivatives pricing, risk management, and portfolio optimization are discussed.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/stochastic-volatility-models-a473e32d5519>`__.

Understanding Multivariate GARCH Models
----------------------------------------

An overview of Multivariate GARCH models for modeling and forecasting the volatility of multiple assets simultaneously. The article covers the progression from the foundational VEC and BEKK models to the more advanced Constant Conditional Correlation (CCC) and Dynamic Conditional Correlation (DCC) frameworks, with practical applications in portfolio risk management.

The post explains how these models capture time-varying correlations and volatility spillovers between assets, which are critical for portfolio construction, hedging, and risk measurement. The trade-offs between model flexibility and computational tractability are discussed, with the DCC model highlighted as the most practical choice for large-dimensional systems.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/understanding-multivariate-garch-models-39bab25b527c>`__.

Volatility Modeling: A Deep Dive into the ARCH Family
------------------------------------------------------

A comprehensive exploration of the ARCH family of volatility models, from the original ARCH model by Robert Engle to its many extensions. The article begins with the stylized facts of financial returns that motivate these models, including volatility clustering, fat tails, and the leverage effect, then covers ARCH, GARCH, EGARCH, GJR-GARCH, and IGARCH specifications.

The post provides detailed mathematical formulations, explains estimation via maximum likelihood, and discusses model selection and diagnostic testing. Practical considerations for applying these models to financial risk management, Value-at-Risk estimation, and options pricing are covered, with emphasis on choosing the right specification for different financial applications.

By Simone Menaldo.

`Read the article <https://medium.com/@simomenaldo/volatility-modeling-a-deep-dive-into-the-arch-family-f361bafbb3f7>`__.

Why Your Volatility Forecast Matters More Than You Think
--------------------------------------------------------

Concretum Research, working with academics Walter Distaso and Antonio Mele, introduces NextVoL, a volatility forecasting framework designed for volatility targeting strategies. The core thesis builds on Charlie Munger's observation about compounding: investor behavior during volatility spikes, not lack of returns, interrupts long-term wealth accumulation. Volatility targeting mitigates this by scaling exposure inversely with predicted volatility. The article walks through why the forecasting methodology matters as much as the targeting mechanism itself, and introduces three innovations: short-horizon smoothing to reduce noise from transient spikes, dynamic overnight adjustment accounting for regime-dependent variance composition, and stabilization mechanisms for persistent deviation correction.

Testing seven forecasting approaches on SPY data from 2008 to 2025, NextVoL achieves 10.11% realized volatility against a 10% target, a volatility-of-volatility of just 0.26 (nearly half that of competitors), and a Sharpe ratio of 0.79 (highest among tested methods). It ranks first or second in 16 of 18 calendar years. Notably, the VIX-based approach systematically underdelivers by approximately 22% due to the embedded volatility risk premium, making it a poor foundation for targeting despite its popularity.

By Concretum Research.

`Read the blog post <https://concretumgroup.substack.com/p/why-your-volatility-forecast-matters>`__.

Forecasting Realized Volatility in Turbulent Times using Temporal Fusion Transformers
-------------------------------------------------------------------------------------

Johannes Frank (Friedrich-Alexander University Erlangen-Nuremberg, 2023) analyses the performance of temporal fusion transformers in forecasting annualised weekly and monthly realized volatility (RV) of 355 individual stocks listed in the S&P 500 from January 2000 to June 2022. The TFT is trained on three different feature sets: company-specific data only (F1), extended with S&P 500 index returns and VIX (F2), and further augmented with macroeconomic variables including the effective federal funds rate, 30-year Treasury yield, Economic Policy Uncertainty index, credit spreads, and sectoral employment data (F3). Models are trained using three approaches — individual (per-stock), sectoral pooling, and overall pooling — and benchmarked against LSTM, Random Forest, and GARCH(1,1)/GARCH-X models using RMSE and Diebold-Mariano tests.

Our summary: this is one of the first rigorous applications of TFT to realized volatility forecasting for individual equities at scale. The headline finding is that TFT significantly outperforms LSTM, Random Forest, and GARCH benchmarks, with the advantage becoming strongest under pooling. The most important practical insight is that sectoral and overall pooling substantially improve all ML models — the data-hungry TFT architecture particularly benefits from the larger training samples that pooling provides. The best-performing configuration uses the F2 feature set (company data plus S&P 500 returns and VIX) with overall pooling on weekly data, achieving mean RMSE of 0.0699. The inclusion of macroeconomic variables (F3) consistently reduces forecast errors relative to company-only features (F1) but does not reliably beat F2.

Data: Refinitiv daily stock data for 355 S&P 500 constituents (January 2000-June 2022), 5,660 trading days. 70/30 train-test split with 10% validation holdout. Macroeconomic data from FRED and PolicyUncertainty.com. No public code repository. FAU Discussion Papers in Economics 03/2023.

Key metrics: TFT with overall pooling and F2 features achieves mean RMSE 0.0699 (weekly) and 0.1003 (monthly). Relative RMSE versus TFT: Random Forest 1.58-1.63x and LSTM 1.19-1.27x on weekly data with pooling, confirming TFT superiority. TFT consistently beats GARCH(1,1) and GARCH-X regardless of training approach and frequency.

`Read the paper <https://ideas.repec.org/p/zbw/iwqwdp/032023.html>`__

Volatility Calibration: Structural Rigidity vs. Local Adaptivity
-----------------------------------------------------------------

Alexander Nevolin discusses the central tension in volatility surface calibration: balancing structural rigidity against local adaptivity. Too much rigidity suppresses genuine market signals, while excessive flexibility absorbs microstructure noise. The post contrasts two approaches: rigid prior geometry from classical parametric models (SSVI/SABR), which create globally smooth, low-dimensional surfaces where the admissible manifold acts as a filter preventing unwanted deformations; and flexible prior geometry from arbitrage-constrained deep learning, which relaxes geometric restrictions while maintaining no-arbitrage constraints, allowing higher-dimensional deformations.

Nevolin categorizes observed market data into three types — genuine outliers rejected by both approaches, inference-sensitive anomalies handled differently by each method, and prior-sensitive local propagation where flexibility introduces non-local consequences. He advocates for hybrid modeling that preserves analytical geometry as a backbone while learning residual deformations, referencing two recent papers: "Meta-Learning Neural Process for Implied Volatility Surfaces with SABR-induced Priors" (Zhuang & Wu, 2025) and "A Geometry-Aware Residual Correction of Hagan's SABR Implied Volatility Formula" (Reghai, Tarsissi, Biau & Lipton, 2026).

By Alexander Nevolin.

`Read the post <https://www.linkedin.com/posts/alexander-nevolin-0ba0105_in-volatility-calibration-the-central-challenge-share-7465334001436774400-NU34/>`__

Meta-Learning Neural Process for Implied Volatility Surfaces with SABR-induced Priors
--------------------------------------------------------------------------------------

Jirong Zhuang and Xuan Wu (University of Macau) propose two principles for implied volatility surface (IVS) reconstruction: a meta-learning framework that trains across multiple trading days to learn a procedure mapping sparse option quotes to complete surfaces via conditional prediction, eliminating daily recalibration; and structural priors via transfer learning by pre-training on SABR-generated synthetic data then fine-tuning on historical market data. Their model, Volatility Neural Process (VolNP), uses an attention-based Neural Process architecture to produce a complete IVS from a sparse context set in a single forward pass.

Our summary: VolNP is a compelling example of the hybrid direction in volatility surface modeling — combining the structural discipline of a classical parametric model (SABR) with the flexibility of neural networks. The SABR pre-training acts as a physics-informed prior that regularises the network in data-sparse regions (long maturities, deep out-of-the-money strikes), while the meta-learning formulation across trading days means the model learns a general calibration procedure rather than memorising a single day's surface. The result is a method that generalises better to new market conditions without the fragility of daily recalibration.

Data: SPX options data. Published on arXiv (September 2025, arXiv:2509.11928).

Key metrics: on SPX options, VolNP outperforms SABR, SSVI, and Gaussian process baselines. The SABR-induced prior reduces RMSE by approximately 40% relative to an ablation trained only on market data and suppresses large errors, with pronounced gains at long maturities where quotes are sparse.

Mentioned by Alexander Nevolin in `this discussion <https://www.linkedin.com/posts/alexander-nevolin-0ba0105_in-volatility-calibration-the-central-challenge-share-7465334001436774400-NU34/>`__.

`Read the paper <https://arxiv.org/abs/2509.11928>`__

A Geometry-Aware Residual Correction of Hagan's SABR Implied Volatility Formula
---------------------------------------------------------------------------------

Adil Reghai, Lama Tarsissi, Gérard Biau, and Alex Lipton present a hybrid approach combining Hagan's classical SABR analytical approximation with a neural network that learns the residual error. Rather than replacing the analytical formula entirely, the network is trained to correct higher-order effects absent from asymptotic expansions. The key innovation is augmenting the neural network input with geometric features derived from the SABR stochastic differential equations, maintaining interpretability while capturing effects that analytical approximations miss.

Our summary: this paper exemplifies the hybrid paradigm that Alexander Nevolin advocates — preserving the analytical backbone (Hagan's SABR formula) while learning residual deformations with a lightweight neural network. The geometry-aware input representation is the critical design choice: by feeding the network features derived from the SDE structure rather than raw parameters, the model converges faster and generalises better across parameter regimes, including stressed scenarios where pure analytical approximations break down. The lightweight correction is designed to be suitable for real-time trading applications where latency matters.

Data: numerical experiments across realistic and stressed SABR parameter domains. Published on arXiv (May 2026, arXiv:2605.06604). 33 pages, 17 figures.

Key metrics: the geometry-aware residual correction demonstrates improved accuracy and robustness compared to both pure analytical methods and standard neural network approaches across realistic and stressed parameter domains.

Mentioned by Alexander Nevolin in `this discussion <https://www.linkedin.com/posts/alexander-nevolin-0ba0105_in-volatility-calibration-the-central-challenge-share-7465334001436774400-NU34/>`__.

`Read the paper <https://arxiv.org/abs/2605.06604>`__

.. _persistence-market-sentiment:

On the Persistence of Market Sentiment: A Multifractal Fluctuation Analysis
----------------------------------------------------------------------------

Schadner applies multifractal detrended fluctuation analysis (MF-DFA) to U.S. and European stock market sentiment derived from financial option data and surveys. The paper measures sentiment the way Mandelbrot measured prices (see :ref:`multifractal-model-asset-returns` in :doc:`./time-series`) and finds the same fingerprint: long memory, fat tails, and pronounced multifractality.

The key asymmetry: investor fear is associated with overreaction (anti-persistent sentiment), while optimism drifts closer to a random walk. The expected Hurst exponent fluctuates strongly, implying nonlinear dynamics in return expectations. The paper argues that while heavy-tailed distributions are known to destabilise markets, this nonlinear behaviour is a potentially greater amplifier of market meltdowns — crashes are more structured than rallies. The multifractal spectrum width is substantial in both markets, confirming that no single persistence parameter characterises sentiment dynamics. Published in Physica A, Volume 581, 2021.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S0378437121005343>`__

The Implied Volatility Edge: Why a Structural Edge Is Rarely a Constant Edge
----------------------------------------------------------------------------

Gilberto Pellerano builds a real-time stochastic differential equation (SDE) engine in Python to visualise a hard truth about quant finance: having a mathematically verifiable edge does not guarantee a smooth, predictable P&L. The simulation contrasts a baseline pure Geometric Brownian Motion path (the Black-Scholes world of continuous prices and constant volatility) against a "real market" path fed the same Gaussian shocks but injected with two harsh realities — stochastic volatility that clusters into calm and stressed regimes, and Poisson jumps implemented as Merton jump-diffusion with a martingale compensator so jumps add genuine variance without dragging price to zero.

Because of those jumps and fat tails, the market demands a Volatility Risk Premium (VRP): implied volatility prices higher than realized volatility on roughly 70-80% of days, so systematically selling volatility to harvest the spread is a true structural edge. The post's central lesson comes from the short-vol P&L panel: weeks of slowly grinding upward collecting premium are punctuated by violent drawdowns when a Poisson jump triggers, giving back large chunks of profit in seconds. The edge is real over a large sample but aggressively discontinuous in the short term — surviving the jumps and sizing the book so a non-constant edge does not wipe you out is what actually pays. The environment is built entirely in Python (pygame for 60fps interactive rendering, math/random for the SDE core, imageio/threading for async MP4 encoding) rather than static charting libraries.

By Gilberto Pellerano.

`Read the post <https://www.linkedin.com/posts/gilberto-pellerano-46b4b0174_i-built-an-implied-volatility-edge-simulation-ugcPost-7470861515563380736-UkJA/>`__

OTM Crypto Options Performance Screener: The "Lottery Ticket" Experiment
------------------------------------------------------------------------

Pawel Lachowicz, PhD (CEO of Halcyon Waters) runs a continuous, live experiment screening cheap out-of-the-money (OTM) crypto options on Deribit and publishes the realised results on his Cayo Largo dashboard. In derivatives trading, cheap OTM options with high convexity per dollar are sometimes called "lottery tickets" for their asymmetric risk profile: a small fixed loss (the premium) against a large potential gain from gamma repricing or volatility expansion. Every option shown is an *expired* contract scored across six dimensions — gamma efficiency, vega efficiency, volatility regime, catalyst strength, cheapness, and liquidity — so there are no forward-looking signals, only outcomes. The framing question is whether the probability of winning this "OTM lottery" is better or worse than a classical 6-from-49 lotto.

The screener data (cayolargo.fi/options-otm-performance, BTC-focused with ETH, SOL, XRP, AVAX and TRX also tracked), captured here, covers **244 expired options** with **51 winners of 2x or more, a 20.9% overall win rate**, and a **best return of 93.33x**. The outcome distribution is the core of the lottery-ticket thesis: 30 JACKPOT outcomes (avg 45.17x), 4 BIG WINs (avg 5.71x), 17 WINNERs (avg 2.97x), 44 BREAKEVEN (avg 1.31x) and 149 LOSSes (avg 0.65x) — i.e. roughly 61% of trades lose money, but the rare jackpots are large enough to carry the aggregate payoff. The dealer-gamma regime is the key conditioning variable: in the entry-versus-exit regime transition matrix, near-flip ("FLIP") entries win 21% (31/148), positive-gamma entries win 28% (11/40), and negative-gamma entries only 16% (9/56). The regime breakdown shows the dominant winning cohort is NEAR_FLIP / NORMAL-IV / FAIR-VRP (135 candidates, 21% win rate, 8.96x average return), while the NEGATIVE_GAMMA / NORMAL / FAIR cohort had a lower 15% win rate but a still-high 5.18x average return. Daily performance is heavily clustered: late-May to early-June produced the outsized payoffs (1 Jun: 50% win rate, 43.30x average, 93.33x best; 31 May: 64% win rate, 38.33x average; 30 May: 58% win rate, 25.04x average), whereas much of mid-June was flat-to-negative. The dashboard also charts score-versus-return, dimension importance, the days-to-expiry sweet spot, the optimal OTM-distance range, a rolling 7-day win rate, coin beta comparison, and touched-strike (gamma repricing versus intrinsic value).

These aggregate figures sit slightly below the more optimistic headline numbers in the launch post, which cited a win rate reaching 35% for options expiring within 10–15 days and BTC jackpot winners with a 46.3x factor — a reminder that the dataset is live and the read changes with the sample and the recent regime.

By Pawel Lachowicz, PhD.

Mentioned by Pawel Lachowicz, PhD in `this LinkedIn discussion <https://www.linkedin.com/posts/pawel-lachowicz_we-are-running-a-continuous-experiment-with-share-7474011664561123328-8kb4/>`__: cheap OTM crypto options on Deribit behave like lottery tickets, the win rate reaches 35% for options expiring within 10–15 days, the near-flip gamma regime powers most winning trades, and BTC records jackpot winners with a 46.3x factor.

`View the OTM options screener <https://cayolargo.fi/options-otm-performance>`__

Variance Swaps: Trading Commodity Volatility Directly
-----------------------------------------------------

Vitor Gaspar (commodity trader, derivatives and hedging) lays out a practitioner's primer on variance swaps as a way to trade commodity volatility directly, without routing the view through options. Most commodity vol exposure is still expressed via options — buy a straddle, delta-hedge, and collect the gap between implied and realized volatility — but that path is noisy: strike selection, time decay, and delta-hedging costs all leak P&L away from the pure volatility view. A variance swap removes the option layer entirely: one leg pays the realized variance of the underlying over a period, the other pays a fixed strike, and the long-variance side profits when realized variance exceeds the strike.

The post is organised as "five things to understand." (1) What it is — a direct swap on realized variance with no options and no delta hedging. (2) Why it is cleaner than a straddle — a straddle is a vega bet contaminated by gamma, theta, skew dynamics, and hedging cost, whereas the variance swap isolates the variance exposure exactly, with no strike to choose and no delta to hedge. (3) Where the liquidity is — concentrated in deep energy markets (Brent and WTI crude, Henry Hub and TTF natural gas), with limited but real liquidity in gold and copper and almost none in agricultural commodities, where vol exposure stays in straddle form. (4) The tail risk — because variance is the sum of squared returns, a single large move contributes disproportionately, so short-variance positions carry effectively unbounded exposure to one big move; the author cites the 2020 oil collapse and the 2022 Russia gas dislocation as events that drove variance-swap losses far beyond any reasonable strike. (5) Who uses them — institutional vol sellers (as an alternative to listed straddle strategies) and some energy-macro hedge funds, but rarely corporates, for whom the operational complexity outweighs the benefit ("the structure exists for the trading floor, not the treasury floor").

His bottom line is that the variance swap is the cleanest instrument for a pure volatility view but also carries the most asymmetric tail: the clean vega exposure cuts both ways, because there is nothing else in the P&L to dilute a bad outcome. It is worth knowing for traders who run vol systematically, while those who trade vol opportunistically are usually better served by options. He closes by asking practitioners where they set the tail cap and how they size around it.

By Vitor Gaspar.

In the discussion, ex-Goldman Sachs exotics trader Eric Barthe adds an important precision: the variance swap is "the cleanest instrument to express a pure variance view, but not a pure vol view" — variance and volatility differ by a convexity term, so the payoff is linear in variance rather than in volatility itself. Taylor Lukof (ABR Dynamic Funds) cautions against the counterparty risk embedded in a tail-event product — "the worst thing would be to not get paid your insurance when you need it most."

`Read the post <https://www.linkedin.com/posts/vitor-augusto-barbosa-gaspar_variance-swap-trading-commodity-volatility-share-7472618614324645888-z048/>`__

Normalizing volatility transform for Normal implied volatility
--------------------------------------------------------------

The Normal (Bachelier) volatility model is the de facto market standard for quoting implied volatilities in fixed-income markets, where negative interest rates make the log-normal Black-Scholes quoting convention break down. Vladimir Lucic (Imperial College London) and Parviz Rakhmonov (Marex) revisit static arbitrage in this Normal implied volatility model and introduce the *normalizing volatility transform* (NVT), defined on a single maturity slice as f(k) = k / σ(k), where k = K - F_T is the moneyness (strike minus forward) and σ(k) is the Normal implied volatility. The construction is the Bachelier-model analogue of Masaaki Fukasawa's (2012) normalizing transformation of the log-normal implied-volatility smile, and the paper links the two settings explicitly.

The authors restate call and put prices through the NVT and prove a sequence of arbitrage characterisations. First, a slice that is free of vertical-spread arbitrage has a monotonically increasing NVT f(k) (Theorem 2.1), mirroring Fukasawa's log-normal result. Second, for large-strike (wing) arbitrage they derive an exact asymptotic condition — f(k)²/2 + 3·ln f(k) - ln k → +∞ as k → +∞ on the call wing, with a symmetric condition on the put wing as k → -∞ (Theorem 3.1). A finding the authors emphasise is that, unlike the log-normal case, the Normal model needs an extra condition on put option prices to rule out large-strike arbitrage. Third, they show a slice is free of strike arbitrage if and only if it is simultaneously free of butterfly and large-strike arbitrage (Theorem 3.2), constructing the implied risk-neutral distribution from the digital-put price, which serves as a CDF. Finally, at the surface level they prove that the absence of calendar arbitrage is equivalent to the total Normal implied volatility σ(k,T) being non-decreasing in maturity T for every moneyness — a notable contrast with the log-normal world, where it is total variance that must be non-decreasing. An arbitrage-free Normal volatility surface is then defined as one that is free of calendar arbitrage with every slice free of strike arbitrage, giving practitioners the exact conditions needed to build arbitrage-free Bachelier volatility surfaces.

This is a short (7-page) derivatives-pricing theory paper rather than an empirical trading study, so it reports no backtest performance statistics — there is no annualised return, Sharpe ratio, maximum drawdown or win rate. Its results are the four arbitrage theorems above, supported by appendix bounds on Normal call and put prices derived from the Komatsu and Gordon inequalities for the Mills' ratio. There is no accompanying dataset or code release; the work is self-contained and reproducible from the proofs, building on Fukasawa (2012), Lucic (2021, SSRN abstract 3835233) and Choi, Kwak, Tee & Wang (2022) on the Bachelier model.

Mentioned by Parviz Rakhmonov in `this LinkedIn discussion <https://www.linkedin.com/posts/parvizrakhmonov_normalizing-volatility-transform-for-normal-share-7476028780189253632-Nc6s/>`__, where he explains that the paper bridges the gap by introducing the normalizing volatility transform and linking it naturally to the volatility transforms introduced earlier by Masaaki Fukasawa in the log-normal setting, investigating large-strike arbitrage conditions in detail and showing that the Normal case requires an extra condition on put option prices.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6990518>`__

Harvesting the Variance Risk Premium: A Backtest Across Expiry-Day, Stop-Loss and Lot-Scaling Dimensions
--------------------------------------------------------------------------------------------------------

Rohit Trehan investigates whether the variance risk premium — the persistent tendency for option-implied volatility to exceed subsequently realized volatility — can be converted into a tradeable edge by a retail options seller. The study takes the premium's existence as given and backtests a family of short-volatility strategies on one-minute options-chain and index data spanning 1 September 2024 to 14 June 2026, with implied volatilities and Greeks computed under standard assumptions and all results reported net of a deliberately conservative model of transaction costs, taxes, and related charges.

The backtest is organized across three dimensions: expiry-day treatment (all days, excluding expiry days, or expiry days only), stop-loss application, and lot-scaling. The headline result concerns scale rather than signal — at a single lot, most setups that look profitable on gross expectancy turn net-negative once costs are applied, because the fixed per-trade charges swamp the small per-lot edge. Net-positive expectancy emerges only as position size is scaled up and those fixed costs are amortized across a larger notional, which raises the question of whether the per-lot edge can ever clear the per-lot marginal cost for a small trader.

The strategies also respond poorly to stop-losses — tightening them reduced performance on this sample — and the author ranks setups using win rate, expectancy, Sharpe, Calmar, cumulative-PnL linearity (R-squared), skew, and kurtosis, weighting expectancy, win rate, R-squared, and kurtosis most heavily. The conclusion is candid: the edge is real, but so are the barriers to capturing it for a retail participant, and the author frames the work as a first pass, leaving statistical-significance testing and more sophisticated execution and risk-management refinements for future analysis.

By Rohit Trehan.

`Read the blog post <https://rohittrehan.substack.com/p/harvesting-the-variance-risk-premium>`__

Detecting Structural Evolution of Implied Volatility Surface Using Gradient-Based Features
------------------------------------------------------------------------------------------

This Aalto University master's thesis (subtitle: *A Machine Learning Approach to Market Regime Detection*) develops a model-free methodology for detecting and interpreting structural changes in the implied volatility (IV) surface over time. Rather than fitting a parametric surface model, Shakhin Dzhafarov characterises the surface through local gradients — the partial derivatives of implied volatility with respect to moneyness and maturity — and quantifies how those gradients change from day to day at a grid of points on the surface. The daily gradient-change vectors, together with the concurrent move in the underlying index, become the features fed into an unsupervised clustering algorithm.

The clustering uses HDBSCAN (Hierarchical Density-Based Spatial Clustering of Applications with Noise), chosen because it does not require the number of clusters to be specified in advance and, crucially, explicitly labels points as noise. This matches the economic intuition of the problem: most days the volatility surface merely wiggles, and only occasionally does it undergo a genuine structural transformation. The clusters that survive correspond to recognizable, recurring dynamics — specific changes in volatility skew and in the term structure across different maturity and moneyness levels — giving practitioners a flexible, entire-surface framework for monitoring and interpreting regime shifts in options markets.

The study uses implied volatilities of S&P 500 index options across several moneyness and maturity levels spanning 2007 to 2025. It is an academic thesis, and no accompanying code repository is published.

As a detection and characterisation study rather than a trading backtest, the thesis reports no annualised return, Sharpe ratio, drawdown, or win rate. Its quantitative results are structural: the great majority of daily IV-surface changes are classified as noise, reflecting how infrequently true structural shifts occur, so the identified clusters are small — with sizes of up to 18 daily observations — yet each captures a distinct and interpretable skew or term-structure regime.

Mentioned by Nam Nguyen (Quantitative Strategist and Derivatives Specialist) in `this LinkedIn discussion <https://www.linkedin.com/feed/update/urn:li:activity:7468587901644128256/>`__ — later reposted by Sahand Haji Ali Ahmad — where he summarises the paper as a regime-classification approach built on the entire volatility surface, highlighting that most daily changes are noise while several recurring, meaningfully interpretable patterns can be detected.

`Read the paper <https://aaltodoc.aalto.fi/items/791152a4-a4a7-4c0d-92cd-530272aea533>`__

A devilish question for option sellers: Which VRP is higher?
------------------------------------------------------------

Kris Abdelmessih (Moontower) poses a deceptively simple question to option sellers — between two names, which has the higher volatility risk premium (VRP)? — and uses it to expose how much the answer depends on how you measure the premium and, more fundamentally, on the difference between volatility and variance. The structural belief that implied volatility sits above realized volatility (so options are "overpriced" and the edge is in selling them) is granted, but the article argues that turning that belief into risk-adjusted, opportunity-cost-aware position sizing is far subtler than the usual "harvest the VRP" framing suggests.

Using HYG (a low-vol high-yield bond ETF) as a running example, the piece contrasts two ways to quote the premium: as a ratio (IV/RV), which eases cross-sectional comparison but flatters low-vol names, and as a spread (IV − RV), which compares edge more fairly. The deeper point is that a short option position's P&L is governed by variance, not volatility: the net P&L is approximately ½·Γ·S²·(σ²_RV − σ²_IV) per day, so it is the gap in squared vols that pays. Combined with the at-the-forward approximations that theta scales with σ while gamma scales with 1/σ, this means a low-vol name simultaneously has less theta and more gamma — the two forces in the "gamma-theta tug of war".

The consequence is that theta-neutral sizing does not deliver equal edge. To collect the same daily theta on a 10-vol name versus a 50-vol name you trade 5× the contracts, but to equalize the variance edge you would need 25× — the square of the theta ratio. Abdelmessih derives how rich a low-vol name must be to match: a 10-vol name would need to trade near 17.9 vol (a 79% ratio premium) to equal a 50-vol name priced at a 20% premium. The practical takeaways are that variance is the "V" that matters, that ratio screens mislead by making structurally disadvantaged low-vol names look rich, that vol-point spreads are a sounder ranking tool (though they too break down at very low vols), and that harvesting low-vol premium is costlier because it demands far more contracts and more gamma hedging. His HYG conclusion is counterintuitive: its options are genuinely rich versus realized vol, yet on a variance-edge basis a 2-3 point spread is actually cheap next to a 50-vol name trading at 60.

By Kris Abdelmessih (Moontower), published as an article on X (originally published April 2026).

`Read the article <https://x.com/KrisAbdelmessih/status/2072016147126579363>`__

Faster Volatility Estimators and the Gross-versus-Net Trap
----------------------------------------------------------

DeltaDog (@the_delta_dog), a discretionary trader working his way into systematic "going quant" territory, shares a progress note from building the volatility component of a risk model on daily data. He tests a family of estimators — a mix of slow and fast exponentially weighted moving averages (EWMAs) of squared log returns, plus high-low range combinations — and finds that the faster, shorter-lookback estimators consistently win. His representative example is ``sqrt(ewma(diff(log(close), 1)^2, 10))``: the square root of an EWMA (span ~10) of one-day squared log returns, i.e. a short, highly responsive realized-volatility estimate. A fast estimator reacts quickly to changing conditions and adjusts position sizes sooner, whereas a slow estimator smooths volatility over a longer window and lags regime changes.

The important caveat is the author's own follow-up about the difference between **gross** and **net**. In backtesting, *gross* refers to the strategy's performance (returns, PnL, or the resulting equity-curve volatility) computed *before* trading frictions, while *net* is the same quantity computed *after* subtracting transaction costs — commissions, bid-ask spread, and slippage. Faster volatility estimators re-size positions more often, so they generate higher turnover and should therefore lose more to costs on a net basis. DeltaDog flags that in his chart the net line tracks the gross line almost perfectly — "my cost and execution assumptions is a joke when net is tracking gross like this. its just a chart" — meaning his modelled costs are so low that turnover is barely penalised, which is exactly why the high-churn fast estimators keep winning even after costs. When net stops tracking gross, the fast estimators' turnover disadvantage would begin to bite.

This is the crux of the follow-up discussion and the "fast always wins" remark. pedma (@pedma7) replies that in his own work "faster always wins" too, but questions whether that will hold once costs are realistic; he is considering deliberately "taking the hit" and blending in slower estimators anyway for robustness, or adding a rolling adjustment as the strategy matures. DeltaDog agrees he is tempted to try "something fancier" but doubts it is worth it for now. The exchange captures a recurring quant dilemma: a more responsive signal that looks strictly better in-sample may owe its apparent edge to under-modelled trading costs, so a practitioner may deliberately choose a slower, more cost-tolerant estimator as insurance for the day realistic frictions are applied.

Shared by DeltaDog (@the_delta_dog) in `this discussion on X <https://x.com/the_delta_dog/status/2072687672800190870>`__.

`Read the post <https://x.com/the_delta_dog/status/2072687672800190870>`__

Gammega at +3.5σ: When Spot and IV Pull Apart
----------------------------------------------

Cayo Largo Research documents a BTC options episode in which Gammega, a fourth-order Greek defined as the second derivative of Gamma with respect to implied volatility, rose sharply while spot rallied and 30-day ATM IV drifted lower. The note uses Cayo Largo's 37-Greek heatmap and Gammega time-series for the BTC ATM 8-30d Deribit cohort to show that higher-order surface stress appeared before it became visible in the first-order Gamma exposure most desks monitor.

The key observation is the sequencing: Gammega began lighting up around 18:20 UTC on May 23, 2026, Gamma followed roughly five hours later, and the signal persisted into May 25 as Gammega moved beyond +3.5 sigma. The article argues that spot and IV moving in opposite directions can bend the gamma surface through cross-derivative effects even without an obvious volatility shock. Zomma, Zomanna, and Gamma are used to explain why the stress showed up in Gamma's vol-sensitivity rather than in the delta-vol coupling, making Gammega an early warning signal for gamma instability in crypto options.

By Cayo Largo Research.

`Read the research note <https://cayolargo.fi/research/gammega-price-driven-gamma-instability>`__

Realized Wavelet-Based Estimation of Integrated Variance and Jumps in the Presence of Noise
-------------------------------------------------------------------------------------------

Baruník and Vácha (Quantitative Finance, 2015; arXiv 1202.1854) build a realized-variance estimator using smooth wavelets and the Maximal Overlap Discrete Wavelet Transform (MODWT) inside the two-scale realized variance framework, so it uses all available ticks and stays feasible under microstructure noise. The decomposition simultaneously isolates jumps and splits realized variation into arbitrary investment horizons.

Our summary: this is the most rigorous existing recipe for scale-decomposed realized variance, and it is directly transplantable to perpetual-futures volatility estimation. The method is validated in simulation across noise levels, jump sizes, and long-memory fractional stochastic-volatility models, and applied to forex-futures volatility through the financial crisis. Its practical value for a fee-sensitive book is that it hands you jump-robust variance measured per horizon, which is the right input for scale-band volatility features rather than a single aggregate realized variance.

`Read the paper <https://arxiv.org/abs/1202.1854>`__

Forecasting Realized Volatility Using HAR Models and Wavelet Decomposition: A Volatility-Timing Perspective
-----------------------------------------------------------------------------------------------------------

Adam Clements (Queensland University of Technology) and Puneet Vatsa (University of the Sunshine Coast; *North American Journal of Economics and Finance* 83, 102605, March 2026) wavelet-decompose realized volatility into short-, medium- and long-term components, fit a separate HAR model to each, and then judge the forecasts inside a volatility-timing portfolio rather than on statistical loss. The decomposition uses the Maximum Overlap Discrete Wavelet Transform with a Haar filter under reflecting boundary conditions — a detail that matters, since MODWT is shift-invariant and reflecting boundaries are the standard mitigation for the endpoint problem that invalidates many wavelet forecasting results.

Our summary: the headline is that the low-frequency component wins, and the reason it wins is more interesting than the fact. HAR-L does **not** produce lower portfolio volatility than plain HAR — it produces materially lower **turnover** at comparable risk, and that is where the utility gain comes from. Volatility forecasts drive portfolio weights, so a forecast that jitters forces the book to churn; stripping the high-frequency component removes revisions that were never worth acting on. This is the volatility-side analogue of the discipline this collection favours: measure the economic edge, not the error. The authors state the corollary explicitly — the forecasts delivering the greatest welfare gains may not minimise conventional statistical loss functions, so a horse race won on RMSE or QLIKE can select the wrong model for a fee-sensitive book. The finding is robust across two designs that usually break such results: forecasting portfolio weights directly rather than volatility, and substituting jump-robust volatility estimates. Attempting to exploit the *medium*-frequency component does not help, so this is not a general "more decomposition is better" claim — it is specifically the slow band that carries the actionable content, which matches Bandi et al. on the pricing side and the L1-filter result on the trend side.

Data and reproduction: realized volatility for the 20 largest equities in the S&P 500 from 31 January 2000 to 31 December 2024, giving 6,166 daily observations. Evaluation uses a utility-based framework in the manner of Fleming et al. (2001, 2003) and Bollerslev et al. (2018), assuming quadratic utility with constant relative risk aversion γ, with results reported at 1-day and 5-day horizons. Significance is assessed with a bootstrap using 999 samples and an average block length of 22 trading days. All inputs are standard published series; no code release is advertised. Published open access.

Key metrics: results are reported as pairwise utility gains from switching between forecasts rather than as strategy returns, so there is no annualised return, Sharpe ratio or drawdown figure. The substantive numbers are that HAR-L consistently delivers higher investor utility than benchmark HAR at the 5% significance level, achieves lower portfolio turnover relative to HAR, and produces comparable portfolio volatility — the gain is turnover reduction at unchanged risk, not risk reduction. Medium-frequency forecasts do not improve on HAR.

`Read the paper <https://doi.org/10.1016/j.najef.2026.102605>`__

Enhancing Volatility Prediction: A Wavelet-Based Hierarchical Forecast Reconciliation Approach
----------------------------------------------------------------------------------------------

Clements et al. (Journal of Forecasting, 2026) apply hierarchical forecast reconciliation across a wavelet decomposition hierarchy, so that scale-level forecasts aggregate coherently up to the total.

Our summary: this addresses the missing piece whenever you forecast each scale band separately and then sum them — without reconciliation, the per-band forecasts can silently contradict the aggregate forecast, which is a real hazard for the "one model per scale" designs that recur throughout this collection. Reconciliation forces coherence between the band-level and total-level predictions. The entry is catalogued from the bibliographic record (Wiley full text was inaccessible), so the author list and detailed results are unverified.

`Read the paper <https://doi.org/10.1002/for.70113>`__

.. _volatility-forecasting-horse-race-garch-har-tree:

Volatility Forecasting with Machine Learning: A Horse Race Across GARCH, HAR, and Tree-Based Models
---------------------------------------------------------------------------------------------------

Akram Khan (2026) runs a controlled horse race between seven volatility-forecasting configurations on S&P 500 realized volatility from January 2004 through November 2025: three GARCH variants (GARCH, EGARCH, GJR-GARCH), the HAR-RV model of Corsi (2009), gradient-boosted trees (LightGBM, XGBoost), and an equal-weight ensemble of LightGBM, HAR-RV and GARCH(1,1). Every model sees the same data, the same 35-feature panel and the same expanding-window protocol, evaluated over a January 2022 to November 2025 test period (980 trading days) that spans the 2022 bear market, the 2023 rally, the 2024–2025 rate normalisation and a 19.4% drawdown year. QLIKE is the primary loss, alongside RMSE and Mincer–Zarnowitz R², with Diebold–Mariano two-sided p-values for all key pairs.

Our summary: this is a disciplined, reproducibility-first study whose main message is a null result — no model separates from the field at conventional significance. On the full sample the equal-weight ensemble has the lowest point-estimate QLIKE (0.3431) and GJR-GARCH is the best individual model (0.3447), but the ensemble's edge over GJR-GARCH is not statistically significant (DM p = 0.90). The more interesting finding is a subperiod reversal: in the structurally out-of-distribution 2022 high-volatility regime the parametric GARCH family wins (EGARCH best at QLIKE 0.2346) while LightGBM ranks last, whereas in the calmer 2023–2025 period the tree models lead and HAR-RV is last — the GARCH variants adapt more gracefully to a regime their 2004–2021 training never saw, while the 35-feature trees do better once conditions normalise. LightGBM split-importance shows VIX is the dominant feature, the leverage effect enters through three return-based features (~19% of split count together), and long-horizon RV signals dominate short-horizon ones.

Data and reproduction: S&P 500 (^GSPC) and VIX daily OHLCV from Yahoo Finance, 2004–Nov 2025; a 35-feature engineered panel with forward targets. The paper ships full LaTeX source, data-collection and modelling scripts, per-day forecasts of all seven models, and an end-to-end audit that re-derives every paper number, released under permissive licences (CC BY 4.0 paper, CC0 data, MIT code) at :ref:`the companion repository <volatility-forecasting-horse-race-repo>`. It self-scores 2 on the Reproducibility Disclosure Score rubric of Khan (2026), "Machine Learning in Quantitative Finance: A Systematic Review" (SSRN 6562398).

Key metrics (full test sample, QLIKE): Ensemble 0.3431, GJR-GARCH 0.3447, XGBoost 0.3553, LightGBM 0.3632, EGARCH 0.3748, GARCH(1,1) 0.3806, HAR-RV 0.4198; GJR-GARCH has the best RMSE (0.0734) and MZ R² (0.3802). Subperiod QLIKE: 2022 EGARCH 0.2346 (best) vs LightGBM 0.3429 (worst); 2023–2025 XGBoost 0.3693 (best) vs HAR-RV 0.4568 (worst). Ensemble-vs-GJR-GARCH DM p = 0.90 (not significant).

Mentioned by Vivek V Rao (@VivekVRao1) in `this discussion <https://x.com/VivekVRao1/status/2082448506350895316>`__, who highlights the paper's finding that "no model separates from the field at conventional significance levels" and adds that he has found NAGARCH — which shifts the news-impact curve — to outperform GJR-GARCH, which instead twists it so that squared returns from negative returns boost volatility more than from positive returns.

By Akram Khan.

`Read the paper <https://ssrn.com/abstract=6663418>`__

The asymmetric relationship between returns and implied higher moments: Evidence from the crude oil market
----------------------------------------------------------------------------------------------------------------

Xinxin Zhang, Elie Bouri, Yahua Xu, and Gongqiu Zhang (``Energy Economics``, 2022) investigate whether returns have an asymmetric relationship with changes in option-implied volatility, skewness, and kurtosis in the crude-oil market. Using United States Oil Fund (USO) option data, they estimate the implied higher moments and use quantile regressions to allow the relationship to vary with the state of the market and with investor heterogeneity.

The results distinguish the three moments rather than treating “the leverage effect” as a single phenomenon. Negative returns have a stronger effect than positive returns on implied volatility and kurtosis, particularly in their upper quantiles. For implied skewness, positive returns dominate at lower quantiles: contemporaneous positive returns are followed by greater skewness risk, whereas more negative returns are followed by less. This makes the paper a useful empirical benchmark for any option-surface workflow that recovers and studies higher risk-neutral moments.

Data and reproduction: the study uses USO ETF option data; the publisher page does not provide a data or code release, and the closed-access full text was not downloadable for this collection. `PyDerivatives <https://github.com/Julian-Beatty/Pyderivatives>`__, a related research toolkit, is explicitly positioned by its maintainer as a replication and extension of this analysis, with option-implied density and moment tools alongside broader pricing-kernel functionality.

Key metrics: this is an econometric relationship study, not a tradable-strategy backtest, so it reports no annualised return, Sharpe ratio, maximum drawdown, or win rate. Its key empirical results are the signs and quantile-dependent strengths of the return–implied-moment relationships described above.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S014098832200127X>`__

On Volatility-Managed Portfolios: The Role of Conditional Factor Correlations
------------------------------------------------------------------------------

Pedro Barroso (Católica-Lisbon), Paulo F. Maio (Hanken School of Economics), and Haoxu Wang (ISEG Lisbon) reassess Moreira and Muir (2017) on an updated and unified sample. They rebuild the same nine volatility-managed equity factors — market, size, value, momentum, operating profitability, investment, and the q-factor investment and ROE factors, plus betting-against-beta — over a common 1967:2–2024:12 window, scaling each factor by the inverse of its realized variance and running spanning regressions of the scaled factor on the raw factor (and on the raw factor plus FF3). Three things differ from the original study: a single common sample period for all factors so they are directly comparable, three- and six-month realized variances alongside the one-month window, and a Bonferroni correction for testing nine factors at once. At the individual-factor level only three managed factors survive — momentum, ROE, and betting-against-beta. At the portfolio level the picture reverses: every mean-variance-efficient (MVE) combination of factors benefits from volatility scaling, including the Fama-French five-factor MVE portfolio whose individual constituents mostly do not. The authors trace this gap to time-varying correlations between factors.

Our summary: this is a targeted correction to the Moreira and Muir entry at the top of this page, and it relocates where a practitioner should expect volatility scaling to earn its keep. The single-factor breadth of the original result does not survive a unified sample with multiple-testing control and a no-leverage constraint: the scaled market and value factors, which were profitable in Moreira and Muir, are no longer significant, and the internet appendix shows this is not a post-2015 artefact — the same holds when the sample is truncated at Moreira and Muir's own end date. Much of the remaining single-factor profitability comes from leverage. Capping the scaling weight at one, which matters because a weight above one implies heavy shorting of the loser leg, roughly halves the alphas for momentum, RMW, IA, ROE, and BAB, and kills RMW entirely under longer realized-variance windows. What survives is the *portfolio* result, and the mechanism the authors isolate is the paper's real contribution. Decomposing MVE realized variance into individual factor variances and a correlation matrix, they rerun the strategy with the conditional correlation matrix replaced by the identity matrix (zero correlations) and by the full-sample unconditional matrix. Both ablations gut the FF5 result while leaving the shape of the strategy otherwise intact, which means the alpha is not coming from timing factor volatility at all — it comes from cutting exposure when the factors become more correlated with each other. That reframes volatility targeting on a multi-factor book as a correlation-management tool in disguise, and it matches how such books actually fail: not because one sleeve gets noisy, but because the sleeves stop diversifying each other at the worst moment. A useful diagnostic falls out of the FF6 result — FF6 keeps its alpha even with correlations shut down, and since FF6 is just FF5 plus momentum, its gains come from momentum rather than from the correlation channel.

Data and reproduction: all inputs are standard published series and freely available. Daily and monthly returns for ROE and IA come from Lu Zhang's data library, BAB from AQR's website, and the remaining factors from Kenneth French's data library, over 1967:2–2024:12 (the start date is set by ROE and IA availability). Realized variances use 21, 63, and 126 daily returns for the one-, three-, and six-month windows; MVE weights are computed full-sample from the covariance matrix and mean returns, so the portfolio construction is in-sample by design and is not presented as a live trading rule. Statistical inference uses heteroskedasticity-robust (HC1) standard errors. No code release accompanies the paper, but the construction is fully specified in equations and the ablations are simple matrix substitutions, so replication is straightforward.

Key metrics: at the individual-factor level with unconstrained leverage and one-month realized variance, annualized alphas are momentum 10.78% (t = 6.33), BAB 9.34% (t = 7.91), ROE 5.25% (t = 5.69), RMW 2.76% (t = 3.23), and IA 1.74% (t = 2.59), while market (1.52%, t = 1.02), size (−1.01%, t = −1.00), value (1.02%, t = 0.93), and CMA (0.44%, t = 0.65) are insignificant. Imposing no leverage cuts these to momentum 3.94%, BAB 3.71%, ROE 2.30%, RMW 0.88%, IA 0.68%; against the Bonferroni critical value of 2.77 (5%/9), only momentum, ROE, and BAB clear the bar robustly. For MVE portfolios (unconstrained, one-month), all five are significant at the 1% level: C4 3.11% (t = 5.20), FF3 2.28% (t = 2.91), HXZ 2.22% (t = 6.02), FF6 2.09% (t = 5.37), FF5 1.23% (t = 3.49); under no leverage FF5 still gives 0.58% (t = 3.28) while FF3 falls to insignificance (0.71%, t = 1.73). The correlation ablation is the decisive number: FF5's unconstrained alpha drops from 1.23% (t = 3.49) to 0.60% (t = 1.72) with zero correlations and 0.58% (t = 1.65) with unconditional correlations, and all six FF5 alphas become insignificant even before multiple-testing adjustment. Raw annualized Sharpe ratios for context: BAB 0.87, ROE 0.71, IA 0.58, momentum 0.48 among individual factors, versus 1.30 (HXZ), 1.20 (FF6), 1.04 (FF5), 0.93 (C4), 0.61 (FF3) for the MVE portfolios. The paper reports spanning-regression alphas rather than a tradable backtest, so no maximum drawdown, turnover, transaction-cost or win-rate figures are given; the authors explicitly note the case for timing is fragile before the estimation issues of Cederburg et al. (2020) and the trading-cost results of Barroso and Detzel (2021) and DeMiguel, Martín-Utrera and Uppal (2024) are even considered.

Mentioned by Ivan Blanco (Founder & CIO at Noax Capital, Associate Professor of Finance at CUNEF) in `this discussion <https://www.linkedin.com/posts/ivanblancosanchez_vol-scaling-barely-helps-most-single-factors-share-7488558440571797504-V5z2/>`__, who summarises it as "vol scaling barely helps most single factors — it helps the portfolio", and highlights that much of the benefit comes from cutting exposure when factor correlations rise rather than when volatility alone rises: the risk that hurts a multi-factor book is factors moving together at the worst moment, not any single one getting noisy.

By Pedro Barroso, Paulo F. Maio, and Haoxu Wang. 21 pages, this version June 2026.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6997339>`__

.. _example-volatility-salience-evidence-from-the-options-market:

Volatility Salience: Evidence from the Options Market
-----------------------------------------------------

Yintai Ding, Gang Li, Shimeng Shi, and Jia Zhai introduce volatility salience theory (VST): a measure of how strongly a stock's recent realised-volatility deviation stands out against a market benchmark. Using US equity-option data, they sort options by VST and evaluate delta-hedged call and put returns. Their stated interpretation is behavioural: investors overweight a salient volatility shock and bid implied volatility above fundamentals, so buying high-salience options subsequently earns lower delta-hedged returns.

The result is a cross-sectional pricing relation rather than a fully specified trading strategy. In the figure shared with the paper, the equal-weighted high-minus-low VST portfolio has roughly -0.5% monthly delta-hedged return at the one-month horizon for both calls and puts; the difference is statistically insignificant at months two and three, then is negative and significant again at later displayed horizons. The chart covers January 1996--August 2025. The abstract says the effect is distinct from the variance risk premium and other volatility measures, and stronger where arbitrage is limited, sentiment is high, or retail participation is greater.

Our summary: the useful hypothesis is not that high realised volatility alone makes an option expensive, but that the *unusualness* of its volatility relative to a benchmark can be priced. That distinction is exactly what the accompanying X discussion challenges: a deviation measure may simply proxy for the volatility level or variance-risk-premium richness, and a t+1 effect that weakens around t+2--t+3 may reflect ordinary volatility-shock decay. The authors claim controls that separate VST from those explanations, but the full SSRN text, regression specification, data description, and robustness tables were inaccessible in this run, so that claim cannot yet be independently assessed.

Data and reproduction: the abstract names US equity-option data; the available figure states the January 1996--August 2025 sample. No code or data release is identified in the accessible metadata. SSRN blocked direct download and the available open-access and curl retrieval paths did not provide a PDF.

Key metrics: the accessible material reports return spreads and statistical significance, not annualised return, Sharpe ratio, drawdown, turnover, or transaction costs. The clearest observed magnitude is the approximately -0.5% high-minus-low monthly delta-hedged return at t+1 for both calls and puts.

Mentioned by Ralph Sueppel (Macrosynergy) in `this X discussion <https://x.com/macro_synergy/status/2096849950001013173>`__, which highlights the lower delta-hedged returns. The replies ask whether VST survives controls for volatility level and the variance risk premium, and whether the fast-decaying effect is simply volatility mean reversion.

`Read the paper <https://doi.org/10.2139/ssrn.7354983>`__

Advanced Hedging Tactics in Volatility Strategies
--------------------------------------------------

Menthor Q frames the management of a short-volatility oil-options book as part of the trade, not a mechanical afterthought.  The first lever is hedging cadence: instead of delta-hedging futures every day, the article compares daily, three-day, weekly, and biweekly adjustments.  The proposed intuition is that frequent re-hedging reacts to noise and locks in whipsaw losses, while a slower cadence can allow short-run oil-price mean reversion after a large move.  Less frequent hedging deliberately accepts higher P&L variability in exchange for lower turnover and, potentially, a better hedge level.

The second lever is the volatility input to delta.  If a trader believes realised volatility will be lower than the implied volatility used to price a sold option, the article proposes calculating delta from the lower realised-volatility estimate.  In its $60 put / $70 spot illustration, a 20% rather than 30% volatility delta initially under-hedges the position, then the hedge is increased rapidly once spot approaches or breaches the strike.  Economically, this is not a pure hedge: it retains directional and short-gamma exposure in exchange for an explicit view on realised volatility and a downside trend/threshold rule.  The article also recommends avoiding near-expiry short gamma unless far from the strike, rolling before expiry week, and spreading strikes and maturities to avoid a concentrated gamma cliff.

Our reading: the useful distinction is between risk reduction and P&L optimisation.  A hedge based on a discretionary realised-volatility forecast, a delayed cadence, or a decision to wait above strike can outperform a conventional delta rule only by accepting model, gap, and basis risk; it can therefore conflict with accounting and risk-system Greeks.  The article says lower-volatility deltas improve P&L in backtests, but supplies no contracts, dates, return series, hedge-rule parameters, transaction costs, tail losses, or out-of-sample tests.  It is best read as a set of hypotheses for a cost-aware, path-dependent hedging study rather than evidence that slower or under-hedged execution is generally superior.

By Menthor Q.

Published as an X Article shared in `this X post <https://x.com/MenthorQpro/status/2098847936650080624>`__.

`Read the article <https://x.com/i/article/2080329525523632128>`__

Intraday Volatility Dynamics
----------------------------

Carsten H. Chong, Marc Hoffmann, Mathieu Rosenbaum, and Grégoire Szymanski develop inference for the autocorrelation of intraday volatility changes that remains valid when spot-volatility estimates are distorted by sampling error, price jumps, and market-microstructure noise. Their approach combines the limiting autocorrelation structure of continuous-time increments at shrinking horizons—which must match fractional Gaussian noise—with infill asymptotics for realised autocovariances, yielding a feasible generalised-method-of-moments estimator.

Our summary: the contribution is a way to distinguish genuine short-horizon volatility dynamics from serial dependence introduced by the estimator itself. Applied to SPY transaction data, the authors find negative serial correlation in changes in both latent and realised intraday volatility. That makes the paper relevant for intraday volatility forecasts and execution-risk models, where an apparent mean-reversion signal may otherwise be an artefact of noisy high-frequency measurement.

Data and reproduction: the accessible abstract identifies SPY transaction data, but does not disclose the sample dates, cleaning rules, estimator parameters, code, or a downloadable data set. The SSRN preprint PDF was unavailable through the accessible public endpoint, so the detailed empirical design and numerical tables could not be independently checked.

Key metrics: this is an econometric inference paper rather than a trading-strategy backtest; it reports no annualised return, Sharpe ratio, drawdown, turnover, or transaction-cost result in the accessible material. Its primary empirical result is the negative serial correlation of latent and realised intraday-volatility changes in SPY; the accessible abstract does not provide the coefficient estimates or confidence intervals.

Mentioned by Piotr Pomorski (@PtrPomorski) in `this X post <https://x.com/PtrPomorski/status/2100918348376649951>`__.

`Read the paper <https://doi.org/10.2139/ssrn.7344018>`__

Interactive Brokers IV Downloader
---------------------------------

A practical tool for downloading implied volatility data from Interactive Brokers. The post provides code and instructions for systematically collecting IV data across multiple symbols, which can be used for research, strategy development, and monitoring volatility levels. This is a companion piece to the IV Mean Reversion strategy, providing the data infrastructure needed to implement volatility-based trading systems.

By Peter, CrackingMarkets.

`Read the blog post <https://www.crackingmarkets.com/interactive-brokers-iv-downloader/>`__.

A Dirty Long Vol VIX Trade
--------------------------

A Substack post by Robot James outlining a simple systematic long volatility trade in VIX futures and VIX ETPs. The core idea is that customer positioning in the VIX complex tends to be lopsided and sticky — retail traders and "tourists" systematically slam VIX futures, especially on upticks of volatility — which causes VIX futures to trade too cheap relative to fair value when unexpected bad news hits the market. The post argues that these positioning-driven dislocations create tradeable inefficiencies because VIX futures are volatile and positively skewed, and the crowded short side creates predictable under-reaction effects around shocks.

The proposed trade uses SPX options to determine whether VIX futures look cheap relative to underlying SPX volatility (since "it's all SPX vol at the end of the day") and takes long exposure to VIX futures or ETPs when they screen as significantly underpriced. The approach is framed as a dead simple rules-based long-vol setup that exploits sticky customer positioning rather than trying to forecast volatility directly. The full trade specification and backtest details are behind a paywall for paid subscribers.

By Robot James.

Mentioned by `Robot James <https://x.com/therobotjames>`__ in `this tweet <https://x.com/therobotjames/status/2042442029561770344>`__, where he describes it as a way to trade the tendency of VIX futures to "get dead cheap when unexpected bad news hits" in an "incredibly simple systematic way".

`Read the blog post <https://robotjames.substack.com/p/a-dirty-long-vol-vix-trade>`__.

A GARCH-temporal fusion transformer model for the volatility prediction of exchange traded funds
------------------------------------------------------------------------------------------------

Lorenzo Petrosino, Luca Bacco, Giuliano Salvati, Mario Merone, and Marco Papi propose a hybrid volatility model that combines traditional GARCH econometrics with a Temporal Fusion Transformer. The study forecasts volatility for exchange traded funds composed of S&P 500 assets across sectors, using historical volatility and Garman-Klass volatility as target proxies.

Our summary: this is the strongest "econometrics plus TFT" volatility reference in the current batch. Instead of treating deep learning and GARCH as substitutes, it uses GARCH-derived structure alongside TFT's multi-horizon covariate modeling. That makes it especially relevant for practitioners who already trust GARCH-style volatility pipelines but want to test whether attention-based neural forecasting can improve nonlinear and cross-feature behavior.

Key metrics: the paper reports that the hybrid GARCH-TFT model significantly outperforms alternative models when forecasting the Garman-Klass proxy and performs comparably to standalone TFT for historical volatility. The dataset covers January 1, 2002 to October 31, 2023 and is sourced from Yahoo Finance. The article evaluates forecast accuracy rather than a trading strategy, so it does not report Sharpe ratio, annualized return, or maximum drawdown.

Code and data: the authors cite a public companion repository at `GitHub <https://github.com/lbacco/garch-tft>`__. The article page states that the market data can be obtained using Yahoo Finance.

`Read the paper <https://link.springer.com/article/10.1007/s00521-025-11468-z>`__

Advances in forecasting realized volatility: a review of methodologies
----------------------------------------------------------------------

Radmir Mishelevich Leushuis and Nicolai Petkov survey all models used to forecast realized volatility in the academic literature from 2000 to the first half of 2024. The review covers classical linear models (HAR and extensions), machine learning approaches, and deep learning architectures, comparing their empirical performance across markets and evaluation metrics.

Our summary: this is the most comprehensive recent survey of the realized volatility forecasting literature and a useful orientation for practitioners deciding which model class to test. The headline finding is that a hybrid CNN-LSTM tops the out-of-sample accuracy leaderboard, but the survey is careful to note that deep models do not universally dominate—HAR and its extensions remain strong baselines. The paper catalogs HAR extensions that have been shown to improve forecasts in specific contexts: signed and negative semivariance, jumps, implied volatility, overnight returns, realized volatility-of-volatility, and asymmetry and leverage effects. Results vary significantly by market, evaluation horizon, and loss function, and no single extension wins uniformly.

Data and code: the survey covers published academic results across multiple asset classes and markets. No single dataset or code repository; individual papers cited within should be consulted for reproduction details. Published in Financial Innovation, 2025.

Key metrics: the top-performing hybrid CNN-LSTM model outperforms all standalone linear, ML, and deep learning benchmarks in out-of-sample forecast accuracy as measured in the reviewed studies. HAR extensions involving semivariance, jumps, and implied volatility show the most consistent gains; overnight return and vol-of-vol extensions show more mixed results.

`Read the paper <https://link.springer.com/article/10.1186/s40854-025-00809-5>`__

Assessing the Risk of Bitcoin Futures Market: New Evidence
----------------------------------------------------------

Anupam Dutta proposes an augmented HAR model for forecasting the realized volatility of Bitcoin futures that incorporates time-varying jump intensity estimated through a GARCH-jump process. The paper tests whether jump-induced volatility carries information about future realized variance beyond what is already captured by the continuous path component and the Bitcoin implied volatility index.

Our summary: the paper is notable for two reasons. First, it provides one of the cleaner demonstrations that jump volatility and leverage effects add predictive information to HAR-RV for Bitcoin futures specifically—a crypto context where jumps are frequent and large. Second, the novel finding that jump-induced volatility is informative incrementally to Bitcoin's own IV index is practically important: it means that even after conditioning on the market's forward-looking volatility expectation, high-frequency jump realizations still contain residual information. For HAR practitioners building Bitcoin volatility models, this supports including a jump component in addition to IV.

Data and code: Bitcoin futures high-frequency price data and the Bitcoin implied volatility index. Published in Annals of Data Science, 2024 (DOI: 10.1007/s40745-024-00517-4).

Key metrics: the augmented HAR model with GARCH-jump-derived volatility and leverage effects outperforms standard HAR-type models in both in-sample and out-of-sample analyses. Jump-induced volatility provides incremental out-of-sample predictive power relative to the Bitcoin IV index. Results are reported in forecast accuracy terms; no annualized return or Sharpe metrics are reported.

`Read the paper <https://link.springer.com/article/10.1007/s40745-024-00517-4>`__

Forecasting Bitcoin realized volatility by measuring the spillover effect among cryptocurrencies
------------------------------------------------------------------------------------------------

Yue Qiu, Yifan Wang, and Tian Xie study whether cross-cryptocurrency spillover variables improve HAR-type realized volatility forecasts for Bitcoin. The paper constructs spillover measures from Ethereum, Litecoin, and other major cryptocurrencies and embeds them as exogenous regressors in an augmented HAR framework.

Our summary: the paper addresses a feature that is specific to crypto markets: Bitcoin's realized volatility is not independent of the broader crypto ecosystem. When major altcoins move sharply, Bitcoin volatility often follows, and the authors show that this spillover information is statistically significant and improves out-of-sample forecasts. For practitioners running Bitcoin volatility models, this suggests that cross-asset realized volatility from correlated cryptocurrencies is a more natural exogenous input than general macro or equity spillovers, because the timing and magnitude of crypto co-movements are tightly coupled.

Data and code: high-frequency price data for Bitcoin and multiple altcoins. Published in Economics Letters, Volume 208, November 2021 (DOI: 10.1016/j.econlet.2021.110092).

Key metrics: the HAR model augmented with cross-cryptocurrency spillover variables outperforms the standard HAR benchmark in out-of-sample Bitcoin realized volatility forecasting. Results are reported using mean squared error and related accuracy metrics; no trading strategy performance metrics are reported.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S0165176521003694>`__

GNAR-HARX Models for Realised Volatility: Incorporating Exogenous Predictors and Network Effects
------------------------------------------------------------------------------------------------

Tom Ó Nualláin introduces a hybrid modelling framework that combines Generalised Network Autoregressive (GNAR) structure with Heterogeneous Autoregressive (HAR) dynamics and exogenous predictors. The model forecasts realized volatility across ten international stock indices using approximately 16 years of daily data from 2005 to 2020, evaluating performance under both QLIKE loss and mean squared error.

Our summary: this paper is a direct empirical warning about the metric-dependency of exogenous variable results in HAR-type models—a pattern that maps closely onto practitioner experience. The best QLIKE model is a local GNAR-HAR without any exogenous variables, while the best MSE model is a GNAR-HARX that includes implied volatility. Exogenous variables help on mean squared error while hurting or not improving on QLIKE, which is exactly the split seen when broader feature packs are added to HAR-type models in crypto and equity contexts. The network structure finding—that fully connected cross-market graphs outperform dynamically estimated graphical lasso networks—is also useful for anyone attempting cross-asset spillover modelling.

Data and code: daily realized volatility for ten international stock indices, 2005–2020. The paper is available on arXiv (arXiv:2510.24443). Code availability not confirmed at time of writing.

Key metrics: the local GNAR-HAR without exogenous variables achieves the lowest QLIKE score. The GNAR-HARX with implied volatility achieves the lowest MSE. GNAR-HAR(X) specifications outperform univariate HAR(X) benchmarks across both metrics. Fully connected networks consistently outperform graphical lasso networks. No trading strategy performance metrics are reported.

`Read the paper <https://arxiv.org/abs/2510.24443>`__

The role of implied volatility in forecasting future realized volatility and jumps in foreign exchange, stock, and bond markets
-------------------------------------------------------------------------------------------------------------------------------

Thomas Busch, Bent Jesper Christensen, and Morten Ørregaard Nielsen examine whether model-free implied volatility derived from options prices adds forecasting information beyond the realized continuous and jump variation components already used in HAR-type models. The study covers three major asset classes—foreign exchange (EUR/USD, JPY/USD, GBP/USD), equity (S&P 500), and fixed income (30-year US Treasury bond)—and uses high-frequency intraday data to construct realized volatility, realized bipower variation, and the jump component.

Our summary: this is the canonical reference for HAR-X models that incorporate implied volatility. The central result is that implied volatility contains information about future realized volatility that is incremental to the continuous and jump components of past realized volatility, and this holds consistently across FX, equity, and bond markets. The paper also shows that implied volatility is informative about future jump activity, not just total realized variance. For practitioners building HAR-based volatility forecasters, this paper provides the direct empirical justification for including an IV term alongside standard HAR lags.

Data and code: the study uses high-frequency tick data for three FX rates, the S&P 500, and 30-year Treasury futures. No public code repository was identified. Published in Journal of Econometrics, Volume 160, Issue 1, 2011, pages 48–57.

Key metrics: implied volatility adds statistically significant incremental forecasting power for realized volatility across all five assets. The gains are strongest for the continuous variation component and for future jump activity. Results are reported in terms of out-of-sample R-squared and Mincer-Zarnowitz regression coefficients rather than trading performance metrics.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S0304407610000564>`__

Transaction activity and bitcoin realized volatility
----------------------------------------------------

Konstantinos Gkillas, Maria Tantoula, and Manolis Tzagarakis investigate whether Bitcoin transaction activity improves out-of-sample realized volatility forecasts beyond standard HAR and random forest models. The paper decomposes Bitcoin's high-frequency realized volatility into its continuous and jump variation components and tests whether on-chain transaction flow data carries additional predictive information.

Our summary: this is a short but directly relevant paper for anyone building HAR-type Bitcoin volatility models with exogenous inputs. The main result is that transaction activity, combined with the jump component, improves out-of-sample forecasts in both the HAR and random forest frameworks. On-chain activity is a natural candidate because Bitcoin trading volume and transaction counts are publicly available at high frequency and capture information about market participation that is not embedded in price-based realized volatility measures alone.

Data and code: Bitcoin high-frequency price data and on-chain transaction data. Published in Operations Research Letters, Volume 49, Issue 5, 2021, pages 715–719 (DOI: 10.1016/j.orl.2021.06.016).

Key metrics: incorporating transaction activity and jump variation improves out-of-sample forecast accuracy for Bitcoin realized volatility relative to baseline HAR and RF models. Results are reported using standard forecast evaluation metrics; no Sharpe ratio or drawdown metrics are reported as the paper focuses on volatility forecasting accuracy rather than a trading strategy.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S0167637721001000>`__

Trading Volatility with VIX, VIX3M, and eVRP
--------------------------------------------

English summary of Kashin's Japanese-language post about a volatility-trading
strategy combining eVRP with the VIX term structure. The post defines eVRP as
VIX minus annualized S&P 500 realized volatility over the preceding 10 days,
and uses VIX below VIX3M to identify calm conditions and VIX above VIX3M to
identify stressed conditions. These signals inform long or short positions
in volatility ETNs such as VXX; the attached figures contain the detailed rules.

Kashin reports a backtest starting in 2008 with more than 1,200% cumulative
return, approximately 30% maximum drawdown, and a Sharpe ratio of 1.0. The post
also reports that allocating 10–20% to the strategy alongside S&P 500
buy-and-hold improves portfolio Sharpe by roughly 20%. These are the author's
reported results, rather than independently reproduced findings.

By Kashin (@kashin_moneylab), published November 8, 2026. The heading above is
an editorial English title for the untitled post.

Mentioned by Kashin in `this discussion
<https://x.com/kashin_moneylab/status/2119440436670738737>`__, which highlights
the strategy's backtest and portfolio diversification results and links to
`the underlying paper on SSRN
<https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5316487>`__.

`Read the post <https://x.com/kashin_moneylab/status/2119440436670738737>`__.

HyperIV: Real-time Implied Volatility Smoothing
-----------------------------------------------

A short ICML 2025 talk (12 May 2025) by Wenqi Chen of Queen Mary University of London, joint work with Yongxin Yang, Chao Shu and Timothy Hospedales. HyperIV builds a full arbitrage-free implied volatility surface from a handful of liquid option quotes, fast enough for real-time use in high-frequency trading and hedging.

Implied volatility is the volatility that makes the Black-Scholes price match the market price. The fitting problem is to construct a continuous surface over strike and maturity from sparse contracts while avoiding calendar and butterfly arbitrage. Classical quantitative-finance models such as SVI or SABR use about five parameters and ML models use hundreds to thousands. HyperIV uses a hypernetwork. A set-embedding network, an order-invariant transformer encoder with no positional embedding, reads a reference set of just nine liquid contracts (at-the-money and 25-delta calls and puts at 7-day, 1-month and 3-month maturities) and outputs the weights of a compact surface network, an MLP with two hidden layers of 16 neurons and 337 parameters in total. That network maps strike and maturity to implied volatility. The surface comes out in about 2 milliseconds. Slices of total implied variance do not cross and the implied density has no negative values, which the authors read as the absence of calendar and butterfly arbitrage.

The comparison is against SSVI, a VAE and a graph neural operator (GNO) on SPX, NDX, RUT, VIX, MXWLD and MXEF at one-minute and one-day intervals. The conclusion claims superior accuracy and robustness across diverse assets, but the slide's tables show GNO ahead in some cells (for SPX at one minute GNO scores 0.0140 against 0.0167 for HyperIV).

**Data and code.** Option data for the six indices above, with the source not named on the slides. The paper is at https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5078198 and code at https://github.com/qmfin/hyperiv.

**Key metrics.** The surface network has 337 parameters (SSVI: 4) and the whole model 243,153. Testing time per surface is about 2.09 ms against 13.11 ms for SSVI, 0.34 ms for the VAE and 7.86 ms for GNO. Training takes 2.82 seconds, against 2.87 s for the VAE and 5.08 s for GNO. Errors are reported as mean absolute error in implied volatility and in option price; no trading returns are reported.

By Wenqi Chen, Yongxin Yang, Chao Shu, Timothy Hospedales.

`Watch the presentation <https://slideslive.com/39042677/hyperiv-realtime-implied-volatility-smoothing>`__.

Trends, Volatility, Correlations, and Critical Phenomena in Financial Markets
----------------------------------------------------------------------------

We forecast future volatilities and correlations of financial markets based on the current trends in these markets. This complements previous work that models future expected returns by a cubic polynomial of the current trend strength. Empirically, we observe that volatilities and correlations tend to increase day after day in times of strong up- or down-trends. This effect is particularly pronounced in down-trends. It can be accurately quantified by quadratic polynomials of today's trend strengths, which refine common mean-reversion models of volatilities and correlations.

The paper extends Schmidhuber's earlier result that tomorrow's return is a cubic polynomial of today's trend strength (the trend's t-statistic). The linear term captures trend persistence and the cubic term captures trend reversion. Here the authors model the noise around that forecast. Tomorrow's squared return is regressed on today's EWMA variance plus a linear and a quadratic term in today's trend strength. The quadratic term is positive, so variance grows day after day while a strong trend lasts. The linear term is negative, so down-trends raise variance faster than up-trends. That is the leverage effect, and it turns out to be mostly an equity phenomenon that comes from trends of a few weeks. Only trends with horizons up to about three months help predict variance. A log-variance version of the model fits equally well and refines stochastic log-volatility models such as Hull-White and SABR.

For correlations, the next-week correlation of two assets is regressed on today's correlation and the trend strengths of both assets. The significant term is the cross-product of the two trend strengths. When both assets trend strongly in the same direction, correlation runs about 0.1–0.2 above its long-term level. When they trend in opposite directions, it runs about the same amount below. Equities additionally show higher correlation when both trend down, which is the "everything falls together in a crisis" effect. Conditional skewness (−0.18) and kurtosis (5.4) do not depend on trend strength. However, mixing the trend-dependent variance over the fat-tailed distribution of trend strengths reproduces the observed power-law tails of returns. The authors close by linking the variance dynamics to their lattice-gas, near-critical-point model of markets.

**Data and code.** 33 years (1991 to June 2023) of daily Bloomberg futures prices for 24 markets across equity indices, 10-year government bonds, currencies and commodities, with trend horizons of 2 to 1,024 days. An earlier version of the dataset is published on Mendeley Data (doi:10.17632/v73nzdt7rt.1). No code is published. Errors come from 100 bootstrap samples and out-of-sample R² from 16-fold cross validation.

**Key metrics.** No trading strategy or returns are reported. These are the next-day variance model coefficients: d = 0.79 ± 0.05 on today's variance (variance mean-reverts with λ ≈ 0.17 per day), e = −0.06 ± 0.01 on the trend strength, and f = 0.09 ± 0.01 on the squared trend strength. The out-of-sample R² is 0.118, against 0.116 for the variance alone and 0.027 for trends alone. Equities have a much stronger asymmetry (e = −0.17, t = 10.9) than other asset classes (e ≈ −0.03). The trend-aware model's R² rises to 0.27 for 1-week variance and 0.38 for 3-month variance. In the correlation model, the coefficient on today's correlation is g = 0.58 ± 0.03 and the trend cross-term is o = 0.026 ± 0.006 (t = 4.1), with out-of-sample R² of 0.029.

By Sara A. Safari and Christof Schmidhuber (Zurich University of Applied Sciences; University of Zurich), submitted to arXiv on 18 June 2026.

`Read the paper <https://arxiv.org/abs/2606.20145>`__.

Local Volatility: From the Implied Vol Surface to Risk-Neutral Dynamics
-----------------------------------------------------------------------

A long-form tutorial on the local volatility model. It starts from the implied volatility surface and shows how to calibrate a local vol surface sigma(S, t) that reprices every vanilla option. It then asks what the model does differently from Black-Scholes: for vanilla Greeks and P&L attribution, for barrier option prices, and for commodities, where each futures contract month is its own underlying.

The first half derives the Dupire formula from the Fokker-Planck equation and Breeden-Litzenberger, then restates it in Gatheral's total-variance and log-moneyness form for calibration from a fitted surface. The practical advice is to pass the implied vol *model* (spline coefficients or SSVI parameters) to the calibrator and take analytic derivatives, not finite differences on a grid of vols. The author shows that local variance is positive exactly when the input surface is free of calendar and butterfly arbitrage. A cubic spline surface gives local vols with small kinks at the knots, which feed into the Greeks, while a smooth parametric surface such as SSVI does not. The local vol is precomputed on a grid aligned with the PDE mesh, with bilinear interpolation on local variance for Monte Carlo. Andreasen-Huge calibration directly from option prices is described as a more robust alternative when quotes are sparse or noisy.

The second half puts the model to work on a hypothetical SSVI equity surface. The local vol skew is about twice the implied skew, which leads to the skew stickiness ratio (SSR): 0 for sticky moneyness, 1 for sticky strike and about 2 for local vol at short maturities. A 1-year at-the-money call has the same price (14.497) and vega (0.379) under both models. Local vol gives a lower delta (0.534 against 0.624), roughly double the gamma (0.0252 against 0.0124) and a more negative theta (-12.21 against -8.22 a year). For a 2% sell-off with a one-point vol rise at an SSR of 1.5, both models explain the same -0.821 loss. Sticky strike books it as -1.248 delta and +0.436 vega, while local vol books -1.067 delta and +0.262 vega, because part of the vol rise is already priced into its delta. The lesson is not to value exotics under local vol while hedging them with vanillas valued under sticky strike. On an up-and-out call (strike 100, barrier 130), local vol prices 2.348 against 1.619 for constant vol, 45% higher, almost entirely from more surviving mass between the strike and the barrier. Gyöngy's result explains what local vol actually is: the local variance equals the conditional expectation of the true instantaneous variance at that spot and time. It matches the market's marginal distributions but not its path dynamics. As a result, forward smiles flatten (the 90%-110% local vol gap shrinks from 12.0 points at 1M to 4.7 points at 1Y), which motivates stochastic volatility. For commodities such as natural gas, differentiating total variance across contract months mixes different underlyings and can produce negative local variance. The article outlines two fixes: a Schwartz-Smith two-factor model, and the fictitious spot approach of Nastasi, Pallavicini and Sartorelli (2020).

By Inflection Quant, 23 July 2026.

`Read the article <https://inflectionquant.com/articles/local_vol/>`__.

Euan Sinclair's Interview
-------------------------

A write-up of an interview with options trader and author Euan Sinclair. It traces his career from market making and quantitative position trading, through risk management, to trading his own capital, including applying traditional volatility strategies to cryptocurrencies.

The key takeaways are:

- Every trader is effectively trading volatility.
- Time-tested methods beat novel ones.
- Markets are best viewed as numbers and patterns rather than narratives.
- Position sizing should blend the Kelly criterion with judgment.
- Strategies should be judged by how they behave under stress, not only by profitability.

The full interview notes are for paid subscribers.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/euan-sinclairs-interview>`__.

Dynamic Conditional Correlation: A Simple Class of Multivariate Generalized Autoregressive Conditional Heteroskedasticity Models
--------------------------------------------------------------------------------------------------------------------------------

Robert Engle's article in the Journal of Business & Economic Statistics (Vol. 20, No. 3, July 2002) introduces dynamic conditional correlation (DCC) models. In conventional multivariate GARCH models, covariances are linear in the squares and cross products of returns. These models have too many parameters to optimise once more than a few assets are involved. DCC keeps the flexibility of univariate GARCH for each variance and adds a parsimonious parametric model for the correlations. The model can be estimated in two steps from the likelihood function. Engle compares DCC with several standard correlation estimators in a bivariate Monte Carlo experiment. He then applies it to daily stock, bond and currency data.

Our summary: DCC generalises Bollerslev's (1990) constant conditional correlation model, H_t = D_t R_t D_t, by letting the correlation matrix R_t change over time. Step one fits a univariate GARCH model to each asset and divides returns by their conditional volatility. Step two runs a GARCH-like recursion on these standardised residuals, Q_t = S(1 − α − β) + α ε_{t−1}ε'_{t−1} + β Q_{t−1}, where S is their unconditional correlation matrix. Q_t is then rescaled to a correlation matrix. The mean-reverting version (DCC LL MR) has two correlation parameters. The integrated version (α + β = 1) is an exponential smoother with one parameter, estimated either by log-likelihood (DCC LL INT) or as an integrated moving average regression (DCC IMA). The log-likelihood splits into a volatility part and a correlation part, and the number of correlation parameters does not depend on the number of assets. This is why the method can scale to large covariance matrices. The two-step estimates are consistent but not fully efficient. Their standard errors follow from the two-step GMM result of Newey and McFadden (1994). The Monte Carlo compares eight estimators: scalar BEKK, diagonal BEKK, the three DCC variants, a 100-day moving average (MA100), the RiskMetrics exponential smoother with λ = 0.94 (EX .06) and orthogonal GARCH. The mean-reverting DCC has the smallest correlation error when summed over all cases. It is also the clear winner on the test for remaining volatility clustering in the second standardised residual, which is the test that depends on the correlations. On the first-residual test, diagonal BEKK comes out best, with orthogonal GARCH and DCC close behind. The integrated DCC wins most value-at-risk tests for an equal-weighted portfolio. On real data, every model fails some tests and the 100-day moving average is the worst performer on every test and dataset. The differences between the other models are small. Engle concludes that DCC is competitive with multivariate GARCH and better than moving averages. For a practitioner, DCC gives covariance matrices for hedging, VaR and allocation that react to recent data without fitting a full multivariate GARCH model. Because the volatilities come from separate univariate models, the volatility forecasts of existing assets stay unchanged when new assets are added to the system.

Data and code: The simulated data come from two GARCH(1,1) processes, one highly persistent (h1 = 0.01 + 0.05 r² + 0.94 h) and one not (h2 = 0.5 + 0.2 r² + 0.5 h). The correlation follows one of five paths: a constant 0.9, a sine 0.5 + 0.4cos(2πt/200), a fast sine with period 20, a step from 0.9 to 0.4 at t = 500, and a ramp mod(t/200). A sixth case, labelled T(4) SINE in the tables, is a sine variant that probably uses t-distributed errors. Each experiment has 1,000 observations (about four years of daily data) and 200 replications. All empirical data are daily log differences. The first dataset covers the Dow Jones Industrial Average, the NASDAQ Composite and the 30-year US Treasury from 23 March 1990 to 22 March 2000. Bond returns are taken as minus the change in the benchmark yield. The second covers the Deutschmark, Italian lira and British pound per US dollar from 1 January 1985 to 13 February 1995. The third covers the Deutschmark, French franc and Italian lira per dollar from 1 January 1993 to 15 January 1999, the run-up to the euro. The empirical samples have between 1,400 and 2,600 observations. The paper does not publish code. DCC is now standard in common packages, for example the R package rmgarch and Kevin Sheppard's MFE Toolbox for MATLAB. The Python arch package covers univariate models only.

Key metrics: In Table 1, the mean-reverting DCC has the smallest mean absolute correlation error in four of the six cases. Its errors are 0.2260 for the fast sine, 0.1381 for the sine, 0.1546 for the ramp and 0.1478 for the T(4) sine. For the sine, MA100 has an error of 0.3038 and orthogonal GARCH 0.2245. For the constant correlation, the integrated DCC is best at 0.0067, against 0.0070 for the mean-reverting DCC, 0.0273 for scalar BEKK and 0.0449 for orthogonal GARCH. For the step, MA100 is best at 0.0652. In Table 2, the mean-reverting DCC rejects at the 5% level 14.0% of the time for the sine. The rejection rates are 59.3% for scalar BEKK, 76.0% for EX .06 and 100% for MA100. For the constant correlation, the mean-reverting DCC rejects 7.88% of the time against 98.0% for scalar BEKK. In the dynamic quantile VaR test for the equal-weighted portfolio, the integrated DCC has the lowest rejection rate in five of six cases. For the long-short portfolio, diagonal BEKK is best in three cases and the mean-reverting DCC in two. A rerun of the whole Monte Carlo with two more sets of random numbers changed only one ranking, which favoured the mean-reverting DCC over the integrated DCC. For NASDAQ–Dow, the estimates are α = 0.039 (t = 6.92) and β = 0.942 (t = 92.7). The integrated model's single parameter is 0.030, and the likelihood ratio statistic against it is 33.6. For Deutschmark–lira from 1985 to 1995, the estimates are α = 0.099 and β = 0.864. The integrated model is not rejected for only one pair, Deutschmark–lira from 1993 to 1999 (LR 1.46). The Dow–NASDAQ correlation is between 0.6 and 0.9 for most of the decade. It averaged 0.5 and fell below 0.4 in 1993, and fell below 0.4 again in March 2000. The stock–bond correlation is around 0.4. It became highly negative in summer 1998 and was about 0 at the end of the sample. In the empirical tests, each model faces 28 tests at the 5% level, where just over one rejection would be expected. The models record 10 to 21 rejections. Diagonal BEKK has 10. The mean-reverting DCC, scalar BEKK, orthogonal GARCH and EX .06 have 12 each, and the integrated DCC has 14. At the 1% level, EX .06 is best, and the mean-reverting DCC, the integrated DCC and diagonal BEKK tie for second with 9 rejections each. Engle notes that these differences are probably not large enough to be convincing. No trading returns are reported.

By Robert Engle. Department of Finance, New York University Leonard N. Stern School of Business, and Department of Economics, University of California, San Diego.

`Read the paper <https://doi.org/10.1198/073500102288618487>`__

Algorithmic Market Making Can Lead to Rough Volatility Through the Order Book
-----------------------------------------------------------------------------

Sai Niranjan Ramachandran (Technical University of Munich) proposes a mechanism by which algorithmic :term:`market making` produces rough volatility, meaning volatility paths rougher than Brownian motion (Hurst parameter H < 1/2). Earlier explanations rely on traders splitting large orders or on no-arbitrage arguments. Here each market-making desk moves its quotes towards target distances from the mid price with a first-order gradient rule, and acts whenever new information arrives over its own lookback horizon. Across desks this is stochastic gradient descent with information-driven noise. In the continuum limit, the volume of the :term:`order book` follows a conservative stochastic partial differential equation (the Dean-Kawasaki equation). The distinct horizons of the desks give order flow a memory that decays as a power law, and near instability this produces rough volatility. The predictions are confirmed on simulated desks and on six months of Binance data with about 790 million orders.

Our summary: the chain of reasoning has four steps. Desks only move volume around, so total book volume is conserved. Every desk update is new information for other desks, so order flow is self-exciting (Hawkes-like), with strength set by the shape of the book. Each desk forgets exponentially, but mixing many horizons gives a power-law memory kernel. Standard scaling arguments then give rough activity and rough squared volatility with H = α − 1/2, where α is the tail exponent of the kernel. Simulations show roughness appears only when desks sample information over distinct horizons; a single horizon is not enough. On Binance, the paper tests six predictions on BTC, ETH and SOL spot and USDT perpetuals. Taker-trade activity is rough with H of 0.07-0.09 in every 30-day block, and the norm of the fitted kernel is at least 0.94, so order flow sits close to criticality. Realised variance has almost the same H as activity. In the perpetual order books between 1% and 5% from mid, makers move orders back to their distances within 12 to 21 seconds after a mid-price move, and neighbouring depth levels change in opposite directions, as moved orders should. For practitioners the paper is mainly theoretical, but it gives a microstructure reason why volatility of crypto perps is rough and why activity and volatility share the same scaling. That supports rough-volatility models (such as rough Bergomi) and log-volatility forecasts driven by trade counts. Caveats: the data contain only taker orders, not maker actions, so maker behaviour is inferred from 30-second book snapshots. The limit theorem does not cover the fitted tails (α between 0.39 and 0.50), so the link to data is via finite-distance simulations. For BTC and ETH, the Hurst parameter of book changes is 0.03-0.04 below that of activity, and book changes track activity less closely than in the model (correlation 0.45-0.56 against 0.98-0.99).

Data and code: Binance public data (data.binance.vision) for BTC, ETH and SOL spot and USDT perpetual futures, 10 April to 6 October 2026 (180 days). Aggregated trades are counted per second and in 5-minute bins, with daily and weekly seasonality removed by a Fourier and weekday fit. Book snapshots of the perpetuals come about every 30 seconds with cumulative depth within 0.2% and 1% to 5% of mid, analysed for 7 September to 6 October 2026. Realised variance uses one-minute log returns, with sampling noise corrected using odd and even minutes. Code and processed data are on `GitHub <https://github.com/rsn870/SGD_lob_rough_vol>`__.

Key metrics:

- Hurst parameter of trade activity (after removing seasonality): BTC spot 0.083, BTC perp 0.085, ETH spot 0.084, ETH perp 0.085, SOL spot 0.080, SOL perp 0.071. Without removing seasonality it is 0.10-0.14.
- Kernel tail exponent α of 0.39-0.50. The 95% lower bound of the kernel norm is 0.945-0.998.
- Simulated desks with memory of 10⁵-10⁶ seconds match the data's H within 0.016 and 0.009 on average.
- Realised variance H is within 0.018 of activity H at 15, 30 and 60 minute bins. Log activity and log realised variance correlate at 0.83-0.95.
- Perpetual books: slope ς of 0.37-0.53 (1 would mean orders keep their price), re-centring time of 12-21 seconds, neighbouring-level correlation of −0.16 to −0.30.
- No trading strategy returns are reported.

Mentioned by `Aperiodic <https://blog.aperiodic.io/>`__ (Daniel Szemerey and Mark Aron Szulyovszky) in `Quant reads weekly #1 <https://blog.aperiodic.io/p/quant-reads-weekly-1-llm-trading-costs>`__, 27 November 2026. Their reading: market makers updating quotes over different lookback horizons give order flow power-law memory, and rough volatility follows, with the Hurst parameter of order activity far below 1/2 in every 30-day block.

By Sai Niranjan Ramachandran.

`Read the paper <https://arxiv.org/abs/2611.24028>`__

Improving an SPX Asymmetric Iron Condor with a Volatility Risk Premium Filter
-----------------------------------------------------------------------------

An X thread, in Chinese, by DearValue (@KY88nasdaq) that revises an SPX options strategy they had posted a day earlier. The original, credited to Option Omega, is an asymmetric iron condor on SPX options 21 days to expiry. It sells a put at -0.25 delta and a call at +0.15 delta, buys protection 10 points further out on each side, and takes profit at 70% of the maximum gain. It reportedly won 92% of trades in a backtest from May 2025 to September 2026, with an average credit of about $325 and a maximum loss of about $675 per condor. The asymmetry tilts the profit zone upwards to allow for the long-run rise in US equities. The author's revised version, backtested from January 2017 to August 2025 with one condor at a time and estimated fees and slippage, made 231 trades with an 80.95% win rate and $26,625 of cumulative net profit.

Our summary: the revision makes four changes. First, the call side is moved further out to +0.10 delta, and the protective wings are widened to 100 points on the put side and 25 points on the call side. This collects more premium and leaves more room for rallies, but takes more downside risk. Second, the fixed VIX cap is replaced by a :term:`volatility risk premium` filter. A new condor is opened only when the previous day's VIX is above the annualised 20-day realised volatility of the S&P 500, so options are sold only when implied volatility is rich relative to recent moves. Third, profit is taken at 50% of the entry credit, and any open condor is closed at the midpoint once 7 days or fewer remain, to avoid gamma risk near expiry. Fourth, only one condor is held at a time, so correlated positions cannot pile up in a crash. Positions are checked at each close, with exits before entries, and same-day re-entry is allowed. The backtest skips entries unless all four legs have quotes and the short legs are within 0.03 of their target deltas, and it charges $9 per condor on entry and on early exit. The author's most interesting observation is about the profit target: raising it from 30% to 50% of the credit lowered the win rate from 88.85% to 80.95% but raised cumulative net profit by 76.5%. Their conclusion is that a high win rate is the natural temptation of option sellers, but the ratio of wins to losses matters more. For a systematic options trader, the numbers show the usual short-volatility profile. The average loss ($2,069) is more than three times the average win ($629), so a few losses decide the result. The maximum realised drawdown of $14,323 is more than half the total profit over eight and a half years. The expectancy of $115 per trade is small next to the $9-per-side cost assumption and real four-leg spreads, see `Cohort-Level Bid/Ask Depth for Realistic Options Backtests`_. Caveats: the improvements were chosen on the same 2017-2025 data they are tested on, results are in dollars per one condor with no return on margin or Sharpe ratio, fills are assumed at the midpoint, and the backtest platform, data and code are not given.

Key metrics (2017-01 to 2025-08, one condor at a time, after estimated fees and slippage): 231 trades, win rate 80.95%, cumulative net profit $26,625, expectancy $115 per trade, average win $629, average loss $2,069, maximum realised drawdown $14,323. With a 30% profit target the win rate was 88.85%, with 76.5% less net profit.

The original strategy was posted in `this earlier thread <https://x.com/KY88nasdaq/status/2131378346944823471>`__. The thread is in Chinese; the summary above is our translation.

By DearValue (`@KY88nasdaq <https://x.com/KY88nasdaq>`__).

`Read the thread <https://x.com/KY88nasdaq/status/2132085632013128155>`__.

The VIX-Derived Volatility Model: A VIX-first Joint SPX-VIX Framework
---------------------------------------------------------------------

The paper proposes the VIX-derived volatility (VDV) model for pricing S&P 500 (SPX) options, VIX options and VIX futures in one consistent model. Most joint models start from the SPX and derive the VIX. This one models the VIX first and calibrates it to VIX futures and options alone. A coupling function, derived from the 30-day rolling-window definition of the VIX, then maps the VIX level to the instantaneous variance of the SPX. For polynomial VIX processes the coupling function is an exact polynomial. The authors introduce the shifted Brennan-Schwartz VIX (SBS-VIX) model as the main implementation. Calibrated to market data, it reproduces the VIX futures curve, prices most VIX :term:`options` within the bid-ask spread and fits the SPX skew with correlation as the only SPX-specific parameter.

Our summary: the joint SPX-VIX problem is hard because the two option markets constrain each other. The VIX is defined from SPX options, and SPX options depend on the :term:`volatility` of volatility that VIX options price. Earlier approaches either stretch one stochastic volatility model across both markets or run a global optimisation over both. The VDV model is modular instead: every parameter is calibrated to at most one market, in sequence. The SBS-VIX process mean-reverts to a time-dependent level that matches the futures curve, and its volatility is proportional to the distance of the VIX from a lower bound L. The futures curve fixes the mean-reversion levels in closed form, VIX options fix one volatility parameter per expiry, the coupling function follows from linear differential equations, and a single correlation is then fitted to the SPX skew. The full calibration takes about 22 seconds on two CPU cores. The weak points are stated plainly. The coupling function can turn negative at low VIX levels and must be floored at zero, which breaks exact consistency there (the floor binds on 0.77% of simulated steps). The model skew is too flat for deep out-of-the-money puts at the first maturity, and it misses the upturn in out-of-the-money calls. The authors suggest a state-dependent correlation as the fix. The model also ignores jumps and the discrete strike strip of the published index. This is a derivatives pricing and hedging paper, with no trading strategy or backtest, and it is tested on only two days of market data.

Data and code: end-of-day (4:30 PM ET) VIX and SPX option quotes from Theta Data and VIX futures settlement prices from CBOE, for 27 April 2026 and for 20 November 2026 as a stress test. Six monthly expiries are used, with 201 VIX quotes (strikes up to 60) and several hundred SPX quotes per expiry. The paper says Python code and data are available on GitHub. An independent replication, which reproduced the method but not all market-data numbers, is listed as `QuantCode Automata replication of the VIX-Derived Volatility Model <https://github.com/QuantCodeAutomata/the-vix-derived-volatility-model-a-vix-first-joint-spx-vix-framework-20261221-060733-600459>`__ in the code repositories section.

Key metrics (model fit; no trading performance is reported):

- VIX futures reproduced to within 0.03 VIX points, below the 0.05 tick size.
- 84% of the 201 VIX option quotes priced within the bid-ask spread on 27 April 2026, from 62% for the first expiry to 97% for the third. The best lower bound is L = 13, with mean-reversion speed k = 16.
- SPX fit with correlation -0.95: mean absolute deviation from market mid of 0.87 implied volatility points, between 0.73 and 1.00 per maturity.
- Consistency check: the largest relative deviation is 4.2% at the first VIX maturity and at most 0.4% later.
- Stress test on 20 November 2026 (spot VIX 35.89): the same k and correlation, L = 11, 64% of 212 VIX quotes within the bid-ask spread and an SPX mean absolute deviation of 0.94 volatility points.

Mentioned by Nicholas Sambelashvili in `this discussion <https://www.linkedin.com/posts/nicholas-sambelashvili_%F0%9D%91%87%E2%84%8E%F0%9D%91%92-%F0%9D%91%89%F0%9D%90%BC%F0%9D%91%8B-%F0%9D%90%B7%F0%9D%91%92%F0%9D%91%9F%F0%9D%91%96%F0%9D%91%A3%F0%9D%91%92%F0%9D%91%91-%F0%9D%91%89%F0%9D%91%9C%F0%9D%91%99%F0%9D%91%8E%F0%9D%91%A1%F0%9D%91%96%F0%9D%91%99%F0%9D%91%96%F0%9D%91%A1%F0%9D%91%A6-share-7540812903193485312-BtcG/>`__, reporting a replication with the verdict "partially reproduced": with the paper's printed parameters the method matches to two or three digits, and every remaining gap traces to different market data, not to the method. They add that the paper tests only two days and that more historical snapshots would be interesting.

By Nicola F. Zaugg and Lech A. Grzelak.

`Read the paper <https://arxiv.org/abs/2608.01479>`__

Variance Risk Premiums
----------------------

A widely cited paper on measuring the variance risk premium directly from option prices. The authors show that the variance swap rate, the market's risk-neutral expectation of future return variance, is closely approximated by a particular portfolio of options. The difference between realised variance and this synthetic swap rate then measures the premium investors pay to hedge variance.

Our summary: the premium is strongly negative for broad equity indices. Buyers of variance accept a large negative average return to insure against rising volatility, which is the :term:`volatility risk premium <Volatility risk premium>` that option sellers collect. The CAPM cannot explain it: the negative correlation between index returns and volatility gives variance a strongly negative beta, but that beta explains only a small part of the premium, and the Fama–French factors do not explain it either. The authors conclude that either the market for variance risk is inefficient, or variance risk is a separate factor that the market prices heavily. On single stocks the premium is much smaller and mostly insignificant, which suggests the market prices only the part of a stock's variance that moves with the market's variance. The premium also becomes more negative when the variance of volatility itself is high.

Data and code: OptionMetrics data for five stock indices, including the S&P 500, S&P 100, Dow Jones Industrial Average and Nasdaq-100, and 35 actively traded stocks, January 1996 – February 2003. The PDF saved here is the 2004 working-paper version, titled *Variance Risk Premia*. The published 2009 version uses the same method. No code is provided.

Key metrics: the mean log variance risk premium, the continuously compounded excess return from buying a 30-day variance swap, is below −50% per month for the two S&P indices and the Dow. It is significantly negative for 21 of the 35 stocks, but the raw premium is significant for only three of them. The synthetic swap rate is a biased predictor of realised variance: regression slopes are significantly below one for over half of the assets.

Cited in `this YRT Capital note <https://yrtcapital.xyz/research/layered-book.html>`__ as the source of the edge in its QQQ volatility-selling leg. That leg sells a monthly delta-hedged straddle and earned about 1.42 volatility points per cycle in their backtest.

By Peter Carr and Liuren Wu. Published in *The Review of Financial Studies* 22(3), 2009.

`Read the paper <https://doi.org/10.1093/rfs/hhn038>`__

The Price of Correlation Risk: Evidence from Equity Options
-----------------------------------------------------------

The first paper to show that market-wide correlation risk carries a large premium. When stock correlations rise, :term:`diversification <Diversification>` benefits shrink and market volatility rises, so assets that pay off in high-correlation states should be expensive. Index options are such an asset. The authors test this with S&P 100 index options, options on every index component, and the underlying stocks.

Our summary: the paper explains why index options carry a large negative variance risk premium while options on the individual stocks in the index carry none. Index variance changes when either individual variances or correlations change. Since individual variance risk is not priced, the index premium must come from correlation risk. Index options are expensive because they hedge against correlations rising and diversification failing. The paper supports this in three ways: the decomposition of index variance risk, a trading strategy, and a cross-sectional test in which exposure to correlation risk explains 70% of the variation in the CAPM residuals of index and individual option returns. This gives a source for the :term:`volatility risk premium <Volatility risk premium>` that index option sellers collect. The premium is hard to capture in practice: with realistic bid-ask spreads on individual options, the strategy's Sharpe ratio no longer beats the stock market's, and margin requirements make it infeasible for risk-tolerant investors, who would gain most from it. The authors read this as a limit to arbitrage that lets the high price of correlation risk persist.

Data and code: OptionMetrics data on S&P 100 index options and options on all S&P 100 component stocks, plus the underlying stock prices, January 1996 – December 2003. No code is provided.

Key metrics:

- The correlation strategy sells index straddles and buys straddles and stock on the components to hedge individual variance and market risk. It earns 10.37% per month, an annualised :term:`Sharpe` ratio of 0.73, compared with 0.41 for the S&P 100 index, which is 77% higher.
- Its CAPM beta is 0.028 and its CAPM alpha is 10.59% per month (t-statistic 1.96), and the alpha stays above 10% per month after adding further risk factors.
- The estimated correlation risk premium from the cross-section of option returns is 17.5% per month (t-statistic 2.56).
- After transaction costs, the strategy's Sharpe ratio no longer exceeds the equity Sharpe ratio and its optimal portfolio weight becomes statistically insignificant.

Cited in `this YRT Capital note <https://yrtcapital.xyz/research/layered-book.html>`__, alongside Carr and Wu, to explain why it sells index volatility rather than single-stock volatility in its volatility-selling leg.

By Joost Driessen, Pascal J. Maenhout and Grigory Vilkov. Published in *The Journal of Finance* 64(3), 2009.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=673425>`__

On the Performance of Volatility-Managed Portfolios
---------------------------------------------------

A critical re-examination of `Volatility-Managed Portfolios`_ by Moreira and Muir, which found that cutting exposure after volatile periods improves performance. The authors test the idea on 103 equity strategies and ask whether an investor could have captured the benefit in real time.

Our summary: the original result can be reproduced, but it is hard to use. Moreira and Muir's evidence comes from regressions showing that the managed version adds value when combined with the original. The best mix of the two is known only with hindsight. When the authors estimate the mix from past data only, the combination usually does worse than simply holding the original strategy, because the relationship between the two versions is unstable over time. Volatility scaling helps most reliably in :term:`momentum <Momentum>` strategies.

Data and code: nine equity factors from Moreira and Muir plus 94 anomaly portfolios. No code is provided.

Key metrics:

- Scaling raises the :term:`Sharpe` ratio in 53 of the 103 strategies and lowers it in 50. The improvement is statistically significant in only eight.
- In the in-sample regressions, 77 of the 103 scaled portfolios have positive alpha, 23 of them significantly.
- In real time, combining the scaled and original versions gives a lower risk-adjusted return (certainty equivalent) in 72 of 103 cases.
- For the US market factor, the real-time combination has a Sharpe ratio of 0.42, against 0.46 for the market alone.

The figures come from the March 2019 working paper saved here, and the published version may differ.

By Scott Cederburg, Michael S. O'Doherty, Feifei Wang and Xuemin (Sterling) Yan. Published in the *Journal of Financial Economics* 138(1), 2020.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3357038>`__

The Impact of Volatility Targeting
----------------------------------

A broad test of volatility targeting, which means raising exposure when volatility is low and cutting it when volatility is high, on more than 60 assets with daily data going back to 1926.

Our summary: volatility targeting does two different things. It improves the :term:`Sharpe` ratio only for risk assets, meaning equities and credit, and for portfolios that hold a lot of them. For bonds, currencies and commodities the effect on the Sharpe ratio is negligible. The authors trace this to the leverage effect: equity and credit volatility tends to rise when prices fall, so cutting exposure then acts like a mild trend-following rule. The second benefit applies to every asset class: extreme returns become less likely, because large losses tend to come when volatility is already high and the position is already small.

Data and code: US equities from 1927, US Treasury bonds from 1962, and credit and 50 futures and forwards markets from 1988, up to 2017–2018. Several sources are public, including Kenneth French's data library and FRED. The futures data belongs to Man AHL. No code is provided.

Key metrics:

- US equities, 1927–2017: the Sharpe ratio rises from 0.40 to between 0.48 and 0.51, depending on the volatility estimate. The improvement appears in every period tested except 1957–1987.
- :term:`Maximum drawdown <Maximum Drawdown>` falls from −60.9% to −42.8% for US equities, from −28.1% to −22.2% for a 60/40 portfolio, and from −42.1% to −32.1% for a risk parity portfolio.
- The volatility of volatility for US equities falls from 4.6% to 1.8%.

For a more sceptical view of the equity results, see `On the Performance of Volatility-Managed Portfolios`_. Most of the authors work at Man Group, and Harvey is an adviser to the firm.

By Campbell R. Harvey, Edward Hoyle, Russell Korgaonkar, Sandy Rattray, Matthew Sargaison and Otto Van Hemert. Published in *The Journal of Portfolio Management* 45(1), 2018.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3175538>`__

Delta-Hedged Gains and the Negative Market Volatility Risk Premium
------------------------------------------------------------------

An early and influential test of whether option buyers pay a premium for protection against volatility. The authors buy S&P 500 index options and hedge away the direction of the market with the underlying. If volatility risk carried no price, this position should earn zero on average. It loses money.

Our summary: the paper proves that the sign of the average delta-hedged gain matches the sign of the :term:`volatility risk premium <Volatility risk premium>`, so the losses show that the premium is negative. Buyers accept a loss because options pay off when markets fall and volatility jumps. The pattern fits the theory: losses are largest for at-the-money options, which are most sensitive to volatility, and they grow when volatility is high. The effect remains after accounting for the fear of price jumps. For a trader, the mirror image is the case for selling delta-hedged index options, as long as the risk of large losses in a crash is kept in mind.

Data and code: S&P 500 index options, January 1988 – December 1995. The sample starts just after the October 1987 crash, so it does not include the kind of event that hurts option sellers most. No code is provided.

Key metrics:

- The hedged position loses about 0.05% of the index level on average across all strikes and maturities.
- For at-the-money calls the loss is about 0.13% of the index level, or 8% of the option's value.
- The losses persist throughout the sample and also appear when put options are included.

The figures come from the April 2001 working paper saved here, and the published version may differ.

By Gurdip Bakshi and Nikunj Kapadia. Published in *The Review of Financial Studies* 16(2), 2003.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=267106>`__

Expected Stock Returns and Variance Risk Premia
-----------------------------------------------

The paper that turned the variance risk premium into a stock market forecasting signal. The premium is measured as the difference between the variance implied by option prices and the variance actually realised. When it is high, stock market returns over the following quarter tend to be high.

Our summary: options become expensive relative to realised volatility when investors are nervous, and nervous investors demand a higher return for holding stocks. The premium therefore works as a gauge of risk aversion. It forecasts best at a horizon of about a quarter, much shorter than the multi-year horizons where valuation ratios work. Combining it with the P/E ratio does better than either alone. The measurement matters: the result depends on model-free implied variance and on realised variance from intraday data. With Black-Scholes implied variance and daily returns it is much weaker.

Data and code: US stock market returns with option-implied and high-frequency realised variance, 1990–2005. No code is provided.

Key metrics:

- The premium alone explains more than 15% of the variation in quarterly excess returns, with a t-statistic of 3.94. The P/E ratio alone explains 6.2%.
- The premium and the P/E ratio together explain 26.4%.
- These are in-sample figures from only 16 years of data. The paper reports predictive regressions, not a trading strategy, so there is no Sharpe ratio or drawdown.

The figures come from the 2007 Federal Reserve working paper saved here, by Bollerslev and Zhou. George Tauchen joined as an author for the published version, which may differ.

By Tim Bollerslev, George Tauchen and Hao Zhou. Published in *The Review of Financial Studies* 22(11), 2009.

`Read the paper <https://doi.org/10.17016/feds.2007.11>`__

Equity Option Mispricing Effects
--------------------------------

This short article surveys documented patterns in equity :term:`options <Options>` that may leave some contracts too expensive or too cheap. It is a source of research ideas for traders who already understand implied volatility and delta hedging, which means offsetting an option's exposure to the share price.

Our summary: the effects fall into three groups. The first is event-driven: implied volatility tends to rise before company earnings and fall afterwards. The second is overpayment for lottery-like bets, such as calls on growth stocks or financially distressed firms. The author thinks retail demand is the main cause for growth stocks. The third is made of signals that predict delta-hedged option returns: the gap between past and implied volatility, share price volatility specific to the company, and :term:`momentum <Momentum>` in option returns. The author sees several of these as risk premiums and suggests collecting them in a diversified way, when they are largest. They also argue that hedging on a fixed daily schedule is not ideal, because the real trade-off is between risk and trading costs.

The author cites a :term:`Sharpe ratio <Sharpe>` above 3 before costs for simple option momentum. For a version adjusted for risk factors, they cite above 5 before costs and above 3 after costs. They point to an academic paper for that method, but show no data, charts or tests of their own. The other effects have no figures. They say the earnings effect is now hard to profit from after fees. Our reading: Sharpe ratios this high deserve independent testing with realistic option spreads. Strategies that sell volatility can also suffer large, sudden losses.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, June 17, 2023. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/equity-option-mispricing-effects>`__.

Small Trader Alpha #5 - Market Making in Binary Markets
-------------------------------------------------------

Part of a series on trades too small for large firms. It looks at prediction markets, such as Kalshi, that list yes/no questions on financial prices, for example whether a stock index will finish above a given level. It is for small traders who know basic :term:`options` theory, and includes Python examples.

Our summary: such a contract is in effect a binary option, which pays a fixed amount or nothing. Ordinary listed options on the same asset already contain the market's view of future :term:`volatility`. That view can be converted into a :term:`fair value` for the yes/no contract using the standard Black-Scholes model. A trader can then quote around this value on the prediction market, where the author believes most customers are retail. When strikes or expiry dates do not match, volatility is estimated between the available points. The article also mentions price gaps between prediction venues, and suggests position limits and stress tests, because these contracts can change value abruptly near the strike.

No backtest, fill data or profit figures are given. Claims about weak competition, venue incentives and large arbitrages reflect early 2024 and may no longer hold.

Our reading: the basic formula ignores how implied volatility changes from strike to strike, which can matter a great deal for binary options. Settlement rules, contract wording, fees and expiry times must also match before two prices are comparable. Access to these markets depends on local law.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, April 6, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/small-trader-alpha-5-market-making>`__.

Options / Volatility Quant Resources
------------------------------------

This free post is a reading library, not a strategy article. It collects around 250 PDF files on :term:`options <Options>` and :term:`volatility <Volatility>`, sorted into 15 topics. It is for people who want to study the research directly, from classic pricing theory to recent work. Many papers are mathematical, so beginners may want an introductory options book first.

Our summary: the author's view is that reading papers, and above all implementing them, is one of the best ways to learn a field. The topics include option return factors and :term:`momentum <Momentum>`, delta hedging (offsetting the price risk of the underlying asset), currency options, :term:`machine learning <Machine learning>`, market microstructure and flash crashes. There are also sections on volatility forecasting, the VIX index and its futures, variance swaps, and volatility surface models. Two sections gather older Goldman Sachs research notes and papers by Peter Carr. The largest groups cover rough volatility, a family of models where volatility moves in a jagged way, and volatility surfaces.

The post gives no commentary on individual papers, no ranking and no suggested reading order. Some files appear more than once, and some are listed only by a file name that does not reveal the title. It reports no results of its own. Our reading: it works best as a reference list. Traders may find the sections on hedging, option return factors and volatility forecasting the most practical starting points. The collection dates from April 2024, so later research is missing.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, April 11, 2024.

`Read the blog post <https://www.algos.org/p/options-volatility-quant-resources>`__.

Where will crypto go?
---------------------

This short, free post uses option prices to estimate where the market thought Bitcoin and :term:`Ether` might trade at expiry. It is for readers with basic knowledge of :term:`Options` who want to see how implied probabilities are built. Short Python examples are included.

Our summary: option prices contain an implied :term:`Volatility`, which is the size of price moves that the market is paying for. The Black-Scholes model can convert this into the chance that the price finishes above a given strike. Doing this across many strikes gives a full probability curve. The author first uses this direct method, then blends many log-normal curves, giving more weight to options with a tight :term:`Bid-Ask Spread`. The second method is smoother but hides some local detail.

The charts cover expiries in May, June and September 2024. In the direct method, the most likely Bitcoin level for the end of May is around $60,000. The chance of finishing within $1,000 of any one level peaks at only about 5-6%, and at just over 3% for September. Uncertainty widens with time, with a long tail towards high prices.

The author stresses that implied volatility is not the same as future volatility, and that illiquid options distort the tails. They name better methods for later articles. The results were never checked against actual prices. Our reading: option-implied probabilities include a price for risk, so they are not neutral forecasts. The blended model code also appears to apply time to expiry twice in one term, which would shift the curve slightly.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, April 18, 2024.

`Read the blog post <https://www.algos.org/p/where-will-crypto-go>`__.

Calculating Implied Volatility... Fast
--------------------------------------

This article compares ways to calculate implied volatility, the :term:`volatility <Volatility>` level that makes a pricing model match an option's market price. The standard model has no exact formula for it, so software must search for the answer. That becomes a bottleneck with large order book datasets or live risk systems. The article is for researchers and developers who work with :term:`options <Options>` data in :term:`Python` or Rust.

Our summary: the baseline is Newton's method, which improves a guess step by step. Two changes make it much faster: using a compiled language and starting from a cheap approximate formula. A better starting guess is not always worth it, because the extra calculation can cost more than the steps it saves. The article also covers a well-known method by Jäckel, designed to be accurate and steady across all inputs. For live trading, the author says large firms usually calculate a grid of values in advance and look them up.

In the author's tests, plain Python took around 0.7 to 1.7 milliseconds per calculation. Rust with a simple starting guess took roughly 150 to 300 nanoseconds, with errors far below one basis point of volatility. A more precise starting guess was slower in every case, at about 260 to 310 nanoseconds. In a separate older test, the author found Jäckel's method about twice as slow as tuned Newton, but much more consistent.

The published benchmark uses only at-the-money options with one year to expiry, on one computer. The author warns that approximate formulas lose accuracy near expiry, and that Newton can take up to 20 times longer in extreme cases. Test on your own data before choosing.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, May 8, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/calculating-implied-volatility-fast>`__.

Alpha in reading the contract specs
-----------------------------------

A short, free article showing how careful reading of a contract specification can uncover a pricing error. The example is crypto :term:`options <Options>` in their last hours before expiry. Readers need a basic understanding of option pricing.

Our summary: the major crypto option venues settle to a time-weighted average price (:term:`TWAP`), not to the last traded price. An average moves less than a single price, so the option deserves a lower :term:`volatility <Volatility>` close to expiry. The author finds that many market makers include the part of the average that is already known, but do not reduce volatility for the part still to come. As a result, some options close to expiry are quoted too high. The effect is largest for options out of the money, although those also have the fewest quotes.

The author's rough estimate is that averaging halves the effective volatility. The output of two Monte Carlo models, which simulate many price paths, lists BTC options from January to May 2023 with bids above estimated fair value. The gap ranges from almost nothing to about 80%. This is a list of model differences, not a record of trading profits.

The trade means selling options whose risk changes very quickly, with heavy margin use and the chance of rare, large losses. The options are illiquid and the author does not consider this a major strategy. Our reading is that the halving rule depends on how much of the option's remaining life falls inside the averaging window, so it should be calculated for each contract. The introduction says that options trade below their value, while the examples and the trade show the opposite.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, March 22, 2025.

`Read the blog post <https://www.algos.org/p/alpha-in-reading-the-contract-specs>`__.
