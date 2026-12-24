Additional algorithmic trading links
====================================

A collection of random links and notes that are not a good fit for other learning categories.

Miscellaneous
-------------

- `Using tqdm progress bars in notebooks <https://stackoverflow.com/questions/42212810/tqdm-in-jupyter-notebook-prints-new-progress-bars-repeatedly>`__.

- `Forecasting prices <https://towardsdatascience.com/introduction-to-forecasting-philippine-stock-prices-fd4df5dad9c3>`__.

- `Adding custom DataFrames to Backtrader <https://community.backtrader.com/topic/1828/how-to-feed-a-custom-pandas-dataframe-in-backtrader>`__.

- `Tracking multiple data feeds with Backtrader <https://www.backtrader.com/blog/posts/2017-04-09-multi-example/multi-example/>`__.

- `Multiple data feeds with Backtrader - tutorial <https://backtest-rookies.com/2017/08/22/backtrader-multiple-data-feeds-indicators/>`__.

- `Classifying Uniswap scams and rug pulls with machine learning <https://arxiv.org/abs/2201.07220>`__.

- `Detecting scams on Uniswap <https://arxiv.org/abs/2109.00229>`__.

- `Backtesting Uniswap v3 strategies <https://medium.com/coinmonks/a-real-world-framework-for-backtesting-uniswap-v3-strategies-88825abdcd17>`_

- `The 7 Reasons Most Machine Learning Funds Fail <https://youtu.be/BRUlSm4gdQ4>`_

- `The Case for Variable Fees in Constant Product Markets: An Agent Based Simulation <https://github.com/msabvid/cpm_agent_based_sim>`__

- `Hurst Exponent to Identify Trading Strategies <https://medium.com/@tk2976/hurst-exponent-to-identify-trading-strategies-6a431672e30b>`__

- `Automated Market Makers: Mean-Variance Analysis of LPs Payoffs and Design of Pricing Functions <https://arxiv.org/abs/2212.00336>`__

- `On Uniswap listing bots <https://ethereum.stackexchange.com/questions/103970/is-it-possible-to-create-a-vault-that-will-open-itself-after-a-countdown-dead-m/103976#103976>`_

- `Blockchain SaaS node provider latency comparison <https://www.comparenodes.com/performance/ethereum/>`__

- `Awesome On-Chain Investigations HandBook <https://github.com/OffcierCia/On-Chain-Investigations-Tools-List>`__

- `Uniswap v3 liquidity provider strategies <https://atise.medium.com/42970cf9df4>`__

- `Uniswap V3 TWAP: Assessing TWAP Market Risk <https://chaoslabs.xyz/resources/chaos_uniswap_v3_twap_oracle_manipulation.pdf>`__ and `the related portal <https://community.chaoslabs.xyz/uniswap/twap>`__

- `Liquidity Provider Strategies for Uniswap v3: Dynamic Hedging <https://atise.medium.com/liquidity-provider-strategies-for-uniswap-v3-dynamic-hedging-9e6858bea8fa>`__

- `In-Sample vs. Out-Of-Sample Analysis of Trading Strategies <https://quantpedia.com/in-sample-vs-out-of-sample-analysis-of-trading-strategies/>`__

- `Awesome Conformal Prediction for time series <https://github.com/valeman/awesome-conformal-prediction>`__

- `Portfolio Optimization in Python With Datalore and AI Assistant <https://blog.jetbrains.com/datalore/2024/01/26/portfolio-optimization-in-python-with-datalore-and-ai-assistant/>`__

Risk, portfolio construction, optimization, and factor essentials
-----------------------------------------------------------------

Risk and Portfolio Construction
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

"Advanced Portfolio Management" (Paleologo) https://buff.ly/3Jn0hcj
"Active Portfolio Management" (Grinold & Kahn) https://buff.ly/3Z3ooUr
"Advances in Active Portfolio Management" (G&K) https://buff.ly/3VrgIeP
"Quantitative Equity Portfolio Management" https://buff.ly/3r6vYkC
"Quantitative Portfolio Management" https://buff.ly/44wamvO
"Portfolio Risk Analysis" (Connor & Goldberg) https://buff.ly/3yDK5RW
"Equity Portfolio Management" (Fabozzi) https://buff.ly/3qWKBHd
"Modern Invesment Management" (Litterman/GSAM) https://buff.ly/3PqZF9K

