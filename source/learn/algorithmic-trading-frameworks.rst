Algorithmic trading frameworks for Python
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

See also :doc:`AI and machine learning topics <./ai-and-machine-learning.rst>` if you are especially looking for AI-based trading solutions.

Trading Strategy
----------------

Trading Strategy is the next generation algorithmic trading protocol for decentralised markets.

It includes

- Market data fetch
- Backtesting and strategy development framework
- Live trade execution
- Capital and investor management with smart contract-based vaults

`View website <https://tradingstrategy.ai>`__.

Demeter
-------

Demeter is a :term:`liquidity provision` :term:`backtest` framework for :term:`Uniswap`, :term:`Aave`
and other :term:`decentralised finance` protocols.

Demeter allows you to simulate :term:`high-frequency trading` :term:`market making` using :term:`Python` code.

Demeter is good for backtesting

- :term:`CLMM` strategies

- :term:`Delta hedged` strategies (e.g. with Aave)

- :term:`Gamma hedged` strategies (e.g. with decentralised options market places like Aevo or Derive)

Examples of Demeter strategies are available in `Trading Strategy's Getting started <https://github.com/tradingstrategy-ai/getting-started>`__ repository.

See -`Demeter website <https://github.com/zelos-alpha/demeter/>`__ by Zelos Alpha.

.. _backtrader:

Backtrader
----------

**Backtrader is no longer maintained**.

Backtrader is one of the oldest and most popular Python based backtesting frameworks. It supports live trading. Direct support for Jupyter notebooks.  `Read more on BackTrader <https://www.backtrader.com/>`__.


.. _qstrader:

QsTrader
--------

**QsTrader is no longer maintained**.

QsTrader is a portfolio optimisation backtesting framework for Python. It originally focused on ETFs and stock. `Read more on QsTrader <https://www.quantstart.com/qstrader/>`__.

Fastquant
---------

**FastQuant is no longer maintained**.

A simplified one-liner backtesting solution built on the top of Backtrader. `Read more <https://github.com/enzoampil/fastquant>`__.

Zipline Reloaded
----------------

Continued work of the famous ZipLine library that was created by now defunctional Quantopian. `Read more <https://pypi.org/project/zipline-reloaded/>`__.

AlphaPy
-------

AlphaPy is a machine learning framework for both speculators and data scientists. It is written in Python mainly with the scikit-learn and pandas libraries, as well as many other helpful packages for feature engineering and visualization. `Read more <https://github.com/ScottFreeLLC/AlphaPy>`__.

bt
--

bt is a flexible backtesting framework for Python used to test quantitative trading strategies. The framework allows you to easily create strategies that mix and match different Algos. It aims to foster the creation of easily testable, re-usable and flexible blocks of strategy logic to facilitate the rapid development of complex trading strategies. `Read more <https://github.com/pmorissette/bt>`__.


AlphaLens
---------

Alpha factor library for ZipLine. `Read more <https://github.com/quantopian/alphalens>`__.

PyFolio
-------

Performance and risk analysis for portfolios. `Read more <https://github.com/quantopian/pyfolio>`__.

PyAlgoTrade
-----------

Was originally written for Bitstamp. Offers backtesting, paper trading, live trading. Looks abandoned now. `Read more <https://github.com/gbeced/pyalgotrade>`__.

LEAN
----

Lean Engine is an open-source algorithmic trading engine built for easy strategy research, backtesting and live trading. We integrate with common data providers and brokerages so you can quickly deploy algorithmic trading strategies.

The core of the LEAN Engine is written in C#; but it operates seamlessly on Linux, Mac and Windows operating systems. It supports algorithms written in Python 3.8 or C#. Lean drives the web-based algorithmic trading platform QuantConnect.

`View LEAN Github page <https://github.com/QuantConnect/Lean>`__.

FreqTrade
---------

Freqtrade is a free and open source crypto trading bot written in Python. It is designed to support all major exchanges and be controlled via Telegram or webUI. It contains backtesting, plotting and money management tools as well as strategy optimization by machine learning.

