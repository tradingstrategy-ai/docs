.. meta::
   :description: Research papers and posts on machine learning methods for trading, including feature engineering, meta-labeling, and deep learning approaches.

Machine Learning
~~~~~~~~~~~~~~~~

Machine learning has transformed systematic trading research, offering tools to extract signals from high-dimensional data, model nonlinear relationships, and adapt to changing market dynamics. However, applying ML to financial markets requires careful attention to the unique challenges of financial data: low signal-to-noise ratios, non-stationarity, temporal dependence, and the danger of overfitting to historical data. The seminal work of Marcos López de Prado established a rigorous methodological framework addressing these challenges, including information-driven bars, triple-barrier labeling, meta-labeling, and purged cross-validation.

The research here covers both methodology — how to properly apply ML to financial time series without look-ahead bias or spurious overfitting — and specific applications: deep learning on limit order book data, meta-labeling to filter directional signals, ML approaches to volatility forecasting, regime detection through clustering and classification, and reinforcement learning for portfolio allocation. A consistent theme is the gap between impressive in-sample ML results and robust out-of-sample performance.

Related topics include :doc:`Backtesting & Research Methodology <./backtesting>` for overfitting detection and validation frameworks, :doc:`Time Series Forecasting <./time-series>` for forecasting-specific methods, and :doc:`Volatility Modeling <./volatility>` for ML approaches to volatility prediction.

For complete worked examples of trading strategies and individual factors, see :doc:`Strategy Examples <./strategy-examples>` and :doc:`Factor Examples <./factor-examples>`.

On technical trading and social media indicators for cryptocurrency price classification through deep learning
--------------------------------------------------------------------------------------------------------------

Predicting the prices of cryptocurrencies is a notoriously challenging task due to high volatility and new mechanisms characterising the crypto markets. In this work, we focus on the two major cryptocurrencies for market capitalisation at the time of the study, Ethereum and Bitcoin, for the period 2017–2020. We present a comprehensive analysis of the predictability of price movements comparing four different deep learning algorithms (MLP, CNN, LSTM, and ALSTM). We found an increase in accuracy for the daily classification task from a range of 51%–55% for the restricted model to 67%–84% for the unrestricted one.

`Read the paper <https://arxiv.org/pdf/2102.08189.pdf>`__.

Multi-source aggregated classification for stock price movement prediction
--------------------------------------------------------------------------

We propose a novel Multi-source Aggregated Classification (MAC) method for stock price movement prediction. MAC incorporates the numerical features and market-driven news sentiments of target stocks, as well as the news sentiments of their related stocks. To better represent real market sentiments from the news, we pre-train an embedding feature generator by fitting the news to real stock price movements. Moreover, MAC introduces a graph convolutional network to capture the news effects of related companies on the target stock.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S1566253522002019>`__.

Clustered Feature Importance
-----------------------------

Marcos López de Prado introduces Clustered Feature Importance (CFI) to address a major failure mode of standard Mean-Decrease-Impurity (MDI) and Mean-Decrease-Accuracy (MDA) feature-importance measures: the "substitution effect" that distorts importances when two or more features share predictive power. The methodology groups correlated / redundant features into clusters using the Optimal Number of Clusters (ONC) algorithm and then computes importance at the cluster level. Subsequently incorporated into *Machine Learning for Asset Managers* (Cambridge, 2020).

Our summary: any research pipeline that selects features by MDI or MDA is vulnerable to collinear-feature substitution — two correlated features will split the true importance between them, causing both to appear weakly important and potentially getting dropped. CFI is the right fix: cluster correlated features first, then compute importance on the clusters, either by shuffling all members of a cluster jointly (clustered MDA) or by aggregating impurity decreases across cluster members (clustered MDI). The cluster count is data-driven via ONC, which uses a silhouette-t-statistic elbow over candidate k values. The result is a feature-importance ranking that correctly identifies the importance of *groups* of substitutable features instead of being diluted by their collinearity. For microstructure feature libraries where OFI, book imbalance, and CVD are heavily correlated, CFI is essentially mandatory.

Key metrics: methodological paper; CFI is demonstrated to be robust to both linear and non-linear substitution effects and to recover the correct ranking of relevant feature groups in simulations where standard MDI/MDA fail.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3517595>`__

Does Meta-Labeling Add to Signal Efficacy?
-------------------------------------------

Ashutosh Singh and Jacques Francois Joubert (Hudson & Thames, 2022) empirically evaluate whether meta-labelling — a secondary machine-learning classifier layered on top of a primary trading signal to predict whether to *act* on that signal — improves signal efficacy. They combine event-based sampling (CUSUM) with triple-barrier labels and test on S&P 500 E-mini futures tick data from July 2011 to February 2019.

Our summary: meta-labelling is one of the ten fixes in López de Prado's "10 Reasons" paper, and this whitepaper is the best compact empirical demonstration that the fix actually works. Two primary strategies are tested; for both, adding a meta-label classifier improves classification precision and accuracy substantially, and the improvements carry over (albeit more modestly) to the held-out test set. The intuition is that the primary signal decides the *side* of the trade, while the meta-label classifier decides the *size* — specifically whether to take the trade at all or skip it. Skipping low-confidence primary signals filters out a large share of false positives and dramatically reduces the noise in the P&L stream without requiring any change to the primary strategy itself.

Key metrics: Strategy 1 validation set — accuracy improves 20% → 77%, precision 0.21 → 0.39; Strategy 1 test (OOS) — accuracy 17% → 63%, precision 0.17 → 0.20. Strategy 2 validation — accuracy 37% → 56%, precision 0.37 → 0.42. Portfolio-level Sharpe and drawdown metrics also improve out-of-sample.

`Read the paper <https://hudsonthames.org/wp-content/uploads/2022/04/Does-Meta-Labeling-Add-to-Signal-Efficacy.pdf>`__

Algorithmic Crypto Trading Using Information-Driven Bars, Triple-Barrier Labeling and Deep Learning
----------------------------------------------------------------------------------------------------

Przemysław Grądzki, Piotr Wójcik (University of Warsaw), and Stefan Lessmann (Humboldt-Universität zu Berlin) apply the full López de Prado methodological pipeline — information-driven sampling, triple-barrier labels, meta-labelling — to Bitcoin and Ethereum trading, combined with a deep learning classifier. Published in Financial Innovation (2025).

Our summary: this is the clearest end-to-end empirical application of the AFML pipeline to crypto. The authors benchmark fixed-time bars against CUSUM filters, range bars, volume bars and dollar bars, and replace next-bar return prediction with triple-barrier labelling that uses volatility-scaled up/down barriers and a time-out. The result is that information-driven sampling meaningfully outperforms time bars on both classification and trading metrics for BTC and ETH, and that the triple-barrier labels produce targets better aligned with realised trading outcomes than standard next-bar classification. For a crypto strategy that wants a credible methodological anchor, this paper is the empirical reference point: it shows that every piece of the AFML pipeline adds economic value when applied correctly to the right data.

Key metrics: information-driven bars (CUSUM, dollar, volume) improve both classification metrics and backtest-level trading metrics relative to time bars on BTC and ETH; end-to-end pipeline produces positive net-of-cost results. Specific numerical Sharpe / F1 values are in the paper tables.

`Read the paper <https://link.springer.com/article/10.1186/s40854-025-00866-w>`__

Stock Price Prediction Using Triple-Barrier Labeling and Raw OHLCV Data
------------------------------------------------------------------------

Sungwoo Kang shows that simple deep learning models trained on raw OHLCV data can match more elaborate models — including XGBoost with engineered technical features — when the prediction target is created using an optimised triple-barrier labelling scheme. Evaluated on the Korean equity universe 2006–2024.

Our summary: this paper is a useful data point for two questions. First, it confirms that triple-barrier labelling extends beyond the high-frequency microstructure domain where it is usually demonstrated — it works at multi-day horizons on daily equity data. Second, it shows that feature engineering and labelling choices often matter more than model complexity: an LSTM fed only raw OHLCV matches a heavily-engineered XGBoost baseline once the label is defined sensibly. The authors identify the optimal triple-barrier configuration as a 29-day holding-period window with 9% barrier width, which they select to balance the label distribution. The best LSTM configuration is small (hidden size 8, window size 100), which is a useful reminder that model depth is rarely the bottleneck on financial time series.

Key metrics: optimal triple-barrier configuration of 29-day window with 9% barriers; best LSTM configuration has window size 100 and hidden size 8; LSTM on raw OHLCV matches XGBoost with technical indicators; full OHLCV input outperforms close-only or close+volume variants.

`Read the paper <https://arxiv.org/abs/2504.02249>`__

Beyond delta neutrality: Confidence-scaled hedging with machine learning forecasts
-----------------------------------------------------------------------------------

This paper studies whether machine learning forecasts can enhance option portfolio performance by relaxing strict delta neutrality. The authors propose a confidence-scaled hedging framework that dynamically adjusts hedge ratios based on the classification confidence of ML models. Rather than targeting a delta of zero, the framework applies a parameter α as a multiplier to the hedge ratio: when delta is positive and the model anticipates an upward move, the hedge is reduced to retain more directional exposure; when delta is negative and a decline is predicted, the hedge magnitude is similarly reduced. This creates a mechanism for translating model confidence directly into portfolio positioning.

The study uses option and underlying ETF data to evaluate the framework empirically. The key finding is that moderate confidence scaling improves Sharpe ratios relative to a strict delta-neutral benchmark, while aggressive scaling increases volatility and weakens long-term returns. The results demonstrate that ML forecasts can be translated into economically meaningful improvements in risk-adjusted performance, provided the confidence scaling parameter is calibrated carefully.

Key metrics: moderate confidence scaling improves Sharpe ratios versus the delta-neutral benchmark; aggressive scaling increases portfolio volatility and degrades long-term returns. The framework introduces a single tunable parameter α that governs the trade-off between return enhancement and increased risk exposure. No specific numeric Sharpe or return figures are disclosed in the abstract.

Mentioned by `Nam Nguyen, Ph.D. <https://www.linkedin.com/in/namnguyento>`__ (Quantitative Strategist and Derivatives Specialist) in `this LinkedIn discussion <https://www.linkedin.com/posts/namnguyento_options-riskmanagement-volatility-share-7441870249068564481-y4yh>`__.

By Boyan Li and Chongfeng Wu. Published in Finance Research Letters, 2025.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S1544612325023475>`__

Using AI to Improve the ADX Indicator for Breakout Trading
-----------------------------------------------------------

A video walkthrough demonstrating how AI-suggested modifications to the ADX (Average Directional Index) indicator can dramatically improve a breakout trading strategy's performance. Thomas Nissendal ("Mr. Breakout") takes an e-mini futures strategy built with his breakout trading formula and replaces its traditionally calibrated ADX filter with an AI-proposed approach: applying a simple moving average directly on ADX values with unified period lengths.

`Read the article <https://x.com/buildalpha/status/2019143439485661382>`__

Adaptive Multi-Signal Position Sizing for Crypto Trading
---------------------------------------------------------

Research Article #33 from Trading Research Hub. Explores how to optimize trade allocation through multi-signal analysis in cryptocurrency markets. Instead of relying on a single trend-following or momentum indicator, the strategy aggregates multiple signals and scales portfolio exposure based on combined signal strength.

The article demonstrates how combining multiple indicators into a composite signal allows for more nuanced position sizing that reflects conviction levels. When more signals align, the position is larger; when signals conflict, exposure is reduced.

By Pedma.

`Read the blog post <https://www.tradingresearchub.com/p/research-article-33-adaptive-signal>`__.

Algorithmic trading using continuous action space deep reinforcement learning
-----------------------------------------------------------------------------

Finding a more efficient trading strategy has always been one of the main concerns in financial market trading. In order to create trading strategies that lead to higher profits, historical data must be used. Due to a large amount of financial data and various factors affecting them, algorithmic trading and, more recently, artificial intelligence are employed to overcome the decision-making complexity. This paper aims to introduce a new approach using Twin-Delayed DDPG (TD3) and the daily close price to create a trading strategy. As a continuous action space deep reinforcement learning algorithm, in contrast to the discrete ones, the TD3 provides us with both the number of trading shares and the trading positions. In order to evaluate the performance of the proposed algorithm, the comparison results of our approach and other commonly-used algorithms such as technical analysis, reinforcement learning, supervised learning, stochastic strategies, and deterministic strategies are reported. By employing both position and the number of trading shares, we show that the performance of a trading strategy can be improved in terms of Return and Sharpe ratio.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S09574174230>`__

Deep Learning Applying on Stock Trading
---------------------------------------

The project proposes to leverage machine
learning advantage in data mining, forecasting, automatic trading to explore different approaches
to get a profitable portfolio. In our work, to obtain a profitable stock trading portfolio, we design
indirectly trading and directly trading approaches–time series forecasting and reinforcement learning–
with different Deep Learning models’ advantages. Time series forecasting model is used to predict
the market price and apply basic trading strategy based on the result, while reinforcement learning
model directly learns and outputs with trading action to build portfolio.

`Read the paper <http://cs230.stanford.edu/projects_spring_2021/reports/74.pdf>`__

Deep Reinforcement Learning for Financial Portfolio Optimisation
----------------------------------------------------------------

Portfolio Selection (PS) is a perennial financial engineering problem that requires determining a strategy for dynamically allocating wealth among a set of portfolio assets to maximise the long-term return. We investigate state-of-the-art Deep Reinforcement Learning (DRL) algorithms that have proven to be ideal for continuous action spaces, mainly Deep Deterministic Policy Gradient (DDPG) and Twin Delayed Deep Deterministic Policy Gradient (TD3), for the PS problem. Furthermore, we investigate the effect of including stock movement prediction indicators in the state representation and the potential of using an ensemble framework that combines multiple DRL models. We formulate experiments to evaluate our DRL models on real data from the American stock market, against benchmarks including state-of-the-art online portfolio selection (OLPS) approaches, using measures consisting of Average daily yield, Sharpe ratio, Sortino ratio and Maximum drawdown. Our experiments show that TD3-based models generally perform better than DDPG-based ones when used on real stock trading data. Furthermore, the introduction of additional financial indicators in the state representation was found to have a positive effect overall. Lastly, an ensemble model also showed promising results, consistently beating the baselines used, albeit not all other DRL models.

`Read the code and the paper <https://github.com/NigelCusc/DDPG_TD3_PortfolioOptimization_tensorflow-1.15.4?tab=readme-ov-file>`__

From Man vs. Machine to Man Machine: The Art and AI of Stock Analyses
----------------------------------------------------------------------

We train an AI analyst that digests corporate disclosures, industry trends, and macroeconomic
indicators to the extent it beats most analysts. Human wins the “Man vs. Machine”
contest when a firm is complex with intangible assets, and AI wins when information is
transparent but voluminous. Analysts catch up with machines over time, especially after
firms are covered by alternative data and their institutions build AI capabilities. AI power
and human wisdom are complementary in generating accurate forecasts and mitigating extreme
errors, portraying a future of “Man + Machine” (instead of human displacement) in
financial analyses, and likely other high-skill professions.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3840538>`__.

Can Machines Time Markets? The Virtue of Complexity in Return Prediction
------------------------------------------------------------------------

Machine learning techniques can be used to improve market timing strategies by picking up nonlinearities between the predictor variables (i.e., signals) and returns. In order to identify the nonlinearities, complex models – i.e., models where the number of predictor variables is larger than the number of return time series observations – must be estimated. More complex models better identify the true nonlinear relationships and, thus, produce better market timing strategy performance.

This "virtue of complexity" result is validated in three practical market timing applications: timing the stock market, the bond market, and the long/short value factor. The performance improvements are real but modest, consistent with the view that machine learning applied to return prediction leads to evolutionary, not revolutionary, wealth gains.

`Read the paper <https://www.aqr.com/Insights/Research/Alternative-Thinking/Can-Machines-Time-Markets-The-Virtue-of-Complexity-in-Return-Prediction>`__.

XGBoost for Classifying Ethereum Short-term Return Based on Technical Factor
----------------------------------------------------------------------------

The concept of digital cash has the potential to completely change how people think about money. Digital currency has emerged as a possible alternative for exchanging currency and traditional payment systems, in addition to a popular investment option due to its potential for high returns. One of the three main varieties of digital currency is cryptocurrency that is secured by blockchain technology. Bitcoin, Ethereum, and many other cryptocurrencies exist in crypto markets. Investing in cryptocurrencies still carries risks and uncertainties due to the price volatility. It is thus important to approach such investments with caution and thoroughly research the market and its risks before making investment decisions. This paper presents an application of AI technology for learning the price movement of Ethereum (ETH) which is second only to Bitcoin in market capitalization. Based on the Technical factor, the XGBoost model is constructed for classification of return on Ethereum close price. The technical indicators such as moving averages and relative strength index, together with the Bitcoin price trend are chosen to determine influence on Ethereum price further used for computing the short-term return separate into 3 classes: downtrend, sideway, and uptrend. The model performance is measured by multiclass ROC-AUC, achieving the micro-average ROC-AUC of 0.66 saying the model is reasonably good at predicting the overall trend of ETH price.

`Read the paper <https://dl.acm.org/doi/fullHtml/10.1145/3605423.3605462>`__.

Predicting Cryptocurrency Prices with Machine Learning Algorithms: A Comparative Analysis
-----------------------------------------------------------------------------------------

Due to its decentralized nature and opportunity for substantial gains,
cryptocurrency has become a popular investment opportunity. However, the highly
unpredictable and volatile nature of the cryptocurrency market poses a challenge
for investors looking to predict price movements and make profitable investments.
Time series analysis, which recognizes trends and patterns in previous price data to
create forecasts about future price movements, is one of the prominent and effective
techniques for price prediction. Integrating Machine learning (ML) techniques and
technical indicators along with time series analysis, can enhance the prediction ac-
curacy significantly.

Objectives. The objective of this thesis is to identify an effective ML algorithm for
making long-term predictions of Bitcoin prices, by developing prediction models using
the ML algorithms and making predictions using the technical indicators(Relative
Strength Index (RSI), Exponential Moving Average (EMA), Simple Moving Aver-
age (SMA)) as input for these models.

`Read the Bachelor thesis <https://www.diva-portal.org/smash/get/diva2:1778251/FULLTEXT03>`__.

Multivariate cryptocurrency prediction: comparative analysis of three recurrent neural networks approaches
----------------------------------------------------------------------------------------------------------

As a new type of currency introduced in the new millennium, cryptocurrency has
established its ecosystems and attracts many people to use and invest in it. However,
cryptocurrencies are highly dynamic and volatile, making it challenging to predict
their future values. In this research, we use a multivariate prediction approach and
three different recurrent neural networks (RNNs), namely the long short-term memory
(LSTM), the bidirectional LSTM (Bi-LSTM), and the gated recurrent unit (GRU). We also
propose simple three layers deep networks architecture for the regression task in this
study. From the experimental results on five major cryptocurrencies, i.e., Bitcoin (BTC),
Ethereum (ETH), Cardano (ADA), Tether (USDT), and Binance Coin (BNB), we find that
both Bi-LSTM and GRU have similar performance results in terms of accuracy. However,
in terms of the execution time, both LSTM and GRU have similar results, where GRU is
slightly better and has lower variation results on average.

`Read the paper <https://www.academia.edu/82633717/Multivariate_cryptocurrency_prediction_comparative_analysis_of_three_recurrent_neural_networks_approaches?email_work_card=title>`__.

Portfolio Optimization Strategies: New Approaches Based on Machine Learning Forecasting
---------------------------------------------------------------------------------------

This study provides an in-depth discussion and comprehensive review of the latest applications of machine learning techniques in the field of portfolio optimization. The article begins with an overview of traditional portfolio optimization theory and its limitations, and then focuses on how machine learning predictive models, which have flourished in recent years, can provide new perspectives and tools for solving the problems of non-linearity, dynamics and uncertainty in investment decision-making. This paper provides a detailed overview of the application practices of various machine learning algorithms (e.g., deep learning, reinforcement learning, integrated learning, etc.) in the areas of asset return prediction, risk assessment, and optimal weight allocation, and analyses their advantages and challenges compared to traditional methods. The analysis of relevant research cases reveals the significant effect of machine learning predictions in increasing expected portfolio returns, reducing risk exposure, and achieving effective diversification. The study also explores possible future trends and potential research directions for machine learning in portfolio optimization, highlighting the importance of combining domain knowledge with big data-driven intelligent investment decisions. This review aims to provide financial scholars and practitioners with a new way of thinking about portfolio optimization, and to promote the combination of theoretical research and practical operation in the fields of financial engineering and investment management, so as to achieve more accurate and efficient investment decisions.

`Read the paper <https://www.researchgate.net/publication/383710710_Portfolio_Optimization_Strategies_New_Approaches_Based_on_Machine_Learning_Forecasting>`__.

A Deep Learning Based Asset Allocation Methodology For Investment Portfolio Optimization Under Uncertainties
------------------------------------------------------------------------------------------------------------

This paper introduces a novel methodology for determining optimal asset allocation within diversified investment
portfolios by integrating Modern Portfolio Theory with a Deep Learning model. This approach enhances portfolio
diversification by considering both historical asset correlations and forecasts of individual asset volatility.
Distinct from traditional methods that rely solely on historical data, our methodology incorporates current
trading conditions and market dynamics, as reflected in asset prices. The S&P-500 index serves as the benchmark
for this study, with the primary aim of achieving returns comparable to the benchmark while minimizing risk
through a strategic combination of multiple assets.

`Read the paper <https://www.iosrjournals.org/iosr-jef/papers/Vol16-Issue1/Ser-3/H1601035970.pdf>`__.

Machine learning portfolio allocation
-------------------------------------

We find economically and statistically significant gains when using machine learning for portfolio allocation between the market index and risk-free asset. Optimal portfolio rules for time-varying expected returns and volatility are implemented with two Random Forest models. One model is employed in forecasting monthly excess returns with macroeconomic factors including payout yields. The second is used to estimate the prevailing volatility. Reward-risk timing with machine learning provides substantial improvements over the buy-and-hold in utility, risk-adjusted returns, and maximum drawdowns. This paper presents a unifying framework for machine learning applied to both return- and volatility-timing.

`Read the paper <https://www.sciencedirect.com/science/article/pii/S2405918821000155#sec4>`__.

Can machines learn finance?
---------------------------

Machine learning for asset management faces a unique set of challenges that differ markedly from other domains where machine learning has excelled. Understanding these differences is critical for developing impactful approaches and realistic expectations for machine learning in asset management. We discuss a variety of beneficial use cases and potential pitfalls, and emphasize the importance of economic theory and human expertise for achieving success through financial machine learning.

`Read the paper <https://joim.com/can-machines-learn-finance/>`__.

Data Resampling for Cryptocurrency Investment with Ensemble of Machine Learning Algorithms
------------------------------------------------------------------------------------------

This work proposes a system based on machine learning aimed at creating an investment strategy capable of trading on the volatile cryptocurrency exchange markets with the highest returns and lowest risk. With the former goal in mind, several methods are employed for resampling the original financial data into a time series more prone of obtaining higher returns and the final results are compared to the obtained with commonly utilized time sampled series. These methods resample the original financial time series according to price action rather than a fixed time period. Simply put, the original samples are grouped as the closing value surpasses a threshold variation of quote currency. Three experimental thresholds were analysed: percentual value, fixed amount and fixed logarithmic amount.

`Read the paper <https://fenix.tecnico.ulisboa.pt/downloadFile/563345090417208/FinalThesis.pdf>`__.

BITCOIN-USD Trading Using SVM to Detect The Current day’s Trend in The Market
-----------------------------------------------------------------------------

Cryptocurrency trade is now a popular type of investment. Cryptocurrency market has been treated similar to foreign exchange and stock market. The Characteristics of Bitcoin have made Bitcoin keep rising In the last few years. Bitcoin exchange rate to American Dollar (USD) is $3990 USD on November 2018, with daily pice fluctuations could reach 4.55%2. It is important to able to predict value to ensure profitable investment. However, because of its volatility, there’s a need for a prediction tool for investors to help them consider investment decisions for cryptocurrency trade. Nowadays, computing based tools are commonly used in stock and foreign exchange market predictions. There has been much research about SVM prediction on stocks and foreign exchange as case studies but none on cryptocurrency. Therefore, this research studied method to predict the market value of one of the most used cryptocurrency, Bitcoin. The preditct methods will be used on this research is regime prediction to develop model to predict the close value of Bitcoin and use Support vector classifier algorithm to predict the current day’s trend at the opening of the market

`Read the paper <https://www.researchgate.net/publication/331822518_BITCOIN-USD_TRADING_USING_SVM_TO_DETECT_THE_CURRENT_DAY'S_TREND_IN_THE_MARKET>`__.

Intelligent Algorithmic Trading Strategy Using Reinforcement Learning and Directional Change
--------------------------------------------------------------------------------------------

Designing a profitable trading strategy plays a critical role in algorithmic trading, where the algorithm can manage and execute automated trading decisions. Determining a specific trading rule for trading at a particular time is a critical research problem in financial market trading. However, an intelligent, and a dynamic algorithmic trading driven by the current patterns of a given price time-series may help deal with this issue. Thus, Reinforcement Learning (RL) can achieve optimal dynamic algorithmic trading by considering the price time-series as its environment. A comprehensive representation of the environment states is indeed vital for proposing a dynamic algorithmic trading using RL. Therefore, we propose a representation of the environment states using the Directional Change (DC) event approach with a dynamic DC threshold. We refer to the proposed algorithmic trading approach as the DCRL trading strategy.

`Read more <https://www.academia.edu/67660648/Intelligent_Algorithmic_Trading_Strategy_Using_Reinforcement_Learning_and_Directional_Change?email_work_card=view-paper>`__

Deep Reinforcement Trading with Predictable Returns
---------------------------------------------------

Classical portfolio optimization often requires forecasting asset returns and their corresponding variances in spite of the low signal-to-noise ratio provided in the financial markets. Deep reinforcement learning (DRL) offers a framework for optimizing sequential trader decisions through an objective which represents its reward function penalized by risk and transaction costs. We investigate the performance of model-free DRL traders in a market environment with frictions and different meanreverting factors driving the dynamics of the returns. Since this framework admits an exact dynamic programming solution, we can assess limits and capabilities of different value-based algorithms to retrieve meaningful trading signals in a datadriven manner and to reach the benchmark performance.

`Read more <https://arxiv.org/abs/2104.14683>`__

Multi-feature stock price prediction by LSTM networks based on VMD and TMFG
---------------------------------------------------------------------------

The stock market is characterized by its high nonlinearity and complexity, making traditional methods ineffective in capturing its nonlinear features and complex market dynamics. This paper proposes a novel stock price forecasting model—the Variational Mode Decomposition—Triangulated Maximally Filtered Graph—Long Short-Term Memory (VMD–TMFG–LSTM) combined model—aimed at improving prediction accuracy, stability, and computational efficiency. The proposed model first employs Variational Mode Decomposition (VMD) to decompose the stock price time series into multiple smooth intrinsic mode functions (IMFs), reducing data complexity and mitigating noise interference. Subsequently, the TMFG algorithm is utilized for feature selection, simplifying the input data and accelerating the iterative convergence process. Finally, the filtered features are modeled and predicted using a Long Short-Term Memory (LSTM) network. Experimental results demonstrate that the VMD–TMFG–LSTM model significantly outperforms AutoRegressive Integrated Moving Average (ARIMA), Neural Network (NN), Deep Neural Network (DNN), Convolutional Neural Network (CNN), as well as single LSTM, TMFG–LSTM, and VMD–LSTM models in forecasting the closing prices of multiple stocks. Specifically, for Shanghai International Airport Co., Ltd. (sh600009), the VMD–TMFG–LSTM model achieves a 69.76% reduction in Root Mean Squared Error (RMSE), a 71.41% reduction in Mean Absolute Error (MAE), a 46.28% reduction in runtime, and an improvement of 0.2184 in R-squared (R2), indicating significantly higher prediction accuracy. In conclusion, the combined model proposed in this paper enhances the accuracy, efficiency, and stability of stock price prediction, providing a robust and efficient solution for forecasting stock market trends.

`Read the paper <https://journalofbigdata.springeropen.com/articles/10.1186/s40537-025-01127-4>`__.

A CNN-LSTM Stock Prediction Algorithm
-------------------------------------

A deep learning model for predicting the next three closing prices of a stock, index, currency pair, etc. based on the past 10 days of trading history (Open, High, Low, Close, Volume, Day of Week). Neural network architecture based on paper a `CNN-LSTM-Based Model to Forecast Stock Prices <https://onlinelibrary.wiley.com/doi/10.1155/2020/6622927>`__.

`View Github Repository <https://github.com/alexkalinins/cnn-lstm-stock>`__.

Predicting Stock Market time-series data using CNN-LSTM Neural Network model
----------------------------------------------------------------------------

Stock market is often important as it represents
the ownership claims on businesses. Without sufficient stocks,
a company cannot perform well in finance. Predicting a stock
market performance of a company is nearly hard because every
time the prices of a company’s stock keeps changing and not
constant. So, it’s complex to determine the stock data. But
if the previous performance of a company in stock market is
known, then we can track the data and provide predictions to
stockholders in order to wisely take decisions on handling the
stocks to a company. To handle this, many machine learning
models have been invented but they didn’t succeed due to many
reasons like absence of advanced libraries, inaccuracy of model
when made to train with real time data and much more. So, to
track the patterns and the features of data, a CNN-LSTM Neural
Network can be made. Recently, CNN is now used in Natural
Language Processing (NLP) based applications, so by identifying
the features from stock data and converting them into tensors,
we can obtain the features and then send it to LSTM neural
network to find the patterns and thereby predicting the stock
market for given period of time. The accuracy of the CNN-
LSTM NN model is found to be high even when allowed to
train on real-time stock market data. This paper describes about
the features of the custom CNN-LSTM model, experiments we
made with the model (like training with stock market datasets,
performance comparison with other models) and the end product
we obtained at final stage.

`Read the paper <https://arxiv.org/pdf/2305.14378>`__.

Dependency structures in cryptocurrency market from high to low frequency
-------------------------------------------------------------------------

We investigate logarithmic price returns cross-correlations at different time horizons for a set of 25 liquid cryptocurrencies traded on the FTX digital currency exchange. We study how the structure of the Minimum Spanning Tree (MST) and the Triangulated Maximally Filtered Graph (TMFG) evolve from high (15 s) to low (1 day) frequency time resolutions. For each horizon, we test the stability, statistical significance and economic meaningfulness of the networks. Results give a deep insight into the evolutionary process of the time dependent hierarchical organization of the system under analysis. A decrease in correlation between pairs of cryptocurrencies is observed for finer time sampling resolutions. A growing structure emerges for coarser ones, highlighting multiple changes in the hierarchical reference role played by mainstream cryptocurrencies. This effect is studied both in its pairwise realizations and intra-sector ones.

`Read the paper <https://arxiv.org/abs/2206.03386>`__.

Bitcoin price forecasting method based on CNN-LSTM hybrid neural network model
------------------------------------------------------------------------------

In this study, aiming at the problem that the price of Bitcoin varies greatly and is difficult to predict, a hybrid neural network model based on convolutional neural network (CNN) and long short-term memory (LSTM) neural network is proposed. The transaction data of Bitcoin itself, as well as external information, such as macroeconomic variables and investor attention, are taken as input. Firstly, CNN is used for feature extraction. Then the feature vectors are input into LSTM for training and forecasting the short-term price of Bitcoin. The result shows that the CNN-LSTM hybrid neural network can effectively improve the accuracy of value prediction and direction prediction compared with the single structure neural network. The finding has important implications for researchers and investors in the digital currencies market.

`Read the paper <https://digital-library.theiet.org/doi/full/10.1049/joe.2019.1203>`__.

Attention-Based Deep Learning Models for Cryptocurrency Price Prediction: A Comparative Analysis with Technical Indicators
--------------------------------------------------------------------------------------------------------------------------

This study presents a comparative analysis of two advanced attention-based deep learning models—Attention-LSTM and Attention-GRU—for predicting cryptocurrency price movements. The models utilize historical OHLCV data, combined with four technical indicators: SMA, EMA, TEMA, and MACD, to enhance the accuracy of classification into three categories: uptrend, downtrend, and neutral. Both models aim to capture market dynamics through sequential data while incorporating attention mechanisms to focus on relevant time steps. Experimental results demonstrate that the inclusion of technical indicators significantly improves model performance, with MACD yielding the highest accuracy. The Attention-GRU model shows computational advantages, while the Attention-LSTM model excels in capturing long-term dependencies.

`Read the paper <https://www.preprints.org/manuscript/202410.1852/v1>`__.

Application of Deep Q-Network in Portfolio Management
-----------------------------------------------------

Machine Learning algorithms and Neural Networks
are widely applied to many different areas such as stock market
prediction, face recognition and population analysis. This paper
will introduce a strategy based on the classic Deep
Reinforcement Learning algorithm, Deep Q-Network, for
portfolio management in stock market. It is a type of deep
neural network which is optimized by Q Learning. To make the
DQN adapt to financial market, we first discretize the action
space which is defined as the weight of portfolio in different
assets so that portfolio management becomes a problem that
Deep Q-Network can solve. Next, we combine the Convolutional
Neural Network and dueling Q-net to enhance the recognition
ability of the algorithm. Experimentally, we chose five low-
relevant American stocks to test the model. The result
demonstrates that the DQN based strategy outperforms the ten
other traditional strategies. The profit of DQN algorithm is 30%
more than the profit of other strategies. Moreover, the Sharpe
ratio associated with Max Drawdown demonstrates that the risk
of policy made with DQN is the lowest.

`Read the paper <https://arxiv.org/pdf/2003.06365>`__.

A Deep Reinforcement Learning Framework for the Financial Portfolio Management Problem
--------------------------------------------------------------------------------------

Financial portfolio management is the process of constant redistribution of a fund into different financial products. This paper presents a financial-model-free Reinforcement Learning framework to provide a deep machine learning solution to the portfolio management problem. The framework consists of the Ensemble of Identical Independent Evaluators (EIIE) topology, a Portfolio-Vector Memory (PVM), an Online Stochastic Batch Learning (OSBL) scheme, and a fully exploiting and explicit reward function. This framework is realized in three instants in this work with a Convolutional Neural Network (CNN), a basic Recurrent Neural Network (RNN), and a Long Short-Term Memory (LSTM). They are, along with a number of recently reviewed or published portfolio-selection strategies, examined in three back-test experiments with a trading period of 30 minutes in a cryptocurrency market. Cryptocurrencies are electronic and decentralized alternatives to government-issued money, with Bitcoin as the best-known example of a cryptocurrency. All three instances of the framework monopolize the top three positions in all experiments, outdistancing other compared trading algorithms. Although with a high commission rate of 0.25% in the backtests, the framework is able to achieve at least 4-fold returns in 50 days.

`Read the paper <https://arxiv.org/abs/1706.10059>`__.

Reinforcement Learning Approaches to Optimal Market Making
----------------------------------------------------------

Market making is the process whereby a market participant, called a market maker,
simultaneously and repeatedly posts limit orders on both sides of the limit order book of a security
in order to both provide liquidity and generate proﬁt. Optimal market making entails dynamic
adjustment of bid and ask prices in response to the market maker’s current inventory level and
market conditions with the goal of maximizing a risk-adjusted return measure. This problem is
naturally framed as a Markov decision process, a discrete-time stochastic (inventory) control process.
Reinforcement learning, a class of techniques based on learning from observations and used for
solving Markov decision processes, lends itself particularly well to it. Recent years have seen a
very strong uptick in the popularity of such techniques in the ﬁeld, fueled in part by a series of
successes of deep reinforcement learning in other domains. The primary goal of this paper is to
provide a comprehensive and up-to-date overview of the current state-of-the-art applications of
(deep) reinforcement learning focused on optimal market making. The analysis indicated that
reinforcement learning techniques provide superior performance in terms of the risk-adjusted return
over more standard market making strategies, typically derived from analytical models.

`Read the paper <https://www.academia.edu/79674814/Reinforcement_Learning_Approaches_to_Optimal_Market_Making?email_work_card=reading-history>`__.

Deep Learning for High-Frequency Price Prediction in Cryptocurrency Markets
---------------------------------------------------------------------------

The rapid rise of high-frequency trading in cryptocurrency markets has intensified
the need for robust predictive models capable of navigating extreme volatility, frag-
mented liquidity, and the unique microstructure of digital asset exchanges. This
thesis investigates the effectiveness of deep learning architectures, specifically con-
volutional neural networks (CNNs), long short-term memory networks (LSTMs),
and hybrid CNN-LSTM models, in forecasting short-horizon mid-price log-returns
from limit order book data in cryptocurrency markets. Drawing on a large scale,
tick-level dataset from ByBit across three major cryptocurrency pairs, the study
evaluates the performance of these neural networks. Each model is evaluated on its
ability to predict a vector of ten future returns, using both raw book features and
engineered stationary signals. Results indicate that deep learning models consis-
tently outperform linear benchmarks in terms of out-of-sample R2 and directional
accuracy, capturing complex non-linear dependencies present in the data. The anal-
ysis also highlights the impact of input feature transformations on predictive power
and model robustness. These findings provide insights into the adaptability of deep
neural architectures for high-frequency price prediction in continuously evolving,
highly volatile financial environments, and underscore the potential for advanced
machine learning techniques to enhance market understanding in the cryptocur-
rency domain.