Factor Models & Related
~~~~~~~~~~~~~~~~~~~~~~~

"Modeling Equities Returns: The Linear Case" (Zhang, HRT) https://buff.ly/4e9t1DB
"Factor Models of Asset Returns" (Connor) https://buff.ly/3V5g852
"The Econometrics of Financial Markets" (Campbell & Lo) https://buff.ly/3Vfa4XM
"Multi-factor Models & Signal Processing Techniques" https://buff.ly/3RdeQUh
"Elements of Quantitative Investing" (Paleologo) https://buff.ly/4566DqM
"Asset Management: Systematic Factor Investing" (Ang) https://buff.ly/4e7Hr7h
"Finding Alphas" (Tulchinsky) https://buff.ly/4bG4c0H
"Practioner's Guide to Factor Models" (CFA, 1994) https://buff.ly/4bIxR9r
"The Remarkable Multidimensionality in Stock Returns" https://buff.ly/3yLNJJA

Optimization
~~~~~~~~~~~~

"Dispelling Myths in Mean-Variance Optimization" https://buff.ly/4aKIs2j
"Portfolio Optimization Cookbook" (Mosek) https://buff.ly/3Va7uC4
"Multi-Period Trading via Complex Optimization" (Boyd) https://buff.ly/4aGJf4k
"Optimal Turnover" (Baldacci, more t cost emphasis) https://buff.ly/3V5bZhf

Broader list of mathematical finance references: https://buff.ly/3tH37Vb

Data Sourcing - The Guide
-------------------------

This free guide lists places to get market data for quantitative research, with a focus on crypto. It sorts providers by price, from free to institutional. It is most useful for independent traders and small teams deciding what to pay for.

Our summary: for detailed crypto :term:`order book <Order book>` history, the author prefers Tardis for quality and tooling. Kaiko has broader coverage at a higher price, and Crypto Lake is a cheaper option with less coverage. Live data is free from the exchanges, and :term:`CCXT` helps to collect it in one format. For traditional markets they rate Tiingo as the best value, with Polygon as a larger and more expensive step up. Interactive Brokers is very cheap but slow to download from. QuantConnect has good data that must stay on its platform. University users may have access to WRDS, a large academic archive. The main practical advice is to save data while a subscription is active, because you may need it later.

The author quotes about $10 a month for Tiingo and $5 to $10 a month for some Interactive Brokers feeds. Institutional news and :term:`sentiment <Sentiment analysis>` feeds are put at around $60,000 for crypto and $100,000 for equities. They believe the equity news feeds are less profitable than they used to be.

These are personal opinions, not a tested comparison, and the author has not used the providers in the extra list at the end. Prices and features date from January 2024, so check them again. Our reading: also check each provider's licence before scraping or storing data, especially with academic access.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, January 2, 2024.

`Read the blog post <https://www.algos.org/p/data-sourcing-the-guide>`__.

The Industry
------------

This free post is about careers and not trading strategies. It explains how proprietary trading firms and quantitative :term:`hedge funds <Hedge fund>` are organised, and how people in them are paid. It is useful for anyone considering a job in the industry or negotiating a deal to manage money.

Our summary: the author sorts firms into two types. In the first, individual contributors work on a shared system. Jobs are more stable, knowledge is shared, and pay is mostly salary with a discretionary bonus. In the second, a portfolio manager runs a separate team and receives a share of its profit. The upside is larger, but the whole team can lose their jobs if the manager does not make money. Strategies that need large teams and heavy infrastructure tend to suit the first type.

For portfolio managers in crypto, the author has typically seen base pay of $200,000 to $350,000. Profit shares are given as roughly 10-20% at several large funds and 20-50% at proprietary firms. Costs such as data, servers and salaries may be deducted first, so the headline share is not the full picture. They also stress that many people earn far less than the widely shared figures, with total pay of $120,000 to $160,000 being common.

These figures come from personal experience and conversations, not a survey. They date from April 2026, and the author admits that details about individual firms may be wrong. Our reading: use them as a starting point for questions and not as a benchmark.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, April 20, 2026.

`Read the blog post <https://www.algos.org/p/the-industry>`__.