`View FreqFrade on Github <https://github.com/freqtrade/freqtrade>`__.

Gekko
-----

**Gekko is no longer maintainer**.

Gekko is an open source platform for automating trading strategies over bitcoin markets.

`View Gekko homepage <https://gekko.wizb.it/>`__.

HftBacktest
-----------

This framework is designed for developing high-frequency trading and market-making strategies. It focuses on accounting for both feed and order latencies, as well as the order queue position for order fill simulation. The framework aims to provide more accurate market replay-based backtesting, based on full order book and trade tick feed data.

Written in Python and Rust.

- Complete tick-by-tick simulation with a variable time interval.
- Full order book reconstruction based on L2 feeds(Market-By-Price).
- Backtest accounting for both feed and order latency, using provided models or your own custom model.
- Order fill simulation that takes into account the order queue position, using provided models or your own custom model.

`View homepage <https://hftbacktest.readthedocs.io/en/v1.8.4/>`__.

Alpha Pipeline: Raw Data -> Trades
----------------------------------

A beginner's overview of how raw market data becomes trades. The author calls this sequence of steps an alpha pipeline. It helps new researchers see where signals, forecasts, portfolio building and execution fit.

Our summary: three common designs are compared. In the first, a :term:`feature` is turned into a forecast of return, combined with a volatility estimate and passed to an optimiser that sets target positions. This is the most complete option, because it can weigh expected gain against :term:`transaction cost`, but it takes the most work to build. The second ranks assets and trades the extremes. It is quick, good for testing ideas and useful for spotting :term:`overfitting`, but it trades more than necessary. The third acts on explicit conditions, which the author thinks best suits high-frequency trading or clear one-off events. They also show how rule-based ideas, such as calendar effects, can be rewritten as features so that they benefit from the first design. Throughout, the feature is presented as the main source of profit. The model can be as simple as a linear regression.

The article is explanatory. Its examples are illustrative, and it reports no backtest or performance figures. The author notes that vendor data can be misleading, for instance when crypto volume includes wash trading, and that large firms use more advanced systems than those described here.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, May 15, 2023.

`Read the blog post <https://www.algos.org/p/alpha-pipeline-raw-data-trades>`__.

Starting your Quant trading Business
------------------------------------

This free post, written with the Ninja Quant newsletter, outlines the parts of a professional automated trading system. It is for developers planning their first serious set-up. Despite the title, it covers software architecture and not legal, funding or licensing matters.

Our summary: data should move through the system in clear stages. Incoming feeds are converted to one common format, then filtered so that the strategy receives only what it needs. The strategy updates its view and sends orders to an order manager, which deals with failures and changes. The orders are then converted back to each exchange's format. :term:`CCXT` is suggested as an example of this kind of conversion. A central message broker can connect the parts, but the authors describe it as convenient and not essential.

The reasoning is that separate parts are easier to test, replace and scale. Filtering matters because a strategy that is slower than its data feed will fall behind, especially with full :term:`Order book` updates. Databases should not block trading. The authors also warn beginners not to spend more time on dashboards than on the algorithm. Simple chat alerts are enough at first.

The post suggests measuring the delay at every stage, from data arriving to an order leaving. It gives no benchmarks, costs or trading results. Our reading: the claim that every trader will eventually need every component is too strong. A slow strategy on one venue can run on much less. Speed is most valuable where many traders compete for the same signal.

By Quant Arb and Ninja Quant, `The Quant Stack <https://www.algos.org/>`__, February 18, 2024.

`Read the blog post <https://www.algos.org/p/starting-your-quant-trading-business>`__.

Developing Trading Algorithms (Python)
--------------------------------------

This article shares practical lessons on building live trading systems in :term:`Python`, mainly for crypto exchanges. It is for developers who can already code and are moving from research to production. The author works as a researcher and says they are not a professional software developer.