`Read the paper <https://github.com/miohtama/Midprice-Prediction/blob/main/DLHFPP.pdf>`__.

`Read the code <https://github.com/miohtama/Midprice-Prediction>`__.

From Rules to Rewards: Reinforcement Learning for Interest Rate Adjustment in DeFi Lending
------------------------------------------------------------------------------------------

Decentralized Finance (DeFi) lending enables permissionless borrowing via smart contracts. However, it faces challenges in optimizing interest rates, mitigating bad debt, and improving capital efficiency. Rule-based interest-rate models struggle to adapt to dynamic market conditions, leading to inefficiencies. This work applies Offline Reinforcement Learning (RL) to optimize interest rate adjustments in DeFi lending protocols. Using historical data from Aave protocol, we evaluate three RL approaches: Conservative Q-Learning (CQL), Behavior Cloning (BC), and TD3 with Behavior Cloning (TD3-BC). TD3-BC demonstrates superior performance in balancing utilization, capital stability, and risk, outperforming existing models. It adapts effectively to historical stress events like the May 2021 crash and the March 2023 USDC depeg, showcasing potential for automated, real-time governance.

`Read the paper <https://arxiv.org/abs/2506.00505>`__.

Bitcoin volatility forecasting: a comparative analysis of conventional econometric models with deep learning models
-------------------------------------------------------------------------------------------------------------------

The behavior of the Bitcoin market is dynamic and erratic, impacted by a range of elements including news developments and investor mood. One well-known aspect of bitcoin is its extreme volatility. This study uses both conventional econometric techniques and deep learning algorithms to anticipate the volatility of Bitcoin returns. The research is based on historical Bitcoin price data spanning October 2014 to February 2022, which was obtained using the Yahoo Finance API. In this work, we contrast the efficacy of generalized autoregressive conditional heteroskedasticity (GARCH) and threshold ARCH (TARCH) models with long short-term memory (LSTM), bidirectional LSTM (Bi-LSTM), and multivariate Bi-LSTM models. Model effectiveness is evaluated by means of root mean squared error (RMSE) and root mean squared percentage error (RMSPE) scores. The multivariate Bi-LSTM model emerges as mostly effective, achieving an RMSE score of 0.0425 and an RMSPE score of 0.1106. This comparative scrutiny contributes to understanding the dynamics of Bitcoin volatility prediction, offering insights that can inform investment strategies and risk management practices in this quickly changing environment of finance.

`Read the paper <https://www.academia.edu/126426432/Bitcoin_volatility_forecasting_a_comparative_analysis_of_conventional_econometric_models_with_deep_learning_models?email_work_card=title>`__.

Cryptocurrency Price Prediction Using Frequency Decomposition and Deep Learning
-------------------------------------------------------------------------------

A good paper on variational mode decomposition (VMD).

Given the substantial volatility and non-stationarity of cryptocurrency prices, forecasting them has become a complex task within the realm of financial time series analysis. This study introduces an innovative hybrid prediction model, VMD-AGRU-RESVMD-LSTM, which amalgamates the disintegration–integration framework with deep learning techniques for accurate cryptocurrency price prediction. The process begins by decomposing the cryptocurrency price series into a finite number of subseries, each characterized by relatively simple volatility patterns, using the variational mode decomposition (VMD) method. Next, the gated recurrent unit (GRU) neural network, in combination with an attention mechanism, predicts each modal component’s sequence separately. Additionally, the residual sequence, obtained after decomposition, undergoes further decomposition. The resultant residual sequence components serve as input to an attentive GRU (AGRU) network, which predicts the residual sequence’s future values. Ultimately, the long short-term memory (LSTM) neural network integrates the predictions of modal components and residuals to yield the final forecasted price. Empirical results obtained for daily Bitcoin and Ethereum data exhibit promising performance metrics. The root mean square error (RMSE) is reported as 50.651 and 2.873, the mean absolute error (MAE) stands at 42.298 and 2.410, and the mean absolute percentage error (MAPE) is recorded at 0.394% and 0.757%, respectively. Notably, the predictive outcomes of the VMD-AGRU-RESVMD-LSTM model surpass those of standalone LSTM and GRU models, as well as other hybrid models, confirming its superior performance in cryptocurrency price forecasting.

`Read the paper <https://www.mdpi.com/2504-3110/7/10/708>`__.

Benchmarking Cryptocurrency Forecasting Models in the Context of Data Properties and Market Factors
---------------------------------------------------------------------------------------------------

Cryptocurrency price prediction presents a significant challenge due to the inherent nonlinearity of the market. In this thesis, we assess the performance of thirteen time series forecasting models in predicting the prices of twenty-one different cryptocurrencies across four specific time frames. Our analysis centers on how data characteristics and market conditions affect the precision of these models and explores the implications of both broadening the scope of training data and extending the forecast periods. Our findings indicate that TBATS, LightGBM, XGBoost, and ARIMA consistently deliver the most accurate results. We identify key factors influencing prediction accuracy, including market trends, heteroskedasticity, volatility, and market capitalization. Additionally, the choice of time frame markedly affects all models’ predictive accuracy. Contrary to expectations, we observe that increasing the volume of training data does not necessarily enhance the performance of deep-learning and RNN-based models. Our thesis offers a comprehensive benchmark of forecasting models within the cryptocurrency context, underscoring the conditions crucial for improving prediction accuracy.

By Stephan Akkerman from Utrecht University, Netherlands.

`Read the paper <https://studenttheses.uu.nl/handle/20.500.12932/45623>`__.

Volatility dynamics of cryptocurrencies: a comparative analysis using GARCH-family models
-----------------------------------------------------------------------------------------

Cryptocurrency markets have evolved into a vital segment of the global financial ecosystem, drawing considerable interest from both investors and regulatory bodies. Yet, their extreme price instability demands innovative strategies for risk mitigation and investment that diverge from conventional financial practices. This research focuses on analyzing the volatility patterns of leading cryptocurrencies—Bitcoin (BTC), Ethereum (ETH), and Binance Coin (BNB)—by employing GARCH-family models such as GARCH, EGARCH, TGARCH, and CGARCH. Through a comparative evaluation of these models, the study identifies the optimal framework for characterizing cryptocurrency market volatility. Utilizing daily closing prices from Yahoo Finance (January 1, 2019, to January 8, 2025), the analysis reveals that TGARCH outperforms others for BTC, EGARCH for ETH, and CGARCH for BNB, underscoring the critical role of asymmetric volatility in these markets. This work advances existing research by offering a detailed comparison of GARCH-based approaches and practical insights for risk evaluation and portfolio optimization.

`Read the paper <https://fbj.springeropen.com/articles/10.1186/s43093-025-00568-w#>`__.

Stochastic Volatility Modelling with LSTM Networks: A Hybrid Approach for S&P 500 Index Volatility Forecasting
--------------------------------------------------------------------------------------------------------------

Accurate volatility forecasting is essential in various domains, including banking, investment, and risk management, as expectations about future market movements directly influence current decision-making. This study proposes a hybrid modeling framework that integrates a Stochastic Volatility model with a Long Short-Term Memory neural network. The SV model contributes statistical precision and the ability to capture latent volatility dynamics, particularly in response to unforeseen events, while the LSTM network enhances the model's ability to detect complex, nonlinear patterns in financial time series. The forecasting is conducted using daily data from the S&P 500 index, covering the period from January 1, 1998, to December 31, 2024. A rolling window approach is employed to train the model and generate one-step-ahead volatility forecasts. The performance of the hybrid SV-LSTM model is evaluated through both statistical testing and investment simulations. Results show that the hybrid approach outperforms both the standalone SV and LSTM models. These findings contribute to the ongoing development of volatility modeling techniques and provide a robust foundation for enhancing risk assessment and strategic investment planning in the context of the S&P 500.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5910742>`__.

KASPER: Kolmogorov Arnold Networks for Stock Prediction and Explainable Regimes
--------------------------------------------------------------------------------

This paper introduces the KASPER framework, which combines regime detection, sparse spline-based function modeling, and symbolic rule extraction for financial forecasting. The approach uses Kolmogorov-Arnold Network (KAN) layers with specialized activation functions and extracts human-readable rules for interpretability. When tested on real market data, the model demonstrated strong performance with an R² score of 0.89, a Sharpe Ratio of 12.02, and mean squared error of 0.0001, outperforming existing methods in regime-aware financial forecasting.

By Vidhi Oad, Param Pathak, Nouhaila Innan, Shalini D, and Muhammad Shafique.

Mentioned by Piotr Pomorski in `this discussion <https://x.com/PtrPomorski/status/2017303718182404487>`__.

`Read the paper <https://arxiv.org/abs/2507.18983>`__

TradingAgents: Multi-Agents LLM Financial Trading Framework
------------------------------------------------------------

This paper introduces a collaborative trading framework powered by large language models. It features specialized AI agents in roles like fundamental analysts, sentiment analysts, and technical analysts, along with researchers assessing market conditions and a risk management team. The system aims to replicate how real trading firms operate by having agents debate insights and synthesize data to inform trading decisions. The framework demonstrates improvements in cumulative returns, Sharpe ratio, and maximum drawdown compared to baseline approaches.

By Yijia Xiao, Edward Sun, Di Luo, and Wei Wang.

Mentioned by Quant Science in `this discussion <https://x.com/quantscience_/status/2016920152739131471>`__.

`Read the paper <https://arxiv.org/abs/2412.20138>`__

.. _example-enhancing-time-series-momentum-strategies-using-deep-neural:

Enhancing Time Series Momentum Strategies Using Deep Neural Networks
---------------------------------------------------------------------

This paper introduces Deep Momentum Networks, a hybrid approach that injects deep learning-based trading rules into the volatility scaling framework of time series momentum. Unlike traditional momentum strategies that require manually specifying both a trend estimator and a position sizing rule, the model simultaneously learns both components in a data-driven manner. The networks are directly trained by optimising the Sharpe ratio of the signal, using architectures including linear models, MLPs, LSTMs, and WaveNets. The authors also propose a turnover regularisation term that trains the network to factor in transaction costs at run-time, addressing a key practical concern for more illiquid assets.

Key metrics: on 88 continuous futures from 1995 to 2015, rescaled to a 15% volatility target and before transaction costs, the Sharpe-trained LSTM earns 45.1% a year with a :term:`Sharpe` ratio of 2.91, a Sortino ratio of 4.29, a Calmar ratio of 2.16 and a 20.9% maximum drawdown. 59.6% of its returns are positive. The best traditional rule, the sign of the past year's return, has a Sharpe of 1.39. The training objective matters more than the network: the same LSTM trained on forecast error reaches only 0.79, and on average return 1.35.

Costs decide whether the result is usable. The machine learning models trade about ten times more than a long-only portfolio, and the LSTM keeps its lead over the traditional rules only up to costs of 2-3 basis points. At 10 basis points its Sharpe falls to -5.31. Adding the turnover penalty during training brings it back to 0.91, slightly above the best traditional rule at 0.86.

Datasets: the exact paper backtest uses 88 ratio-adjusted continuous futures from the commercial `Pinnacle Data CLC Database <https://pinnacledata2.com/clc.html>`__. The exact paper dataset is not publicly released. If you want a close scriptable substitute from the same Oxford research line, the later official repo for the Momentum Transformer downloads the `Nasdaq Data Link CHRIS continuous futures dataset <https://data.nasdaq.com/data/CHRIS-wiki-continuous-futures/documentation>`__.

By Bryan Lim, Stefan Zohren, and Stephen Roberts (University of Oxford, Oxford-Man Institute of Quantitative Finance).

Mentioned by Quant Beckman in `this discussion <https://x.com/quantbeckman/status/2025129088302621068>`__.

`Read the paper <https://arxiv.org/abs/1904.04912>`__

.. _train-wide-filter-smart:

Rethinking the ML Pipeline: Why "Train Wide, Filter Smart" is a Game-Changer for AI Factor Models
---------------------------------------------------------------------------------------------------

This post challenges the conventional quantitative investing approach of pre-filtering a stock universe before training machine learning models. Instead, it advocates a "Train Wide, Filter Smart" paradigm: let nonlinear models like LightGBM or ExtraTrees learn from the full, noisy market universe, then apply simple quality filters only at the portfolio construction stage. The argument is that models trained on a broad universe develop deeper market intelligence about regime changes, factor interactions, and market dynamics that are invisible in a pre-filtered dataset.

The post provides detailed technical insights on how buy filter design interacts with feature normalization. For Z-Score normalized models, simple absolute quality filters like positive EPS are dramatically superior to complex percentile-based filters, because Z-Score normalization amplifies distribution tails. The author also explains why AI factor models built as ensembles of decision trees (e.g., 500 trees with depth 5 yielding over 25,000 decision paths) remain robust even with strict buy rules — the quality filter focuses the model's application without deleting its pre-trained knowledge. The post addresses the "Junk Factor" problem, where ML models naturally load up on speculative stocks because they optimize for prediction rather than risk, and shows how the Train Wide, Filter Smart approach can tame this while preserving alpha.

By Andreas Himmelreich (Systematic AI Investing Portfolios).

Mentioned by Andreas Himmelreich in `this discussion <https://x.com/GfI_Himmelreich/status/2025219523985481896>`__: "Train on a broad universe, then filter. This approach works exceptionally well with AI factor models, but avoid it with traditional ranking systems."

`Read the blog post <https://systematicportfolios.substack.com/p/rethinking-the-ml-pipeline-why-train>`__

Deep Reinforcement Learning for Optimal Portfolio Allocation: A Comparative Study with Mean-Variance Optimization
-------------------------------------------------------------------------------------------------------------------

This paper from J.P. Morgan AI Research presents a thorough comparison between model-free Deep Reinforcement Learning (DRL) and Mean-Variance Optimization (MVO) for portfolio allocation. The authors design a simple market replay environment that slides over historical data, training a DRL agent using Proximal Policy Optimization (PPO) on S&P 500 sector indices from 2006 to 2021. The study uses daily adjusted close price data for 11 S&P 500 sector indices along with VIX and S&P 500 index data as features, incorporating volatility regime indicators derived from rolling window standard deviations. Unlike many DRL studies that benchmark only against naive baselines or other DRL agents, this work provides a practical head-to-head comparison with MVO, the method most commonly used by financial professionals.

The DRL agent outperforms MVO across virtually all key metrics averaged over ten backtesting periods (2012-2021). The DRL agent achieves an annualised return of 12.11% versus 6.53% for MVO, a Sharpe ratio of 1.17 compared to 0.68, and a Sortino ratio of 1.72 versus 1.01. Maximum drawdown is comparable at -32.96% (DRL) versus -33.03% (MVO). The Calmar ratio stands at 2.31 for DRL versus 1.16 for MVO. The DRL strategy also leads to more stable portfolios with decreased turnover, which has practical implications for live deployment where transaction costs and slippage erode returns.

By Srijan Sood, Kassiani Papasotiriou, Marius Vaiciulis, and Tucker Balch (J.P. Morgan AI Research).

Mentioned by Ralph Sueppel in `this discussion <https://x.com/macro_synergy/status/2025841104478687644>`__.

`Read the paper <https://arxiv.org/abs/2602.17098>`__

Janus-Q: End-to-End Event-Driven Trading via Hierarchical-Gated Reward Modeling
---------------------------------------------------------------------------------

This paper proposes Janus-Q, an end-to-end event-driven trading framework that treats financial news events as primary decision units rather than auxiliary signals. The system operates in two stages: first, constructing a large-scale dataset of 62,400 Chinese equity news articles annotated with 10 fine-grained event types, sentiment labels, associated stocks, and event-driven Cumulative Abnormal Returns (CAR); second, performing decision-oriented fine-tuning that combines supervised learning (SFT with LoRA) with reinforcement learning (Group Relative Policy Optimization) guided by a Hierarchical Gated Reward Model (HGRM). The HGRM decomposes trading rewards into interpretable components — a hard gate that blocks all downstream rewards when direction prediction is wrong, a soft gate for event type consistency, and additional terms for trading PnL, magnitude accuracy, and reasoning quality.

Janus-Q achieves a Sharpe ratio of 1.31 on the Chinese A-share test period (November 2024 to January 2025), improving the Sharpe ratio by up to 102.0% over the strongest competing LLM baseline (QwQ-32B at 0.65) while increasing direction accuracy by over 17.5% (58.7% vs 50.0% for the best baseline). Event type classification accuracy reaches 80.1%. Ablation studies show that removing SFT is the most damaging change (Sharpe collapses to -5.28), while GRPO contributes a consistent 13% Sharpe improvement. All market index benchmarks (CSI 300/500/1000) produced negative Sharpe ratios during the test period, and all time-series and financial-domain LLM baselines also underperformed significantly. The model uses a two-day holding period with event-type-weighted position allocation.

By Xiang Li, Zikai Wei, Yiyan Qi, Wanyun Zhou, Xiang Liu, Penglei Sun, Yongqi Zhang, and Xiaowen Chu (The Hong Kong University of Science and Technology (Guangzhou), International Digital Economy Academy).

Mentioned by Quant Beckman in `this discussion <https://x.com/quantbeckman/status/2026208445213385144>`__.

`Read the paper <https://arxiv.org/abs/2602.19919>`__

How do standard time series forecasting benchmarks translate to finance? A broad study of risk adjusted performance
-------------------------------------------------------------------------------------------------------------------

The paper compares 16 deep learning architectures on one realistic trading task: daily futures positions, targeted to 10% volatility and trained end to end on the :term:`Sharpe` ratio. The models include linear models, LSTM and xLSTM networks, transformers, state-space models (Mamba) and hybrids. The futures cover commodities, equity indices, bonds and FX, tested from 2010 to 2025. The first version, from March 2026, was titled "Deep Learning for Financial Time Series: A Large-Scale Benchmark of Risk-Adjusted Performance". This summary follows version 2 of October 2026.

Our summary: success on standard forecasting benchmarks does not carry over to finance. Several popular architectures, including the generic transformers iTransformer and PatchTST and the original Mamba, did worse than a simple autoregressive model. The best results came from fairly simple recurrent hybrids. Adding a variable selection network, which learns which inputs to use at each step, lifts a plain LSTM from a Sharpe of 1.48 to 2.40. The authors attribute this to recurrent memory and input selection coping better with noisy returns. Differences within the leading group are often not statistically significant, so the paper supports choosing a type of model more than one exact winner. For anyone training such a model, a small recurrent network with input selection is the place to start.

Key metrics, before transaction costs:

- Sharpe ratio: 2.40 for VLSTM (variable selection with LSTM), 2.29 for LPatchTST (LSTM with PatchTST), 2.27 for the Temporal Fusion Transformer, 1.79 for xLSTM, 1.48 for LSTM, 0.77 for the autoregressive model, 0.75 for PatchTST and 0.38 for iTransformer.
- VLSTM: 26.3% compound annual growth, 58.8% hit rate, -22.9% maximum drawdown and a Calmar ratio of 1.15.
- Smallest maximum drawdown: -11.8% for VxLSTM. It shares the best Calmar ratio, 1.64, with LPatchTST, whose drawdown is -15.5%.
- Passive benchmark: 4.35% compound annual growth and a -30.8% maximum drawdown.
- Costs: the ranking of the leading models holds at costs from 0 to 5 basis points. xLSTM is the most cost-efficient, with about half the turnover of VLSTM.

Data and code: daily futures data. The `benchmark code <https://github.com/Adir7SK/deep_fin_benchmark>`__ is public under the MIT licence. Headline results average the positions of the 10 best of 50 random seeds, chosen on validation loss. A smaller run with the best 5 of 25 seeds gave similar results.

By Adir Saly-Kaufmann, Kieran Wood, Jan Peter-Calliess, and Stefan Zohren (Machine Learning Research Group, University of Oxford; Oxford-Man Institute of Quantitative Finance).

Mentioned by Sepp Hochreiter in `this discussion <https://x.com/HochreiterSepp/status/2028721510232277255>`__: "xLSTM excels in Finance as TiRex does."

Mentioned by Quant Beckman in `this discussion <https://x.com/quantbeckman/status/2033451586446405946>`__: "There is a research-budget effect. The headline results come from averaging the top 10 seeds from 50 runs, selected by validation loss, and they also use top-seed ensembling to reduce turnover."

`Read the paper <https://arxiv.org/abs/2603.01820>`__

Same Error, Different Function: The Optimizer as an Implicit Prior in Financial Time Series
--------------------------------------------------------------------------------------------

This paper demonstrates that neural networks applied to financial time series operate in a regime of underspecification, where models with identical out-of-sample error learn qualitatively different functions. Using large-scale volatility forecasting for S&P 500 stocks, the authors show that different model-training-pipeline pairs achieving the same test loss produce divergent non-linear response profiles and temporal dependencies depending on optimizer choice. These differences have material portfolio consequences: volatility-ranked portfolios constructed from models with equivalent predictive accuracy trace a near-vertical Sharpe-turnover frontier, exhibiting nearly 3x turnover dispersion at comparable Sharpe ratios. The paper concludes that in underspecified settings, the optimizer acts as a consequential source of inductive bias, and model evaluation should extend beyond scalar loss to encompass functional and decision-level implications.

By Federico Vittorio Cortesi, Giuseppe Iannone, Giulia Crippa, Tomaso Poggio, and Pierfrancesco Beneventano.

Mentioned by Pierfrancesco Beneventano in `this discussion <https://x.com/PierBeneventano/status/2029973886687740316>`__: "Your optimizer is your trading strategy!"

`Read the paper <https://arxiv.org/abs/2603.02620>`__

Interpretable ML for High-Frequency Execution
-----------------------------------------------

This paper addresses the problem of optimal order placement in high-frequency trading: whether to post a passive limit order or cross the spread with a market order. Using high-quality tick data from both digital asset centralized exchanges (BTC-USD) and Euronext equities, the authors train a neural network to infer the fill probability function for limit orders at a fixed horizon, employing a weighted loss function to handle censored data from orders that are cancelled before being filled.

SHAP analysis reveals that signed order flow and signed traded volume (net aggressive volume over recent events) are among the most important features for predicting fill probability in BTC-USD, with crypto pairs showing more dynamic flow sensitivity than equities due to small-tick order books. The practical framework estimates cleanup costs through market feature functions and avoids hypothetical order insertion in backtests, instead testing with orders that realistically impact price formation. This directly informs execution strategies: the model helps decide between market and limit orders based on flow-implied fill probability and adverse-move risk.

By Timothée Fabre and Vincent Ragel.

`Read the paper <https://arxiv.org/abs/2307.04863>`__

Explainable Patterns in Cryptocurrency Microstructure
------------------------------------------------------

This paper documents stable cross-asset patterns in cryptocurrency limit-order-book microstructure using data from Binance Futures perpetual contracts (BTC, LTC, ETC, ENJ, ROSE) at 1-second frequency from January 2022 through October 2025. Using a unified CatBoost modeling pipeline with a direction-aware GMADL objective and time-series cross-validation, the authors show that feature rankings and partial effects are remarkably stable across assets spanning an order of magnitude in market capitalization, despite heterogeneous liquidity and volatility.

Order-flow imbalance emerges as one of the most stable, high-SHAP-importance features for predicting 3-second mid-price returns, exhibiting a monotone (with concavity) effect on returns consistent across all assets studied. The paper connects these SHAP structures to classic microstructure theory — adverse selection, Kyle-type price impact, and spread dynamics. Analysis of a major flash crash reveals divergent taker and maker strategy performance that empirically validates adverse selection theory. The results suggest a portable microstructure representation useful for developing universal feature libraries across cryptocurrency markets.

By Bartosz Bieganowski and Robert Ślepaczuk (University of Warsaw).

`Read the paper <https://arxiv.org/abs/2602.00776>`__

E-TRENDS: Enhanced LSTM Trend Forecasting for Equities
------------------------------------------------------

This paper proposes an LSTM-based framework for forecasting next-day trend differences for the top 30 S&P 500 equities, validated across market cycles from 2005 to 2025. The authors provide a formal proof that differencing reduces estimator variance without inflating bias beyond the local slope of the trend, grounding the approach in bias-variance theory. The model uses rolling means, volatilities, t-statistic trend signals, RSI, and MACD as features, and compares two loss functions: standard MSE and a direct Sharpe-ratio loss that optimizes economic performance.

The LSTM is benchmarked against OLS, Ridge, Lasso, and LightGBM regressors. Across the 30-stock universe, the LSTM is the only model that achieves a positive total PnL gain over baseline (+0.28), while OLS (-7.52), Ridge (-3.22), Lasso (-2.14), and LightGBM (-2.19) all underperform. The LSTM outperforms the baseline in 21 out of 30 tickers (70%). Subperiod analysis shows the largest Sharpe gain (+0.45) during the COVID crisis, demonstrating regime adaptability. The paper includes a reproducible Google Colab notebook.

Key metrics (NVDA case study): out-of-sample Sharpe ratio of 1.10 versus 0.85 for the baseline trend-following strategy, 15% RMSE reduction, 62% directional accuracy (up from 56%), and cumulative returns of 150% versus 100% over the out-of-sample period. Across the full universe, total portfolio P&L moves from -2.15 to +0.28 of initial capital. Transaction costs are modelled at 2 bps round-trip.

Mentioned by `Piotr Pomorski <https://x.com/PtrPomorski>`__ in `this discussion <https://x.com/PtrPomorski/status/2033831393977934205>`__: "If moving average cross is not a benchmark then something's off."

By Harris Buchanan (Saint Andrew University) and Eric Benhamou (AI for Alpha, Paris Dauphine University).

`Read the paper <https://arxiv.org/abs/2603.14453>`__

A Controlled Comparison of Deep Learning Architectures for Multi-Horizon Financial Forecasting: Evidence from 918 Experiments
-----------------------------------------------------------------------------------------------------------------------------

This paper provides a large-scale, controlled evaluation of nine deep learning architectures for multi-horizon price forecasting across cryptocurrency, forex, and equity index markets. The architectures benchmarked span four major families — Transformers (Autoformer, iTransformer, PatchTST, TimesNet, TimeXer), MLP (DLinear, N-HiTS), CNN (ModernTCN), and RNN (LSTM) — evaluated at 4-hour and 24-hour forecast horizons. The study's central methodological contribution is a five-stage reproducibility protocol: fixed-seed Bayesian hyperparameter optimisation, configuration freezing per asset class, multi-seed retraining, uncertainty aggregation, and statistical validation, yielding 918 controlled experiments.

The results reveal a clear three-tier ranking structure. ModernTCN, a modern CNN variant, dominates across asset classes, followed by PatchTST. Architecture choice explains nearly all performance variance, while seed randomness is negligible. Rankings remain stable across forecast horizons despite 2–2.5× error amplification from 4-hour to 24-hour predictions. A key finding is that directional accuracy remains near 50% across all configurations, indicating that MSE-trained models lack directional forecasting skill at hourly resolution — a significant limitation for trading signal generation.

Key metrics: ModernTCN achieves a mean rank of 1.333 with a 75% first-place rate across all 918 experiments, followed by PatchTST at mean rank 2.000. Directional accuracy is consistently ~50% across all models and asset classes. No Sharpe ratio or PnL metrics are reported; evaluation is based on MSE/MAE forecasting error only.

Mentioned by `QFinancePapers <https://x.com/QFinancePapers>`__ in `this discussion <https://x.com/QFinancePapers/status/2034560815097950478>`__.

By Nabeel Ahmad Saidd, March 2026.

`Read the paper <https://arxiv.org/abs/2603.16886>`__

Developing Cryptocurrency Trading Strategy Based on Autoencoder-CNN-GANs Algorithms
-------------------------------------------------------------------------------------

This paper proposes a deep learning pipeline for cryptocurrency trading that chains three architectures: a denoising autoencoder filters random noise from raw contract price data, a 1D convolutional layer reduces dimensionality and extracts key features, and a Generative Adversarial Network (GAN) processes the cleaned representation before passing it to a fully connected classification head. The model is trained via cross-validation to identify feature patterns that precede large price moves, then deployed in real-time to place trades only at moments of high prediction confidence in both the direction and magnitude of the anticipated move.

The framework targets large price fluctuation events rather than continuous forecasting, treating the problem as a directional classification task. By separating the noise-removal (autoencoder + CNN) and pattern-generation (GAN) stages, the authors argue that each component focuses on a distinct sub-problem: signal cleaning versus distributional feature synthesis. Empirical results confirm that this pipeline achieves meaningful predictive performance on cryptocurrency data, validating the use of generative models for uncovering latent structure in financial time series.

Key metrics: The abstract reports "a certain level of predictive performance" without providing specific Sharpe ratio, return, or accuracy figures. Evaluation is primarily qualitative confirmation that the combined architecture outperforms simpler baselines on cryptocurrency price prediction.

Mentioned by `QFinancePapers <https://x.com/QFinancePapers>`__ in `this discussion <https://x.com/QFinancePapers/status/1928508914947022870>`__.

By Zhuohuan Hu, Richard Yu, Zizhou Zhang, Haoran Zheng, Qianying Liu, and Yining Zhou, December 2024.

`Read the paper <https://arxiv.org/abs/2412.18202>`__

An Advanced Ensemble Deep Learning Framework for Stock Price Prediction Using VAE, Transformer, and LSTM Model
--------------------------------------------------------------------------------------------------------------

This paper proposes an ensemble framework for stock price prediction that combines three complementary neural architectures: a Variational Autoencoder (VAE) for learning compressed linear representations of high-dimensional data, a Transformer for capturing long-range dependencies and non-linear patterns in price sequences, and an LSTM for modelling short-term temporal dynamics and local fluctuations. The framework uses a rich set of technical indicators as inputs and scales predictors dynamically based on current market conditions. The design philosophy is to exploit the structural strengths of each component — VAE handles dimensionality and noise, Transformer handles long-term context, LSTM handles sequential recency — and combine them into a single prediction signal.

The ensemble is benchmarked against individual model baselines (standalone VAE, Transformer, and LSTM) as well as classical forecasting methods across multiple stock datasets. The combined framework consistently outperforms all single-model comparisons, demonstrating both higher accuracy and greater reliability. The authors position it as applicable to algorithmic trading, risk analysis, and financial decision-making.

Key metrics: The framework demonstrates "consistently high accuracy and reliability" and "exceptional directional performance" versus individual models and classical forecasting, but no specific Sharpe, return, RMSE, or directional accuracy numbers are reported in the abstract. The primary evidence is cross-dataset benchmarking showing ensemble superiority over component models.

Mentioned by `QFinancePapers <https://x.com/QFinancePapers>`__ in `this discussion <https://x.com/QFinancePapers/status/1906641283126378733>`__.

By Anindya Sarkar and G. Vadivu, March 2025.

`Read the paper <https://arxiv.org/abs/2503.22192>`__

Algorithms for Asset Allocators: Review
----------------------------------------

This paper presents a taxonomy and review of machine learning areas relevant to the Asset Allocator domain — endowment funds, pension funds, and sovereign wealth funds — which typically operate on longer time horizons than other investor types and often serve socially important purposes. Despite managing large quantities of assets globally, allocators have historically fallen under the radar in the financial data science literature due to limited datasets, long feedback loops, and a complex variety of underlying investment characteristics.

The review maps out applications of machine learning and computational statistics algorithms across three use cases: investment analysis, portfolio management, and workflow productivity enhancement. The authors argue that the data challenge faced by allocators is one of the most complex problems within asset management, but that the recent period has seen growing interest in applying data science methods across the entire industry, including this domain. The paper further examines private equity investing as a case study, drawing transferable learnings for the broader allocator space.

Key metrics: This is a review and taxonomy paper rather than an empirical study, so no specific performance metrics (Sharpe ratio, returns, drawdown) are reported. The contribution is a structured mapping of ML techniques to allocator-specific challenges and use cases.

Mentioned by `PtrPomorski <https://x.com/PtrPomorski>`__ in `this discussion <https://x.com/PtrPomorski/status/2034966181745238308>`__.

By Chloe Taysom, Nick Firoozye, and Philip Treleaven, February 2026.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6245160>`__

Empirical Asset Pricing via Learning-to-Rank
---------------------------------------------

This paper applies learning-to-rank (L2R) methods from information retrieval to the cross-section of stock returns. Unlike traditional return forecast or probability forecast models that rank stocks based on absolute predicted values, L2R models directly optimise relative rankings among stocks. The authors compare three approaches — return forecasting, probability forecasting, and listwise learning-to-rank — using both gradient-boosted decision trees (GBDT) and three-layer neural networks (NN3) on U.S. equities from 1994 to 2024. They also apply the ranking philosophy to simpler models such as ordered logit, which perform comparably to the most sophisticated ML return and probability forecast models.

The GBDT-based listwise L2R models deliver the strongest results: long-short portfolios achieve average monthly excess returns of 1.88%, 1.55%, and 2.35% with annualised Sharpe ratios of 0.71, 0.63, and 1.18 across the three L2R variants, compared to 0.35–0.53 Sharpe for standard GBDT return and probability forecast models. L2R models also exhibit materially lower maximum drawdowns — the NN3-based listwise model has a maximum drawdown of 41% versus 54% for the return forecast model and 63% for the probability forecast model. The outperformance stems from better identification of top and bottom decile stocks and improved hedging, rather than superior return point estimates. Combining forecasts with L2R does not consistently improve on L2R alone.

Mentioned by `Ivan Blanco <https://www.linkedin.com/in/ivanblancosanchez>`__ in `this LinkedIn discussion <https://www.linkedin.com/posts/ivanblancosanchez_new-research-learning-to-rank-vs-predicting-share-7442569151061250048-oqt4>`__. In `a follow-up discussion <https://www.linkedin.com/feed/update/urn:li:activity:7444390524037382144/>`__, He Shuhan offered a critical counterpoint: the L2R advantage stems from poorly-specified return models rather than ranking's inherent superiority, characterising it as a robust fallback for noisy signals rather than a universal improvement. See also the related post on `Learning to Rank for Long-Short Equity Portfolio Construction <https://www.linkedin.com/feed/update/urn:li:activity:7084892137594499072/>`__ which covers the ListFold approach to L2R in Chinese equities.

By Yan Lin, Yihong Su, and Zhaobo Zhu.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6348379>`__

Learning to Rank for Long-Short Equity Portfolio Construction
--------------------------------------------------------------

An overview of Learning-to-Rank (L2R) methods applied to quantitative equity portfolio construction. The post explains the three main L2R approaches — pointwise (scoring individual items), pairwise (comparing item pairs), and listwise (optimising entire ranked lists) — and highlights their emerging use in finance, where the goal is to predict ranked stock lists rather than individual stock returns directly.

The post references the ListFold paper by Chen, Li, and Qiao, which introduces a listwise L2R loss function specifically designed for long-short strategies by emphasising both top and bottom rankings. Applied to 68 factors on China's A-share market (2006–2019), ListFold achieved approximately 38% annual return with a Sharpe ratio of 2.0. The implementation is `open-sourced on GitHub <https://github.com/TCtobychen/ListFold>`__. See also the related paper `Empirical Asset Pricing via Learning-to-Rank <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6348379>`__ (Lin, Su, Zhu) which compares L2R to return and probability forecast models on U.S. equities and finds similar L2R advantages.

By `Sione Palu <https://www.linkedin.com/in/sione-palu-62912a85/>`__.

`Read the post <https://www.linkedin.com/feed/update/urn:li:activity:7084892137594499072/>`__.

Few-Shot Learning Patterns in Financial Time-Series for Trend-Following Strategies
-----------------------------------------------------------------------------------

Forecasting models for systematic trading strategies do not adapt quickly when financial market conditions rapidly change, as was seen in the advent of the COVID-19 pandemic in 2020, causing many forecasting models to take loss-making positions. To deal with such situations, the authors propose a novel time-series trend-following forecaster that can quickly adapt to new market conditions, referred to as regimes. They leverage recent developments from the deep learning community and use few-shot learning.

The paper introduces the Cross Attentive Time-Series Trend Network — X-Trend — which takes positions by attending over a context set of historical financial time-series regimes. Instead of relying solely on a single fitted model, X-Trend transfers trends from similar patterns in the context set to make forecasts and then takes positions for a new, distinct target regime. The context set is built from change-point-detection segmented sequences, and a cross-attention mechanism matches the current target window against historical regimes, allowing interpretable inspection of which past patterns are driving any given forecast. The best variants are trained on a joint objective, the Sharpe ratio together with a forecast of the distribution of the next return. The architecture supports both few-shot adaptation (rapidly adjusting to new regimes on known assets) and zero-shot transfer (taking positions on previously unseen assets).

Key metrics: all results are averages over ten random seeds and assume zero transaction costs, which matters because these models trade daily.

- Trading 50 known futures, 2018-2023: the best variant, X-Trend-Q, has a :term:`Sharpe` ratio of 2.70, against 2.27 for the neural baseline without a context set (+18.9%), 0.23 for time-series momentum and 0.27 for MACD. The Sharpe-only version of X-Trend reaches 2.65 (+16.9%).
- Over the full 1995-2023 test the gain is smaller: 3.11 against 2.91.
- Splitting the context set at changepoints adds 11.3% to the Sharpe ratio of X-Trend.
- COVID-19 drawdown: 26% and 162 trading days to recover for X-Trend-Q, against 34% and 254 days for the baseline.
- Trading 20 futures the model never saw in training, 2018-2023: 0.47 for the best variant, against -0.11 for the Sharpe-trained baseline and -0.26 for time-series momentum.

The table reports many combinations of context size and length, and the gains vary from -2.8% to +18.9% between them. The headline figure is the best of these.

Datasets: the paper backtests on 50 liquid backwards-ratio-adjusted continuous futures from the commercial `Pinnacle Data CLC Database <https://pinnacledata2.com/clc.html>`__. The exact paper dataset is not publicly released, and the current `x-trend` repository is still a placeholder that does not yet ship data loaders. It explicitly builds on the earlier Momentum Transformer codebase, whose README shows how to fetch a similar futures panel from the `Nasdaq Data Link CHRIS continuous futures dataset <https://data.nasdaq.com/data/CHRIS-wiki-continuous-futures/documentation>`__.

By Kieran Wood, Samuel Kessler, Stephen J. Roberts, and Stefan Zohren (Oxford-Man Institute, University of Oxford).

`Read the paper <https://arxiv.org/abs/2310.10500>`__

`Source code on GitHub (placeholder repository) <https://github.com/kieranjwood/x-trend>`__

Trading with the Momentum Transformer: An Intelligent and Interpretable Architecture
-------------------------------------------------------------------------------------

The authors introduce the Momentum Transformer, an attention-based deep-learning architecture, which outperforms benchmark time-series momentum and mean-reversion trading strategies. Unlike state-of-the-art Long Short-Term Memory (LSTM) architectures, which are sequential in nature and tailored to local processing, an attention mechanism provides the architecture with a direct connection to all previous time-steps. The architecture, an attention-LSTM hybrid, enables learning of longer-term dependencies, improves performance when considering returns net of transaction costs and naturally adapts to new market regimes, such as during the SARS-CoV-2 crisis. Via the introduction of multiple attention heads, the model captures concurrent regimes, or temporal dynamics, occurring at different timescales. The Momentum Transformer is inherently interpretable, providing insights into the deep-learning momentum trading strategy, including the importance of different factors over time and the past time-steps that are of the greatest significance to the model.

Our summary: the best model is a decoder-only Temporal Fusion Transformer, an LSTM for local patterns followed by attention over the past year of data. Like the earlier Deep Momentum Networks, it outputs positions directly and is trained on the :term:`Sharpe` ratio. Attention helps it learn longer patterns: it works best with one year of input, while the LSTM works best with about a quarter. Changepoint features, taken from the authors' earlier paper `Slow Momentum with Fast Reversion: A Trading Strategy Using Deep Learning and Changepoint Detection`_, are an optional input. They help most in 2015-2020 and on commodities. In the COVID-19 crash the pure transformer models did better than this hybrid, while the LSTM lost money.

Key metrics, averaged over five runs on 50 futures and before transaction costs unless stated:

- 1995-2020: Sharpe 2.54 for the Momentum Transformer and 2.62 with changepoint features, against 1.70 for the LSTM, 1.03 for time-series momentum and 0.51 for long-only.
- 2015-2020: 1.71, and 2.00 with changepoint features, against 0.82 for the LSTM and 0.24 for time-series momentum.
- COVID-19 period: 1.22, and 2.47 with changepoint features, against -1.50 for the LSTM. The plain transformer reached 3.38.
- After costs, 2015-2020, with changepoint features: 1.22 at 1 basis point, 0.44 at 2 and -0.35 at 3. The LSTM falls to 0.20, -0.43 and -1.05.

The edge is therefore gone at about 3 basis points per trade in the most recent test period. The models were trained without costs, and the authors suggest adding a turnover penalty to the objective. Commodity futures hold up best, with a portfolio Sharpe of 1.23 at 3 basis points.

Datasets: the paper results are reported on 50 liquid continuous futures extracted from the commercial `Pinnacle Data CLC Database <https://pinnacledata2.com/clc.html>`__. The exact paper dataset is not publicly released. The official repo uses the free `Nasdaq Data Link CHRIS continuous futures dataset <https://data.nasdaq.com/data/CHRIS-wiki-continuous-futures/documentation>`__ instead and includes scripts to download the data and build features.

By Kieran Wood, Sven Giegerich, Stephen Roberts, and Stefan Zohren (Oxford-Man Institute, University of Oxford).

`Read the paper <https://arxiv.org/abs/2112.08534>`__

`Source code on GitHub <https://github.com/kieranjwood/trading-momentum-transformer>`__

DeepLOB: Deep Convolutional Neural Networks for Limit Order Books
-----------------------------------------------------------------

Zihao Zhang, Stefan Zohren, and Stephen Roberts (Oxford-Man Institute) develop a large-scale deep learning model to predict price movements directly from raw limit order book (LOB) data. The architecture uses Inception-like convolutional filters to capture the spatial structure of the order book (bid/ask × levels × price/quantity) followed by an LSTM layer to capture longer-term temporal dependencies. Published in IEEE Transactions on Signal Processing (2019).

Our summary: DeepLOB is the reference deep model for LOB price-direction classification. The convolutional front-end is specifically designed around the structured ``(levels × bid/ask × price/quantity)`` tensor that LOB snapshots naturally form, so the model can exploit spatial invariances that a plain MLP would miss. The LSTM back-end then aggregates over the time axis. The most important and underappreciated finding is that the model generalises across instruments: features learned on one set of stocks transfer, with minimal degradation, to completely unseen stocks, indicating that the network has learned genuinely *universal* microstructural features rather than instrument-specific quirks. The authors also perform a sensitivity analysis that highlights which LOB levels drive the predictions, partially de-black-boxing the architecture.

Key metrics: DeepLOB achieves state-of-the-art results on the FI-2010 benchmark dataset with significant F1 gains over prior CNN and LSTM baselines. On a year of London Stock Exchange quotes for a variety of instruments, it delivers a remarkably stable out-of-sample prediction accuracy and transfers successfully to instruments not seen during training — evidence of universal feature extraction.

`Read the paper <https://arxiv.org/abs/1808.03668>`__

Multi-Horizon Forecasting for Limit Order Books
------------------------------------------------

Zihao Zhang and Stefan Zohren (Oxford-Man Institute) design multi-horizon forecasting models for LOB data using encoder-decoder architectures with sequence-to-sequence and attention mechanisms. Unlike single-output classifiers, their models generate a *forecasting path* — predicted mid-price moves at multiple future horizons jointly. The paper also experiments with training on Graphcore Intelligent Processing Units (IPUs) for hardware acceleration.

Our summary: this paper addresses a key weakness of classification-style LOB forecasters like DeepLOB and TransLOB — they only predict at a single fixed horizon, which is a strong constraint on how the model can be used in production. By switching to an encoder-decoder with attention, the authors generate a full sequence of future predictions in one pass, and they show this matches single-horizon SOTA at short horizons while outperforming it at longer horizons where iterative single-step prediction would compound errors. The IPU vs GPU hardware comparison is a useful practical note: training recurrent encoder-decoder models on IPUs delivers significant speedups over GPUs for this specific workload, which is relevant if you want to scale the model across many instruments.

Key metrics: matches SOTA at short horizons and outperforms them at longer horizons by avoiding iterative single-step compounding; significant training-time speedups reported on Graphcore IPUs versus GPUs for the encoder-decoder workload.

`Read the paper <https://arxiv.org/abs/2105.10430>`__

Transformers for Limit Order Books (TransLOB)
-----------------------------------------------

James Wallbridge introduces a deep learning architecture combining a causal dilated convolutional feature extractor with a masked self-attention (transformer) back-end for limit order book price-movement classification. TransLOB is widely cited as the first clean transformer-family architecture for the LOB forecasting task.

Our summary: TransLOB is the point where transformer attention enters the LOB literature. The causal dilated convolution front-end gives the model a large receptive field over recent LOB history cheaply, and the masked self-attention layer then allows flexible temporal aggregation without the vanishing-gradient problems of pure LSTM architectures. The paper shows that on the standard FI-2010 benchmark, this combination outperforms the prior CNN+LSTM family (including DeepLOB). TransLOB set a new SOTA for its era and is the model against which later LOB transformer variants (TLOB, LiT) are benchmarked.

Key metrics: reported to significantly outperform prior CNN and LSTM baselines — including DeepLOB — and to set a new state-of-the-art on the FI-2010 benchmark dataset. Architecture: causal dilated convolutional feature extractor → masked self-attention encoder → classification head.

`Read the paper <https://arxiv.org/abs/2003.00130>`__

TLOB: A Novel Transformer Model with Dual Attention for LOB Price Trend Prediction
----------------------------------------------------------------------------------

Leonardo Berti and Gjergji Kasneci (Technical University of Munich) propose TLOB, a transformer architecture that applies two separate self-attention mechanisms to LOB data — one across price *levels* (spatial) and one across time (temporal). The model is evaluated on FI-2010, Nasdaq equity LOB data, and Bitcoin LOB data across multiple prediction horizons, and also used to measure how stock-price predictability has evolved over time.

Our summary: TLOB is the state-of-the-art LOB transformer at the time of writing (2025) and one of the few deep LOB papers to explicitly include cryptocurrency data. Its dual-attention design recognises that the two axes of an LOB tensor — levels and time — carry very different structure and benefit from separate attention mechanisms rather than being flattened into a single sequence. Beyond the raw SOTA claim, the paper contributes two important practical findings. First, the authors measure a −6.68 F1-score decline in stock LOB predictability over the historical window studied, quantitative evidence that the low-hanging fruit of the deep LOB literature is genuinely diminishing over time. Second — and this is the warning label — when the label definition is made economically realistic by requiring the predicted mid-price move to exceed the bid-ask spread, *classification performance deteriorates significantly* across all models tested. This aligns with the Briola-Bartolucci-Aste observation that high classification F1 does not translate directly into profitable signals.

Key metrics: TLOB outperforms SOTA baselines (including DeepLOB and TransLOB) on every dataset and horizon tested — FI-2010, Nasdaq equities, and Bitcoin LOB data. F1 scores on stock LOB prediction decline by approximately 6.68 points over time. Performance deteriorates significantly when the mid-price trend label requires the move to exceed the average spread.

`Read the paper <https://arxiv.org/abs/2502.15757>`__

LiT: Limit Order Book Transformer
---------------------------------