Our summary: the choice of language is a trade between development speed and running speed. Python is good enough for most strategies that are not high frequency. When it becomes too slow, the usual cause is a small number of hot spots, such as data table operations, message parsing and network calls. The article compares common libraries for these jobs. If that is not enough, the author suggests a hybrid design, where a language such as Rust handles market data and quoting while Python keeps the rest.

For exchange access, the author weighs custom code against :term:`CCXT` and the exchanges' own libraries, which they generally rate lowest. On operations, the message is to confirm orders and positions through more than one channel, log properly, and run a separate monitor that can cancel orders if the algorithm stops. Dashboards should come late.

The author reports some speed figures, such as a 2 to 2.5 times gain from a faster event loop, and a gap between NumPy and :term:`Pandas` of nanoseconds against microseconds for some operations. The test set-ups are not described in full, and library rankings date from April 2024. Benchmark your own workload before switching. There are no trading results.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, April 16, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/developing-trading-algorithms-python>`__.

Deploying Strategies - Helpful Advice
-------------------------------------

This free post is a mixed bag of tips for getting a trading algorithm running and keeping it under control. It is for solo developers and small teams who host their own bots, mostly on Amazon Web Services (AWS). Several tips come with sample code.

Our summary: the author prefers the quickest tool that does the job. Hosted notebooks are fine for simple data collection, though not as a long-term solution. QuantConnect is recommended for simple strategies on hourly or slower bars, because it supplies accounting, alerts and a shared :term:`Backtest` and live code path. It is not recommended for complex logic or faster trading. Other tips cover keeping scripts alive after a remote session ends, adding a small web interface to control a bot, and sending alerts through Telegram.

Two design ideas stand out. The first is to separate monitoring from control, because a read-only dashboard needs less security than one that can change positions. The second is to split the system by speed. Rust streams and filters market data, and Python handles inventory, risk and the :term:`Order book` state. The author estimates that the streaming part causes about 90% of the delay but takes only 10-15% of the coding work.

These figures are rough personal estimates with no benchmarks. The claim that ARM servers give far better value than ordinary servers is also unsupported and dated July 2024, as are the tool recommendations. Our reading: the sample web server has no login or access control, so it should not be exposed to the internet as shown. The post contains no strategy results.

By Quant Arb, `The Quant Stack <https://www.algos.org/>`__, July 18, 2024.

`Read the blog post <https://www.algos.org/p/deploying-strategies-helpful-advice>`__.

Small Trader Alpha #7: Perpetual Arbitrage Pt. 2
------------------------------------------------

The second part of the perpetual arbitrage discussion is mostly source code: a scanner written in Rust that watches several exchanges for price gaps. The article is credited to the author and Jad Ghalayini. It is aimed at developers who already understand the strategy from the previous article and can read Rust with little commentary.

Our summary: the program keeps the :term:`best bid and offer <Best bid and offer>` for each exchange and compares every pair of venues. When one venue's bid is far enough above another's ask, it records a simulated trade, applies an execution delay, and closes the trade when the mid prices meet. The same logic can run on live feeds from Binance, OKX and Bybit, or on recorded quote files, which can also include Gate.io. This shared design is useful, since research and live monitoring then behave alike. It builds on the open-source barter-rs library, to which the project also contributed. The program does not place real orders.

There are no performance results. The article shows one short run in which a single simulated trade completes, and the authors warn that it is probably not a real opportunity because fees are zero by default.

Our reading: treat the code as a starting point, despite its description as ready for production. It simulates closing trades at the favourable side of the spread, and its fee calculation does not multiply by price, so profits are likely to be overstated. It also uses only top-of-book quotes, and does not model funding payments or failed hedges. Library versions and exchange feeds date from 2024 and may need updating.

By Quant Arb and Jad Ghalayini, `The Quant Stack <https://www.algos.org/>`__, October 1, 2024. This is a paid post: the full text needs a subscription.

`Read the blog post <https://www.algos.org/p/small-trader-alpha-7-perpetual-arbitrage>`__.