Yue Xiao, Carmine Ventre, and Haochen Li (King's College London) with collaborators from Birkbeck, UCL, and SOAS introduce LiT, a transformer architecture for LOB forecasting that dispenses with the convolutional front-end entirely and instead uses structured patch-based tokenisation plus pure self-attention to capture spatial and temporal features. Published in Frontiers in Artificial Intelligence (2025).

Our summary: LiT is the "transformer only" LOB model — no convolutions, no recurrence, just self-attention over patches of the LOB tensor. This is the LOB analogue of Vision Transformers (ViT) for images. The authors show that LiT consistently beats traditional ML baselines (XGBoost, logistic regression) as well as SOTA deep baselines (DeepLOB, TransLOB, TLOB) on multiple LOB datasets and forecasting horizons. A practically useful contribution is the distribution-shift evaluation: LiT retains robust performance when lightly fine-tuned on new data, which matters for production deployment where market microstructure evolves. Ablations show that narrower temporal windows with deeper spatial coverage give the best forecasts, which is a useful prior for anyone tuning a similar architecture.

Key metrics: LiT consistently outperforms traditional ML and SOTA deep learning baselines across multiple LOB datasets and prediction horizons; remains robust under distributional shift after lightweight fine-tuning; ablation favours narrower temporal windows with deeper spatial coverage.

`Read the paper <https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1616485/full>`__

Exploring Microstructural Dynamics in Cryptocurrency Limit Order Books: Better Inputs Matter More Than Stacking Another Hidden Layer
-------------------------------------------------------------------------------------------------------------------------------------

Haochuan Wang investigates whether the gains claimed by complex deep learning models on crypto LOB forecasting actually come from architectural depth or from data pre-processing. The paper compares logistic regression, XGBoost, and deep models (DeepLOB, Conv1D+LSTM) on BTC/USDT LOB data using two filtering pipelines (Kalman and Savitzky-Golay) and both binary and ternary price-movement targets across multiple sampling intervals.

Our summary: this paper is a strong piece of negative evidence against the "just stack more layers" school of LOB modelling. The author shows that with careful data pre-processing (Kalman or Savitzky-Golay smoothing), proper denoising, and good hyperparameter tuning, *simpler* models — logistic regression and XGBoost — match or exceed DeepLOB and Conv1D+LSTM on BTC/USDT LOB out-of-sample accuracy while being orders of magnitude faster at inference and much more interpretable. The headline message is "better inputs matter more than stacking another hidden layer", which is particularly important in the crypto setting where data is noisier and latency is at a premium. For anyone starting a new LOB research project, this paper is the argument for beginning with a well-engineered linear/GBT baseline before moving to deep models.

Key metrics: with proper preprocessing and hyperparameter tuning, logistic regression and XGBoost match or exceed DeepLOB and Conv1D+LSTM on BTC/USDT LOB classification, at a fraction of the inference cost and with full interpretability. Tested with both Kalman and Savitzky-Golay filters, binary and ternary targets, and multiple sampling intervals.

`Read the paper <https://arxiv.org/abs/2506.05764>`__

Slow Momentum with Fast Reversion: A Trading Strategy Using Deep Learning and Changepoint Detection
----------------------------------------------------------------------------------------------------

This paper extends the Deep Momentum Network line of research by inserting an online changepoint detection (CPD) module into the signal pipeline. The core idea is that classical and deep trend-following systems both struggle around violent turning points, where a slow momentum signal is still leaning the wrong way just as the market starts reversing. The authors use the CPD module to estimate both the location and the severity of a regime break, then let the network learn when to stay slow, when to flip quickly into a fast mean-reversion mode, and when to switch back.

Our summary: this is the most useful "Path B" paper after the original Deep Momentum Networks work because it tackles the exact failure mode that makes trend systems look fragile in crises: regime transitions. Instead of replacing momentum with a different signal family, it builds a gating layer on top of the existing momentum engine. Conceptually, it is a hybrid of slow trend capture plus tactical reversal response, which is much closer to how a discretionary CTA would actually think about crash periods than a pure one-regime model.

Key metrics: on 50 futures, averaged over five-year test windows from 1995 to 2020 and before transaction costs, the :term:`Sharpe` ratio rises from 1.62 for the LSTM alone to 2.16 with the changepoint module (+33%). The best time-series momentum rule has 0.94 and long-only 0.44. The Sortino ratio rises from 2.46 to 3.33 and the Calmar ratio from 2.79 to 3.50. Scaled to 15% volatility, the return is 31.5% a year against 21.0%. In 2015-2020 the average Sharpe gain is 70% with a 21-day detection window.

The length of the detection window matters. Windows of 21 and 63 days work best (2.04 and 2.08), while a one-year window is worse than having no changepoint module (1.45). The headline 2.16 comes from choosing the window again for each test period. The strategy beats the classical rules only up to costs of about 2 basis points, after which its fast-reversion trades cost more than they earn.

Datasets: the paper backtest uses the same commercial futures universe family as the Oxford momentum papers. The exact paper dataset is not publicly released. The shared official repo reproduces the workflow with the `Nasdaq Data Link CHRIS continuous futures dataset <https://data.nasdaq.com/data/CHRIS-wiki-continuous-futures/documentation>`__ and provides download plus feature-generation scripts. If you want the exact institutional data source used across the paper line, the authors also reference the `Pinnacle Data CLC Database <https://pinnacledata2.com/clc.html>`__.

By Kieran Wood, Stephen Roberts, and Stefan Zohren (Oxford-Man Institute, University of Oxford).

`Read the paper <https://arxiv.org/abs/2105.13727>`__

`Source code on GitHub <https://github.com/kieranjwood/slow-momentum-fast-reversion>`__

Building Cross-Sectional Systematic Strategies By Learning to Rank
------------------------------------------------------------------

This paper applies learning-to-rank methods to cross-sectional portfolio construction. Instead of forecasting returns or class labels asset by asset and then sorting those outputs afterwards, the model is trained directly on the ranking problem itself. Using cross-sectional momentum as the case study, the authors compare pairwise and listwise ranking approaches against more conventional regression and classification pipelines.

Our summary: this is the clean cross-sectional counterpart to the deep momentum literature. The paper's main contribution is not just "better ML", but better objective alignment: if the portfolio only cares about relative ordering across instruments, then the learning problem should optimize relative ordering directly. That makes it especially relevant for cross-sectional crypto and equity research, where the final portfolio is usually long the best-ranked names and short or underweight the worst-ranked ones. It is also a natural bridge from classical factor sorting to modern ranking losses.

Key metrics: the abstract reports that learning-to-rank methods materially improve ranking accuracy and deliver approximately a threefold boost in Sharpe ratios versus traditional cross-sectional momentum approaches built from standard regression or classification outputs.

Datasets: the study constructs monthly portfolios from `CRSP via WRDS <https://wrds-www.wharton.upenn.edu/pages/get-data/crsp/>`__, using actively traded NYSE common stocks (share codes 10 and 11) from 1980 to 2019 with prices above $1 and valid one-year trading histories. The paper does not bundle a downloadable copy of the panel; WRDS access is required to recreate it exactly.

By Daniel Poh, Bryan Lim, Stefan Zohren, and Stephen Roberts (University of Oxford, Oxford-Man Institute of Quantitative Finance).

`Read the paper <https://arxiv.org/abs/2012.07149>`__

DAM: A Universal Dual Attention Mechanism for Multimodal Timeseries Cryptocurrency Trend Forecasting
------------------------------------------------------------------------------------------------------

Yihang Fu, Mingyu Zhou, and Luyao Zhang propose DAM, a multimodal crypto forecasting architecture that combines market time-series with both news and social-media sentiment processed through CryptoBERT. The design uses two attention stages: one to model information within each modality and another to fuse information across modalities before passing the representation into an LSTM forecaster.

Our summary: this is not an X-Trend clone, but it is one of the clearest crypto papers in the same broad family of "context-aware" architectures. Instead of retrieving historical regimes with cross-attention, DAM conditions price forecasts on multiple external context streams and explicitly models how financial variables and sentiment interact. That makes it relevant if you want a crypto trend model that is richer than pure price-only transformers, especially when market narrative and crowd positioning matter as much as the chart itself.

Key metrics: on the Bitcoin dataset used in the paper, DAM-LSTM reports MAE 719.82, stationary-input MAE 431.86, and MAPE 0.0297. The paper reports roughly 20% improvement over the same LSTM architecture with simple concatenation and also shows the dual-attention version beating ablations that remove either intra-modal or cross-modal attention.

`Read the paper <https://arxiv.org/abs/2405.00522>`__

Temporal Fusion Transformer-Based Trading Strategy for Multi-Crypto Assets Using On-Chain and Technical Indicators
-------------------------------------------------------------------------------------------------------------------

Ming Che Lee introduces a Temporal Fusion Transformer (TFT)-based multi-asset cryptocurrency trading framework that combines technical indicators with on-chain features such as SOPR, TVL, active addresses, exchange net flow, Realized Cap HODL Waves, and the Crypto Fear and Greed Index. The paper moves beyond pure forecasting by translating TFT outputs into daily buy/hold/sell signals and evaluating the resulting trading strategy.

Our summary: among the crypto papers added here, this is one of the most practical bridges from transformer forecasting to deployable trading rules. It is not X-Trend-style few-shot regime retrieval, but it shares the same intuition that richer context helps the model adapt to fast-changing crypto conditions. The main contribution is the combination of interpretable attention with on-chain state variables, which gives the model a broader market picture than simple OHLCV trend systems.

Key metrics: across BTC, ETH, USDT, XRP, and BNB over 2022-2024, the TFT achieves the best average predictive scores among the tested baselines with RMSE 327.28, MAE 217.86, MAPE 3.18%, and R2 0.9432. The derived trading strategy posts a cumulative return of 38.6% and a Sharpe ratio of 1.06, beating LSTM (34.2%, Sharpe 0.98), GRU (31.5%, Sharpe 0.91), SVR (18.7%, Sharpe 0.61), buy-and-hold (28.1%), and naive momentum (26.4%).

`Read the paper <https://www.mdpi.com/2079-8954/13/6/474>`__

Helformer: an attention-based deep learning model for cryptocurrency price forecasting
--------------------------------------------------------------------------------------

T. O. Kehinde, Oluyinka J. Adedokun, Akpan Joseph, Kareem Morenikeji Kabirat, Hammed Adebayo Akano, and Oludolapo A. Olanrewaju introduce Helformer, a crypto forecasting architecture that combines Holt-Winters exponential smoothing with a Transformer-style attention stack and an LSTM component in place of the standard feed-forward block. The model is tuned with Optuna and then tested both on Bitcoin and, via transfer learning, across 15 additional cryptocurrencies.

Our summary: Helformer is one of the strongest crypto-specific transformer-family papers in this file if you care about transfer across assets. That transfer angle is the closest thing here to X-Trend's zero-shot or few-shot generalisation story, even though the architecture is very different. Rather than retrieving analogous regimes from a context set, Helformer decomposes trend and seasonality directly and then shows that patterns learned on BTC travel surprisingly well to other coins.

Key metrics: on optimized BTC forecasting, Helformer reports RMSE 7.7534, MAPE 0.0148%, MAE 5.9252, and near-perfect fit statistics (R2 and EVS both reported as 1). In the BTC trading backtest, the model achieves excess return 925.29%, volatility 0.0178, maximum drawdown approximately -0.00001943, and Sharpe ratio 18.0604, far ahead of the plain Transformer and buy-and-hold baselines. The transfer-learning section also reports strong cross-asset trading results, including ETH excess return 854.88% with Sharpe 16.46 and DOGE excess return 1354.79%.

`Read the paper <https://journalofbigdata.springeropen.com/articles/10.1186/s40537-025-01135-4>`__

Crypto foretell: a novel hybrid attention-correlation based forecasting approach for cryptocurrency
---------------------------------------------------------------------------------------------------

Rabbiya Younas, Hafiz Muhammad Raza Ur Rehman, and Gyu Sang Choi present a hybrid Transformer-based framework for cryptocurrency forecasting that combines self-attention with auto-correlation in a dual-branch architecture. One branch focuses on longer-range temporal structure, while the other is designed to preserve shorter-horizon dynamics that standard Transformer variants often blur away.

Our summary: this is one of the better "multi-timescale crypto transformer" papers and is conceptually adjacent to X-Trend because it explicitly separates long-horizon and short-horizon structure instead of forcing one mechanism to do everything. It is still a forecasting model rather than a regime-matching trend follower, but its hybrid branch design is a useful reference if you want a crypto architecture that can respond to both slow trend persistence and fast local reversals.

Key metrics: across 10 cryptocurrencies and multiple frequencies, the full proposed model reports MAE 1.3235, MSE 6.4343, MAPE 5.2670%, RMSE 1.4053, and Max Error 3.0506. The paper states these results outperform Autoformer, Informer, and FEDformer, and paired t-tests versus deep-learning baselines report statistically significant gains with p-values below 0.05.

`Read the paper <https://link.springer.com/article/10.1186/s40537-025-01291-7>`__

CryptoPulse: Short-Term Cryptocurrency Forecasting with Dual-Prediction and Cross-Correlated Market Indicators
----------------------------------------------------------------------------------------------------------------

Amit Kumar and Taoran Ji introduce CryptoPulse, a short-horizon crypto forecasting system that combines two prediction paths: one conditioned on the macro market environment represented by major cryptocurrencies, and another conditioned on the target asset's own price dynamics and technical indicators. The model then refines and fuses these predictions using market sentiment from cryptocurrency news, with sentiment labels generated through an LLM prompting pipeline.

Our summary: this is probably the closest paper here in spirit to X-Trend's "use contextual information outside the single target series" idea, even though it is aimed at next-day forecasting rather than medium-term trend following. Instead of attending over a library of historical regimes, CryptoPulse attends to cross-coin structure, technical state, and sentiment, then learns how to combine those views. If someone wanted to build an X-Trend-inspired crypto system, CryptoPulse is a strong adjacent reference point.

Key metrics: on the top-5 cryptocurrencies, CryptoPulse reports MAE/MSE/CORR of 0.0607/0.0095/0.9961 for BTC, 0.0529/0.0065/0.9937 for ETH, and 0.0563/0.0103/0.9949 for BNB. On broader aggregates it reports MAE 0.0905 for the top 10, 0.0758 for the top 15, and 0.0774 for the top 20, with the paper stating improvements in MAE of 10.4%-63.8% and in MSE of 17.2%-69.0% versus the best comparison method, while outperforming ten baselines overall.

`Read the paper <https://arxiv.org/abs/2502.19349>`__

QuantNet: Transferring Learning Across Systematic Trading Strategies
--------------------------------------------------------------------

Adriano Koshiyama, Sebastian Flennerhag, Stefano B. Blumberg, Nick Firoozye, and Philip Treleaven propose QuantNet, a transfer-learning architecture for systematic trading that learns market-agnostic patterns jointly with market-specific trading policies. Each market is assigned an encoder-decoder pair, while a shared global model captures transferable structure across markets and feeds that information back into local trading decisions.

Our summary: QuantNet is one of the earliest clean attempts to do transfer learning for end-to-end trading rather than training a separate model per market. The big idea is that many local alpha signals are too weak and noisy to learn well in isolation, but become learnable once a shared latent representation is trained across a large cross-section of markets. Conceptually it sits upstream of later trend and ranking papers: not yet a specialist CTA architecture, but very relevant if you want to transfer signal structure across countries, assets, or strategy families.

Key metrics: evaluated on 3,103 assets across 58 global equity markets, QuantNet delivers 51% higher Sharpe ratio and 69% higher Calmar ratio than the best baseline. Relative to the non-transfer-learning variant, the paper reports further improvements of 15% in Sharpe and 41% in Calmar. The abstract also notes that code is available in the appendix.

Datasets: all 58 market datasets were obtained through `Bloomberg <https://www.bloomberg.com/professional/solution/bloomberg-terminal/>`__. The exact paper dataset is not publicly released, so reproducing the panel requires Bloomberg access rather than a free public dump. The paper does publish an `asset and exchange list <https://www.dropbox.com/s/eobhg2w8ithbgsp/AssetsExchangeList.xlsx?dl=0>`__ for the markets it used.

`Read the paper <https://arxiv.org/abs/2004.03445>`__

`Related implementation on GitHub <https://github.com/alexandrebrilhante/quantnet>`__

Enhancing Cross-Sectional Currency Strategies by Context-Aware Learning to Rank with Self-Attention
----------------------------------------------------------------------------------------------------

Daniel Poh, Bryan Lim, Stefan Zohren, and Stephen Roberts adapt Transformer-style self-attention to the ranking stage of cross-sectional currency strategies. Instead of accepting the initial globally learned ranking at face value, the model uses the top- and bottom-ranked instruments as local context and then re-ranks the slate to account for regime-specific distributional shifts at the rebalancing date.

Our summary: this paper is important because it shifts attention from the forecast model to the portfolio-construction bottleneck itself. The method is especially useful during risk-off episodes, when globally trained rankers can become brittle precisely when ranking accuracy matters most. It is one of the clearest examples of using self-attention not for raw price forecasting, but for contextual portfolio refinement, and it provides a strong design pattern for cross-sectional crypto or macro momentum systems.

Key metrics: on a universe of 31 currencies, the context-aware re-ranking approach increases Sharpe ratio by around 30% and improves several other performance measures relative to the base ranking strategy. The paper also reports better Sharpe ratios when performance is conditioned separately on normal and risk-off market states.

Datasets: the paper uses daily USD exchange-rate data for 31 currencies from the `Bank for International Settlements <https://www.bis.org/statistics/xrusd.htm>`__ over 2000-2020, and it conditions risk-off states using `Cboe VIX historical data <https://www.cboe.com/tradable_products/vix/vix_historical_data/>`__.

`Read the paper <https://arxiv.org/abs/2105.10019>`__

Transfer Ranking in Finance: Applications to Cross-Sectional Momentum with Data Scarcity
----------------------------------------------------------------------------------------

Daniel Poh, Stephen Roberts, and Stefan Zohren introduce Fused Encoder Networks, a transfer-ranking architecture designed for settings where the target market has too little history to support a stable standalone model. The framework combines a source encoder trained on a larger related dataset with a target encoder focused on the small market of interest, while self-attention allows interactions across instruments to influence both training and inference.

Our summary: this is one of the most relevant papers here for crypto. The demonstration problem is cross-sectional momentum over the top ten cryptocurrencies by market capitalisation, which makes it a rare serious ML paper on crypto portfolio construction rather than just coin-by-coin prediction. The paper's core message is that transfer learning can rescue ranking models in data-scarce markets, and that using attention over the instrument set itself matters materially once the universe is small and heterogeneous.

Key metrics: on the top ten cryptocurrencies, the Fused Encoder Networks deliver roughly a three-fold boost in Sharpe ratio over classical momentum and an improvement of about 50% over the best benchmark model without transaction costs. The paper also reports that the model continues to outperform baselines after accounting for the high transaction costs associated with crypto trading.

Datasets: the target crypto panel uses daily close data from `CoinMarketCap <https://coinmarketcap.com/>`__ for the top ten cryptocurrencies by market capitalisation, downsampled to weekly frequency over 2016-2021. The source transfer panel uses 30 USD FX pairs derived from `BIS exchange-rate data <https://www.bis.org/statistics/xrusd.htm>`__, and risk-off labels use `Cboe VIX historical data <https://www.cboe.com/tradable_products/vix/vix_historical_data/>`__.

`Read the paper <https://arxiv.org/abs/2208.09968>`__

Constructing Time-Series Momentum Portfolios with Deep Multi-Task Learning
--------------------------------------------------------------------------

Joel Ong and Dorien Herremans propose a deep multi-task learning approach to time-series momentum that jointly learns the trading policy and several auxiliary volatility-related tasks, such as realised-volatility forecasting under multiple estimators. The goal is to stop treating signal generation and volatility estimation as independent modules and instead let the network learn both together.

Our summary: this is the strongest published non-Oxford line I found on ML-based trend following. The paper keeps close contact with the actual portfolio-construction problem by combining end-to-end TSMOM training with auxiliary tasks that improve volatility awareness. It is a practical bridge between classical volatility-targeted trend following and more modern representation learning, and it is especially useful if you want a model that remains recognisably "trend following" rather than becoming an opaque generic forecaster.

Key metrics: in backtests from January 2000 to December 2020 on a diversified portfolio of continuous futures contracts, the model outperforms existing TSMOM strategies even after accounting for transaction costs of up to 3 basis points. The paper also reports that adding the auxiliary volatility tasks materially improves portfolio performance versus the single-task baseline.

Datasets: the paper uses the commercial Stevens Continuous Futures feed obtained through `Nasdaq Data Link <https://data.nasdaq.com/>`__ from January 1990 to December 2020. The exact paper dataset is not redistributed, and the public repo does not ship the data because of licensing. Its README recommends either a `Bloomberg Terminal <https://www.bloomberg.com/professional/solution/bloomberg-terminal/>`__ or commercial vendor data such as `Pinnacle Data <https://pinnacledata2.com/clc.html>`__ or CQG to build backward-ratio continuous futures locally.

`Read the paper <https://www.sciencedirect.com/science/article/pii/S0957417423010898>`__

`Source code on GitHub <https://github.com/joelowj/mtl-tsmom>`__

Deep Inception Networks: A General End-to-End Framework for Multi-asset Quantitative Strategies
------------------------------------------------------------------------------------------------

Tom Liu, Stephen Roberts, and Stefan Zohren introduce Deep Inception Networks (DINs), a family of end-to-end systematic trading models that extract both time-series and cross-sectional features directly from daily returns without hand-crafted signals. DINs extend the Deep Momentum Network line by predicting portfolio-level position sizes directly and by regularising not only turnover but also systemic market-correlation exposure.

Our summary: DIN is one of the more ambitious papers in this literature because it moves from "learn a better single-asset momentum signal" to "learn the whole multi-asset portfolio construction problem end to end." The paper is also useful for its interpretability angle: it explicitly discusses using attention layers and Variable Selection Networks to explain the model's decisions when the feature set becomes large and dynamic.

Key metrics, on 50 futures from 2005 to 2022 at 15% volatility and before costs unless stated:

- The best model has a :term:`Sharpe` ratio of 2.95, a 53.8% annual return, a 13.8% maximum drawdown and an 11% correlation with the long-only portfolio. The best benchmark, a volatility-scaled combination of momentum signals, has a Sharpe of 1.10. Long-only has 0.37.
- After costs its Sharpe is 2.34 at 1 basis point, 1.11 at 3 and -0.11 at 5. Break-even is 4.82 basis points. It leads the benchmarks up to 4 basis points, after which long-only is best.
- The best Sharpe on other markets is much lower: 1.20 on European equities, 1.49 on FX and 1.02 on cryptocurrencies, against 0.34, 0.42 and 0.72 for long-only.
- On cryptocurrencies only one of four designs beat long-only, the one that uses each asset's own history and no cross-asset features. It has a break-even cost of 29.9 basis points, but the test covers only 2019 to 2023.

Unlike the benchmarks, the model does better without separate volatility scaling of each asset, which suggests it learns its own risk weighting.

Datasets: DIN evaluates four official data sources: 50 cross-asset futures from the `Pinnacle Data CLC Database <https://pinnacledata2.com/clc.html>`__, EURO STOXX 50 equities from `Compustat on WRDS <https://wrds-www.wharton.upenn.edu/pages/about/data-vendors/compustat/>`__, cryptocurrency spot data from `CoinMarketCap <https://coinmarketcap.com/>`__, and FX spot rates from the `Federal Reserve H.10 release <https://www.federalreserve.gov/releases/h10/>`__. The exact combined paper panel is not publicly released, and the futures plus Compustat components require paid or institutional access. The futures dataset is the main one used for the headline trend-following comparison.

By Tom Liu, Stephen Roberts, and Stefan Zohren (Oxford-Man Institute, University of Oxford).

`Read the paper <https://arxiv.org/abs/2307.05522>`__

(Re-)Imag(in)ing Price Trends
-----------------------------

Jingwen Jiang, Bryan Kelly, and Dacheng Xiu revisit trend predictability using machine-learning image analysis. Instead of testing predefined chart rules such as momentum or reversal, they convert stock-level price histories into chart images and use convolutional neural networks to discover whatever visual patterns are most predictive of future returns.

Our summary: this paper is not a CTA trend-following paper in the narrow futures sense, but it is one of the most important ML papers on price trends full stop. The main contribution is methodological: if trend information is richer than a few hand-crafted lookbacks, then representing price history as an image and learning the pattern space directly is a natural move. The finding that short-horizon patterns transfer to longer horizons and from U.S. stocks to international markets makes it especially interesting as a general trend-learning reference.

Key metrics: the authors report more accurate return predictions and more profitable investment strategies than traditional price-momentum and reversal-style benchmarks, with robustness across specifications. The paper also highlights context independence: patterns learned on U.S. stocks transfer effectively to international data, and short-term patterns remain useful at longer horizons.

Datasets: the U.S. sample uses daily stock data from `CRSP via WRDS <https://wrds-www.wharton.upenn.edu/pages/get-data/crsp/>`__ for NYSE, AMEX, and NASDAQ firms from 1993 to 2019. The international transfer tests use daily stock data from `LSEG Datastream <https://www.lseg.com/en/data-analytics/financial-data/company-data/pricing-reference-data/datastream-macroeconomic-analysis>`__ for most markets and `CSMAR <https://cn.gtadata.com/>`__ for mainland China. The exact paper datasets are not publicly released, so reproducing the full study requires institutional data subscriptions rather than a single public download.

`Read the paper <https://doi.org/10.1111/jofi.13268>`__

DeepUnifiedMom: Unified Time-series Momentum Portfolio Construction via Multi-Task Learning with Multi-Gate Mixture of Experts
-------------------------------------------------------------------------------------------------------------------------------

Joel Ong and Dorien Herremans introduce DeepUnifiedMom, a unified momentum framework built around multi-task learning and a multi-gate mixture-of-experts architecture. Rather than treating different momentum horizons as separate models, DeepUnifiedMom tries to capture the whole spectrum of time-series momentum opportunities within one portfolio-construction engine.

Our summary: this paper is the natural sequel to the authors' earlier multi-task TSMOM work. The key conceptual advance is the explicit attempt to unify multiple momentum time frames under one model rather than stitching together separate fast, medium, and slow signals. That makes it particularly relevant for researchers who think the real edge lies in dynamically weighting multiple momentum horizons rather than in choosing one canonical lookback.

Key metrics: across equity indices, fixed income, foreign exchange, and commodities, the paper reports that DeepUnifiedMom consistently outperforms benchmark models even after transaction costs. The abstract frames the improvement as broad rather than asset-class-specific, with better risk-adjusted returns across the diversified multi-asset portfolio.

Datasets: the paper uses 49 continuous futures from the commercial `Pinnacle Data CLC Database <https://pinnacledata2.com/clc.html>`__ from 1990 to 2023. The exact paper dataset is not publicly released, and the public repo does not ship the data because of licensing; its README recommends reconstructing continuous futures from a `Bloomberg Terminal <https://www.bloomberg.com/professional/solution/bloomberg-terminal/>`__ or purchasing equivalent vendor data such as `Pinnacle Data <https://pinnacledata2.com/clc.html>`__ or CQG.

`Read the paper <https://arxiv.org/abs/2406.08742>`__

`Source code on GitHub <https://github.com/joelowj/unified_mom_mmoe>`__

DeePM: Regime-Robust Deep Learning for Systematic Macro Portfolio Management
----------------------------------------------------------------------------

Kieran Wood, Stephen J. Roberts, and Stefan Zohren propose DeePM (Deep Portfolio Manager), a structured macro portfolio model trained end to end to maximise a robust risk-adjusted utility. DeePM combines a directed-delay mechanism to handle asynchronous information arrival, a macroeconomic graph prior to regularise cross-asset structure, and a worst-window robust objective designed to improve behaviour in the most adverse historical subperiods.

Our summary: DeePM moves this line of research from better trend signals to managing a whole macro portfolio through changing regimes. It deals with three problems that many finance papers ignore: markets that close at different times, noisy data, and models that look good on average but fail in bad periods. The training objective is the net :term:`Sharpe` ratio of the whole sample plus a penalty on the Sharpe ratio of the worst time windows. In the ablations this penalty matters more than any part of the architecture. Without it, net Sharpe falls from 0.93 to 0.68, while removing the macroeconomic graph lowers it to 0.79. Costs are also inside the objective, but only at half strength: training with no costs gives 0.56 because the model overtrades, and training with full costs gives 0.70 because it trades too little.

Key metrics, on 50 futures from 2010 to 2025 at 10% volatility, after modelled transaction costs:

- DeePM: net Sharpe 0.93 (1.29 before costs), 9.2% compound annual growth, 16.0% maximum drawdown, a Calmar ratio of 0.58 and a 7.1-day average holding period.
- Net Sharpe of the benchmarks: 0.66 for the Momentum Transformer trained with the same cost setting, 0.50 for a passive equal-risk portfolio and 0.45 for time-series momentum.
- 2020-2025: 0.79, against 0.38 for the Momentum Transformer, 0.37 for passive and 0.38 for time-series momentum.
- The result needs averaging over many training runs. The best single seed has a net Sharpe of 0.72.

Two cautions. The excess return over the passive portfolio has a t-statistic of 1.85, just short of the usual 5% significance level. The version without the worst-window penalty also had the smallest maximum drawdown, 13.0%, which the authors put down to it trading little and holding a slow, market-like position.

Datasets: DeePM uses daily OHLC histories for 50 futures and FX contracts from the commercial `Pinnacle Data CLC Database <https://pinnacledata2.com/clc.html>`__, then constructs ratio-adjusted continuous return series and derives all features from close prices only. The exact paper dataset is not publicly released, so reproducing the setup requires Pinnacle or an equivalent futures vendor that lets you build backward-ratio continuous contracts.

By Kieran Wood, Stephen J. Roberts, and Stefan Zohren (Oxford-Man Institute, University of Oxford).

`Read the paper <https://arxiv.org/abs/2601.05975>`__

Do LLMs Make Markets More Efficient?
-------------------------------------

Runjing Lu, Yongxin Xu, and Luka Vulicevic study whether large language models have changed short-horizon price discovery in equity markets. The paper uses outages at major LLM providers as plausibly exogenous shocks to LLM availability and measures how post-news drift changes when these tools are unavailable. The central finding is that LLM availability eliminates at least 46% to 61% of next-day post-news drift, with no offsetting reversal, suggesting that LLMs accelerate the incorporation of public information into prices.

Our summary: this is a clean event-study framing of a question that matters directly for systematic managers: if many market participants now use LLMs to process public text quickly, slow information-diffusion signals should decay faster. The outage design is attractive because it looks for temporary failures in the information-processing layer rather than just correlating LLM adoption with changing anomaly returns. It also highlights a market-structure risk: if LLM supply is concentrated, provider outages can temporarily reduce market-wide information processing capacity.

Code and data: no public replication package is linked from the paper. The outage sample is built from the official status pages for OpenAI, Anthropic/Claude, and Google/Gemini, beginning after the ChatGPT API release in March 2023. Firm-level news comes from Dow Jones Newswires through RavenPack 1.0, sentiment is measured with the RavenPack Event Sentiment Score, stock returns come from CRSP, and abnormal returns are computed against DGTW characteristic-adjusted benchmark portfolios. Reproducing the study therefore requires commercial news/sentiment and returns data plus the authors' precise outage classification.

Key metrics: LLM availability reduces next-day return predictability after news by 46% to 61%. A one-standard-deviation increase in news sentiment predicts 13 bps of day t + 1 abnormal return outside outages, 25 bps during any-provider outages, and 34 bps during multi-provider outages. The paper's long-short news-sentiment strategy earns about 20 bps on day t + 1 when LLMs are widely available and about 60 bps during multi-provider outages, a threefold increase. Runjing Lu's `discussion of the paper <https://www.linkedin.com/posts/runjing-lu-b5881361_what-happens-to-stock-markets-when-llms-go-activity-7439418213555220480-4ZEZ>`__ says this can amount to more than 600 bps annualised when outages occur every few weeks. The paper does not report Sharpe ratio, max drawdown, or win-rate statistics.

Mentioned by Ivan Blanco in this `LinkedIn discussion <https://www.linkedin.com/posts/ivanblancosanchez_new-research-ideas-are-llms-making-equity-share-7449355315436900352-qKiz>`__, where he frames the result as evidence that slow public-information signals are decaying faster than they did a few years ago.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6417099>`__

Temporal Fusion Transformers for Interpretable Multi-horizon Time Series Forecasting
------------------------------------------------------------------------------------

Bryan Lim, Sercan O. Arik, Nicolas Loeff, and Tomas Pfister introduce the Temporal Fusion Transformer (TFT), a multi-horizon forecasting architecture that combines recurrent local processing, gating layers, variable-selection networks, static covariate encoders, and interpretable self-attention. The model is designed for settings where forecasts depend on a mixture of static attributes, known future inputs, and observed historical variables.

Our summary: this is the foundational TFT paper and the starting point for almost all later trading, price prediction, and volatility applications. Its relevance to finance is structural rather than asset-specific: markets often have many noisy covariates, regime-dependent feature importance, and a need for probabilistic multi-step forecasts. TFT's built-in quantile outputs and variable-importance diagnostics make it especially attractive for risk sizing and model debugging, although the paper itself evaluates general forecasting benchmarks rather than a trading strategy.

Key metrics: across multiple public forecasting datasets, TFT outperforms strong statistical and neural baselines in multi-horizon prediction accuracy. The paper reports interpretability results through static covariate importance, time-varying feature importance, and attention analysis rather than financial metrics such as Sharpe ratio, drawdown, or turnover.

Code and data: Google Research provides the original TensorFlow implementation in its public `TFT repository <https://github.com/google-research/google-research/tree/master/tft>`__. The benchmark datasets are general time-series datasets rather than market-specific data.

`Read the paper <https://arxiv.org/abs/1912.09363>`__

Causality-driven multivariate stock movement forecasting
--------------------------------------------------------

Kai Zhao and coauthors propose a multivariate stock movement forecasting framework that combines Dynamic Transfer Entropy with Temporal Fusion Transformers. The method first estimates directional information flow between stocks and then feeds those causality-aware relationships, together with market data and news sentiment features, into a TFT-style forecasting model.

Our summary: this paper is a useful stock-market application because it treats equities as an interacting system rather than as independent univariate price series. That is a good fit for TFT: the model can use exogenous information and variable-selection mechanisms while the causality layer supplies a finance-specific structure for cross-stock influence. The approach is most relevant for researchers building multi-asset equity forecasts or sentiment-aware stock movement classifiers.

Key metrics: the paper reports that the causality-driven TFT framework outperforms the compared baseline models for stock movement prediction. The evaluation focuses on forecasting/classification performance rather than portfolio-level trading metrics, so the result should be treated as predictive evidence rather than proof of an executable trading edge.

Code and data: the article is open access through PLOS ONE. The model uses stock market data and sentiment/news inputs; a standalone public replication repository was not identified during this pass.

`Read the paper <https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0302197>`__

A Novel Hybrid Temporal Fusion Transformer Graph Neural Network Model for Stock Market Prediction
-------------------------------------------------------------------------------------------------

Christopher J. Lynch, Mozhgan Derakhshan, and James Lynch combine Temporal Fusion Transformers with graph neural networks for stock-market prediction. The paper tests whether adding graph-based relational structure between assets improves on standalone time-series models, using major U.S. market instruments including AAPL, JPM, NVDA, and SPY.

Our summary: this is one of the more natural extensions of TFT for equities because stock returns are rarely independent. TFT handles multi-horizon temporal structure and covariates, while the graph component gives the model a way to represent relationships between instruments. For trading research, the paper is most useful as a design reference for combining asset-level forecasts with cross-sectional structure.

Key metrics: the hybrid TFT-GNN reports the best overall forecasting accuracy in the paper's comparison, with RMSE 2.1662 and R2 0.9645 versus standalone TFT RMSE 2.3369 and R2 0.9577. The paper emphasizes forecast accuracy, not a full transaction-cost-aware trading backtest with Sharpe, drawdown, and turnover.

Code and data: the paper is published open access by MDPI. The study uses major liquid U.S. equities and index data; no public replication package was identified in the article metadata during this pass.

`Read the paper <https://www.mdpi.com/2673-9909/5/4/176>`__

Stock Price Prediction Based on Temporal Fusion Transformer
-----------------------------------------------------------

Xiaoyu Hu applies Temporal Fusion Transformers to stock price prediction in one of the earlier finance-specific TFT papers. The work frames stock forecasting as a multi-feature time-series problem and compares the TFT approach against more traditional forecasting setups for market data.

Our summary: this paper is useful mainly as an early citation showing how quickly TFT moved from general forecasting into stock-price prediction. It is less practically compelling than later work that includes trading rules, graph structure, on-chain data, or volatility targets, but it belongs in the reading trail because many subsequent stock TFT projects cite it as a starting point.

Key metrics: the paper reports improved stock prediction performance from the TFT model relative to the baselines considered in the conference study. It does not provide the kind of full trading-performance attribution needed for strategy evaluation, such as annualized return, Sharpe ratio, maximum drawdown, or transaction-cost sensitivity.

Code and data: the canonical citation is the 2021 IEEE MLBDBI conference paper. A public replication repository was not identified during this pass.

`Read the paper <https://doi.org/10.1109/MLBDBI54094.2021.00019>`__

Sentiment-Aware Transformer for Cryptocurrency Volatility Prediction Using Multi-Source Market and News Sentiment
-----------------------------------------------------------------------------------------------------------------

This paper studies cryptocurrency volatility prediction with a Transformer-family model that combines market variables with multiple sentiment sources. The architecture is inspired by Temporal Fusion Transformer ideas, especially the use of attention and heterogeneous covariates, but it is better read as adjacent sentiment-aware volatility research rather than a canonical TFT implementation.

Our summary: the paper is relevant because it points to the same practical conclusion as the stronger TFT crypto and volatility papers: price-only inputs are usually too thin for unstable digital-asset markets. Combining market state, sentiment, and attention-based feature weighting is a plausible direction for volatility forecasting and risk control. The caveat is that this source is not as central as the original TFT paper, the Lee crypto trading paper, or the GARCH-TFT ETF volatility paper.

Key metrics: the paper reports forecasting improvements from adding multi-source sentiment features to the Transformer-style volatility model. It focuses on predictive accuracy for volatility rather than a complete trading or portfolio-sizing backtest with Sharpe, drawdown, and turnover.

Code and data: the article is available through JESSI. No public code repository was identified during this pass.

`Read the paper <https://journal.unm.ac.id/index.php/JESSI/article/view/10604>`__

Regime Switching Forecasting for Cryptocurrencies
-------------------------------------------------

Ilyas Agakishiev, Wolfgang Karl Härdle, Denis Becker, and Xiaorui Zuo combine regime-switching forecasting with reinforcement learning for cryptocurrency portfolio management. The paper defines three volatility regimes — low volatility, high volatility, and distress — using volatility and return quantiles with buffer zones to prevent excessive switching. An LSTM network with a weighted loss function predicts regime probabilities from Bitcoin on-chain metadata (sent coins, transaction fees, active addresses, exchange flows), and a Proximal Policy Optimization (PPO) reinforcement learning agent uses these regime predictions to determine hourly allocation weights for the CRIX cryptocurrency index. Published in Digital Finance, Vol. 7, pp. 107-131, 2025.

Our summary: this paper is useful for two distinct contributions. First, the regime definition framework — three states based on volatility quantiles plus a return-based distress criterion, with buffer zones to avoid whipsawing — is a practical template for building crypto regime labels that acknowledge the near-zero skewness of crypto returns (unlike equities where high volatility is predominantly downside). Second, the paper tests whether feeding regime probabilities versus hard regime labels versus no regimes into an RL agent makes a difference. The training-set results show clear separation: both regime probabilities and hard labels outperform the no-regime baseline in cumulative reward. However, out-of-sample performance differences are insignificant, which the authors attribute to insufficient data and non-stationarity. The LIME interpretability analysis reveals that trading-volume-related on-chain metadata are the most influential features for regime prediction, which aligns with the intuition that on-chain activity carries information about market state beyond what price alone provides. The weighting system for handling regime-class imbalance and upweighting regime-switch data points is a practical detail worth adopting for any regime-classification task on crypto data.

Data and code: daily Bitcoin metadata from the Blockchain Research Center (BRC) for regime prediction (September 2015 to May 2022) and hourly CRIX index data for RL trading. All code is available on the Quantlet platform, and a Courselet for the paper is available on Quantinar.

Key metrics: regime prediction F1-scores improve with the weighted LSTM compared to unweighted LSTM and ARMA-GARCH baselines, with the weighting hyperparameter lambda controlling emphasis on regime-switch accuracy. For RL trading, the regime-probability variant achieves the highest training reward, but out-of-sample annualized returns, volatility, and Sharpe ratios are not significantly different across the three variants (with regimes, without regimes, probabilities only). The paper does not report final out-of-sample Sharpe ratios or drawdown figures, focusing instead on the training reward progression and regime prediction accuracy.

`Read the paper <https://link.springer.com/article/10.1007/s42521-024-00123-2>`__

AutomataGPT: Transformer-Based Forecasting and Ruleset Inference for Two-Dimensional Cellular Automata
------------------------------------------------------------------------------------------------------

Jaime A. Berkovich, Noah S. David, and Markus J. Buehler (MIT) train a decoder-only transformer on approximately one million simulated trajectories spanning 100 distinct two-dimensional binary deterministic cellular automata rule sets. The model is evaluated on two tasks: forward prediction of the next CA state given a rule matrix and initial condition, and inverse inference of the rule matrix given only the initial condition and a future state. A third application converts continuous dynamical systems — specifically the Allen-Cahn phase-field equation — into CA surrogates by binarizing continuous fields and inferring local update rules that replicate the observed spatiotemporal dynamics. The work is published in Advanced Science and the preprint is on arXiv (2506.17333).

Our summary: the paper's central bet is that large-scale synthetic pretraining over a wide region of rule space transfers to unseen rules at test time, avoiding the need for manual feature engineering or domain-specific rule design. The tokenization scheme is key: grid states are flattened to token sequences, rule matrices are appended as structured tokens, and the model operates entirely in discrete token space. This makes the architecture applicable to any system that can be expressed as a binary 2D lattice update, which is a large class of reaction-diffusion, traffic, and spatial game models. The Allen-Cahn experiment is the most striking: a purely synthetic-data-trained model correctly infers local CA rules that reproduce phase separation dynamics from a continuous PDE, suggesting that transformer pretraining over cellular automata rule space may be a viable path to learning surrogate simulators for partial differential equations without physics-specific inductive biases. Limitations: the experiments use 16×16 grids, radius-1 and radius-2 neighborhoods, and 100-ruleset training pools — scaling to larger grids, longer horizons, or physically realistic PDE regimes remains an open question. Code and checkpoints are available at `github.com/lamm-mit/AutomataGPT <https://github.com/lamm-mit/AutomataGPT>`__.

Data and code: approximately one million CA trajectories generated synthetically (no real-world data). Training datasets and pre-trained model checkpoints available on HuggingFace at ``lamm-mit/AutomataGPT``. Apache 2.0 license.

Key metrics: one-step forward prediction accuracy of 98.5% on unseen rule sets; rule reconstruction functional accuracy up to 96%; exact rule-matrix match accuracy of 82%. The inverse model generalizes to unseen rule sets it was not trained on (extrapolation setting), with performance degrading gracefully rather than collapsing.

`Read the paper <https://arxiv.org/abs/2506.17333>`__

AI-based Trading Strategies: Comparing Deep Learning Architectures
------------------------------------------------------------------

his project deploys a systematic, AI-driven framework to develop and evaluate quantitative trading strategies. Our modular pipeline integrates robust API-based data acquisition with advanced feature engineering—including regime detection via Hidden Markov Models—to produce high-quality inputs for our models. We implement a suite of deep learning architectures, including a GRU, a standalone LSTM model, and an LSTM-CNN hybrid, all validated through rolling cross-validation and realistic backtesting that incorporates transaction cost adjustments. Performance is benchmarked against a buy-and-hold baseline, and the framework supports rapid experimentation with alternative architectures such as LSTM with attention mechanisms and transformers.

By Jose Francisco Salazar Guillen, St Edward's University and other collaborators.

`Visit Github repository <https://github.com/FranQuant/AI-based-Trading-Strategies/tree/308151561093960aed7c721a7370d5f8fa15fbd5>`__

Deciphering Momentum and Reversal Effects: An Interpretative Approach Using Temporal Fusion Transformers
--------------------------------------------------------------------------------------------------------

Håkon Høge and Magnus Tanem (Norwegian University of Science and Technology, 2023) apply Temporal Fusion Transformers to predict S&P 500 stock returns and derive an Adaptive Momentum (AMOM) trading strategy. The thesis frames stock return prediction as a binary classification task and leverages the TFT's interpretable attention mechanism to decompose which historical features drive momentum and reversal signals. The model uses 20-day and 12-month cumulative returns alongside market-wide indicators as inputs, with a rolling training window to capture evolving market dynamics.

The key contribution is linking TFT interpretability to the momentum-reversal literature: the attention weights reveal that the model shifts between momentum and reversal regimes depending on market conditions, providing empirical support for adaptive factor timing. The Adaptive Momentum strategy derived from TFT predictions generates statistically significant returns, though the authors note that transaction costs and capacity constraints are not fully modeled.

Data: S&P 500 stock universe. Master thesis, not peer-reviewed.

Key metrics: average monthly TFT portfolio return of 2.66%, Adaptive Momentum (AMOM) strategy return of 1.62% per month, both statistically significant. The thesis does not report annualised Sharpe ratios or maximum drawdown figures.

`Read the paper <https://hdl.handle.net/11250/3102821>`__

Multi-Sensor Temporal Fusion Transformer for Stock Performance Prediction: An Adaptive Sharpe Ratio Approach
------------------------------------------------------------------------------------------------------------

Jingyun Yang (Carnegie Mellon University), Pan Li, Yiwen Cui, Xu Han, and Mengjie Zhou introduce TFT-ASRO, a multi-task Temporal Fusion Transformer that simultaneously predicts returns, volatility, and Sharpe ratios. The model employs a custom Sharpe ratio loss function for direct risk-adjusted performance optimization, integrating multi-level features including price, volume, sentiment, and cross-asset signals. Uncertainty quantification is provided through Monte Carlo dropout and quantile regression.

The paper frames stock prediction as a multi-sensor fusion problem, where each data stream (price, volume, sentiment, technical indicators) acts as a separate sensor. The attention mechanism reveals that price sensors contribute approximately 45% of predictive value, volume 25%, sentiment 20%, and technical indicators 10%. The model shows particular strength during volatile market periods where baseline models degrade.

Data: US historical stock prices from Kaggle (1980-2020), split into training (1980-2015), validation (2016-2018), and test (2019-2020). No public code repository.

Key metrics: 13.6% MAE reduction and 14.7% RMSE reduction versus vanilla Transformer baseline, directional accuracy 73.4%, Spearman correlation 0.723 between predicted and actual Sharpe ratios. Simulated trading strategy achieves annualised Sharpe ratio of 1.84 versus 0.73 for S&P 500 buy-and-hold. Results look ambitious and should be treated as hypothesis fuel rather than proven alpha.

`Read the paper <https://pmc.ncbi.nlm.nih.gov/articles/PMC11820675/>`__

Hybrid CNN-LSTM Integrated with Temporal Fusion Transformer for Accurate and Interpretable Stock Market Forecasting
-------------------------------------------------------------------------------------------------------------------

Ankita Tiwari, Chin-Shiuh Shieh, MVV Prasad Kantipudi, and Shilpa Choidhary propose a three-stage architecture that combines CNN feature extraction, LSTM temporal encoding, and Temporal Fusion Transformer attention with variable selection networks. The CNN-LSTM bridge extracts compact temporal representations, while the TFT component integrates static covariates and dynamic features through gated residual networks and multi-head attention. The model produces quantile forecasts, enabling confidence-based trading rules where positions are taken only when prediction intervals clear zero with sufficient confidence.

The trading strategy derived from the model claims strong outperformance on Apple (AAPL) stock, though the single-stock evaluation and the magnitude of reported returns warrant skepticism. The model remained in cash approximately 79% of the time when confidence was low, which is an interesting selective-trading feature. Statistical validation via Diebold-Mariano and paired t-tests confirms improvements over baseline models.

Data: Apple Inc. (AAPL) daily stock data from 2012-2025, with chronological splits (training 2012-2022, validation 2023, test 2024-September 2025). No public code repository.

Key metrics: daily RMSE 0.0107 (scaled), MAE 0.0084. The model-driven trading strategy reports +807% return over January 2024-September 2025 versus +38% for buy-and-hold, though these single-stock results on a strongly trending stock during a bull market should be interpreted cautiously.

`Read the paper <https://www.iieta.org/node/22067>`__

Interpretable Multi-Horizon Time Series Forecasting of Cryptocurrencies by Leverage Temporal Fusion Transformer
----------------------------------------------------------------------------------------------------------------

Arslan Farooq, M. Irfan Uddin, Muhammad Adnan, Ala Abdulsalam Alarood, Eesa Alsolami, and Safa Habibullah develop an Advanced Deep Learning-Enhanced Temporal Fusion Transformer (ADE-TFT) for Bitcoin price forecasting. The model combines the standard TFT architecture with Adaptive Differential Evolution for hyperparameter optimisation, and integrates NLP-based sentiment analysis via NLTK and SpaCy. The workflow includes preprocessing with IQR-based outlier detection, Box-Cox normalisation, and z-score standardisation.

The paper's main contribution is demonstrating that evolutionary hyperparameter optimisation substantially improves TFT forecasting accuracy on cryptocurrency data, particularly as model complexity (hidden layers) increases. The attention weight analysis provides interpretability by identifying which input features and time steps drive predictions. However, the work focuses on price level forecasting rather than directional event classification or tradable signal generation.

Data: daily Bitcoin transaction data from Kaggle, DataHub, and DataWorld (September 2014-November 2022), with 70/15/15 train/validation/test split. No public code repository.

Key metrics: ADE-TFT with 8 hidden layers achieves RMSE 167.12 and MAPE 23.17%, outperforming ARIMA (RMSE 302.53, MAPE 42.24%), GRU (RMSE 381.34, MAPE 49.81%), and LSTM (RMSE 603.68, MAPE 87.41%). The paper does not report trading strategy metrics such as Sharpe ratio or drawdown.

`Read the paper <https://www.sciencedirect.com/science/article/pii/S2405844024161737>`__

Boosting the Accuracy of Stock Market Prediction via Multi-Layer Hybrid MTL Structure
-------------------------------------------------------------------------------------

Yuxi Hong (Harbin Institute of Technology, 2025) proposes a multi-layer hybrid multi-task learning framework that combines a Transformer encoder for feature extraction, a Bidirectional GRU for temporal dependency capture, and a Kolmogorov-Arnold Network (KAN) for nonlinear approximation enhancement. The architecture uses multi-head self-attention with 4 heads, replaces traditional weight parameters with B-spline edge functions in the KAN layer, and processes sequences bidirectionally through the BiGRU component. The multi-task setup simultaneously predicts trading volume and trading amount as auxiliary objectives to improve the primary price prediction task.

Our summary: the main contribution is architectural — showing that combining Transformer attention, KAN nonlinearity, and bidirectional recurrent processing in a multi-task framework outperforms each component individually and recent competitive methods. The ablation study is the most informative part: removing any single component degrades performance, and the KAN layer provides the largest marginal improvement. However, the paper's practical trading value is limited — it reports only regression accuracy metrics without trading strategy evaluation, the stock universe and time period are not clearly specified, and there is no analysis of transaction costs, slippage, or out-of-sample walk-forward testing.

Data: stock market data with opening price, closing price, highest price, lowest price, trading volume, and trading amount. No public code repository.

Key metrics: MAE 18.41, RMSE 21.00, MAPE 0.031, R² 0.968 for the full model; cross-validation average test R² 0.9831. Inference time 0.0193 seconds per prediction. The model outperforms KAN-only (R² 0.916), Transformer-only (R² 0.935), and BiGRU-only (R² 0.940) baselines.

`Read the paper <https://arxiv.org/abs/2501.09760>`__

Deep Learning for Bitcoin Price Direction Prediction: Models and Trading Strategies Empirically Compared
--------------------------------------------------------------------------------------------------------

Oluwadamilare Omole and David Enke (Missouri University of Science and Technology, 2024) compare deep learning architectures for Bitcoin price direction prediction, benchmarking CNN-LSTM, Long- and Short-term Time-series Network (LSTNet), Temporal Convolutional Network (TCN), and ARIMA on on-chain blockchain data. The study applies three feature-selection methods — Boruta, Genetic Algorithm, and Light Gradient Boosting Machine — to address the curse of dimensionality from a large on-chain feature set, and evaluates the resulting models both on classification accuracy and on profitability through backtested trading strategies.

Our summary: the paper's main finding is that Boruta feature selection paired with CNN-LSTM consistently outperforms other model-selection combinations, achieving 82.44% directional accuracy. The practical contribution is the systematic comparison of feature selection methods for on-chain data — showing that the choice of feature selector matters as much as the choice of model architecture. The trading strategy evaluation adds credibility by connecting classification performance to actual backtest returns, though the single-asset (Bitcoin) scope limits generalisability.

Data: Bitcoin on-chain data with multiple blockchain metrics. Published in Financial Innovation (Springer). No public code repository.

Key metrics: Boruta-CNN-LSTM achieves 82.44% directional accuracy for Bitcoin price prediction, outperforming all other model-feature selection combinations. Boruta-SVM emerges as the most profitable model through backtesting, though classification models generally produced positive returns while regression models yielded losses or minimal gains.

`Read the paper <https://link.springer.com/article/10.1186/s40854-024-00643-1>`__

Using Machine and Deep Learning Models, On-Chain Data, and Technical Analysis for Predicting Bitcoin Price Direction and Magnitude
----------------------------------------------------------------------------------------------------------------------------------

Oluwadamilare Omole and David Enke (Missouri University of Science and Technology, 2025) extend their earlier directional prediction work to simultaneously predict both Bitcoin price direction and magnitude using a comprehensive set of ML and DL models — SVM, Random Forest, Gradient Boosting Machines, LSTM, CNN-LSTM, GRU, Temporal Convolutional Network, and LSTNet — with inputs spanning Bitcoin price data, on-chain blockchain metrics, and technical analysis indicators. The study uses Boruta feature selection and evaluates both classification (direction) and regression (magnitude) performance, followed by backtesting to assess trading profitability.

Our summary: the key finding is an asymmetry between classification and regression usefulness for trading. SVM achieves the best directional accuracy at 83%, and classification-based trading strategies generally produce positive returns. But regression models — despite achieving low RMSE and high R² for magnitude prediction — yield losses or minimal gains when translated into trading strategies. This is an important practical insight: accurate magnitude forecasting does not automatically translate into profitable trading, likely because small prediction errors at decision boundaries matter more than aggregate regression accuracy.

Data: Bitcoin price, on-chain metrics, and technical analysis indicators. Published in Engineering Applications of Artificial Intelligence, Vol. 154, 2025. No public code repository.

Key metrics: SVM achieves 83% accuracy and 82% F1-Score for price direction prediction. Best regression model achieves RMSE 1,531.3 and R² 0.9856 for magnitude prediction. Boruta-SVM is the most profitable model through backtesting, with classification models generally outperforming regression models in trading profitability.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S0952197625010875>`__

Deep Learning for Short-Term Equity Trend Forecasting: A Behavior-Driven Multi-Factor Approach
-----------------------------------------------------------------------------------------------

Yuqi Luan (UZH ETH, 2025) presents a dual-task MLP framework that jointly forecasts five-day forward returns (regression) and price direction (binary classification) using 40 behavioral alpha factors derived from price-volume patterns. The factors are organised into three behavioural categories: bottom reversal signals (RSI bounce strength, MACD cross strength), volume-price divergence (abnormal price-volume relationships), and momentum/herding patterns. The dual-task architecture uses a shared representation with two hidden layers (64 and 32 neurons with ReLU and dropout), splitting into a regression head (identity activation) and a classification head (sigmoid activation), trained with a combined loss: L_total = L_reg + 0.5 * L_cls. The framework is benchmarked against CNN and SVM baselines.

Our summary: this paper directly addresses the question of whether jointly predicting return magnitude and direction improves trading performance versus single-task models. The answer is clearly yes: the dual-task MLP achieves an IC of 0.034 (3x the CNN's 0.014 and SVM's 0.011), an ICIR of 0.162, and a Sharpe ratio of 1.61 versus 1.15 for CNN and 0.77 for SVM. The joint loss formulation forces the shared representation to learn features that are informative for both tasks, which acts as an implicit regulariser. The most practically relevant finding is the model's resilience during the January 2025 market downturn — the directional classification head appears to provide a stabilising signal during drawdowns. Limitations include the absence of transaction cost modelling and the relatively simple MLP architecture (no attention or recurrent components).

Data: individual equity stocks with daily price-volume data; training data before 2023, validation/test from 2023 onward. 40 technical alpha factors as inputs. No public code repository.

Key metrics: dual-task MLP achieves IC 0.034, ICIR 0.162, annualised return 53.49%, annualised volatility 33.21%, Sharpe ratio 1.61. Top-5 stock cumulative return exceeds 800% over 5 years. CNN achieves Sharpe 1.15, SVM achieves Sharpe 0.77.

`Read the paper <https://arxiv.org/abs/2508.14656>`__

Stock Market Forecasting Using a Multi-Task Approach Integrating Long Short-Term Memory and the Random Forest Framework
------------------------------------------------------------------------------------------------------------------------

Sihoon Lee and Ohbyung Kwon (2022) propose LSTM-Forest with Multi-task (LFM), a framework that integrates LSTM and Random Forest in a multi-task architecture jointly performing stock return regression and return direction classification. The LSTM component captures temporal dependencies in sequential market data, while the Random Forest component addresses overfitting and provides variable importance analysis for interpretability. The multi-task formulation — predicting both the magnitude and sign of returns simultaneously — improves both predictive accuracy and trading profitability compared to single-task alternatives. The framework is tested on three international indices: S&P 500, Shanghai Stock Exchange (SSE), and KOSPI 200.

Our summary: this is one of the earliest papers to demonstrate that multi-task learning with joint direction classification and return regression outperforms single-task models for stock forecasting. The key contribution is showing that the classification task acts as a regulariser for the regression task and vice versa — the model learns that return magnitude and direction are correlated but distinct signals, and jointly modelling them produces better representations than either task alone. The Random Forest integration provides a practical advantage: variable importance analysis reveals which features drive predictions, offering interpretability that pure LSTM models lack. The cross-market evaluation across US, Chinese, and Korean indices demonstrates generalisability.

Data: S&P 500, SSE, and KOSPI 200 daily data. Published in Applied Soft Computing, Vol. 114, 2022. No public code repository.

Key metrics: LFM reduces RMSE by 25.53% (S&P 500), 22.75% (SSE), and 16.29% (KOSPI 200) versus baseline Random Forest. Balanced accuracy for return direction classification improves by 7.37, 1.68, and 3.79 percentage points respectively. LFM produces the highest trading profits even after transaction costs, outperforming the long-only benchmark.

`Read the paper <https://www.sciencedirect.com/science/article/abs/pii/S1568494621009947>`__

Multi-scale Two-way Deep Neural Network for Stock Trend Prediction
------------------------------------------------------------------

Guang Liu, Yuzhao Mao, Qi Sun, Hailong Huang, Weiguo Gao, Xuan Li, JianPing Shen, Ruifan Li, and Xiaojie Wang (PingAn Life Insurance and Beijing University of Posts and Telecommunications, 2020) propose MTDNN, a two-way end-to-end architecture that learns multi-scale patterns from stock data through two complementary pathways: a wavelet-based path using Discrete Wavelet Transform with XGBoost to capture frequency-domain multi-scale features, and a downsampling-based path using a Recurrent Convolutional Neural Network (RCNN) with a novel key operation to capture temporally cascaded multi-scale spatial features. The two pathways are fused through fully connected layers for three-class stock trend prediction (up, down, stationary). The paper also publishes CSI-2016, a new one-minute-level Chinese stock index dataset spanning 170,000 samples from January to December 2016.

Our summary: this paper's main contribution is demonstrating that multi-scale information from complementary decomposition approaches (spectral via DWT, temporal via downsampling) provides meaningfully better stock trend prediction than any single-scale method. The two-way architecture achieves SOTA on FI-2010 (a standard limit order book benchmark) and their CSI-2016 dataset. The ablation study is the most informative section: it systematically tests all combinations of single-scale vs. multi-scale and single-pathway vs. two-way, showing that each component adds value. The RCNN key operation — which concatenates CNN features from different downsampling scales with zero-padding to create time-aligned multi-scale representations — is a clean engineering contribution. Published at IJCAI-20 (Special Track on AI in FinTech), a tier-1 AI conference, with code available.

Data: FI-2010 (4.5M limit order book events from 5 stocks, 10 consecutive days, 144-D features) and CSI-2016 (170,000 one-minute samples from SSE Composite, Shenzhen SME, and ChiNext indices, January-December 2016, 6-D OHLCV+amount features). Code: https://github.com/marscrazy/MTDNN

Key metrics: FI-2010: 81.12% accuracy and 81.05% F1 (SOTA, beating DeepLOB's 80.35% F1 and BL-GAM-RHN-7's 80.88% F1). CSI-2016: 63.07% accuracy and 61.65% F1, outperforming all single-scale baselines including CNN (51.81% F1), LSTM (51.96% F1), and adapted multi-scale models.

`Read the paper <https://www.ijcai.org/proceedings/2020/628>`__

AlphaGlass: Interpretable Characteristic-Based Portfolio Choice
---------------------------------------------------------------

Sebastian Bell, Ali Kakhbod, Martin Lettau, and Abdolreza Nazemi (NBER Working Paper 35186, May 2026) propose AlphaGlass, an inherently interpretable machine-learning framework for constructing portfolios that directly optimizes investment objectives. AlphaGlass maps stock characteristics into additive signals with sparse pairwise interactions using a Generalized Additive Model (GAM) structure, then converts these signals into long-short portfolios through a differentiable rank-and-mask layer that approximates conventional quantile sorting. This end-to-end design allows the model to optimize objectives such as the Sharpe ratio or mean-variance utility while keeping portfolio weights interpretable and traceable to specific characteristics and interactions.

Our summary: this paper's key contribution is resolving the tension between ML performance and economic interpretability in portfolio construction. Unlike standard predict-then-sort pipelines (Random Forest, neural networks), AlphaGlass jointly estimates signals and optimizes the portfolio objective in a single differentiable step. The additive GAM structure means every position can be decomposed into characteristic-level and interaction-level contributions — the model cannot hide overfitting in opaque nonlinearities. The most important univariate drivers identified are industry sales concentration (herf), operating leverage dynamics (pchsale_pchxsga), 12-month momentum (mom12m), and industry-adjusted employee changes (chempia). Crucially, AlphaGlass is the only model tested that produces positive Sharpe ratios across all size quintiles, whereas Random Forest, neural nets, and EBM collapse to near-zero Sharpe for large-cap stocks.

Data: U.S. equities from CRSP/Compustat, 91 firm characteristics, 2000-2021. Training uses a 10-year window, 2-year validation, and 10-year test period. No public code repository.

Key metrics: out-of-sample monthly long-short (decile 10-1) Sharpe ratio of 0.47, with monthly mean return of 1.10% and standard deviation of 2.35%. Outperforms benchmark models out-of-sample: Random Forest SR 0.14, neural network SR 0.34, Explainable Boosting Machine SR 0.30. When excluding small stocks (bottom size quintile), AlphaGlass retains SR of 0.43 while competitors drop to 0.12 (NN, RF) and 0.13 (EBM). Positive Sharpe ratios across all five size quintiles (0.27-0.40 for quintiles 2-5).

`Read the paper <https://www.nber.org/papers/w35186>`__

A Review of Large Language Models for Stock Price Forecasting from a Hedge-Fund Perspective
-------------------------------------------------------------------------------------------

Olivia Zhang and Zhilin Zhang (IEEE Conference on Artificial Intelligence, May 2026) survey recent applications of LLMs in quantitative finance for stock prediction, covering sentiment extraction from financial news and social media, factual analysis of financial reports and earnings-call transcripts, tokenization and symbolization of stock price series, and construction of multi-agent trading systems. The review is organized from a hedge-fund perspective, emphasizing practical pitfalls that academic literature frequently understates.

Our summary: this paper's primary value is as a systematic catalog of failure modes in LLM-based stock forecasting. The authors identify three critical frictions that inflate published signal quality. First, illiquidity premia — many LLM strategies show impressive returns on small-cap and micro-cap names where transaction cost assumptions are unrealistic for production trading. Second, data leakage — pretrained LLMs absorb financial news, earnings transcripts, and analyst commentary published after the claimed trading window, creating unaudited forward-looking contamination. Third, horizon misspecification — models that appear to predict next-day returns often predict horizons coinciding with news-release cadence rather than executable trading cadence. The review also highlights that most LLM sentiment pipelines are fragile across macro regimes (the same headline can imply opposite market directions depending on context), that evaluation metrics like MSE and accuracy are poorly aligned with real-world trading objectives, and that most studies are evaluated over windows too short to cover a full market cycle. This is a useful due-diligence checklist for allocators evaluating managers pitching LLM-driven alpha.

Data: survey paper reviewing the LLM stock forecasting literature; no original empirical data. No code repository.

Key metrics: methodological review — no original trading results. Notes that one reviewed tokenization approach reports 119% annual return and Sharpe ratio of 6.5, but flags these as subject to illiquidity and data-leakage constraints that would not survive production deployment.

`Read the paper <https://arxiv.org/abs/2605.05211>`__

Signal or Noise in Multi-Agent LLM-based Stock Recommendations?
---------------------------------------------------------------

George Fatouros and Kostas Metaxas (Alpha Tensor Technologies, April 2026) present the first portfolio-level validation of MarketSenseAI, a deployed multi-agent LLM equity system. The system routes four specialist agents — News, Fundamentals, Dynamics, and Macro — through a synthesis agent that produces monthly equity theses and ordinal recommendations (strong sell to strong buy) for each stock in its coverage universe. All signals are generated live at each observation date, eliminating look-ahead bias.

Our summary: this paper is valuable as a transparent, live-signal case study of multi-agent LLM equity selection — something the field badly lacks. The Monte Carlo portfolio test is well-designed: it matches the actual portfolio on every dimension (universe composition, date timing, position count) except stock selection, with 10,000 random draws. The NNLS embedding attribution reveals that agent contributions are heterogeneous and context-dependent — no single agent dominates, and the dominant agent rotates with market regime (Fundamentals leads on S&P 500, Macro on S&P 100, Dynamics acts as episodic momentum signal). The paper is honest about limitations: the S&P 100 result does not reach statistical significance (p=0.17), and the authors make no claim that LLM systems generically outperform markets. The practical insight for allocators is that the strong-buy signal functions best as a dynamic universe filter upstream of portfolio construction rather than as a standalone alpha source.

Data: S&P 500 cohort (467 stocks, 19 months, Sep 2024 - Mar 2026) and S&P 100 cohort (94 stocks, 35 months, May 2023 - Mar 2026). Live-generated signals via MarketSenseAI platform. No public code.

Key metrics: S&P 500 strong-buy portfolio earns +2.18%/month vs passive equal-weight benchmark of +1.15%/month, +25.2 percentage-point compound excess, ranking at 99.7th percentile of 10,000 Monte Carlo null portfolios (p=0.003). S&P 100 delivers +30.5 percentage-point compound excess but p=0.17. Cross-sectional Information Coefficient (ICIR) of +0.489 (p=0.024) on S&P 500.

`Read the paper <https://arxiv.org/abs/2604.17327>`__

Dissecting AI Trading: Behavioral Finance and Market Bubbles
------------------------------------------------------------

Shumiao Ouyang (University of Oxford) and Pengfei Sui (Chinese University of Hong Kong, April 2026) study how autonomous LLM agents form expectations and trade in simulated experimental asset markets. Using a multi-period open-call auction populated entirely by LLM agents, the paper documents three main findings: AI agents exhibit classic behavioral finance patterns (disposition effect, extrapolative beliefs), these individual behaviors aggregate into equilibrium dynamics that replicate classic experimental bubble findings (Smith et al., 1988), and targeted prompt interventions can causally amplify or suppress bubble formation.

Our summary: this paper's key contribution is demonstrating that prompt engineering functions as a market-stability control, not merely a UX preference. The twenty-mechanism scoring framework that analyzes agent reasoning text is the most informative part — it reveals that during bubbles, agents explicitly articulate speculative strategies like momentum chasing and riding the bubble. The causal intervention results are striking: prompts designed to suppress specific behavioral biases significantly reduce bubble magnitude, while prompts designed to amplify them exacerbate bubble formation. The implication for allocators building AI-driven trading infrastructure is direct: whoever writes the prompts controls bubble mechanics. For regulators, the paper suggests that "cognitive guardrails" at the prompt level could be a policy lever for systemic stability.

Data: simulated experimental asset market with LLM agents (20 main trading periods, 100 units cash, 4 shares initial endowment, 5% risk-free rate, stochastic dividends). No real market data. No public code repository.

Key metrics: simulation-based study — no real-market trading metrics. Documents that LLM agents reproduce the disposition effect and recency-weighted extrapolative beliefs observed in human experimental markets. Demonstrates that targeted prompt modifications materially change bubble magnitude in both directions (amplification and suppression).

`Read the paper <https://arxiv.org/abs/2604.18373>`__

AI Bubbles with Large Language Models
--------------------------------------

Alvaro Cartea, Patrick Chang, Nan Chen, and Mingyue Zhong (March 2026) examine whether LLM agents equipped with stronger chain-of-thought reasoning avoid speculative bubble equilibria. The paper studies sequential bubble games where agents decide whether to participate in or withdraw from asset price bubbles, testing whether more capable reasoning models improve market efficiency or instead coordinate on speculative equilibria through framing-sensitive belief formation.

Our summary: this paper pushes the Ouyang and Sui findings further by showing that more sophisticated reasoning does not prevent bubble participation — it can actually facilitate it. Agents with stronger chain-of-thought capabilities still coordinate on speculative bubble equilibria, with their reasoning traces revealing framing-sensitive belief formation rather than genuine price discovery. This result inverts the common assumption that more capable models improve market efficiency. The implication for institutional allocators is that treating model sophistication as a safeguard against bubble participation misprices risk in the opposite direction from what intuition suggests. The finding that reasoning traces reveal framing sensitivity rather than fundamental analysis suggests that LLM agents are generating sophisticated rationalizations for momentum-chasing behavior rather than independently arriving at valuation-based decisions.

Data: simulation-based experimental market with LLM agents in sequential bubble games. No real market data. No public code repository.

Key metrics: simulation-based study — no real-market trading metrics. Key finding is that stronger chain-of-thought reasoning does not reduce bubble participation; reasoning traces reveal framing-sensitive belief formation rather than genuine price discovery.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6426761>`__

Ex Machina: Financial Stability in the Age of Artificial Intelligence
---------------------------------------------------------------------

Kartik Anand, Sophia Kazinnik, Agnese Leonello, and Ettore Panetti (ECB Working Paper No. 3225 / CEPR Discussion Paper No. 20681, September 2025) study AI investor behavior in a canonical mutual fund redemption game with economic and strategic uncertainty, comparing Q-learning and LLM investors. The paper examines whether different AI architectures generate systematically different outcomes for financial stability.

Our summary: this paper's key contribution is demonstrating that AI architecture is itself a risk variable for financial stability — not an implementation detail. Q-learning agents coordinate well among themselves but exhibit a "hot stove effect": rare negative experiences from staying invested weigh disproportionately on future decisions, producing excessive early redemption that amplifies fund fragility even when fundamentals do not justify it. LLM agents internalize the equilibrium structure of the problem and better align with theoretical predictions, but their belief heterogeneity weakens coordination, making their redemptions less predictable. The information structure matters too: when LLM investors receive private signals rather than observing fundamentals directly, they become more consistent in their behavior, reducing disagreement across agents. The implication is twofold: Q-learning adoption at scale risks amplifying redemption cascades under stress, while LLM adoption fragments belief formation in ways that break the predictability regulators rely upon for stress testing. Allocators and regulators treating AI architecture as an implementation detail misprice systemic risks in both directions.

Data: simulation-based experimental setup in a stylized mutual fund redemption game with economic and strategic uncertainty. No real market data. No public code repository.

Key metrics: simulation-based study — no real-market trading metrics. Q-learning agents exhibit excessive redemption under default risk (hot stove effect) even when staying invested is optimal. LLM agents better internalize equilibrium structure but generate unpredictable coordination patterns due to belief heterogeneity.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5543139>`__

Macro-aware time series forecasting via hierarchical mixed-frequency attention models
-------------------------------------------------------------------------------------

Daniel Cunha Oliveira, Kieran Wood, Stefan Zohren, Mihai Cucuringu, and Andre Fujita (arXiv, May 2026) introduce HANET, a Hierarchical Attention Network for macro-aware financial forecasting. The model combines an LSTM backbone with hierarchical cross-attention that matches monthly macroeconomic contexts to daily trading signals, allowing the network to condition forecasts on long-run macro regimes without flattening low-frequency macro variables into noisy daily features.

Our summary: the paper's central contribution is architectural rather than simply "add more macro data." HANET treats regime selection as attention over historical macro contexts: queries and keys are computed on a monthly macro grid, while values preserve daily market information for trading. This is tested on 55 liquid futures across commodities, bonds/rates, FX, and equity indices, using two systematic tasks: time-series momentum and time-series carry. The ablations are the most important evidence. A naive LSTM with the same macro PCA inputs concatenated to daily features collapses, while HANET improves both return and risk metrics. Shuffling the macro history also degrades performance, showing that the temporal ordering of macro regimes is carrying information rather than merely adding parameters or regularization.

Data: daily futures data from Pinnacle across 55 instruments, with monthly macroeconomic features spanning 44 years. Out-of-sample tests cover 2005-2024 and portfolios are volatility-targeted to 10% annualized. The paper includes experimental configuration details but does not provide a public code repository.

Key metrics: on the time-series momentum task, HANET reports 22.45% annualized mean return, 11.31% volatility, Sharpe 1.99, Sortino 2.50, and -15.87% maximum drawdown, versus the LSTM benchmark at 13.73% mean return, Sharpe 1.19, and -14.16% maximum drawdown. The naive LSTM Macro PCA Augmented baseline falls to 0.64% annualized return and Sharpe 0.06; HANET with shuffled macro PCA drops to 9.41% and Sharpe 0.81. On carry, HANET reports 9.49% annualized return, Sharpe 0.91, Sortino 1.28, and -17.71% maximum drawdown, beating the LSTM benchmark's 7.80% return and 0.76 Sharpe. Costs matter a great deal for the momentum version: net Sharpe is 1.60 at 1 bp per trade, 1.24 at 2 bps, 0.17 at 5 bps and negative at 10 bps, with an average holding period of 3 days. In contrast, the carry version keeps a net Sharpe of about 0.60 even at 10 bps, because it holds positions for 22 days on average.

Mentioned by Quantitativo in this discussion: `0.06 Sharpe vs. 1.99 Sharpe <https://substack.com/@quantitativo/note/c-269603641?r=1tl0w>`__.

`Read the paper <https://arxiv.org/abs/2606.00624>`__

Profitability of Machine Learning Models in Forecasting the S&P 500 Index
-------------------------------------------------------------------------

Dennis Olson, Salah Nusair, and Emilios Galariotis (Information Systems Frontiers, 2026) ask whether machine learning models built on technical-analysis inputs can forecast one-day-ahead moves of the S&P 500 and turn those forecasts into trading profits. Fifteen models — linear regression, logit, random forests, XGBoost, support vector machines, elastic nets, nonparametric regression, k-nearest-neighbours, plus three ensemble systems — are trained on rolling 10-year windows with recalibration every 2-5 years over 55 years of daily data (1970-2024). The strategy is long the index when the forecast return is positive and in Treasury bills otherwise.

Our summary: this is one of the more honest entries in the ML-for-trading literature because its headline result is a negative one. In the absence of transaction costs the best models produce large abnormal returns, but those returns shrink dramatically over time and, once realistic costs are applied, largely vanish in the modern era. Elastic nets, logit, and XGBoost are the most consistent individual models, while ensembles give the most stable performance across regimes. The authors frame the secular decline as evidence for the Adaptive Market Hypothesis: as participants learn and arbitrage the patterns away, the exploitable edge erodes — most sharply after 1987. They explicitly caution that abnormal returns are highly variable year to year and that real-time performance could differ from the backtest.

Critical evaluation of soundness: the paper avoids several of the usual traps. Transaction costs are central rather than an afterthought — the entire conclusion turns on the pre-cost vs. post-cost gap, the opposite of the common sin of quoting gross returns. The walk-forward design (rolling 10-year training, out-of-sample one-day-ahead forecasts, infrequent recalibration) limits lookahead bias, and using technical-analysis inputs on the index series sidesteps survivorship/selection bias in the asset universe. Two material risks remain and could not be checked against the full text (Springer paywall; ResearchGate hosts only the abstract). First, data-snooping/multiple-testing: reporting the *best* of fifteen models inflates apparent skill unless a White Reality-Check / Hansen SPA / deflated-Sharpe correction is applied — the "best model wins" framing is exactly the bucket-of-dice problem flagged in the LinkedIn discussion, and the ensemble emphasis only partially mitigates it. Second, the cost assumption across 55 years: real trading frictions were far higher pre-1975 (fixed commissions) and pre-2001 (wide spreads, no decimalisation), so applying a single modern cost level would overstate the strong 1970-1987 net returns; a daily long/cash switch is high-turnover, making the assumed per-trade cost decisive. It is also unclear whether "abnormal return" means CAPM alpha versus passive buy-and-hold (which would address the base-rate fact that the index rises on >50% of days) or merely excess-over-cash. The conclusion is appropriately humble and not over-claimed, which is itself a credibility signal.

Data and code: 55 years of daily S&P 500 index data (1970-2024) plus technical-analysis-derived features (price, returns, volume, volatility, market breadth). No public code repository is referenced. Full text is paywalled in Information Systems Frontiers; ResearchGate provides the abstract only.

Key metrics: without transaction costs, the best models earn up to ~24% annualised abnormal returns for 1970-1987, falling to ~9% annually for 1988-2024; with realistic transaction costs included, profits largely disappear in the post-1987 period. Sharpe ratios, maximum drawdown, turnover, and the assumed per-trade cost level are not disclosed in the abstract. Best individual models: elastic nets, logit, XGBoost; ensembles deliver the most stable cross-regime performance.

Mentioned by Nam Nguyen in `this LinkedIn discussion <https://www.linkedin.com/posts/namnguyento_trading-machinelearning-quantitativefinance-share-7470526353537142785-6IbG>`__, where Thijs van den Berg notes two pitfalls relevant to the critique above: the index is up more often than down (so an unconditional "always long" already scores >50% accuracy), and comparing many methods guarantees some look good by chance.

`Read the paper <https://doi.org/10.1007/s10796-026-10693-8>`__

Can Machine Learning Predict Bitcoin? Seven Models, One Honest Answer
---------------------------------------------------------------------

The introductory post of a seven-part experimental series in which Jerome Etienne benchmarks seven progressively complex models on Bitcoin price forecasting, asking a deliberately narrow question: across the full spectrum of model classes, which ones actually clear the random-walk floor, and by how much? The lineup runs from a naive last-value baseline and ARIMA, through XGBoost and an LSTM, to a Temporal Fusion Transformer and zero-shot foundation models (Chronos, TimesFM) plus fine-tuned variants. Every model predicts log-returns for BTCUSDT on 4-hour bars and is tested on the identical out-of-sample window (2024-10-01 to 2024-12-01 UTC, 366 bars), scored on six metrics — MAE, RMSE, MAPE, directional accuracy, cumulative return, and annualized Sharpe — with a single frozen train/test split and a long/flat (no-shorting) strategy.

The framing is the value here: rather than claiming "deep learning wins" or "Bitcoin is unpredictable," the series is built to deliver an honest, like-for-like comparison, and it previews six recurring lessons that recur across the experiments. Capacity does not equal skill — bigger models do not always score better, and the large foundation models lose to simple statistical models on unseen data. Point-error and trading metrics measure different things, so a model can underperform on MAE yet win on Sharpe, and in-sample selection metrics do not reliably rank out-of-sample trading performance. A NaN metric is treated as a feature — the model signalling it has no opinion — and, most soberingly, every positive Sharpe is regime-conditional to the specific test period (the post-election 2024 rally). The companion code is on GitHub at `transformer_bitcoin_ai <https://github.com/jeromeetienne/transformer_bitcoin_ai>`__, with the individual experiment write-ups and a cross-experiment synthesis report in the repository.

By Jerome Etienne.

`Read the blog post <https://jeromeetienne.github.io/blog/2026-05-25-post-00-presentation-of-the-project.html>`__

Engineering Orthogonal Alpha Through Structural Sterilization
-------------------------------------------------------------

Bongani Mayaba (Quantitative Finance / ML Engineer) argues that in 2026 the edge in systematic trading is no longer finding a new price anomaly but "structural sterilization" — deliberately stripping a candidate signal of every exposure that a cheap factor or ETF already provides, so that what remains is genuinely uncorrelated (orthogonal) risk. His framing: a backtest showing a 3.0 Sharpe on SPY while carrying 50% correlation to the momentum factor is not alpha, it is "an expensive leveraged beta recreation." The team stopped optimising for *predictive* features and started optimising for *orthogonal* ones, and reports their Sharpe doubled as a result.

The post lays out a three-step research workflow. (1) A "Correlation to Nowhere" test: before measuring a signal's information coefficient, regress it against five macro regimes (Growth, Inflation, Risk Appetite, Liquidity, Tail Risk) and reject anything a five-factor linear decomposition can explain — only the pure residual reaches the backtest. (2) Time-series structure over point-in-time price: instead of fitting the stale end-of-day closing-auction print, decompose the limit order book with functional principal components (fPCA) to model the *shape* of liquidity, treating the curvature of the book (gamma imbalance) as signal and raw OHLCV as "exhaust fumes." (3) Gated networks for regime qualification: rather than one monolithic stationary model, use a Mixture of Experts whose gating network reads the volatility surface in real time and shifts weight from mean-reversion stat-arb features to momentum/trend features when the VIX futures term structure inverts into backwardation. The closing thesis: "the goal is not to predict the future... [it] is to own risk that cannot be replicated by an ETF."

Key terms, why they matter here, and references:

- **Orthogonal vs. predictive features / structural sterilization** — Two signals can both "predict" returns yet be the same underlying bet if they load on the same factor. *Orthogonalising* a signal means regressing out known exposures and keeping the residual, so the remaining return is uncorrelated with existing factors — the post's whole premise. The residual-arbitrage approach is formalised in Avellaneda & Lee's PCA stat-arb (see :doc:`Statistical Arbitrage <./statistical-arbitrage>`), and the factor model used to define "explained" variance is Fama & French's `five-factor model <https://doi.org/10.1016/j.jfineco.2014.10.010>`__ (2015).

- **Alpha vs. (leveraged) beta** — *Beta* is return earned for bearing a common, replicable risk factor; *alpha* is the return left over after those exposures are removed. The author's point — a high Sharpe with high momentum correlation is "leveraged beta," not alpha — is exactly the alpha/beta decomposition that motivates factor-neutral portfolios.

- **Momentum factor** — The empirical tendency of recent winners to keep outperforming recent losers, a priced risk factor since Jegadeesh & Titman, `Returns to Buying Winners and Selling Losers <https://doi.org/10.1111/j.1540-6261.1993.tb04702.x>`__ (1993), later bolted onto the Fama-French stack by Carhart (1997). It is the canonical "thing your novel signal is probably secretly long," which is why the post benchmarks against it first.

- **Sharpe ratio** — Mean excess return divided by its volatility; the standard risk-adjusted performance number (W. Sharpe, "The Sharpe Ratio," *Journal of Portfolio Management*, 1994). "Sharpe doubled" is the post's headline claim, and the surrounding warning is that a high Sharpe is meaningless if it comes from concentrated factor beta.

- **Information Coefficient (IC)** — The correlation between a signal's forecast and the realised return; the core skill term in Grinold's Fundamental Law of Active Management (*Journal of Portfolio Management*, 1989), where Information Ratio ≈ IC × √breadth. The post deliberately checks factor-orthogonality *before* looking at IC, because a high IC that is just a macro proxy will not survive out of sample.

- **Macro regimes / PMI surprise index** — "Growth, Inflation, Risk Appetite, Liquidity, Tail Risk" are macro risk factors; a *PMI surprise* is the gap between the realised `ISM Manufacturing PMI <https://www.ismworld.org/supply-management-news-and-reports/reports/ism-report-on-business/>`__ and consensus expectations. A signal with high R² to PMI surprises is, in the post's words, "a noisy proxy for the economic cycle" rather than independent alpha.

- **Limit order book (LOB) / fPCA / curvature of the book** — The LOB is the live ladder of resting bids and offers (survey: Gould et al., `Limit Order Books <https://arxiv.org/abs/1012.0349>`__, 2013). *Functional principal component analysis* (Ramsay & Silverman, *Functional Data Analysis*, Springer) treats the depth profile as a curve and extracts its dominant modes of shape, so "curvature" / *gamma imbalance* captures convexity in liquidity that the scalar mid-price ("the mean is noise") throws away.

- **Mixture of Experts (MoE) / gating network** — An ensemble of specialised sub-models whose outputs are blended by a trainable *gating network* that routes each input to the right expert — originally Jacobs, Jordan, Nowlan & Hinton, `Adaptive Mixtures of Local Experts <https://doi.org/10.1162/neco.1991.3.1.79>`__ (1991), and at scale Shazeer et al., `Outrageously Large Neural Networks: The Sparsely-Gated MoE Layer <https://arxiv.org/abs/1701.06538>`__ (2017). The post's claim that "the model selection is the alpha" is the MoE idea applied to regimes: the gate, not any single expert, is where the edge lives.

- **Volatility surface / VIX term structure / backwardation** — The *volatility surface* is implied volatility across strike and expiry (Gatheral, *The Volatility Surface*, Wiley, 2006); the *VIX futures term structure* is normally upward-sloping (contango) and inverts to *backwardation* under stress. The gating network uses that inversion as a regime switch from mean-reversion toward trend — a widely used stress indicator.

- **Mean-reversion stat-arb vs. momentum/trend** — The two strategy families the gate toggles between: mean-reversion bets on convergence (see :doc:`Mean Reversion <./mean-reversion>` and :doc:`Statistical Arbitrage <./statistical-arbitrage>`), trend bets on continuation (see :doc:`Trend Following <./trend-following>`). They tend to pay off in opposite regimes, which is why regime-conditioning the weighting matters.

- **Backtest overfitting / CSCV / PBO** *(raised in the comments)* — Searching across many signals and models makes some look good purely by chance. *Combinatorially Symmetric Cross-Validation* estimates the *Probability of Backtest Overfitting* — Bailey, Borwein, López de Prado & Zhu, `The Probability of Backtest Overfitting <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253>`__ (2015) — and ties directly to the López de Prado methodology covered at the top of this collection.

Mentioned by Shreyas Thakur in the post's comments, who notes he "used cscv pbo to counter overfit"; Nick Cantrell adds that targeting capital preservation outperformed chasing alpha in his own backtests.

By Bongani Mayaba (Quantitative Finance / ML Engineer), posted on LinkedIn.

`Read the blog post <https://www.linkedin.com/posts/bongani-mayaba-b359b7107_quantresearch-machinelearning-alternativedata-share-7472627433007910912-Kk59/>`__

Data-Driven Duration Management — Term Structure Forecasting Using Machine Learning
-----------------------------------------------------------------------------------

Lausser, Vuolo, and Zagst compare traditional econometric and machine learning approaches for forecasting the term structure of U.S. and European zero-coupon government bonds. Classical models — Dynamic Nelson-Siegel (DNS) and Principal Component Analysis (PCA) combined with AR/VAR factor dynamics — are benchmarked against a range of neural network (NN) architectures, including factor-based networks (which forecast DNS or PCA factors), direct zero-rate-forecasting networks, and autoencoder (AE) variants that compress either the rate curve or a set of macroeconomic inputs. The study spans the U.S. Treasury market and AAA-rated euro-area bonds from the ECB across seven maturities, with models retrained at two-year intervals and hyperparameters tuned via Bayesian Optimization and Hyperband (BOHB).

The authors' central contribution is a unified evaluation framework that judges forecasts not only on statistical accuracy (RMSE, MAE, directional accuracy) but also on economic relevance, via a quantitative bond-trading strategy scored with the Information Ratio, the Omega ratio, and Maximum Drawdown. Their finding is that neural networks consistently outperform classical models on both fronts: traditional models often produce reasonable RMSE/MAE yet generate forecasts that resemble a lagged shift of the current curve, failing to give actionable trading signals, whereas NNs capture nonlinear dynamics and regime shifts (for example, correctly anticipating the sustained 2022 rate increases). The optimal U.S. model is a direct-forecasting NN that uses DNS factors for dimensionality reduction and an autoencoder to extract macroeconomic features, while the best European model is a factor-based NN on PCA-derived rate factors with no macroeconomic inputs — suggesting macro information adds more value in the more volatile U.S. market than in the smoother European one.

The study is reproducible from public data: U.S. rates from the Federal Reserve's FRED database and euro-area rates from the ECB, supplemented by LSEG Datastream (the latter used under licence). A methodological contribution is the reconstruction of a pre-2004 European zero-rate history by splicing German government-bond data onto the ECB AAA curve, achieving an in-sample fit of R-squared above 0.99 across all maturities. No public code repository is referenced.

Key metrics: all six neural-network models selected for in-depth analysis beat the five-year constant-duration benchmark over the evaluation period and achieved a positive Information Ratio, while every classical specification was filtered out for inferior directional accuracy or investment performance despite acceptable error metrics. Forecast errors were consistently lower in Europe (test-set zero-rate-change volatility of 0.10 versus 0.12 in the U.S.), where the strategy hit its duration bounds less often, whereas U.S. models gained the most from autoencoder-compressed macroeconomic features.

Mentioned by Piotr Pomorski (@PtrPomorski) in `this discussion <https://x.com/PtrPomorski/status/2071919929570525205>`__, who remarks that "fixed income forecast is always on top".

`Read the paper <https://arxiv.org/abs/2606.26815>`__

.. _volume-centred-range-bars:

Volume-Centred Range Bars: An Interpretable Market Representation for Machine Learning
--------------------------------------------------------------------------------------

Artur Sokolovsky, Luca Arnaboldi, Jaume Bacardit, and Thomas Gross (arXiv:2103.12419, 2021, revised 2022; later published in *Machine Learning with Applications*) propose Volume-Centred Range Bars (VCRB), a volume-price market representation designed specifically to make non-stationary financial time series more amenable to machine-learning pipelines. Rather than sampling prices on a fixed time grid, the representation is built around range bars centred on volume, so that each observation reflects a comparable amount of market activity and price movement — a concrete, ML-oriented instance of the event-based sampling paradigm argued for in :ref:`The Volume Clock <the-volume-clock>`. The authors evaluate the representation statistically (rather than via a single backtested strategy) using gradient-boosted trees and explainability tools, framing the work around four research questions: whether the representation enables more efficient ML model design, whether it beats a price-levels representation, whether it does better on liquid instruments, and whether SHAP feature interactions are trustworthy in this setting.

Our summary: the paper's value is twofold. First, it gives empirical support for the "stop using time bars" thesis at the level a practitioner cares about — pattern-classification performance. The volume-based representation successfully classifies financial time-series patterns and does so significantly better than the price-levels baseline, with the edge concentrated on more liquid financial instruments (consistent with the idea that activity-clock sampling needs enough trades to be well-behaved). Second, it is a careful piece of explainable-ML methodology: the authors derive feature interactions directly from the tree ensembles and show they closely match SHAP interaction values, concluding that SHAP interactions are reliable in the financial-markets setting — a useful validation for anyone using SHAP to interpret microstructure or bar-based features. The main caveat is that the contribution is a representation and its statistical evaluation, not a costed trading strategy, so it demonstrates classifiability and interpretability rather than net-of-cost profitability.

Used data and code: the study uses intraday market data across several instruments of differing liquidity and a boosting-tree (XGBoost-style) classification pipeline with SHAP-based interpretation; it is an arXiv preprint with a peer-reviewed journal version. Keywords the authors list: Applied ML, Volume Profiles, Boosting Trees, Explainable ML, Computational Finance.

Key metrics: a classification-performance and interpretability study rather than a trading-P&L one — the headline results are a statistically significant classification improvement of the volume-centred range-bar representation over the price-levels representation (strongest on liquid instruments) and the demonstrated agreement between tree-derived and SHAP feature interactions.

`Read the paper <https://arxiv.org/abs/2103.12419>`__

Information-Driven Bars for Financial Machine Learning: Imbalance Bars
----------------------------------------------------------------------

Gerard Martínez walks through **imbalance bars**, the most information-driven member of the López de Prado bar family, in a practical Towards Data Science tutorial that follows on from his earlier pieces on tick, volume and dollar bars. The motivation, quoting *Advances in Financial Machine Learning* (2018), is to "sample more frequently when new information arrives to the market" — by synchronising sampling with the arrival of informed traders, you can potentially act before prices reach a new equilibrium. Imbalance bars apply to tick, volume or dollar data to produce tick (TIB), volume (VIB) and dollar (DIB) imbalance bars respectively.

Our summary: this is the clearest short explainer of the imbalance-bar mechanism, useful as a companion to the theory in :ref:`The Volume Clock <the-volume-clock>` and the sampling debate in the collection's tick-bars posts. The construction works off signed ticks (the tick rule assigns +1/−1 to each trade by price direction): you accumulate the signed imbalance θ trade by trade, and close a new bar the moment the cumulative imbalance breaches an *expected* threshold, at which point θ resets to zero and a fresh threshold is computed. That expected threshold is the product of an EWMA of recent bar sizes (the expected number of ticks per bar) and an EWMA of the imbalance proportion — so a run of same-signed, aggressive trades trips a bar quickly, while balanced two-sided flow lets it run. The post is candid about the practical pitfalls: reference implementations disagree, TIBs are sensitive to how the "expected candle size" EWMA is defined, and the recursive threshold can be numerically finicky — it points readers to community GitHub discussions for working code. A good on-ramp before using a library such as mlfinlab.

By Gerard Martínez (Towards Data Science).

`Read the blog post <https://medium.com/data-science/information-driven-bars-for-financial-machine-learning-imbalance-bars-dda9233058f0>`__.

Financial Machine Learning Part 0: Bars
---------------------------------------

Maks Ivanov's Towards Data Science post is the opening instalment of a series applying the methods of López de Prado's *Advances in Financial Machine Learning* to real (and occasionally synthetic) datasets, and it starts exactly where the book does: with bars. It is a hands-on, code-first tour of the four standard bar types — time, tick, volume and dollar — built on Bitcoin (XBT) trade data, computing a VWAP per bar and comparing the resulting series. The pedagogical payoff is a concrete, memorable illustration of why the choice of sampling clock matters: plotting tick bars against time bars on the same Bitcoin data surfaces a roughly 10% flash rally and flash crash that were entirely hidden inside the time-bar representation — events that, depending on your strategy, are either a mean-reversion opportunity or a slippage cost.

Our summary: this is the friendliest practical entry point in the collection for the "stop using time bars" idea, pairing directly with :ref:`The Volume Clock <the-volume-clock>` (the theory) and the imbalance-bars tutorial (the next step). It motivates each bar type from the shortcomings of the previous one — time bars oversample quiet periods and undersample active ones; tick bars fix the activity mismatch but treat a single 1,000-contract trade the same as ten 100-contract trades; volume bars fix that but are distorted by price level; dollar bars sample on traded value and are the most robust to splits and large price moves. Because it works through actual crypto data with code, it doubles as a template a developer can adapt, and it is a good primer to read before the more mechanical imbalance/run bars or a library like mlfinlab.

By Maks Ivanov (Towards Data Science).

`Read the blog post <https://medium.com/data-science/financial-machine-learning-part-0-bars-745897d4e4ba>`__.

Tick, Dollar and Volume Bars: Smarter Sampling of Financial Data (with code)
----------------------------------------------------------------------------

A detailed, code-first QuantBeckman newsletter piece on how to turn a raw, high-frequency stream of timestamped trades into model-ready bars — framed around the question that titles it, "what are your bars hiding from you?". The framing analogy is memorable: sampling at fixed time intervals is like a security camera that photographs the scene every minute regardless of activity, whereas event-based sampling is like a motion-activated camera that records only when something significant happens — a certain volume traded, a price move, or a dollar value exchanged. The post argues that this sampling decision is the first and most profound obstacle in a quant pipeline, made before any strategy design, and works through time bars, tick bars, volume bars, VWAP bars and dollar bars with accompanying Python code.

Our summary: this sits alongside the imbalance-bars and "FML Part 0" tutorials as the practical, implementation-focused corner of the bar-sampling material, and complements the theory in :ref:`The Volume Clock <the-volume-clock>`. It is explicit about the limitations of each approach and about the engineering reality that raw tick data, while maximally granular, is computationally heavy and statistically awkward, so the goal of bar construction is to compress the stream (t, p, v) into representations with better statistical properties for modelling. Useful as a hands-on reference for building a sampling layer, with the caveat that it is a paid/premium newsletter post, so the full code and later sections sit behind a subscription.

By QuantBeckman.

`Read the blog post <https://www.quantbeckman.com/p/what-are-your-bars-hiding-from-you>`__.

Why Time Bars Are Not Enough
----------------------------

Lucas of the Quantreo newsletter makes the practitioner's case against time bars in a compact, code-backed post subtitled "From Ticks to Insight: Building Bars That Respect Market Microstructure." The core argument is the one shared across this bar-sampling material: most traders use 1-minute, 5-minute or hourly bars simply because that is every charting tool's default, but markets move in *activity*, not time — the first hour of trading may see thousands of transactions while overnight sees almost none, so fixed-time sampling oversamples quiet periods and undersamples peak volatility. The post then walks up the ladder of alternatives — tick bars, volume/VWAP bars, and imbalance bars — with short "when to use" guidance for each (e.g. volume bars when volume is the key signal, for assets with irregular liquidity, or for execution-timing/slippage-sensitive strategies) and Python snippets drawn from Quantreo's own open-source ``quantreo`` bar-building library.

Our summary: this is the most concise "why not time bars" primer in the collection and a good first read before the deeper treatments — it complements the theory in :ref:`The Volume Clock <the-volume-clock>` and the more detailed imbalance-bar and dollar-bar tutorials. Its distinguishing practical feature is that the examples are runnable against a maintained library (``ticks_to_volume_bars`` and friends), so it doubles as a pointer to tooling rather than pseudocode. Being a free newsletter post, it is broad rather than deep, and stops at introducing imbalance bars rather than working through their trickier calibration.

By Lucas (Quantreo).

`Read the blog post <https://www.newsletter.quantreo.com/p/why-time-bars-are-not-enough>`__.

Portfolio Optimization with Macro Factors and Neural Networks
-------------------------------------------------------------

A Macrosynergy research piece presenting a practical method for optimizing equity portfolios using point-in-time macroeconomic information and sequential statistical learning. Neural networks learn portfolio weights directly from a full historical panel of macroeconomic divergence factors and return data, without requiring stock-by-stock theoretical priors for model construction. Crucially, the signals of multiple candidate networks are combined dynamically: at each point in time their outputs are weighted according to their estimated out-of-sample performance, so the ensemble adapts as some architectures prove more reliable than others.

The method is applied to allocation across U.S. equity sectors. Even in its most restrictive form the allocation generates notable economic value-added without hindsight; given full freedom to adjust sector weights and the option to hold a safe-haven Treasury bond, the macro-factor learning approach doubles long-term wealth generation, and it also produces profitable signals for a long-short equity sector strategy. The article emphasises point-in-time discipline throughout (via J.P. Morgan's JPMaQS data) so that no future information leaks into the training panel, and it ships an accompanying Jupyter notebook that allows full audit and replication of the results against DataQuery/JPMaQS.

By Rushil Gholkar and Ralph Sueppel (Macrosynergy).

`Read the blog post <https://macrosynergy.com/research/portfolio-optimization-with-macro-factors-and-neural-networks/>`__.

AI Factor R&D Experience so Far: Model and Universe Configurations Compared
------------------------------------------------------------------------------

A short practitioner field note in which Andreas Himmelreich lists six configurations of AI factor models he has taken through research and into portfolios, organised by target normalisation ("Rank & Date" versus "ZScore & Date" in the Portfolio123 sense), universe (large versus small cap), learner (LightGBM, XGBoost, ExtraTrees), and the resulting portfolio characteristics. It is a summary of accumulated experience rather than a study — no equity curves, Sharpe ratios or sample periods are given — but it is unusually specific about the part most write-ups omit: which configuration suits which portfolio concentration, and what turnover each one implies.

The progression is the interesting part. Rank-normalised targets on small caps with LightGBM and buy/sell rules applied at the portfolio-strategy level are described as clean, stable and easy to implement; ExtraTrees is used on large-cap universes with ZScore targets. Within ZScore-normalised small caps, the note draws a direct line from regularisation to feasible concentration: unregularised LightGBM is "very spiky" and needs 30–50 stocks for the law of large numbers to smooth it out, whereas regularised LightGBM or XGB is smoother and supports concentrated 20–30 stock portfolios. Blending a regularised booster with ExtraTrees 50/50 inside a single ranking system is presented as the best balance — 10–30 stocks at roughly 250% annual turnover, which the author frames as a good trade between concentration and capacity.

The final configuration is the one worth dwelling on. Targeting the top 0.1% outliers on small caps produces 10–20 stock models with turnover of 750%–1,400% annually, and the author's validation claim is that these still beat Portfolio123's variable slippage model. That is a meaningful test to cite, because a variable slippage model scales the assumed cost with liquidity and trade size rather than applying a flat basis-point haircut, so clearing it at four-figure turnover on small caps is a genuine hurdle rather than a cosmetic one. The obvious caveat is that this is a single practitioner's self-reported result on an unstated sample, with the outlier models' intellectual property explicitly withheld, so it should be read as a direction worth testing rather than a validated result. For anyone building tree-ensemble factor models, the transferable content is the mapping from regularisation strength to viable portfolio size, and the reminder that turnover is the binding constraint long before signal quality is.

By Andreas Himmelreich (Systematic AI Investing Portfolios).

Mentioned by Andreas Himmelreich in `this discussion <https://x.com/GfI_Himmelreich/status/2086036103924986045>`__, summarising his AI factor research to date. See also his longer article :ref:`Rethinking the ML Pipeline: Why "Train Wide, Filter Smart" is a Game-Changer for AI Factor Models <train-wide-filter-smart>` above, which covers the buy-filter and normalisation interaction referenced implicitly here.

`Read the post <https://x.com/GfI_Himmelreich/status/2086036103924986045>`__.

Risk Management via Anomaly Circumvent: Mnemonic Deep Learning for Midterm Stock Prediction
--------------------------------------------------------------------------------------------

Xinyi Li, Yinchuan Li, Xiao-Yang Liu, and Christina Dan Wang propose Mid-LSTM, a hybrid network for forecasting stock prices 30--60 trading days ahead. The model starts from a Mid-ARMA formulation that augments ARMA with trading volume, the market index, and stock-market correlation motivated by CAPM. It combines an LSTM sequence model, a hidden Markov model for latent market states, and a linear-regression component intended to make the market variables interpretable.

Our summary: the useful idea is to predict an entire two-month path recursively rather than only the next price, then use the second month as the medium-term signal. Mid-LSTM is designed to tolerate large market moves by representing trend as a hidden state, and it is most effective for stocks highly correlated with the market index. The experiment is a model-comparison study rather than a production trading-system evaluation: it fits each stock separately, selects assets using model-predicted cumulative returns, uses long-only mean-variance or minimum-variance allocation, and does not report transaction costs, turnover, implementation lag, or a public codebase. The performance claims should therefore be treated as in-sample-style research evidence that needs a costed point-in-time replication.

Data and reproduction: the paper uses Yahoo Finance close prices and volumes for 451 S&P 500 component stocks, with the S&P 500 as market index, across roughly 2009--2018 (2,800 trading days per stock). It uses 60-day rolling windows, trains on 2,380 days and evaluates six 60-day test windows, scoring the 30--60-day segment. The paper supplies sufficient model equations and portfolio rules to reimplement it, but links no public source code or frozen dataset; survivorship handling is limited to dropping stocks with missing data.

Key metrics: mean price-prediction accuracy is 0.9308 for Mid-LSTM versus 0.9258 for a standard LSTM, and 0.9637 on the 50 highly market-correlated stocks. Trend accuracy is 0.8460 overall and 0.9200 for that high-correlation subset, compared with 0.8160 for the standard LSTM. The authors report a peak portfolio return of 120.16% and an average Sharpe ratio of 2.99; in their detailed high-correlation, mean-variance portfolio table, Mid-LSTM averages 26.51% annualised return and 2.99 Sharpe, versus 24.31% and 2.56 for the conventional LSTM, using a 1.5% risk-free rate.

`Read the paper <https://arxiv.org/abs/1908.01112>`__

CMS-VAE: A Strategy-aware Variational AutoEncoder for High-Fidelity Crypto Market Simulation
---------------------------------------------------------------------------------------------

Yihao Ang, Yifan Bao, Qiang Huang, Qiang Wang, Xinyu Xi, Shuyu Lu, Anthony K. H. Tung and Zhiyong Huang (National University of Singapore, with Qiang Huang also at Harbin Institute of Technology, Shenzhen) present CMS-VAE at ACM ICAIF 2025. The problem they attack is synthetic market data generation for crypto: these markets show extreme volatility, non-stationarity and complex inter-asset dependencies, and the authors argue that existing time-series generation models — GANs, plain VAEs and diffusion approaches — fail on three counts, missing crypto-specific dynamics, generalising poorly, and producing data that is statistically plausible but misaligned with what traders actually need from it.

CMS-VAE makes two changes to the standard VAE recipe. The encoder/decoder use a dilated CNN architecture, chosen to capture long-range temporal dependencies and cross-asset correlations simultaneously. More interestingly, training adds an Ensemble Financial Performance Loss (EFPL), which supervises the generator against an ensemble of trading strategies rather than against distributional distance alone — the synthetic series is pushed to be strategy-consistent and risk-aligned, not merely to look like real data. The authors evaluate along three axes: generative fidelity, downstream predictive modelling, and statistical arbitrage performance.

Our summary: the notable idea here is EFPL, and it is worth separating from the architecture. Most synthetic-market-data work optimises a fidelity metric — discriminative score, marginal distributions, autocorrelation structure — and then hopes the result is useful for backtesting. That is the wrong objective if the purpose is strategy development: a generator can match unconditional statistics well while destroying exactly the structure a strategy trades on. Supervising directly against an ensemble of strategies inverts this, making "would a strategy behave on this synthetic data as it does on real data" part of the training signal. For anyone using synthetic data to stress-test or augment a crypto backtest, that framing is the transferable lesson regardless of whether you adopt this specific architecture. The ensemble matters too: supervising against a single strategy would simply overfit the generator to that strategy's signal.

Caveat on this entry: the paper is closed-access in the ACM Digital Library, which blocks automated retrieval, and there is no arXiv or open-access copy — the OpenReview record requires interactive challenge verification. The summary above is therefore built from the authors' abstract and the verified publication record, not a full read of the paper. The mechanism description is what the authors claim; the internal details of EFPL, the baseline set, the data window and the arbitrage backtest protocol have not been independently checked. Treat the metrics below as reported rather than assessed.

Data and code: not verified. No open-access PDF, no public code repository located, and the datasets and evaluation windows are not stated in the abstract. Retrieval was attempted via ACM DL, OpenReview, arXiv, Semantic Scholar and Unpaywall.

Key metrics: the authors report that CMS-VAE consistently outperforms state-of-the-art baselines across generative fidelity, predictive modelling and statistical arbitrage, achieving up to 96.8% lower prediction errors and a 1.4x improvement in Sharpe ratio. Note "up to" — these are best-case figures over the evaluation suite, not averages. Supporting context for the group's standing on this problem: the same lead authors won first place in the ACM ICAIF 2024 Cryptocurrency Market Risk Assessment Simulation Competition, and the work was also presented at the NeurIPS 2025 Generative AI in Finance workshop.

Added after a search for the two ACM ICAIF 2025 publications claimed by `Stratwise <https://stratwise.ai/#team>`__; those specific papers could not be located in the ICAIF 2025 proceedings, Crossref, OpenAlex, DBLP or arXiv, and this is an unrelated genuine ICAIF 2025 paper on crypto market modelling.

`Read the paper <https://dl.acm.org/doi/10.1145/3768292.3771253>`__
.. _example-tabular-deep-learning-for-algorithmic-trading-cross-regime-b:

Tabular Deep Learning for Algorithmic Trading: Cross-Regime Bayesian Optimisation for Equity Signal Generation
-----------------------------------------------------------------------------------------------------------------

Josh Le Grice compares logistic regression, XGBoost, a multilayer perceptron, TabNet, and an FT-Transformer for daily cross-sectional equity prediction. The task classifies the next day's return percentile for about 300 large-cap US equities into short (bottom decile), hold (middle 80%), and long (top decile). Model and portfolio hyperparameters are selected through Bayesian optimisation across three expanding-window validation regimes (2022--2024), explicitly rewarding annualised return and Sharpe ratio while penalising drawdown and negative individual-regime results. The strongest configuration is a rank-aggregated Hybrid of XGBoost and TabNet, chosen for complementary signals rather than a claim that TabNet alone beats trees.

Our summary: this is a well-specified cross-sectional, daily market-neutral signal study. Each day the model ranks long and short probabilities separately, buys the top six and shorts the top six, equal-weights positions within each book, and rebalances at the close with 100% gross dollar-neutral exposure. The key contribution is treating regime robustness as a selection constraint rather than choosing models on one validation period. That is a sensible protocol, but it does not isolate the incremental benefit of cross-regime tuning because the study does not run an otherwise identical single-regime-tuned baseline. The paper also acknowledges that its historical end-of-sample S&P 500 membership creates survivorship bias, that 2025 is only one 252-day holdout, and that selecting from roughly 161 configurations without a Deflated Sharpe Ratio makes the reported probabilistic-Sharpe evidence an upper bound.

Data and reproduction: the sample covers 2015--2025 and combines Bloomberg OHLCV, fundamentals, and news sentiment with FRED macroeconomic data and Google Trends. Macro, fundamental, news, and search features are lagged to mitigate look-ahead; 2025 is held out after development on 2015--2024. The backtest applies a fixed 2.2 bp cost per traded leg, but omits stock-specific short borrow fees and availability, which likely overstates short-side returns. Bloomberg's licence limits independent replication, and the paper links no public source-code repository or frozen input data. An interactive application is described, but it is based on the fixed historical dataset rather than a live deployable system.

Key metrics: on the 2025 holdout, the Hybrid reports 51.26% return, Sharpe 2.44, Sortino 5.35, Calmar 6.60, and maximum drawdown -7.76%; the strongest individual model, XGBoost, reports 33.61% return and Sharpe 1.37. Hybrid CAPM alpha is 0.423 annually (p = 0.011), beta is 0.048, and its probabilistic Sharpe ratio against the S&P 500 is 0.960. These point estimates should be read with the paper's stated survivorship, multiple-selection, one-year-holdout, and short-borrow-cost limitations.

Mentioned by Piotr Pomorski in `this discussion <https://x.com/PtrPomorski/status/2095542585888592300>`__, where he describes it as an interesting paper and notes that hybrid models commonly outperform.

`Read the paper <https://arxiv.org/abs/2608.27076>`__

Deep Sector Rotation Swing Trading
----------------------------------

Joel R. Bock and Akhilesh Maewal present a deep-learning system for weekly sector-rotation swing trading using ETFs representing 11 major sectors of the U.S. economy. The model uses a multiple-input, multiple-output design to select and allocate among sectors, and the paper evaluates the strategy over January 2012 through December 2022 against a buy-and-hold benchmark.

Our summary: the paper is a compact example of using machine learning for cross-sectional allocation rather than single-stock price prediction. The reported advantage is strongest in the difficult 2022 market: the strategy generated a 28.4% positive alpha while the S&P 500 lost about 18% on a CAGR basis. The result is promising but preliminary. The backtest ends in 2022, the abstract does not establish a genuinely untouched out-of-sample period, and the authors explicitly exclude trading costs, so the published spread should not be interpreted as deployable net performance.

Data and reproduction: the study uses weekly observations for sector ETFs over January 2012--December 2022 and rebalances weekly. The accessible SSRN record identifies the 11-sector universe and the multi-input/multi-output model design, but does not identify a public code repository, frozen data set, full feature list, or detailed transaction-cost assumptions. The PDF could not be retrieved from SSRN in this environment, so those implementation details require verification from the paper itself.

Key metrics: the authors report that annualised CAGR exceeded the buy-and-hold benchmark by an average 12.63% and a median 7.63%; average Sharpe ratio was 1.39 and mean maximum drawdown was 10%. For 2022, the reported positive alpha was 28.4% while the S&P 500 had an approximately 18% CAGR loss. These are gross, preliminary backtest results and exclude commissions, spreads, market impact, ETF trading frictions, and any delay between signal generation and execution.

Mentioned by Matias Scalbi (@MatiasScalbi) in `this discussion <https://x.com/MatiasScalbi/status/2102908597717848077>`__, who highlights the 2022 result while noting the need for post-2022 validation and cost-inclusive testing.

`Read the paper <https://doi.org/10.2139/ssrn.4280640>`__

Practical Transforms for Testing New Datasets on 1-Hour Bars
-------------------------------------------------------------

Stat Arb (@quant_arb) shares a compact starting checklist for testing new financial datasets sampled as one-hour bars. The suggested transforms are a rolling z-score, ``zscore(X, 720)``; market-cap normalisation, ``X / mcap``, when ``X`` is denominated in U.S. dollars; and rolling time-series mean, standard deviation, and Sharpe over 72- and 168-hour windows. The post also recommends preprocessing carefully, sampling consistently, and shortening the lookback windows when the available history is limited.

This is a useful baseline feature-engineering menu, not evidence that any of these transforms creates predictive power. Before using it in a model or backtest, specify whether the z-score is time-series or cross-sectional, use only information available at each timestamp, and make market-cap data point-in-time. For the rolling Sharpe, document the return definition, risk-free rate, annualisation factor, minimum observation count, and zero-volatility handling. Also decide how to treat missing or irregular one-hour bars and whether a window is measured in bars or clock time; these choices can materially change a feature and can otherwise introduce look-ahead or survivorship bias.

Mentioned by Stat Arb (@quant_arb) in `this discussion <https://x.com/quant_arb/status/2103850441448767984>`__.

`Read the post <https://x.com/quant_arb/status/2103850441448767984>`__.

Temporal Fusion Transformers in FinTorch
----------------------------------------

FinTorch provides a tutorial-style implementation of Temporal Fusion Transformers for financial time-series forecasting. The walkthrough demonstrates how TFT can be applied to stock-tick style data, with attention to model setup and practical deep-learning workflow rather than to a full trading-system backtest.

This is a useful hands-on companion to the original TFT paper because it is explicitly finance-oriented. It is best treated as implementation guidance: the tutorial can help readers structure data and experiments, but the resulting forecasts still need independent walk-forward testing before being used for trading or risk management.

By FinTorch.

`Read the tutorial <https://fintorch.readthedocs.io/en/latest/tutorials/tft/tft.html>`__.

Training a Transformer Model to Predict 1-Minute Stock Prices, Part 2
---------------------------------------------------------------------

A practical Medium tutorial on using a Transformer-style forecasting model, including Temporal Fusion Transformer ideas, for short-horizon stock-price prediction. The post focuses on one-minute stock data and walks through the modeling setup, training workflow, and how forecasts can be interpreted with confidence intervals.

The article is useful as an applied bridge from TFT papers to notebook-level experimentation. Its value is educational rather than evidentiary: it helps readers understand how to structure high-frequency data and model outputs, but it should not be read as proof that one-minute TFT forecasts survive realistic execution costs, slippage, and market-impact constraints.

By Itay Bittan.

`Read the blog post <https://medium.com/@itay1542/training-a-transformer-model-to-predict-1-minute-stock-prices-tutorial-with-code-samples-part-2-0169ed80dfae>`__.

Training a Transformer Model to Predict 1-Minute Stock Prices, Part 3
---------------------------------------------------------------------

The third part of the one-minute stock-price Transformer tutorial continues the practical implementation thread, expanding on architecture choices, data preparation, and code-level details for building a short-horizon market forecasting model.

For systematic traders, the post is most useful as a worked example of how a deep sequence model is wired into a financial time-series workflow. The same caveat applies as with most tutorial material: model fit and attractive plots are not enough for a tradable strategy unless the full pipeline includes walk-forward validation, realistic fills, transaction costs, and a robust signal-to-position mapping.

By Itay Bittan.

`Read the blog post <https://readmedium.com/training-a-transformer-model-to-predict-1-minute-stock-prices-tutorial-with-code-samples-part-3-41cf84841d0b>`__.

FinLLM-KG: Knowledge Graph-Enhanced LLMs for Financial Sentiment Analysis in Algorithmic Trading
------------------------------------------------------------------------------------------------

FinLLM-KG gives a frozen causal LLM company-level facts from SEC 10-K filings at inference time, without updating model weights, so that news sentiment reflects firm context beyond the article. Context arrives as a natural-language company profile or as relevance-ranked factual triples. In a daily 35% long-short S&P 100 portfolio, both variants beat the article-only FinDPO baseline on every reported metric, with top-k triples at a Sharpe of 3.15 against 2.55, at no transaction cost.

The graph is the published FinReflectKG, covering more than 700 companies over fiscal years 2014-2024, with each triple aligned to its EDGAR filing date. Context is limited to the latest 10-K filed strictly before the article, and the score stays undefined if none exists. Claude Haiku 4.5 writes the profiles, and triples are retrieved by cosine similarity with a default of k = 4.

Sentiment from articles on trading day t sets the portfolio at the open of t + 1, held for one trading day and closed at the next open, so returns are open-to-open. The top 35% of ranked companies go long and the bottom 35% short, equally weighted, and companies without sentiment that day are left out.

Table 1 is stated at no transaction cost, with no turnover, slippage or stock borrow figures. The paper reports no train, validation or test split, so all metrics cover one sample period. LLM weights stay frozen here, which limits fitting within the paper (our inference), but the paper does not say what period the FinDPO base model was trained on. It reports no sensitivity to the 35% allocation or k, no significance test on the Sharpe differences and no sub-period results, and it states no limitations.

In the worked Boeing example from 11 March 2020, four retrieved 10-K facts sum to +1.656 and move the score from -0.866 to +0.790, a sign change worth checking against the prompt's instruction to favour current news (our reading).

**Data and code.** Approximately 200,000 financial news articles from February 2015 to June 2021, cut to approximately 160,000 by a BERT-base-NER filter at 98% confidence on the target company, plus daily returns for the 100 S&P 100 companies from Yahoo Finance, 1,672 days per company. Daily inclusion depends on having news and market data, and the paper does not say whether the 100 names reflect historical index membership. The news dataset is not named and the paper links no code repository, so the results cannot be reproduced from the paper alone.

**Key metrics.** The paper reports full-period returns and Sharpe, Sortino and Calmar ratios, none labelled out-of-sample. It reports no maximum drawdown or win rate and does not say whether cumulative returns are compounded.

- Top-k Triples: Sharpe 3.15, Sortino 4.96, Calmar 6.12
- Top-k Triples: cumulative return 329.54%, annualised return 48.69%
- Summary (company profile): Sharpe 3.07, Sortino 4.60, Calmar 6.07
- Summary (company profile): cumulative return 325.06%, annualised return 47.98%
- Baseline (FinDPO, article only): Sharpe 2.55, Sortino 4.12, Calmar 4.38
- Baseline (FinDPO, article only): cumulative return 275.04%, annualised return 40.39%
- S&P 500 benchmark: Sharpe 0.72, Sortino 0.90, Calmar 0.46, cumulative return 94.75%, annualised return 12.77%
- SPY betas of -0.04 to -0.06 for the long-short portfolios, which the authors read as signal alpha rather than market exposure
- Portfolio figures at no transaction cost, with the risk-free rate set to Rf = 0

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2116813671401701459>`__, who says that with a Sharpe ratio of 3.15 the main concerns are potential backtest selection bias, unrealistic trading assumptions and insufficient out-of-sample evidence. The paper does not address these points: the 3.15 is a full-period figure at no transaction cost, with no held-out test period.

By Giorgos Iacovides, Oliver Hannibal, Wuyang Zhou and Danilo Mandic.

`Read the paper <https://arxiv.org/abs/2610.36083>`__

XTX Markets: Algorithmic Trading with Large-Scale Deep Learning
---------------------------------------------------------------

A 41-minute talk by Atlas Wang, Research Director at XTX Markets, at the ICML 2026 workshop "Forecasting as a New Frontier of Intelligence" (6 July 2026). XTX is a London algorithmic trading firm founded in 2015 that runs fully automated, deep-learning-based price forecasts on over 50,000 instruments across equities, fixed income, currencies, commodities and crypto. It trades over $300 billion a day in 35 countries with about 250 employees and makes markets directly to clients. The talk explains why the firm thinks large-scale deep learning suits trading, why it is hard, and which research problems are still open.

Wang frames quant research as learning y = f(x): mid-frequency quants mostly look for more inputs x, high-frequency quants for a stronger function f. Stock price prediction is presented as multivariate time-series forecasting on limit order book, trade and market data, framed as regression or classification, with models ranging from linear regression and XGBoost through LSTMs to transformers. The case for scale is data: about 100 billion quotes on NASDAQ alone from March 2024 to February 2025 across more than 3,300 listed stocks, and 0.71 billion quotes for NVIDIA in 2024. The firm's bet is that stocks share structure through common market factors, so a single foundation model could learn signals that generalise across time and across stocks, even zero-shot to new listings, while overfitting less. Latency is handled by proprietary custom hardware and compilers: private GPUs for training (including a new €1 billion data centre in Finland with H200s and B100s) and custom silicon for deployment.

The difficulties are extreme noise, regime shifts, non-stationarity and data imbalance across stocks and periods. Unlike LLM training there is no good way to clean or curate the data, since no day's market is "cleaner" than another. Open problems listed are data embedding and sampling, model architecture, optimisation (called very important), neural scaling on very noisy data, and distributed training infrastructure.

Four discussion points close the talk:

- Time-series foundation models: time series has no universal structural prior like language or vision. Many LLM-derived time-series models exploit semantic shortcuts, while high-frequency predictive power lies in causal and temporal microstructure dynamics. XTX doubts a generic or text-aligned model transfers to microstructure prediction; an effective model has to encode domain-specific temporal and cross-asset structure.
- Agentic AI for alpha research: public LLM priors fit proprietary trading knowledge poorly. The research pipeline is long and coupled, and reliable intermediate rewards are scarce without full backtests or simulation. Wang leaves open whether agents are ready.
- Evaluation: performance over days or months is almost always statistically unreliable. Short backtests can look persistently profitable and then collapse under a regime shift or tail event, while longer windows add structural drift. The slide uses the public LLM trading contest Alpha Arena (October 2025) as an example of apparent day-to-day profitability.
- Continual learning: no edge is permanent. Signal half-life has shrunk, by perhaps 100 times compared with five years ago by the speaker's guess. Algorithmic market makers now supply about 70-75% of liquidity, so at XTX's scale the firm's own quotes and trades shift the distribution its model learns from ("self-induced drift"). Continual learning is therefore a necessity, but prone to overreacting or catastrophic forgetting.

The talk gives no model details, backtest results or performance numbers. The slides are image-only, 21 frames including step-by-step builds, and are marked "Private & Confidential" by XTX although the recording and slides are publicly posted by ICML on SlidesLive.

By Atlas Wang, XTX Markets.

`Watch the presentation <https://slideslive.com/39084408/xtx-markets-algorithmic-trading-with-largescale-deep-learning>`__.

Intra-day Stock Price Prediction as a Measure of Market Efficiency
------------------------------------------------------------------

A talk at the ICML 2019 AI for Finance workshop by Tucker Balch (J.P. Morgan AI Research and Georgia Tech) and David Byrd (Georgia Tech), titled "Intraday Equity Price Prediction" on the slides. It asks whether the prices of an equity from 9:30 to 15:30 can predict the direction of the day's close, and uses the answer as a probe of market efficiency.

The talk starts from an earlier pattern-matching predictor, ThinkAI, which found the best matching historical day and was deployed on the TDAmeritrade retail platform from 2008 to 2014. Its up/down accuracy was 50% to 55%, profits did not overcome commissions and its efficacy tailed off after 2010. The authors reframe the task as classification with deep learning. The input is a 1x360 vector of minute cumulative market-relative returns, fed through fully connected layers of 180 and 20 units to a softmax that outputs buy or ignore. The data is NYSE TAQ from WRDS (second resolution for 2001 to 2014, millisecond for 2014 to 2018), aggregated into one-minute bars for the 500 highest dollar-volume stocks of the prior 12 months. Training runs in walk-forward cycles with separate training, validation and test windows.

The trading rule classifies all 500 stocks at 15:30 with both a neural network and a logistic regression. Where the two agree, it goes long or short at 15:31, with 50% of capital long and 50% short in equal allocations, and exits at the close. A random classifier is the benchmark. On the slides' charts, both models earn steadily positive cumulative returns from 2003 to mid-2008, reaching roughly 1.0 on the chart axis (read off the plot, not stated in text). From mid-2008 to 2018 the return is flat to slightly negative. The "Why?" slide plots the model's cumulative return, which peaks around 2009 to 2010 and then decays, against the share of volume traded by high-frequency traders, which rises toward 0.5. The speakers' hypothesis is that high-frequency trading made the market more efficient, so that the weak form of the efficient market hypothesis now holds. As next steps they propose testing this in simulation by ramping up HFT volume and richer inputs (order book data, time series as images, CNNs and LSTMs).

**Data and code.** NYSE TAQ from WRDS, a commercial dataset. The talk points to ABIDES, an open-source discrete-event simulator of equity markets with NASDAQ protocol and nanosecond resolution, at https://github.com/abides-sim. No code for the predictor is given.

**Key metrics.** The slides show cumulative-return and daily-return charts only: no Sharpe ratio, drawdown, turnover or transaction costs. The only numbers are the 50% to 55% accuracy of the earlier ThinkAI product and the 500-stock universe.

By Tucker Balch, David Byrd.

`Watch the presentation <https://slideslive.com/38917611/intraday-stock-price-prediction-as-a-measure-of-market-efficiency>`__.

Towards AI Innovation in the Financial Domain
---------------------------------------------

A keynote-style overview at the ICML 2019 AI for Finance workshop (14 June 2019) by Manuela M. Veloso, then Head of J.P. Morgan AI Research, on leave from Carnegie Mellon University. The deck is titled "AI Research @ JPMorgan Chase" and describes how the bank organises AI research and which problems it works on.

The talk sets the scale of the firm (over 80% of Fortune 500 companies as clients, 47 million active digital customers, more than 100 markets, 253,000 employees including 50,000 technologists) and four research themes: agency ("closing the loop" by learning from experience), exposing the internals of AI and ML for explainability, real-time and secure multimodal data with cryptography, and lasting human-AI interaction. A table lists the projects: Mondrian, which processes time-series market data as images; eye-gaze tracking of traders; payments, with 2.5 billion wire transactions from 2016 to 2019 across 258 countries; simulation of multi-player adversarial markets; and secure multiparty computation.

The trading-related content is brief. The simulation project builds an over-the-counter market with market-maker agents that learn optimal policies against investors. Mondrian renders time-series functions as images so that a deep network can classify them as buy or don't buy, and the slide states 95% accuracy on historical S&P 500 data without saying how the test set was chosen or what a trade would earn. Eye-gaze patterns of traders are used to explain activities and behaviour.

The talk is an overview with no method details, code or data. The one performance claim, 95% accuracy for Mondrian, is a classification accuracy with no trading metrics behind it.

By Manuela M. Veloso.

`Watch the presentation <https://slideslive.com/38917185/towards-ai-innovation-in-the-financial-domain>`__.

Foundation Models for Automated Trading
---------------------------------------

A 52-minute ICML 2025 invited talk by Marc Khoury of HRT AI Labs on what it takes to build a foundation model for trading. It starts from first principles for an audience of machine-learning researchers and moves to modelling choices.

The first half explains how a limit order book works. An order is a set of instructions about your intent to trade, and the book is walked through bids and asks, the spread, the mid-price and a market maker's profit and loss. A chart of average US spreads in basis points from 1994 to 2014 (from Credit Suisse) shows them shrinking, and a lemon-market picture illustrates adverse selection: a market maker who quotes both sides loses when the people who trade against them know more.

The second half is about modelling. Trading is cast as turning data into decisions with a supervised model, and the slides plot a smart-versus-fast Pareto frontier of predictive power against inference time. For architecture it contrasts transformers (good for long contexts and parallel on GPUs) with recurrent models (fast inference, poor on long contexts and not parallelisable, which state-space models partly fix), and says they also have different inductive biases. Events arrive irregularly, so the input design groups them into fixed time bins of one minute and embeds each bin, which speeds up training and inference. A one-hour prediction horizon is contrasted with shorter ones, with more capacity but lower signal to noise, more autocorrelation and factor exposure. The punchline of this section is that "all we've done is define (X, y)". The talk then asks whether this is really deep learning: the firm has 20 or more years of market data across equities, futures and crypto worldwide, on the order of 100 TB or a trillion tokens, so the work becomes research on architectures, training dynamics, hyperparameter transfer and inference time, with neural scaling laws as the guide. On the bar for models, it says you have to be superhuman to start. Finally it contrasts the supervised view with reinforcement learning, which has perfect simulators and infinite data in games but imperfect simulators and adversaries in robotics and markets.

The slides contain no performance numbers, datasets or code.

By Marc Khoury (HRT AI Labs).

`Watch the presentation <https://slideslive.com/39043823/foundation-models-for-automated-trading>`__.

FEV-Causal-16: Standardized AutoGluon FEV Evaluation of Causal-FM v2.1 Across 49 Out-of-Sample Tasks
-----------------------------------------------------------------------------------------------------

A benchmark report from Dubstrata on its own Causal-FM v2.1, a 5.69M-parameter multivariate forecasting model that takes 16 input channels in four groups. Q1 is market microstructure: price, realised volatility, order-flow toxicity and funding/basis. Q2 is prediction markets: Polymarket-style consensus probability, conviction and flow. Q3 is "causal knowledge-graph" belief and narrative states. Q4 is macro and cross-asset factors. The model is scored with the open-source AutoGluon FEV evaluation harness on 49 out-of-sample tasks (BTC/USD, XAU/USD and five FX pairs, each at horizons from 5 minutes to 24 hours, 1,960 rolling windows in total). The comparison models are Amazon's univariate Chronos-Bolt-Small (48M) and Chronos-Bolt-Tiny (9M), 16-channel LightGBM and Ridge VAR, AutoETS and AutoTheta. The authors argue that public time-series leaderboards are mostly univariate retail, weather and energy series. Padding a 16-channel model with zeros to run on them would be meaningless, so they built their own financial benchmark instead.

Our summary: the results split by horizon. Up to one hour the Chronos models beat Causal-FM, and at 5 and 15 minutes so does AutoETS (at 5 minutes its MASE skill against a random walk is −1.73%, compared with +6.14% for Chronos-Small). The authors attribute this to the model grouping 5-minute bars into roughly 160-minute blocks. From 4 to 24 hours it edges ahead: at 24 hours SQL skill is +66.22% against +65.23% for Chronos-Small, and MASE skill +19.55% against +17.48%. The model was pretrained only on BTC/USD (November 2024 – June 2026), and the report also tests it zero-shot on gold and FX. On those 42 tasks, Chronos-Small ranks first on aggregate SQL and MASE skill, though Causal-FM's confidence intervals overlap with it. Causal-FM wins individual pairs such as EUR/USD 4h (Diebold–Mariano t = 2.225, p = 0.013), XAU/USD, AUD/USD and USD/ZAR. The ablations are instructive: a numerical variance floor in the instance normalisation inflated quiet EUR/USD 5-minute variance 10.64×, and fixing it lifted SQL skill from −3.26% to +35.58% without retraining. Masking the prediction-market, causal-graph or macro channels changes SQL skill by under one percentage point (+35.58% → about +33%), but cuts pairwise MASE win rates by 9–16 points. Read this critically: it is a vendor's self-published benchmark on an in-house dataset. The leading margins at long horizons are about one percentage point. The model weights and the full dossier are gated behind reviewer approval on Hugging Face, and the 16 input channels come from proprietary data feeds. The page reports no trading backtest (returns, Sharpe or drawdown), only forecast-skill metrics. Its "68.46% 1h directional hit rate" headline banner is not substantiated in the report itself.

Model: the weights are published as `Dubstrata/causal-fm-v2.1 on Hugging Face <https://huggingface.co/Dubstrata/causal-fm-v2.1>`__. The backbone (``TimesFM2DGridBackbone``) is a TimesFM-style patch transformer: d_model 256, 4 layers, 8 heads, feed-forward size 1024 and 5,692,736 parameters in a 22.8 MB fp32 PyTorch checkpoint. It alternates causal attention across 32-bar (160-minute) time patches with full attention across the 16 input channels, and normalises inputs with reversible instance normalisation (RevIN, eps 1e-12). It reads 512 five-minute bars (about 43 hours) and outputs nine quantiles (0.1–0.9) for all 16 channels over 288 steps (24 hours) in one forward pass. Pretraining used 168,192 five-minute BTC/USD bars from 2024-11-10 to 2026-06-17. The BTC evaluation covers June to November 2026, and the gold and FX tasks use an August–November 2026 walk-forward fold. The repository contains the checkpoint, a standalone ``fev.ForecastingModel`` wrapper, a verification script with an anonymised 20-window, z-scored 16-channel fixture and expected checksums, and the full 49-task results CSV, which can be re-aggregated with ``fev.leaderboard()``. Training code and the pipelines that build the 16 input channels (order book, prediction-market cleaning, knowledge-graph extraction and macro data) are not included. Without those, the model can only be run on the bundled fixture, not on new market data. The licence is a proprietary "Dubstrata Gated Research & Institutional Verification License v1.0". It requires manual approval and allows only peer review, benchmark reproduction and due diligence. It forbids commercial use, automated trading, redistributing the weights and using outputs to train competing models without a paid Enterprise licence.

By Muzikayise Khuzwayo (Dubstrata).

`Read the blog post <https://dubstrata.com/research/fev-causal-16-benchmark>`__.

Auto-Alpha: A Framework for Autonomous Factor Research
------------------------------------------------------

A November 2026 paper from StepFun describing an LLM-driven workflow for researching equity factors. An idea agent proposes an economic mechanism and a signal construction; a research agent implements it, runs backtests, inspects diagnostics and revises the code. Separate semantic audits and quantitative screens inform human admission to a Factor Library, while an Experience Library stores conditional lessons from successful and failed investigations. The workflow starts from quantitative research reports and then generates new ideas or refines earlier candidates. This is distinct from the similarly named AutoAlpha evolutionary-search system published in 2020.

The production records start with 120 reports and 120 implementations, yielding 32 admitted factor lineages. Subsequent self-directed research produces 420 implementations and 62 selections: 43 recorded admissions plus 19 candidates that passed the latest batch's Sharpe and correlation screens, whose formal admission status is not supplied. The evaluated snapshot contains 105 factors: 32 report-guided, 43 self-directed and 30 prior or other factors; it excludes the latest batch. More research does not reliably improve a candidate: of 73 recorded parent-child comparisons, 30 improve and 43 decline, with a median change in net long-short Sharpe of -0.139. These are observational production records under changing configurations, without controlled ablations establishing the benefit of report guidance, memory or additional search.

Our reading: the portfolio is a retrospective illustration of selected factors, not a discovery-time out-of-sample test. Factor definitions, directions and admission decisions were developed using historical data that includes the displayed evaluation period. Using only matured return labels to fit rolling combination weights prevents future observations entering that fit, but does not undo hindsight in choosing the factor library. The authors explicitly acknowledge this distinction. Human approval remains part of the workflow, the LLM audit is not proof of timing correctness, and the review process is not enforced as an unbypassable automatic gate.

The portfolio combines daily factor ranks using nonnegative maximum-ICIR weights, fitted every 20 trading days from up to 252 past daily IC observations, with a 126-observation minimum and 10% diagonal covariance shrinkage. It holds the 300 highest-scoring eligible stocks at equal weights and rebalances weekly, executing on the next trading day. Starting capital is RMB 100 million. The model charges 1 basis point on buys and 6 on sells, with a RMB 5 minimum per stock and direction, plus 10 basis points of slippage each way. It includes approximate lot sizes, suspensions and price limits, but no market-impact estimate or participation cap. Stocks receive dividend-adjusted returns while the benchmark is the CSI 1000 price index; there are no matching industry or size constraints, so their return difference does not isolate stock-selection alpha.

**Data and code.** Mainland Chinese A-shares, with market, financial and reference data from Tushare and daily style exposures from JoinQuant. Inputs include daily and intraday prices, order-size flows, quarterly statements and earnings disclosures. The default universe excludes Beijing-listed stocks, ST stocks and listings younger than 60 calendar days. Accounting inputs are filtered by disclosure date. Factor diagnostics cover 2013-01-04 to 2026-11-03; the portfolio covers 2020-01-02 to 2026-11-03. The paper describes example Python implementations, audit records and sanitized ledgers as packaged artifacts, but the inspected `arXiv v1 source archive <https://arxiv.org/src/2611.25732v1>`__ contains manuscript sources, tables and figures, without those example files or a runnable research system. Full task histories, campaign cost and the mapping of deployment labels to underlying models are unavailable. Reproduction requires the underlying data and implementation; we have not rerun the results.

**Key metrics.** Historical figures below describe the retrospectively selected library and include the stated costs where applicable.

- Weekly Top-300 portfolio: annualized return 16.81%, volatility 24.26%, Sharpe 0.763 using a zero risk-free rate, maximum drawdown 32.16%, annualized one-way turnover 19.15 times account value and information ratio 1.552 versus CSI 1000.
- CSI 1000 price-index reference: annualized return 1.71%, volatility 25.12%, Sharpe 0.193 and maximum drawdown 46.71%.
- Library: median one-day Rank IC 0.0301, maximum 0.0651 and median unannualized ICIR 0.530. The combined score has one-day Rank IC 0.0471 and unannualized ICIR 0.947 over the portfolio period.
- Two positions without fresh quotes for more than 60 trading sessions represent 0.53% of terminal account value. Writing them off reduces annualized return to 16.71%; this is a terminal valuation sensitivity, not a historical delisting replay.
- A separate daily rank-weighted long-short diagnostic for the composite reports Sharpe 5.53 and drawdown 2.5%. It does not model borrow availability and is distinct from the weekly long-only account above. No trade win rate is reported.

Mentioned by `Quant Beckman <https://x.com/quantbeckman>`__ in `this discussion <https://x.com/quantbeckman/status/2123659180112310327>`__, who points out that choosing a factor in 2026 and backtesting it in 2020 creates hindsight bias even if its portfolio weight uses only pre-2020 observations. His criticism concerns the research-selection decision, and agrees with the limitation the authors state for their fixed factor-library backtest.

By Hui Cai, Kangcheng Deng, Tianyi Ma, Qixuan Yang, Jiacheng Lu, Rui Sun, Beidi Luan, Jing Li and Zuo Bai.

`Read the paper <https://arxiv.org/abs/2611.25732>`__.

Research Desk: I Tested a 2025 ML Paper on Telecom Customers and SPY
---------------------------------------------------------------------

A post by AlgoEdge Insights, also published as "Random Train-Test Split in Trading: Why ML Backtests Lie". It re-runs the claims of a 2025 systematic literature review on customer-churn prediction (Mamun, "Advancements in Machine Learning for Customer Retention"). The review says ensembles such as random forest and XGBoost consistently beat simpler classifiers, that SMOTE oversampling improves recall, and that validation should respect time. The author tests these claims on the IBM Telco churn dataset the review calls a standard testbed (7,043 customers, 26.5% churn), then applies the same pipeline to an S&P 500 (SPY) crash-prediction task.

On the churn data the simplest model wins. Over 30 random splits, logistic regression has a mean AUC of 0.845, against 0.840 for random forest, 0.833 for XGBoost and 0.822 for a decision tree, and it finishes first in 28 of 30 runs. SMOTE raises recall (random forest from 0.48 to 0.76) but does not improve AUC. Lowering a plain model's decision threshold to the same recall gives equal or better precision for every model except the decision tree, so SMOTE mostly acts as a threshold shift. It also inflates the predicted probabilities: expected calibration error rises from 0.013 to 0.082 for logistic regression and from 0.026 to 0.114 for random forest.

The trading part is the useful one. The SPY task uses 12 price-only features (returns, volatility, drawdown, distance from moving averages, RSI) to predict whether SPY falls 4% or more over the next 21 trading days, which happens on 12.0% of 8,241 days from 1994 to 2026. Because the 21-day labels overlap, a shuffled train-test split puts near-identical neighbouring days in both sets. With a random split XGBoost reaches an AUC of 0.882 and random forest 0.861. With a chronological 70/30 split and a 21-day gap, every model falls to 0.55-0.58, and the more flexible the model, the larger the fall. The random split looked better in 26 of 27 combinations of crash threshold (-3%, -4%, -5%) and cut date. On the honest split, accuracy of 0.85-0.89 does not beat the "never predict a crash" rule (88.9%), and block-bootstrap confidence intervals on AUC (about 0.47 to 0.69) include a coin flip. In a yearly walk-forward test from 2005, the pooled out-of-sample AUC is 0.561-0.588. A model-free rule that simply uses 63-day volatility scores higher, at 0.620. Within single years the average AUC is below 0.5 for every model, which the author reads as the models learning a volatility regime rather than predicting crashes: inside a turbulent year, high volatility often arrives after the drop and before a rebound.

The post ends with a production checklist: start from a regularised logistic-regression baseline; split by time with a gap as long as the label horizon; calibrate probabilities (isotonic or Platt); set the cut-off from costs and payoffs on out-of-fold predictions instead of using SMOTE; require every model to beat a free benchmark in walk-forward testing; and monitor inputs and outcomes with a retrain rule written in advance. The author notes that the population stability index (PSI), a drift measure built for customer tables, gives false alarms on autocorrelated market features: 10 of 12 SPY features exceed the 0.10 threshold. The study covers one asset, one feature set and one crash definition. It does not test cost-sensitive learning, purged cross-validation or sequence models. The Colab notebooks that reproduce the numbers are behind the paid tier.

By Ayrat Murtazin.

`Read the blog post <https://algoedgeinsights.beehiiv.com/p/machine-learning-random-split-leakage-trading-backtest>`__.

Deep Learning with Long Short-Term Memory Networks for Financial Market Predictions
-----------------------------------------------------------------------------------

A paper by Thomas Fischer and Christopher Krauss, published in the European Journal of Operational Research in 2018 (volume 270, issue 2, pages 654-669). It first appeared as FAU Discussion Paper 11/2017. The authors test whether long short-term memory (LSTM) networks, a recurrent neural network designed for sequences, can predict daily stock returns better than models without memory. They reuse the setup of Krauss, Do and Huck (2017): S&P 500 constituents from 1992 to 2015, a target of beating the next day's cross-sectional median return, and a daily long-short portfolio of the top and bottom k stocks. The LSTM sees only one input: a sequence of the last 240 standardised one-day returns. The benchmarks are a random forest (RAF), a feed-forward deep network (DNN) and a regularised logistic regression (LOG). These receive 31 multi-period return features instead. The paper then looks inside the model by profiling the stocks it picks.

Our summary: a widely cited reference for LSTMs in cross-sectional equity prediction, and useful mainly for the analysis after the backtest. The LSTM beats the random forest, the deep network and logistic regression on daily returns and accuracy. A Diebold-Mariano test confirms its forecasts are more accurate. Its picks have a clear profile. Long candidates fell sharply over the last few days, and short candidates rose sharply. Both groups are more volatile than average, have higher beta and have weaker 12-month momentum. In other words, the network largely learned short-term reversal by itself. A simple rule that buys the ten worst and shorts the ten best stocks over the past five days explains about half of the LSTM's daily return variance. Two lessons follow for a systematic trader. First, always compare a deep model with a transparent factor that it may simply be relearning. Second, check the profit over time. Most gains came before 2001. From 2010 to 2015 the LSTM kept capital roughly flat after costs, while the random forest lost money. The strategy also trades its whole book daily, so it is very sensitive to costs. Shorting and liquidity limits in stressed markets are not modelled.

Data and code: the same Thomson Reuters data as Krauss, Do and Huck: daily total return indices for all stocks that were ever S&P 500 constituents, from January 1990 to October 2015, with month-end constituent lists to remove :term:`survivorship bias`. Training uses 750 days and trading the next 250 days, rolled over 23 study periods. That gives 5,750 out-of-sample trading days from December 1992 to October 2015. The LSTM has one layer of 25 hidden units, dropout of 0.1 and 2,752 parameters. It is trained with RMSprop and early stopping (80/20 train-validation split, patience 10, at most 1,000 epochs). Costs are 5 bps per half-turn. The LSTM is built with Keras on TensorFlow and trained on NVIDIA GPUs. The random forest and logistic regression use scikit-learn, the DNN uses H2O, and performance is evaluated in R. No code is published, and the data is commercial.

Key metrics: for k = 10, mean daily returns before costs are 0.46% (LSTM), 0.43% (RAF), 0.32% (DNN) and 0.26% (LOG). After costs they are 0.26%, 0.23%, 0.12% and 0.06%. The logistic regression is no longer significant after costs (t = 1.67), while the LSTM's Newey-West t-statistic is 9.58. Annualised :term:`Sharpe` ratios are 5.83, 5.00, 2.43 and 1.70 before costs, and 2.34, 1.87, 0.52 and 0.10 after costs, against 0.35 for the market. After costs the LSTM returns 82.3% a year with 33.2% volatility, compared with 67.9% for RAF, 24.6% for DNN, 7.1% for LOG and 9.3% for the market. Its :term:`Maximum Drawdown` is 52.3%, the lowest of all models and below the market's 54.7%. The others are 73.3% (RAF), 91.6% (DNN) and 98.8% (LOG). The LSTM classifies 54.3% of its top and bottom stocks correctly, and 55.7% of its trading days are positive after costs. Diebold-Mariano p-values for the LSTM against RAF, DNN and LOG are 0.0143, 0.0037 and 0.0000. Out of 100,000 random long-short portfolios, the best earns 0.05% per day. With 1 USD invested per day, the LSTM's cumulative profit after costs is over 11 USD from 1993 to 2000 (RAF: over 8), and 4 USD from 2001 to 2009 (RAF: 5.6, mostly from the 2008-2009 crisis). From 2010 to 2015 the LSTM is roughly flat, while the RAF loses more than 1 USD. The simple five-day reversal rule earns 0.23% per day before costs and 0.03% after. Regressing LSTM returns on that rule gives R² values of 52.1% for the long leg and 53.6% for the short leg. The remaining alpha is 31 bps per day before costs (19 long, 12 short), or 11 bps after.

By Thomas Fischer and Christopher Krauss. University of Erlangen-Nürnberg.

`Read the paper <https://doi.org/10.1016/j.ejor.2017.11.054>`__

Artificial Intelligence Asset Pricing Models
--------------------------------------------

An NBER working paper (No. 33351, January 2025, revised June 2026) by Bryan T. Kelly, Boris Kuznetsov, Semyon Malamud and Teng Andrea Xu. Large language models rest on two ideas: read each word in its context, and use very many parameters. The paper asks whether the same two ideas improve an asset pricing model. The authors put a transformer inside the stochastic discount factor (SDF). The SDF is written as the maximum-Sharpe portfolio, so the model maps each month's matrix of stock characteristics to portfolio weights. In standard models a stock's weight depends only on its own characteristics. Here an attention layer lets each stock's weight also use the characteristics of other stocks, mostly those with similar characteristics. The authors call this an artificial intelligence pricing model (AIPM). They build two versions. The "linear portfolio transformer" sets weights to (X W X′) X λ and can be estimated in closed form as a ridge regression on three-way characteristic interactions. The nonlinear version stacks up to ten transformer blocks with softmax attention, a feed-forward network and residual connections. It is trained with Adam on a "maximum Sharpe ratio regression" objective, and results are averaged over ten random seeds.

Our summary: the paper builds a clear ladder of models and shows that each step helps out of sample. Using 132 characteristics in a linear SDF raises the out-of-sample :term:`Sharpe` ratio from 1.0-1.8 for classic factor models to 3.60. Linear attention, with the same inputs and still linear, raises it to 3.89. A deep own-asset network (MLP) reaches 4.31, and the ten-block transformer reaches 4.57. The transformer has significant alpha against every model without attention, including the MLP. So the gain comes from sharing information across stocks, not just from depth. Making the MLP and the random-feature model (DKKM) as large as the transformer, about one million parameters, does not change their Sharpe ratios. More transformer blocks help: Sharpe rises from 3.8 with one block (about 100,000 parameters) to 4.6 with ten, and the curve has not flattened. A symmetry decomposition of the linear model shows that its pure cross-prediction part is only 32% correlated with its own-asset part. Observable firm links explain 18% of the variation in the transformer's attention. The significant ones are shared size group, shared liquidity group, patent similarity, same SIC-4 industry and return correlation. A model built only on such links reaches a Sharpe of 3.90, against 4.78 for the transformer on that sample, and each earns alpha against the other. The transformer also prices the factor-timing strategies of Kelly et al. (2023) and Haddad et al. (2020): even the 95th-percentile alpha is insignificant.

For a systematic trader the main idea is portable. Let a stock's position depend on the characteristics of similar stocks, not just its own. That can be tested in any cross-section, including crypto. Caveats: all Sharpe ratios are gross. The paper reports no turnover, transaction costs or capacity. The SDF is a long-short portfolio over the whole universe down to the 1st NYSE size percentile. The authors say much of the performance probably comes from illiquid stocks. Retrained within size groups, the transformer's Sharpe is 4.42 in micro caps but 1.84 in mega caps. All models lose ground after 2002, when the transformer's Sharpe falls to 3.37. The main tests use characteristics before they were published. With point-in-time characteristics the transformer's lead is smaller. The MLP still has significant alpha against the transformer, which points to gains from ensembling. Training the deep models needed a supercomputing grant.

Data and code: monthly U.S. stocks (NYSE/AMEX/NASDAQ, CRSP share codes 10-12) from the Jensen-Kelly-Pedersen (JKP) characteristics dataset, 1963-2022. They keep 132 of 153 characteristics, those with less than 30% missing values. They drop "nano" stocks below the 1st NYSE size percentile and stock-months missing more than a third of characteristics. Each characteristic is rank-standardized to [−0.5, 0.5], and missing values are set to the median, zero. Models are trained on 60-month rolling windows and refit every month, giving out-of-sample returns from February 1968 to December 2022. The nonlinear transformer uses one attention head per block and a feed-forward width of 256. Pricing errors are out-of-sample Hansen-Jagannathan distances on the 132 JKP factors, with Ken French portfolios as extra test assets. Benchmarks are FF6, HXZ, SY, DHS, a linear characteristics SDF (BSV), DKKM random features (25,000 features) and an MLP (two layers of 512 units, about 300,000 parameters). No transaction costs are modelled. The paper does not mention released code. JKP data are on WRDS and jkpfactors.com. The firm-link data came privately from Liu and Moskowitz.

Key metrics: full-sample out-of-sample Sharpe ratios, 1968-2022: FF6 1.01, HXZ 1.77, SY 1.37, DHS 1.21, BSV 3.60, DKKM 3.87, linear attention 3.89, MLP 4.31 and transformer 4.57. HJD pricing errors in the same order are 0.55, 0.42, 0.53, 0.61, 0.15, 0.13, 0.14, 0.13 and 0.09. After 2002 the Sharpe ratios are 0.74, 0.95, 0.73, 0.46, 2.03, 2.41, 2.25, 3.07 and 3.37, and the transformer's pricing error is 0.34 against 0.42 for the MLP. Pairwise alphas use returns scaled to 15% volatility, July 1977 to December 2016. Linear attention against BSV: 0.9% a year (t = 6.8). Transformer against DKKM: 2.4% (t = 12.1). Transformer against MLP: 1.9% (t = 8.4). Transformer against all other models together: 1.3% (t = 7.7). MLP against transformer: 1.2% (t = 4.9). An ex-post long-only combination of models puts 60% on the transformer, 37% on the MLP and 3% on DHS. Its Sharpe is 5.66, against 5.46 for the transformer alone on that sample. Linear attention split: anti-symmetric part 3.10 and symmetric part 3.23. Transformer Sharpe within size groups: mega 1.84, large 2.70, small 3.23 and micro 4.42. With point-in-time characteristics (training from 1985), Sharpe ratios are BSV 2.61, DKKM 3.19, linear attention 2.91, MLP 3.68 and transformer 3.79.

By Bryan T. Kelly (Yale University and NBER), Boris Kuznetsov (EPFL), Semyon Malamud (Swiss Finance Institute, EPFL and CEPR) and Teng Andrea Xu (AQR Capital Management).

`Read the paper <https://www.nber.org/papers/w33351>`__

Seemingly Virtuous Complexity in Return Prediction
--------------------------------------------------

An NBER working paper (No. 34104, August 2025) by Stefan Nagel of the University of Chicago Booth School of Business. It re-examines the market-timing result of Kelly, Malamud and Zhou (2024), "The Virtue of Complexity in Return Prediction", covered above as "Can Machines Time Markets? The Virtue of Complexity in Return Prediction". That paper (KMZ) regresses next-month returns on the CRSP value-weighted index on P = 12,000 random Fourier features (RFF), built from K = 15 predictors: 14 Goyal-Welch variables plus the lagged market return. It uses ridgeless regression and rolling training windows as short as T = 12 months, and gets a profitable out-of-sample timing strategy. Nagel asks whether this performance comes from learning anything in the training data. His method is analytical. When P is larger than T, the ridgeless forecast is a weighted average of the T returns in the training window. Each weight depends on how similar the current predictor vector is to the past ones. When P is much larger than K, RFF dot products converge to a Gaussian kernel. The forecast then becomes a kernel ridgeless regression on the 15 original predictors.

Our summary: with a 12-month window and persistent predictors, the past predictor vector most similar to today's is almost always last month's. The forecast therefore puts the most weight on the most recent returns, which is a momentum rule. When predictor volatility is low, all vectors are closer together and the weights get larger, which adds volatility timing. The KMZ strategy is thus close to a volatility-timed :term:`Momentum` strategy, built mechanically, not learned. Nagel tests this in four ways. First, a simple rule gives positions close to the RFF strategy and slightly stronger performance. The rule puts linearly declining weights on the last 12 monthly returns and divides by the average predictor variance. Adding it as a factor cuts the RFF alpha by about two-thirds and makes it insignificant. Second, he adds a negatively autocorrelated MA(2) component to market returns so that they reverse instead of trend. The RFF method still builds the same momentum positions and earns negative alpha. Third, a wild bootstrap of the predictors removes most of their predictive content but keeps their persistence and volatility pattern. Performance barely changes. Fourth, a calibration shows that with T = 12 and P = 12,000, the achievable Sharpe ratio is tiny even with no noise in returns. KMZ's finding that the strategy "learns to divest" before recessions is explained by volatility timing: predictor volatility rises in recessions. Almost all of the strategy's gains came before the end of the 1970s. The same logic partly carries over to cross-sectional RFF SDFs such as Didisheim, Kelly, Kelly and Malamud. There, however, the higher Sharpe ratios with 360-month windows suggest real learning.

Nagel does not say complex models are useless. He says complexity cannot get past the small number of observations: with T much smaller than P, the regression only sees a T-dimensional slice of the predictor space. For a systematic trader the lessons are practical. Before trusting any heavily overparameterised timing signal, write down what the ridgeless or kernel estimator reduces to. Benchmark it against plain momentum and volatility scaling. Run placebo tests that change the return process, and check whether the model adapts.

Data and code: the paper uses KMZ's replication data: monthly CRSP value-weighted index excess returns and the 15 predictors. It does not restate the sample dates. Its charts end around 2020. Following KMZ, the RFF statistics are averaged over 1,000 draws of the random weights. Unlike KMZ, Nagel does not standardise returns by trailing 12-month volatility. Appendix A shows that step creates a small spurious predictability. Results are repeated for T = 60 and T = 120 in the appendix. This is pure market timing, and no transaction costs are modelled. The paper does not mention released code.

Key metrics: the main tests use T = 12 and P = 12,000, with alphas measured against the CRSP value-weighted market. RFF strategy alpha: t = 2.417, information ratio 0.255 (t = 2.811 and IR 0.296 when standardised as in KMZ). Kernel ridgeless strategy: t = 2.900, IR 0.306. Volatility-timed momentum: t = 3.684, IR 0.388. RFF alpha after adding the kernel strategy as a factor: t = −0.122, IR −0.013. After adding volatility-timed momentum: t = 0.945, IR 0.100. On artificial reversal data: RFF t = −1.835, IR −0.193; kernel t = −1.757, IR −0.185; volatility-timed momentum t = −4.099, IR −0.432. With wild-bootstrapped predictors the RFF strategy still has t = 2.161 and IR 0.228. Adding the momentum factor leaves t = 0.814. With T = 60, RFF t = 1.498, falling to 0.563 with the momentum factor. With T = 120, the figures are 1.391 and 0.573. Calibrated achievable Sharpe ratios, monthly then annualised: about 0.05 monthly for P = 120 (matching KMZ's own c = 10 case). For P = 12,000, 0.005 monthly or 0.017 annualised. For P = 1,200, 0.017 or 0.06. Even with zero noise and P = 12,000, only 0.03 or about 0.10. KMZ's empirical figure is about 0.10 monthly, or 0.30 annualised.

By Stefan Nagel (University of Chicago Booth School of Business and NBER).

`Read the paper <https://www.nber.org/papers/w34104>`__

Machine Learning vs. Economic Restrictions: Evidence from Stock Return Predictability
-------------------------------------------------------------------------------------

Doron Avramov, Si Cheng and Lior Metzker (Management Science 69(5), May 2023, pages 2587-2619; online June 2022) ask whether machine learning stock signals stay profitable under the same economic restrictions that weaken most individual anomalies. These signals look very profitable in the papers that introduced them. The authors replicate four stock-level signals:

- the three-hidden-layer neural network (NN3) of Gu, Kelly and Xiu (GKX);
- the no-arbitrage GAN SDF loadings of Chen, Pelger and Zhu (CPZ);
- instrumented PCA (IPCA) of Kelly, Pruitt and Su;
- the conditional autoencoder (CA2) of Gu, Kelly and Xiu.

They also run the portfolio-level SDF of Kozak, Nagel and Santosh (KNS). Stocks are sorted each month into deciles on each signal, and value-weighted top-minus-bottom portfolios are evaluated. The restrictions come in three steps. The first drops microcaps below the 20th NYSE size percentile. The second keeps only firms with an S&P credit rating. The third also drops rated firms from 12 months before to 12 months after a downgrade. The authors then study turnover and break-even trading costs, performance across market states and after 2001, and which stock characteristics the signals pick.

Our summary: the profits come mostly from hard-to-arbitrage stocks and hard-to-arbitrage periods. After removing microcaps, the value-weighted FF6 alpha falls by 66% for GKX, 71% for CPZ and 48% for CA. After removing distressed firms around downgrades, the falls are 78%, 69% and 94%. No deep learning signal keeps a significant value-weighted FF6 alpha at the 5% level once distressed firms are excluded. IPCA is weaker on the full sample but barely changes in the large-stock subsample, which suggests the nonlinear models get their extra edge from difficult stocks. OLS on the same 920 predictors and an average of the 94 single anomalies shrink by similar proportions. So machine learning is not unusually fragile, and it still beats both benchmarks by a wide margin. Turnover is the second problem. Monthly long-short turnover is 87-98% for GKX, 163-168% for CPZ, 113-119% for IPCA and 148-157% for CA. For large stocks the break-even cost per unit of turnover is 0.26-0.54%, below the 0.64-0.67% average cost from a Brandt et al. (2009) cost model. Most signals therefore leave little alpha after costs. The KNS SDF needs extreme weights: −234% and +190% at the 5th and 95th percentiles of the 94 characteristic portfolios. Restricting the universe reduces these extremes. Profits rise with volatility. The GKX FF6 alpha is an insignificant 0.22% a month when the VIX is low and 1.66% when it is high. There is good news too. Unlike most anomalies, the profit sits mainly in the long leg. The signals still work after 2001 on the full universe. GKX earned positive average returns in crisis months. The long side tilts towards stocks that are small, value, illiquid, old, low-priced, low-beta and medium-term winners, with low asset growth, low issuance and low analyst coverage. Within-industry versions beat across-industry ones.

The authors finish with a backtesting protocol that any systematic trader can use:

- value-weight returns after removing hard-to-arbitrage names;
- report turnover and costs;
- avoid extreme tangency-portfolio positions;
- check performance outside high limits-to-arbitrage periods;
- look at recent years;
- look at the long leg alone.

The same checks apply to crypto cross-sections, where small, illiquid coins play the role of microcaps. Caveats: the downgrade filter looks 12 months ahead, so it is a diagnostic and not a tradable rule. The networks are trained on the full universe, although retraining within subsamples gives similar results. The sample ends in 2017.

Data and code: NYSE/AMEX/Nasdaq stocks from CRSP and Compustat. GKX and CA use 94 firm characteristics, 74 two-digit SIC dummies and 8 Goyal-Welch macro variables with interactions, 920 predictors in all. They train on 1957-1974 and validate on 1975-1986, then test out of sample from 1987 to 2017. Models are refit yearly with an expanding training window, and the GKX forecast is an ensemble of nine networks. That covers 21,882 stocks, 5,117-7,877 per month. CPZ uses 46 characteristics and 178 macro series, with an out-of-sample test from 1992 to 2016 on 7,904 stocks (1,933-2,755 per month). IPCA needs at least 120 months in sample and rolls forward monthly. KNS uses daily returns, estimated from September 1964 to December 2004 and tested from January 2005 to December 2017. Alphas come from the CAPM, Fama-French-Carhart plus Pastor-Stambaugh liquidity, FF5, FF6 and Stambaugh-Yuan models, with Newey-West t-statistics (4 lags). The cost model gives one-way costs of about 1.56% (smallest firms) to 0.91% (largest) in 1987, and about 0.6% to 0.35% after 2002. INFORMS hosts the data files and an online appendix as supplemental material at the DOI below. The underlying data need CRSP and Compustat subscriptions.

Key metrics: GKX value-weighted long-short returns per month: full sample 1.56% (t = 4.53), FF6 alpha 0.92% (t = 4.08). Excluding microcaps: 1.05% (t = 3.24), FF6 alpha 0.31% (t = 1.51). Rated firms only: 1.02%, FF6 alpha 0.43%. Excluding downgrades: 0.72%, FF6 alpha an insignificant 0.20%. The GKX long leg earns an FF6 alpha of 0.77%, the short leg an insignificant −0.15%. CPZ: 2.18% with FF6 alpha 1.87% on the full sample, and 1.08% with 0.55% excluding microcaps. IPCA: FF6 alpha 0.62% full, 0.61% excluding microcaps and 0.43% excluding downgrades. CA2: 0.75%, 0.39% and 0.05%. Annualised :term:`Sharpe` ratios, with returns scaled to 10% volatility, going from full sample to excluding microcaps to excluding downgrades: GKX 0.94, 0.64, 0.45; CPZ 1.23, 0.84, 0.60; IPCA 0.97, 0.98, 0.70; CA 0.78, 0.75, 0.39. The market's full-sample Sharpe ratio is 0.53. Full-sample :term:`Maximum Drawdown` is 35% for GKX, 21% for CPZ and 20% for both IPCA and CA, against 49% for the market. In crisis months GKX averaged 4.10% a month while the market lost 6.95%. Full-sample break-even costs are 0.94% (GKX), 1.12% (CPZ), 0.53% (IPCA) and 0.48% (CA); excluding microcaps they are 0.36%, 0.34%, 0.54% and 0.26%. KNS SDF portfolio out of sample (2005-2017): Sharpe 2.32 with FF6 alpha above 3% a month on the full sample. It falls to 0.98 excluding microcaps, 0.90 for rated firms and 0.83 excluding downgrades. After 2001 the full-universe FF6 alphas are 1.18% (GKX), 1.02% (CPZ), 0.69% (IPCA) and 1.12% (CA).

By Doron Avramov (Arison School of Business, Reichman University), Si Cheng (Whitman School of Management, Syracuse University) and Lior Metzker (School of Business Administration, The Hebrew University of Jerusalem).

`Read the paper <https://doi.org/10.1287/mnsc.2022.4449>`__

Empirical Asset Pricing via Machine Learning
--------------------------------------------

Shihao Gu, Bryan Kelly and Dacheng Xiu compare machine learning methods on a central task of empirical asset pricing: forecasting the expected excess return (risk premium) of individual US stocks one month ahead. The paper appeared in the Review of Financial Studies 33(5), 2020, pages 2223-2273. The version read here is NBER working paper 25398, revised September 2019. Its headline numbers match the published version. The authors fit 13 models to the same panel: OLS with all predictors, OLS with only size, book-to-market and momentum (OLS-3), partial least squares (PLS), principal components regression (PCR), elastic net, a generalised linear model with splines and group lasso (GLM), random forest, gradient boosted trees and feed-forward neural networks with one to five hidden layers (NN1 to NN5). All models are compared out of sample over the same 30-year test period.

Our summary: this is the standard benchmark paper for machine learning in cross-sectional stock selection, and most later work compares against it. OLS with all 920 covariates fails badly out of sample. Shrinkage (elastic net) and dimension reduction (PCR, PLS) make the large predictor set usable. Trees and neural networks do best because they capture interactions between predictors. The GLM uses splines but no interactions, and it does not robustly beat the linear models. Shallow networks beat deep ones. Performance peaks at three hidden layers (32, 16 and 8 neurons) and falls as more layers are added. The tree models choose trees with fewer than six leaves on average. The authors blame the small amount of data and the low signal-to-noise ratio of returns. All methods agree on the most useful predictors. These are price trends (short-term reversal, stock and industry momentum), liquidity (market value, dollar volume, bid-ask spread) and risk (return and idiosyncratic volatility, market beta, beta squared). Stock-level R² is small, but summing stock forecasts into portfolio forecasts averages out noise, so portfolio-level R² is several times higher. A few caveats matter for a trader. All portfolio results are before transaction costs, and neural network long-short portfolios turn over 110% to 130% a month. The equal-weighted results depend heavily on small stocks. Removing stocks below the 20th NYSE size percentile cuts the NN4 equal-weighted Sharpe ratio from 2.45 to 1.69. Out-of-sample R² is measured against a forecast of zero, not the historical mean. The authors say the historical-mean benchmark would add about three percentage points to every model's R². Models are refit once a year, not every month.

Data and code: monthly CRSP returns for all NYSE, AMEX and NASDAQ stocks from March 1957 to December 2016. That is nearly 30,000 stocks, with more than 6,200 a month on average. Excess returns use the Treasury bill rate. The predictors are 94 stock characteristics based on Green et al. (2017) (61 updated annually, 13 quarterly and 20 monthly). Each characteristic is also interacted with eight macroeconomic series from Welch and Goyal (2008), and 74 two-digit SIC industry dummies are added, for 920 covariates in total. The data are split into training (1957-1974), validation (1975-1986) and out-of-sample test (1987-2016) periods. At each annual refit the training window grows by one year and the 12-year validation window rolls forward. Dacheng Xiu's homepage links the characteristics dataset (datashare.zip, updated June 2021) and a GitHub repository (xiubooth/ML_Codes) with the data and MATLAB simulation code. Estimation code for the empirical models is not released.

Key metrics: all figures are out of sample for 1987-2016. Monthly stock-level R² is -3.46% for OLS with all covariates, 0.16% for OLS-3, 0.11% for elastic net, 0.26% for PCR, 0.27% for PLS, 0.19% for GLM, 0.33% for random forest, 0.34% for boosted trees, 0.33% for NN1 and a peak of 0.40% for NN3. For the 1,000 largest stocks it is 0.70% for NN3 and 0.63% for random forest. At the annual horizon it is 3.60% for NN4, 3.40% for NN3 and 2.50% for OLS-3. For bottom-up S&P 500 forecasts the monthly R² is -0.22% for OLS-3, 0.71% for GLM and 1.80% for NN3. Timing the S&P 500 with the neural network forecasts gives an annualised :term:`Sharpe` ratio of 0.77, against 0.51 for buy-and-hold. The table below gives annualised Sharpe ratios of value-weighted long-short decile portfolios.

==========  ======
Model       Sharpe
==========  ======
OLS-3       0.61
PLS         0.72
PCR         0.88
ENet        0.39
GLM         0.76
RF          0.98
GBRT        0.81
NN1         1.17
NN2         1.16
NN3         1.20
NN4         1.35
NN5         1.15
==========  ======

The NN4 portfolio earns 2.26% a month (27.1% a year) at 20.1% annual volatility. Its alpha against the Fama-French five factors plus momentum is 1.76% a month (t = 6.00), with an information ratio of 1.18. With equal weights the NN4 Sharpe ratio is 2.45, against 0.83 for OLS-3. NN4's maximum drawdown is 51.78% value-weighted and 14.72% equal-weighted, against 69.60% and 84.74% for OLS-3. NN4's worst month is -33.03% value-weighted and -9.01% equal-weighted. Neural network portfolios turn over 121% to 127% a month value-weighted. For comparison, a short-term reversal decile spread turns over 172.6% a month.

By Shihao Gu (Booth School of Business, University of Chicago), Bryan Kelly (Yale University, AQR Capital Management and NBER) and Dacheng Xiu (Booth School of Business, University of Chicago).

`Read the paper <https://doi.org/10.1093/rfs/hhaa009>`__

Autoencoder Asset Pricing Models
--------------------------------

Shihao Gu, Bryan Kelly and Dacheng Xiu propose a conditional latent factor model for individual US stock returns. It was published in the Journal of Econometrics 222(1), 2021, pages 429-450. It extends instrumented PCA (IPCA) from Kelly, Pruitt and Su (2019), where factor betas are a linear function of stock characteristics. In this paper the betas are a neural network function of the characteristics instead. The model is an autoencoder made of two networks. The beta network maps each stock's 94 lagged characteristics to K factor betas. The factor network compresses returns into K factors. It takes as input 94 characteristic-managed portfolios plus an equal-weighted market portfolio, and it is a single linear layer, so each factor is a tradeable portfolio. The model has no intercept, so it imposes no-arbitrage: all predictability from characteristics has to come through exposure to risk factors. The variants are CA0 (linear on both sides, close to IPCA) and CA1, CA2 and CA3, which add hidden layers of 32, then 16, then 8 neurons to the beta network. Each is run with 1 to 6 factors. The benchmarks are observable Fama-French factors, static PCA and IPCA, all compared out of sample.

Our summary: this is the asset pricing companion to the same authors' "Empirical Asset Pricing via Machine Learning", using the same data. That paper's best pure prediction model had a monthly stock-level R² of 0.40%. The autoencoder reaches 0.58% while allowing no alpha. The authors take this to mean that characteristics predict returns because they proxy for exposure to compensated risk, not because they capture mispricing. IPCA still explains slightly more of the contemporaneous variation in returns (total R²). The nonlinear autoencoders roughly double IPCA's predictive R² and clearly beat it on long-short Sharpe ratios. Most of the gain comes from the first hidden layer, and deeper beta networks add little. Static models (Fama-French factors and PCA) do badly at the stock level. The authors partly blame refitting only once a year, because stock betas change over time and conditional models capture that change through the characteristics. For a systematic trader the model gives risk exposures and expected returns from one set of characteristic-driven betas. The top inputs by variable importance (K = 5, CA2) are size, one-month reversal, idiosyncratic and total volatility, 6- and 12-month momentum, beta, illiquidity, bid-ask spread and turnover. There are caveats. All results are before transaction costs, and the paper reports no turnover. Equal-weighted Sharpe ratios are much higher than value-weighted ones, which points to small stocks. The sample applies no price or share-code filters and includes financial firms. The factor tangency Sharpe ratios are not implementable, as the authors state themselves.

Data and code: the same dataset as Gu, Kelly and Xiu (2020). It covers monthly CRSP returns for NYSE, AMEX and NASDAQ stocks from March 1957 to December 2016: nearly 30,000 stocks, with more than 6,200 a month on average. The 94 characteristics are lagged by one month (monthly data), four months (quarterly) or six months (annual). Missing values are filled with the cross-sectional median, and each characteristic is rank-normalised to (-1, 1) every month. Training uses 1957-1974, validation 1975-1986 and testing 1987-2016. Models are refit once a year with an expanding training window. Fama-French factors come from Ken French's website. The characteristics dataset is linked from Dacheng Xiu's homepage (datashare.zip). We found no official code for the autoencoder models. The text read here is chapter 2 of Shihao Gu's 2021 University of Chicago PhD dissertation, "Machine Learning in Empirical Asset Pricing". That chapter says a revised version was published in the Journal of Econometrics. The journal PDF is paywalled, so some published numbers may differ slightly.

Key metrics: all figures are out of sample for 1987-2016, individual stocks, monthly. Total R² with six factors is 14.5% for IPCA, 14.3% for CA1, 13.8% for CA2, 12.4% for CA0, 3.9% for PCA and -6.1% for Fama-French. With three factors it is 12.6% for CA2, 13.3% for IPCA and 3.4% for Fama-French. Predictive R² is 0.58% for CA2 (K = 6), 0.56% for CA1 (K = 5) and 0.57% for CA3 (K = 6). IPCA peaks at 0.31% and CA0 at 0.27%. PCA is negative everywhere, and Fama-French is negative from three factors up. On managed portfolios CA2 reaches 1.20%. The table below gives annualised :term:`Sharpe` ratios of long-short decile portfolios sorted on model predictions.

========================  =============  =============
Model                     Equal weight   Value weight
========================  =============  =============
CA2, 6 factors            2.63           1.53
IPCA, 6 factors           2.25           0.96
CA2, 3 factors            2.16           0.92
IPCA, 3 factors           1.26           0.59
Fama-French, 3 factors    -0.40          -0.69
========================  =============  =============

The best value-weighted autoencoder results are 1.53 for CA2 with six factors and 1.51 for CA3 with six factors. The best Fama-French result is 0.18. Pricing errors are measured on 95 characteristic-managed portfolios with five factors, counting alphas with t-statistics above 3.0. The count is 37 for Fama-French five-factor, 27 for PCA, 20 for CA0, 8 for CA1, 8 for CA2 and 9 for CA3. The remaining CA2 alphas are below 7 basis points a month. The factor tangency portfolio, which is not implementable, has an annualised Sharpe ratio of 4.94 for CA3 with five factors, 3.72 for IPCA with six and 0.82 for six Fama-French factors.

By Shihao Gu (Booth School of Business, University of Chicago), Bryan Kelly (Yale University, AQR Capital Management and NBER) and Dacheng Xiu (Booth School of Business, University of Chicago).

`Read the paper <https://doi.org/10.1016/j.jeconom.2020.07.009>`__

Deep Learning in Asset Pricing
------------------------------

Luyang Chen, Markus Pelger and Jason Zhu of Stanford University estimate the stochastic discount factor (SDF) for individual US stocks with deep neural networks. The paper was published in Management Science 70(2), 2024, pages 714-750. It was first posted on arXiv in 2019, and the version read here is arXiv v6 from August 2021. The network is not trained to forecast returns. It is trained on the no-arbitrage condition: the SDF is a portfolio of all stocks whose weights are a neural network function of firm characteristics and macroeconomic states, and it must price a set of conditional test assets. The paper has three main ideas. First, the loss is a GMM-style no-arbitrage moment, not a prediction error. Second, an adversarial network, set up like a generative adversarial network (GAN), picks the characteristic-managed test portfolios that the current SDF prices worst. This builds on Hansen and Jagannathan (1997). Third, an LSTM network compresses 178 macroeconomic series into four hidden economic states. The benchmarks are a linear SDF with the same no-arbitrage objective, both unregularised (LS) and with elastic net (EN), a feed-forward network that forecasts returns in the style of Gu, Kelly and Xiu (FFN), and Fama-French factor models.

Our summary: the main lesson is that an economic constraint improves a flexible model. With the no-arbitrage objective, the GAN model beats the return-forecasting FFN on Sharpe ratio, explained variation and pricing errors. A regularised linear SDF already does about as well as the FFN. Nonlinearity matters mostly through interactions: in isolation, the SDF weight is close to linear in most characteristics. Test assets matter too. An SDF fitted on the adversarially chosen test assets has a 20% higher Sharpe ratio than one fitted on individual stock returns alone. Feeding all 178 raw macro series into any model makes it worse. Using the four LSTM states raises the GAN Sharpe ratio by about 10% compared with using no macro data. Using only unconditional moments lowers it by about 20%. For the GAN, the most important characteristics are short-term reversal, standardised unexplained volume and 12-month momentum, and all six characteristic groups appear in its top 20. The FFN relies mostly on trading-friction and past-return variables, which suggests it mainly fits illiquid small stocks. In a footnote the authors say the high equal-weighted long-short Sharpe ratios of GKX-style forecasting networks fall by about half with value weights. The SDF is a tradeable long-short portfolio, but performance drops on large stocks. Only stocks with all 46 characteristics are used. The paper reports turnover but no returns net of transaction costs. Its friction tests only set weights to zero for illiquid stocks without refitting the model, and the authors call the results lower bounds. The estimated structure is stable over time. A model fitted on 1967-1986 works in 1992-2016, refitting yearly on a rolling window helps only a little, and refits with different tuning parameters give SDFs correlated above 80%.

Data and code: monthly returns of all CRSP stocks from January 1967 to December 2016. There are about 31,000 stocks in total, of which about 10,000 have all 46 characteristics. The characteristics come from the Kenneth French data library and Freyberger, Neuhierl and Weber (2020), and are converted to cross-sectional quantiles each month. The 178 macro series are 124 FRED-MD series, the cross-sectional medians of the 46 characteristics and 8 Welch-Goyal predictors, all made stationary. Training uses 1967-1986, validation 1987-1991 and testing 1992-2016. The risk-free rate is the one-month Treasury bill from the French library. The data are on Markus Pelger's Stanford research page and in the Management Science supplemental material. The paper does not link code. A public GitHub repository, jasonzy121/Deep_Learning_Asset_Pricing, appears to belong to co-author Jason Zhu (the account name matches his Stanford email). It provides a TensorFlow 1.12 / Python 3.6 notebook with datasets and trained checkpoints on Google Drive. First author Luyang Chen's repository, LouisChen1992/Deep_Learning_in_Asset_Pricing, shows the empirical results.

Key metrics: all figures are for the 1992-2016 test period. The table below gives the SDF portfolio's :term:`Sharpe` ratio, the explained variation of individual stock returns and the cross-sectional R² of individual stocks. Sharpe ratios are monthly.

=====  ===============  ==================  ==================
Model  Monthly Sharpe   Explained var. (%)  Cross-sect. R² (%)
=====  ===============  ==================  ==================
GAN    0.75             8                   23
EN     0.50             4                   19
FFN    0.44             4                   15
LS     0.42             3                   14
=====  ===============  ==================  ==================

The paper rounds the annual Sharpe ratios to 2.6 for GAN, 1.7 for the linear model, 1.5 for FFN and 0.8 for the Fama-French five-factor model, whose test-period monthly figure is 0.22. On all 46 value-weighted anomaly decile-portfolio sets, GAN has a cross-sectional R² of 0.90 or higher. On large stocks the monthly Sharpe ratio falls. For stocks above 0.001% of total market cap (about the 1,500 largest) it is 0.41 for GAN (about 1.4 a year), 0.30 for FFN, 0.15 for EN and 0.13 for LS. For stocks above 0.01% (about the 550 largest) it is 0.26 (about 0.9 a year), 0.24, 0.23 and -0.06. The annual GAN Sharpe ratio stays at 1.73 after dropping the smallest 40% of stocks, 2.07 after dropping the 40% with the widest bid-ask spreads and 1.87 after dropping the 40% with the lowest turnover. Average turnover with weights normalised to an L1 norm of 1, long then short leg, is 0.40 and 1.02 for GAN, 0.65 and 1.27 for FFN, 0.35 and 0.84 for EN, and 0.24 and 0.61 for LS. A rolling 240-month refit raises the GAN monthly Sharpe ratio to 0.88. Four independent re-estimations give 0.72 to 0.77. Decile portfolios sorted on SDF beta line up almost exactly with average returns, with R² of 0.97. Their 10-1 spread has a Fama-French five-factor alpha with t = 9.96 in the test period.

By Luyang Chen (Institute for Computational and Mathematical Engineering, Stanford University), Markus Pelger and Jason Zhu (Department of Management Science & Engineering, Stanford University).

`Read the paper <https://doi.org/10.1287/mnsc.2023.4695>`__

Can LLM-based Financial Investing Strategies Outperform the Market in Long Run?
-------------------------------------------------------------------------------

Weixian Waylon Li, Hyeonjun Kim, Mihai Cucuringu and Tiejun Ma (University of Edinburgh, Sungkyunkwan University, UCLA and University of Oxford) ask whether LLM trading agents keep their reported edge when tested over longer periods and more stocks. The paper was first posted to arXiv in May 2025. It was published in the Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD 2026, Datasets and Benchmarks Track, oral), pages 2711-2722. The version read here is arXiv v6 from June 2026. Published LLM traders are often tested over a few months on a handful of well-known stocks. The authors build FINSABER, a backtesting framework with 20 years of prices, news and filings, point-in-time S&P 500 membership that includes delisted stocks, and rolling-window tests. They compare two open-source LLM agents, FinMem and FinAgent, with rule-based strategies, ARIMA and XGBoost forecasters, and four deep reinforcement learning agents from FinRL (A2C, PPO, SAC and TD3).

Our summary: the authors first rerun the setup in which the LLM agents were shown to work: TSLA, NFLX, AMZN and MSFT from October 2022 to April 2023. Even there the evidence is mixed. An LLM agent has the best Sharpe ratio on TSLA and NFLX, but XGBoost and ARIMA are best on AMZN and MSFT. Over 2004-2024 on the same four stocks, the LLM agents lead on annual return only for TSLA, and buy and hold or simple rules match or beat them on the others. The main test is a "composite" setup. Each year a selector picks a few stocks, five in the examples given, from that year's S&P 500 membership. The selectors are random choice, 100-day momentum skipping the last 21 days, lowest recent volatility and the FinCon selection agent. Each timing strategy then trades each picked stock on its own, long only, and results are averaged across stocks. Buy and hold beats both LLM agents on :term:`Sharpe` ratio under all four selectors, and paired t-tests reject equal performance. Neither LLM agent earns significant CAPM alpha. When years are split into bull, sideways and bear markets, the LLM agents are too cautious in bull years and lose heavily in bear years. The FinRL agents never beat buy and hold on Sharpe ratio in the composite tests. But the best RL agent beats both LLM agents under every selector. RL agents do best on low-volatility stocks, which the authors read as a strong dependence on the quality of the stock list. For a systematic trader, the paper is a template for testing any ML, RL or LLM trader. Use a long sample and a point-in-time universe with delisted names, roll the windows forward, charge costs and always include buy and hold and simple rules. It is also a warning: FinMem's reported Sharpe of 2.68 on TSLA falls to 0.93 when rerun on the same period, and a two-month extension turns other reported gains into losses. Caveats: the tests use daily US stocks, long-only single-stock timing and no crypto. Results are averages over stocks traded separately, not portfolio returns. The RL agents run with default settings and no tuning, including learning rates of 2e-2 for SAC and 3e-2 for TD3. The rule-based strategies are not tuned either. The LLMs may have seen test-period data during pretraining, which would favour them. The text says FinAgent halves the bear-market shortfall relative to buy and hold, but its bear-year Sharpe ratio of −0.38 is below buy and hold's −0.28. Appendix B.1 names FinMem and FinRobot as the open-source LLM investors, while the experiments use FinMem and FinAgent.

Data and code: daily prices for over 7,000 US stocks from 2000 to 2024, including delisted former S&P 500 members. News comes from the FNSPID dataset: 15.7 million items on 4,775 S&P 500 companies from 1999 to 2023. 10-K and 10-Q filings for Russell 3000 companies come from SEC EDGAR through SEC-API. The four-stock tests use 2-year windows stepped by 1 year, with up to 3 years of prior data for training. The composite tests use 1-year windows stepped by 1 year, with up to 2 years of prior data. All runs cover 2004 to 2024. Costs follow Moomoo's US commission of $0.0049 per share with a $0.99 minimum per order. The risk-free rate is 3%. Both LLM agents run on GPT-4o-mini by default, and GPT-4o is also tested in the replication. The framework is built on Backtrader, with RL agents from FinRL. Code and data are on `GitHub <https://github.com/waylonli/FINSABER>`__ and use only public sources. LLM API costs for the low-volatility composite run were $198.24 for FinAgent and $31.79 for FinMem. The authors put the full composite set at about $700.

Key metrics: in the original period, FinMem's reported TSLA result was a Sharpe ratio of 2.679 and a cumulative return of 61.78%. The rerun gave 0.927 and 19.94% with GPT-4o-mini, and 0.404 and 5.31% with GPT-4o. Extending a reported period by two months moved FinMem's MSFT cumulative return from 23.26% to −22.04%, and its Sharpe ratio from 1.440 to −1.247. Its NFLX Sharpe ratio moved from 2.017 to −0.478. Over 2004-2024, buy and hold had Sharpe ratios of 0.630, 0.622, 0.551 and 0.461 on TSLA, NFLX, AMZN and MSFT. FinMem had 0.641, 0.293, 0.188 and 0.203, FinAgent 0.546, −0.511, 0.389 and 0.301, and PPO 0.469, 0.541, 0.505 and 0.344. The table below gives Sharpe ratios in the composite setup for 2004-2024. The selectors covered 91, 84, 63 and 80 distinct stocks.

==============  ========  ========  ==============  ===============
Strategy        Random 5  Momentum  Low volatility  FinCon selector
==============  ========  ========  ==============  ===============
Buy and hold    0.315     0.384     0.703           0.389
ARIMA           0.255     0.542     0.325           0.532
A2C             0.086     0.105     0.421           -0.004
PPO             0.179     0.185     0.514           0.132
SAC             0.097     0.195     0.402           0.180
TD3             0.173     0.186     0.269           0.130
FinMem          -0.253    0.025     -0.228          -0.292
FinAgent        0.094     0.104     0.241           -0.076
==============  ========  ========  ==============  ===============

Under low-volatility selection, buy and hold returned 7.90% a year with a :term:`Maximum Drawdown` of −14.15%. PPO returned 5.81% with a −8.76% drawdown, and A2C 4.62% with −4.43%. Under momentum selection, FinAgent had the highest annual return of any strategy at 13.95%, against 13.26% for ARIMA and 9.92% for buy and hold. Paired t-test p-values for buy and hold against FinMem were 3.0e-6, 4.0e-5 and 4.0e-6 under random, momentum and low-volatility selection. Against FinAgent they were 7.7e-4, 0.0117 and 5.9e-4. Under momentum selection, FinMem's CAPM alpha was −1.34% (beta 0.518, p = 0.477) and FinAgent's was 6.57% (beta 0.758, p = 0.345). Under low-volatility selection, the alphas were −1.04% and −0.20%, with betas of 0.199 and 0.354. Bull years have an S&P 500 return of at least +20% and bear years at most −20%. Buy and hold had an average Sharpe ratio of 0.61 in bull years, 0.48 in sideways years and −0.28 in bear years. FinAgent had 0.12 in bull and −0.38 in bear years, and FinMem −0.19 and −0.97. ATR Band, Turn of the Month and ARIMA had a positive Sharpe ratio in every regime. No active strategy beat buy and hold in bull years.

By Weixian Waylon Li and Tiejun Ma (Artificial Intelligence and its Applications Institute, School of Informatics, University of Edinburgh), Hyeonjun Kim (Global Finance Research Center, Sungkyunkwan University) and Mihai Cucuringu (Department of Mathematics, University of California, Los Angeles; Department of Statistics and Oxford-Man Institute, University of Oxford).

`Read the paper <https://doi.org/10.1145/3770854.3785702>`__

Intraday Characteristics and the Cross-Section of Intraday Stock Returns
------------------------------------------------------------------------

Fred Liu (University of Guelph) and Lars Stentoft (University of Western Ontario) (SSRN working paper 7758639, December 2026) study which intraday signals predict the next five minutes of US stock returns, and whether the predictability survives the bid-ask spread. They build 187 signals from the market microstructure, asset pricing and financial econometrics literature. These comprise 174 firm-level "intraday characteristics" in ten groups (past returns, order flow, off-exchange and odd-lot trading, spreads, liquidity, quoted depth, intraday risk, realized and systematic risk, trading activity, and seasonality and calendar) plus thirteen calendar variables. They predict five-minute returns from 2005 to 2025 for an average of 2,099 stocks a day. They test each signal on its own with quintile sorts and Fama-MacBeth regressions, then combine all 187 with sixteen linear and nonlinear machine learning models estimated strictly :term:`out of sample <Out-of-sample testing>`. Finally they ask whether the after-cost profits come from informed trading or from compensation for :term:`liquidity provision`.

Our summary: single signals are almost all significant before costs. 138 of 174 quintile long-short returns pass a Bonferroni threshold for 174 tests. Short-term reversal is the strongest negative signal and total :term:`order book imbalance` the strongest positive one: a deeper bid side predicts a price rise. Once lagged returns are controlled for, :term:`order flow <Order flow imbalance>` flips sign from reversal to continuation. A cost-adjusted regression, which zeroes any move smaller than the round-trip effective spread, separates informative signals from tradeable ones. Reversal keeps only 42% of its coefficient and odd-lot retail reversal 18%, while depth imbalance keeps 77%. The combined models are trained on a rolling twelve months with one validation month and predict the next month, for 252 out-of-sample months. They include OLS, ridge, lasso, elastic net, PCR, random forest, gradient-boosted trees, neural networks with one to five hidden layers, and median ensembles. The trading rule is a sign portfolio: long positive forecasts and short negative ones, but only when the forecast exceeds the stock's round-trip :term:`effective spread <Bid-Ask Spread>`, which is then charged against the position. Positions are equal-weighted and every position is closed and re-paid at the spread each interval. The nonlinear models clearly beat the linear ones after costs, and net Sharpe ratios rise with network depth, which the authors relate to Kelly, Malamud and Zhou's "virtue of complexity". A simple autoregressive model turns a 53.6% gross monthly long-short return into −0.3% net, so bid-ask reversal by itself cannot be traded. Shapley values rank past returns, quoted depth and order flow as the most important signal groups. Double sorts tie the after-cost profits more to the compensation and risk of liquidity provision (realized spread, order-imbalance volatility) than to informed trading. Profits concentrate in small, illiquid, volatile stocks with slow price response and few analysts. The long leg's edge after buying fades within 20 minutes, while the short leg's edge after selling lasts the full 30 minutes tested.

For practitioners, this is an academic benchmark for "mid-frequency" stock trading at minutes-long holding periods, which the authors note proprietary firms have moved into. The headline Sharpe ratios need careful reading. The cost model charges only the effective spread of a small trade and ignores the price impact of larger orders and strategy capacity, which the authors list as their main limitation. The profits sit exactly where that omission matters most: in the most liquid tercile by effective spread the net strategy earns only 3.82% a month, against 62.27% in the least liquid. The sample admits any stock with a previous close of at least $1. Returns are summed across 76 rebalances a day, and the monthly figures are sums of equal-weighted long and short legs, not returns on capital. In practice the result is closer to "public TAQ data contains a liquidity-provision signal in small caps that survives the quoted spread" than to a deployable 7-Sharpe strategy. The robustness checks still matter: a one-second execution delay changes net returns by under one percentage point, and midquote returns, which remove the bid-ask bounce, raise net profits.

Data and code: the paper uses Daily TAQ trades, quotes and NBBO from December 2003 to December 2025, cleaned following Holden and Jacobsen (2014) and aggregated to a stock-second panel. That is over 80 TB of raw compressed data and about 20 TB at one-second resolution. Building the signals took about a calendar year on an 864-core cluster, roughly $227,000 of cloud computing at on-demand prices. CRSP supplies identifiers, shares outstanding and prices. The universe is US common stocks listed on NYSE, AMEX or Nasdaq with a previous close of at least $1 and at least twenty nonzero one-second returns in the interval. Forecasts are made at 76 times a day, from 9:40 to 15:55. Random forests use 300 trees and gradient-boosted trees 1,000, with depth tuned. The appendix documents every signal and its source paper. Both TAQ and CRSP require a WRDS subscription, and no code release is mentioned.

Key metrics: out-of-sample R² at five minutes is 1.12% for gradient-boosted trees, 1.02% for random forest, 0.67% to 0.86% for neural networks, 0.91% for the nonlinear median and 0.12% for the autoregressive benchmark. Gradient-boosted trees fall to 0.45% at 30 minutes. Before costs, the nonlinear-median quintile long-short earns 92.1% a month (t = 28.7), about 5 to 6 basis points per five-minute interval, and the five-layer network reaches a :term:`Sharpe` ratio of 8.39. The best single signal, total depth imbalance, earns 21.32% a month with a Sharpe ratio of 7.81. Net of spreads, the five-minute sign strategy earns 20.2% a month with a Sharpe of 5.63 for the one-layer network and 28.0% with 7.14 for the five-layer network. Random forest earns 27.3% with 6.72 and gradient-boosted trees 24.7% with 5.59. The nonlinear median earns 28.6% with 7.69 and the all-model median 25.2% with 7.85. The best linear model, PCR, earns 7.9% with 3.06, and the autoregressive model −0.3%. At 30 minutes the nonlinear median earns 7.6% a month with a Sharpe of 3.79, random forest 9.0% and gradient-boosted trees 8.4%. Six-factor alphas are within 0.5 percentage points of raw net returns. A one-second latency cuts gross returns by 9% to 12% and moves net returns by under one percentage point. On midquote returns the nonlinear median earns 34.0% with a Sharpe of 8.19. Net return differences across terciles are 21.77% a month for realized spread, 28.89% for order-imbalance volatility, 6.41% for permanent price impact and 19.55% for price delay. R² is 0.40% on earnings days against 0.90% on other days.

By Fred Liu (Department of Economics and Finance, Lang School of Business and Economics, University of Guelph) and Lars Stentoft (Department of Economics and Department of Statistical and Actuarial Sciences, University of Western Ontario).

Mentioned by Fred Liu in `this discussion <https://www.linkedin.com/posts/fred-liu-15b962b2_midfrequencytrading-algorithmictrading-ai-share-7536622085868019713-khIK/>`__, who presents the paper as showing what public trade and quote data and standard machine learning deliver at five minutes, the fast end of the minutes-to-days horizon that proprietary trading firms have moved into beyond high-frequency market making. He highlights the 1.12% R² for gradient-boosted trees, net Sharpe ratios rising with network depth to 7.14, and profits concentrated in small, illiquid, volatile stocks. He describes the paper as nine years of work, drawing on SoFiE summer schools in machine learning and market microstructure.

`Read the paper <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7758639>`__

Hierarchical Machine Learning for Global Macro Trading Strategies
-----------------------------------------------------------------

A Macrosynergy research post that estimates how macro trading factors relate to future returns at three levels: individual countries, groups of similar countries, and a global panel. Cross-validation decides how much weight each level gets. According to the post, this weighting acts as a form of :term:`regularization`, balancing the bias of one common global model against the variance of separate country models.

Our summary, based on Ralph Sueppel's announcement and the open-source implementation, because the post itself was not available to us: the method is the ``HierarchicalRegression`` class in the Macrosynergy Python package. It is a linear panel model whose loss adds up each country's mean squared error. Three penalties are added: one pulls each country's coefficients towards its group's, one pulls each group's towards the global coefficients, and a ridge-style penalty shrinks the global slopes towards zero. The three penalty strengths are hyperparameters chosen by cross-validation. Large values collapse the model to a pooled global regression (high bias, low variance), and small values approach separate country-by-country regressions (low bias, high variance). Groups can be set by hand, for example developed and emerging markets. They can also be formed at fit time by hierarchical clustering of the countries' return correlations, a feature added to the package in December 2026. The model extends Macrosynergy's earlier two-level "global-local" method (``GlobalLocalRegression``) by adding the group level. For macro traders, the practical point is that country panels are often too short for separate models, while one pooled model ignores real differences between countries. Learned partial pooling is a principled way to fit country-specific factor loadings without :term:`overfitting`. We could not check the post's data, markets, sample period or backtest results, so none are summarised here.

Data and code: the implementation is open source in the `macrosynergy package <https://github.com/macrosynergy/macrosynergy/blob/develop/macrosynergy/learning/forecasting/linear_model/hierarchical.py>`__ (``macrosynergy.learning``), with unit tests. Macrosynergy's research typically uses its JPMaQS macro-quantamental indicators, which need a data licence. The datasets used in this post are not known to us.

Key metrics: not available, because the post could not be retrieved.

Mentioned by `Ralph Sueppel (Macrosynergy) <https://x.com/macro_synergy>`__ in `this discussion <https://x.com/macro_synergy/status/2131664854385627361>`__: "Hierarchical learning estimates the relationship between macro trading factors and future returns at three levels: individual countries, groups of similar countries, and a global panel. Cross-validation determines how much weight to give each level."

By Macrosynergy.

`Read the article <https://macrosynergy.com/research/hierarchical-machine-learning-for-global-macro-trading-strategies/>`__

Large and Deep Factor Models
----------------------------

The paper explains what a deep neural network does when it is trained to maximise the :term:`Sharpe` ratio of a stock portfolio. The authors show that such a network is equivalent to a very large factor model, with one factor for each network parameter. They call the link between the two the Portfolio Tangent Kernel.

Our summary: the paper separates two jobs that a network does at once. The first is finding useful combinations of stock characteristics, and the second is deciding how much weight to give each one. Trained networks are good at the first and less good at the second. Taking the features the network has learned and calculating the weights with a direct formula works better than using the network's own output. That is a cheap step to try on any model trained on the Sharpe ratio. Depth matters too: networks with one hidden layer did poorly.

Data and code: monthly US stock returns and 132 characteristics for 1963-2024 from the open `JKP dataset <https://jkpfactors.com/>`__, with a rolling 60-month training window. We did not find a code release for this paper.

Key metrics, out-of-sample Sharpe ratios:

- All stocks: 3.8 for a network with two hidden layers and about 100,000 parameters, against 3.7 for a benchmark built from 25,000 random features.
- Largest ("mega") stocks: 1.6 with the learned features and direct weights, against 1.3 for the benchmark.
- Large stocks: 1.9 against 1.6.

The paper does not discuss trading costs. The much higher figure for all stocks includes small and micro-cap companies, which are expensive to trade, so the results for the largest stocks are the more realistic guide. These figures come from the June 2026 version, which differs substantially from the 2024 original.

By Bryan Kelly, Boris Kuznetsov, Semyon Malamud, and Yuan Zhang.

`Read the paper <https://arxiv.org/abs/2402.06635>`__

Finance-Grounded Optimization For Algorithmic Trading
-----------------------------------------------------

The paper compares many training losses for trading models on the same data: squared error, profit, the :term:`Sharpe` ratio, several forms of :term:`maximum drawdown <Maximum Drawdown>`, and combinations with a turnover penalty.

Our summary: it is a useful catalogue for anyone choosing a loss function. Two ideas stand out. The Sharpe ratio does not change when all positions are doubled, so a model trained on it can drift to extreme sizes. The authors multiply it by the forecast error to prevent that. They also suggest a turnover "band", which penalises trading only when it is above or below a target range.

Data and code: daily data for 61 cryptocurrencies from Binance. The coins had to be listed by 2021 and still trading, which adds :term:`survivorship bias <Survivorship bias>`. The `dataset <https://www.kaggle.com/datasets/kkhubiev/cryptotrading>`__ and `loss functions <https://www.kaggle.com/code/kkhubiev/finance-grounded-loss-functions>`__ are on Kaggle.

Key metrics, before trading costs:

- Single strategies, mid-2024 to mid-2025: an LSTM trained on the logarithm of maximum drawdown has a Sharpe ratio of 1.76 and a 6.4% drawdown. The plain Sharpe loss gives 1.36 and squared error -0.46.
- Linear regression had the highest Sharpe ratio in the main table, 2.10, but with very high turnover.
- Combining 20 signals: 7.69 for the best loss, against 2.59 for equal weights.

The authors say that Sharpe ratios above 7 come mostly from frequent trading without costs. The rankings are also unstable. Adding the turnover band to the logarithmic drawdown loss gives the best result when combining signals, but a Sharpe ratio of -0.45 as a single strategy. Treat the paper as a source of ideas to test, not as proof that one loss is best.

By Kasymkhan Khubiyev, Mikhail Semenov, Irina Podlipnova, and Dinara Khubieva.

`Read the paper <https://arxiv.org/abs/2509.04541>`__

Outliers - A Deep Dive (PART 1)
-------------------------------

The first of two articles on extreme values in market data. This part treats them as a problem to detect and control. It is for researchers who fit regressions or other models to returns and find that a few points dominate the result.

Our summary: the author advises looking at outliers before removing them. Plots, extreme percentiles and quantile regression help to show how many there are, and whether they follow the same pattern as the rest of the data. If they do, they may be the most valuable points. If not, they should be softened in the main model and studied on their own. For softening, the author usually caps extreme values, a step known as winsorising. They compare this with log, median-based and other scaling methods, noting that min/max scaling makes outliers stand out more. On modelling, they favour ridge regression, a form of :term:`regularization` that shrinks weights without dropping inputs, because weak features should be rejected during research. They also explain why squared-error regression gives extreme points extra influence, and why absolute error is often more robust.

The article is a survey of techniques with practical opinions. It has no dataset and no comparison of results, so statements about what works better out of sample rest on the author's experience. Which method suits a given signal remains something to test.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, May 26, 2023.

`Read the blog post <https://www.algos.org/p/outliers-a-deep-dive-part-1>`__.

Automating Alpha Pt.1 - The Overview
------------------------------------

The first part of a paid series on automated alpha discovery, where software searches for trading signals instead of a researcher writing each one by hand. It gives an overview for quantitative researchers and developers before the later, more detailed parts.

Our summary: a trading system can be seen as a chain from data to signal, forecast, portfolio and order. The author recommends automating mainly the signal step, because searching over every step at once gives too many ways to fit noise. A formula can be stored as a tree of data and operations, which a computer can change piece by piece. Larger graphs can describe a whole strategy, and flow charts suit rule-based systems. These structures are also useful for building and deploying strategies by hand.

The article separates learning from historical data, which suits slower strategies, from learning through market feedback, which suits :term:`market making <Market making>` and other cases where getting an order filled affects the outcome. It also suggests starting from simple, well-understood signals instead of searching blindly.

No strategy performance is reported. The author expects live results to fall well short of the :term:`in-sample <In-sample testing>` result, and says that controlling complexity matters more than clever search methods. They also assume that anything a standard search finds in common data has already been found by others. A useful warning is that manual researchers can cause the same :term:`overfitting <Overfitting>` by repeatedly changing a failed idea, usually without counting their attempts.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, May 22, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/automating-alpha-pt1-the-overview>`__.

Automating Alpha Pt.2 - Best Practices
--------------------------------------

The second part of a paid series on automated alpha discovery. It collects practical advice for researchers who use genetic algorithms, a search method that repeatedly combines and changes candidate formulas, to find trading signals. It assumes knowledge of the first part.

Our summary: the search should be given as much market knowledge as possible, so that it does not waste effort on poor formulas. Inputs should be made comparable between assets, since a raw price difference mainly shows which share has the higher price. Common data and operations should be tried more often than obscure ones. Known effects such as :term:`momentum <Momentum>` make better starting points than random formulas. Unrelated types of data are usually better searched separately.

The central recommendation is breadth over depth. Many simple signals with low correlation can combine into a strong portfolio, while a small group of complex signals with impressive test results is more likely to be :term:`overfitted <Overfitting>`. Each signal should be judged by what it adds to the whole. For long histories, the author also suggests giving recent data more weight, because signals fade over time.

The article offers rules of thumb without experiments or performance figures, so readers cannot see how much each one helps. The author is clear that automation does not create an edge in well-studied data. It mainly saves time for teams that already have unusual data. Our reading is that the number of formulas tried should also be recorded, for example to calculate a :term:`deflated Sharpe ratio <Deflated Sharpe ratio>`, which adjusts a result for repeated testing.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, June 18, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/automating-alpha-pt2-best-practices>`__.

Sentiment Alpha - Practical Bits
--------------------------------

A free, practical companion to the author's earlier article on sentiment and news data. It shows developers how to collect text from a news service, Twitter and Reddit in :term:`Python`, and how to turn it into a trading input.

Our summary: finding useful data matters more than the choice of analysis tool. A trader can study a small, important source in great detail, or gather a large dataset that few others have examined. Beyond social media, the author points to sources such as employee reviews, customer reviews and property listings, which may say something about a company or sector.

Three levels of :term:`sentiment analysis <Sentiment analysis>` are compared. A basic library is very fast but performed poorly in the author's view. A simple check for whether a large account mentioned a ticker needs no sentiment score at all. A large language model understands context better, but is slower and costs more. For the last option, the article explains how to define the model's role, restrict its answers to fixed labels and tell it to ignore promotional posts.

There is no :term:`backtest <Backtest>`, accuracy measurement or profit figure, so the usefulness of the signals is not shown. Services and prices date from September 2024. Some suggestions, including the use of extra accounts to avoid data limits and unofficial access to a chatbot, may breach the providers' terms. Trading ahead of followers in pump-and-dump groups, which the article mentions as a data source, carries legal risk.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, September 21, 2024.

`Read the blog post <https://www.algos.org/p/sentiment-alpha-practical-bits>`__.

Building an AI Agent Hedge Fund
-------------------------------

This post builds a small research pipeline driven by a large language model (LLM) on crypto futures data. It includes full Python code and prompts. It suits developers who are curious about using an :term:`Autonomous agent` in quantitative research. The author is open that it is a fun project and not the best use of a professional's time.

Our summary: the model is given a narrow job. It first writes a short theory of market behaviour, then expresses that theory as formulas built from an approved list of inputs and operations. Data preparation and backtesting stay in fixed code. The reason is that LLMs readily introduce :term:`Look-ahead bias`, overuse complex models and repeat well-known ideas. Asking for features, and not for stock picks or price views, also lowers the risk that the model simply remembers what happened. Much of the post shows prompts being corrected, for example to stop formulas from growing too long and :term:`overfitting <Overfitting>`. The author also builds price bars from the :term:`mid price <Mid Price>`, because bars made from trade prices can show mean reversion that is not real.

The final test uses only price and quote data for seven coins, from 2022 to 2024. One charted signal grows from $10,000 to about $19,000, but a large part of the gain comes from one jump in late 2022. Another ends near $11,600 after large swings. The author is not impressed by either.

Our reading: the published backtest loads spread data but never subtracts it, so the curves are before costs. Two of the allowed operations, the plain rank and scale functions, normalise over the whole history. They would leak future data if a formula used them.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, June 4, 2025.

`Read the blog post <https://www.algos.org/p/building-an-ai-agent-hedge-fund>`__.

Learning to Trade Efficiently with Financial World Models
---------------------------------------------------------

Humzah Merchant, Bradford Levy and Randall Balestriero compare three ways to train a stock trading policy under a limited compute budget. Their LeJEPA-WM model first encodes 15-minute windows of quotes and trades, then trains a causal transformer to predict the next window's representation. A small policy head uses the frozen predictor to size positions and optimise :term:`Sharpe <Sharpe>` after simulated trading costs. The two baselines share the encoder. One trains a transformer to rank subsequent returns before fitting a policy head, and the other trains the transformer directly on net Sharpe.

The authors use five preceding calendar years for each annual fit, tune on 2014 and test on 2015–2024. The 15-minute trades are hedged with the broad-market ETF VTI, enter with a 10-second delay and incur entry and exit spread costs calibrated to each stock-day. The model assumes its orders leave market prices unchanged. The retrospective use of newer architectures and the decline in performance over the test period limit what the absolute Sharpe ratios say about future performance.

On the liquid-stock sample, the world model reports 8.55 net Sharpe on 15-minute P&L, annualised within each test year and averaged across years and runs. A minimum size based on training-year positions leaves 0.353% of stock-window decisions with a position. The world model used 3.8 × 10¹⁷ training FLOPs beyond the shared encoder. At larger evaluated budgets, the frozen-return and direct-Sharpe baselines reported 6.81 and 7.43 net Sharpe on the same measure.

The separate portfolio analysis pools daily returns across ten test years. The world-model portfolio reports 14.25% annual return, 2.40% annual volatility, a 5.93 daily-return Sharpe, a worst day of −0.42% and gains in 92.5% of months. The frozen-return portfolio had a higher daily-return Sharpe of 6.84 with a 10.49% annual return. For each method and year, the return calculation divides daily P&L by the year's maximum gross stock exposure, which the authors determine after the fact.

The tests use Market-1T one-second US equity quotes and trades, CRSP stock records, WRDS Intraday Indicators for spread costs and minute bars for the liquid-stock filter. The authors publish training, evaluation and portfolio-analysis code on `GitHub <https://github.com/fin-ai-lab/learning_to_trade_efficiently>`__. Reproduction requires licensed data and GPU training. The repository provides code and setup instructions.

Mentioned by KK.aWSB in `this discussion <https://x.com/KKaWSB/status/2138491865397883297>`__. The post highlights the low participation rate, illustrates the VTI hedge and distinguishes the two Sharpe calculations.

By Humzah Merchant and Randall Balestriero (Brown University) and Bradford Levy (University of Chicago), December 2026.

`Read the paper <https://arxiv.org/abs/2612.41421>`__

CryptoGAT: Are Time Series Models Effective for Cryptocurrency Forecasting?
---------------------------------------------------------------------------

Can the prices of related cryptocurrencies help predict which coins will outperform tomorrow? CryptoGAT uses a graph attention network (GAT) to combine 30 days of :term:`OHLCV` data for each coin with information from coins whose closing prices are strongly correlated with it. Each day the strategy ranks 66 Binance USDT pairs by predicted next-day return and invests 20% in each of the top five.

The authors report a higher annualised :term:`Sharpe` ratio before costs for GAT (3.128) and its feature-mixing variant FGAT (3.892) than for the strongest recurrent baseline, LSTM (2.299). Table II gives the cost analysis for the base GAT. At 10 basis points per side, the authors report a **185.66% cumulative return** over 200 test days, an annualised Sharpe ratio of 2.759, a :term:`maximum drawdown <Maximum Drawdown>` of 38.98% and average daily turnover of 35.5%.

The authors publish the `daily data and PyTorch code <https://github.com/FanBroWell/CryptoGAT>`__. The 999 aligned observations split chronologically into 599 training, 200 validation and 200 test days. The released data and split indices put the test period at 23 June 2025 to 8 January 2026. The public evaluator computes gross portfolio returns. Reproducing Table II requires adding trading costs.

Mentioned by Capico (@fff_tt3) in `this discussion <https://x.com/fff_tt3/status/2138857996914724876>`__. Capico flags a source of :term:`look-ahead bias <Look-ahead bias>` and suggests repeating the backtest with the graph fixed from training data alone. Algorithm 1 specifies training prices, but the `released training script <https://github.com/FanBroWell/CryptoGAT/blob/00292fdda64c3f50296103d01c74bfa937e08851/src/train_gat_crypto.py#L126-L129>` passes the entire price history to the correlation calculation, including the test period.

We checked the effect on the graph using the published closing prices and the code's threshold of 0.5 for absolute :term:`Pearson correlation`. Of 2,145 distinct coin pairs, **640 changed connection status**. Using all 999 days added 167 links and removed 473 compared with the training-only graph. The effect on portfolio returns remains unmeasured.

By Yu Peng, Matloob Khushi and Josiah Poon, June 2026.

`Read the paper <https://arxiv.org/abs/2606.27670>`__
