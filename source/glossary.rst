.. _glossary:

Glossary
========

Here you can find terminology used in the documentation, decentralised finance
and algorithmic trading.

.. glossary::
    :sorted:


    Pendle

        Pendle is a marketplace for trading the future income or rewards from crypto assets separately from their redemption value.
        It splits an eligible asset into a :term:`principal token`, representing the redemption part, and a yield token, representing income or rewards until :term:`maturity`.
        Buying the principal token at a discount can provide a known return in the market's specified asset if held until maturity and redeemed successfully; it does not guarantee a profit in dollars.

        See the `Pendle introduction <https://docs.pendle.finance/pendle-academy/pendle-101/pendle-101-key-takeaways>`__.

    Principal token

        A principal token (PT) is a token representing the redemption value of an investment, separated from its income or rewards before a specified date.
        On :term:`Pendle`, that date is called :term:`maturity`.
        Redemption is measured in the market's accounting asset, the asset named in brackets in its market listing; it is not necessarily one unit of the token deposited or one US dollar.

        **Hypothetical example**

        Suppose a PT costs 0.95 units of its accounting asset and can be redeemed for 1 unit at maturity.
        Buying 100 PT costs 95 units and returns 100 units if redemption succeeds: a gain of 5 units, or about 5.26% over the holding period, before fees.
        This is not an annualised rate or a current offer.
        A fall in the accounting asset's dollar price can still cause a dollar loss, and selling the PT before maturity may produce a different result.

        The redemption terms do not remove risks from the underlying investment or its software.
        Borrowing to buy PT adds changing interest costs and :term:`liquidation` risk; see the worked example under :term:`recursive looping`.
        See `Pendle's principal-token documentation <https://docs.pendle.finance/pendle-v2/ProtocolMechanics/YieldTokenization/PT>`__.

    USDat

        USDat is Saturn's :term:`stablecoin`, a digital token intended to track the value of the US dollar.
        `Saturn's website <https://saturn.credit/>`__ describes its backing as PayPal USD through PYUSDx, a token representing that backing.
        USDat is distinct from sUSDat, the investment shares received when depositing USDat into Saturn's separate income-generating product.

        Saturn describes sUSDat's investments as exposure to Strategy's STRC preferred shares through Ondo STRCon, a token representing those company securities.
        Those shares can pay dividends, but holding USDat itself is not the same as holding sUSDat or receiving those dividends.
        USDat's price and ability to be exchanged depend on its backing, operating rules and available trading funds; a dollar target is not a guarantee.
        See `Saturn's terms <https://saturn.credit/legal/terms-conditions>`__ for eligibility and redemption limitations.

    Morpho

        Morpho is a crypto lending platform where lenders supply tokens and borrowers obtain loans against :term:`collateral`, assets pledged to secure repayment.
        Its variable-rate markets pair one loan asset with one collateral asset, with separate borrowing limits and price feeds for each market.
        Borrowers pay interest that can change, and insufficient collateral can trigger :term:`liquidation`, a forced sale to repay lenders.

        An isolated market keeps its loan accounting separate from other markets; this does not remove risks from shared assets, price feeds or software.
        See `Morpho's variable-rate market documentation <https://docs.morpho.org/learn/concepts/blue/>`__.

    Maturity

        Maturity is the date when an investment becomes due for repayment or eligible for redemption under its terms.
        For a :term:`Pendle` :term:`principal token`, it marks when the principal redemption becomes available.
        It does not guarantee payment in dollars or mean that a vault holding the token must return investors' money that day.

        A vault can sell before maturity at the available market price, or replace a maturing investment with one due later, a process called rolling over.
        Its own withdrawal rules and available :term:`liquidity` determine when depositors can receive money.
        See `Pendle's maturity and redemption explanation <https://docs.pendle.finance/pendle-v2/ProtocolMechanics/YieldTokenization/PT>`__.

    Trading strategy

        In :term:`quantitative finance`, a trading strategy is a fixed plan that is designed to achieve a profitable returns for its investors.

        Common trading strategies include:

        - :term:`Buy and hold`

        - :term:`Portfolio construction`

        - :term:`Algorithmic trading`

        - Index investing

        A trading strategy may look to optimise :term:`cumulative profit` or :term:`risk-adjusted return`.

        Further strategies can be classified by their activity and risk profile as

        - :term:`Directional strategies <directional strategy>` that are :term:`volatile <volatility>`

        - :term:`Active strategies <active strategy>`

        - :term:`Passive strategies <passive strategy>`

        The trading strategy can be automated as :term:`algorithmic trading` and thus
        become :term:`automated trading strategy`. Automated strategies
        can be e.g.

        - :term:`Technical indicator`-based strategies

        - Trend-following

        - Market-making (see :term:`AMM` for :term:`decentralised finance`)

        - Arbitrage

        - Scalping

        - :term:`Portfolio construction` or :term:`tactical asset allocation`

        - :term:`Market neutral <Market neutral strategy>`, or :term:`delta neutral`

        - :term:`Yield farming`

        Trading strategies can be objectively compared to each other.
        This is called :term:`benchmarking <benchmark>`.

        Trading Strategy can also refer to :term:`Trading Strategy Protocol`
        which is a solution for creating trading strategies for
        :term:`decentralised finance`.

        See also

        - :term:`Best trading strategy`

        - :term:`Trading Strategy Protocol`

        - :term:`Algorithmic trading`

        - :term:`Technical analysis`

        - :term:`Automated trading strategy`

        - :term:`Best trading strategy`

        - :term:`Alpha generation platform`

        - :term:`Equity curve`

        - :term:`High-frequency trading`

        - :term:`Market neutral strategy`

        - :term:`Factor investing`

        - :term:`Yield farming`

        - :term:`Real yield`

    AMM
        Automated market maker (AMM) is a :term:`bonding curve` based :term:`decentralised exchange`.

        An automated market maker (AMM) is a type of decentralised exchange (DEX) :term:`protocol` that uses algorithmic smart contracts to make it easy for individual traders to buy and sell crypto assets. Instead of trading directly with other people as with a traditional order book, users trade directly through the AMM. AMMs facilitate the decentralised exchange of digital assets using liquidity pools rather than conventional market order books.

        AMMs can be often seen as the opposite of :term:`order book` markets.
        In an AMM, the user is trading against :term:`liquidity pool`.

        AMMs can be

        - :term:`Bonding curve` based using :term:`XY liquidity model`.

        - :term:`CLMM` based using concentrated liquidity model

        Example AMMs include Uniswap, Curve, Sushi, Trader Joe.

        See also

        - :term:`Decentralised exchange`

        - :term:`Decentralised finance`

        - :term:`XY Liquidity Model`

        - :term:`Order book`

        - :term:`Liquidity pool`

        - :term:`Swap`

        - :term:`Liquidity provider`

        - :term:`Protocol`

        - :term:`GMX`

        - :term:`Bonding curve`

        - :term:`CLMM`

    CLMM

        CLMM stands for Concentrated Liquidity Market Maker.

        CLMM is a form of :term:`AMM`.
        CLMMs provide more capital-efficient :term:`liquidity` on a :term:`DEX`.

        CLMM :term:`protocol` allows :term:`liquidity providers <liquidity provider>` to set specific price ranges,
        add single-sided liquidity and do range order trading,
        similar to :term:`order books <order book>`.

        See also

        - :term:`AMM`

        - :term:`Decentralised exchange`

        - :term:`XY Liquidity Model`

        - :term:`Order book`

        - :term:`Liquidity pool`

        - :term:`Swap`

        - :term:`Liquidity provider`

        - :term:`Protocol`

    Onchain

        In :term:`decentralised finance`, onchain refers to transactions or activities that are recorded and processed directly on a blockchain network. It is the opposite of :term:`off-chain`.

        In a blockchain, transactions are verified by nodes in the network and added to the chain of blocks that make up the blockchain. These transactions are permanent and unalterable, and the state of the blockchain can be seen by anyone on the network.
        
        When an activity is referred to as "onchain," it means that it is recorded directly on the blockchain, as opposed to off-chain, which refers to transactions or activities that are not recorded on the blockchain but are still facilitated by the network.
        
        Onchain transactions are typically considered to be more secure and transparent than off-chain transactions, as they are recorded in a public ledger that is immutable and auditable. Additionally, onchain transactions are often processed more quickly and with lower fees than off-chain transactions, as they do not require intermediaries or intermediating networks.

        Examples of onchain activities include cryptocurrency transfers, :term:`smart contract` execution, and decentralised applications (dApps). These activities are all processed directly on the blockchain network, providing a secure and transparent means of conducting transactions and executing code.


        See also

        - :term:`Off-chain`

        - :term:`Decentralised finance`

        - :term:`Wallet`

        - :term:`Decentralised exchange`

    Off-chain

        In :term:`decentralised finance`, off-chain refers to software and code that is run outside the blockchain nodes.

        Off-chain activities are needed because some activities are not possible or too expensive (transaction cost wise)
        to handle in a blockchain core protocol or smart contracts:

        - Computation cost using smart contracts would be too high due to CPU, IO and memory requirements.

        - Information needs to be fetched for :term:`real-world assets <RWA>` or other items
          that do not have native blockchain data, like centralised exchange cryptocurrency prices.
          Because blockchains are new technology, most things in the world do not have good blockchain
          data available yet and off-chain data fetch and validation is needed.

        In the future, the amount of activities that need off-chain computation is going to decrease,
        as blockchains are getting more powerful.

        Usual off-chain computation use cases include

        - :term:`Price oracles <oracle>`

        - :term:`Order books <order book>` run on a centralised server like 0x protocol or DyDx

        See also

        - :term:`Onchain`

        - :term:`Decentralised finance`

        - :term:`Decentralised exchange`

        - :term:`RWA`

    Backtest

        Backtesting is simulating the efficiency of a :term:`trading strategy` against historical data.

        Backtesting is the process of analysing :term:`historical market data` to see how a trading strategy would have performed statistically in the past. It is a key component of effective trading system development and can be used to test a trading hypothesis/strategy on the historical data. Backtesting results are then :term:`benchmarked <benchmark>` against each other and indices like SP500, Bitcoin price. Backtesting results are often too promising due to :term:`overfitting`. It can be always assumed that the live
        trading performance is worse than the strategy backtested results.

        Backtesting is usually performed by specialised tool, or a backtesting framework written in some programming language.
        Different backtesting frameworks offer compromises between speed (how many combinations you can test and how fast),
        complexity (single pair. vs multi pair vs. :term:`portfolio construction` strategies), supported market data
        and supported trading activities (:term:`volatility`-based, debt-based, etc.)

        :term:`Trading Strategy Framework` is one of the backtesting frameworks for :term:`Python`, designed for :term:`decentralised finance`. TradingView's :term:`Pine Script` is the most well-known backtesting framework in the world.

        Backtesters can be implemented in two ways, making a compromise with the speed of backtesting vs. how complex the strategy logic can be:

        - *Vectorised*: quickly compare thousands of :term:`grid search` options using parallel computation.
          Popular Python-based vectorised backtesting frameworks include Moonshot, VectorBT.
          To speed up computation, vectorised framework sometimes need to compromise with realism of the results.
          Vectorised frameworks can also easily utilise :term:`machine learning`.

        - *Event-driven*: support complex decision making process and logic for the trade decisions.
          Event-driven approach usually enables easier re-use of the strategy code between backtesting and live trade execution.
          One popular Python-based event-driven backtesting framework is Zipline.
          Read more about `event-driven logic here <https://www.quantstart.com/articles/Event-Driven-Backtesting-with-Python-Part-I/>`__.

        Here is more about `compromised between vectorised and event-driven frameworks <https://raposa.trade/blog/what-everybody-ought-to-know-about-backtesting/>`__.

        `See the list of Python backtesting frameworks <https://github.com/kernc/backtesting.py/blob/master/doc/alternatives.md>`__.

        See also

        - :term:`Trading Strategy Framework`

        - :term:`Trading strategy`

        - :term:`Demeter`

        - :term:`Overfitting`

        - :term:`Grid search`

        - :term:`Historical market data`

        - :term:`OHLCV`

        - :term:`Dataset`

        - :term:`Python`

        - :term:`Machine learning`

        - :term:`Test set`

        - :term:`Dataset`

        - :term:`Benchmark`

        - :term:`Volatility`

        - :term:`Pine Script`

    Decentralised exchange

        Decentralised exchange (DEX) is an asset trading exchange where all trades happen purely :term:`onchain`.

        These exchanges are public, fair, cheap and especially censorship proof.
        There is no middleman like a broker when you are trading on these venues, but you get equal access to the trade flow.
        Users trade using their :term:`non-custodial <non-custodial>` :term:`wallets <wallet>` performing :term:`swaps <swap>`.

        A decentralised exchange is an opposite of :term:`CEX`. Decentralised exchanges are always
        :term:`smart contract` based.

        Decentralised exchanges can be based on different models:

        - :term:`AMM`

        - :term:`CLMM`

        - :term:`Order book`

        Some of the most popular decentralised exchanges are Uniswap, Sushiwap and PancakeSwap.

        See also

        - :term:`Decentralised finance`

        - :term:`CEX`

        - :term:`Liquidity provider`

        - :term:`Swap`

        - :term:`Non-custodial`

        - :term:`Smart contract`

        - :term:`ERC-20`

        - :term:`Onchain`

        - :term:`Wallet`

        - :term:`GMX`

    Autonomous agent

        An autonomous agent is a software program or system that can operate independently and make decisions on its own, without direct intervention from a human. This type of technology is designed to perform specific tasks or functions, such as data processing, problem-solving, decision-making, and even physical actions.

        Autonomous agents typically use artificial intelligence (AI) and :term:`machine learning` algorithms to analyse data, make decisions, and interact with the environment. They are designed to work in complex, dynamic environments, and can respond to changes in real-time.

        See also

        - :term:`Algorithmic trading`

        - :term:`Machine learning`

        - :term:`Decentralised finance`

        - :term:`Smart contract`

    Smart contract
    
        Smart contract is automated transactional service running on any of the blockchains.

        A smart contract contains the terms of the agreement between parties, and automatically executes the terms when certain predetermined conditions are met. Smart contracts are tamper-proof, transparent, and autonomous, and they eliminate the need for intermediaries such as lawyers, brokers, or banks. This makes them a secure and efficient way to automate financial transactions, manage digital assets, or automate other types of agreements

        An automated transactional service running on any of the blockchains supporting smart contracts. Typically
        runs on Ethereum-based blockchain and is written in the Solidity programming language.

        See also

        - :term:`Onchain`

        - :term:`Non-custodial`

        - :term:`Wallet`

    Jupyter notebook

        Jupyter Noteook is a popular :term:`Python` based data science tool.

        Jupyter allows users to run data research :term:`notebooks <notebook>` interactively.

        Jupyter notebooks can be easily shared, run on your local computer or on a hosted cloud environment, both free and paid.

        Jupyter is an especially popular software development tool among :term:`quants <quant>`.

        `More information on Jupyter website <https://jupyter.org/>`__.

        See also

        - :term:`Python`

        - :term:`Trading Strategy`

        - :term:`Pandas`

    Pandas

        Pandas is a powerful and widely used open-source data analysis library in :term:`Python`. It provides data structures and functions needed to work with structured data, such as tabular data in the form of tables or spreadsheets. With pandas, it's easy to manipulate, clean, and analyse data, as well as perform complex operations such as grouping, merging, and aggregating data.
        
        Pandas is designed to handle a variety of data types, including numerical, categorical, and time-series data. It also integrates well with other libraries, such as NumPy and Matplotlib, making it a popular choice for data analysis and visualisation in the scientific and research communities.
        
        One of the key features of pandas is its DataFrame object, which is a two-dimensional labelled data structure with columns of different data types. With pandas, you can easily perform operations on the DataFrame such as filtering, sorting, and grouping data, as well as handling missing values and dealing with time-series data. `More information <https://pandas.pydata.org/>`__.

        See also

        - :term:`Python`

        - :term:`Trading Strategy`

        - :term:`Jupyter Notebook`

    Uniswap

        The most popular :term:`AMM` based :term:`decentralised exchange`. Uniswap has two major versions.
        In version 2 (v2) the liquidity is evenly distributed across the :term:`bonding curve`. In version 3, the
        :term:`liquidity providers <liquidity provider>` can have liquidity on a partial curve, simulate an :term:`order book` and have better
        capital efficiency. Most decentralised exchanges are Uniswap v2 :term:`clones <clone>`.

        See also

        - :term:`Decentralised exchange`

        - :term:`Decentralised finance`

        - :term:`Smart contract`

        - :term:`Onchain`

        - :term:`AMM`

        - :term:`CLMM`

    Clone

        Fork is a a product launched based on the open source code of another existing product. Also known as fork.

        See :term:`fork` for details.

    Fork

        Fork is a a product launched based on the open source code of another existing product.
        Often forks are also called :term:`clones <clone>`.

        In the context of :term:`onchain` forks, forks usually are hostile to the original project and competes from the
        same users. Forks often do not innovate, or make the product technically better.

        Unlike traditional open source projects, fork rarely co-operate. Because many forks
        lack the same technical understanding as the original founding tech team, forks suffer from hacks
        and are often abandon after a short period of time.

        Forks in practice:

        - Blockchains can be forked. The most forked blockchain is Ethereum and its :term:`EVM <EVM-Compatible>`
          architecture. Ethereum forks include Polygon, BNB Smart Chain, Avalanche C-Chain, Fantom.

        - :term:`Uniswap` is the most forked :term:`protocol`. Uniswap forks include :term:`Sushi`,
          PancakeSwap, Trader Joe and others

        See also

        - :term:`Decentralised finance`

        - :term:`Protocol`

        - :term:`Smart contract`

    Candle

        Candle, or a candlestick is a type of price chart used in technical analysis that displays the high, low, open, and closing prices of an asset for a specific time period, or :term:`bucket`.

        `More information on Wikipedia <https://en.wikipedia.org/wiki/Candlestick_chart>`__.

        See also

        - :term:`OHLCV`

        - :term:`Bucket`

        - :term:`Forward fill`

    Time frame

        See :term:`bucket`.

    Bucket

        The (time) bucket to a time period for :term:`candle` data. It is also known as a :term:`time frame` by some systems.

        For example, you can have one minute, one hour or time buckets, describing for the what period of a time the candle includes the trades.

        Also known as time frame, candle length or candle duration.

        See also

        - :term:`OHLCV`

        - :term:`Bucket`

        - :term:`Trading strategy`

        - :term:`Forward fill`

    OHLCV

        A typical :term:`candle` contains open, high, low and close price and trade volume for a :term:`time bucket <bucket>`. Because onchain exposes more data than centralised exchanges, Trading Strategy data also contains individual buys and sells, US dollar exchange rate and so forth.

        See also

        - :term:`Candle`

        - :term:`Bucket`

        - :term:`Trading strategy`

        - :term:`Forward fill`

    Parquet

        Parquet is a columnar storage format for big data processing and analysis, commonly used in the Apache Hadoop and Apache Spark ecosystems. It is optimised for fast querying and efficient storage of large, complex data sets, and supports a wide range of data formats and compression options. By organising data into columns rather than rows, Parquet enables more efficient compression and encoding, as well as improved query performance, making it a popular choice for data warehousing and analytics applications. `More information <https://parquet.apache.org/>`__.

        Parquent comes from Apache :term:`Arrow` ecosystem.

        Parquet files have internal compression, usually :term:`Zstd`, to make transferring large data series faster.

        See also

        - :term:`PyArrow` - Python library

        - :term:`Apache Arrow` - open source data science ecosystem project

        - :term:`OHLCV` - market and price data type

        - :term:`Zstd`

    PyArrow

        PyArrow is Python API for :term:`Arrow` library.

        PyArrow is an open-source Python library that provides a fast, efficient way to process and analyse large :term:`datasets <dataset>`, especially those in Apache Arrow format. It is used for handling columnar and/or chunked data in memory, including reading and writing data from/to disk and interprocess communication. PyArrow also provides a rich set of data structures and algorithms for working with arrays, tables, and data frames, as well as support for various data formats such as :term:`Parquet`, Avro, ORC, and others. The library is designed to be highly performant and can be used in a variety of applications, including data science, machine learning, and data engineering.

        `More information <https://arrow.apache.org/docs/python/>`__.

        See also

        - :term:`Apache Arrow` - native library

        - :term:`Parquet` - file format

        - :term:`Python` - programming language

        - :term:`Jupyter Notebook` - data research tool

        - :term:`Trading Strategy Framework` - build automated :term:`trading strategies <trading strategy>` with Python

    Arrow

        See :term:`Apache Arrow`.

    Apache Arrow

        Apache Arrow is an open-source, cross-platform columnar data format that is used for storing and processing large amounts of data efficiently. It was designed to address some of the performance and scalability challenges associated with traditional row-based data storage and processing methods.

        Arrow provides a common format for storing data, which can be used across multiple platforms and programming languages, including C++, Java, :term:`Python`, and R. This allows for faster data processing and improved performance, as data can be shared and processed efficiently between different applications and systems.

        In addition to its performance benefits, Arrow also provides a number of other advantages, such as support for a wide range of data types and low overhead. This makes it well-suited for use in big data and analytics applications, as well as other data-intensive projects with large :term:`datasets <dataset>`.

        `More information <https://arrow.apache.org/docs/index.html>`__.

        See also

        - :term:`PyArrow` - Python library

        - :term:`Parquet` - file format

    Dataclass

        A dataclass is a type of class in the programming language Python that is used to define data structures. It provides a convenient and efficient way of representing structured data, such as records, tuples, or database tables. Dataclasses allow for the creation of classes with automatically generated special methods, such as the `__init__`, `__repr__`, and `__eq__` methods, which are commonly used for defining classes that represent data.

        With dataclasses, developers can declare fields and their types using the `@dataclass` decorator and the `field` function. This reduces the amount of boilerplate code that needs to be written and makes it easier to maintain and update the code. Additionally, dataclasses provide the ability to add default values for fields, define ordering using the `order` function, and customise the representation of the class using the `repr` function.

        Dataclasses were introduced in Python 3.7 and are considered a modern and convenient way of defining data structures in Python. They can be used in a variety of applications, including data analysis, machine learning, and web development.

        `More information <https://realpython.com/python-data-classes/>`__.

    Dataset

        In :term:`quantitative finance`, a dataset is  a data bundle consisting of :term:`candles <candle>` or other quantitative data sources.
        The most usual dataset is hourly or daily :term:`OHLCV` candles for multiple assets.

        Datasets can be anywhere between megabytes to several gigabytes.

        `See Trading Strategy free and open datasets <https://tradingstrategy.ai/trading-view/backtesting>`__.

        See also

        - :term:`OHLCV`

        - :term:`Forward fill`

        - :term:`Jupyter notebook`

        - :term:`Machine learning`

    Dataset server

        The server than indexes blockchains and creates :term:`candle` and other :term:`datasets <dataset>` for research, analysis and trade execution. Currently centralised and you need an :term:`API key` to access.

    Notebook

        A notebook is a web-based interactive platform for writing and running code, as well as documenting and sharing work in a variety of formats, including text, code, and graphics. It is commonly used in the fields of data science, machine learning, and scientific computing for developing and testing algorithms, analysing data, and creating visualisations.
        
        In a notebook, users can write code in a variety of programming languages, including Python, and run it directly within the platform. The output of the code, including any visualisations or results, is displayed within the notebook alongside the code itself. This allows users to iteratively develop and test their algorithms, as well as document their work in a readable and reproducible format.
        Notebooks also provide a convenient platform for collaboration and sharing, as they can be easily exported and shared as files, or hosted on platforms such as Jupyter or :term:`Google Colab`. This makes them a popular choice for data scientists and researchers who need to share their work with others, as well as for organisations who need to collaborate on large data projects.

        Overall, notebooks provide a powerful and flexible platform for data analysis, scientific computing, and code development, making them an essential tool for many researchers and data professionals.
        
        The format was popularised by :term:`Jupyter notebook`.

    Strategy

        In a :term:`decentralised finance`, strategy refers to :`trading strategy`.

        See :term:`trading strategy`.

    Technical analysis

        Technical analysis is a trading discipline employed to evaluate investments and identify trading opportunities by analysing statistical trends gathered from trading activity, such as price movement and volume.

        Technical analysis in trading is the study of historical price movements and patterns on charts to predict future market behavior.
        It uses various indicators, chart patterns, and statistical tools to identify trends, support and resistance levels, and potential entry or exit points for trades. The core assumption of technical analysis is that all relevant market information is reflected in the price,
        and that price movements are not entirely random but follow identifiable patterns that tend to repeat over time.

        Technical analysis is the opposite of :term:`fundamental analysis`.

        `More information in Wikipedia <https://en.wikipedia.org/wiki/Technical_analysis>`__.

        See also

        - :term:`Fundamental analysis`

        - :term:`Technical indicator`

        - :term:`Trading strategy`

        - :term:`Algorithmic trading`

        - :term:`Best trading strategy`

    Backtrader

        An old Python based :term:`algorithmic trading` framework for strategy backtesting and live execution.
        No longer maintained.

        `See documentation <https://www.backtrader.com/>`__.

    QSTrader

        QSTrader is an old Python based :term:`algorithmic trading` framework.

        QSTrader offers  strategy backtesting and live execution using portfolio construction theory.

        QSTrader is jo longer maintained.

    Fastquant

        Fastquant allows you to easily backtest investment strategies with as few as three lines of Python code. Its goal is to promote data driven investments by making quantitative analysis in finance accessible to everyone. Fastquant builds on the top of :term:`Backtrader`. See `Github repository <https://github.com/enzoampil/fastquant>`__.

    Base token

        In the context of :term:`quantitative finance` and :term:`algorithmic trading`, a base token refers to the primary token or asset used in a specific :term:`trading pair` or exchange. The base token is the token that is being traded or exchanged for another token, typically a quote token, see also :term:`quote token`. For example, in the trading pair BTC/USD, BTC is the base token and USD is the quote token. The price of the quote token is quoted in terms of the base token.

        The base token is an important concept in the cryptocurrency market, as it determines the value of the other token in a trading pair. In other words, the price of the quote token is derived from the price of the base token. This relationship between the base token and the quote token is used to determine the price of the quote token, which can then be used to determine the value of other assets that are pegged to it.

        For example trading pair can be: `BTC-USDT`. In this case the base token `BTC` and quote token is `USDT`.

        .. note ::

            If you are looking information about :term:`Base blockchain`, Base does not have a token.

        See also

        - :term:`Trading pair`

        - :term:`Quote token`

        - :term:`Decentralised exchange`

        - :term:`ERC-20`

        - :term:`Base blockchain`

    Base blockchain

        Base is a layer two :term:`EVM-compatible` blockchain from Coinbase.

        Base does not have its own token. :term:`Native token` of base is :term:`Ether`.

        See also

        - :term:`Base token`

        - :term:`EVM`

        - :term:`EVM-compatible`

    Quote token

        In :term:`algorithmic trading`, the token that acts as a nominator for the price when you are buying or selling. Usually this is more well-known token of the pair: ETH, BTC or any of various USD stablecoins. The opposite is :term:`base token`.

        For example trading pair can be: `BTC-USDT`. In this case the base token `BTC` and quote token is `USDT`.

        See also

        - :term:`Trading pair`

        - :term:`Base token`

        - :term:`Decentralised exchange`

        - :term:`ERC-20`

    Liquidity

        Liquidity refers to the depth of the order books: how much volume a single trade can achieve without moving the price.

        It can be expressed as :term:`slippage` or absolute depth of the order book. The latter is very easy for :term:`AMM` based exchanges where the liquidity is a continuous function.

        Trading Strategy provides :term:`datasets <dataset>` for :term:`AMM` liquidity.

        See also

        - :term:`Trading pair`

        - :term:`Liquidity pool`

        - :term:`Swap`

        - :term:`Swap fee`

    Yield farming

        Yield farming is a :term:`passive trading strategy <passive strategy>` in :term:`decentralised finance`.

        Usually yield farming strategies rely on :term:`onchain` :term:`liquidity pools <liquidity pool>` and liquidity mining token distributions,
        which where any tokens are immediately sold. Strategies can be :term:`auto-compounding`.

        Yield farms operate solely on smart contracts and their strategies are limited. Often yield is not :term:`real yield`.

        Yield farms almost always aim for :term:`risk-free rate` against their :term:`quote token`.

        See also

        - :term:`Passive strategy`

        - :term:`Exposure`

        - :term:`Smart contract`

        - :term:`Decentralised finance`

        - :term:`Trading strategy`

        - :term:`Risk-adjusted return`

        - :term:`Market neutral strategy`

        - :term:`Liquidity pool`

        - :term:`Quote token`

        - :term:`Token distribution`

        - :term:`Liquidity mining`

        - :term:`Mercenary capital`

        - :term:`Real yield`

    Exposure

        The risk of a strategy for the volatility of a particular asset. For example, if you have 100% exposure to ETH and ETH prices drops to zero, you lose all of your money.

        See also

        - :term:`Market neutral strategy`

        - :term:`Delta neutral`

        - :term:`Delta hedged`

        - :term:`Gamma hedged`

    Market neutral strategy

        Market neutral strategies are :term:`trading strategies <trading strategy>` that have little or no :term:`exposure` to crypto asset :term:`volatility`. They are often :term:`high-frequency trading` strategies, like arbitrage. Good market neutral strategies can make 10% - 20% monthly yield in cryptocurrency markets.

        See also

        - :term:`Delta neutral`

        - :term:`Delta hedged`

        - :term:`Gamma hedged`

        - :term:`Trading strategy`

        - :term:`Risk-adjusted return`

        - :term:`Best trading strategy`

        - :term:`Exposure`

        - :term:`Volatility`

        - :term:`High-frequency trading`

    High-frequency trading

        High-frequency trading, or HFT for short, is a :term:`trading strategy` where you compete with technical speed.

        HFT strategies include arbitration, cross-market market making or such and compete against the other actors with your technical speed.
        In :term:`decentralised finance`, there is a special category of high-frequency trading called :term:`MEV`.

        See also

        - :term:`Trading strategy`

        - :term:`MEV`

        - :term:`Algorithmic trading`

        - :term:`Market neutral strategy`

        - :term:`Decentralised finance`

    Directional strategy

        A directional strategy is a type of a :term:`trading strategy` that involves taking a :term:`bullish <bull market>` or :term:`bearish <bear market>` view on a particular asset or market,
        and then attempt to make :term:`profit <cumulative profit>` on the :term:`volatility` of the asset. This means that the strategy is based on the expectation of the asset or market moving in a specific direction, either up or down.
        
        Directional strategies are typically used by traders and investors who are trying to profit from market movements. They can take various forms, including long positions (where an investor buys an asset with the expectation that its price will increase), short positions (where an investor sells an asset with the expectation that its price will decrease), or a combination of both.
        
        Some common examples of directional strategies include :term:`trend-following`, momentum trading, and breakout trading. These strategies often involve using :term:`technical analysis`, :term:`fundamental analysis`, or both to identify market trends, momentum, or key price levels, and to make investment decisions.

        The opposite of directional strategy is :term:`market neutral strategy`.

        See also

        - :term:`Trading strategy`

        - :term:`Active strategy`

        - :term:`Volatility`

        - :term:`Portfolio construction`

        - :term:`Risk-adjusted return`

        - :term:`Market neutral strategy`

        - :term:`Bull market`

        - :term:`Bear market`

    Active strategy

        Active strategy in relation to algorithmic trading refers to a type of investment or trading approach that uses algorithms to make regular, data-driven decisions about buying and selling assets. This approach is designed to generate higher returns and outperform passive investment strategies.

        Active strategies in algorithmic trading differ from passive strategies, which simply follow the market and hold assets for the long-term, in that they actively seek to generate higher returns through regular buying and selling of assets. This can involve taking advantage of short-term market movements, or making trades based on a variety of market indicators and economic data.

        `Read more <https://www.investopedia.com/articles/active-trading/11/four-types-of-active-traders.asp>`__.

        See also

        - :term:`Trading strategy`

        - :term:`Directional strategy`

        - :term:`Passive strategy`

    Passive strategy

        Passive investing is a long-term :term:`trading strategy` for building wealth by buying securities that mirror stock market indexes and holding them long term.

        A passive strategy involves minimal trading in the market, with investors buying and holding a diversified mix of assets to match, but not beat, the performance of an index.
        The passive investing strategy is based on the premise that a low-cost, well-diversified portfolio will produce an average market return.

        Often, in :term:`decentralised finance`, passive strategies aims to beat :term:`risk-free rate` without any additional :term:`exposure`
        and :term:`drawdown`.

        See also

        - :term:`Trading strategy`

        - :term:`Active strategy`

        - :term:`Yield farming`

        - :term:`Exposure`

        - :term:`Drawdown`

        - :term:`Market neutral strategy`.

    Non-custodial

        See :term:`self-custodial`.

    Self-custodial

        Self-custodial means that a third party does not have ownership of your assets in a service. Self-custodial
        model is also called :term:`non-custodial`, self-hosted, unhosted wallets and such.

        A self-custodial business model usually means a :term:`smart contract`-based service model where the owner of the assets never loses control of the assets. This is opposite to most :term:`traditional finance` services where you cannot see what happens to your money after the deposit or whether you are able to withdraw. The integrity of the service provider in traditional finance thus needs to be guaranteed through regulation or government bailouts. The self-custodial model is specific to smart contracts and cannot be achieved without a blockchain. `Read more <https://stackoverflow.com/questions/65009246/what-does-non-custodial-mean>`__.

        Self-custodial :term:`decentralised finance` :term:`protocol` models have become popular in a blockchain, after FTX and Celsius blow-ups: not your keys, not your coins.

        Example of self-custodial protocols include :term:`vaults <vault>`, :term:`AMMs <AMM>`, :term:`lending protocols <lending protocol>`.

        See also

        - :term:`Decentralised finance`

        - :term:`Wallet`

        - :term:`Custodial`

        - :term:`Vault`

        - :term:`Protocol`

        - :term:`AMM`

        - :term:`Lending protocol`

        - :term:`Traditional finance`

    Traditional finance

        In :term:`decentralised finance`, traditional finance or TradFi, refers to the old financial system.

        TradFi consists of regulated securities markets, banks, commodities and FX markets.
        TradFi markets are considered to be inefficient compared to :term:`decentralised finance`,
        due to excessive amount of middlemen, :term:`custodials <custodial>` and  lack of automation.

        See also

        - :term:`Decentralised finance`

        - :term:`Decentralised exchange`

        - :term:`Lending protocol`

        - :term:`Protocol`

        - :term:`Onchain`

    Private strategy

        A trading strategy where the source code of the strategy is not disclosed to the public. Private strategies can still be :term:`non-custodial` and enjoy the benefits of Trading Strategy protocol trade execution and fee distribution.

    Risk-free rate

        The expected return for the money that is considered (almost) risk-free.

        In traditional finance, the risk-free rate is typically derived from government-issued debt instruments.
        In the United States, the :term:`US Treasury note` yield is the standard proxy for the risk-free rate.
        In the eurozone, the :term:`ECB key interest rate` serves as a reference.
        Although these are considered risk-free, they still carry some residual risks such as sovereignty risk.

        In :term:`decentralised finance`, a risk-free rate is considered to be a US dollar :term:`lending pool` rate, like one you would get from :term:`Aave` :term:`USDC` pool.

        Historical risk-free rate data can be obtained programmatically from the
        `FRED API <https://fred.stlouisfed.org/docs/api/fred/>`__ (e.g. the DGS10 series for the 10-year Treasury yield)
        or the `ECB Data API <https://data.ecb.europa.eu/help/api/overview>`__ for eurozone rates.

        See also

        - :term:`US Treasury note`

        - :term:`ECB key interest rate`

        - :term:`Benchmark`

        - :term:`Stablecoin`

        - :term:`Lending pool`

        - :term:`Passive strategy`

        - :term:`Drawdown`

        - :term:`FDIC national rate`

    US Treasury note

        A US Treasury note (T-note) is a marketable debt security issued by the United States government
        with a fixed interest rate and a maturity between 2 and 10 years. Treasury notes pay interest
        semiannually and are backed by the full faith and credit of the US government.

        Treasury note yields are widely used as the :term:`risk-free rate` benchmark in financial models
        such as the Capital Asset Pricing Model (CAPM) and discounted cash flow (DCF) analysis.
        The 10-year Treasury yield is the most commonly referenced maturity for this purpose.

        Treasury yield data is available programmatically through the
        `FRED API <https://fred.stlouisfed.org/docs/api/fred/>`__
        using series such as DGS10 (10-year), DGS5 (5-year), and DGS2 (2-year).

        See also

        - :term:`Risk-free rate`

        - :term:`Benchmark`

        - :term:`FDIC national rate`

    ECB key interest rate

        The European Central Bank (ECB) key interest rate is the set of policy rates used by the ECB
        to steer monetary policy in the eurozone. The three main rates are:

        - The **main refinancing operations rate** — the rate at which banks can borrow from the ECB for one week.

        - The **deposit facility rate** — the rate banks receive for overnight deposits with the ECB. This is the primary tool for steering monetary policy since 2022.

        - The **marginal lending facility rate** — the rate for overnight borrowing from the ECB.

        These rates serve as the eurozone equivalent of the :term:`risk-free rate` and influence
        all borrowing costs across the euro area.

        ECB rate decisions and historical data are available through the
        `ECB Data API <https://data.ecb.europa.eu/help/api/overview>`__.

        See also

        - :term:`Risk-free rate`

        - :term:`US Treasury note`

        - :term:`Benchmark`

        - :term:`FDIC national rate`

    FDIC national rate

        The FDIC national rate is the official national average interest rate
        for savings accounts, published by the Federal Deposit Insurance Corporation (FDIC).
        It is calculated as the weighted average of rates paid by all insured depository
        institutions and credit unions, with rates weighted by each institution's share of
        domestic deposits.

        The national rate is published monthly and is available on FRED as the
        `SNDR series <https://fred.stlouisfed.org/series/SNDR>`__.
        The FDIC also publishes a **national rate cap**, calculated as the higher of:
        (1) the national rate plus 75 basis points, or
        (2) 120% of the current yield on similar-maturity US Treasury obligations plus 75 basis points.

        The FDIC began publishing the national rate on May 18, 2009. Data from May 2009
        through March 2021 used branch-weighted averages without credit unions.
        From April 2021 onward, the methodology was updated to use deposit-share weighting
        and includes credit unions.

        See also

        - :term:`Risk-free rate`

        - :term:`US Treasury note`

        - :term:`ECB key interest rate`

        - :term:`Annual Percentage Yield (APY)`

    Drawdown

        How much in percent terms the asset goes or can go down.

        Drawdown refers to the peak-to-trough decline in the value of an investment, usually measured as the percentage of an investment's peak value. It is a measure of the risk of an investment, as it indicates the amount that an investment can decline before it reaches a new high. Drawdown can also refer to the period of time during which an investment's value is in decline.

        See also

        - :term:`Maximum drawdown`

        - :term:`Risk-adjusted return`

    USDC

        USDC (USD Coin) is a :term:`stablecoin`, meaning it is a cryptocurrency that is pegged to the value of the US Dollar. It is designed to maintain a value of 1 USDC = 1 USD, and its value is backed by US dollars held in reserve. USDC is used for a variety of purposes in the cryptocurrency space, including as a unit of account for trading, for remittances and as a medium of exchange. It operates on the Ethereum blockchain and is a popular choice for traders looking for a stable store of value in the cryptocurrency markets.

        `Read more <https://www.circle.com/en/usdc>`__.\

        See also :term:`stablecoin`.

    Stablecoin

        A stablecoin is a type of cryptocurrency whose value is tied to an asset such as the U.S. dollar or gold to maintain a stable price.
        Stablecoins aim to provide price stability and reduce volatility compared to other cryptocurrencies.
        They are implemented as :term:`ERC-20` :term:`tokens <token>` on various :term:`blockchains <blockchain>` and
        managed by :term:`smart contracts <smart contract>`.

        Stablecoins are widely used in :term:`DeFi` as the :term:`quote token` in :term:`trading pairs <trading pair>`,
        as deposits in :term:`lending protocols <Aave>`, and as the base asset in :term:`liquidity pools <liquidity pool>`
        and :term:`vaults <vault>`.

        Example stablecoins include

        - Circle USD - :term:`USDC`

        - Binance dollar - BUSD

        - Tether dollar - USDT

        - :term:`USDF` (yield-bearing)

        `Browse stablecoin vaults on Trading Strategy <https://tradingstrategy.ai/trading-view/vaults/stablecoins>`__.

        See also

        - :term:`ERC-20`

        - :term:`Token`

        - :term:`Wallet`

        - :term:`Quote token`

        - :term:`DeFi`

        - :term:`RWA`

        - :term:`DEX`

        - :term:`Vault`

        - :term:`Depeg`

    Pine Script

        Pine Script is a popular :term:`backtesting <backtest>` framework for :term:`trading strategies <trading strategy>`.

        A proprietary trading strategy programming language for :term:`TradingView`. `Read more <https://www.tradingview.com/support/solutions/43000561836-what-is-pine-script/>`__.

        Pine Script is a high-level scripting language that is specifically designed for use in creating custom trading indicators and strategies for financial markets. It is used by traders to create custom technical indicators, such as moving averages, :term:`Bollinger Bands`, and Relative Strength Indicators, as well as more complex algorithms for automated trading.

        Pine Script also trades speed to limitations, and it cannot be used for complex trading strategies.

        See also

        - :term:`Trading strategy`

        - :term:`Backtest`

        - :term:`Trading Strategy Framework`

        - :term:`Python`

        - :term:`TradingView`

        - :term:`Bollinger Bands`

    TradingView

        Trading view is the world most popular trading strategy platform. It lets you discover investment ideas and showcase your talents to a large and active community of traders. Easy and intuitive for beginners, and powerful enough for advanced chartists. Trading View has all the charting tools you need to share and view trading ideas. Real-time data and browser-based charts let you do your research from anywhere, since there are no installations or complex setups. `Read more <https://www.quora.com/What-is-TradingView>`__.

    Bonding curve

        In a bonding curve based exchange, like an :term:`AMM`, market makers do not set limit
        orders to provide liquidity. Instead, the liquidity follows a predefined mathematical function. Every time
        there is a buy or a sell, the price moves up or down defined by this function.

        `Read more about xy=k curve slippage, price impact on Paradigm's post <https://research.paradigm.xyz/amm-price-impact>`_.

        See also: :term:`XY liquidity model`.

    XY liquidity model

        XY liquidity model, as known as XYK, is a :term:`bonding curve` model where the price of an asset follows the equation:

        :math:`x*y=k_{market\_maker}`

        This model was popularised by :term:`Uniswap` version 2 :term:`decentralised exchange`.
        Anyone can buy or sell coins by essentially shifting the market maker's, also known as a liquidity provider, position on the ``x*y=k`` curve.

        On Trading Strategy, the available liquidity is usually expressed as the US dollar amount of one side of the pair. For example adding 100 BNB + 5000 USD to the liquidity
        is presented as 5000 USD available liquidity.

        `Read more about slippage and price impact on Paradigm's post <https://research.paradigm.xyz/amm-price-impact>`_.

        `Read more about XY liquidity model <https://medium.com/phoenix-finance/understanding-the-xyk-model-of-pooled-liquidity-7340fdc20d9c>`_.

        See also

        - :term:`Price impact`

        - :term:`Slippage`

        - :term:`AMM`

        - :term:`Uniswap`

        - :term:`Liquidity provider`

        - :term:`Decentralised exchange`

    Price impact

        Price impact is the difference between the current market price and the price you will actually pay when performing a swap on a decentralised exchange.

        Price impact tells how much less your market taker order gets filled because there is not available liquidity.
        For example, if you are trying to buy 5000 USD worth of BNB token, but there isn't available liquidity
        you end up with 4980 USD worth of token at the end of the trade when you pay 5000 USD.
        The missing fill is the price impact.
        It can be expressed as USD value or as percent of the trade amount.

        Illiquid pairs have more price impact than liquid pairs.

        Liquidity provider fees are included in the price impact in AMM models.

        Another way to see this: AMMs usually have a trading fee, of 0.30%, for liquidity providers and sometimes for the protocol.
        This translates to a spread of 0.6% between the best buy order and the best sell order.
        In other words, even the most liquid AMM trade has an implicit 0.3% price impact. Note that due to competition, the LP fees
        are going down on newer AMMs.

        `Read a detailed analysis of how price impact is calculated on Uniswap v2 style AMMs <https://ethereum.stackexchange.com/a/111334/620>`_.

        `See ParaSwap documentation on price impact <https://doc.paraswap.network/price-impact-slippage>`_.

        See also :term:`XY liquidity model`.

        See also :term:`Slippage`.

    Slippage

        Slippage is the loss because markets changed after the trade was initiated but before it was executed.

        Slippage occurs because of changing market conditions between the moment the transaction is submitted and its verification.
        Slippage cannot be backtested easily, because it is based on the trade execution delays and those cannot be usually simulated
        (but can be measured).

        :term:`DEX <decentralised exchange>` swap orders have a slippage tolerance parameter with them. You set it when the order is created.
        If the price changes more then the slippage tolerance between the creation of the order and the execution of the order,
        the DEX will cancel the order (revert).

        Setting a low slippage tolerance value prevents frontrunning your trades, because frontrunners cannot
        extract more value than what your slippage tolerance is.

        `See ParaSwap's excellent documentation on slippage <https://doc.paraswap.network/price-impact-slippage>`_.

        See also

        - :term:`Price impact`

        - :term:`Decentralised exchange`

        - :term:`MEV`

    Mid Price

        The mid price, in the context of AMM, is the price that reflects the ratio of reserves in one or more pairs. There are three ways we can think about this price. Perhaps most simply, it defines the relative value of one token in terms of the other. It also represents the price at which you could theoretically trade an infinitesimal amount (ε) of one token for the other. Finally, it can be interpreted as the current market-clearing or fair value price of the assets.

        The mid price, in the context of an :term:`order book`-based exchange is :math:`(best bid + best ask) / 2`,
        i.e. the price between the best sell offer and the best buy offer.

        `More information about the mid price on Uniswap documentation <https://docs.uniswap.org/sdk/2.0.0/guides/pricing>`_.

    Rug pull

        A project where the development team or founders decide to maliciously cash out early, not
        fulfilling their promises and disappear with the investor money.

        A rug pull is a type of crypto scam in which fraudsters lie to the public to attract funding and quickly run off with investors' digital tokens. Developers behind rug pulls often promote their tokens on social media platforms to attract as many retail investors as possible. The name comes from the phrase "pulling the rug out" and involves a developer attracting investors to a new crypto project, then pulling away all liquidity.

        `One of the most famous rug pulls is Anubis ($60M taken) <https://decrypt.co/84924/anubisdao-investors-lose-60-million-in-alleged-rug-pull>`_.

    Strategy cycle

        In :term:`Trading Strategy Framework`, the strategy cycle refers to the timestamped process of developing, testing, and implementing a trading strategy.

        This process typically involves several steps, including research and analysis, design, optimization, backtesting, and live trading. The strategy cycle is an iterative process, and the results of each step can influence the next. The goal of the strategy cycle is to identify and develop a profitable and reliable trading strategy that can be consistently executed. The end result of the strategy cycle is a well-designed, thoroughly tested, and successfully deployed trading strategy that can help achieve investment goals.

        See :term:`cycle duration`.

    Cycle duration

        Cycle duration defines how often the strategy main loop triggers.
        This can be different from the candle :term:`bucket` the strategy is using.
        For example, a strategy can have a cycle duration of 16h and makes
        trades based on 4h candles.

    Enzyme protocol

        Enzyme is a fund back-office protocol for :term:`EVM-compatible` blockchains.

        Enzyme offers :term:`vaults <vault>` where investors can invest to different
        :term:`trading strategies <trading strategy>`. Enzyme protocol is :term:`non-custodial`.

        Read `Enzyme Finance <https://enzyme.finance/>`__ for more information.

        See also

        - :term:`Decentralised exchange`

        - :term:`Lending pool`

    Docker

        Linux process and packaging management framework. Ideal for managing
        long-running server-side processes.

        `See Docker.com for more information <https://www.docker.com/>`__.

        See also

        - :term:`Environment file`

        - :term:`Python`

    Vault

        In :term:`decentralised finance`, a vault refers to a :term:`smart contract`
        that manages assets, in non-custodial manner, for several stakeholders.
        Usually when you deposit to a vault you receive share or liquidity provider
        tokens as a return.

        Most vaults are :term:`self-custodial` and allow you to withdraw your assets at any time.

        Common vault applications:

        * **Yield farming vaults** that deploy assets across multiple protocols
        * **Lending optimisation** representing deposits in money markets
        * **Liquidity provision** for automated market makers
        * **Strategy vaults** implementing complex DeFi :term:`trading strategies <trading strategy>`

        A common vault smart contract standards are :term:`ERC-4626` and :term:`ERC-7540`.
        An example of vault :term:`protocol` are :term:`Lagoon` and :term:`Enzyme protocol`.

        See also

        - :term:`ERC-4626`

        - :term:`Lagoon`

        - :term:`Smart contract`

        - :term:`ERC-20`

        - :term:`Self-custodial`

        - :term:`Wallet`

        - :term:`Trading strategy`

        - :term:`ERC-7540`

        - :term:`Enzyme protocol`

        - :term:`Tokenised fund`

    Technical indicator

        A technical indicator, or just an indicator, is a calculated value
        indicating something about the state of the market.

        Indicators are usually based on :term:`OHLCV` data.

        By combining several indicators through :term:`technical analysis`,
        one can create automated :term:`trading strategies <trading strategy>`.

        Example technical indicators are e.g. :term:`EMA (exponential moving average) <EMA>`
        and :term:`Average Directional Index (ADX)`.

        If you are developing your algorithmic trading strategy using :term:`Trading Strategy framework`,
        see :ref:`technical analysis` documentation for available technical indicators.

        See also

        - :term:`Trading strategy`

        - :term:`Technical analysis`

        - :term:`Algorithmic trading`

        - :term:`EMA`

        - :term:`Average Directional Index (ADX)`

    EMA

        Exponential :term:`moving average`. One of the most common :term:`technical indicators <technical indicator>`.
        By comparing the current price of an asset to the moving average price,
        one can determine if the current price is likely dislodged above or
        below the market trend.

        `See this post for more information on simple and exponential moving average <https://school.stockcharts.com/doku.php?id=technical_indicators:moving_averages>`__.

        See also

        - :term:`Trading strategy`

        - :term:`Technical indicator`

    DeFi

        DeFi stands for :term:`Decentralised finance`.

        See :term:`decentralised finance` for the full description.

    Quantitative finance

        Quantitative analysis is the use of mathematical and statistical methods in finance and investment management. Those working in the field are quantitative analysts (quants). Quants tend to specialise in specific areas which may include derivative structuring or pricing, risk management, algorithmic trading and investment management.

        `Read more <https://en.wikipedia.org/wiki/Quantitative_analysis_(finance)>`__.

        See also

        - :term:`Decentralised finance`

        - :term:`Algorithmic trading`

    Python

        One of the most popular and loved programming languages.
        Python is the number one programming language in :term:`quantitative finance`.
        
        Python is a high-level, interpreted programming language known for its readability, simplicity, and versatility. It was first released in 1991 and has since become one of the most widely used programming languages in the world. Python is used for a variety of applications, including web development, scientific computing, data analysis, artificial intelligence, and more. It has a large standard library and a supportive community, making it easy to learn and use. Python is also highly extensible, allowing developers to add functionality through libraries and modules. With its clean syntax, readable code, and ease of use, Python is a popular choice for both beginner and experienced programmers.

        `Read more <https://python.org>`__.

    Market data feed

        A time-series data on which automated trade decisions are based on.
        One of the most common data feeds is the price data as :term:`OHLCV` :term:`candles <candle>`.

    Deterministic

        In mathematics, computer science and physics, a deterministic system is a system in which no randomness is involved in the development of future states of the system. A deterministic model will thus always produce the same output from a given starting condition or initial state.

        `Read more <https://en.wikipedia.org/wiki/Deterministic_system>`__.

    Position

        In :term:`trading strategy`, a position means a :term:`long <longing>` or :term:`short <shorting>` position of a particular
        asset betting the price of an asset goes up or down.

        In long positions,
        the trader expects the asset price go up, or appreciate. In short positions,
        the trade expects the asset price go down.

        A position can be a :term:`spot market` position or a :term:`levered <leverage>` position.

        See also

        - :term:`Trading strategy`

        - :term:`Shorting`

        - :term:`Longing`

        - :term:`Leverage`

        - :term:`Open position`

        - :term:`Closed position`

    Trading universe

        A trading universe describes all possible assets available for a :term:`strategy`
        for its to take different :term:`trading positions <position>`. The simple
        trading strategies trade only a single trading pair like ETH/USD. More complex
        strategies can have trading universe consisting of thousands of trading pairs
        and assets.

    Factor investing

        Factor investing is a :term:`trading strategy` that chooses securities based on attributes that have historically been associated with higher returns.

        There are two main types of factors: macroeconomic and style. Investing in factors can help improve portfolio outcomes, reduce volatility and enhance diversification.

        `Read more <https://learn.aikido.finance/blog/post/how-to-choose-an-algorithmic-trading-strategy-stocks/>`__.

        See also

        - :term:`Portfolio construction`

        - :term:`Portfolio`

        - :term:`Trading strategy`

        - :term:`Alpha`

    Barra factors

        Barra factors are the common explanatory variables in a Barra-style multi-factor risk model, the approach developed by Barr Rosenberg and the firm Barra, which is now part of MSCI. The model writes each asset's return over a period as its exposures to a set of factors multiplied by those factors' returns, plus a specific return the factors do not explain: :math:`r_i = \sum_k X_{ik} f_k + u_i`.

        The factor set usually includes a market or country factor, industry or sector factors, and style factors such as size, :term:`beta`, :term:`momentum`, short-term reversal, volatility, liquidity and value; crypto versions add funding-rate carry. Exposures :math:`X_{ik}` are characteristics observed at each date and standardised across assets, and the factor returns :math:`f_k` are estimated each period by a cross-sectional regression of asset returns on those exposures, often weighted by the square root of market capitalisation. This differs from the Fama-French approach, where factors are returns of long-short portfolios built from sorts and each asset's exposures are estimated by time-series regression.

        The model is used to forecast a covariance matrix from a small factor covariance matrix plus specific variances, to decompose portfolio risk and attribute performance, to neutralise a portfolio or signal against known exposures, and to isolate the specific return in which any asset-specific edge has to be found. The results depend on the chosen factors and on measuring exposures as :term:`point-in-time data`. A factor's return series describes a gross, idealised portfolio, not a strategy that can be traded after costs.

        See also

        - :term:`Factor investing`

        - :term:`Residualisation`

        - :term:`Factor neutralisation`

        - :term:`Cross-sectional analysis`

        - :term:`Market neutral strategy`

        Research and literature

        - Barr Rosenberg, `Extra-Market Components of Covariance in Security Returns <https://doi.org/10.2307/2330104>`__, *Journal of Financial and Quantitative Analysis* 9(2), 1974.

        - Astraeus, :ref:`What drives crypto returns over time? A PIT Barra Factor Model <what-drives-crypto-returns-pit-barra-factor-model>`, a Barra-style model for crypto perpetual futures.

    Barra factor model

        See :term:`Barra factors`.

    Alpha generation platform

        In :term:`quantitative finance`, alpha generation platform is a technology used in algorithmic trading to develop quantitative financial models, or :term:`trading strategies <trading strategy>`, that generate consistent returns.

        Alpha generation platforms are tools used by hedge funds, banks, CTAs and other financial institutions to help develop and test quantitative trading strategies.
        Alpha generation platforms support quants in the creation of efficient and productive quantitative trading strategies.

        `Read more <https://en.wikipedia.org/wiki/Alpha_generation_platform>`__.

        See

        - :term:`Alpha`

        - :term:`Alpha model`

        - :term:`Portfolio construction`

        - :term:`Trading strategy`

    Native token

        Also known as "gas token". The native token is the cryptocurrency used to pay
        transaction fees on :term:`EVM-compatible` blockchain. For Ethereum it is ETH,
        for Polygon it is MATIC and for Binance Smart Chain it is BNB.

        See also

        - :term:`ERC-20`

        - :term:`Base token`

        - :term:`Quote token`

    TWAP

        TWAP or Time-weighted Average Price is a calculation that defines the weighted average price over a specified period.

        The real-time price of decentralised exchanges is subject to quite easy manipulation, especially within the
        range of one block. A manipulator can use flash loans to access large amount of capital and make trades
        that a normal trader would not do.

        These kind of attacks may cause very high/low price candles. Using the TWAP price mitigates
        the risk of performing e.g. an unnecessary :term:`stop loss` trigger on a manipulated price.

        `On the security and compromises of price oracles <https://ethereum.stackexchange.com/a/114990/620>`__.

        `Read Uniswap v3 TWAP oracle manipulation cost <https://github.com/euler-xyz/uni-v3-twap-manipulation/blob/master/cost-of-attack.pdf>`__.

        See also

        - :term:`Trading strategy`

    Face value

        In finance, the face value is the nominal value of a financial instrument such as a bond, stock, or currency. For a bond, the face value is the amount that the bond will be worth when it matures. For a stock, the face value is the original value assigned to the stock when it is issued. For currency, the face value is the value printed on the currency.

        For example, Digital Currency Group took over the defaulted Three Arrows Capital
        loan of $1.1B from its subsidiary, Genesis
        `at its face value <https://twitter.com/ramahluwalia/status/1613040794725670914>`__
        even though
        it is unlikely the money will ever be recovered. The fair value
        of this loan would have been much less.

        See also :term:`Fair value`.

    Fair value

        In finance, fair value is an estimate of the intrinsic value of an asset or liability, based on the most recent market data or other relevant information. The concept of fair value is used to measure the value of an asset or liability that is not traded in an active market, such as in accounting and financial reporting.
        It's the estimated amount for which an asset or liability should exchange on the measurement date between a willing buyer and a willing seller in an arm's-length transaction.
        It's used for financial reporting and taxes, among other purposes. The calculation can be complex, as it often involves estimates and assumptions about future events, such as cash flow projections, volatility, risk, and other factors.

        For example, Digital Currency Group took over the defaulted Three Arrows Capital
        loan of $1.1B from its subsdiary Genesis
        `at its face value <https://twitter.com/ramahluwalia/status/1613040794725670914>`__
        even though
        it is unlikely the money will ever be recovered. The fair value
        of this loan would have been much less.

        See also :term:`Face value`.

    Liquidity mining

        Liquidity mining is a process where :term:`AMM` liquidity providers for a token are subsidised
        from a token treasury.

        Effectively, you are paying people to create liquidity in an :term:`AMM` :term:`trading pair` or
        an :term:`order book`.

        This is to bootstrap the liquidity from zero to meaningful level, so that users and traders
        can enter and exit positions without significant :term:`price impact`. The liquidity mining
        program assumes that after a certain liquidity level is artificially bootstrapped,
        it can maintain itself better as it has attracted active traders with larger capital pools
        who now have started to trade the token.

        See also

        - :term:`Token distribution`

        - :term:`Airdrop`

        - :term:`Yield farming`

        - :term:`Trading pair`

        - :term:`AMM`

        - :term:`Price impact`

        - :term:`Order book`

    Mercenary capital

        In :term:`decentralised finance`, mercenary capital is a term used to refer to cryptocurrency investment and trading funds
        who chase :term:`liquidity mining` and other token rewards without long term commitment
        to the token success.

        Mercenary capital moves from a project to a project, chasing
        best subsidised :term:`yield farming` and :term:`liquidity mining` opportunities,
        without actually contributing to the token success any way.

        See also

        - :term:`Yield farming`

        - :term:`Liquidity mining`

        - :term:`Token distribution`

        - :term:`Real yield`

        - :term:`Decentralised finance`

    Poetry

        Poetry is a tool for dependency management and packaging in Python. It allows you to declare the libraries your project depends on and it will manage (install/update) them for you. Poetry offers a lockfile to ensure repeatable installs, and can build your project for distribution.

        `Read more in Poetry documentation <https://python-poetry.org/docs/>`__.

        See also

        - :term:`Python`

        - :term:`Jupyter notebook`

    Google Colab

        Google Colab is a free Jupyter notebook environment that runs entirely in the cloud.
        It does not require a setup and allows users to combine executable code, rich text, images, HTML, LaTeX and more in a single document.
        It provides free access to GPUs and TPUs for anyone who needs them to build machine learning or deep learning models.

        `Read more <https://research.google.com/colaboratory/>`__.

        See also

        - :term:`Python`

        - :term:`Jupyter notebook`

    PyCharm

        PyCharm is an integrated development environment (IDE) used for programming in Python.
        It provides code analysis, a graphical debugger, an integrated unit tester, integration with version control systems, and supports web development. PyCharm also has a free version specifically designed for education purposes. PyCharm supports Jupyter Notebooks well.

        `Read more <https://www.jetbrains.com/pycharm/>`__

        See also

        - :term:`Python`

        - :term:`Jupyter notebook`

    Visual Studio Code

        Visual Studio Code (VS Code) is a source-code editor made by Microsoft for Windows, Linux and macOS. . VS Code is free and optimised for building and debugging modern web and cloud applications. It comes with features such as code editing, debugging, integrated Git control, syntax highlighting, intelligent code completion, snippets, and more. Visual Studio Code
        is excellent for editing Jupyter notebooks.

        `Read more <https://code.visualstudio.com/>`__

        See also

        - :term:`Python`

        - :term:`Jupyter notebook`

    DEX

        DEX is an acronym for :term:`DEcentralised eXchange`.

        For more information see :term:`decentralised exchange` description.

    CEX

        CEX is an acronym for a centralised cryptocurrency exchange.

        It is the opposite of :term:`DEX`. In a centralised cryptocurrency exchange,
        the exchange takes custody of your assets in a non-transparent manner. You are 100%
        trusting that the exchange does not have technical issues or fraud issues
        when it comes to managing your assets.

    MEV

        Malicious Extractable Value (MEV) is a measure of the profit a blockchain block producer can make through their ability to arbitrarily include, exclude, or re-order transactions during the block production process. It refers to the maximum amount of value that can be extracted from block production in excess of the standard block reward and gas fees.

        MEV is also known as Miner Extractable Value (original proof-of-work term) and Maximum Extractable Value.

        MEV is applicable to a blockchain that have a consensus model where there is a single elected leader for each block, round or epoch (terminology varies).
        This leader sees the content of new transactions and can decide what are transactions and which order they are going to be included in the next block,
        effectively deciding the final execution order of the transcations.
        The leader can also insert their own transactions to at any point of the new block.
        If any of transactions contain trades, the leader can insert their own trades before or after the transactions of other blockchain users.

        A block producer in a position to do MEV can harm traders in multiple ways:

        - MEV operators *frontrun* trades and :term:`liquidity provisions <Liquidity provision>` to get a better price for themselves as they see the market is about to change,
          by inserting their own trades before others.

        - MEV operators perform `sandwitch attack <https://tradingstrategy.ai/glossary/evm>`__ to manipulation the market, by frontrunning and backrunning s single trade to set the price to some arbitrary value.

        - MEV operators *backrun* trades and extract any arbitrage opportunities which open up after executing a trade.

        Because of MEV, traders using blockchain may lose money they would not lost in trading otherwise.
        Ethereum mainnet block producers have been manipulating onchain markets via MEV since 2020. This money goes to the block producers as excessive profits from their MEV trades.
        Most of MEV is a harmful for traders and protocols as it extracts value out from the system and moves it to a third party, unrelated to the actual trading activity. If a rational trader
        can choose between two otherwise equal markets, they will always choose the market without MEV.

        From community acceptance and legal standpoint a third-party MEV, where traders and the protocols are not participants, can be considered harmful:

        - Frontrunning and market manipulation are illegal in many jurisdictions and different contexts.

        -`Backrunning is generally found acceptable <https://twitter.com/TradingProtocol/status/1697627466267779389>`__,
          especially if it distributes some of arbitrage profits back to traders and protocols.

        Not all blockchains are suspectible to MEV.
        Getting rid of MEV is often referred as "solving MEV" or "minimising MEV."

        MEV can be prevented and mitigated by

        - Making transactions invisible to block producers. This is called to shuttering or shielding. One way to achieve this
          is to use two-phase `commit and reveal scheme <https://en.wikipedia.org/wiki/Commitment_scheme>`__, also known as commitment scheme. for including transactions in a block.
          In this scheme, the block producers ability to see the transaction content is removed. Commit-and-reveal schemes can happen on the block production level (hardcoded
          for all transactions) or on the application level (a special :term:`DEX` smart contract needed with two separate transactions).
          `Shutter Network <https://shutter.network/>`__ is a commit-and-reveal scheme for :term:`EVM` block building. Commit-and-reveal schemes usually do not
          remove the block producers ability to do backrunning.

        - Setting a :term:`slippage` tolerance for traders. The slippage is the amount of price change between the user creating a trade
          and the time the trade gets executed. If the trade outcome is not within the slippage tolerance, the trade fails and the trader
          may try again. The slippage tolerance sets the upper bound for the value frontrun and sandwich attacks can extract. However,
          the requirement to use tight slippage tolerance to avoid harmful MEV will also cause legimate trades to fail, and MEV participants
          will still extract value, just lower.

        - Using private mempools. A mempool is a public peer-to-peer network where transactions are broadcasted before they are included in a block.
          A private mempool operator submits transactions to the block producers with a honour agreement "do not negatively manipulate these"
          and there is some sort of revenue sharing agreement with the private mempool operator and block producers about this.
          Multiple private mempool solutions for :term:`EVM` blockchains exist. Users are incentivised to use a private mempool
          by paying back some of the backrun arbitrage profits from users trades in the form of a kickback.
          A simple solution for ordinary users is to change the :term:`JSON-RPC` node configuraiton of a wallet to point to  in the form of a kickback.
          a private mempool, like `MEV Blocker <https://mevblocker.io/>`__. So far all private mempools are trust-based, so they are not ideal
          solution as a rogue private mempool operator does not need to respect any honour agreements.

        - Backrunning built into the protocol itself to capture any arbitrage left after routing a trade. Osmosis is doing this
          if the form of `ProtoRev module <https://docs.osmosis.zone/osmosis-core/modules/protorev/>`__. More about `ProtoRev solution here <https://osmosis.zone/blog/osmosis-protorev-by-skip-protocol-onchain-app-directed-arbitrage>`__.
        - Most :term:`EVM-compatible` blockchains and virtual machines are not powerful enough to do backrunning onchain, but off-chain solutions like `CowSwap <https://swap.cow.fi/>`__ and `MEV Blocker <https://mevblocker.io/>`__ exist.

        - Creating a blockchain block production system where there is no single leader who can decide on transactions. `See Advanced consensys system design presentation here <https://www.youtube.com/watch?v=SFpEPjY-sxs>`__.

        - Having a blockchain that is too dumb to support logic needed to calculate trades. Bitcoin is such a blockchain and that's
          why there cannot be trading on Bitcoin, and all of its trading needs to happen outside native Bitcoin blockchain.

        - CEX-DEX arbitrage, though not always MEV but harmful for :term:`decentralised finance` ecosystem due to its harm for passive liquiditity providers, can be mitigated with dynamic fees, introduced by :term:`Uniswap` version 4. `More on dynamic fees mitigating arbitrage here <https://doseofdefi.substack.com/p/uniswap-v4-and-ambient-finance-fresh>`__.

        Read elsewhere

        - `Toxic MEV <https://info.zeromev.org/terms.html#toxic-mev>`__

        - `Frontrunning explorer <https://info.zeromev.org/explorer.html>`__

        See also

        - :term:`DEX`

        - :term:`High-frequency trading`

        - :term:`Trading strategy`

        - :term:`Slippage`

        - :term:`EVM`

        - :term:`Decentralised finance`

        - :term:`Uniswap`

    Rebase token

        Rebase tokens, also known as elastic tokens, are cryptocurrencies whose supply is algorithmically adjusted in order to control its price. They adjust their circulating supply in response to price fluctuation and are designed in a way that the circulating token supply adjusts (increases or decreases) automatically according to a predetermined formula.

        `An example of a rebase token is Klima <https://tradingstrategy.ai/trading-view/polygon/tokens/0x4e78011ce80ee02d2c3e649fb657e45898257815>`__.

        See also

        - :term:`Token`

    Honey pot

        In :term:`decentralised finance` a honey pot describes a trading pair or a token
        designed to fool :term:`trading strategies <trading strategy>`. This is made possible
        by :term:`ERC-20` flexibility allowing it to have custom transfer and ownership rules,
        where the token owner and deployer manipulates balances.

        The scams include "buy only" tokens, tokens with :term:`token tax` or
        trading pools where the owner can drain :term:`quote token` away. Usually
        :term:`trading algorithms <trading algorithm>` are baited with "up only" price manipulation
        techniques and wash trading to believe that the trading pair is robust with good momentum
        and volume.

        See also

        - :term:`Token tax`

        - :term:`Decentralised finance`

        - :term:`ERC-20`

        - :term:`Quote token`

        - :term:`Trading strategy`

    Decentralised finance

        Decentralised finance (DeFi) is an emerging financial technology that challenges the current centralised banking system.

        Decentralised finance refers to a set of newly emerging financial products and services that operate on blockchains using cryptocurrency and
        :term:`smart contract` technology.
        DeFi eliminates the fees that banks and other financial institutions charge, making it more accessible to anyone with an internet connection.
        Thus, decentralised finance is the opposite of :term:`traditional finance` (TradFi).

        Decentralised finance activities happen :term:`onchain`,
        and are :term:`protocol` based where users connect with their :term:`wallets <wallet>`.
        The underlying concept that DeFi services are :term:`non-custodial` without direct counterparty humans
        and intermediates make them very efficient. Different decentralised finance protocols can be effectively
        :term:`composed <composability>` to more complex financial applications.

        Decentralised finance can be seen to be a subset of :term:`web3`. If decentralised finance
        trades real-world assets, they are called :term:`RWAs <RWA>`.

        Example decentralised finance protocols includ
        :term:`decentralised exchanges <decentralised exchange>`,
        like :term:`Uniswap` and :term:`lending protocols <lending protocol>` like :term:`Aave`.
        Other famous decentralised finance protocols include Curve, MakerDAO, Compound,
        Euler and SushiSwap.

        See also

        - :term:`Traditional finance`

        - :term:`Protocol`

        - :term:`Decentralised exchange`

        - :term:`Web3`

        - :term:`RWA`

        - :term:`Non-custodial`

        - :term:`Onchain`

        - :term:`Smart contract`

        - :term:`Stablecoin`

        - :term:`Wallet`

        - :term:`Composability`

        - :term:`Lending protocol`

        - :term:`Tokenised fund`

        - :term:`Aave`

        - :term:`Uniswap`

    Algorithmic trading

        Algorithmic trading is a method of executing orders using automated pre-programmed trading instructions accounting for variables such as time, price, and volume.

        It involves making trading decisions based on pre-set rules that are programmed into a computer. :term:`Python` is often used for algorithmic trading due to its ability to handle complex calculations and its flexibility. Algorithmic trading strategies can be used to find potential trades and optimise the timing of trades.

        Developing algorithmic trading strategies is called :term:`backtesting <backtest>`.

        See also

        - :term:`Trading strategy`

        - :term:`Automated trading strategy`

        - :term:`Machine learning`

        - :term:`Python`

        - :term:`Backtest`

    Automated trading strategy

        Automated trading strategies are computer programs that follow a defined set of instructions to execute trade orders.

        Common automated trading strategies include moving average cross strategies, which buy when the stock price rises above the moving average and sell when it falls below, and trend-following strategies, which follow the mainstream trends and momentum in the market.

        See also

        - :term:`Trading strategy`

        - :term:`Algorithmic trading`

        - :term:`alpha generation platform`

    Trading algorithm

        Algorithmic trading is a method of executing orders using automated pre-programmed trading instructions accounting for variables such as time, price, and volume. Trading algorithms can be fundamentally driven or based on quantitative signals, and can be created using Python with tools such as Trading Strategy.

        See also :term:`algorithmic trading` and :term:`automated trading strategy`.

    Token tax

        A “token” tax is a term often used to describe tokens with transfer fees that cause deflation or redistribute trade profits to the protocol development:

        - Each time a token is transferred, some transferred amount is burned, redirected to a development fund or otherwise “taxed”.

        - Token tax is usually paid by the originator wallet that initiates the transfer. The tax is taken from the sent amount during the transfer: initiated transfer amount > received transfer amount.

        - Token tax may also reduce the token supply, thus creating deflationary tokens. The deflationary assumption comes from the economic theory that by reducing the supply, the value of the goods should go up. The most famous cryptocurrency having such deflationary mechanics is Ethereum and its EIP-1559 burning mechanism.

        - Token tax can redirect some of the transfer and trading fees to the protocol development fund. This can guarantee sustainable protocol development outside any initial fundraising.

        Usually, the token tax term is not used for the native gas token on a blockchain, like Ether (ETH) on Ethereum, where any transfer fee is considered to be a natural part of the core protocol. The token tax term applies to ERC-20-like tokens that historically have lacked transfer fee features. There is no terminology standard, so different terms are applied in different contexts.

        Different % amounts of “taxes” may apply to different types of transactions like buy, sell, and treasury management.

        `Read more about token tax <https://tradingstrategy.ai/blog/transfer-fees-token-taxes-and-honeypots>`__ in our introduction blog post.

        Taxed tokens are not supported by Uniswap 3. Note that any bridged tokens cannot have transfer fees,
        so if you bridge a taxed token from Ethereum mainnet e.g. to Polygon it will work on Uniswap v3.

        - `Uniswap v3 documentation about token transfer fees <https://docs.uniswap.org/concepts/protocol/integration-issues#fee-on-transfer-tokens>`__

        - `The underlying issue on Paxos Gold (PAXG) token on Uniswap v3 <https://github.com/Uniswap/v3-core/issues/565#issuecomment-1158039767>`__

        - `PAXG token trading on Uniswap v3 on Polygon <https://tradingstrategy.ai/trading-view/polygon/uniswap-v3/paxg-usdc-fee-30>`__

        See also

        - :term:`swap fee`

        - :term:`honey pot`
        
    Order book
    
        An order book is a type of market that operates based on an order book, a record of all buy and sell orders for a particular asset.

        In an order book exchange, users can place limit orders, specifying the price and quantity they are willing to buy or sell an asset for. When a matching buy and sell order is found, a trade is executed, and the exchange takes a small fee for facilitating the transaction. Order book exchanges provide more precise price discovery and allow users to take advantage of market inefficiencies, but can suffer from liquidity issues and are more susceptible to front-running and other forms of market manipulation.

        Overall, order book exchanges offer a more traditional trading experience compared to :term:`Automated Market Maker (AMM) <AMM>` exchanges, but with the added benefits of being decentralised and secure.

        See also

        - :term:`AMM`

        - :term:`CLMM`

        - :term:`Decentralised exchange`

    Limit order

        See :term:`order book`.

    Bear market
    
        A bear market is a condition in the stock market where the overall trend is downward and prices are falling. It is characterised by widespread pessimism and negative investor sentiment, leading to a decrease in the prices of securities. In a bear market, most asset classes tend to decline, and it can last anywhere from a few months to several years. During a bear market, it is common for investors to sell their holdings, leading to further declines in prices. The opposite of a bear market is a :term:`bull market`, where prices are rising and investor sentiment is positive. Bear markets can be caused by various factors, such as economic recession, high unemployment, and declining corporate earnings.

    Bull market
    
        A bull market is a condition in the stock market where the overall trend is upward and prices are rising. It is characterised by widespread optimism and positive investor sentiment, leading to an increase in the prices of securities. In a bull market, most asset classes tend to rise, and it can last anywhere from a few months to several years. During a bull market, it is common for investors to buy assets, leading to further price increases. The opposite of a bull market is a bear market, where prices are falling and investor sentiment is negative. Bull markets can be driven by various factors, such as a strong economy, low unemployment, and rising corporate earnings.

    Mean reversion
    
        A mean reversion strategy is a type of :term:`trading strategy` that assumes that prices of an asset will eventually return to their :term:`average <EMA>` or mean levels over time.

        This strategy is based on the idea that prices tend to move in cycles and that extreme deviations from the average are temporary
        and eventually return to their :term:`historical <historical market data>` average.
        In a mean reversion strategy, a trader buys an asset when its price is lower than its average and sells when the price is higher than its average,
        with the goal of profiting from the reversion to the mean. Mean reversion strategies can be applied to a variety of assets,
        such as stocks, bonds, commodities, and currencies, and are commonly used in quantitative finance and :term:`algorithmic trading`.

        Vaults using this strategy: `mean reversion <https://tradingstrategy.ai/vaults/strategies/mean-reversion>`__, `grid trading <https://tradingstrategy.ai/vaults/strategies/grid-trading>`__ and `martingale-like <https://tradingstrategy.ai/vaults/strategies/martingale-like>`__ vaults. See also :term:`martingale strategy`, :term:`grid trading` and :term:`averaging down`.

        See also

        - :term:`Technical indicator`

        - :term:`Historical market data`

        - :term:`Trading strategy`

        - :term:`Trend`

        - :term:`EMA`

        - :term:`Algorithmic trading`

        - :term:`Short volatility`

    Swing trading
    
        Swing trading is a type of short-term trading strategy that aims to take advantage of intermediate-term price movements, typically holding positions for several days to a few weeks. The goal of swing trading is to identify trends and ride them for a profit, rather than trying to predict the market's direction in the long-term. Swing traders use technical analysis to identify potential trades, focusing on price patterns, support and resistance levels, and momentum indicators. They typically trade more frequently than long-term investors and hold positions for a shorter period, but with the potential for larger profits or losses. Swing trading can be used in a variety of markets, including stocks, bonds, commodities, and currencies.

    Dollar cost averaging (DCA)
    
        Dollar cost averaging (DCA) is an investment strategy in which an investor divides a larger sum of money into smaller investments, made at regular intervals over a longer period of time. The goal of dollar cost averaging is to reduce the impact of market volatility on the investment portfolio by spreading out the investment over time, rather than investing the entire amount at once.

        For example, an investor who wants to invest $10,000 in a stock may choose to invest $1,000 every month for 10 months, rather than investing the full $10,000 in one lump sum. 

        This approach can help to reduce the impact of short-term market fluctuations and allow the investor to accumulate more shares when prices are low and fewer shares when prices are high.

        Not to be confused with a "DCA bot" that adds to a losing position; see :term:`averaging down`.

    Longing

        Longing means to make a trade where one assumes the price of an asset is going up.

        To go long is the opposite of :term:`shorting`.

        - Longs can be be :term:`spot market` purchases (consider it as :term:`1x leverage <leverage>`

        - Longs can be :term:`levered <leverage>` for higher profits on success

        In decentralised finance, you can build a levered long trade using :term:`lending protocols <lending protocol>`.

        See also

        - :term:`Shorting`

        - :term:`Spot market`

        - :term:`Decentralised finance`

        - :term:`Lending protocol`

        - :term:`Trading strategy`

        - :term:`Leverage`

    Shorting
    
        Short selling, also known as shorting or going short, is a :term:`trading strategy` in which an investor borrows as aasset, sells the borrowed asset, and then aims to buy the asset back at a lower price to make a profit.

        The goal of short selling is to profit from a decline in the price of the security being shorted. In a short sale, the investor borrows shares from another investor, typically through a brokerage, and sells the borrowed shares on the open market. If the price of the security drops, the investor can buy the shares back at a lower price and return the borrowed shares to the lender, pocketing the difference as profit. However, if the price of the security increases, the short seller incurs a loss, which can be unlimited.

        Short selling is a high-risk strategy that requires a solid understanding of market dynamics and a careful risk management plan.

        In :term:`decentralised finance`, you can build a short trade using :term:`lending protocols <lending protocol>`.

        See also

        - :term:`Longing`

        - :term:`Decentralised finance`

        - :term:`Decentralised exchange`

        - :term:`Lending protocol`

        - :term:`Trading strategy`

        - :term:`Liquidation`

    Quantitative analysis

        Quantitative analysis is a method of evaluating securities by using mathematical and statistical models. It is a data-driven approach to investment that involves the use of numerical and computational techniques to analyse financial data and make investment decisions.

        Quant traders, use tools such as statistical models, algorithms, and high-frequency trading technology to analyse market data, identify trends, and make predictions about future market movements. They rely on historical data, such as stock prices, interest rates, and economic indicators, to develop their models and test their predictions.
        
        Quantitative analysis is commonly used in the field of finance, particularly in hedge funds and institutional trading desks, and can be applied to a variety of asset classes, including stocks, bonds, commodities, and currencies.

    Quant
    
        Quants are financial professionals who specialise in the use of quantitative methods to analyse financial data and make investment decisions. They are experts in mathematics, statistics, and computer science and use complex models and algorithms to analyse financial data and make predictions about market movements

        Quants work in a variety of settings, including hedge funds, investment banks, and asset management firms, and play a significant role in the field of finance. They use their expertise in data analysis and modelling to develop trading strategies and make investment decisions, often using high-frequency trading technology to execute their trades.

        Quants are known for their ability to analyse large amounts of financial data and make decisions quickly, using a data-driven approach to investment.

        See also

        - :term:`Trading strategy`

        - :term:`Strategy developer`

        - :term:`Quantitative analysis`

    Strategy developer
    
        A strategy developer is a financial professional who designs and implements investment strategies. They are responsible for analysing market data, identifying trends and opportunities, and creating investment plans that aim to achieve specific financial goals. 

        Strategy developers use a combination of quantitative and qualitative analysis to make investment decisions, drawing on their expertise in economics, finance, mathematics, and computer science. They also use a variety of tools and technologies, including statistical models, algorithms, and high-frequency trading systems, to support their work.

        Strategy developers work in a variety of settings, including hedge funds, asset management firms, and investment banks, and may specialise in a specific asset class, such as stocks, bonds, commodities, or currencies. They are typically highly skilled and experienced professionals who have a deep understanding of financial markets and investment strategies. Effective strategy development requires a combination of technical expertise, market knowledge, and creativity, as well as a sound risk management plan to ensure that investment decisions align with the goals and risk tolerance of the investor.

        See also

        - :term:`Quant`

        - :term:`Trading strategy`

        - :term:`Quantitative analysis`
        
    Public trading strategy
    
        A public trading strategy is an investment approach that is disclosed to and available for use by the general public. This type of strategy is often marketed and sold through books, courses, seminars, or other educational materials. Public trading strategies are designed to provide individuals with a set of guidelines and rules for making investment decisions in financial markets. They typically involve the use of technical analysis, fundamental analysis, or a combination of both to identify opportunities in various asset classes, such as stocks, bonds, commodities, or currencies.

        Public trading strategies may also incorporate elements of quantitative analysis, using mathematical models and algorithms to analyse market data and make predictions about market movements. The goal of a public trading strategy is to provide individuals with a systematic approach to investing that can help them achieve their financial goals.

    Private trading strategy
    
        A private trading strategy is an investment approach that is not publicly disclosed and is only available to a select group of individuals or institutions. Unlike public trading strategies, which are widely available and marketed to the general public, private trading strategies are typically developed and used by professional traders, hedge funds, or other institutional investors.

        Private trading strategies may be based on proprietary algorithms, mathematical models, or unique market insights and are typically designed to provide an edge over more widely available public strategies. The use of private trading strategies can be a means for institutional investors to achieve higher returns and to gain an advantage over the general public in competitive financial markets.

    Historical market data
    
        Historical market data refers to past market information, including prices, volume, and other related metrics, for a specific security, asset class, or financial market. This data is used by traders, investors, and financial professionals to analyse market trends, evaluate investment opportunities, and make informed investment decisions.

        Historical market data can be collected and analysed over various time frames, including daily, weekly, monthly, or even yearly, and can cover different asset classes, including stocks, bonds, commodities, and currencies. This information is critical in providing insights into past market behaviour and can be used to identify patterns and trends, develop trading strategies, and make informed predictions about future market movements.

        Historical market data is widely available through a variety of sources, including financial data providers, stock exchanges, and government agencies.

        You can download :term:`decentralised finance` historical data using :term:`Trading Strategy client`.

        See also

        - :term:`OHLCV`

        - :term:`Dataset`

        - :term:`Trading strategy`

        - :term:`Backtest`

        - :term:`Trading Strategy client`

    Trend

        A trend is a general direction of change in a set of data or a market over time. In the financial markets, trends refer to the general direction of prices for a specific security, asset class, or market index. Trends can be either up, down, or sideways, and they can occur over various time frames, including short-term (such as minutes or hours), intermediate-term (such as days or weeks), or long-term (such as months or years).

        Trends are important in investment decision-making as they provide insights into market behavior and can indicate potential opportunities for buying or selling securities. Traders and investors often use :term:`technical analysis` to identify and track trends, using tools such as trendlines, :term:`moving averages <EMA>`, and momentum indicators.

        See also

        - :term:`Trend-following`

        - :term:`Technical indicator`

        - :term:`Trading strategy`

        - :term:`EMA`

    Trend-following

        Trend-following is a :term:`trading strategy` that follows a :term:`trend`.

        Trend-following is a trading strategy that seeks to profit from the directional movement of prices in financial markets. The strategy involves analyzing the historical price data of an asset to identify trends and then making trades in the direction of the trend.

        Trend-following traders typically use technical analysis tools and :term:`technical indicators <technical indicator>`, such as :term:`moving averages <EMA>`, trend lines, and momentum indicators, to identify trends and determine when to enter or exit trades. The goal is to buy an asset when the trend is bullish (i.e., prices are rising) and sell it when the trend is bearish (i.e., prices are falling).

        The key principle of trend-following is to let profits run and cut losses quickly. This means that trend-following traders will typically use :term:`stop loss` orders or other risk management techniques to limit their potential losses if the trend reverses.

        Trend-following strategies can be applied to a wide range of financial instruments, including stocks, bonds, currencies, and commodities. The strategy is popular among both individual and institutional traders and has been used successfully by many well-known traders and hedge funds.

        One potential disadvantage of trend-following is that it can be subject to false signals and whipsaws, particularly in volatile or choppy markets. In addition, trend-following can be slow to react to sudden market shifts or changes in investor sentiment, which can result in missed opportunities or losses. As with any trading strategy, it's important to carefully consider the risks and benefits of trend-following and to use it in combination with other tools and techniques to manage risk and optimize performance.

        Vaults using this strategy: `trend-following vaults <https://tradingstrategy.ai/vaults/strategies/trend-following>`__. See also :term:`anti-martingale strategy`.

        See also

        - :term:`Trend`

        - :term:`Technical indicator`

        - :term:`Trading strategy`

        - :term:`Long volatility`

    Momentum

        In :term:`trading strategy`, momentum refers to the rate of change in the price of a financial asset over a given period of time.

        The price change si often expressed as a change in the :term:`open-close data <OHLCV>`. E.g. the price of an asset
        at the opening of the week vs. closing price as the end of the week.

        Momentum traders seek to profit from short-term price trends by buying assets that have been performing well and selling those that have been performing poorly.

        Momentum traders typically use technical analysis to identify assets that are exhibiting strong positive or negative momentum. They may look at indicators such as :term:`moving averages <EMA>`, relative strength index (:term:`RSI`), and MACD (moving average convergence divergence) to determine the current trend and potential entry and exit points.

        One common strategy used by momentum traders is to buy assets that have recently experienced a significant price increase, on the assumption that the upward trend will continue. This is known as a "breakout" strategy. Conversely, they may sell assets that have experienced a significant price decrease, on the assumption that the downward trend will continue.

        It is important to note that momentum trading can be risky, as price trends can quickly reverse direction, leading to significant losses if a trader's positions are not properly managed. It is therefore important for traders to have a well-defined strategy, strict risk management rules, and the discipline to stick to their plan even in the face of short-term fluctuations.

        See also

        - :term:`OHLCV`

        - :term:`Trend`

        - :term:`Technical indicator`

        - :term:`EMA`

        - :term:`Trading strategy`

    Bollinger bands
    
        Bollinger Bands are a :term:`technical analysis` indicator used to measure market :term:`volatility` and identify potential buying or selling opportunities. The indicator consists of a set of three lines plotted on a price chart, with the middle line being a simple :term:`moving average` of the security's price, and the upper and lower bands serving as a measure of volatility, typically set 2 standard deviations away from the moving average.

        In a market with low volatility, the Bollinger Bands will be closer together, while in a market with high volatility, the bands will be further apart. When prices move outside the upper band, it can be a sign that the security is overbought, and a potential selling opportunity, while a move below the lower band can indicate that the security is oversold and a potential buying opportunity.

        Bollinger Bands are widely used by traders and investors in making investment decisions, as well as in setting stop-loss orders and determining potential profit targets.

        `Read technical deep dive into Bollinger Bands <https://school.stockcharts.com/doku.php?id=technical_indicators:bollinger_bands>`__.

        See also

        - :term:`Technical indicator`

        - :term:`Trading strategy`

        - :term:`Trend`

    Relative strength index (RSI)

        The Relative Strength Index (RSI) is a popular momentum indicator used in :term:`technical analysis` to measure the strength of a security's price action. It compares the magnitude of recent gains to recent losses, in order to determine overbought or oversold conditions, and potential buying or selling opportunities.

        The RSI is calculated as a ratio of average gains to average losses, and is represented as a value between 0 and 100. Values above 70 are considered overbought and may indicate a potential sell opportunity, while values below 30 are considered oversold and may indicate a potential buy opportunity. The RSI can be used for various time frames and for multiple securities, including individual stocks, bonds, commodities, and currencies.

        See also

        - :term:`Technical indicator`

        - :term:`OHLCV`

        - :term:`Trend`

        - :term:`EMA`

        - :term:`Trading strategy`

    RSI

        See :term:`Relative strength index (RSI)`

    Fundamental analysis
    
        Fundamental analysis is a method used in finance and investing to evaluate the intrinsic value of a security or asset by examining its underlying economic and financial characteristics and performance. The goal of fundamental analysis is to assess the economic viability and financial health of a company, and to determine if the current market price of its securities reflects its true worth.

        In fundamental analysis, investors analyse a wide range of financial and economic data, including financial statements, industry trends, and macroeconomic indicators, to gain insight into a company's earnings potential, growth prospects, and risk factors. Key metrics analysed include revenue, earnings, profitability, and cash flow, as well as debt levels, management quality, and competitive position.

        See also

        - :term:`Technical analysis`

        - :term:`Trading strategy`


    Systematic trading

        Systematic trading is a method of trading financial markets that utilises mathematical models and algorithms to execute trades based on predefined rules and conditions. It aims to remove emotion and subjectivity from the investment process by relying on data-driven decision making.

        In systematic trading, trades are executed automatically based on the rules established in the trading system. These rules can be based on technical indicators, market data, or other signals, and are designed to identify and take advantage of market inefficiencies and price discrepancies. The models used in systematic trading are typically back-tested using historical market data to assess their viability and refine their parameters.

        Systematic trading is often used in :term:`quantitative finance` and :term:`high-frequency trading`, where trades are executed at a high rate and on a large scale. It can be applied to a wide range of financial instruments, including stocks, bonds, :term:`futures`, :term:`options`, and currencies.

    Custodial
    
        A custodial service in cryptocurrency refers to a third-party company or service that holds and manages the private keys associated with a user's cryptocurrency assets. The private keys are used to access and control the user's cryptocurrency holdings, so entrusting them to a custodial service offers increased security and convenience compared to holding them on an individual's own device or exchange.

        In a custodial setup, the user's cryptocurrency assets are stored on the custodian's servers and the user can access and manage their assets through the custodian's platform. This can be useful for individuals or institutions who are concerned about the security of their assets or who do not have the technical expertise to manage their own private keys.

        Custodial services typically offer a variety of features such as multi-signature authorization, offline storage, and insurance for the assets in their care. However, it is important to note that custodial services also come with some risks, as the user is relying on the security and reliability of the custodian to protect their assets. Additionally, users must trust the custodian to act in their best interests and to follow the appropriate procedures and regulations in the event of a security breach or other issue.

        As such, it is important for users to carefully consider the reputation and track record of a custodial service before entrusting their assets to them, and to ensure that they understand the risks and benefits associated with this type of service.

        See also :term:`non-custodial`.

    Token

        A token in blockchains and :term:`decentralised finance` represents an :term:`onchain` asset.

        Tokens can be

        - Fungible tokens: assets like crytocurrencies, :term:`stablecoins <stablecoin>`

        - Non-fungible tokens (NFTS), like tokenised pictures and video game items

        :term:`ERC-20` is the most popular technical token standard.

        See also

        - :term:`Decentralised finance`

        - :term:`Onchain`

        - :term:`Wallet`

        - :term:`ERC-20`

        - :term:`Stablecoin`

    Protocol

        In :term:`decentralised finance`, a protocol is :term:`non-custodial` financial service.

        In protocol, its users are doing directly transactions :term:`onchain` with each other without intermediates,
        in peer-to-peer manner. Protocols can be built into a blockchain or be smart contract based.

        Unlike in traditional finance, in decentralised finance the user is always in control
        of their assets, making protocols different from centralised services.

        See also

        - :term:`Decentralised finance`

        - :term:`Lending protocol`

        - :term:`Total value locked (TVL)`

        - :term:`Onchain`

        - :term:`Non-custodial`

    Lending protocol

        A lending protocol is a :term:`decentralised finance` :term:`credit market` for lending and borrowing :term:`tokens <token>`.

        Lending protocols are :term:`smart contract`-based :term:`non-custodial` protocols to
        lend and borrow your assets.

        Lending protocols enable :term:`shorting` of different :term:`lending pool` tokens.

        Popular lending protocols include :term:`Aave`, Compound and :term:`Euler`.

        See also

        - :term:`Credit market`

        - :term:`Protocol`

        - :term:`Aave`

        - :term:`Lending pool`

        - :term:`Decentralised finance`

        - :term:`Decentralised exchange`

        - :term:`Token`

        - :term:`Onchain`

        - :term:`Smart contract`


    Lending pool

        In :term:`decentralised finance`, a lending pool is a pool of a single asset in a :term:`lending protocol`.

        Sometimes a lending pool is also called *reserve* (see :term:`Aave`).

        The assets are typically held in a pool and are lent out to borrowers, who can use them for a variety of purposes such as :term:`margin trading`, :term:`liquidity provision`, or to meet other financial obligations.

        Lending pools typically offer a high yield investment opportunity for lenders, as they can earn interest on their cryptocurrency assets without having to sell them. Borrowers, on the other hand, can access the assets they need to meet their financial obligations, without having to sell their own assets or go through the traditional lending process.

        Lending pools are typically run on decentralised finance (DeFi) platforms, which use blockchain technology to create a decentralised, trustless financial system. This means that the platform operates on open-source software and operates transparently and immutably, allowing for secure and transparent transactions.

        See also

        - :term:`Lending protocol`

        - :term:`Shorting`

        - :term:`Stablecoin`

        - :term:`Decentralised finance`

        - :term:`Decentralised exchange`

    Cumulative return

        Cumulative return is the total change in the investment price over a set time, taking into account reinvested dividends or capital gains.
        It allows for investors to measure the performance of an investment over a certain period of time.
        It is is distinct from annualized return which measures the rate of return over a given period of time.

        Cumulative return is calculated by taking the gain (or loss) of the investment over a certain time period and dividing it by the principal value of that investment.
        It can also be calculated using the standard returns of each period, where Rc = (1 + R1)(1 + R2) - 1.

    Aggregate return

        Aggregate returns in portfolio refer to the percentage difference from period to period of the value of a portfolio.

        It is calculated by taking the change in the value of the portfolio and expressing it as a percentage of the original invested amount.
        This generates a time series of interim net asset values.

    Blockchain snapshot

        A chain snapshot is a dump of the chain state.
        By downloading the snapsnot a new blockchain node can sync faster
        to the chain tip, instead of downloading each block and verifying
        each transaction individually from the peer-to-peer network.

        The snapshot may be

        * Chain built-in sync mechanism: `Ethereum Snapshot Protocol (SNAP) <https://github.com/ethereum/devp2p/blob/master/caps/snap.md>`__

        * `Erigon BitTorrent snapshots - Erigon uses internal BitTorrent client to download https://github.com/ledgerwatch/erigon-snapshot <https://github.com/ethereum/devp2p/blob/master/caps/snap.md>`__

        * Manually hosted snapshot: `Polygon manually hosted snapshot downloads <https://snapshots.polygon.technology/>`__

        Different snapshots offer different security guarantees. For example, when downloading
        a snapshot from a Polygon manually hosted snapshot repository, you trust that the admins of this repository
        have not modified the current historical blockchain state. The built-in Ethereum Snapshot Protocol
        verifies from the peer-to-peer network that the snap state is correct.

        How much snapshot speeds up the node sync depends on what kind of node you want to run:
        full node without event history, a full node with event history or archive node.
        For example, even with a snapshot syncing a BNB Chain full node with event history
        will take several weeks, because Erigon needs to construct the historical events
        from the raw blocks after the download, as historical events are not precomputed in the
        snapshot.

        `Read the blog post about snapshots <https://tradingstrategy.ai/blog/bnb-chain-erigon-snapshot>`__.

    zstd

        The `Zstd <https://www.mankier.com/1/zstd>`__ compression is a modern compression algorithm developed by Facebook. It tries
        to strike a good balance with speed/compression ratio for modern multithreaded
        CPUs.

        `zstd` is also the command line utility that can be used to compress/decompress
        files in a terminal. It can be combined with `tar` to create archives
        of directories, like :term:`blockchain snaphots <blockchain snapshot>`.

        See also

        - :term:`Parquet`

    Erigon

        The `Erigon <https://github.com/ledgerwatch/erigon>`__ node is an implementation of Ethereum written in Go, designed to run archive nodes that manage large amounts of onchain data.
        It is a decentralized blockchain node provider that provides a secure, private, and scalable blockchain infrastructure.
        If you want to host your own JSON-RPC API access to raw EVM blockchain data,
        Erigon is a good option.

        Erigon is one of the two most popular Ethereum clients, alongside GoEthereum.
        The benefits of Erigon over GoEthereum include better disk space usage
        and performance due to more advanced database structures. Internally Erigon uses Lightning Memory-Mapped Database Manager (LMDB).

        Erigon supports some alternative blockchains to Ethereum mainnet,
        like Polygon and BNB Chain. Erigon is not available for all EVM-compatible networks, as the project was started many years after GoEthereum, which had become the de facto standard EVM implementation at that point.

    Storj

        The `Storj <https://www.storj.io/>`__ protocol is a decentralized cloud storage platform that allows users to rent out unused hard drive space for digital file storage.
        It offers zero-trust security and can be used for large file storage, streaming and backups.
        Storj runs on its own blockchain model, but for the interaction the user does not need to know about
        the blockchain at all.

        Due to its decentralised mode, Storj storage and egress costs are very competitive compared
        to centralised cloud offerings such as from Amazon, Microsoft or Google.

        Storj has an :term:`ERC-20` token called `STORJ <https://tradingstrategy.ai/trading-view/ethereum/tokens/0xb64ef51c888972c908cfacf59b47c1afbc0ab8ac>`__.

        See also

        - :term:`Decentralised finance`

        - :term:`Token`

    ERC-20

        ERC-20 is the original token standard for Ethereum.

        ERC-20 is a technical standard used to issue and implement tokens on the Ethereum blockchain.
        It was proposed in November 2015 by Ethereum developer Fabian Vogelsteller and defines a common set of rules such as how the tokens can be transferred, how transactions are approved, and the total supply of tokens. ERC-20 tokens are the most commonly used tokens on the Ethereum network and are designed to be used for paying for functions.

        ERC-20 token standard has several limitations and architectural shortcomings.
        Its `approve()` and `permit()` based functions, originally planned for having
        better smart contract security in Solidity, have proven to be an attractive
        vector for scams as normal users do not understand they are transferring tokens
        when calling these methods from their wallets.

        The token standard has been adopted by other EVM-based blockchains like
        BNB Chain, Polygon, Avalanche C-Chain and Fantom.

        See also

        - :term:`Smart contract`

        - :term:`Decentralised exchange`

        - :term:`Wallet`

        - :term:`Token`

        - :term:`EVM-Compatible`

    EVM-compatible

        EVM compatible means that a blockchain uses the same EVM architecture
        as the original Ethereum mainnet and is its clone.

        EVM compatible blockchains can use the existing smart contracts
        like :term:`ERC-20` unmodified. They can also blockchain explorers,
        wallets and such with little modifications. This has lead to
        born to Ethereum clone chains like Polygon, :term:`Avalanche` C-Chain and
        :term:`BNB Chain`.

        For EVM-compatible chains

        - Same :term:`Solidity` and Vyper :term:`smart contracts <smart contract>` work

        - Same JSON-RPC API works

        - Same wallets work, assuming your wallet gives you an option to set up a node JSON-RPC URL
          to a different EVM chain

        - Same libraries like Web3.py and Web3.js, SDKs and development tools work

        However, you might need

        - Run a blockchain node yourself

        - Get another node provider as there is no consistency of who is running, connecting and offering
          services to different peer-to-peer networks

        `For an example list of EVM-compatible blockchains see Trading Strategy's supported blockchains <https://tradingstrategy.ai/trading-view/blockchains>`__.

        See also

        - :term:`EVM`

        - :term:`Wallet`

        - :term:`ERC-20`

        - :term:`Erigon`

        - :term:`BNB Chain`

        - :term:`Avalanche`

    Reserve currency

        In the :term:`trading strategy` terminology, a reserve currency
        refers to the base currency of the strategy to which profits
        are withdrawn.

        A common reserve currency for :term:`decentralised finance` strategies
        is :term:`USDC` :term:`stablecoin`.

        See also

        - :term:`USDC`

        - :term:`Stablecoin`

        - :term:`Trading strategy`

        - :term:`Decentralised finance`

    Curl

        cURL (Client URL) is a command-line tool that enables data exchange between a device and a server through a terminal.
        It provides a library (libcurl) and command-line tool (curl) for transferring data using various network protocols.
        cURL commands allow users to transfer data without user interaction using supported libcurl libraries[5]

        `Read more at Curl website <https://curl.se/>`__.

    Swap

        In :term:`AMM`-based decentralised exchanges trades called called swaps.

        In a swap you you trade against :term:`liquidity providers <liquidity provider>`
        with market order like trades.

        The user interacts with a :term:`liquidity pool` using their :term:`non-custodial` :term:`wallet`
        to perform a swap.

        Some example swaps:

        - In a buy swap, you bought cryptocurrency token with a stable coin,
          e.g. you buy AVAX with :term:`USDC` :term:`stablecoin`

        - In a buy sell, you bought cryptocurrency token with a stable coin,
          e.g. you sell AVAXs to gain USDC in your :term:`wallet`

        Swaps are used on `AMMs <AMM>`.

        See also

        - :term:`Swap fee`

        - :term:`Liquidity provider`

        - :term:`Liquidity pool`

        - :term:`AMM`

        - :term:`Wallet`

    Swap fee

        Swap fee is the part cost of a trade on :term:`AMM` markets.

        In :term:`AMM`-based decentralised exchanges trades called called :term:`swaps <swap>`.

        Swap fee includes

        - :term:`liquidity provider` reward, usually 0.05% - 0.30%

        - :term:`protocol fee`, usually 0.00% - 0.05%

        Swap fees usually exclude

        - :term:`price impact`

        - :term:`slippage`

        See also

        - :term:`Swap`

        - :term:`AMM`

        - :term:`Liquidity provider`

        - :term:`XY Liquidity Model`

        - :term:`Bonding curve`

        - :term:`Protocol fee`

        - :term:`Price impact`

        - :term:`Slippage`

    Protocol fee

        In :term:`AMM`-based decentralised exchanges a protocol fee is the fee
        taken from your trading costs that goes towards the protocol treasury.

        Protocol fee is revenue for the protocol itself.

        The distribution of the protocol fee is decided by a :term:`DAO`.

        Usually protocol fee is 0.00% (Uniswap v3 default) - 0.005% (PancakeSwap, Sushi).

        See also

        - :term:`Swap fee`

        - :term:`Decentralised exchange`

    Wallet

        In a blockchain, a wallet refers to an application that offers interaction
        to your :term:`non-custodial` blockchain account.

        Users interact with different :term:`web3` and :term:`decentralised finance` protocols
        using their wallets.

        Popular wallets include

        - MetaMask (a web browser extension)

        - Avalanche Core (a web browser extension)

        - TrustWallet (a mobile application)

        - Ledger (a hardware wallet)

        Different services and wallets may interoperate using :term:`WalletConnect` protocol.

        See also

        - :term:`Web3`

        - :term:`Non-custodial`

        - :term:`Decentralised exchange`

        - :term:`ERC-20`

        - :term:`Onchain`

        - :term:`WalletConnect`

    Liquidity provider

        Liquidity providers (LPs) are users that deposit their assets to the :term:`liquidity pools <liquidity pool>` of an Automated Market Maker (:term:`AMM`).

        Liquidity providers are crowdsourced collections of crypto assets used by the AMM to trade with people buying or selling one of these assets.
        AMMs use pre-programmed mathematical equations to adjust prices based on supply in order to make sure the ratio of assets in any liquidity pool is maintained.

        See also

        - :term:`AMM`

        - :term:`Swap fee`

        - :term:`Liquidity pool`

        - :term:`GMX`

    Liquidity pool

        Liquidity pool is the available trading liquidity of a single :term:`trading pair` in :term:`AMM`.

        In a liquidity pool, :term:`liquidity providers <liquidity provider>` pool together one of more tokens
        that users can trade against. For providing liquidity, the providers are rewarded in :term:`swap fees <swap fee>`.

        Liquidity pools are often their own smart contracts that can be easily explored and tracked in a blockchain explorer.

        See also

        - :term:`Liquidity`

        - :term:`Trading pair`

        - :term:`Swap fee`

        - :term:`AMM`

    Trading pair

        In :term:`decentralised finance`, trading pair represents a market for a two or more tokens.

        An example trading pair can be `BNB/BUSD trading pair on PancakeSwap <https://tradingstrategy.ai/trading-view/binance/pancakeswap-v2/bnb-busd>__`.

        Trading pairs are named as a "ticker" based on their :term:`base token` and :term:`quote token` symbols.

        Sometimes trading pairs are also called pools, because they are :term:`liquidity pool` mechanism
        based.

        Unlike in traditional finance, in :term:`decentralised finance` a trading pair can also consists
        of three or more assets. This is especially popular in :term:`stablecoin` markets.

        Trading pairs can be

        - :term:`Order book` based

        - :term:`Liquidity pool` based

        See also

        - :term:`Decentralised exchange`

        - :term:`Lending pool`

        - :term:`Liquidity pool`

        - :term:`AMM`

        - :term:`base token`

        - :term:`quote token`

    Best trading algorithm

        See :term:`best trading strategy`.

    Best trading strategy

        The best trading strategy is one that makes most excessive profit, or :term:`alpha`,
        for the least risk.

        Depending on the the market situation and available :term:`trading pairs <trading pair>`,
        the current best trading strategy can vary day by day, or depending whether the markets are in
        :term:`bull market` or :term:`bear market`. Also, depending on the trader risk apetitve

        A trading algorithm can generally yield 5% - 300% yearly profit depending on the
        amount of deployed capital and the market size. The goal is to beat :term:`risk-free rate`,
        with :term:`risk-adjusted return` having profits enough to cover any :term:`volatility` or other risk taken.

        In :term:`quantitative finance`, different trading strategies can be objectively compared
        based on their performance metrics.
        Some usual ways to :term:`benchmark` include:

        - :term:`Cumulative profit` or :term:`Compound Annual Growth Rate (CAGR)`

        - :term:`Risk-adjusted return`, like :term:`Sharpe` and :term:`Sortino` ratios

        See also

        - :term:`Alpha`

        - :term:`Risk-adjusted return`

        - :term:`Profitability`

        - :term:`Trading strategy`

        - :term:`Benchmark`

        - :term:`Buy and hold`

        - :term:`Trading algorithm`

        - :term:`Algorithmic trading`

        - :term:`Quantitative analysis`

    Risk-adjusted return

        Risk-adjusted return is a calculation of the return (or potential return) on an investment such as a stock or corporate bond when compared to the amount of risk the investment has represented throughout a given period of time.

        It is measured by taking into account the risk associated with an investment and comparing it to its return.
        The risk can be measured e.g. as a :term:`maximum drawdown`.

        See also

        - :term:`Risk-free rate`

        - :term:`Best trading strategy`

        - :term:`Cumulative profit`

        - :term:`Equity curve`

        - :term:`Drawdown`

        - :term:`Maximum drawdown`

        - :term:`Sharpe`

        - :term:`Sortino`

        - :term:`Calmar ratio`

        - :term:`K-Ratio`

        - :term:`Quantstats`

        - :ref:`Profitability calculations <profitability>`

    Cumulative profit

        In :term:`quantitative finance`, cumulative profit tells the overall profit of :term:`trading strategy` over a time.

        Cumulative profit is the excess of net income and gains over net losses, determined on a cumulative basis from the inception of an investment fund through to its termination date.
        It includes realized trading P&L, positions open P&L, and other total profits or losses generated since the :term:`trading strategy`'s inception.

        As trading strategies reinvest earlier profits, the cumulative profit :term:`compounds <compound>`.

        Cumulative profit is expressed as % of yearly gains, as:

        - :term:`Compound Annual Growth Rate (CAGR)` (volatile trading)

        - :term:`Annual Percentage Yield (APY)` (loans, :term:`delta neutral` strategies)

        To calculate cumulative profit, one must add together all net profit numbers over a specific time frame.

        If a trading strategy automatically reinvests its profits to itself, it is called :term:`auto-compounding`.

        See also

        - :term:`Compound`

        - :term:`Auto-compounding`

        - :term:`Compound Annual Growth Rate (CAGR)`

        - :term:`Annual Percentage Yield (APY)`

        - :term:`Profitability`

        - :term:`Risk-adjusted return`

        - :term:`Trading strategy`

        - :term:`Quantitative finance`

        - :term:`Equity curve`

        - :term:`Drawdown`

        - :term:`Best trading strategy`

    Profitability

        In :term:`quantitative finance`, profitability tells how much a :term:`trading strategy`
        has generated or is estimated to generate profits.

        The profitability is expressed usually as yearly returns %. E.g. 20% profitability means that the trading strategy generates 1/5x return on investment capital
        yearly.

        For multi-user trading strategies, profitability calculations get more complex as you need to take account
        the funding flow, deposits and redemptions.

        TradingStrategy.ai offeres several methods of profitability calculation, for details see :ref:`Profitability calculations <profitability>` documentation.

        - :ref:`Compounding realised positions profit` is the preferred method to display profitability across
          different strategies

        See also

        - :term:`Cumulative profit`

        - :term:`Risk-adjusted return`

        - :term:`Drawdown`

        - :term:`Best trading strategy`

    Equity curve

        An equity curve is a graphical representation of the change in the value of a trading account over a time period.

        Equity curves are used by traders to determine the viability of their :term:`trading strategies <trading strategy>`.
        A good equity curve has an even slope, small and short-lived :term:`drawdowns <drawdown>`, and a good amount of trades to make the observation statistically significant.

        Equity curve trading is a methodology where a trading strategy is turned on and off based on the performance of an equity curve, which is a plot showing the growth of capital over time from one specific :term:`trading strategy` or portfolio.

        See also

        - :term:`Total equity`

        - :term:`Trading strategy`

        - :term:`Risk-adjusted return`

        - :term:`Cumulative profit`

        - :term:`Drawdown`

        - :term:`K-Ratio`

    Auto-compounding

        Auto-compounding is a :term:`trading strategy` in which the investors's investment yields are automatically reinvested into the investment principal at regular intervals.
        This is called :term:`compounding <compound>`.

        Auto-compounding strategies are :term:`benchmarked <benchmark>` using metrics having compounding factored in

        - :term:`Compound Annual Growth Rate (CAGR)`

        - :term:`Annual Percentage Yield (APY)`

        Compounding is a powerful investing concept that involves earning returns on both the original investment and on returns received previously.

        See also

        - :term:`Cumulative profit`

        - :term:`Compound`

        - :term:`Compound Annual Growth Rate (CAGR)`

        - :term:`Annual Percentage Yield (APY)`

        - :term:`Trading strategy`

        - :term:`Risk-adjusted return`

        - :term:`Cumulative profit`

        - :term:`Drawdown`

    BNB Chain

        See :term:`BNB Smart Chain`.

    BNB Smart Chain

        BNB Smart Chain is an :term:`EVM-Compatible` blockchain from the Binance cryptocurrency exchange.
        It is called as :term:`BNB Chain`, though these two are separate.

        BNB Smart Chain is a direct :term:`fork` of Ethereum.

        BNB Smart Chain offers good interaction with the Binance cryptocurrency exchange (:term:`CEX`), making it attractive
        for the users of this exchange. As of the writing of this, Binance has a 70% market
        share of the cryptocurrency trading volume, making it very dominant in the blockchain industry.

        BNB Smart Chain is based on centralised, proof-of-authority. model.
        `BNB Chain was recently halted in a hack <https://cointelegraph.com/news/bnb-chain-confirms-bsc-halt-due-to-potential-exploit>`__.
        It uses `BNB token <https://tradingstrategy.ai/trading-view/binance/tokens/0xbb4cdb9cbd36b01bd1cbaebf2de08d9173bc095c>`__
        as its :term:`native token`.

        The dominating :term:`decentralised exchange` on BNB Chain is `PancakeSwap <https://tradingstrategy.ai/trading-view/binance/pancakeswap-v2>`__.

        See also

        - :term:`EVM-compatible`

        - :term:`Fork`

        - :term:`Decentralised finance`

        - :term:`CEX`

        - :term:`Native token`

        - :term:`Decentralised exchange`

    Airdrop

        In :term:`decentralised finance`, airdop is a method to :term:`distritube tokens <token distribution>`
        for the project users for free.

        The goals of an airdrop include making the protocol more decentralised and rewarding the users.
        The airdrop involves sending :term:`tokens <token>` or making them claimable to the users
        through a Merkle tree method.

        Historically famous airdrops include :term:`Uniswap`, Optimism and Juno.

        :term:`Liquidity mining` is somewhat similar mechnanism to airdrop.

        See also

        - :term:`Decentralised finance`

        - :term:`Token`

        - :term:`Token distribution`

        - :term:`Liquidity mining`


    Token distribution

        In :term:`decentralised finance`, a token distribution refers to how the project :term:`tokens <token>`
        have been divided between different stakeholders.

        More decentralised token distribution is usually good for price action and robustness of the project;
        there are less large entities that can dominate the DAO governance discussion or be a single point of a failure.
        Decentralisation and better token distribution lessen the likelihood of severe :term:`price impact` events.

        Token distribution methods include

        - Initial coin offering (ICO)

        - Initial :term:`DEX <decentralised exchange>` offering (IDO)

        - Initial token offering (ITO)

        - Direct market listing

        - Public sale

        - Private sale

        - Simple Agreement for Future Tokens (SAFT)

        - :term:`Airdrop`

        - :term:`Liquidity mining`

        - :term:`Yield farming`

        - Proof-of-work (Bitcoin, Chia, others)

        See also

        - :term:`Decentralised finance`

        - :term:`Decentralised exchange`

        - :term:`Token`

        - :term:`Price impact`

        - :term:`Airdrop`

        - :term:`Liquidity mining`

        - :term:`Yield farming`

    Aave

        In :term:`decentralised finance`, Aave is one of the largest decentralised :term:`lending protocols <lending protocol>`
        and :term:`credit markets <credit market>`.

        Aave was started in 2017 under EthLend name. Aave means a ghost in the Finnish language.
        The latest version, Aave v3, was launched in 2023.
        Aave has an :term:`ERC-20` token `AAVE <https://tradingstrategy.ai/trading-view/ethereum/tokens/0x7fc66500c84a76ad7e9c93437bfc5ac33e2ddae9>`__.

        As the writing of this, Aave has been deployed several blockchains, including Ethereum,
        Polygon, Arbitrum and Optimism.

        Aave has a protocol subset for :term:`real-world assets (RWAs) <RWA>` called Aave Arc.

        See also

        - :term:`Decentralised finance`

        - :term:`Lending protocol`

        - :term:`Credit market`

        - :term:`Token`

        - :term:`RWA`


    Sushi

        In :term:`decentralised finance`, Sushi, also
        known as SushiSwap, is one of the largest :term:`AMM` :term:`decentralised exchanges <decentralised exchange>`.

        Sushi started as a :term:`fork` of :term:`Uniswap`. The later Sushi versions added support for
        :term:`CLMM` :term:`liquidity` models and many other trading features.

        Sushi is launched on many blockchains, including Ethereum mainnet, Polygon, Avalanche and
        :term:`BNB Chain`. `View Sushi on Ethereum mainnet <https://tradingstrategy.ai/trading-view/ethereum/sushi>`__.

        See also

        - :term:`Uniswap`

        - :term:`Fork`

        - :term:`Decentralised exchange`

        - :term:`AMM`

        - :term:`CLMM`

    GM

        In :term:`decentralised finance` and :term:`web3`, GM is a meme of saying "good morning".

        It is a polite greeting people use to notify they have arrived online. Despite what the name says,
        it can be used at any time of a day.

        The meme is very popular. For example, Warpcast client for Farcast Web3 protocol has a built-in "GM" button.

        See also

        - :term:`Web3`

        - :term:`Decentralised finance`

    Web3

        Web3 is a social and technical movement to decentralised social media and online communities.

        Web 2.0 led to the concentration of power to few Silicon Valley based social media conglomerates,
        like Facebook and Twitter. Many creators, users and governments are dissatisfied these companies,
        as they see them executing profit sharing and censorship powers unfairly.

        Web3 movement aims to address this issue with user owned content.
        The content is usually digital content and can be pictures, posts, social media profiles or video game assets.

        The content is not siloed,
        truly owned by the user, and can be transferred across different services and protocols.
        The profit share is made more fair the users, not the corporation owners, have more negotiation power.
        This is achieved using open source, blockchains,
        open protocols, public key cryptography and :term:`token` based governance.

        Web3 protocols are funded using :term:`decentralised finance` instead of private venture capital.
        Web3 protocols aim to fair :term:`token distribution` so that users would own the largest
        share of protocol control and revenues.

        Popular Web3 protocols and projects include e.g.

        - Lens protocol (social media)

        - Farcast (social media)

        - `Paradise Tycoon <https://paradisetycoon.com/>`__ (mobile game with NFTs)

        - `Phaver <https://phaver.com/>`__ (Reddit for Web3)

        - `Sandbox <https://www.sandbox.game/en/>`__ (metaverse game)

        Web3 has also other meanings

        - Historically, the technical term `web3 referred to the three original decentralised technologies that were visioned when Ethereum launched <https://twitter.com/moo9000/status/1484463908152881152>`__:
          Ethereum, shh, and bzz.

        - Web3 foundation is the name of the Swiss non-profit that launched Polkadot blockchain.

        See also

        - :term:`Decentralised finance`

        - :term:`Token`

        - :term:`NFT`

        - :term:`Token distribution`

        - :term:`Wallet`

    NFT

        In :term:`web3`, NFT stands for non-fungible tokens.

        NFTs are :term:`tokens <token>` that unique and thus have value, like artistic value
        or in-game benefits. Usually NFTs represent digital content, but can also represent
        :term:`real-world assets <RWA>`.

        Like with all other :term:`decentralised finance` protocols, NFTs are :term:`non-custodial`
        and do not need an intermediates like banks to track and change their ownership.

        See also

        - :term:`Web3`

        - :term:`Token`

        - :term:`Non-custodial`

        - :term:`Wallet`

        - :term:`RWA`

        - :term:`Decentralised finance`

    RWA

        In :term:`decentralised finance`, RWA stands for Real World Asset.

        Unlike cryptocurrencies and pure digital assets, like art :term:`NFTs <NFT>`,
        real-world assets have a real-world ownership representation.

        RWAs can be

        - :term:`Stablecoins <stablecoin>`

        - Real-estate

        - Bonds

        - Stock

        - Land

        - Forest

        - Energy

        - Carbon certificates

        RWAs can trade on :term:`lending protocols <lending protocol>` and :term:`decentralised exchanges <decentralised exchange>`.
        RWAs need special :term:`oracles <oracle>` to bring information about the real-world asset data to :term:`onchain`.

        As the writing of this, most popular RWA classes are stablecoins and bonds.

        For RWA case studies, see

        - `Circle's and Uniswaps report on stablecoin usage in remittance and cross-border payments <https://www.circle.com/blog/onchain-foreign-exchange-and-cross-border-payments>`__

        - `Siemens launching $60M bond on a public blockchain <https://www.ledgerinsights.com/siemens-digital-bond-blockchain/>`__

        See also

        - :term:`Decentralised finance`

        - :term:`Stablecoin`

        - :term:`Lending protocol`

        - :term:`Decentralised exchange`

        - :term:`Aave`

        - :term:`Oracle`

        - :term:`NFT`

        - :term:`Tokenised fund`

        - :term:`Onchain`

    WalletConnect

        In :term:`Web3`, WalletConnect is a protocol to allow users to use various kind of wallets with different services.

        WalletConnect is an abstraction layer that supports connecting different :term:`wallet <wallet>` to
        a :term:`web3` and :term:`decentralised finance` protocols. It supports both :term:`non-custodial`
        and :term:`custodial` wallets.

        Wallet types may include

        - Mobile app based wallets

        - Desktop app based wallets

        - Website based wallets

        - Hardware wallets

        - Multisignature wallets

        - Professional :term:`custodial wallets <custodial>` like MetaMask Institutional, Fireblock, Q-redo

        WalletConnect is supported across multiple blockchains, including e.g. :term:`EVM-Compatible` ones,
        NEAR, Chia and Solana.

        See also

        - :term:`Wallet`

        - :term:`Non-custodial`

        - :term:`Custodial`

    Trading Strategy client

        Trading Strategy client is a :term:`Python` library to access the :term:`historical market data`
        on Trading Strategy protocol oracles.

        The data includes

        - :term:`Decentralised exchanges <decentralised exchange>` market data in :term:`candle` and
          :term:`OHLCV` format

        - :term:`Lending protocols <lending protocol>`

        You can then examine the data in :term:`Jupyter notebook`.

        - Read the API documentation for :py:class:`tradingstrategy.client.Client`

        - `See the project Github README <https://github.com/tradingstrategy-ai/trading-strategy/>`__

        See also

        - :term:`Trading Strategy Framework`

        - :term:`Trading strategy Protocol`

        - :term:`Backtest`

        - :term:`OHLCV`

        - :term:`Python`

        - :term:`Historical market data`

        - :term:`Decentralised exchange`

        - :term:`Jupyter notebook`

    Trading Strategy Protocol

        Trading Strategy Protocol is an :term:`algorithmic trading` solutions for :term:`decentralised finance`
        using :term:`AMMs <amm>` and :term:`lending protocols <lending protocol>`.

        It offers :term:`non-custodial` way for creating :term:`trading strategies <trading strategy>`.
        :term:`Quants <quant>` can develop and :term:`backtest` their strategies using :term:`Python`.

        Live trading strategies can be securely executed using :term:`vaults <vault>`.

        For introduction information, `visit Trading Strategy website <https://tradingstrategy.ai/>`__.

        See also

        - :term:`Trading Strategy Client`

        - :term:`Trading Strategy Framework`

        - :term:`Algorithmic trading`

        - :term:`Decentralised finance`

        - :term:`Quantitative finance`

        - :term:`Automated trading strategy`

        - :term:`Technical analysis`

        - :term:`AMM`

        - :term:`Lending protocol`

        - :term:`Non-custodial`

        - :term:`Backtest`

        - :term:`Python`

        - :term:`Vault`

    Trading Strategy Framework

        The Trading Strategy Framework is a :term:`Python`-based software development library
        to develop :term:`automated trading strategies <automated trading strategy>` for :term:`decentralised finance`
        markets. The core audience of the library is :term:`quants <quant>`.

        The framework consists of

        - :term:`Market data feed` reader in the form of :term:`Trading Strategy Client`

        - :term:`Backtesting framework <backtest>` based on :term:`Jupyter Notebook`

        - :ref:`Live trading execution environment <running strategies>`

        - Third-party capital deposits using :term:`vaults <vault>`

        See also

        - :term:`Trading strategy`

        - :term:`Algorithmic trading`

        - :term:`Trading Strategy Protocol`

        - :term:`Trading Strategy Client`

        - :term:`Decentralised finance`

        - :term:`Backtest`

        - :term:`Python`

        - :term:`Jupyter Notebook`

        - :term:`PyArrow`

    Oracle

        In :term:`decentralised finance`,
        oracle allows :term:`smart contracts <smart contract>` to access external data.

        An oracle in a blockchain is an entity that connects blockchains to external systems,
        allowing smart contracts to execute based upon inputs and outputs from the real world.

        Oracles are third-party services that provide smart contracts with external information,
        while blockchain technology itself is defined as a ledger of decentralized data that is securely
        shared by select participants.

        The most common use case for oracle is to tell the :term:`fair value` of an asset.
        This can be a :term:`token` or a :term:`real-world asset <RWA>`.

        Oracles are security critical system, as they often report prices and if the price is wrong
        the underlying protocol may suffer what is called an oracle attack or a price manipulation attack.
        For example, if in a :term:`lending protocol` the collateral price is wrong,
        the loands can be incorrectly liquidated.

        Popular oracles protocols include

        - ChainLink (on :term:`EVM-Compatible` blockchains)

        - Python (Solana)

        See also

        - :term:`Smart contract`

        - :term:`Fair value`

        - :term:`RWA`

        - :term:`Decentralised finance`

        - :term:`Lending protocol`

        - :term:`EVM-Compatible`

        - :term:`Token`

    HyperSDK

        HyperSDK is an optimised software development kit to build blockchains from :term:`Avalanche`.

        HyperSDK is MerkleDB and has very optimised state sync. The high performance
        makes HyperSDK optimal for building trading focused :term:`app chains <app chain>`. Theoretical
        transaction throughput can be up to 50 transactions per second (TPS). Internally HyperSDK nodes
        uses `Pebble database <https://github.com/cockroachdb/pebble#advantages>`__.

        `See HyperSDK on Github <https://github.com/ava-labs/hypersdk>`__.

        See also

        - :term:`Avalanche`

        - :term:`HyperSDK`

        - :term:`App Chain`

        - :term:`Web3`

    IndexVM

        IndexVM is a blockchain virtual machine built on the top of :term:`HyperSDK`
        dedicated to increasing the usefulness of the world's content-addressable data by enabling anyone to index it.

        `See IndexVM on Github <https://github.com/ava-labs/indexvm>`__.

        See also

        - :term:`App Chain`

        - :term:`Avalanche`

        - :term:`Web3`

        - :term:`HyperSDK`

    Avalanche

        Avalanche is a blockchain based on Avalanche consensus protocol.

        Avalanche supports subnets, where each subnet is partially independent blockchain
        having its own properties. Some subnets, like Avalanche C-Chain are :term:`EVM-Compatible`.
        Some subnets, can be more optimised. Subnets can be also :term:`app chains <app chain>`.

        The :term:`native token` of Avalanche is `AVAX <https://tradingstrategy.ai/trading-view/avalanche/tokens/0xb31f66aa3c1e785363f0875a1b74e27b85fd66c7>`__.
        The most popular :term:`decentralised exchange` on Avalanche is `Trader Joe <https://tradingstrategy.ai/trading-view/avalanche/trader-joe>`__.

        Popular subnets include

        - Avalanche C-Chain, generic :term:`EVM-Compatible` chain

        - Dexalot - :term:`EVM-Compatible` :term:`decentralised exchange` chain

        - Swimmer Network - the :term:`app chain` for Crabada idle-game

        See also

        - :term:`Web3`

        - :term:`EVM-Compatible`

        - :term:`HyperSDK`

        - :term:`App Chain`

        - :term:`IndexVM`

    App Chain

        An App Chain, also known as an application-specific blockchain, is a blockchain that is exclusively designed to operate one specific application.

        App Chain eliminates competition for resources away from everyone else using the chain, allowing for greater scalability and flexibility

        Popular app chains include

        - DyDx decentralised futures exchange

        - Vega Protocol exchange

        - Stargaze :term:`NFT` chain on Cosmos

         - Swimmer Network - the app chain for Crabada idle-game

        See also

        - :term:`Web3`

        - :term:`Decentralised finance`

        - :term:`NFT`

        - :term:`Avalanche`

        - :term:`HyperSDK`

    Spot market

        A spot market is a market where actual assets are traded as the opposite of interest to the assets.

        - In cryptocurrency markets, spot market is where you receive actual tokens for your purchases.

        - In stock markets, you will receive stock certificate

        - In commodities markets (oil, wheat, etc.), you will receive a physically delivered item

        Spot market itself does not have :term:`shorting`, or :term:`leverage`.

        See also

        - :term:`Decentralised finance`

        - :term:`Shorting`

        - :term:`Longing`

        - :term:`Leverage`

    Leverage

        Leverage in trading is the use of borrowed funds to increase one's trading position beyond what would be available from their cash balance alone.

        Leverage trading is also known as :term:`margin trading`.

        It enables traders to open a position worth much more than the money they deposit.

        Leverage can be used in :term:`longing` or :term:`shorting`.

        - In a long, 2x leverage means that you can make 2x profit when the price moves up 1x

        - In a short, 1x leverage means that you can make 1x profit when the price moves up 1x

        - If the price moves too much your deposited money is :term:`liquidated <liquidation>`

        - Shorting always involves borrowing

        - In leveraged markets often longs pay shorts, short pays longs as a zero-sum trading game

        Leverage requires collateral. If the leveraged trade goes belly up, the account
        doing the leveraged trade may be :term:`liquidated <liquidation>`.

        See also

        - :term:`Decentralised finance`

        - :term:`Shorting`

        - :term:`Longing`

        - :term:`Lending protocol`

        - :term:`Liquidation`

        - :term:`GMX`

    Margin trading

        Leverage trading is also known as margin trading.

        See :term:`leverage`.

    Liquidation

        In trading, liquidation happens when a trader has insufficient funds to keep a leveraged trade open.

        The exchange or :term:`lending protocol` closes the position.

        - Any collateral that was used to open the position is sold ("liquidated")

        - The proceedings of collateral liquidation is used to paid the trades who took the opposite
          side of the trade

        In :term:`decentralised finance`, liquidation also happens on :term:`lending protocols <lending protocol>`.

        See also

        - :term:`Decentralised finance`

        - :term:`Shorting`

        - :term:`Longing`

        - :term:`Leverage`

    Portfolio construction

        Portfolio construction a :term:`trading strategy method <trading strategy>` of selecting securities to your :term:`portfolio` optimally to achieve maximum returns while taking minimum risk.

        Portfolio constructions involves understanding how different asset classes, funds, and weightings impact each other and an investor's objectives

        Portfolio construction has several phases

        - **Asset allocation models** - to determine the optimal mix of asset classes (stocks, bonds, and commodities) in a portfolio, based on historical returns, volatility, and correlations.

        - **Optimization techniques** - to identify the best combination of individual securities within each asset class, based on factors such as expected return, risk, and liquidity. Common techniques are :term:`mean-variance optimisation` and :term:`Hierarchical Risk Parity`.

        - **Risk management tools** - such as :term:`stop-loss orders <stop loss>`, hedging strategies, and diversification techniques, to manage portfolio risk and reduce exposure to individual assets or market risks

        - :term:`Alpha generation strategies <alpha model>` - such as :term:`factor investing`, :term:`statistical arbitrage`, and :term:`trend-following`, to identify assets that are likely to outperform or underperform the broader market.

        See also

        - :term:`Alpha model`

        - :term:`Continuous trading`

        - :term:`Hierarchical Risk Parity`

        - :term:`Mean-variance optimisation`

        - :term:`Trading strategy`

        - :term:`Technical analysis`

        - :term:`Algorithmic trading`

        - :term:`Stop loss`

        - :term:`Factor investing`

        - :term:`Return stacking`

    Return stacking

        Return stacking is a :term:`portfolio construction` technique that keeps a
        core :term:`market exposure` while adding another return stream on top of it.
        :term:`Futures`, swaps, or other capital-efficient instruments can provide
        one of the exposures without requiring the full notional amount to be paid
        upfront. The remaining capital can support the other exposure or serve as
        :term:`collateral`. The approach is related to :term:`portable alpha` when the
        additional strategy seeks :term:`alpha` independently of the core market.

        For example, a portfolio with $100 of capital might obtain $100 of broad
        stock exposure through index futures, keep cash for margin, and add $100 of
        :term:`notional exposure` to managed futures. Its combined gross market
        exposure is then about $200 for each $100 invested. The managed futures
        strategy can diversify the stocks if their returns behave differently, but
        it can also lose money at the same time. Notional exposure describes
        position size; it neither promises doubled returns nor measures total risk.

        Stacking uses :term:`leverage` and introduces financing or futures carry
        costs, trading expenses, margin requirements, and the risk of losses across
        both exposures. The benefit depends on the additional strategy's returns
        *after* those costs and on how its risks interact with the core portfolio.
        Investors should compare total exposure and :term:`drawdown` risk with the
        unstacked portfolio, rather than comparing only the cash allocated to each
        holding.

        Further reading:

        - `CME Group — Futures Driven Portable Alpha <https://www.cmegroup.com/education/articles-and-reports/futures-driven-portable-alpha>`__.

        - `Return Stacked — What Is Return Stacking for Outperformance? <https://www.returnstacked.com/what-is-return-stacking-for-outperformance/>`__.

        See also

        - :term:`Portfolio construction`

        - :term:`Futures`

        - :term:`Leverage`

        - :term:`Collateral`

        - :term:`Alpha`

        - :term:`Risk-adjusted return`

        - :term:`Portable alpha`

        - :term:`Notional exposure`

    Portable alpha

        Portable alpha is a :term:`portfolio construction` approach that combines a
        chosen :term:`market exposure` (:term:`beta`) with a separately selected
        strategy intended to earn :term:`alpha`. For example, an investor can fund
        a long-short strategy and use equity-index :term:`futures` to retain the
        stock-market exposure otherwise given up to pay for it. The alpha is
        "portable" because its source need not be the same market that supplies the
        beta. This is a form of :term:`return stacking` focused on adding an active
        return stream to a specified benchmark exposure.

        **The funding problem** is central: buying an alternative investment by
        selling part of a stock or bond allocation changes the portfolio's market
        exposure. A :term:`beta overlay` can restore the intended exposure while
        the capital supports the alternative strategy. The portfolio's result then
        depends on the benchmark return, the strategy's *actual* alpha, financing
        and trading costs, and how their risks combine. An apparent alpha source
        may carry hidden market beta, so exposure must be measured across the whole
        portfolio.

        In a *Flirting with Models* episode, Peter Hecht frames portable alpha as a
        solution to this funding problem. The conversation also
        draws lessons from the 2008 crisis: a portfolio can run short of cash for
        futures margin when its alpha investments are illiquid, and underestimated
        beta can magnify losses. Investors need sufficient liquid collateral,
        realistic financing assumptions, appropriate position sizes, and a plan for
        rebalancing. Evaluate the combined portfolio's :term:`drawdown` and
        :term:`tracking error`, as well as the alpha strategy on its own. Its
        :term:`line item` performance may look different from its portfolio impact.

        Further reading:

        - `Listen to Peter Hecht — Portable Alpha: Solving the Funding Problem of Alternatives on Spotify <https://open.spotify.com/episode/2iISZMpklfUmNVzrVEwkum>`__.

        - `Episode notes: Peter Hecht — Portable Alpha: Solving the Funding Problem of Alternatives <https://www.flirtingwithmodels.com/episodes/s9ah4A0xmHW>`__.

        - `AQR — Portable Alpha: Why Now? <https://www.aqr.com/-/media/AQR/Documents/Insights/White-Papers/Portable-Alpha-Why-Now.pdf?sc_lang=en>`__.

        See also

        - :term:`Return stacking`

        - :term:`Alpha`

        - :term:`Portfolio construction`

        - :term:`Futures`

        - :term:`Collateral`

        - :term:`Leverage`

        - :term:`Risk-adjusted return`

        - :term:`Tracking error`

        - :term:`Line item`

        - :term:`Beta overlay`

        - :term:`Market exposure`

    Beta

        Beta measures how sensitive an asset's or :term:`portfolio`'s returns are to
        returns on a specified :term:`benchmark`, usually a broad market index. A
        beta of 1 indicates approximately one unit of benchmark-related movement
        for each unit of benchmark movement; a beta above 1 indicates greater
        sensitivity, and a negative beta indicates movement in the opposite
        direction *on average*. It does not mean the asset will match the benchmark
        on every day or that beta captures all of its risk.

        For observations over the same dates and at the same frequency, beta is
        commonly estimated as the slope of a regression or as:

        .. code-block:: text

            Beta = covariance(asset returns, benchmark returns) / variance(benchmark returns)

        Beta changes with the benchmark, sample period, and return frequency. In
        :term:`portable alpha`, an investor may hold or recreate the desired market
        beta while seeking an independent :term:`alpha` source. This use of "beta"
        can also mean the market exposure itself, rather than its estimated
        sensitivity coefficient.

        Further reading:

        - `CFA Institute — Investment Performance Measurement <https://rpc.cfainstitute.org/-/media/documents/code/gips/measures-risk-adjusted-return.pdf>`__.

        See also

        - :term:`Benchmark`

        - :term:`Market exposure`

        - :term:`Beta overlay`

        - :term:`BTC beta`

        - :term:`Alpha`

        - :term:`Capital asset pricing model`

    Beta overlay

        A beta overlay is a position added to an existing :term:`portfolio` to
        adjust its :term:`beta` or :term:`market exposure` without replacing its
        underlying investments. Equity-index :term:`futures` or swaps are common
        instruments: a long overlay can add or restore benchmark exposure, while a
        short overlay can reduce it. For example, a portfolio with estimated equity
        beta of 0.4 might add an equity-index futures position sized to supply about
        0.6 more beta and target an overall equity beta near 1.

        In :term:`portable alpha`, the overlay can replace the market exposure given
        up when capital is allocated to an alternative strategy. Its
        :term:`notional exposure` may be large relative to the cash posted as
        :term:`collateral`. Maintaining it requires margin liquidity, rebalancing,
        and attention to financing costs and :term:`tracking error`; hidden beta in
        the underlying strategy can make the combined exposure exceed its target.

        Further reading:

        - `CME Group — Overlay Strategies <https://www.cmegroup.com/education/overlay-strategies>`__.

        See also

        - :term:`Beta`

        - :term:`Portable alpha`

        - :term:`Return stacking`

        - :term:`Notional exposure`

        - :term:`Futures`

    Notional exposure

        Notional exposure is the face amount of an underlying market position
        represented by a derivative. For an index :term:`futures` position, it is
        typically the index level multiplied by the contract multiplier and the
        number of contracts. The investor normally posts only a fraction of this
        amount as :term:`collateral` or margin. For linear futures, gains and losses
        respond to changes in the underlying position's full notional amount;
        options and other non-linear derivatives have different sensitivities.

        A :term:`return stacking` strategy may therefore combine $100 of stock
        exposure with $100 of futures notional for every $100 of capital. It has
        $200 of *gross* exposure, calculated by adding the absolute amounts of the
        positions. Long and short exposures to the same market can offset in a
        *net* measure. Neither gross nor net notional alone describes the risk of
        the portfolio: direction, underlying assets, volatility, and hedges matter.

        Further reading:

        - `CME Group — About Contract Notional Value <https://www.cmegroup.com/education/courses/introduction-to-futures/about-contract-notional-value>`__.

        - `SEC — Use of Derivatives by Registered Investment Companies <https://www.sec.gov/files/rules/final/2020/ic-34084.pdf>`__.

        See also

        - :term:`Market exposure`

        - :term:`Beta overlay`

        - :term:`Leverage`

        - :term:`Futures`

        - :term:`Collateral`

    Line item

        In portfolio allocation, a line item is one holding or strategy shown
        separately in an account statement, allocation report, or performance table.
        Its displayed return describes that holding. Its contribution to the whole
        :term:`portfolio` return depends on its allocation weight; its effect on
        portfolio risk also depends on how it moves with the other holdings. For
        example, a strategy with a 10% starting weight that loses 20% in a period
        contributes about -2 percentage points to that period's portfolio return,
        before rebalancing.

        *Line-item risk* describes the practical difficulty of holding a strategy
        whose standalone performance looks uncomfortable, even when it has a useful
        role in the wider portfolio. In Peter Hecht's *Flirting with Models* episode,
        this is a design and sizing concern: an alternative strategy can have a large
        :term:`drawdown` on its own while having a smaller, potentially diversifying
        effect at the portfolio level. Investors should examine both views so they
        can judge the strategy's risk and maintain an allocation they can tolerate.

        `Listen to the Peter Hecht episode on Spotify <https://open.spotify.com/episode/2iISZMpklfUmNVzrVEwkum>`__.

        See also

        - :term:`Portfolio construction`

        - :term:`Portable alpha`

        - :term:`Return stacking`

        - :term:`Tracking error`

        - :term:`Drawdown`

    Tracking error

        Tracking error, also called *active risk*, measures how much a portfolio's
        returns vary relative to a chosen :term:`benchmark`. It is the
        :term:`standard deviation` of the period-by-period differences between portfolio and
        benchmark returns, often annualised for reporting:

        .. code-block:: text

            Tracking error = standard deviation(portfolio return - benchmark return)

        A higher value means greater variability of benchmark-relative returns; it
        does not say whether the portfolio tends to outperform. Tracking error is
        also distinct from the average return gap or the largest single-period
        deviation. Comparisons require the same benchmark, return frequency,
        measurement window, and annualisation convention.

        For :term:`portfolio construction`, calculate tracking error on the *whole*
        portfolio against its intended allocation benchmark. A :term:`portable alpha`
        or :term:`return stacking` overlay can differ greatly from the benchmark as
        a standalone :term:`line item`, yet have a smaller effect on total-portfolio
        tracking error when it is modestly sized or diversifies other holdings.
        Conversely, hidden market exposure or correlated losses can increase the
        portfolio's active risk. The Peter Hecht podcast episode discusses this
        distinction when assessing portable-alpha allocations.

        Further reading:

        - `CFA Institute — Investment Performance Measurement <https://rpc.cfainstitute.org/-/media/documents/code/gips/sharpe-ratio-and-the-information-ratio.pdf>`__.

        - `Peter Hecht episode notes — Portable Alpha: Solving the Funding Problem of Alternatives <https://www.flirtingwithmodels.com/episodes/s9ah4A0xmHW>`__.

        See also

        - :term:`Benchmark`

        - :term:`Portfolio construction`

        - :term:`Risk-adjusted return`

        - :term:`Portable alpha`

        - :term:`Line item`

        - :term:`Market exposure`

        - :term:`Beta overlay`

    Portfolio

        In :term:`quantitative finance`, portfolio means the list of assets that a :term:`trading strategy` is currently holding.

        Assets can include

        - Equity - stocks

        - Bonds - loans

        - Cryptocurrencies

        - Derivatives

        Depending on the asset, the holdings are expressed as assets, or tokens in cryptocurrencies and :term:`trading pair` (derivatives).

        When the portfolio changes, assets are bought or sold, it is called :term:`rebalancing <rebalance>`,

        See also

        - :term:`Portfolio construction`

        - :term:`Alpha model`

        - :term:`Trading strategy`

        - :term:`Quantitative finance`

        - :term:`Risk-adjusted return`

        - :term:`Rebalance`

        - :term:`Trading pair`

    Alpha model

        An alpha model is a mathematical or quantitative framework used to generate trading signals that can be used in :term:`portfolio construction`.

        The alpha model seeks to identify assets that are likely to outperform or underperform their peers, based on a variety of factors and variables.

        Alpha models can be constructed using a variety of techniques, such as statistical analysis, machine learning algorithms, or financial modeling. The inputs to an alpha model may include company financial statements, price and volume data, macroeconomic indicators, and other market data.

        Once an alpha model generates :term:`trading signals <trading signal>`, the portfolio manager can use those signals to construct a portfolio that aims to generate alpha (i.e., :term:`excess returns`) relative to a benchmark index. The portfolio manager may use other tools, such as risk management techniques or diversification strategies, to manage portfolio risk and optimize performance.

        It is important to note that alpha models are not foolproof and can be subject to various biases and errors. As such, portfolio managers must continually test and refine their alpha models to ensure that they are producing accurate and robust trading signals.

        See also

        - :term:`Portfolio construction`

        - :term:`Alpha signal`

        - :term:`Technical analysis`

        - :term:`Rebalance`

        - :term:`Alpha generation platform`

        - :term:`Decentralised finance`

    Alpha signal

        In :term:`quantitative finance` and :term:`portfolio construction`, an alpha signal refers to a metric or indicator used to identify investments that are likely to outperform the broader market. Alpha signals can be derived from a variety of sources, including :term:`fundamental analysis`, :term:`technical analysis`, and quantitative models. Portfolio construction is a specific type of :term:`trading strategy`.

        Alpha signals are also known as *trading signals*.

        The goal of using an alpha signal is to identify securities that are undervalued or overvalued compared to their peers, and to use that information to construct a :term:`portfolio` that generates :term:`excess returns` (i.e., alpha) relative to a benchmark index.

        Examples of alpha signals include measures of company profitability, earnings growth, price momentum, and valuation ratios. A portfolio manager may use one or more alpha signals to construct a portfolio that is expected to outperform the benchmark index.

        Some of the common alpha signals include

        - :term:`Trading pair` momentum, or the raw price movement

        - :term:`Technical indicators <technical indicator>`

        - Machine learning-based indicators extracted from :term:`OHLCV` market data

        - :term:`Alternative data` sources and their derivatives

        When alpha signals of different industry verticals are compared, it is called :term:`factor investing`.

        See also

        - :term:`Portfolio construction`

        - :term:`Alpha model`

        - :term:`Trading strategy`

        - :term:`Risk-adjusted return`

        - :term:`Benchmark`

        - :term:`Best trading strategy`

        - :term:`Quantitative finance`

        - :term:`Technical indicator`

        - :term:`OHLCV`

        - :term:`Factor investing`

    Trading signal

        A signal that predicts the future price movement.

        Different signals can include

        - :term:`Continuous signal`

        - :term:`Binary signal`

        - :term:`Alpha signal` in :term:`portfolio construction` :term:`trading strategies <trading strategy>`

        See also

        - :term:`Alpha signal`

        - :term:`Portfolio construction`

        - :term:`Trading strategy`

    Stop loss

        Stop loss is a risk management tool used by investors and traders to limit their potential losses on a trade.

        Stop loss can be implemented by

        - Having a special order type on :term:`order book`

        - Manually, by using :term:`market orders <market order>`

        A stop loss order is an instruction to automatically sell a security or other asset when its price falls to a certain level, known as the stop price.

        For example, if an investor buys a stock at $50 per share and sets a stop loss order at $45 per share, the stop loss order will be triggered if the stock falls to $45 or below. At that point, the stop loss order will automatically sell the stock, limiting the investor's potential loss to $5 per share.

        Stop loss triggers can be particularly useful in volatile markets or when trading more speculative assets with higher levels of risk. By setting a stop loss order, traders can limit their :term:`exposure` and losses in the event that the market moves against them, while still allowing for potential gains if the trade is successful.

        It's important to note that stop loss orders are not foolproof and can be subject to market fluctuations and gaps in trading. In addition, stop loss orders can be triggered during periods of high volatility or sharp price movements, resulting in a sale at a price below the stop price. As with any investment strategy, it's important to carefully consider the risks and benefits of using stop loss orders and to use them in combination with other risk management tools and techniques.

        See also

        - :term:`Order book`

        - :term:`Decentralised exchange`

        - :term:`Exposure`

        - :term:`Volatility-Based Position Sizing`

    Statistical arbitrage

        Statistical arbitrage is a :term:`high-frequency trading` :term:`trading strategy` that uses statistical and quantitative techniques to identify and exploit pricing inefficiencies in financial markets.

        The strategy involves taking :term:`long <longing>` and :term:`short positions <shorting>` in pairs of securities that are believed to be mispriced relative to each other.

        The basic idea behind statistical arbitrage is to identify pairs of securities that are highly correlated in terms of their price movements. If the prices of these securities diverge from their historical correlation, a statistical arbitrageur will take a long position in the underpriced security and a short position in the overpriced security, in the hope of profiting from the convergence of prices.

        Statistical arbitrage strategies typically involve a high level of automation, using computer algorithms and mathematical models to analyze large amounts of data and make trades in real time. These algorithms may use a variety of statistical and mathematical techniques, such as regression analysis, machine learning, and time series analysis, to identify and exploit pricing inefficiencies.

        One advantage of statistical arbitrage is that it can be used in a variety of market conditions, including both up and down markets. However, the strategy can be complex and may require significant computational resources and expertise to implement effectively. In addition, as with any investment strategy, there is always the risk of losses due to unforeseen market events or unexpected changes in correlations between securities.

        Vaults using this strategy: `statistical arbitrage <https://tradingstrategy.ai/vaults/strategies/statistical-arbitrage>`__ and `pair trading <https://tradingstrategy.ai/vaults/strategies/pair-trading>`__ vaults.

        See also

        - :term:`High-frequency trading`

        - :term:`Decentralised finance`

        - :term:`MEV`

        - :term:`Trading strategy`

        - :term:`Longing`

        - :term:`Shorting`

        - :term:`Short volatility`

    Market order

        A market order is a trade where a trader order is instantly fulfilled whatever is the availability liquidity and price
        at the markets.

        Specifically

        - Market orders remove liquidity (also known as a market taker)

        - Market buys move price up, market sells move price ddown

        The opposite of a market order is often a limit order. On :term:`AMMs <AMM>` the opposite is
        :term:`liquidity provider` position.

        On :term:`AMM` decentralised exchanges every :term:`swap` is a similar to a market order.

        Market orders, as a market taker, typically have higher fees than market makers (provides liquidity),
        as liquidity is the key selling point for any exchange.

        See also

        - :term:`Order book`

        - :term:`AMM`

        - :term:`Decentralised exchange`

        - :term:`Liquidity provider`

        - :term:`Swap`

    Market trade

        See :term:`market order`

    Rebalance

        In a :term:`trading strategy`, rebalance refers to the process of :term:`re-weighting <weight allocation>` the :term:`portfolio`
        by selling some assets and buying new ones.

        Rebalances are needed in order for the strategy to follow its :term:`alpha model`.

        Rebalances can be done at fixed intervals, usually hourly, daily or weekly.

        In the process, the strategy opens new and closes existing :term:`positions <position>`.

        See also

        - :term:`Portfolio`

        - :term:`Portfolio construction`

        - :term:`Weight allocation`

        - :term:`Position`

        - :term:`Alpha model`

        - :term:`Trading strategy`

    Weight allocation

        In :term:`portfolio construction`, the weight allocation determines how many percents an individual asset :term:`position`
        will make out of the total portfolio.

        One of the simplest weight allocation method is "1/Nth" allocation: the asset with the strongest :term:`alpha signal`
        receives 1/1th multiplier, the second asset 1/2th. The weightings are then normalised so that
        all assets make total of 100%.

        `Read about 1/Nth weight allocation <https://www.r-bloggers.com/2013/06/the-fallacy-of-1n-and-static-weight-allocation>`.

        See also

        - :term:`Portfolio construction`

        - :term:`Position`

        - :term:`Alpha model`

        - :term:`Trading strategy`

        - :term:`Alpha signal`

    JSON

        JSON (JavaScript Object Notation) is a lightweight data interchange format that is easy for humans to read and write and easy for machines to parse and generate.


        It is a text format that is used to transmit data between a server and a web application, as well as between different parts of a web application.
        JSON is commonly used in web development for tasks such as sending and receiving data between a server and a client-side web application, or for storing data in a format that can be easily exchanged between different systems.

        JSON is based on a subset of the JavaScript programming language, and it is often used with JavaScript, although it can be used with any programming language that can parse and generate JSON data.

        JSON data is organized into key-value pairs, where keys are strings and values can be strings, numbers, arrays, objects, booleans, or null.

        See the `JSON specification <https://www.json.org/json-en.html>`_ for more information.

        Also see an example of using JSON with TradingStrategy data in the `JSON example <https://tradingstrategy.ai/api/explorer/#/Trading%20pair/web_candles>`_

        See also

        - :term:`Python`

        - :term:`JSONL`

    Trailing stop loss

        A trailing stop loss is a special order type or a trigger parameter,
        which will keep updating the :term:`position`'s :term:`stop loss` dollar limit as the market price moves.

        - Trailing stop loss is set on a :term:`position` when opening it

        - Trailing stop loss is usually specified as % of the market price

        - Trailing stop loss dynamically updates the position's stop loss upwards if the market price moves upwards

        - If the market price moves downwards, the highest and the latest trailing stop loss mark is triggered

        - Trailing stop loss allows you to lock in profits in raising markets

        See also

        - :term:`Stop loss`

        - :term:`Position`

        For more information see `Trailing stop Loss on CMC Markets <https://www.cmcmarkets.com/en/trading-guides/trailing-stop-loss>`__.

    Gas fee

        Gas fee is a term used in blockchains to describe the transactions cost a user pays to block producers
        to have their block in includedin the blockchain.

        The gas fee is dynamic. During the blockchain cognestion or high activity, block space is more premium, as users are competing
        to get their transaction included in a block.

        There can be irregular events causing gas fee spikes

        - :term:`Airdops <airdrop>`

        - Popular :term:`NFT` mints

        As the blockchain technology developers, the gas fees, or the transaction costs, are becoming lower and lower.
        New blockchains always are more gas efficient than their predecessors, as their code and consensus mechanisms
        are optimised for higher throughput.
        The costs go down from Bitcoin $20/tx to Ethereum mainnet's 10$ tx to Polygon's 0.20$ to Solana's fractions of cents.

        See also

        - :term:`Protocol fee`

        - :term:`MEV`

        - :term:`Airdrop`

        - :term:`NFT`

    Transaction cost

        How much a user pays to the block producers to have their transaction included in a blockchain.

        Also known as :term:`gas fee`. See :term:`gas fee` for more information.

    API key

        API key is an authentication method for machine-to-machine communications.

        API keys are usually needed with HTTP based API services.

        Blockchain and :term:`decentralised finance` protocols do not need API keys, because the authentication
        happens with public key cryptography and :term:`wallets <wallet>`.

    Quantstats

        Quantstats is a popular :term:`Python` software development library for :term:`quantitative finance` calcualtions and charts.

        It provides many tools out of the box to analyse your strategies, including

        - :term:`Equity curve`

        - Monthly returns and return distribution charts

        - Metrics calculations like :term:`Maximum drawdown` and other :term:`risk-adjusted return` numbers

        `Visit Quantstats repository <https://github.com/ranaroussi/quantstats>`__.

        See also

        - :term:`Quantitative finance`

        - :term:`Risk-adjusted return`

        - :term:`Jupyter notebook`

    Sharpe

        Sharpe, or The Sharpe Ratio, is a widely used financial metric that measures the :term:`risk-adjusted return` of an investment. It was developed by Nobel laureate William F. Sharpe in 1966.

        The Sharpe ratio is calculated by subtracting the :term:`risk-free rate` (such as the yield on a Treasury bond) from the return of the investment, and then dividing the result by the :term:`standard deviation` of the investment's returns. The formula is:

        `Sharpe Ratio = (Return of investment - Risk-free rate) / Standard deviation of investment's returns`

        The Sharpe ratio helps investors evaluate an investment's return in relation to the risk taken to achieve that return. A higher Sharpe ratio indicates that an investment has generated higher returns relative to the amount of risk taken, while a lower Sharpe ratio indicates the opposite.

        Generally speaking, a Sharpe ratio above 1 is considered good, and a Sharpe ratio above 2 is considered excellent. However, what is considered good or excellent can vary depending on the context. For example, a lower Sharpe ratio may be acceptable for investments with lower risk or lower volatility, while a higher Sharpe ratio may be necessary for investments with higher risk or higher volatility.

        See also

        - :term:`Sortino`

        - :term:`Calmar ratio`

        - :term:`Risk-adjusted return`

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - `More metrics to compare trading strategies <https://quant.stackexchange.com/a/75378/48108>`__

        - :term:`K-Ratio`

    K-Ratio

        The K-Ratio measures the growth and consistency of a :term:`trading strategy`'s
        :term:`equity curve`. It compares the slope of a fitted trend with the standard
        error of that slope. Lars N. Kestner introduced it in 1996 as a complement to
        :term:`Sharpe`. Unlike the ordinary Sharpe ratio, it depends on the sequence
        of returns: rearranging the same returns changes the cumulative wealth path
        and can change the K-Ratio.

        **Calculation and formula variants**

        For positive portfolio values ``V_t``, construct the logarithm of cumulative
        wealth and fit an ordinary least-squares regression with an intercept against
        consecutive, equally spaced observation numbers ``t``. Kestner's 2013
        version is:

        .. math::

            y_t = \log(V_t / V_0) = a + bt + \epsilon_t

            K_{2013} = \frac{\hat b}{SE_{\mathrm{OLS}}(\hat b)}
                       \frac{\sqrt{m}}{n}

        Here ``n`` is the number of period-end observations fitted, ``m`` is the
        expected number of observations per calendar year, and ``SE`` is the
        *standard error of the regression slope*, not the standard deviation of
        period returns or the residual standard deviation alone. For monthly data,
        ``m = 12``; daily equity-market data often use ``m = 252``, while daily
        cryptocurrency data covering every calendar day use ``m = 365``.

        The Zephyr K-Ratio uses the unadjusted slope-to-standard-error ratio,
        ``b / SE(b)``; earlier Kestner formulas also use different adjustments.
        Always name the version, sampling frequency, and evaluation window when
        reporting results. For example, a raw ratio of 20 over 252 daily observations
        gives a 2013 K-Ratio of approximately 1.26, not 20. A negative value indicates
        a downward fitted trend. A zero standard error makes the ratio undefined;
        a nearly straight curve can produce an extremely large value.

        **Comparison with other performance metrics**

        K-Ratio describes trend consistency, not every aspect of investment risk.
        The following measures answer different questions and can rank the same
        strategies differently:

        - :term:`Sharpe` compares average periodic excess return over the
          :term:`risk-free rate` with the standard deviation of those excess
          returns. K-Ratio instead compares the trend in cumulative log wealth
          with the standard error of its fitted slope; it does not subtract a
          risk-free return. With a constant per-period risk-free rate, rearranging
          the same periodic returns leaves the ordinary sample Sharpe unchanged,
          but can change K-Ratio. For example, grouping losing periods together
          rather than spreading them among gains changes the wealth path without
          changing the return sample's mean or standard deviation. This
          order-independence does not apply to :term:`HAC Sharpe`, which also uses
          serial dependence in returns.

        - :term:`Sortino` relates return above a specified target to downside
          deviation: shortfalls below a minimum acceptable return contribute to
          its risk measure, while returns above that target do not. K-Ratio is
          not downside-only. Deviations both above and below the fitted log-wealth
          trend contribute to the slope's standard error. A profitable strategy
          whose gains arrive in occasional large bursts can therefore have a
          lower K-Ratio than a more steadily growing strategy, without necessarily
          being less attractive on a downside-risk basis.

        - :term:`Compound Annual Growth Rate (CAGR)` measures annualised compounded
          growth from starting to ending wealth, regardless of the intervening
          path. Strategies with identical CAGR over the same window can have
          different K-Ratios. Conversely, a nearly straight but slowly growing
          log-wealth curve can produce a high K-Ratio even when its absolute
          return is too small to meet the investor's objectives.

        - :term:`Calmar ratio` typically divides CAGR by the absolute
          :term:`maximum drawdown`. Like K-Ratio, it is path-dependent, but its
          risk denominator focuses on the single worst peak-to-trough loss
          rather than deviations throughout the fitted curve. K-Ratio does not
          directly measure the worst drawdown or time needed to recover from it;
          a high value is not a guarantee that a strategy respects a drawdown limit.

        - :term:`Ulcer Index` summarises the depth and persistence of percentage
          :term:`drawdowns <drawdown>` across the evaluation window. The
          :term:`Martin ratio` divides excess return by this drawdown measure.
          Both focus on being below previous highs, whereas K-Ratio evaluates
          departures from a fitted trend, including upside departures. A curve
          can keep reaching new highs yet have an uneven growth rate and a modest
          K-Ratio; a low Ulcer Index does not require a straight log-wealth trend.

        Use K-Ratio to ask whether compounded growth has been consistent, Sharpe
        or Sortino to assess return relative to periodic variability, and drawdown
        measures to assess the experience of losing and recovering capital. Their
        numerical values are not interchangeable and have no common scoring scale.

        **Use in algorithmic trading**

        Use it as an additional diagnostic when :term:`benchmarking <benchmark>`
        strategies with similar mandates over the same dates, observation frequency,
        and formula convention. It helps distinguish relatively steady growth from
        an uneven path whose profits arrive in isolated bursts. Evaluate it alongside
        :term:`Compound Annual Growth Rate (CAGR)`, Sharpe, :term:`maximum drawdown`,
        and :term:`Ulcer Index`: a smooth curve does not establish that the absolute
        return is worthwhile or that losses are tolerable.

        Calculate it from periodic portfolio returns after fees, :term:`slippage`,
        and financing costs, including the changing value of open positions and
        adjusting for external deposits and withdrawals. A curve based only on
        closed trades or stale valuations can hide risk. Assess it on
        :term:`out-of-sample testing` periods and across market regimes; optimising
        only the K-Ratio can encourage :term:`overfitting` to a particular return path.

        There is no universal threshold for a good K-Ratio across versions and
        strategies. It does not subtract a :term:`risk-free rate`, measure
        :term:`alpha`, or quantify unobserved tail losses. Although the raw ratio
        resembles a regression t-statistic, cumulative wealth observations are
        dependent; an ordinary OLS calculation is not, by itself, a valid test of
        statistical significance or evidence of future profitability.

        Research and literature

        - Lars N. Kestner, `(Re)Introducing the K-Ratio <https://ssrn.com/abstract=2230949>`__,
          working paper, 2013. Explains the observation-count and annual-frequency
          adjustments used in the formula above.

        - Lars N. Kestner, `Measuring System Performance <https://technical.traders.com/archive/archivelogin.asp?file=%5CV14%5CC03%5CMEASURI.pdf&src=SC>`__,
          *Technical Analysis of Stocks & Commodities*, March 1996. The original
          trading-system performance article; its earlier convention should not be
          assumed equivalent to the 2013 formula.

        - Zephyr, `StatFACTS: Zephyr K-Ratio <https://informaconnect.com/uploads/Zephyr-StatFACTS-626a8156d64703b57cfdb350440f9741.pdf#page=49>`__.
          Describes the unadjusted variant and why comparisons require context.

        - William F. Sharpe, `The Sharpe Ratio <https://web.stanford.edu/~wfsharpe/art/sr/sr.htm>`__,
          *The Journal of Portfolio Management*, 1994. Defines the ratio using
          periodic differential returns and explains its interpretation and limitations.

        - Peter G. Martin, `Ulcer Index and UPI Measure Investment Risk and Risk-Adjusted Performance <https://www.tangotools.com/ui/ui.htm>`__.
          Explains drawdown-based risk and why the order of returns matters when
          evaluating the investor's wealth path.

        - Investopedia, `K-Ratio: Meaning, Formula and Calculation, Example <https://www.investopedia.com/terms/k/kratio.asp>`__.
          An introductory explanation of the metric and its revisions.

        See also

        - :term:`Equity curve`

        - :term:`Risk-adjusted return`

        - :term:`Sharpe`

        - :term:`HAC Sharpe`

        - :term:`Sortino`

        - :term:`Compound Annual Growth Rate (CAGR)`

        - :term:`Calmar ratio`

        - :term:`Maximum drawdown`

        - :term:`Ulcer Index`

        - :term:`Martin ratio`

        - :term:`Expected shortfall`

        - :term:`Backtest`

        - :term:`Out-of-sample testing`

        - :term:`Overfitting`

    HAC Sharpe

        HAC Sharpe is a :term:`Sharpe` ratio where the denominator is estimated using a :term:`Heteroskedasticity and Autocorrelation Consistent (HAC)` long-run variance estimator instead of the ordinary sample standard deviation.

        It is used in :term:`quantitative finance`, :term:`backtesting <backtest>` and :term:`trading strategy` research when strategy returns are not independent and identically distributed. This is common when a strategy holds positions for multiple bars, uses rolling signals, trades overlapping portfolios, smooths exposures, or reports high-frequency returns from positions that change more slowly than the reporting interval.

        A plain :term:`Sharpe` ratio can overstate :term:`risk-adjusted return` when returns are positively autocorrelated, because the usual sample standard deviation does not fully capture serial dependence. HAC Sharpe uses a Newey-West style long-run variance estimate that allows both changing return variance and return autocorrelation. The result is usually a more conservative and more defensible Sharpe estimate for autocorrelated strategy PnL streams.

        HAC Sharpe is not automatically "better" in every setting. For simple buy-and-hold returns sampled at a horizon where observations are close to independent, the ordinary :term:`Sharpe` ratio may be easier to interpret. HAC Sharpe is better when the research question is whether an apparent edge survives more realistic time-series uncertainty.

        Literature and references:

        - Whitney K. Newey and Kenneth D. West, `A Simple, Positive Semi-Definite, Heteroskedasticity and Autocorrelation Consistent Covariance Matrix <https://doi.org/10.2307/1913610>`__, Econometrica, 1987.

        - Andrew W. Lo, `The Statistics of Sharpe Ratios <https://doi.org/10.2469/faj.v58.n4.2453>`__, Financial Analysts Journal, 2002.

        - Newey and West, `NBER Technical Working Paper version <https://www.nber.org/papers/t0055>`__.

        See also

        - :term:`Sharpe`

        - :term:`Heteroskedasticity and Autocorrelation Consistent (HAC)`

        - :term:`Sortino`

        - :term:`Risk-adjusted return`

        - :term:`Volatility`

        - :term:`Backtest`

        - :term:`Quantitative finance`

    Heteroskedasticity and Autocorrelation Consistent (HAC)

        Heteroskedasticity and Autocorrelation Consistent (HAC) refers to a family of statistical estimators that produce covariance or standard-error estimates that remain consistent when observations have non-constant variance and serial correlation.

        Heteroskedasticity means the variance of a return or model error changes over time. Autocorrelation measures the :term:`Pearson correlation` of a series with its own lagged values. Both are common in financial time series, especially in :term:`volatility` clusters, rolling :term:`technical indicator` signals, overlapping returns, and :term:`algorithmic trading` strategy PnL.

        HAC estimators are used because many familiar statistics assume independent observations with constant variance. If those assumptions are false, the point estimate can look precise even when the uncertainty estimate is too optimistic. HAC adjusts the estimated variance for both effects, making inference more robust.

        The best-known HAC estimator in finance and econometrics is the Newey-West estimator. It estimates a long-run variance by combining the usual variance with lagged autocovariances, usually with weights that decline as the lag increases. This idea is often used when calculating :term:`HAC Sharpe`, regression t-statistics, model standard errors, and other time-series diagnostics.

        HAC is not a cure for :term:`overfitting`, look-ahead bias, bad data, or a poorly designed :term:`backtest`. It only improves the uncertainty estimate once the return series or model residuals are otherwise valid.

        Literature and references:

        - Whitney K. Newey and Kenneth D. West, `A Simple, Positive Semi-Definite, Heteroskedasticity and Autocorrelation Consistent Covariance Matrix <https://doi.org/10.2307/1913610>`__, Econometrica, 1987.

        - Whitney K. Newey and Kenneth D. West, `Automatic Lag Selection in Covariance Matrix Estimation <https://doi.org/10.2307/2297912>`__, Review of Economic Studies, 1994.

        - Halbert White, `A Heteroskedasticity-Consistent Covariance Matrix Estimator and a Direct Test for Heteroskedasticity <https://www.econometricsociety.org/publications/econometrica/browse/1980/05/01/heteroskedasticity-consistent-covariance-matrix-estimator-and>`__, Econometrica, 1980.

        See also

        - :term:`HAC Sharpe`

        - :term:`Sharpe`

        - :term:`Volatility`

        - :term:`Risk-adjusted return`

        - :term:`Backtest`

        - :term:`Quantitative finance`

    Sortino

        The Sortino ratio is a :term:`risk-adjusted return` measure that is used to evaluate the return of an investment relative to its downside risk, as measured by the standard deviation of negative returns. It was developed by Frank A. Sortino, a financial researcher and academic.

        The Sortino ratio is similar to the :term:`Sharpe` ratio, but instead of using the total volatility of returns, it only considers the downside volatility. This is based on the premise that investors are more concerned with the risk of losing money than they are with the risk of missing out on potential gains.

        The Sortino ratio is useful in comparing the risk-adjusted performance of different investments or portfolios. A higher Sortino ratio indicates a better risk-adjusted return, while a lower ratio indicates a lower risk-adjusted return.

        As a rough guide, a Sortino ratio of 1 or higher is considered good, while a ratio of 2 or higher is considered excellent.

        **Relationship to downside volatility**

        The Sortino ratio is more closely related to downside volatility because it specifically targets the negative fluctuations in returns. This focus on downside risk makes the Sortino ratio particularly useful for investors who are more concerned about potential losses than overall :term:`volatility`.

        - Downside focus: The Sortino ratio acknowledges that upside :term:`volatility` is generally not a concern for investors, as they typically welcome positive surprises in returns.
        - Penalizing negative returns: By using only the downside deviation, the Sortino ratio penalizes investments with a higher frequency or magnitude of negative returns more heavily than the Sharpe ratio would.
        - Applicability: The Sortino ratio is especially useful for evaluating investments or strategies with asymmetric return distributions or those designed to limit downside risk.
        - Complementary use: Both ratios can be used together to provide a more comprehensive view of an investment's risk-adjusted performance.

        **Examples**

        - Cryptocurrency: Highly volatile, but you only care about number going up
        - Investing in stocks over three years time horizon: In this time horizon if market goes dow it may have no time to recover

        **Formulas**

        The formula for calculating the Sortino ratio is as follows:

        `Sortino ratio = (Rp - Rf) / downside deviation`

        Where:

        `Rp = portfolio return`
        `Rf = risk-free rate of return`
        `Downside deviation = standard deviation of negative returns`

        See also:

        - :term:`Sharpe`

        - :term:`Calmar ratio`

        - :term:`Risk-adjusted return`

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - `More metrics to compare trading strategies <https://quant.stackexchange.com/a/75378/48108>`__

    Calmar ratio

        The Calmar ratio is a :term:`risk-adjusted return` measure that evaluates the performance of an investment relative to its :term:`maximum drawdown` risk. It was created by Terry W. Young and first published in 1991 in his newsletter *Calmar Report* (the name "Calmar" is derived from his company's name, California Managed Accounts Reports).

        The Calmar ratio is calculated by dividing the :term:`Compound Annual Growth Rate (CAGR)` by the absolute value of the maximum drawdown over the same period. The standard measurement window is 36 months (3 years). The formula is:

        `Calmar Ratio = CAGR / |Maximum Drawdown|`

        For example, if a strategy has a CAGR of 15% and a maximum drawdown of -10%, the Calmar ratio is 1.5. A higher Calmar ratio indicates better risk-adjusted performance. As a rough guide, a Calmar ratio above 1.0 is considered acceptable, above 2.0 is good, and above 3.0 is excellent.

        **Usage and application**

        The Calmar ratio is widely used by fund-of-funds managers, allocators, and :term:`hedge fund` evaluators to compare managers and strategies on a drawdown-adjusted basis. It is particularly popular in the managed futures (CTA) industry where drawdown control is a primary concern. It is also useful for:

        - Screening and ranking trading strategies by capital preservation quality
        - Comparing strategies with different return profiles on a common risk basis
        - Monitoring whether a live strategy is degrading relative to its historical profile

        **When it works well**

        - Strategies where capital preservation and drawdown control are paramount (e.g., trend-following, CTA, systematic macro)
        - Comparing strategies with similar time horizons and return distributions
        - Evaluating strategies over longer periods (3+ years) where the maximum drawdown is statistically meaningful
        - Portfolios where investors have low tolerance for peak-to-trough losses

        **When it doesn't work well**

        - Short track records where the maximum drawdown may not yet reflect the true risk of the strategy
        - Strategies that have not yet experienced a major market stress event — the Calmar ratio may overstate quality
        - It relies on a single worst-case drawdown event, which makes it sensitive to outliers and sample-dependent
        - It does not account for drawdown duration or recovery time — a 20% drawdown recovered in 2 months is treated the same as one that took 2 years to recover
        - Illiquid or infrequently priced assets can have artificially smooth returns, inflating the ratio
        - It ignores the frequency of drawdowns — a strategy with one large drawdown may score the same as one with many moderate drawdowns

        **Relationship with other ratios**

        The Calmar ratio belongs to a family of :term:`risk-adjusted return` measures, each using a different definition of risk:

        - :term:`Sharpe` ratio uses total :term:`volatility` (standard deviation) as the risk measure. The Sharpe ratio penalises both upside and downside volatility equally, while the Calmar ratio focuses exclusively on the worst peak-to-trough loss. A strategy can have a high Sharpe ratio but a poor Calmar ratio if it experiences rare but severe drawdowns.
        - :term:`Sortino` ratio uses downside deviation as the risk measure, making it more sensitive to negative returns than Sharpe but still based on return dispersion rather than drawdown magnitude. Sortino captures the frequency and severity of negative returns, while Calmar captures the single worst cumulative loss episode.
        - Sterling ratio is similar to Calmar but uses the average of the N largest drawdowns (often minus 10%) instead of the single maximum drawdown, making it less sensitive to a single outlier event.
        - MAR ratio (Managed Account Reports ratio) is essentially the same formula as Calmar but is sometimes computed over different time windows or using different annualisation conventions.

        In practice, these ratios are complementary. The :term:`Sharpe` and :term:`Sortino` ratios describe the consistency of returns, while the Calmar ratio describes the severity of the worst loss. A comprehensive strategy evaluation should consider multiple ratios together.

        **When Calmar can be misleading**

        The :term:`Sharpe` ratio is more stable because it uses the whole return path, not one extreme drawdown event. The Calmar ratio is more aligned with "good return for pain taken", but it is very easy for the Calmar ratio to become dominated by the *absence* of one bad episode rather than by genuinely superior behaviour. A strategy that happened to dodge a single market crash will show an inflated Calmar, while a strategy that endured the crash but recovered quickly — and was otherwise stronger — will appear worse. For shorter track records, consider the :term:`Ulcer Index` and :term:`Martin ratio`, which integrate all drawdown episodes and are therefore less hostage to a single extreme event.

        See also

        - :term:`Sharpe`

        - :term:`Sortino`

        - :term:`Maximum Drawdown`

        - :term:`Risk-adjusted return`

        - :term:`Compound Annual Growth Rate (CAGR)`

        - :term:`Drawdown`

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - `More metrics to compare trading strategies <https://quant.stackexchange.com/a/75378/48108>`__

        - :term:`Ulcer Index`

        - :term:`Martin ratio`

        - :term:`Longest drawdown duration`

        - :term:`Volatility`

    Sentiment analysis

        In :term:`quantitative finance`, Sentiment analysis, also known as opinion mining, is a technique used to analyze and classify the sentiment or emotion expressed in a piece of text. This can be done by using natural language processing and machine learning algorithms to identify and extract subjective information from the text, such as opinions, emotions, and attitudes.

        Sentiment analysis can be used to determine the overall sentiment of a document, sentence, or even individual words, and can help businesses and organizations gain insights into customer feedback, social media posts, and online reviews. By analyzing sentiment, companies can better understand customer needs and preferences, improve their products and services, and make more informed business decisions.

        Sentiment analysis can also be used in a variety of other applications, including political analysis, market research, and brand management.

        There are several libraries available in :term:`Python` that you can use to perform sentiment analysis. One of the most popular libraries is the Natural Language Toolkit (NLTK).

        See also:

        - :term:`Alternative data`

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

    Alternative data

        In :term:`quantitative finance`, Alternative data refers to non-traditional data sources that are used by investors and businesses to gain insights into markets, industries, and consumer behavior. This data is often sourced from digital platforms and devices, such as social media, mobile devices, sensors, and web traffic.

        Alternative data can provide a wealth of information that is not available through traditional data sources, such as financial statements and economic indicators. For example, social media data can be used to gauge consumer sentiment and preferences, while satellite imagery can be used to track changes in physical assets like inventories or construction sites.

        Alternative data is often used in conjunction with traditional data sources to gain a more complete understanding of market trends and consumer behavior. By leveraging alternative data sources, investors and businesses can make more informed investment and business decisions, and gain a competitive edge in their respective markets.

        See also:

        - :term:`Sentiment analysis`

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

    Survivorship bias

        In :term:`quantitative finance`, Survivorship bias refers to the tendency to focus on assets, strategies, or systems that have survived or performed well over a certain period, while ignoring those that have underperformed or ceased to exist. This can lead to an overestimation of the performance or reliability of a trading strategy, as the analysis does not take into account the entire population of assets or strategies.

        Survivorship bias can be mitigated by incorporating a more comprehensive dataset that includes both successful and unsuccessful assets or strategies, and by carefully considering the potential impact of survivorship bias on performance evaluations.

        See also:

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`Overfitting`

    Look-ahead bias

        In :term:`quantitative finance`, Look-ahead bias occurs when a trading strategy or model uses information that would not have been available at the time the trade was executed. This can lead to an unrealistic assessment of a strategy's performance, as the model appears to have access to future information.

        To avoid look-ahead bias, it is essential to ensure that the data used in backtesting and strategy development is strictly limited to the information that would have been available at the time of the trade. This can be achieved by using time-stamped data and careful data management techniques.

        See also:

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`Overfitting`

    Risk of ruin

        In :term:`quantitative finance`, Risk of ruin refers to the probability of incurring losses severe enough to render a trading account or strategy unviable. This can occur due to a series of consecutive losing trades, excessive leverage, or poor risk management practices.

        To minimize the risk of ruin, traders should employ prudent risk management techniques, such as setting appropriate position sizes, using stop-loss orders, and maintaining a diversified portfolio. Additionally, monitoring the performance of a trading strategy and making adjustments as needed can help reduce the likelihood of ruin.

        See also :term:`martingale strategy` and :term:`Kelly criterion`.

        See also:

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`Risk-adjusted return`
    
    Trend analysis

        In :term:`quantitative finance`, Trend analysis is the study
        of historical market data, such as price and volume, to
        identify patterns and trends that may help predict future
        market movements. This can be a valuable tool for traders and
        investors when developing trading strategies or making
        investment decisions.

        Trend analysis often involves the use of technical indicators,
        such as moving averages, trendlines, and support and resistance
        levels, to analyze and visualize market trends. It can be
        applied to various timeframes, from intraday to long-term,
        depending on the goals and preferences of the trader or investor.

        See also:

        - :term:`Quantitative finance`

        - :term:`Trading strategy`
        
        - :term:`Technical analysis`

    Futures

        In :term:`quantitative finance`, Futures are standardized
        financial contracts that obligate the buyer to purchase an
        asset (or the seller to sell an asset) at a predetermined
        future date and price. Futures contracts are traded on
        organized exchanges and can be based on various underlying
        assets, such as commodities, currencies, or indices.

        Futures contracts are often used for hedging, speculation, or
        price discovery purposes. They allow market participants to
        manage their exposure to price fluctuations and take advantage
        of potential profit opportunities.

        See also:

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`Options`

        - :term:`Perpetual future`

        - :term:`Open interest`

        - :term:`Funding rate`

    Options

        In :term:`quantitative finance`, Options are financial
        contracts that give the buyer the right, but not the
        obligation, to buy (in the case of a call option) or sell (in
        the case of a put option) an underlying asset at a specified
        price (strike price) on or before a certain date (expiration
        date). The seller of the option, in return, receives a premium
        from the buyer.

        Options are versatile financial instruments that can be used
        for various purposes, such as hedging, speculation, or income
        generation. They allow market participants to manage their
        risk exposure and take advantage of potential profit
        opportunities.

        Vaults using options: `options vaults <https://tradingstrategy.ai/vaults/strategies/options>`__.

        See also:

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`Futures`

        - :term:`Short volatility`

        - :term:`Long volatility`

        - :term:`Selling volatility`

    Grid search

        In :term:`algorithmic trading`, grid search is a :term:`hyperparameter optimization` technique used to :term:`backtest` the best combination of hyperparameters for a :term:`trading strategy`. Grid search involves exhaustively searching through a manually specified subset of the hyperparameter space and evaluating each combination for :term:`cumulative profit` and  :term:`risk-adjusted return`.

        Although grid search can be computationally expensive, it is often used when the search space is relatively small or when a more thorough exploration of the hyperparameter space is desired. Other optimization techniques, such as random search or Bayesian optimization, can be more efficient in cases where the search space is large or the performance landscape is complex.

        Blindly using grid search may result to :term:`overfitting` and the trading strategy does not have any real :term:`alpha`.

        See also:

        - :term:`Backtest`

        - :term:`Overfitting`

        - :term:`Trading strategy`

        - :term:`Hyperparameter optimization`

        - :term:`Algorithmic trading`

        - :term:`Risk-adjusted return`

    Hyperparameter optimization

        Hyperparameter optimization refers to the process of finding the optimal set of hyperparameters for a machine learning model or trading algorithm. Hyperparameters are external configuration settings that cannot be learned directly from the data and must be set before the training process begins.

        Some common hyperparameter optimization techniques include :term:`grid search`, random search, and Bayesian optimization. These methods aim to maximize the performance of the model or algorithm by systematically searching the hyperparameter space and evaluating different configurations using a predefined performance metric, such as accuracy or Sharpe ratio.

        Hyperparameter optimization can help improve the performance of a model or trading strategy by fine-tuning its configuration to better fit the underlying data and problem.

        See also:

        - :term:`Trading strategy`

        - :term:`Grid search`

    Heatmap

        A heatmap is a graphical representation of data that uses color coding to represent the values of a matrix or a two-dimensional dataset. In :term:`quantitative finance`, heatmaps are often used to visualize correlation matrices, :term:`volatility` surfaces, or other forms of multidimensional data.

        Heatmaps can be useful for quickly identifying patterns or trends in the data, as well as for highlighting areas of high or low values. They can also be used to compare different datasets or to track changes in the data over time.

        Heatmaps can be created using various software tools, such as Python's Matplotlib library or R's ggplot2 package.

        See also:

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

    Environment file

        Environment file, or env file for short, is a standard way to communicate options and arguments
        for a process in software development.

        An environment file consists of `environment variables <https://en.wikipedia.org/wiki/Environment_variable>`__
        maintained as a configuration file.

        There are different environment file formats for UNIX shells, :term:`Docker`, JavaScript and others.
        A tool like `shdotenv <https://github.com/ko1nksm/shdotenv/>`__ can be used to import and convert between
        different formats.

        Typically environment file has a file name extension `.env`. The best practice in JavaScript development
        is to have a file with name `.env` (no name body) that is ignored in version control and contains
        the secrets needed by a software developer for the local development.

        See also:

        - :term:`Python`

        - :term:`Docker`

    EVM

        EVM stands for Ethereum Virtual Machine.

        It is the execution environment that runs Ethereum blockchain transactions and smart contracts.

        - EVM was originally created in 2014 and is old in blockchain architecture terms

        - EVM is used by multiple chains outside Ethereum, like :term:`Avalanche` and :term:`BNB Chain`

        - There exists multiple implementations of EVM in different programming languages: Go, Rust, Python, etc.

        - Some transactions do not concern or touch EVM; for example beacon chain (staking)
          happens partially outside EVM domain

        Due to age and limitations of EVM, there have been efforts to extend EVM for more functionality and faster
        transaction processing. Some efforts include

        - `Aurora - running EVM on more powerful NEAR blockchain <https://aurora.dev/>`__

        - `Stylus - bring WebAssembly based smart contracts to Arbitrum layer two <https://offchain.medium.com/hello-stylus-6b18fecc3a22>`__

        See also

        - :term:`EVM-Compatible`

        - :term:`Decentralised finance`

        - :term:`Ether`

        - :term:`Avalanche`

        - :term:`BNB Chain`

        - :term:`HyperEVM`

    Solidity

        Solidity is a programming language used to write :term:`smart contracts <smart contract>`
        that run on the :term:`EVM` and :term:`EVM-compatible` blockchains.

        See also

        - :term:`Smart contract`

        - :term:`EVM`

        - :term:`EVM-compatible`

    Crystallisation

        In :term:`quantitative finance`, "crystallisation" typically refers to the process by which the value of a fund investment is determined or realized. It involves calculating the net asset value (NAV) of the fund and providing investors with a clear picture of their investment's worth.

        Crystallisation in funds occurs at specific intervals, such as daily, weekly, monthly, or quarterly, depending on the fund's valuation frequency. At these intervals, the fund's assets are evaluated, and the NAV per share or unit is calculated. The NAV represents the total value of the fund's assets minus its liabilities, divided by the number of outstanding shares or units.
        
        Investors use the crystallized NAV to assess the value and performance of their fund investments. It allows them to understand the current worth of their holdings and make informed decisions regarding buying, selling, or redeeming fund shares.
        
        Crystallisation is particularly significant in open-end mutual funds and exchange-traded funds (ETFs) where shares can be bought or sold on a regular basis. It provides transparency and liquidity to investors by ensuring that the value of their investments is regularly determined and accessible.
        
        It's important to note that crystallisation in funds does not refer to the same process as crystallisation in investments, where it signifies the realization of gains or losses. Instead, in the fund context, it pertains to the determination of the fund's value for the benefit of investors.

        See also:

        - :term:`Fee model`

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`Performance fee`

    Performance fee

        In :term:`quantitative finance`, a performance fee is a form of compensation that investment managers or fund managers may receive based on the performance of an investment or a fund. It is typically an additional fee on top of the management fee and is structured to align the interests of the manager with the investors.

        The performance fee is earned when the investment or fund achieves certain predefined performance benchmarks or exceeds a specified hurdle rate. The specific terms and conditions of the performance fee are outlined in the fund's prospectus or investment management agreement.

        The calculation of a performance fee can vary depending on the fund or investment strategy. Commonly, it is calculated as a percentage of the investment gains or profits generated by the fund. For example, if the fund's performance fee is set at 20% and the fund achieves a return of 10%, the performance fee would be 20% of the 10% gain, resulting in a 2% fee. Fees are calculated for a specific :term:`crystallisation` period.

        Performance fees are intended to incentivize fund managers to deliver superior investment results. By linking compensation to investment performance, investors hope to encourage the manager to make strategic investment decisions that maximize returns. It aligns the manager's interests with those of the investors, as the manager benefits from generating positive investment results.

        It's important to note that performance fees are more commonly associated with alternative investment vehicles such as hedge funds, private equity funds, or certain types of actively managed mutual funds. Traditional mutual funds, index funds, or passive investment strategies generally do not include performance fees.

        - :term:`Fee model`

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`Crystallisation`

    Carried interest

        In :term:`quantitative finance`, carried interest refers to a share of profits or investment gains that are allocated to investment managers or general partners in certain types of investment funds, particularly private equity funds, venture capital funds, and sometimes hedge funds. It represents a portion of the fund's profits that the manager or general partner is entitled to receive as compensation.

        Carried interest is typically structured as a profit-sharing arrangement. It is distributed to the investment manager or general partner after the fund's investors, also known as limited partners, have received a predetermined return on their investments, often referred to as the hurdle rate or preferred return. The manager or general partner receives a share of any profits above this hurdle rate, usually a percentage ranging from 10% to 30%.

        The term "carried interest" derives from the concept that the investment manager or general partner carries an interest in the fund's profits, in addition to their capital investment. The carried interest serves as an incentive for the manager to maximize the fund's performance and generate strong investment returns, as their compensation is directly tied to the success of the investments.

        Because carried interest is not exited or liquidated, it is more tax efficient there are no capital gains for holding.

        See also:

        - :term:`Fee model`

        - :term:`Quantitative finance`

        - :term:`Management fee`

        - :term:`Performance fee`

        - :term:`Crystallisation`

    Management fee

        A management fee is a recurring fee charged by investment managers or fund managers for managing and overseeing investment :term:`portfolios <portfolio>` or funds on behalf of investors. It is a compensation mechanism for the services provided by the manager in managing the assets and making investment decisions.

        The management fee is typically calculated as a percentage of the total assets under management (AUM). The percentage fee can vary depending on the type of fund, investment strategy, or asset class. It is usually expressed as an annual rate and is deducted from the fund's assets on a regular basis, such as quarterly or annually.

        The management fee covers various costs associated with managing the fund, including research, analysis, portfolio construction, trading, administrative expenses, regulatory compliance, and compensation for the investment manager's team. It is meant to compensate the manager for their time, expertise, and resources devoted to managing the investments and ensuring the fund's operation.

        Management fees are disclosed in the fund's prospectus or investment management agreement, providing transparency to investors regarding the costs associated with their investment. The fee structure is an important consideration for investors when evaluating investment options, as it directly affects the net return they will receive.

        It's worth noting that management fees are separate from other fees that may be associated with investment funds, such as transaction fees, custodial fees, performance fees (in certain funds), or expense ratios (in mutual funds and ETFs). These additional fees cover specific services or costs beyond the general management of the fund.

        See also:

        - :term:`Fee model`

        - :term:`Quantitative finance`

        - :term:`Management fee`

        - :term:`Performance fee`

        - :term:`Crystallisation`

    Fee model

        In :term:`quantitative finance`, there are different models how traders, investors, strategy developers, funds
        and other stakeholders of the ecosystem are paid for their work.

        There are several fee models

        - :term:`Management fee`: the operator collects % of fees regularly regarless of profit and loss.
          E.g. with 2% management fee, 2% is collected every

        - :term:`Performance fee`: the operator collects fees if an investor is in profit over
          :term:`crystallisation` period.

        - :term:`Carried interest` is uncollected fees for the operator.

        - Deposit and withdrawal fees. E.g. 0.5% is collected when an investor exits.

        See also:

        - :term:`Quantitative finance`

        - :term:`Carried interest`

        - :term:`Management fee`

        - :term:`Performance fee`

        - :term:`Crystallisation`

    Forward fill

        In data research and analysis, "forward fill" refers to a method of handling missing or incomplete data by carrying forward the last observed value to fill in the gaps. It is also known as "last observation carried forward" (LOCF).

        When dealing with time series data or :term:`datasets <dataset>` with missing values, forward fill involves replacing missing data points with the most recent known value. This approach assumes that the value remains constant until a new observation is available. By using the previous observation as a substitute, forward fill helps maintain continuity in the data and allows for continued analysis or modeling.

        Forward fill is often employed when missing data is considered to be missing at random (MAR), meaning the missingness is not related to the actual value. It can be a useful technique when the missing data points are intermittent or occur sporadically.

        However, it is important to note that forward fill may not always be appropriate or suitable for all datasets or analysis scenarios. It assumes that the missing values should be carried forward, which may not be accurate or appropriate in all cases. Researchers should carefully consider the nature of the data and the implications of using forward fill before applying it. The opposite of forward fill is backward fill.

        Alternative methods for handling missing data include backward fill (carrying the next observed value backward) or more sophisticated imputation techniques that estimate missing values based on statistical methods or predictive models. The choice of method depends on the specific characteristics of the dataset and the objectives of the analysis.

        The :term:`Trading Strategy Framework` gives you various :term:`Python` functions for forward-fill, especially for :term:`OHLCV` data. See ref:`forward filling data`
        in the documentation for more information.

        See also

        - :term:`Bucket`

        - :term:`Historical market data`

        - :term:`OHLCV`

        - :term:`Dataset`

        - :term:`Trading Strategy Framework`

        - :term:`Python`

    Tactical asset allocation

        In :term:`quantitative finance`, Tactical Asset Allocation (TAA) is an investment strategy in finance that involves actively adjusting the allocation of assets within a portfolio to take advantage of short-term market opportunities or to manage risk.

        It is a dynamic approach that aims to capitalize on market inefficiencies, mispricings, or changing market conditions.

        TAA differs from strategic asset allocation, which focuses on establishing a long-term allocation mix based on the investor's goals, risk tolerance, and investment horizon. In contrast, TAA involves making short-term shifts in asset allocation based on market forecasts, economic indicators, or other relevant factors.

        The goal of tactical asset allocation is to enhance portfolio performance by overweighting or underweighting certain asset classes, sectors, or geographic regions at specific times. For example, if an investor believes that the stock market is overvalued and poised for a downturn, they may decrease their equity exposure and increase their allocation to bonds or cash. Conversely, if favorable conditions are anticipated for a particular sector or region, the investor may overweight those assets to potentially achieve higher returns.

        TAA strategies can be implemented using various techniques, including fundamental analysis, technical analysis, quantitative models, or a combination of these approaches. It requires active monitoring of market trends, economic indicators, and other relevant :term:`factors <factor investing>` that can influence asset prices. TAA may be executed through individual security selection, the use of exchange-traded funds (ETFs), or other investment vehicles.

        See also

        - :term:`Trading strategy`

        - :term:`Portfolio construction`

        - :term:`Rebalance`

        - :term:`Factor investing`

        - :term:`Alpha signal`

        - :term:`Quantitative finance`

    Cross validation

        Cross-validation is a technique for evaluating the performance of a predictive model by testing it on a subset of data that was not used to train the model. It is a method for assessing how well the model generalizes to new data.

        Cross-validation is a common practice in machine learning and statistical modeling. It is used to assess the predictive accuracy of a model and to detect overfitting, which occurs when a model performs well on the training data but does not generalize well to new data.

        The process involves splitting the dataset into two subsets: a :term:`training set` and a :term:`test set`. The model is trained on the training set and then evaluated on the test set. The results are compared to determine how well the model performs on new data.

        Cross-validation can be used to compare different models or to tune the parameters of a model. It can also be used to select the best features for a model or to determine the optimal number of features.

        See also

        - :term:`Machine learning`

        - :term:`Statistical modeling`

        - :term:`Overfitting`

        - :term:`Training set`

        - :term:`Test set`

    Regularization

        In :term:`machine learning`, regularization is a technique for reducing overfitting by adding a penalty term to the loss function. It is a form of regression that constrains the model to prevent it from learning the training data too well.

        Regularization is a common practice in machine learning and statistical modeling. It is used to prevent overfitting, which occurs when a model performs well on the training data but does not generalize well to new data.

        The process involves adding a penalty term to the :term:`loss function` that penalizes the model for learning the training data too well. The penalty term is typically a function of the model parameters, such as the sum of the squared weights or the sum of the absolute values of the weights. The penalty term is added to the loss function to create a new loss function that is minimized during training.

        Regularization can be used to compare different models or to tune the parameters of a model. It can also be used to select the best features for a model or to determine the optimal number of features.

        See also

        - :term:`Machine learning`

        - :term:`Statistical modeling`

        - :term:`Overfitting`

        - :term:`Training set`

        - :term:`Test set`

    Statistical modeling

        Statistical modeling is the process of using statistical techniques to analyze data and make predictions about future events. It is a form of regression that uses statistical methods to estimate the parameters of a model.

        Statistical modeling is a common practice in machine learning and data science. It is used to analyze data and make predictions about future events.

        The process involves fitting a statistical model to the data and then using the model to make predictions. The model is typically a mathematical function that describes the relationship between the variables in the dataset. The model is fitted to the data by estimating the parameters of the model using statistical methods.

        Statistical modeling can be used to compare different models or to tune the parameters of a model. It can also be used to select the best features for a model or to determine the optimal number of features.

        See also

        - :term:`Machine learning`

        - :term:`Supervised learning`

        - :term:`Unsupervised learning` 

    Training set

        In :term:`machine learning`, the training set is a subset of data that is used to train a model. It is a set of data that is used to fit the parameters of a model.

        The training set is typically a random sample of the dataset. It is used to train the model by minimizing the :term:`loss function`, which is a measure of how well the model fits the training data.

        The training set is used to fit the parameters of the model, while the test set is used to evaluate the performance of the model. The test set is typically a random sample of the dataset that is not used to train the model.

        See also

        - :term:`Dataset`

        - :term:`Machine learning`

        - :term:`Test set`

        - :term:`Loss function`

        - :term:`Overfitting`

    Test set

        In :term:`machine learning`, the test set is a subset of data that is used to evaluate the performance of a model. It is a set of data that is not used to train the model.

        The test set is typically a random sample of the dataset. It is used to evaluate the performance of the model by measuring its accuracy on the test set.

        The test set is used to evaluate the performance of the model, while the training set is used to fit the parameters of the model. The training set is typically a random sample of the dataset that is used to train the model.

        See also

        - :term:`Backtest`

        - :term:`Machine learning`

        - :term:`Training set`

        - :term:`Loss function`

        - :term:`Overfitting`

    Loss function

        In :term:`machine learning`, the loss function is a measure of how well a model fits the training data. It is a function that is minimized during training.

        The loss function is typically a mathematical function that measures the difference between the predicted values and the actual values. It is used to train the model by minimizing the loss function.

        The loss function is used to train the model, while the test set is used to evaluate the performance of the model. The test set is typically a random sample of the dataset that is not used to train the model.

        See also

        - :term:`Backtest`

        - :term:`Machine learning`

        - :term:`Training set`

        - :term:`Test set`

        - :term:`Overfitting`

    Supervised learning

        Supervised learning is a type of machine learning that involves training a model using labeled data. It is a form of regression that uses labeled data to train a model.

        Supervised learning is a common practice in machine learning and data science. It is used to train a model using labeled data.

        The process involves fitting a model to the data and then using the model to make predictions. The model is typically a mathematical function that describes the relationship between the variables in the dataset. The model is fitted to the data by estimating the parameters of the model using statistical methods.

        Supervised learning can be used to solve classification and regression problems. Classification problems involve predicting a discrete class label, while regression problems involve predicting a continuous quantity.

        See also

        - :term:`Backtest`

        - :term:`Machine learning`

        - :term:`Statistical modeling`

        - :term:`Unsupervised learning`

    Unsupervised learning

        Unsupervised learning is a type of machine learning that involves training a model using unlabeled data. It is a form of regression that uses unlabeled data to train a model.

        Unsupervised learning is a common practice in machine learning and data science. It is used to train a model using unlabeled data.

        The process involves fitting a model to the data and then using the model to make predictions. The model is typically a mathematical function that describes the relationship between the variables in the dataset. The model is fitted to the data by estimating the parameters of the model using statistical methods.

        Unsupervised learning can be used to solve clustering and dimensionality reduction problems. Clustering problems involve grouping similar data points together, while dimensionality reduction problems involve reducing the number of features in a dataset.

        See also

        - :term:`Backtest`

        - :term:`Machine learning`

        - :term:`Statistical modeling`

        - :term:`Supervised learning` 

    JSONL

        JSONL, also known as JSON Lines, is a convenient format for storing structured data that may be processed one record at a time. Each line in a JSONL file is a valid JSON object, allowing for simple append operations and easy processing of large files. The format is particularly useful in cases where the data consists of many small records, as it allows for line-by-line iteration, reducing memory usage when dealing with large datasets.

        This format, although not an official standard, has gained popularity due to its simplicity and efficiency in handling data. The JSONL file format is especially useful in the fields of data processing and machine learning, where dealing with large datasets is common.

        See the `JSONL specification <https://jsonlines.readthedocs.io/en/latest>`_ for more information.

        Also see an example of using JSONL with TradingStrategy data in the `JSONL example <https://tradingstrategy.ai/api/explorer/#/Trading%20pair/web_candles_jsonl>`_.

        See also

        - :term:`JSON`

        - :term:`CSV`

        - :term:`dataset`

    CSV

        CSV, or comma-separated values, is a file format that stores tabular data in plain text. It is a common format for storing data in spreadsheets and databases. It is also a common format for exchanging data between applications.

        CSV files are typically used to store data in a tabular format. Each line in a CSV file represents a row in a table, and each column in a row represents a field in the table. The fields are separated by commas, and the rows are separated by newlines.

        CSV files are often used to store data in a tabular format. They are also used to exchange data between applications.

        See also

        - :term:`JSON`

        - :term:`JSONL`
        
        - :term:`dataset`

    JSON-RPC

        In blockchain development, JSON-RPC is a popular Remote Procedure Call (RPC) protocol used by blockchain node applications.

        JSON-RPC was popularised by the original `bitcoind` node and then copied to Ethereum.
        JSON-RPC is human readable and simple protocol for programmatically asking information from your blockchain node.

        This includes

        - Querying the current state information

        - Broadcasting transactions

        JSON-RPC is used by

        - Wallets (query tokens, balances)

        - Decentralised application frontends

        You can get a JSON-RPC API for your blockchain application by

        - Self-hosting a blockchain node and then turning on the JSON-RPC API port

        - Using a software-as-a-service provider - see `ethereumnodes.com <https://ethereumnodes.com>`__ for details

        Popular alternatives for JSON-RPC includes Protobuf, as used by Cosmos SDK.

        See also

        - :term:`JSON`

        - :term:`EVM`

    Compound

        In :term:`quantitative finance`, compounding returns refer to the process of reinvesting profits or earnings generated from a :term:`trading strategy` back into the itself. It involves earning returns not only on the initial investment but also on the accumulated earnings from previous periods.

        When returns are compounded, they have the potential to grow exponentially over time, thanks to the compounding effect. The compounding effect arises from reinvesting the returns, allowing them to generate additional returns in subsequent periods. As the investment grows, the compounding effect becomes more significant, leading to accelerated growth over the long term.

        To illustrate the concept, consider an investment with an annual return of 10%. If the returns are compounded annually, the initial investment will grow by 10% each year. However, if the returns are compounded more frequently, such as quarterly or monthly, the growth rate will be higher due to the reinvestment of earnings more frequently. This compounding effect can be especially powerful when investing over long periods.

        The compounding effect is commonly observed in various investment vehicles, such as stocks, bonds, mutual funds, and other financial instruments. It is an essential concept in quantitative finance as it influences the calculation of investment performance, risk assessments, and the determination of investment strategies.

        When analyzing investment performance or projecting future returns, it is crucial to consider the impact of compounding. Investors often use compound interest formulas or specialized software to calculate and project the compounded returns based on the investment's expected growth rate and compounding frequency.

        Common :term:`benchmark` metrics that deal with compound include

        - :term:`Compound Annual Growth Rate (CAGR)`

        - :term:`Annual Percentage Yield (APY)`

        If an automated strategy reinvests its returns, it is called an :term:`auto-compounding` strategy.

        See also

        - :term:`Compound Annual Growth Rate (CAGR)`

        - :term:`Annual Percentage Yield (APY)`

        - :term:`Cumulative profit`

        - :term:`Risk-adjusted return`

        - :term:`Quantitative finance`

        - :ref:`Profitability calculations <profitability>`

    Position sizing

        Position sizing in :term:`quantitative finance` refers to the process of determining the appropriate size or quantity of an investment position to take in a financial instrument, such as a stock or a derivative, based on a predefined set of rules or strategies. It is a crucial aspect of portfolio management and risk control.

        The goal of position sizing is to allocate capital efficiently, taking into account factors such as risk tolerance, investment objectives, market conditions, and statistical analysis. The position size is typically determined by a combination of quantitative models, statistical techniques, and risk management principles.

        Some commonly used approaches to position sizing include:

        - *Fixed Fractional Position Sizing*: This approach involves allocating a fixed percentage of the total capital to each trade or investment. For example, a strategy might allocate 2% of the total capital to each trade, regardless of the size or risk of the trade.

        - *Kelly Criterion*: The Kelly Criterion is a mathematical formula that helps determine the optimal position size based on the probability of different outcomes and their corresponding payoffs. It aims to maximize the long-term growth rate of capital while considering the risk involved.

        - *Risk Parity*: Risk parity strategies allocate capital based on the risk contribution of each asset in the portfolio. The position size is determined by the volatility or risk of the asset, aiming for equal risk contributions from each asset class.

        - *Value-at-Risk (VaR)*: VaR is a risk management metric that estimates the maximum potential loss within a specified confidence level over a given time horizon. Position sizing based on VaR involves allocating capital in a way that limits the potential loss to a predetermined threshold.

        - *Optimization techniques*: Mathematical optimization methods can be used to find the optimal position size that maximizes a specific objective function, such as :term:`risk-adjusted returns <risk-adjusted return>` or portfolio diversification.

        See also :term:`Kelly criterion`, :term:`martingale strategy` and :term:`anti-martingale strategy`.

        See also

        - :ref:`Profitability calculations <profitability>`

        - :term:`Risk-adjusted return`

        - :term:`Quantitative finance`

        - :term:`Portfolio construction`

    Total equity


        In :term:`trading strategy`, total equity refers to all assets under the management of the strategy minus liabilities.

        In :term:`decentralised finance`, this may also be called :term:`Total value locked (TVL)` or *total assets*
        depending on the use case.

        Total equity is usually expressed in US dollars. For a :term:`trading strategy`, the total equity is

        - All assets, which may include

            - Cash

            - Open trading positions

        - Minus liabilities

            - Undercollateralised loans

        If a strategy is closed and all assets can be sold without :term:`price impact` and :term:`slippage`,
        each investor will get:

        `investor shares * total equity / total shares`

        :term:`Equity curve` shows how total equity has grown over time. Total equity can grow by trading profits
        and new deposits, and decrease by redemptions and trading losses.

        See also

        - :ref:`Profitability calculations <profitability>`

        - :term:`Quantitative finance`

        - :term:`Equity curve`

        - :term:`Total value locked (TVL)`

        - :term:`Price impact`

        - :term:`Slippage`

    Total value locked (TVL)

        In :term:`decentralised finance`, total value locked (TVL) refers to the amount of the assets
        locked in a :term:`protocol`.

        The calculation is the same: take amount of assets in a smart contract addresses. However the meaning
        of the metric may vary depending on what the related protocol is doing:

        - For wealth management and funds: In traditional finance, the term used is Assets under management (AUM). However, because DeFi
          protocols are :term:`non-custodial` and assets are always under the management of the users themselves,
          AUM term cannot be used.

        - For trading, like :term:`AMM` :term:`decentralised exchange`: This means how many tokens there is sitting in a trading pool, an :term:`order book` equivalent.
          Essentially, this is the lit market depth of a token. Based on the DEX pool TVL, and its shape, you can calculate the :term:`price impact` of any trade,
          including hypothetical historical trades.

        See also

        - :term:`Protocol`

        - :term:`Price impact`

        - :term:`AMM`

        - :term:`CLMM`

        - :term:`Order book`

        - :term:`Total equity`

        - :term:`Netflow`

    Netflow

        In the context of :term:`trading strategy`, netflow typically refers to the net amount of money that flows into or out of a available capital over a specific period. It represents the difference between the inflows (capital deposited) and outflows (capital redeemed or withdrawn) from the fund.

        Netflow is an important metric related to :term:`Total value locked (TVL)` as it can effect on the trading strategy performance.

        - Positive netflows indicates that TVL is growing

        - Negative netflows indicate that more capital is being redeemed, which can reduce its TVL

        See also

        - :term:`Total value locked (TVL)`

        - :term:`Total equity`

        - :term:`Trading strategy`

    Strategy age

        In :term:`trading strategy`, the age refers to the duration how long the strategy has been doing live
        trading.

        Performance metrics need enough live trading data to be available to be calculated.
        Longer the strategy has been trading, more high quality and refined its data get.

        If live trading data is not available, estimations of the strategy performance can be
        made based on :term:`backtests <backtest>`.

        See also

        - :term:`Backtest`

        - :term:`Trading strategy`

    Maximum Drawdown

        In :term:`quantitative finance`, maximum drawdown (MDD) refers to the maximum loss from a peak to a trough of a :term:`portfolio`, before a new peak is attained. It is a measure of the largest loss that an investment portfolio has experienced over a specified time period. Unlike :term:`volatility`, which treats upside and downside moves symmetrically, maximum drawdown captures the actual worst-case loss an investor would have experienced — the pain of watching capital evaporate from its highest point.

        Maximum drawdown is one of the most widely used risk metrics in strategy evaluation and fund due diligence because it directly answers the question: *"How much money could I have lost?"* It is a concrete, intuitive number that does not require statistical assumptions about return distributions.

        Maximum drawdown is typically expressed as a percentage of the portfolio's value. It can be calculated using the following formula:

        .. math::

            MDD = \frac{P - T}{P}

        where P is the peak value of the portfolio and T is the trough value. The drawdown at any point in time is the decline from the running maximum (high-water mark) to the current value. The maximum drawdown is the largest such decline observed over the entire period.

        For example, suppose an investment portfolio grows from $100 to $150, then falls to $120, recovers to $160, then drops to $110 before eventually reaching $170. The drawdowns are: $150 → $120 (20%), and $160 → $110 (31.25%). The maximum drawdown is 31.25%.

        As a rule of thumb, the maximum drawdown should not be more than 1/3 of the strategy annual returns. For example, if a strategy has an annual return of 30%, the maximum drawdown should not exceed 10%. This heuristic is closely related to the :term:`Calmar ratio` — a ratio above 3.0 is considered excellent.

        **Advantages of maximum drawdown**

        - Intuitive and easy to explain: it represents the worst peak-to-trough loss, which is immediately meaningful to any investor regardless of statistical background
        - Distribution-free: unlike :term:`volatility` or Value at Risk, it makes no assumptions about return distributions (normality, stationarity, etc.) and works equally well for fat-tailed or skewed return streams
        - Captures compounding losses: because it measures cumulative peak-to-trough decline rather than single-period returns, it reflects the real damage of consecutive losing periods, which standard deviation misses
        - Directly tied to investor psychology: maximum drawdown maps closely to the emotional experience of loss. An investor who sees a 40% decline on their statement feels the drawdown, not the standard deviation
        - Useful for :term:`position sizing <position sizing>` and leverage decisions: knowing the historical worst-case loss helps calibrate how much leverage or capital to allocate to a strategy
        - Foundation for key ratios: maximum drawdown is the denominator in the :term:`Calmar ratio` and related measures, making it central to :term:`risk-adjusted return` analysis

        **Limitations of maximum drawdown**

        - Single-event dependency: MDD is determined by exactly one worst episode. A strategy that suffered a single large drawdown in an anomalous period will be permanently penalised, even if its behaviour was excellent otherwise. This makes MDD sample-dependent and sensitive to the specific time window chosen
        - No information about frequency: a strategy with one 30% drawdown and a strategy with ten 25% drawdowns have similar MDD values, but very different risk profiles. MDD says nothing about how often drawdowns occur
        - Ignores recovery time: a 20% drawdown recovered in 2 weeks is treated identically to a 20% drawdown that took 3 years to recover. Drawdown duration matters enormously to investors in practice
        - Path-dependent and non-stationary: MDD can only increase or stay the same as more data is observed — it never shrinks. This means longer track records will almost always show larger MDD, making cross-strategy comparisons unfair if track record lengths differ
        - Backward-looking: the maximum drawdown observed in a :term:`backtest` or historical period may understate the true worst case. The next drawdown could always be larger, especially if the strategy has not been tested through a major crisis
        - Look-ahead bias in backtests: MDD in backtests may be artificially low if the backtest period does not include severe market stress events, or if the strategy was optimised (consciously or not) to avoid the specific drawdowns in the sample
        - Does not distinguish between drawdown causes: a drawdown from a market-wide crash and one from strategy-specific failure look the same in the metric, but have very different implications for future risk

        **Practical usage**

        Maximum drawdown is most valuable when combined with complementary metrics:

        - Pair MDD with the :term:`Calmar ratio` to normalise drawdown against returns achieved
        - Use the :term:`Ulcer Index` to capture the frequency and duration of all drawdown episodes, not just the worst one
        - Use the :term:`Martin ratio` for a risk-adjusted measure that integrates all drawdown pain, making it less hostage to a single extreme event
        - Compare the :term:`Sharpe` ratio (return per unit of total volatility) and :term:`Sortino` ratio (return per unit of downside volatility) alongside MDD to get a complete picture of risk
        - Examine the :term:`equity curve` visually to understand drawdown context — when drawdowns occurred, how long recovery took, and whether drawdown behaviour is improving or degrading over time

        No single risk metric tells the full story. Maximum drawdown answers *"what was the worst loss?"* but not *"how often do bad losses happen?"* or *"how long until recovery?"*. A robust strategy evaluation uses MDD as one pillar alongside volatility-based and drawdown-duration-based measures.

        See also

        - :term:`Drawdown`

        - :term:`Calmar ratio`

        - :term:`Risk-adjusted return`

        - :term:`Equity curve`

        - :term:`Sharpe`

        - :term:`Sortino`

        - :term:`Ulcer Index`

        - :term:`Martin ratio`

        - :term:`Volatility`

        - :term:`Quantitative finance`

        - :term:`Portfolio`

        - :term:`Backtest`

        - :term:`Longest drawdown duration`

        - :term:`Maximum pullback`

        - :term:`IID Gaussian drawdown`

    IID Gaussian drawdown

        An IID Gaussian drawdown is a :term:`drawdown` generated under the simplifying
        assumption that successive returns are **independent and identically
        distributed** (IID) draws from a Gaussian (normal) distribution. It is a
        model-based benchmark for how deep or long a drawdown could be by chance,
        given an assumed average return, :term:`volatility`, observation frequency,
        and investment horizon. It is not a separate drawdown statistic: the usual
        :term:`maximum drawdown` or drawdown duration is measured on a path produced
        by the model.

        One implementation draws log returns from ``N(mu, sigma²)``, accumulates them
        into a positive :term:`equity curve`, and measures each path's decline from
        its running peak. Repeating this for many paths gives a distribution of
        maximum drawdown depths and time spent below a previous peak. An observed
        strategy drawdown can then be compared with that distribution under the IID
        Gaussian assumptions. The result depends on the estimated mean and
        volatility, the sample interval, the horizon, and whether returns are
        modelled as log or simple returns.

        Real trading returns may have fat tails, changing volatility, or serial
        dependence, all of which the IID Gaussian model excludes. Its simulated
        quantiles are therefore a baseline, not a reliable upper bound on future
        losses. A drawdown within the model's expected range does not prove that a
        strategy is healthy; a drawdown outside it may indicate that the return model
        or its parameter estimates need revisiting.

        Literature and references:

        - Adam Rej, Philip Seager and Jean-Philippe Bouchaud, `You are in a drawdown. When should you start worrying? <https://arxiv.org/abs/1707.01457>`__, 2017.

        - Malik Magdon-Ismail, Amir F. Atiya, Amrit Pratap and Yaser S. Abu-Mostafa, `On the maximum drawdown of a Brownian motion <https://work.caltech.edu/pub/Magdon-Ismail2004drawdown.pdf>`__, *Journal of Applied Probability*, 2004.

        See also

        - :term:`Drawdown`

        - :term:`Maximum Drawdown`

        - :term:`Longest drawdown duration`

        - :term:`Volatility`

        - :term:`Backtest`

    Take Profit

        The predetermined price level at which you plan to close out an open position for a profit. This is set when you initially establish the position. This is the price at which you want to sell and take your profit. It is important to set a take profit target and stick to it. If you don’t, you may end up holding a position for too long and lose your profit.

        This can be different to position exit that is profitable. Profitable trades that have been exited due to trailing stop loss without reaching the Take Profit limit are a different category.

        The number of 'Take Profits' may be difficult to calculate if the strategy developer has implemented their own method without using built in methods. The same goes for :term:`trailing stop loss` as well.

        See also

        - :term:`Stop loss`

        - :term:`Trailing stop loss`

    Last trade

        In :term:`Trading Strategy Protocol`, last trade is the date when a :term:`trading strategy`
        successfully executed a trade last time.

        This metric tells who lively the underlying algorithm has been recently.

        See also

        - :term:`Trading Strategy Protocol`

    Trades last week

        In :term:`Trading Strategy Protocol`, trades last week is a metric who many successful trades
        a :term:`trading strategy` did last week.

        This metric tells who lively the underlying algorithm has been recently.

        See also

        - :term:`Trading Strategy Protocol`

    Discretionary investment management

        Discretionary management in the context of :term:`quantitative finance` refers to a trading approach where human traders have the authority to make final decisions about trade execution based on their expertise and judgment, even though algorithms and automated systems might be used to generate :ref:`trading signals <trading signal>` or suggestions.

        See also

        - :term:`Trading Strategy`

        - :term:`Technical analysis`

        - :term:`Trading signal`

        - :term:`Active strategy`    
        
    Realised profit and loss

        Realized Profit and Loss refer to the actual gains or losses incurred from the sale or closure of an investment or asset. A "realized profit" occurs when an asset is sold for a price higher than its purchase price, while a "realized loss" occurs when an asset is sold for a price lower than its purchase price. These are different from "unrealized" profits or losses, which represent potential gains or losses on assets that are still owned and have not yet been sold. Realized profits and losses are typically recorded in financial statements and are subject to taxation.

        See also

        - :term:`Unrealised profit and loss`

    Unrealised profit and loss

        Unrealized Profit and Loss refer to the theoretical gains or losses on an investment or asset that has not yet been sold or closed. These are "paper" profits or losses, meaning they exist only on paper and have not been actualized through a transaction. An "unrealized profit" occurs when the current market value of an asset is higher than its purchase price, while an "unrealized loss" occurs when the current market value is lower than the purchase price. Unlike realized profits and losses, unrealized amounts are not recorded as income or loss for tax purposes until they are realized through a sale or other transaction.

        See also

        - :term:`Realised profit and loss`

    Maximum pullback

        Maximum decrease in profitability % as a result of consecutive losing positions with respect to the portfolio's initial value. Intuitively, this can be thought of as the biggest losing streak. Not to be confused with :term:`maximum drawdown`.

        See also

        - :term:`Maximum drawdown`

    Open position

        An open position in finance and trading refers to a trade that has been initiated but has not yet been closed or settled. It represents an active market exposure that carries with it the risk of loss as well as the potential for profit. The position can be either long, indicating ownership and the expectation that the asset will appreciate in value, or short, indicating a borrowed asset that is sold with the expectation of buying it back at a lower price.

        See also

        - :term:`Unrealised profit and loss`

        - :term:`Closed position`

        - :term:`Open interest`

        - :term:`Longing`

        - :term:`Shorting`

    Closed position

        A closed position in finance and trading refers to a trade that has been completed by taking an action that is the opposite of the initial transaction. This means selling assets in a long position or buying back assets in a short position, thereby neutralizing the market exposure and locking in any realized gains or losses.

        - :term:`Realised profit and loss`

        - :term:`Open position`

        - :term:`Longing`

        - :term:`Shorting`

    Open interest

        Open interest is the total number of outstanding derivative contracts — such as :term:`futures` or :term:`perpetual future` contracts — that have not been settled or closed. Each open contract has both a buyer (long) and a seller (short), so one contract equals one unit of open interest. Open interest increases when a new buyer and a new seller enter a trade, and decreases when an existing long and an existing short close their positions against each other.

        Open interest is a key measure of market activity and liquidity. Rising open interest alongside rising prices typically signals new money entering the market and strengthening the current trend, while declining open interest suggests positions are being unwound. In cryptocurrency :term:`perpetual future` markets, a rapid spike in open interest can indicate excessive :term:`leverage` building up, often preceding :term:`liquidation` cascades when the market reverses.

        Open interest differs from trading volume: volume counts every contract traded during a period (including contracts that are opened and closed within the same session), whereas open interest only counts contracts that remain :term:`open <open position>` at the end of the period.

        **Relationship between open interest and funding rate**

        Open interest and :term:`funding rate` are deeply interconnected in :term:`perpetual future` markets — open interest measures *how many* contracts are open, while funding rate reflects *the directional imbalance* between longs and shorts holding those contracts.

        - *Rising open interest + rising funding rate*: New leveraged :term:`long <longing>` positions are being opened faster than :term:`short <shorting>` positions. Demand to go long pushes the perp price above spot, widening the premium and driving funding higher. This is a classic :term:`bull market` signal but also a warning of crowded positioning — if the price reverses, these overleveraged longs face :term:`liquidation`, which forcefully closes their positions, causing open interest to collapse and funding to reset or go negative.
        - *Rising open interest + falling/negative funding rate*: New short positions are being opened aggressively. The perp price trades below spot (backwardation), and shorts must pay longs. This pattern appears during sharp sell-offs or when traders are hedging spot exposure.
        - *Falling open interest + normalising funding rate*: Positions are being unwound on both sides. As longs and shorts close against each other, the directional imbalance decreases and funding converges toward the baseline rate. This often follows a :term:`liquidation` cascade or the end of a strong trend.
        - *High open interest + extreme funding rate*: A dangerous combination. Large open interest means many contracts are outstanding, and an extreme funding rate means one side is heavily dominant. The cost of holding the crowded side (paying high funding) erodes margin, while a price reversal can trigger a liquidation chain reaction — each forced closure pushes the price further against remaining positions, triggering more liquidations in a cascading effect that rapidly drains open interest.

        Traders and :term:`market neutral <market neutral strategy>` strategists monitor both metrics together: open interest reveals the magnitude of market exposure, while the funding rate reveals which side is paying for the privilege of holding that exposure.

        See also

        - :term:`Perpetual future`

        - :term:`Futures`

        - :term:`Funding rate`

        - :term:`Leverage`

        - :term:`Liquidation`

        - :term:`Open position`

        - :term:`Longing`

        - :term:`Shorting`

        - :term:`Spot market`

    Realised risk

        Realized risk refers to the actual risk that has manifested in a financial investment or trading position, leading to either a loss or lower-than-expected returns. It is the quantifiable loss or underperformance that occurs once a position is closed, as opposed to potential or "unrealized" risks that exist while a position remains open. Realized risk essentially captures how much an investor's concerns or expectations about market risk have actually materialized.

        Example: If an investor buys a stock at $100 per share and later sells it at $90, the realized risk is a 10% loss on the investment. This is an example of a risk that has been "realized" because the position is closed and the loss is confirmed.

        See also

        - :term:`Unrealised risk`

        - :term:`Market exposure`

    Unrealised risk

        Unrealized risk refers to the potential for loss or underperformance in a financial investment or trading position that has not yet been closed or settled. Unlike realized risk, which captures actual losses or gains, unrealized risk represents the possibility of future losses or gains as long as the position remains open. It quantifies the extent to which an asset or portfolio could be impacted by future market fluctuations.

        Example: If an investor owns shares of a company that have declined in value but has not yet sold those shares, the decline represents an unrealized risk. Until the investor sells the shares, the potential for loss or gain remains.

        See also

        - :term:`Realised risk`

        - :term:`Market exposure`

    Market Exposure

        Market exposure is the extent to which a :term:`portfolio`'s value responds
        to a specified market, asset class, sector, or risk factor. It includes both
        direct holdings and exposure created or offset by derivatives. The market
        and measurement method should be stated: dollar or percentage exposure
        describes position size, while :term:`beta` estimates sensitivity of returns
        to a particular :term:`benchmark`.

        For example, $100 of stocks and $100 of short equity-index :term:`futures`
        have about $200 of *gross* equity exposure when the absolute position sizes
        are added. Their *net* equity exposure may be close to zero if the holdings
        closely track the index. The positions can still have stock-specific risk,
        imperfect hedging, and margin needs. A :term:`beta overlay` can similarly
        add exposure to a portfolio without buying the underlying shares.

        A derivative's :term:`notional exposure` is a useful starting measure of
        market exposure, but it is not by itself a complete measure of risk,
        especially across different markets or non-linear instruments.

        Further reading:

        - `CME Group — Overlay Strategies <https://www.cmegroup.com/education/overlay-strategies>`__.

        See also

        - :term:`Unrealised risk`

        - :term:`Risk-adjusted return`

        - :term:`Portfolio construction`

        - :term:`Trading strategy`

        - :term:`Beta`

        - :term:`Beta overlay`

        - :term:`Notional exposure`

    Median

        The median is a measure of central tendency that separates a data set into two equal halves. It is the middle value when all data points are arranged in ascending or descending order. In the case of an even number of observations, the median is the average of the two middle numbers.

        Example: For the data set [1, 3, 3, 6, 7, 8, 9], the median is 6. If the data set were [1, 3, 3, 6, 7, 8], the median would be (3+6)/2 = 4.5

        Usage: The median is often used in statistical analyses to provide a measure of the "typical" value in a distribution, particularly when the data set may contain outliers that could heavily influence the mean. It is also used to calculate the median absolute deviation (MAD), which is a measure of dispersion that is less sensitive to outliers than the standard deviation.

        See also

        - :term:`Mean`

        - :term:`Standard deviation`

        - :term:`Variance`

    Mean

        The mean is a measure of central tendency that represents the average value of a data set. It is calculated by dividing the sum of all values by the number of values in the data set. It is also known as the arithmetic mean or average.

        Example: For the data set [1, 3, 3, 6, 7, 8, 9], the mean is (1+3+3+6+7+8+9)/7 = 5.14

        Usage: The average is widely used in various fields for summarizing data sets, comparing different groups, or tracking changes over time. However, it can be susceptible to the influence of outliers.

        See also

        - :term:`Median`

        - :term:`Standard deviation`

        - :term:`Variance`

    
    Standard Deviation
        
        Standard deviation is a statistical measure that quantifies the dispersion or variability of a data set around its mean (average). In finance and investment, standard deviation is often used as an indicator of risk or :term:`volatility`. A higher standard deviation indicates greater variability in the data set or more volatility in a financial asset, while a lower standard deviation indicates less variability or lower volatility.

        Example: For the data set [1, 3, 3, 6, 7, 8, 9], the standard deviation is 2.92

        Usage: In financial markets, standard deviation is commonly used as a measure of an asset's :term:`volatility`, which helps investors and traders understand the asset's risk profile. A higher standard deviation implies more unpredictability in price movement, signaling higher risk, while a lower standard deviation indicates less risk and more stable returns.

        Standard deviation and volatility are closely related concepts, especially in the context of finance. Volatility is essentially a practical application of standard deviation, often used to gauge the risk associated with different financial instruments.

        See also

        - :term:`Volatility`

        - :term:`Mean`

        - :term:`Median`

        - :term:`Variance`

    
    Variance
    
        Variance is a statistical measure that represents the spread or dispersion of a set of data points around their mean (average). It quantifies how far each data point in the set is from the mean and, consequently, from every other data point in the set. In finance, variance is often used as a measure of risk or volatility, although it is less commonly used than its square root, the standard deviation.

        Usage: Variance is used in various fields, including statistics, finance, and engineering, to quantify variability or dispersion. In finance, it serves as a measure of an asset's risk. However, standard deviation is more commonly used for this purpose because it is in the same unit as the data, making it more interpretable.

        Variance is the square of the standard deviation, and both are used to measure the volatility or risk associated with a financial asset. However, standard deviation is generally preferred in practical applications because it is in the same unit as the original data points.

        See also

        - :term:`Mean`

        - :term:`Median`

        - :term:`Standard deviation`

        - :term:`Volatility`

    Volume
        
        In the context of cryptocurrency, trading volume refers to the total number of tokens or coins that have been traded for a specific cryptocurrency pair within a given time frame. It serves as a key indicator of the asset's liquidity and the level of investor interest. High trading volumes often suggest a more liquid and stable market, while low volumes may indicate less liquidity and greater potential for price manipulation.

        Example: If the trading volume for the Bitcoin/USD pair is 50,000 BTC, it means that 50,000 Bitcoins have been traded against the US dollar during the specified time frame.

        Usage: Trading volume is a crucial metric for traders, analysts, and investors in the cryptocurrency market. It provides insights into market sentiment, liquidity, and potential volatility. High trading volume is generally seen as a sign of market strength and can be a good indicator for entry or exit points. Conversely, low trading volume may indicate a lack of interest or uncertainty.

        The trading volume in the cryptocurrency market is often used alongside other metrics and indicators to form a more comprehensive view of market conditions.

        See also

        - :term:`Liquidity`

        - :term:`Market sentiment`

        - :term:`Order book`

        - :term:`Bid-ask spread`

        - :term:`Volatility`

    
    Market Sentiment

        Market sentiment refers to the overall attitude or tone of investors toward a particular financial market or asset. It is often gauged through various indicators such as price movements, trading volume, news, and other market activities. Market sentiment can be bullish (optimistic), bearish (pessimistic), or neutral.

        Example: If most news articles about a particular stock are positive and its trading volume is high, the market sentiment is likely to be bullish.

        Usage: Market sentiment is closely monitored by traders and investors as it can influence price trends and market volatility. Understanding market sentiment can help in making more informed investment decisions.

        See also

        - :term:`Volume`

        - :term:`Market exposure`

        - :term:`Volatility`

        - :term:`Technical analysis`

    Bid-Ask Spread

        The bid-ask spread is the difference between the highest price a buyer is willing to pay for an asset (the bid) and the lowest price at which a seller is willing to sell (the ask). It serves as a measure of the asset's liquidity and is a cost that traders have to consider when entering and exiting positions.

        Example: If the bid price for a stock is $50 and the ask price is $51, the bid-ask spread is $1.

        Usage: The bid-ask spread is important for traders and investors as a narrower spread generally indicates higher liquidity and lower transaction costs, while a wider spread can signify the opposite.

        See also

        - :term:`Liquidity`

        - :term:`Volume`

        - :term:`Market order`

        - :term:`Limit order`

    Volatility

        In :term:`quantitative finance`, volatility refers to the degree of variation or fluctuation in the price of a financial asset over a certain period of time. It is often measured by statistical metrics like standard deviation or historical price changes. Higher volatility indicates a greater potential for rapid price changes, while lower volatility suggests more stable pricing. Sometimes volatility is shortened as "vol" (not to be confused with volme that is similarly shortened).

        Example: If a cryptocurrency experiences rapid price swings within short periods, it is said to have high volatility.

        Volatility is a crucial concept in financial markets, often used by traders and investors to assess the risk and potential returns of an asset. High volatility can offer opportunities for greater returns but also poses higher risks.

        Each of these terms offers a different lens through which to analyze market conditions and can be used in combination to make more informed trading or investing decisions.

        Volatility can be applied to
        - Asset prices
        - Asset returns
        - Portfolio returns

        When :term:`benchmarking <benchmark>` different :term:`portfolios <portfolio>` for :term:`Risk-adjusted return`, volatility is the fundamental
        metric for various risk vs. rewards calculations. :term:`Delta neutral` :term:`trading strategy` is a strategy that is immune to volatility: no matter which direction the price
        moves, the strategy makes profit. A :term:`volatility basket` trading strategy construct a basket of assets based on their volatility.

        Volatility is calculated as `returns / standard deviation of return`. Returns can be binned daily, weekly, hourly, etc.
        The period of returns can be trailing months, years, or the whole duration of an asset. Volatility always expressed as a positive number because it measures the magnitude of fluctuations around an average return, regardless of whether those fluctuations are positive or negative. In other words, volatility is a measure of risk or uncertainty, not direction.

        :term:`Sharpe` ratio is the derivation of volatility: `returns / volatility`.

        See also

        - :term:`Volatility basket`

        - :term:`Standard deviation`

        - :term:`Sharpe`

        - :term:`Market sentiment`

        - :term:`Volume`

        - :term:`Variance`

        - :term:`Trading strategy`

        - :term:`Risk-adjusted return`

        - :term:`Delta neutral`

        - :term:`DVOL`

        - :term:`Short volatility`

        - :term:`Long volatility`

    Compound Annual Growth Rate (CAGR)

        CAGR, or Compound Annual Growth Rate, is a financial metric that measures the average annual growth rate of an investment over a specified period of time, typically longer than one year. It provides a smoothed-out view of an investment’s performance by accounting for compounding effects. In :term:`quantitative finance`, CAGR is used to compare performance of different portfolios. CAGR does not account for investment risk.

        Here’s how to calculate CAGR:

        - Beginning Value (BV): Determine the value of the investment at the start of the period.
        - Ending Value (EV): Find the value of the investment at the end of the same period.
        - Number of Years (n): Calculate the total number of years in the investment period.
        - Divide the ending value by the beginning value.
        - Raise the result to an exponent of one divided by the number of years.
        - Subtract one from the subsequent result.
        - Multiply by 100 to express the answer as a percentage.

        The CAGR represents the hypothetical constant annual growth rate that would lead to the same final value if the investment grew at that rate every year and profits were reinvested annually. It’s important to note that this smooths out variations in returns and provides a more easily understandable comparison across different investments.

        For example, let’s say you invested $10,000 in a portfolio with the following returns:

            From Jan. 1, 2018, to Jan. 1, 2019: Portfolio grew to $13,000 (30% in year one).
            From Jan. 1, 2019, to Jan. 1, 2020: Portfolio was $14,000 (7.69% growth).
            From Jan. 1, 2020, to Jan. 1, 2021: Portfolio ended at $19,000 (35.71% growth).

        While the annual growth rates varied significantly, the CAGR over the entire period would be approximately 23.86%1.

        See also

        - :term:`Cumulative profit`

        - :term:`Risk-adjusted return`

        - :term:`Quantitative finance`

        - :term:`Maximum drawdown`

        - :term:`Sharpe`

        - :term:`Sortino`

        - :term:`Annual Percentage Rate (APR)`

        - :term:`Annual Percentage Yield (APY)`

        - :term:`Trading strategy`

    CAGR

        See :term:`Compound Annual Growth Rate (CAGR)`.

    Time in Market

        "Time in Market" refers to the duration for which a :term:`trading strategy` or an algorithm maintains positions in the market. In algorithmic trading, strategies are often designed to exploit short-term market inefficiencies or trends, and the duration for which they hold positions can vary significantly.

        For example, some algorithmic trading strategies may execute trades within microseconds or milliseconds, aiming to capitalize on very short-term price movements. These strategies have a minimal "time in market" as they quickly enter and exit positions. On the other hand, some strategies may hold positions for longer durations, ranging from minutes to hours or even days. These strategies rely on capturing larger market trends or exploiting fundamental factors that may take time to unfold. They have a longer "time in market" compared to high-frequency trading strategies.

        Time in Market can be also percents expressing how long the strategy hold any position open vs. just having cash. For example 30% Time in Market means that the strategy hold the underlying assets for 30% of its life time, and was all cash 70% of the time.

        Usually Time in Market also correlates with the position count: if the time in market is low, it means strategy is opening positions less frequently.

        See also

        - :term:`Trading strategy`

        - :term:`Quantitative finance`

        - :term:`Risk-adjusted return`

    Delta neutral

        In :term:`quantitative finance`, a delta neutral :term:`trading strategy` is not exposed to the :term:`volatility` of underlying assets.

        A delta neutral strategy, also known as :term:`market neutral strategy` does not make any losses regardless if asset prices more up or down.

        See also

        - :term:`Delta hedged`

        - :term:`Market neutral strategy`

        - :term:`Trading strategy`

        - :term:`Quantitative finance`

        - :term:`Risk-adjusted return`

        - :term:`Volatility`

    Annual Percentage Rate (APR)

        APR stands for Annual Percentage Rate in :term:`quantitative finance`. It is a standardized way of expressing the cost of borrowing money or the return on investment over a yearly basis. In quantitative finance, APR is commonly used in various financial instruments such as loans, mortgages, credit cards, and investment products.

        In trading :term:`Compound Annual Growth Rate (CAGR)` is more commonly used. APR is used for loans, :term:`delta neutral` trading strategies
        and :term:`yield farming` in :term:`decentralised finance`.

        APR does not account compounding interest, unlike :term:`Annual Percentage Yield (APY)`.

        See also

        - :term:`Annual Percentage Yield (APY)`

        - :term:`Trading strategy`

        - :term:`Quantitative finance`

        - :term:`Compound Annual Growth Rate (CAGR)`

        - :term:`Risk-adjusted return`

        - :term:`Yield farming`

        - :term:`Delta neutral`

    APR

        See :term:`Annual Percentage Rate (APR)`

    Annual Percentage Yield (APY)

        APY stands for Annual Percentage Yield in :term:`quantitative finance`. It is a measure used to represent the effective annual rate of return or the annualized rate of interest earned on an investment or deposit, taking into account the effect of compounding interest.

        Unlike :term:`Annual Percentage Rate (APR)`, which only considers the nominal interest rate, APY factors in the compounding frequency of interest payments. This means that APY reflects the total amount of interest earned or paid over a year, including the effect of reinvesting interest earnings or paying interest on previously earned interest.

        APY is particularly useful for comparing the true returns of different investment or deposit options, as it provides a standardized way of expressing the annualized rate of return while accounting for compounding. It allows investors to make more informed decisions about where to allocate their funds based on the actual returns they can expect to earn.

        In trading :term:`Compound Annual Growth Rate (CAGR)` is more commonly used. APY is used for loans, :term:`delta neutral` trading strategies
        and :term:`yield farming` in :term:`decentralised finance`.

        See also

        - :term:`Annual Percentage Rate (APR)`

        - :term:`Trading strategy`

        - :term:`Quantitative finance`

        - :term:`Compound Annual Growth Rate (CAGR)`

        - :term:`Risk-adjusted return`

        - :term:`Yield farming`

        - :term:`Delta neutral`

        - :term:`Decentralised finance`
    APY

        See :term:`Annual Percentage Yield (APY)`

    Alpha

        In :term:`quantitative finance`, "alpha" refers to a measure of an investment strategy's performance compared to a benchmark index, after adjusting for risk. It represents the excess return generated by the strategy beyond what would be expected based on its level of risk. Alpha is often used to assess the skill or effectiveness of portfolio managers, traders, or investment strategies in generating returns.

        Mathematically, alpha is typically calculated using the Capital Asset Pricing Model (CAPM) or similar models that relate an asset's return to its level of risk. In these models, alpha is the intercept term of the regression equation, representing the excess return not explained by the systematic risk factors.

        Positive alpha indicates that the :term:`trading strategy` has outperformed the benchmark, while negative alpha suggests underperformance.

        Alpha is a crucial concept in quantitative finance, as it helps investors evaluate the effectiveness of their investment decisions and identify sources of added value beyond market movements.

        See also

        - :term:`Alpha model`

        - :term:`Trading strategy`

        - :term:`Quantitative finance`

        - :term:`Risk-adjusted return`

        - :term:`Alpha generation platform`

        - :term:`Profitability`

        - :term:`Strategy decay`

        - :term:`Benchmark`

    Strategy decay

        In :term:`quantitative finance`, strategy decay means that a :term:`trading strategy` loses is excessive profit, or :term:`alpha` generation, capabilities over time.

        `From QuantStrat <https://www.quantstart.com/articles/annualised-rolling-sharpe-ratio-in-qstrader/>`__:

        "Strategy decay is one of the trickiest aspects to manage within the realm of quantitative trading. It involves previously performing strategies that gradually, and sometimes rapidly, lose their performance characteristics and end up becoming unprofitable."

        "Quantitative trading strategies almost unilaterally rely on the concept of forecasting and/or statistical mispricing. As more and more trading entities–retail or institutional–implement similar systematic strategies the mispricings give way to price efficiency. The gain derived from such strategies is eroded and then usually falls to the level of transaction costs required to carry it out, making them unprofitable."

        "This means that quantitative trading is not a "set and forget" activity. In reality quant traders need to have a portfolio of strategies that are slowly rotated out over time once any arbitrage opportunities begin to erode. Thus constant research is required to continually develop new profitable edges that replace those that have been arbed away".

        One common way to measure and visualise strategy decay is visualising rolling :term:`Sharpe` ratio.
        If Sharpe is getting worse over time, the strategy is decaying.

        See also

        - :term:`Sharpe`

        - :term:`Trading strategy`

        - :term:`Quantitative finance`

        - :term:`Alpha`

        - :term:`Sharpe`

        - :term:`Risk-adjusted return`

        - :term:`Profitability`

        - :term:`Best trading strategy`

    Excess returns

        See :term:`alpha`.

    Market regime

        In :term:`quantitative finance`, market regime means the current general state of the market. It can concern a single :term:`trading pair`,
        of the market as a whole.

        Popular market regimes includes

        - :term:`Bull market` - everything goes up

        - :term:`Bear market` - everything comes down

        - Crab market - everything moves sideways

        Market regime can be also volatility based, for the risk management

        - High volatility - avoid trend following strategies, as trend is unclear

        - Low volatility - breakouts are less likely, avoid breakout strategies

        See also

        - :term:`Regime filter`

        - :term:`Trading strategy`

        - :term:`Quantitative finance`

        - :term:`Risk-adjusted return`

        - :term:`Bull market`

        - :term:`Bear market`

        - :term:`Volatility`

    Regime filter

        In a :term:`trading strategy`, a regime filter tells the current :term:`market regime`.

        The strategy should modify its behavior based on the direction of the markets

        - In a :term:`bull market` make more aggressive bets

        - In a :term:`bear market` - conserve cash and open more short positions

        Some regime filters are

        - Bitcoin 200-days :term:`moving average` - if we are above 200 days moving average cryptocurrencies are in a bull market

        - Machine learning based clustering

        Market regime filter examples

        - `Market Regime Detection using Hidden Markov Models in QSTrader <https://www.quantstart.com/articles/market-regime-detection-using-hidden-markov-models-in-qstrader/>`__

        See also

        - :term:`Market regime`

        - :term:`Trading strategy`

        - :term:`Quantitative finance`

        - :term:`Risk-adjusted return`

        - :term:`Best trading strategy`

        - :term:`Bull market`

        - :term:`Bear market`

    Benchmark

        In :term:`quantitative finance`, benchmarking is comparing different :term:`portfolios <portfolio>`
        or :term:`trading strategies <trading strategy>` against each other.

        The comparison examines

        - :term:`Cumulative profit`

        - :term:`Risk-adjusted return`

        - Fees paid or generated

        Common comparison methods include

        - :term:`Compound Annual Growth Rate (CAGR)`, or :term:`cumulative profit`

        - :term:`Equity curve` comparison

        - :term:`Volatility` risk-based and risk-adjusted metrics like :term:`Sharpe` and :term:`Sortino` ratios

        Benchmark can compare

        - Different :term:`trading stragies <trading strategy>` to each other

        - Different :term:`portfolios <portfolio>` to each other

        - Strategies and portfolios to a :term:`trading pair` :term:`buy and hold` performance

        See also

        - :term:`Trading strategy`

        - :term:`Portfolio`

        - :term:`Quantitative finance`

        - :term:`Risk-adjusted return`

        - :term:`Buy and hold`

        - :term:`Best trading strategy`

        - :term:`Equity curve`

        - :term:`Sharpe`

        - :term:`Sortino`

    Buy and hold

        In :term:`quantitative finance`, a buy and hold trading strategy is to buy an asset
        and not sell it ever, or for a long period of time.

        In cryptocurrency trading, this kind of :term:`trading strategy` is called "diamond hands."

        The benefit of this kind of strategy is that you are not paying any trading fees.
        Holding an asset is usually free.

        Even if you never sell the asset, you can use it as collateral and borrow money against it.

        On of the most famous diamon hands are Michael Saylor and his company MicroStrategy that are
        only buying more and more bitcoin since 2019.

        See also

        - :term:`Trading strategy`

        - :term:`Portfolio`

        - :term:`Quantitative finance`

        - :term:`Risk-adjusted return`

        - :term:`Benchmark`

        - :term:`Best trading strategy`

        - :term:`Dollar cost averaging (DCA)`

    Overfitting

        In :term:`quantitative finance`, overfitting of :term:`trading strategy` means that the
        trading strategy results in :term:`backtest` where mostly luck-driven and there is no real :term:`alpha`.

        Because of limited historical data, backtesting results, especially :term:`grid search` results
        may look too rosy. Trading strategy is excessively tailored to historical market data, to the point that it performs well on past data but fails to generalize to new, unseen data or real-world market conditions. This phenomenon can occur when trading algorithm is optimised too much based on historical data, effectively fitting the strategy too closely to the noise or random fluctuations present in that data (luck-driven vs. finding real :term:`alpha`).

        Examples of overfitting include

        - **Data snooping bias**: Traders or developers sift through historical market data to find patterns or relationships that may not actually exist. By repeatedly testing different strategies on the same dataset, they might stumble upon strategies that seem to perform exceptionally well purely by chance.

        - **Curve fitting**: Traders may excessively tweak the parameters of their trading algorithms to make them fit historical data perfectly. While this may result in high returns on historical data, it often leads to poor performance in real-world trading because the strategy becomes too sensitive to past market conditions.

        - **Optimization bias**: Optimizing trading strategies based on past data can lead to strategies that are highly specialized to those specific market conditions. When market conditions change, these strategies may fail to adapt and perform poorly.

        - **Complexity**: Introducing unnecessary complexity into a trading strategy can increase the likelihood of overfitting. A complex model may capture noise in the data rather than true underlying relationships.

        Overfitting bias can be mitigated with various methods

        - Using different :term:`datasets <dataset>` for strategy backtesting and validation of the backtest,
          a usual method in :term:`machine learning`

        - `Monte Carlo-method <https://www.linkedin.com/pulse/monte-carlo-backtesting-traders-ace-dfi-labs/>`__ by
          creating random asset prices that resemble the behaviour of the market.

        - For continuous markets like cryptocurrency markets, you can do `shifted trading hours <https://tradingstrategy.ai/blog/outperfoming-eth>`__ on    :term:`OHLCV` data.

        See also

        - :term:`Backtest`

        - :term:`Trading strategy`

        - :term:`Grid search`

        - :term:`Benchmark`

        - :term:`Best trading strategy`

        - :term:`Training set`

        - :term:`Regularization`

        - :term:`Alpha`

        - :term:`Machine learning`

        - :term:`Dataset`

    Gain-to-pain ratio

        The gain-to-pain ratio (GPR) measures a strategy's cumulative net gain relative to the total magnitude of its losing periods. In the definition introduced by Jack Schwager, it is calculated from periodic returns, conventionally monthly returns:

        ``GPR = sum(all period returns) / abs(sum(negative period returns))``.

        A GPR of 1 means that the strategy's cumulative net gain equals the total magnitude of all losing periods; larger values indicate more net gain for each unit of realised loss. The ratio penalises both frequent and large losses, while not penalising upside volatility. It should be reported with the sampling frequency, time window, return convention, and treatment of fees and financing costs.

        Some sources instead define a similarly named statistic as the sum of positive returns divided by the absolute sum of negative returns. That is a different convention: using the same periodic returns, it equals the standard GPR plus one. State the formula explicitly when comparing reports, and pair GPR with :term:`drawdown` and tail-risk measures because an apparently smooth sample may not contain the strategy's rare losses.

        Research and literature

        - Jack D. Schwager, `The Gain to Pain Ratio <https://onlinelibrary.wiley.com/doi/10.1002/9781119203469.app1>`__, Appendix A in *Hedge Fund Market Wizards*, Wiley, 2012.

    Gain to pain ratio

        See :term:`gain-to-pain ratio`.

    GPR

        See :term:`gain-to-pain ratio`.

    Information coefficient (IC)

        The information coefficient (IC) measures the predictive skill of a forecast or signal. In quantitative finance, it is the correlation between a signal available at a decision time and the return subsequently realised over a specified holding period. An IC of zero indicates no linear or monotonic association; a positive IC means higher signal values tend to be followed by higher returns, while a negative IC means the reverse. IC values lie between -1 and 1, though useful financial signals usually have much smaller values.

        The conventional IC is :term:`Pearson correlation` between a model's predictions and realised returns. A :term:`Rank IC` instead uses the correlation between their ranks (commonly :term:`Spearman rank correlation`). Rank IC is often preferred for cross-sectional stock selection because it tests whether the model orders opportunities correctly, without requiring its predicted return magnitudes to be perfectly calibrated.

        In :term:`machine learning`, IC is an out-of-sample evaluation metric for a model that predicts returns, relative returns, or asset scores. It complements loss measures such as mean squared error: a model can be useful for ranking assets even when its return estimates are not accurately calibrated. Researchers calculate IC on validation and test periods, inspect its stability across time and market regimes, and may use its mean and variability to compare models. The information-coefficient information ratio (:term:`ICIR`) is commonly defined as mean IC divided by the standard deviation of IC across evaluation periods.

        In algorithmic trading and a :term:`backtest`, a cross-sectional IC is typically calculated at each rebalance date by correlating the signal values across the tradable universe with :term:`forward returns <forward return>` over the intended holding period. A persistently positive out-of-sample IC supports a long-high-signal, short-low-signal or overweight-high-signal portfolio rule; a negative IC may support reversing the signal. IC alone is not a trading result: a strategy must also be tested for turnover, transaction costs, capacity, risk exposure, and robustness. IC measurements must use only information available at each decision time and genuinely out-of-sample returns to avoid look-ahead bias and overfitting.

        See also

        - :term:`Machine learning`

        - :term:`Backtest`

        - :term:`Overfitting`

        - :term:`Algorithmic trading`

        Research and literature

        - Richard C. Grinold, `The Fundamental Law of Active Management <https://doi.org/10.3905/jpm.1989.409211>`__, *The Journal of Portfolio Management* 15(3), 1989.

    Pearson correlation

        Pearson correlation, also called the Pearson product-moment correlation coefficient or Pearson's *r*, measures the strength and direction of a linear relationship between two variables. It is their covariance divided by the product of their standard deviations, and ranges from -1 to 1. A value of +1 or -1 indicates a perfect positive or negative linear relationship; a value near zero indicates a weak linear relationship (see :term:`non-correlation`).

        For ranked observations, see :term:`Spearman rank correlation`. For correlations between a series and its own lagged values, see :term:`Heteroskedasticity and Autocorrelation Consistent (HAC)`. For long-run relationships between price levels, see :term:`cointegration`.

        Pearson correlation is invariant to changes of scale and location, but it can be strongly affected by outliers and can miss a non-linear relationship. It is the usual form of an :term:`information coefficient (IC)` when raw model predictions are correlated with realised returns.

        Research and literature

        - J. L. Rodgers and W. A. Nicewander, `Thirteen Ways to Look at the Correlation Coefficient <https://doi.org/10.1080/00031305.1988.10475524>`__, *The American Statistician* 42(1), 1988.

    Rank IC

        Rank IC is an :term:`information coefficient (IC)` calculated from ranks rather than raw values. At each evaluation date, assets are ranked by their signal or model score and by their realised :term:`forward return`; the correlation of those two rank vectors, usually :term:`Spearman rank correlation`, is the period's rank IC. Researchers normally summarise the series of period ICs with its mean, standard deviation, and distribution across market regimes.

        Rank IC asks whether a signal orders assets correctly, rather than whether it forecasts the exact size of each return. It is therefore common in cross-sectional factor research and machine-learning stock selection, where portfolio construction often depends on relative ranking. A cross-sectional rank IC is undefined at a date when the feature has no variation across the tradable assets; a time-series evaluation or another suitable metric is needed for such a feature. Rank IC is less sensitive than a raw Pearson IC to extreme returns and nonlinear score scales, but it is still vulnerable to look-ahead bias, an inappropriate asset universe, and multiple testing.

        See also

        - :term:`Cross-sectional analysis`

        - :term:`Information coefficient (IC)`

        - :term:`ICIR`

        Research and literature

        - Richard C. Grinold, `The Fundamental Law of Active Management <https://doi.org/10.3905/jpm.1989.409211>`__, *The Journal of Portfolio Management* 15(3), 1989.

        - Shihao Gu, Bryan Kelly, and Dacheng Xiu, `Empirical Asset Pricing via Machine Learning <https://doi.org/10.1093/rfs/hhaa009>`__, *The Review of Financial Studies* 33(5), 2020.

    ICIR

        ICIR, short for information-coefficient information ratio, measures the stability of an :term:`information coefficient (IC)` through time. It is normally calculated as the mean periodic IC divided by the standard deviation of periodic ICs. Some practitioners annualise the ratio by multiplying by the square root of the number of periods per year; reports should state the convention used.

        A higher ICIR indicates that predictive skill has been more consistent, not merely higher on average. It should not be interpreted as a formal significance test without considering sample size, serial dependence from overlapping :term:`forward returns <forward return>`, and the number of signals or models tried.

        See also

        - :term:`Information coefficient (IC)`

        - :term:`Rank IC`

        - :term:`Out-of-sample testing`

        Research and literature

        - Richard C. Grinold, `The Fundamental Law of Active Management <https://doi.org/10.3905/jpm.1989.409211>`__, *The Journal of Portfolio Management* 15(3), 1989.

    Forward return

        A forward return is the return realised after a decision time over a specified :term:`prediction horizon`. For example, at date *t*, a five-day forward return measures the return from *t* to *t + 5* trading days. It is commonly the :term:`target variable` for a return-prediction model and the realised outcome used to calculate an :term:`information coefficient (IC)`.

        The return definition must be specified: simple or log return, gross or excess return, currency, corporate-action treatment, and whether it includes costs. Its start must follow the time at which the signal was actually available; otherwise the calculation leaks future information. Overlapping forward-return windows create dependent observations, which affects uncertainty estimates and validation design.

        See also

        - :term:`Prediction horizon`

        - :term:`Look-ahead bias`

        - :term:`Backtest`

        Research and literature

        - Shihao Gu, Bryan Kelly, and Dacheng Xiu, `Empirical Asset Pricing via Machine Learning <https://doi.org/10.1093/rfs/hhaa009>`__, *The Review of Financial Studies* 33(5), 2020.

    Prediction horizon

        The prediction horizon is the interval between the time a forecast is made and the end of the outcome it predicts. In trading, it usually defines the holding period of a :term:`forward return`, such as one day, five trading days, or one month. The horizon should be aligned with the rebalance schedule, execution assumptions, and expected signal decay.

        Changing the prediction horizon changes the learning problem and the trade-off between signal persistence, turnover, and transaction costs. Models and backtests should report it explicitly and use the same horizon when training, evaluating predictive accuracy, and constructing portfolios.

        See also

        - :term:`Forward return`

        - :term:`Trade frequency`

        - :term:`Turnover`

    Cross-sectional analysis

        Cross-sectional analysis compares many assets, entities, or observations at the same point in time. In quantitative investing, it commonly asks whether a characteristic, factor, or model score distinguishes the assets that will subsequently earn relatively higher or lower returns within a :term:`trading universe`.

        This differs from time-series analysis, which models the history of one asset or aggregate series through time. A cross-sectional signal is often evaluated with :term:`Rank IC`, quantile portfolios, or a long-short spread. The definition of the universe, treatment of missing data, and availability of historical constituents can materially change the result.

        Research and literature

        - Eugene F. Fama and James D. MacBeth, `Risk, Return, and Equilibrium: Empirical Tests <https://doi.org/10.1086/260061>`__, *Journal of Political Economy* 81(3), 1973.

    Feature

        In :term:`machine learning`, a feature is an input variable used by a model to make a prediction. In a tabular dataset, features are usually the columns of the input matrix; in quantitative finance they may include lagged returns, accounting characteristics, market data, macroeconomic variables, or alternative data.

        A feature must satisfy :term:`decision-time availability`. A variable that is only known after the predicted outcome, or whose historical value has been revised after the fact, is a source of data leakage and can make a backtest appear predictive when it is not. :term:`Feature engineering` creates or transforms features; it does not remove the need for :term:`point-in-time data` and :term:`out-of-sample testing`.

        See also

        - :term:`Label`

        - :term:`Target variable`

        - :term:`Look-ahead bias`

        - :term:`Feature engineering`

        - :term:`Feature selection`

        Research and literature

        - `scikit-learn glossary: feature <https://scikit-learn.org/stable/glossary.html#term-feature>`__.

        - Shihao Gu, Bryan Kelly, and Dacheng Xiu, `Empirical Asset Pricing via Machine Learning <https://doi.org/10.1093/rfs/hhaa009>`__, *The Review of Financial Studies* 33(5), 2020.

    Feature engineering

        Feature engineering is the design, transformation, and preparation of raw data into model inputs. In :term:`systematic trading`, it commonly converts price, volume, funding, order-book, fundamentals, or :term:`alternative data` into lagged, rolling, normalised, or cross-sectionally ranked :term:`features <feature>`.

        Good feature engineering defines the calculation, data source, timestamps, missing-value handling, and applicable trading universe. Every transformation must use only :term:`point-in-time data` and be fitted on the training portion of each evaluation fold. A feature is not validated merely because it is well engineered: its incremental predictive and economic value should be assessed with :term:`feature ablation` and :term:`out-of-sample testing`.

        Research and literature

        - Maximilian Christ, Nils Braun, Julius Neuffer, and Andreas W. Kempa-Liehr, `Time Series FeatuRe Extraction on basis of Scalable Hypothesis tests <https://doi.org/10.1016/j.neucom.2018.03.067>`__, *Neurocomputing* 307, 2018.

    Feature generation

        Feature generation is the systematic creation of candidate :term:`features <feature>` from raw or lightly processed data. It may use predefined transformations, such as rolling moments and technical indicators, or automated methods that extract a large library of time-series characteristics. Feature generation expands a research search space; it does not establish that a candidate has predictive or trading value.

        Generated features must meet the same availability and validation requirements as hand-written features. In particular, candidate generation, filtering, and :term:`feature selection` must be performed using only the training data of each fold. Because broad generation creates many opportunities for false discoveries, researchers should compare compact feature families against a matched baseline and retain candidates only when they improve out-of-sample results.

        See also

        - :term:`Feature engineering`

        - :term:`Feature selection`

        - :term:`Feature ablation`

        Research and literature

        - Maximilian Christ, Nils Braun, Julius Neuffer, and Andreas W. Kempa-Liehr, `Time Series FeatuRe Extraction on basis of Scalable Hypothesis tests <https://doi.org/10.1016/j.neucom.2018.03.067>`__, *Neurocomputing* 307, 2018.

    Point-in-time data

        Point-in-time data represents the information that was actually available at a particular historical decision time, rather than a later revised or completed version of the data. For each value used by a model or backtest, its source time, availability time, and trading decision time must be consistent: the value must be available no later than the decision it informs.

        In quantitative research, point-in-time discipline applies to prices, index or trading-universe membership, fundamentals, macroeconomic releases, alternative data, and externally generated forecasts. It normally requires preserving historical versions, using an as-of join to select the latest value available at the decision time, and accounting for publication delays. Without it, a result may contain :term:`look-ahead bias` even when its timestamps appear historical.

        See also

        - :term:`Decision-time availability`

        - :term:`Survivorship bias`

        - :term:`Look-ahead bias`

        Research and literature

        - David H. Bailey, Jonathan M. Borwein, Marcos López de Prado, and Qiji Jim Zhu, `Pseudo-Mathematics and Financial Charlatanism: The Effects of Backtest Overfitting on Out-of-Sample Performance <https://doi.org/10.1090/noti1105458>`__, *Notices of the American Mathematical Society* 61(5), 2014.

    Decision-time availability

        See :term:`point-in-time data`.

    Feature selection

        Feature selection is the process of choosing a subset of available input variables for a model. Methods include filters based on association with the target, wrapper methods that compare subsets through model performance, and embedded methods that select or shrink variables during fitting. Its aims can include better generalisation, lower complexity, lower cost, and greater interpretability.

        In time-ordered financial data, feature selection is part of the model-training procedure. It must be performed separately using each fold's training data; ranking features using validation or test rows leaks outcome information and makes subsequent performance estimates optimistic. A selected feature set should be checked for stability across folds and with :term:`feature ablation`, because a high model-importance ranking does not by itself establish incremental value.

        See also

        - :term:`Variable selection`

        - :term:`Feature generation`

        - :term:`Feature ablation`

        Research and literature

        - Isabelle Guyon and André Elisseeff, `An Introduction to Variable and Feature Selection <https://jmlr.org/papers/v3/guyon03a.html>`__, *Journal of Machine Learning Research* 3, 2003.

    Variable selection

        See :term:`feature selection`.

    Feature ablation

        Feature ablation evaluates whether a feature or feature family adds incremental value by comparing an otherwise identical model with and without it. The comparison should use the same data rows, split boundaries, target definition, tuning policy, and downstream portfolio rules, so that the difference can be attributed to the removed or added input.

        Ablation is stronger evidence than feature importance alone. Importance describes how a fitted model used an input among the other inputs available to it; an ablation tests whether performance deteriorates when that input is unavailable. In trading research, assess both predictive metrics and cost-aware strategy outcomes, and repeat the test across out-of-sample folds.

        See also

        - :term:`Feature selection`

        - :term:`Out-of-sample testing`

        - :term:`Feature engineering`

        Research and literature

        - Isabelle Guyon and André Elisseeff, `An Introduction to Variable and Feature Selection <https://jmlr.org/papers/v3/guyon03a.html>`__, *Journal of Machine Learning Research* 3, 2003.

    Residualisation

        Residualisation removes the part of a variable explained by one or more control variables. It is commonly done by fitting a regression to the controls and using the residual: the component left unexplained by those controls. In quantitative research, it can be applied to a feature, a model prediction, a target, or portfolio returns.

        For example, a cross-sectional signal can be residualised against market beta, volatility, size, momentum, or sector exposures before its :term:`information coefficient (IC)` is remeasured. This tests whether the apparent signal is largely a known exposure. Residualisation depends on the selected controls and their point-in-time estimates; it does not prove causal independence or guarantee that a residualised strategy is tradeable.

        See also

        - :term:`Factor neutralisation`

        - :term:`Feature ablation`

        - :term:`Cross-sectional analysis`

        Research and literature

        - Eugene F. Fama and Kenneth R. French, `Common Risk Factors in the Returns on Stocks and Bonds <https://doi.org/10.1016/0304-405X(93)90023-5>`__, *Journal of Financial Economics* 33(1), 1993.

    Residualization

        See :term:`residualisation`.

    Purged cross-validation

        Purged cross-validation is a time-series validation method that removes training observations whose information sets or label windows overlap a test fold. It is particularly useful when labels are based on :term:`forward returns <forward return>` or events spanning several bars, because otherwise the training and test sets can share information about the same future market movement.

        Purging is applied separately within each fold and is often used with an :term:`embargo`, a buffer of observations immediately following the test interval that is also excluded from training. It addresses one form of leakage but does not replace point-in-time data, a properly held-out test period, or realistic backtesting assumptions.

        See also

        - :term:`Embargo`

        - :term:`Cross validation`

        - :term:`Out-of-sample testing`

        Research and literature

        - Marcos López de Prado, `Advances in Financial Machine Learning <https://www.wiley.com/en-us/Advances+in+Financial+Machine+Learning-p-9781119482086>`__, Wiley, 2018.

    Embargo

        In time-series validation, an embargo is a buffer interval after a test fold during which observations are excluded from training. It reduces information leakage when nearby observations share labels, lookback windows, or serially dependent features with the test period.

        The embargo length should be chosen from the experiment's label horizon and data-dependence structure, not assumed to be universal. It is commonly paired with :term:`purged cross-validation`, which removes observations whose label windows overlap the test fold itself.

        See also

        - :term:`Purged cross-validation`

        - :term:`Forward return`

        Research and literature

        - Marcos López de Prado, `Advances in Financial Machine Learning <https://www.wiley.com/en-us/Advances+in+Financial+Machine+Learning-p-9781119482086>`__, Wiley, 2018.

    Placebo test

        A placebo test is a negative-control test in which the claimed source of predictive power is deliberately replaced, shuffled, or time-reversed. In quantitative research, examples include permuting labels within suitable time blocks, testing a signal against backward-looking returns, or replacing a proposed feature with a random feature while keeping the modelling and selection procedure unchanged.

        The expected result is no meaningful predictive or economic performance. A placebo failure can reveal data leakage, autocorrelation mistaken for prediction, or an overly flexible selection process. Passing a placebo test is necessary evidence against these failure modes, but it does not by itself prove a strategy is valid or profitable.

        See also

        - :term:`Placebo label`

        - :term:`Look-ahead bias`

        - :term:`Out-of-sample testing`

        Research and literature

        - David H. Bailey, Jonathan M. Borwein, Marcos López de Prado, and Qiji Jim Zhu, `Pseudo-Mathematics and Financial Charlatanism: The Effects of Backtest Overfitting on Out-of-Sample Performance <https://doi.org/10.1090/noti1105458>`__, *Notices of the American Mathematical Society* 61(5), 2014.

    Placebo label

        See :term:`placebo test`.

    Placebo labels

        See :term:`placebo test`.

    Label

        In supervised :term:`machine learning`, a label is the observed outcome assigned to a training example. In a trading dataset, a label may be a future-return class, the sign of a :term:`forward return`, whether a price barrier was reached, or the forward return itself. Labels permit supervised models to learn a relationship between features and outcomes.

        Labels are often not known until after the prediction time. They may be used to train and evaluate a model once realised, but must never be included as a contemporaneous feature or allowed to overlap improperly with validation data. The terms *label* and :term:`target variable` are frequently used interchangeably; *label* is especially common for categorical outcomes.

        See also

        - :term:`Feature`

        - :term:`Forward return`

        - :term:`Cross validation`

        Research and literature

        - `scikit-learn glossary: target data <https://scikit-learn.org/stable/glossary.html#term-y>`__.

    Target variable

        The target variable is the outcome a supervised model is trained to predict, conventionally denoted by *y*. A regression model may target a numeric :term:`forward return`; a classification model may target an up-or-down label or another discrete outcome. The target is observed during model development but is unavailable when the model makes a live forecast.

        Choosing a target variable determines the prediction task, :term:`loss function`, and appropriate evaluation metric. In :term:`systematic trading`, it should also match the intended portfolio decision and :term:`prediction horizon`. A target that is statistically predictable need not be economically useful after costs and risk constraints.

        See also

        - :term:`Feature`

        - :term:`Label`

        - :term:`Information coefficient (IC)`

        Research and literature

        - `scikit-learn glossary: target data <https://scikit-learn.org/stable/glossary.html#term-y>`__.

    In-sample testing

        In-sample testing evaluates a model or trading rule on data used during its development, including the period used to choose features, parameters, model class, or trading rules. It is useful for fitting and diagnosis, but its performance is optimistically biased when the same evidence influenced the choices being evaluated.

        In-sample results are not an independent estimate of live performance. The more variants, hyperparameters, or signals are searched, the greater the risk that the selected result reflects noise. Keep a later, untouched period for :term:`out-of-sample testing` and document all material research choices.

        See also

        - :term:`Out-of-sample testing`

        - :term:`Overfitting`

        - :term:`Walk-forward analysis`

        Research and literature

        - David H. Bailey, Jonathan M. Borwein, Marcos López de Prado, and Qiji Jim Zhu, `Pseudo-Mathematics and Financial Charlatanism: The Effects of Backtest Overfitting on Out-of-Sample Performance <https://doi.org/10.1090/noti1105458>`__, *Notices of the American Mathematical Society* 61(5), 2014.

    Out-of-sample testing

        Out-of-sample testing evaluates a fully specified model or trading rule on observations that were not used to select or tune it. For time-ordered financial data, the evaluation period should be later than the development period so that the test reflects the information available when a live decision would have been made.

        A valid out-of-sample test uses point-in-time data, realistic execution and cost assumptions, and no repeated tuning in response to its result. Walk-forward analysis repeats the train-then-test sequence through history and is often more informative than one holdout period. Reusing a test set until it guides model changes turns it into in-sample evidence.

        See also

        - :term:`In-sample testing`

        - :term:`Walk-forward analysis`

        - :term:`Backtest`

        Research and literature

        - David H. Bailey, Jonathan M. Borwein, Marcos López de Prado, and Qiji Jim Zhu, `Pseudo-Mathematics and Financial Charlatanism: The Effects of Backtest Overfitting on Out-of-Sample Performance <https://doi.org/10.1090/noti1105458>`__, *Notices of the American Mathematical Society* 61(5), 2014.

    Factor neutralisation

        Factor neutralisation removes, or constrains, unwanted common-factor exposures from a signal or portfolio. Typical exposures include market beta, sector or industry membership, size, value, momentum, currency, or other style factors. The goal is to assess or trade the signal's incremental effect rather than a known risk exposure that may dominate its apparent performance.

        A researcher can neutralise a cross-sectional signal by regressing it on factor exposures at each date and using the residual, or can build a portfolio whose aggregate exposures are constrained near zero. These approaches answer related but different questions: signal residualisation changes the scores before portfolio construction, while portfolio neutralisation changes the tradable weights. Both require point-in-time factor data and can increase turnover, concentration, or trading costs.

        Factor neutralisation does not prove that a signal is independent of all risks or that it will remain neutral after returns move. The factor model, universe, weighting scheme, and constraint tolerances must be reported, and the constrained portfolio should be evaluated separately from the unconstrained result.

        See also

        - :term:`Factor investing`

        - :term:`Market neutral strategy`

        - :term:`Trading universe`

        Research and literature

        - Eugene F. Fama and Kenneth R. French, `Common Risk Factors in the Returns on Stocks and Bonds <https://doi.org/10.1016/0304-405X(93)90023-5>`__, *Journal of Financial Economics* 33(1), 1993.

    Spearman rank correlation

        Spearman rank correlation, also called Spearman's rho, is a non-parametric measure of the monotonic relationship between two variables. It is calculated as the :term:`Pearson correlation` of the variables' ranks rather than of their raw values. Its value ranges from -1 to 1: +1 means the observations have exactly the same ordering, -1 means exactly the reverse ordering, and 0 indicates no monotonic association.

        Unlike ordinary (Pearson) correlation, Spearman rank correlation does not require a linear relationship and is less affected by extreme values. It measures whether one variable generally rises as the other rises, even if the size of each change is not proportional.

        In quantitative finance, it is commonly used to calculate :term:`rank IC`: at a rebalance date, rank the assets by a signal and by their forward returns, then correlate the two sets of ranks. This makes it useful for cross-sectional factor research and machine-learning stock selection, where correctly ordering assets can matter more than predicting exact returns.

        See also

        - :term:`Information coefficient (IC)`

        - :term:`Machine learning`

        - :term:`Backtest`

        Research and literature

        - Charles Spearman, `The Proof and Measurement of Association between Two Things <https://doi.org/10.2307/1412159>`__, *The American Journal of Psychology* 15(1), 1904.

    Machine learning

        Machine learning is a subfield of artificial intelligence (AI) that focuses on the development of algorithms and statistical models that enable computers to learn from and make predictions or decisions based on data, without being explicitly programmed to perform specific tasks.

        In :term:`quantitative finance`, machine learning is used to drive :term:`trading strategies <trading strategy>`:

        - :term:`Algorithmic Trading`: Machine learning algorithms play a crucial role in algorithmic trading systems, where they analyze market data in real-time to identify trading opportunities and execute trades automatically. Reinforcement learning algorithms are particularly suitable for this task as they can learn optimal trading strategies through trial and error.

        - Predictive Modeling: Machine learning algorithms are employed to predict financial market movements, asset prices, trading volumes, and other relevant variables. Techniques such as regression, decision trees, random forests, support vector machines (SVM), and deep learning are commonly utilized for this purpose.

        - Risk Management: Machine learning models are used to assess and manage financial risk by predicting market :term:`volatility`, portfolio losses, and other risk factors.
          Risk management can be tied to :term:`position sizing`.

        - :term:`Portfolio construction`: Machine learning algorithms aid in constructing optimized investment portfolios by analyzing historical market data, asset correlations, and investor preferences. Portfolio optimization models aim to maximize returns while minimizing risk or achieving specific investment objectives.

        - :term:`High-Frequency Trading`: Machine learning techniques are applied in high-frequency trading strategies, where trades are executed within milliseconds to exploit fleeting market inefficiencies. These algorithms leverage advanced statistical models and data analysis techniques to identify profitable trading opportunities in high-speed trading environments.

        - :term:`Sentiment analysis`: Machine learning models analyse news articles, social media feeds, and other textual data sources to gauge :term:`market sentiment` and investor opinions. This helps traders and investors assess the impact of public sentiment on financial markets.

        See also

        - :term:`Statistical modeling`

        - :term:`Supervised learning`

        - :term:`Unsupervised learning`

        - :term:`Backtest`

        - :term:`Trading strategy`

        - :term:`Portfolio construction`

        - :term:`Position sizing`

        - :term:`Grid search`

        - :term:`Benchmark`

        - :term:`Volatility`

        - :term:`Algorithmic trading`

        - :term:`High-frequency trading`

    Trade frequency

        In :term:`trading strategies <trading strategy>`, a trade frequency is a metric telling how often the strategy makes a trade.

        - High frequency strategies can make several trades per minute

        - Mid frequency, intra day and breakout strategies can make several trades per day

        - Low frequency, more macroeconomics strategies, can make some trades per year

        - :term:`Buy and hold` strategy makes only two trades: enter the position and then sell it later

        The trading frequency does not need to be constant. The strategy can take more positions
        and trade differently in different :term:`market regimes <market regime>`, like bull and bear markets,
        depending on the :term:`volatility` of the underlying market.

        The higher the trading frequency is, more trading fees will occur. Strategies that make
        trades too often might not be profitable on high-free trading venues like some :term:`decentralised exchanges <decentralised exchange>`
        like :term:`Uniswap v2-compatibles <uniswap>`.

        Trades do not necessarily mean opening and closing the whole position: trades can also occur
        to adjust the :term:`position sizing` and risk mitigation measurements.

        See also

        - :term:`Trading strategy`

        - :term:`Backtest`

        - :term:`Buy and hold`

        - :term:`Portfolio`

        - :term:`Market regime`

        - :term:`Volatility`

    Cash and carry

        In :term:`quantitative finance`, a "cash and carry trade" refers to a strategy where an investor simultaneously buys an asset and sells (or "carries") a related derivative contract. This :term:`trading strategy` is typically employed when the asset is expected to appreciate in value over time, and the investor seeks to profit from the price difference between the asset and its derivative.

        This trade can also be known as a :term:`carry trade`, :term:`spot-forward basis` trade, or basis trade.

        Cash and carry trades are commonly used in markets where futures or forward contracts are actively traded and where there are opportunities for arbitrage or speculation based on expected price movements.

        In cryptocurrency markets, the most popular carry trade is to hold spot cryptocurrency (Bitcoin, Ether), against the similar sized short perpetual contract, creating a :term:`delta neutral` position. :term:`Ethena` popularised this strategy by creating a USD stablecoin out of this. Because in perpetual markets, short pays longs, longs pays short, a in a :term:`bull market`, Ethena trade earns interest on its open short position from traders that have the opposite long position open. Ethena also earns additional yield in the staking rewards of its staked :term:`Ether`.

        Read more

        - `Perpetual futures explained by Patrick McKenzie <https://www.bitsaboutmoney.com/archive/perpetual-futures-explained/>`__

        Vaults using this strategy: `carry trade <https://tradingstrategy.ai/vaults/strategies/carry-trade>`__ and `funding rate arbitrage <https://tradingstrategy.ai/vaults/strategies/funding-rate-arbitrage>`__ vaults.

        See also

        - :term:`Perpetual future`

        - :term:`Funding rate`

        - :term:`Open interest`

        - :term:`Trading strategy`

        - :term:`Market neutral strategy`

        - :term:`Delta neutral`

        - :term:`Volatility`

        - :term:`Buy and hold`

        - :term:`Best trading strategy`

        - :term:`Ethena`

        - :term:`Ether`

        - :term:`Short volatility`

    Carry trade

        See :term:`cash and carry`.

    Spot-forward basis

        See :term:`cash and carry`.

    Ether

        Ether, or ETH, is the second most popular cryptocurrency in the world.

        Ether is the native :term:`gas fee` token of Ethereum blockchain and its various layer two chains.

        Ethereum is a proof-of-stake blockchain. Staked ether earns around ~4% annual yield.

        See also

        - :term:`Gas fee`

        - :term:`EVM`

        - :term:`Decentralised finance`

        - :term:`Trading strategy`

        - :term:`Buy and hold`

        - :term:`Erigon`

    Ethena

        Ethena is a :term:`decentralised finance` :term:`protocol` which popularised :term:`cash and carry` trade.

        In cryptocurrency markets, the most popular carry trade is to hold spot cryptocurrency (Bitcoin, Ether), against the similar sized short perpetual contract, creating a :term:`delta neutral` position. :term:`Ethena` popularised this strategy by creating a USD stablecoin out of this. Because in perpetual markets, short pays longs, longs pays short, a in a :term:`bull market`, Ethena trade earns interest on its open short position from traders that have the opposite long position open. Ethena also earns additional yield in the staking rewards of its staked :term:`Ether`.

        See also

        - :term:`Perpetual future`

        - :term:`Decentralised finance`

        - :term:`Protocol`

        - :term:`Cash and carry`

        - :term:`Delta neutral`

        - :term:`Trading strategy`

        - :term:`Real yield`

    Real yield

        In :term:`decentralised finance`, real yield means true profit earned by :term:`protocol`.
        Real yield is sustainable, and usually comes from trade fees or profits: there is user demand for the service and users are willing to pay for it.

        The opposite of real yield is subsidised profit, which is paid from the protocol treasury or with minted new token ("printing tokens").
        The most infamous case of non-real yield was Terra's Anchor protocol that promised "guaranteed 20% :term:`Annual Percentage Yield (APY)`".
        The yield was funded from Terra's treasury and then the treasury and token value collapsed, it took Anchor depositors with it.

        See also

        - :term:`Decentralised finance`

        - :term:`Protocol`

        - :term:`Trading strategy`

        - :term:`Mercenary capital`

        - :term:`Annual Percentage Yield (APY)`

    Composability

        Composability in :term:`decentralised finance` refers to the ability of different financial :term:`protocols <protocol>` or applications to seamlessly interact and interoperate with each other. In the context of DeFi, financial primitives such as lending, borrowing, trading, and yield farming are often implemented as separate protocols or smart contracts. Composability allows these protocols to be combined or "composed" in various ways to create more complex and sophisticated financial services.

        Here are some key aspects of composability in DeFi:

        - **Interoperability**: DeFi protocols are designed to be interoperable, meaning they can communicate and interact with each other without friction. This allows developers to combine different protocols to create new financial products and services.

        - **Building Blocks**: DeFi protocols are often modular, meaning they can be used as building blocks to construct more complex applications. For example, a lending protocol can be combined with an automated market maker (AMM) to create a decentralized exchange with lending functionality.

        - **Composable Assets**: Composability extends beyond protocols to the assets themselves. Many DeFi tokens and assets are designed to be composable, meaning they can be used as collateral, traded, or otherwise interacted with across different protocols.

        - **Permissionless Innovation**: Composability enables permissionless innovation, allowing developers to experiment and build new financial products without needing approval from centralized authorities. This has led to a rapid pace of innovation in the DeFi space.

        See also:

        - :term:`Decentralised finance`

        - :term:`Protocol`

        - :term:`Trading strategy`

    Average Directional Index (ADX)

        In :term:`quantitative finance`, ADX stands for Average Directional Index. It's a technical analysis indicator used in algorithmic trading to measure the strength and direction of a trend. Developed by J. Welles Wilder, Jr., the ADX is non-directional, meaning it does not indicate whether the price is trending up or down, but rather the strength of the trend regardless of direction.

        ADX is calculated based on the spread between two directional movement indicators, typically the positive directional movement indicator (+DI) and the negative directional movement indicator (-DI). These indicators are derived from price movement over a specified period. The ADX value ranges from 0 to 100, with higher values indicating a stronger trend.

        In algorithmic trading, ADX can be used in various ways, such as:

        - **Trend Confirmation**: Traders may use ADX to confirm the presence of a trend before entering a trade. A high ADX value suggests a strong trend, while a low value indicates a weak or sideways market.

        - **Trend Strength**: ADX values can help traders assess the strength of a trend. A rising ADX suggests strengthening momentum, while a falling ADX may indicate a weakening trend.

        - **Trend Reversals**: Changes in the direction of the ADX line can signal potential trend reversals. For example, if the ADX has been rising but starts to decline, it may indicate that the current trend is losing strength.

        - **Filtering Trades**: Some algorithmic trading strategies use ADX as a filter to avoid trading in choppy or range-bound markets. They may only take trades when the ADX is above a certain threshold, indicating a trending market.

        Overall, ADX is a versatile tool in algorithmic trading that helps traders assess the strength and direction of trends, allowing for more informed trading decisions.

        See also:

        - :term:`Technical indicator`

        - :term:`Trading Strategy`

        - :term:`OHLCV`

        - :term:`Average True Range (ATR)`

    Average True Range (ATR)

        In :term:`quantitative finance`, ATR stands for Average True Range. It's another popular :term:`technical indicator` used in algorithmic trading to measure volatility in the market. Developed by J. Welles Wilder, Jr., ATR is calculated based on the true range of price movement over a specified period.

        The true range is the greatest of the following:

        - The difference between the current high and the current low.
        - The difference between the previous close and the current high.
        - The difference between the previous close and the current low.

        ATR is then calculated as the average of these true ranges over the specified period, typically 14 periods.

        In algorithmic trading, ATR has several applications:

        - :term:`Volatility` Measurement: ATR provides a measure of market volatility. Higher ATR values indicate higher volatility, while lower values suggest lower volatility.

        - Setting :term:`stop loss` and :term:`Take Profit` levels: Traders can use ATR to set dynamic stop loss and take profit levels based on the current volatility of the market. For example, they may set stop losses a certain number of ATR units away from the entry price to account for market fluctuations.

        - :term:`Position sizing`: ATR can be used to adjust position sizes based on market volatility. In highly volatile markets, traders may reduce their position sizes to manage risk, while in low volatility markets, they may increase position sizes to take advantage of potential larger moves.

        - Filtering Trades: Some trading strategies use ATR as a filter to only take trades when volatility is above or below a certain threshold. This helps traders avoid entering trades in excessively volatile or quiet market conditions.

        See also:

        - :term:`Technical indicator`

        - :term:`Trading Strategy`

        - :term:`OHLCV`

        - :term:`Average Directional Index (ADX)`

        - :term:`Volatility`

        - :term:`Stop loss`

        - :term:`Position sizing`

    Money Flow Index (MFI)

        The Money Flow Index (MFI) is a :term:`technical indicator` used in :term:`quantitative finance` and trading to measure the strength and direction of money flowing in and out of a security over a specific period, typically 14 periods. It combines both price and volume data to provide insight into the buying and selling pressure within a security.

        Traders use the Money Flow Index to identify overbought or oversold conditions in an asset, divergence between price and money flow, and potential :term:`trend` reversals.

        The calculation of the Money Flow Index involves several steps:

        - **Typical Price (TP)**: This is the average of the high, low, and closing prices for each period. It's calculated as (High + Low + Close) / 3.
        - **Money Flow (MF)**: This is the product of the Typical Price and the volume traded for each period. If the Typical Price is higher than the previous period's Typical Price, it's considered positive money flow, and if it's lower, it's considered negative money flow.
        - **Money Flow Ratio (MFR)**: This is the ratio of positive money flow to negative money flow over a specific period (usually 14 periods). It's calculated as (14-period Positive Money Flow) / (14-period Negative Money Flow).
        - **Money Flow Index (MFI)**: Finally, the Money Flow Index is calculated using the formula 100 - (100 / (1 + MFR)). It ranges from 0 to 100. A high MFI value suggests that the security is overbought, indicating a potential reversal, while a low MFI value suggests that the security is oversold, indicating a potential buying opportunity.

        See also

        - :term:`Technical indicator`

        - :term:`Trading Strategy`

        - :term:`Trend`

        - :term:`Mean reversion`

        - :term:`OHLCV`

        - :term:`Average Directional Index (ADX)`

    Maximum Adverse Excursion (MAE)

        MAE measures the largest loss suffered by a trade while it is open.

        MAE analysis is one of the keys to understanding how your :term:`trading strategy` works.
        Trades with a high MAE tend to revert, and many times these trades ended in a small loss or even in profit.
        This is typical with too tight :term:`stop loss`.

        `More on how to understand MAE <https://www.linkedin.com/pulse/trading-myth-always-use-stop-loss-pavel-k%2525C3%2525BD%2525C4%25258Dek-e0dhe/?trackingId=4VUiOfrGp3EzTZvOIBKPag%3D%3D>`__.

        See also

        - :term:`Trading Strategy`

        - :term:`Stop loss`

    Stochastic oscillator

        The Stochastic Oscillator is a widely used :term:`technical indicator` tool in :term:`quantitative finance` that helps traders assess the :term:`momentum` of an asset's price movement. The primary function of the stochastic oscillator is to determine the position of the current closing price relative to the price range (i.e., the high-low range) over a specified period. This oscillator is particularly effective in identifying potential reversal points, overbought and oversold conditions, and confirming trends.

        See also

        - :term:`Trading Strategy`

        - :term:`Technical indicator`-based strategies

        - :term:`Stochastic RSI indicator`

    Stochastic RSI indicator

        Stochastic RSI (StochRSI) is a :term:`technical indicator` used in :term:`quantitative finance`, combining the concepts of the :term:`Stochastic oscillator` and the Relative Strength Index (RSI). It is primarily used to identify overbought and oversold conditions in a market, as well as potential price reversals. The Stochastic RSI is more sensitive and responsive than the traditional RSI, making it popular among traders looking for early signals.

        Key Components:

        - :term:`Relative Strength Index (RSI)`: RSI is a momentum oscillator that measures the speed and change of price movements. It ranges from 0 to 100, typically with thresholds at 70 (overbought) and 30 (oversold).

        - :term:`Stochastic Oscillator`: The Stochastic Oscillator measures the level of the close relative to the range of highs and lows over a certain period. It also ranges from 0 to 100, with common thresholds at 80 (overbought) and 20 (oversold).

        Examples:

        - Buy Signal: When StochRSI moves above 20, indicating the asset might be transitioning out of oversold territory.
        - Sell Signal: When StochRSI moves below 80, indicating the asset might be moving out of overbought territory.

        See also:

        - :term:`Trading Strategy`

        - :term:`Technical indicator`-based strategies

        - :term:`Stochastic RSI indicator`

        - :term:`Relative strength index (RSI)`

    Continuous trading

        A continuous trading strategy, often referred to as a continuous execution strategy, is an approach to trading that involves making ongoing trades throughout the trading day or over extended periods, rather than executing trades at specific, predetermined times. Here are the key aspects:

        - Ongoing execution: Trading positiosn are rebalanced at     frequent intervals, often using automated systems.
        - Algorithmic implementation: These strategies typically rely on computer algorithms to analyze market data and execute trades based on predefined rules.
        - Adaptability: The strategy continuously adjusts to market conditions, aiming to take advantage of small price movements or market inefficiencies.
        - Volume management: Often used to execute large orders by breaking them into smaller pieces to minimize market impact.
        - Risk management: Continuous monitoring and adjustment of positions to manage risk exposure.

        The opposite of continuous trading is :term:`discrete trading`.

        Continuous trading strategies are commonly used by institutional investors, high-frequency traders, and some advanced individual traders. They require sophisticated technology and often aim to profit from small but frequent opportunities in the market.

        Continuous trading and :term:`portfolio construction` are related:

        - Dynamic rebalancing: Continuous trading allows for ongoing portfolio adjustments, helping maintain desired asset allocations as market conditions change.
        - Risk management: It enables real-time monitoring and adjustment of portfolio risk exposures.
        - Implementation of complex strategies: It facilitates the execution of more sophisticated portfolio strategies that require frequent adjustments.
        - Liquidity management: Continuous trading can help manage portfolio liquidity by spreading trades over time, especially for large positions.

        See also:

        - :term:`Discrete trading`

        - :term:`Trading Strategy`

        - :term:`Portfolio construction`

        - :term:`Technical indicator`-based strategies

    Discrete trading

        In discrete trading, a :term:`trading strategy` shifts between positions in discrete, usually large and complete, steps.

        Here are the key characteristics of discrete trading:

        - Scheduled execution: Trades are made at specific, predetermined times rather than continuously throughout the trading day.
        - Less frequent: Trading occurs at intervals, which could be daily, weekly, monthly, or even quarterly.
        - Manual intervention: Often involves more human decision-making and less reliance on automated systems.
        - Batch processing: Orders are often grouped and executed together at set times.
        - Traditional portfolio management: More commonly associated with traditional buy-and-hold strategies or periodic rebalancing approaches.

        Discrete trading is the opposite of :term:`continuous trading`.

        Discrete :term:`algorithmic trading` usually uses :term:`technical indicators <technical indicator>` thresholds
        to enter and exit positions fully.

        See also:

        - :term:`Continuous trading`

        - :term:`Trading Strategy`

        - :term:`Technical indicator`-based strategies

    Market making

        Market making is a crucial function in financial markets that involves providing :term:`liquidity` and facilitating trades.

        - Market makers are firms or individuals who stand ready to buy and sell a particular asset on a regular and continuous basis at publicly quoted prices.
        - Process: They simultaneously provide bid (buy) and ask (sell) prices for a security, profiting from the spread between these prices.
        - Function: Market makers ensure liquidity in the market, reduce price volatility, and enable smoother trading by being willing to trade when other buyers or sellers might not be immediately available.

        Market makers are especially important in less liquid markets or for less frequently traded securities. They take on inventory risk by holding positions in securities, which allows other market participants to trade more easily and efficiently.

        In :term:`decentralised finance`, a specific form of market making is used, called :term:`liquidity provision`.
        :term:`AMM` (Automated market maker) is a specific type of :term:`decentralised exchange` where liquidity
        providers do not need to adjust their positions to react the market situation, but the price of an asset
        is determined by :term:`bonding curve`.

        Market makers often do not want to take inventory risk and try to stay :term:`delta neutral` when
        providing liquidity.

        Vaults using this strategy: `market making <https://tradingstrategy.ai/vaults/strategies/market-making>`__, `orderbook market making <https://tradingstrategy.ai/vaults/strategies/market-making-clob>`__ and `AMM market making <https://tradingstrategy.ai/vaults/strategies/market-making-amm>`__ vaults.

        See also:

        - :term:`AMM` (Automated market making)

        - :term:`Bonding curve`

        - :term:`CLMM` (Concentrated liquidity market making)

        - :term:`Liquidity provision`

        - :term:`Trading Strategy`

        - :term:`GMX`

        - :term:`Delta neutral`

        - :term:`Decentralised exchange`

        - :term:`Liquidity`

        - :term:`Short volatility`

    Credit market

        Credit markets are a key component of the financial system where various forms of debt are traded.
        Credit markets facilitate the buying and selling of debt instruments and loans.

        Typical credit markets include:

        - Bond markets (government and corporate)
        - Loan markets (bank loans, syndicated loans)
        - Money markets (short-term debt instruments)

        Credit markets participants contain:

        - Borrowers (governments, corporations, individuals, traders)
        - Lenders (banks, institutional investors, individual investors)
        - Intermediaries (brokers, dealers)

        Credit markets provide financial market functionality like:

        - Provide capital to borrowers
        - Offer investment opportunities for lenders
        - Determine interest rates based on supply and demand
        - Facilitate risk transfer
        - Offer :term:`leverage` for traders
        - Allow to hedge trading positions to make :term:`delta neutral` :term:`trading strategies <trading strategy>`,
          often needed for :term:`market making` and providing deeper :term:`liquidity`

        In :term:`decentralised finance`, :term:`lending protocols <lending protocol>` take some of the role
        of credit markets.

        See also:

        - :term:`Lending protocol`

        - :term:`Aave`

        - :term:`Leverage`

        - :term:`Shorting`

        - :term:`Longing`

        - :term:`Market making`

        - :term:`Delta neutral`

        - :term:`Liquidity`

    Reinforced learning

        Reinforcement learning is a type of :term:`machine learning` where an agent learns to make decisions by interacting with an environment.
        The agent receives feedback in the form of rewards or penalties for its actions, allowing it to improve its decision-making over time. This approach enables the agent to learn optimal strategies for achieving goals in complex, dynamic environments without explicit programming of every possible scenario.

        Reinforced learning is used in :term:`algorithmic trading` to predict the success of trades and train a model that can automatically trade.

        A popular tool to use reinforced learning for trading strategies is :term:`FinRL`.

        `Learn more about AI trading in Trading Strategy learning resources <https://tradingstrategy.ai/docs/learn/ai-and-machine-learning.html>`__.

        See also:

        - :term:`Machine learning`

        - :term:`Trading strategy`

        - :term:`Algorithmic trading`

    FinRL

        FinRL is a popular :term:`Python`-based ramework for :term:`algorithmic trading` using :term:`reinforced learning`.

        See also:

        - :term:`Reinforced learning`

        - :term:`Trading strategy`

    Loss-Versus-Rebalancing (LVR)

        In :term:`decentralised finance`, loan-versus-rebalancing refers to form of arbitrage that occurs whenever an :term:`AMM` :term:`decentralised exchange` has an outdated (stale) price in comparison to some other trading venue.

        For :term:`liquidity providers <liquidity provider>` (LP) this can be seen as toxic order flow, which eats their profits.

        Arbitrageurs exploit this difference by trading from the :term:`AMM`, like :term:`Uniswap`, to the more liquid exchange (usually a centralized exchange like Binance), correcting the arbitrage and extracting value from LPs in the process.

        In the worst case, centralised exchanges can themselves exploit this difference,
        if they have a priviledged access to their own order book and :term:`MEV`.

        See:

        - `CowSwap on LVR <https://cow.fi/learn/what-is-loss-versus-rebalancing-lvr>`__

        - Original research from the Columbia University: `Automated Market Making and Loss-Versus-Rebalancing <https://arxiv.org/abs/2208.06046>`__

        It is not possible to get rid of LVR completely, but it can be mitigated e.g. with

        - Shorter block times: arbitrage difference cannot grow that big

        - Price oracles: By fetching the price from a centralised exchange,
          it is not possible to have a price difference

        - Batch auctions: Instead of clearing market taker traders right away,
          short very high frequency auctions where multiple orders are matches and batches
          together, like CowSwap does

        See also:

        - :term:`Decentralised exchange`

        - :term:`AMM`

        - :term:`Liquidity provider`

        - :term:`Decentralised finance`

        - :term:`MEV`

        - :term:`Uniswap`

        - :term:`Short volatility`

    Delta hedged

        Delta hedging is a technique used in :term:`quantitative finance` to manage risk associated with options trading.

        The most popular way to delta hedge in cryptocurrency markets is :term:`perpetual futures <perpetual future>`:
        buy spot, short perpetuals. This is :term:`cash and carry`-style trade is popularised by :term:`Ethena`.

        An example:

        - *Hedging with Spot or Opposite Futures*: To delta hedge, traders can use either the underlying cryptocurrency (spot market) or an opposite position in the same perpetual futures contract. For example, if you have a long perpetual futures position with a delta of 0.8, you can hedge by:
        - *Selling 0.8 units of the underlying cryptocurrency*: This reduces your overall exposure to price increases in the cryptocurrency.
        - *Opening a short perpetual futures position with a delta of 0.8*: This creates an offsetting position that profits if the price goes down, counteracting potential losses in your long position.

        If the price moves too fast, delta hedging might not be enough, but you need be :term:`gamma hedged`.

        Vaults using this approach: `delta neutral vaults <https://tradingstrategy.ai/vaults/strategies/delta-neutral>`__.

        See

        - :term:`Gamma hedged`

        - :term:`Market neutral <Market neutral strategy>`

        - :term:`Cash and carry`

        - :term:`Perpetual future`

        - :term:`Delta neutral`

        - :term:`Market making`

        - :term:`Lending protocol`

        - :term:`Demeter`

        - :term:`Ethena`

        - :term:`Long volatility`

    Gamma hedged

        Gamma hedging in :term:`quantitative finance` is a more advanced risk management technique used in options trading to mitigate the risk associated with changes in delta. It's essentially hedging the change in the hedge itself.

        Gamma measures the rate of change of delta for every one-point move in the underlying asset's price.

        In simpler terms, it tells you how much the delta of an option is expected to change as the price of the underlying cryptocurrency moves. A high gamma means the delta is very sensitive to price changes, requiring more frequent adjustments to your delta hedge.

        Benefits of gamma hedging include:

        - *Reduce Gamma Risk*: :term:`Delta hedging <delta hedged>` only neutralizes the first-order risk (delta). Gamma hedging aims to reduce the second-order risk, which is the risk that delta changes significantly, making your initial delta hedge less effective.
        - *Maintain Delta-Neutral Position*: Gamma hedging helps maintain a delta-neutral position, especially in volatile markets where prices can move rapidly.
        - *Improve Hedging Accuracy*: By accounting for changes in delta, gamma hedging provides a more precise and dynamic hedge.

        How build gamma hedged position:

        - *Options with Opposite Gamma*: To gamma hedge, traders typically use options with opposite gamma to their existing position. For example, if you have a long call option with positive gamma, you might buy a short call option with negative gamma to offset it.
        - *Adjusting the Underlying*: In some cases, gamma hedging can also involve adjusting the position in the underlying cryptocurrency to counteract the gamma risk.

        See

        - :term:`Delta hedged`

        - :term:`Market neutral <Market neutral strategy>`

        - :term:`Cash and carry`

        - :term:`Perpetual future`

        - :term:`Delta neutral`

        - :term:`Market making`

        - :term:`Lending protocol`

        - :term:`Demeter`

        - :term:`Short volatility`

        - :term:`Long volatility`

    Perpetual future

        Perpetual futures contracts, also known as *perps*, in :term:`quantitative finance` are a special type of derivative that allow traders to speculate on the price of a cryptocurrency without an expiration date.  Think of them like a continuous futures contract.

        Perpetual futures are very popular in cryptocurrency trading, but unknown in traditional finance. They were popularised by BitMEX exchange.

        Here's a breakdown of their key features:

        - *No Expiration*: Unlike traditional futures contracts that have a set expiry date, perpetual futures can be held indefinitely. This eliminates the need to "roll over" contracts as they approach expiration.
        - *Funding Rate*: To keep the price of the perpetual futures contract in line with the underlying cryptocurrency's spot price, a funding rate mechanism is used. This periodic payment system incentivizes traders to keep the futures price close to the spot price.
        - :term:`Leverage`: Perpetual futures contracts often offer high leverage, allowing traders to control a larger position with a smaller amount of capital. This can amplify potential profits but also increases the risk of losses.
        - *Long or Short*: Traders can go long (betting on price increase) or short (betting on price decrease), providing flexibility in different market conditions.

        How

        - *Trading*: Perpetual futures are traded on cryptocurrency exchanges, similar to spot trading.
        - *Funding Rate*: The funding rate is periodically paid between long and short position holders. If the funding rate is positive, long position holders pay short position holders, and vice versa. This mechanism helps to anchor the perpetual futures price to the spot price.
        - *Profit and Loss*: Profit or loss is realized based on the difference between the entry price and exit price of the contract, multiplied by the contract size and leverage.

        In :term:`decentralised finance`, you do not need perps to get leverage. Instead, you can build leveraged positions on the top of :term:`lending protocols <lending protocol>`.

        See

        - :term:`Cash and carry`

        - :term:`Leverage`

        - :term:`Shorting`

        - :term:`Longing`

        - :term:`Lending protocol`

        - :term:`Funding rate`

        - :term:`Open interest`

        - :term:`GMX`

        - :term:`Hyperliquid`

        - :term:`Decentralised finance`

    Demeter

        Demeter is a :term:`liquidity provision` :term:`backtest` framework for :term:`Uniswap`, :term:`Aave`
        and other :term:`decentralised finance` protocols.

        Demeter allows you to simulate :term:`high-frequency trading` :term:`market making` using :term:`Python` code.

        Demeter is good for backtesting

        - :term:`CLMM` strategies

        - :term:`Delta hedged` strategies (e.g. with Aave)

        - :term:`Gamma hedged` strategies (e.g. with decentralised options market places like Aevo or Derive)

        Examples of Demeter strategies are available in `Trading Strategy's Getting started <https://github.com/tradingstrategy-ai/getting-started>`__ repository.

        See

        - `Demeter website <https://github.com/zelos-alpha/demeter/>`__ by Zelos Alpha

        - :term:`Liquidity provision`

        - :term:`Backtest`

        - :term:`Market making`

        - :term:`High-frequency trading`

        - :term:`Uniswap`

        - :term:`Aave`

        - :term:`Decentralised finance`

        - :term:`Python`

        - :term:`CLMM`

        - :term:`Delta hedged`

        - :term:`Gamma hedged`

    Lagoon

        `Lagoon Finance <https://lagoon.finance/>`__ is a :term:`vault` :term:`protocol` for :term:`EVM` blockchains.

        Lagoon provides vaults where users can invest to portfolios and strategies run by asset managers in
        :term:`DeFi` ecosystem.

        Lagoon uses - `EIP-7540 Asynchronous Tokenized Vaults <https://eips.ethereum.org/EIPS/eip-7540>`__
        standard for their vaults.

        See

        - `Lagoon Finance website <https://lagoon.finance/>`__

        - :term:`Vault`

        - :term:`Protocol`

        - :term:`EVM`

        - :term:`ERC-7540`

        - :term:`ERC-4626`

        - :term:`HyperEVM`

        - :term:`Hyperliquid`

    ERC-7540

        ERC-7540 is :term:`EVM` vault standard. In 7540, deposits and redemptions are not instantly processed
        in the same transaction, but queue for the later processing.

        ERC-7540 is an Ethereum Improvement Proposal (EIP) that extends the ERC-4626 tokenized vault standard by introducing support for asynchronous deposit and redemption processes. The ERC-4626 standard defines a framework for yield-bearing vaults—smart contracts that manage assets and provide rewards to token depositors—but it is limited to atomic (immediate) deposits and redemptions up to a certain threshold, beyond which no further actions can be processed. ERC-7540 addresses this limitation by enabling asynchronous workflows, allowing users to request deposits or redemptions and track their status over time, rather than requiring instant execution.

        Key features of ERC-7540 include:

        * Asynchronous Requests: New methods are added to initiate deposit or redemption requests, with the ability to monitor their progress (e.g., pending or claimable status).
        * Compatibility with ERC-4626: It builds on the existing standard, using ERC-4626’s deposit, mint, withdraw, and redeem functions to execute requests once they are claimable, while overriding certain behaviors for asynchronous flows.
        * Flexibility: Implementations can choose to support asynchronous deposits, redemptions, or both, depending on the use case.
        * Enhanced Composability: By supporting delayed or asynchronous actions, it improves the usability of yield-bearing tokens in decentralized finance (DeFi), especially for systems requiring time-dependent operations.

        This proposal is particularly beneficial for protocols involving real-world assets (:term:`RWAs <RWA>`), cross-chain lending, and liquid staking, where immediate processing may not always be feasible. Introduced in October 2023, ERC-7540 aims to enhance Ethereum’s functionality and scalability, making it more adaptable to complex financial applications.

        More info

         - `EIP-7540 Asynchronous Tokenized Vaults <https://eips.ethereum.org/EIPS/eip-7540>`__

        See also

        - :term:`Vault`

        - :term:`Protocol`

        - :term:`EVM`

        - :term:`Lagoon`

        - :term:`ERC-4626`

    ERC-4626

        ERC-4626 is an Ethereum smart contract standard that defines a uniform interface for tokenized :term:`vaults <vault>` in :term:`decentralised finance`. Introduced as an Ethereum Improvement Proposal, it standardizes how yield-bearing vaults interact with underlying assets, creating consistency across different DeFi protocols.

        ERC-4626 is :term:`self-custodial` and offers :term:`onchain` :term:`trading strategies <trading strategy>`.

        The standard enables:

        * **Vault aggregators** to easily integrate multiple yield sources
        * **Portfolio management tools** to track vault positions uniformly
        * **Cross-protocol strategies** that move assets between different vaults
        * **Automated yield optimization** across various platforms

        Common ERC-4626 vault applications:

        * **Yield farming vaults** that deploy assets across multiple protocols
        * **Lending optimisation** representing deposits in money markets
        * **Liquidity provision** for automated market makers
        * **Strategy vaults** implementing complex DeFi trading strategies

        ERC-4626 cannot be applied for all strategies, as it need syncrhonous withdrawals and this is not possible
        for all trading. There exist :term:`ERC-7540` extension for these applications, and this extension
        is implemented e.g. bt :term:`Lagoon` :term:`protocol`.

        More info

        - `EIP-4626 Tokenized Vault Standard on Ethereum.org <https://ethereum.org/en/developers/docs/standards/tokens/erc-4626/>`__

        See also

        - :term:`Vault`

        - :term:`Decentralised finance`

        - :term:`Protocol`

        - :term:`EVM`

        - :term:`ERC-7540`

    Continuous signal

        In :term:`algorithmic trading`, a *continuous signal* is a :term:`trading signal`, which refers to a type of trading signal that provides ongoing, real-time, or frequently updated information about market conditions or asset behavior, as opposed to discrete signals that occur at specific intervals or events. These signals are typically derived from mathematical models, technical indicators, or data analysis and are used to inform automated trading decisions.

        A continuous signal could represent a value that changes smoothly over time, such as a moving average, a volatility measure, or a trend strength indicator. For example, a trading algorithm might use a continuous signal like the difference between two exponential moving averages (:term:`EMAs <EMA>`) to determine whether to buy, sell, or hold a position. As market data (e.g., price, volume) updates in real time, the signal adjusts accordingly, allowing the algorithm to react dynamically to market movements.

        The advantage of continuous signals in algorithmic trading is their ability to provide a constant stream of insights, enabling systems to adapt quickly to changing conditions without waiting for predefined triggers or time-based events. They are often used in high-frequency trading (HFT) or strategies that require precise timing and responsiveness.

        See also

        - :term:`Trading signal`

        - :term:`Binary signal`

        - :term:`Algorithmic trading`

        - :term:`Trading strategy`

        - :term:`Trading strategy`

        - :term:`EMA`

    Binary signal

        In :term:`algorithmic trading`, a binary signal is a type of :term:`trading signal` that provides a simple, discrete output with only two possible states—typically represented as 0 or 1, yes or no, or buy or sell. Unlike continuous signals, which vary smoothly over time and offer a range of values, binary signals are straightforward and event-driven, indicating a clear action or condition based on predefined criteria.

        For example, a binary signal might be generated when a specific threshold is crossed, such as:

        - 1 (Buy) if the price of an asset rises above its 50-day moving average, and 0 (Sell or Hold) if it falls below.
        - 1 (Enter Trade) if a momentum indicator exceeds a certain value, and 0 (Exit or Do Nothing) if it doesn’t.

        These signals are often derived from technical indicators, market data, or rules-based logic in the :term:`trading algorithm`. Their simplicity makes them especially useful for automated systems that need clear, unambiguous instructions to execute trades without hesitation.

        In practice, binary signals are common in strategies like :term:`trend-following` or breakout systems, where the algorithm needs to act decisively on specific market events. However, their limitation is that they don’t convey nuance or magnitude—only the presence or absence of a condition.

        See also

        - :term:`Trading signal`

        - :term:`Continuous signal`

        - :term:`Algorithmic trading`

        - :term:`Trading strategy`

        - :term:`Trading strategy`

        - :term:`Trend-following`

    Discrete signal

        Discrete signal is the same as :term:`binary signal` in :term:`algorithmic trading`.

        See :term:`Binary signal`.

    Volatility-Based Position Sizing

        Volatility-Based Position Sizing (VBPS) in :term:`quantitative finance` is a risk management technique used to determine the size of a trading position based on the :term:`volatility` of the asset being traded. The core idea is to adjust the position size inversely to the level of volatility: when volatility is high, the position size is reduced to limit risk exposure, and when volatility is low, the position size can be increased to take advantage of potentially more stable conditions. This approach aims to normalize risk across trades and maintain consistent risk exposure regardless of market conditions.

        VBPS typically uses a measure of volatility—such as historical volatility, implied volatility, or the Average True Range (ATR)—to scale the position size. The goal is to ensure that the potential loss (or risk) per trade remains proportional to a predefined risk tolerance, often expressed as a percentage of the trading capital.
        The basic formula for volatility-based position sizing can be expressed as:

        `position size = risk amount / (volatility measure * price)`

        Where:
        - *Risk Amount*: The dollar amount or percentage of capital the trader is willing to risk (e.g., 1% of a $100,000 portfolio = $1,000).
        - *Volatility Measure*: A metric like ATR or standard deviation of price returns, representing the asset’s typical price movement.
        - *Price*: The current price of the asset.

        Example: Suppose a trader has a $100,000 portfolio and is willing to risk 1% ($1,000) per trade. They’re trading a stock priced at $50, and the ATR (a common volatility measure) over the last 14 days is $2, indicating the stock’s typical daily price range.

        `Risk per share = $2 (ATR).`

        `Position size = $1,000 / $2 = 500 shares.`

        So, the trader would buy 500 shares, ensuring the potential loss (based on volatility) aligns with their risk tolerance.

        If the same stock’s ATR increases to $4 due to higher volatility, the position size adjusts:

        `Position size = $1,000 / $4 = 250 shares.`

        This reduces exposure as volatility rises.

        Benefits
        - Risk Consistency: Keeps risk uniform across trades, regardless of an asset’s price or volatility.
        - Adaptability: Automatically adjusts to changing market conditions.
        - Capital Preservation: Helps avoid oversized bets in turbulent markets.

        VBPS is widely used in algorithmic trading and quantitative strategies, such as trend-following systems, mean-reversion models, or futures trading. It’s particularly popular in frameworks like the Kelly Criterion or when trading multiple assets with differing volatility profiles (e.g., forex pairs or commodities).

        See also

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`Volatility`

        - :term:`Exposure`

        - :term:`Stop loss`

    Hyperliquid Provider Vault

        Hyperliquid Provider (HLP) is a :term:`decentralised finance` market making :term:`vault` on :term:`Hyperliquid` :term:`DEX`.

        Hyperliquidity Provider (HLP) is a protocol vault that does :term:`market making` and :term:`liquidations <liquidation>` and receives a portion of trading fees. HLP operates as a native :term:`HyperCore` vault, with deposits and strategy execution managed entirely on :term:`Hyperliquid`’s high-performance trading engine.

        The HLP vault operates as a community-owned :term:`liquidity` pool. Users deposit :term:`USDC` (a stablecoin) into the vault, which then uses those funds to run automated market-making strategies across :term:`Hyperliquid`’s trading pairs. These strategies involve

        - Placing buy and sell orders on the order book to provide liquidity

        - Earning profits from the bid-ask spread, trading fees, and funding rates paid by traders.

        - The vault also handles liquidations, taking over positions from traders who get liquidated and profiting (or losing) based on how those positions are managed.

        The market-making :term:`strategy <trading strategy>` is proprietary and managed by Hyperliquid’s team, who come from a market-making background. While the exact details of the strategy aren’t public, it’s known to involve :term:`high-frequency <high-frequency trading>`, :term:`mean-reverting <mean reversion>` trades that aim to profit from short-term price movements. The vault provides liquidity by acting as a counterparty to trades when needed, but it doesn’t take every trade—other users or external market makers can also fill orders. Historically, HLP has often maintained a net short position, which has been profitable in bull markets when retail traders tend to go long.

        Deposits into the HLP vault have a 4-day lock-up period, meaning you can only withdraw funds 4 days after your most recent deposit. This ensures stability for the vault’s operations. The vault’s performance isn’t guaranteed—profits depend on market conditions and the success of the strategy. Risks include losses from adverse market moves or liquidations that don’t work out in the vault’s favor, as seen in a notable $4 million loss event in March 2025, where a trader exploited liquidation mechanics to offload a large :term:`position`.

        On DyDx, the similar vault is called :term:`MegaVault`.

        See also

        - :term:`Vault`

        - :term:`Market making`

        - :term:`Liquidity`

        - :term:`Market neutral <Market neutral strategy>`

        - :term:`Delta neutral`

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`MegaVault`

        - :term:`AMM`

        - :term:`Decentralised finance`

        - :term:`DEX`

        - :term:`High-frequency trading`

        - :term:`Mean reversion`

        - :term:`Hyperliquid`

        - :term:`HyperEVM`

        - :term:`HyperCore`

    Hyperliquid

        `Hyperliquid <https://hyperliquid.xyz/>`__ is a layer 1 :term:`blockchain` and :term:`perpetual future` :term:`DEX` purpose-built for high-performance onchain trading. Hyperliquid runs its own consensus (HyperBFT) and achieves sub-second block times with throughput exceeding 100,000 orders per second, making it one of the fastest CLOB-based :term:`decentralised exchanges <decentralised exchange>`.

        **Architecture**

        Hyperliquid's architecture is split into two interconnected layers:

        - :term:`HyperCore` — the native high-performance trading engine that processes :term:`order book` matching, :term:`perpetual future` settlement, :term:`funding rate` payments, :term:`liquidations <liquidation>`, and :term:`vault` operations. HyperCore runs on its own optimised consensus and is not :term:`EVM`-based.

        - :term:`HyperEVM` — an :term:`EVM-compatible` execution environment (chain ID 999) that runs alongside HyperCore as part of the same layer 1. HyperEVM enables general-purpose :term:`smart contracts <smart contract>` and :term:`DeFi` applications while interacting with HyperCore through system :term:`precompiles <precompile>` and the :term:`HyperCore Writer` contract.

        The two layers share the same validator set and consensus but maintain separate state and execution models. Assets can be bridged between HyperEVM and HyperCore in seconds through the CoreDepositWallet system contract.

        **Key features**

        - CLOB-based :term:`order book` with on-chain matching — all orders, cancellations, and trades settle on the L1
        - :term:`Perpetual futures <perpetual future>` with up to 50x :term:`leverage` and hourly :term:`funding rate` intervals
        - Native :term:`vault` system where users can deposit :term:`USDC` into strategy vaults managed on HyperCore (see :term:`Hyperliquid Provider Vault`)
        - :term:`Spot market` trading alongside perpetuals
        - No gas fees for HyperCore operations — users pay through the bid-ask spread
        - :term:`HyperEVM` for general-purpose :term:`DeFi` with :term:`Solidity` :term:`smart contracts <smart contract>`

        **Dual-block architecture**

        :term:`HyperEVM` uses a dual-block system: small blocks (~2-3M gas, every ~1 second) for normal transactions and large blocks (30M gas, every ~1 minute) for contract deployments and heavy computation. Addresses must opt into the large block mempool to deploy contracts exceeding the small block gas limit.

        See also

        - :term:`HyperEVM`

        - :term:`HyperCore`

        - :term:`HyperCore Writer`

        - :term:`Hyperliquid Provider Vault`

        - :term:`Perpetual future`

        - :term:`DEX`

        - :term:`Order book`

        - :term:`Funding rate`

        - :term:`EVM`

        - :term:`Vault`

        - :term:`Lagoon`

        - :term:`GRVT`

    HyperEVM

        HyperEVM is the :term:`EVM-compatible` execution environment within the :term:`Hyperliquid` layer 1 :term:`blockchain`. HyperEVM runs as chain ID 999 on mainnet (998 on testnet) and enables general-purpose :term:`Solidity` :term:`smart contracts <smart contract>` and :term:`DeFi` applications alongside Hyperliquid's native :term:`HyperCore` trading engine.

        HyperEVM is not a separate :term:`layer 2` or sidechain — it is an integral part of the Hyperliquid L1, sharing the same validator set and consensus (HyperBFT) as :term:`HyperCore`. This means HyperEVM inherits the security and finality guarantees of the underlying L1 while providing a familiar :term:`EVM` environment for developers.

        **Interaction with HyperCore**

        :term:`Smart contracts <smart contract>` on HyperEVM can interact with HyperCore through two mechanisms:

        - **Precompiles** — read-only system contracts at reserved addresses (e.g., ``0x0802`` for vault equity) that return HyperCore state. Precompile reads within the same block as a :term:`HyperCore Writer` action return stale data from the start of the block.

        - :term:`HyperCore Writer` (``CoreWriter``) — a system contract at ``0x3333...3333`` that queues write actions (vault deposits, token transfers, position management) for asynchronous execution on HyperCore. CoreWriter actions are **not atomic** — an action can succeed on HyperEVM but later fail on HyperCore with no revert propagation.

        **Dual-block architecture**

        HyperEVM produces two types of blocks under a unified block number sequence:

        - *Small blocks* (~2-3M gas limit, every ~1 second) — for normal transactions
        - *Large blocks* (30M gas limit, every ~1 minute) — for contract deployments and heavy computation

        Addresses must opt into the large block mempool via HyperCore's ``evmUserModify`` action to deploy contracts that exceed the small block gas limit.

        **Asset bridging**

        :term:`USDC` can be bridged from HyperEVM to HyperCore spot accounts via the CoreDepositWallet system contract. The bridge is asynchronous — USDC is deducted from the EVM balance immediately, but the HyperCore balance updates in the next block. Smart contract addresses (such as `Safe <https://safe.global/>`__ multisigs) must first be activated on HyperCore before bridge deposits will clear.

        **Vault integration**

        :term:`Lagoon` :term:`ERC-4626` vaults can be deployed on HyperEVM and connected to HyperCore native vaults through the :term:`HyperCore Writer`. A guarded `Safe <https://safe.global/>`__ multisig executes a two-phase deposit flow: first bridging USDC from EVM to HyperCore spot, then moving it through spot-to-perp and into the target vault. Withdrawals reverse the process in a single multicall.

        **RPC endpoints**

        HyperEVM JSON-RPC endpoints can be unreliable. Multiple fallback RPC URLs should be used. HyperEVM extends standard JSON-RPC with custom methods: ``eth_bigBlockGasPrice``, ``eth_usingBigBlocks``, ``eth_getSystemTxsByBlockHash``, and ``eth_getSystemTxsByBlockNumber``.

        See also

        - :term:`Hyperliquid`

        - :term:`HyperCore`

        - :term:`HyperCore Writer`

        - :term:`EVM`

        - :term:`EVM-Compatible`

        - :term:`Smart contract`

        - :term:`Lagoon`

        - :term:`Vault`

        - :term:`USDC`

        - :term:`DeFi`

        - :term:`Solidity`

    HyperCore

        HyperCore is the native high-performance trading engine at the heart of the :term:`Hyperliquid` layer 1 :term:`blockchain`. HyperCore handles :term:`order book` matching, :term:`perpetual future` settlement, :term:`funding rate` payments, :term:`liquidations <liquidation>`, vault operations, and spot trading — all on its own optimised consensus (HyperBFT) rather than the :term:`EVM`.

        HyperCore runs as a logically separate chain (chain ID 9999) from :term:`HyperEVM` (chain ID 999), but both share the same validator set and consensus. HyperCore processes over 100,000 orders per second with sub-second finality, achieving centralised-exchange-grade performance while remaining fully onchain.

        **How HyperCore differs from EVM chains**

        HyperCore is **not** an :term:`EVM` environment. It does not execute :term:`Solidity` :term:`smart contracts <smart contract>` or use gas-based transaction pricing. Instead, users interact with HyperCore through:

        - The Hyperliquid exchange API (REST/WebSocket) for placing orders, managing positions, and querying state
        - :term:`HyperEVM` :term:`smart contracts <smart contract>` that write to HyperCore via the :term:`HyperCore Writer` system contract
        - Precompile reads on :term:`HyperEVM` that expose HyperCore state (vault equity, clearinghouse state, etc.)

        **Asynchronous execution model**

        Write actions sent from :term:`HyperEVM` to HyperCore through the :term:`HyperCore Writer` are **not atomic**. When ``sendRawAction()`` succeeds on HyperEVM, it only means the action was queued. HyperCore validators process queued actions with a few seconds' delay. An action can succeed on EVM but later fail on HyperCore, with no revert propagation back to EVM.

        This asynchronous model means:

        - Deposits can partially fail (USDC bridged but vault deposit rejected)
        - Precompile reads in the same block as a write action return stale data
        - Funds may briefly "disappear" from both EVM and HyperCore balances during bridging

        **Native vaults**

        HyperCore supports native vaults where users can deposit :term:`USDC` to participate in automated :term:`trading strategies <trading strategy>`. The :term:`Hyperliquid Provider Vault` (HLP) is the protocol's flagship vault for :term:`market making` and :term:`liquidations <liquidation>`. User-created vaults have a 1-day lock-up period; protocol vaults (HLP) have a 4-day lock-up. Vault deposits require a minimum of 5 USDC.

        **Account activation**

        Smart contract addresses (such as `Safe <https://safe.global/>`__ multisigs on :term:`HyperEVM`) must be explicitly activated on HyperCore before bridged USDC deposits will clear. Activation uses ``CoreDepositWallet.depositFor()`` and incurs a ~1 USDC account creation fee. Without activation, deposited USDC gets permanently stuck in EVM escrow.

        See also

        - :term:`Hyperliquid`

        - :term:`HyperEVM`

        - :term:`HyperCore Writer`

        - :term:`Hyperliquid Provider Vault`

        - :term:`Order book`

        - :term:`Perpetual future`

        - :term:`Funding rate`

        - :term:`Liquidation`

        - :term:`Vault`

        - :term:`USDC`

    HyperCore Writer

        HyperCore Writer, also known as ``CoreWriter``, is a system :term:`smart contract` on :term:`HyperEVM` at the fixed address ``0x3333333333333333333333333333333333333333``. It is the sole mechanism for :term:`HyperEVM` :term:`smart contracts <smart contract>` to write state changes to :term:`HyperCore`, the native trading engine of the :term:`Hyperliquid` layer 1.

        CoreWriter exposes a single function ``sendRawAction(bytes)`` that accepts encoded action payloads. Each action is identified by an action ID:

        - **Action 2 (vaultTransfer)** — deposit or withdraw from a :term:`HyperCore` native :term:`vault`
        - **Action 6 (spotSend)** — bridge tokens from HyperCore back to :term:`HyperEVM` (withdrawal to EVM)
        - **Action 7 (transferUsdClass)** — move :term:`USDC` between spot and perpetual accounts on HyperCore

        Other action IDs exist for placing :term:`limit orders <limit order>`, staking, and cancellations, but are typically restricted by :term:`vault` guard contracts.

        **Asynchronous, non-atomic execution**

        CoreWriter actions are **queued**, not executed atomically. When ``sendRawAction()`` succeeds on :term:`HyperEVM`, it only means the action entered the queue. :term:`HyperCore` validators process the queue with a few seconds' delay. An action can succeed on EVM but silently fail on HyperCore, with no revert propagation. This requires careful verification of HyperCore state via precompile reads in subsequent blocks.

        When an EVM block finishes execution, all queued CoreWriter actions are processed sequentially on HyperCore (~47k gas per action) — implicit batching at the block level.

        **Guard integration**

        In the :term:`Trading Strategy Protocol` vault architecture, a TradingStrategyModuleV0 guard contract whitelists specific CoreWriter action IDs and target vault addresses. The guard ensures that only authorised vault deposits/withdrawals, USDC class transfers, and spot sends to approved receivers can be executed through the `Safe <https://safe.global/>`__ multisig. All other CoreWriter actions (limit orders, staking, cancellations) are rejected by the guard.

        The guard uses ``multicall(bytes[])`` to batch multiple ``performCall`` invocations into a single EVM transaction, enabling atomic-looking deposit and withdrawal flows on the EVM side (even though HyperCore execution remains asynchronous).

        See also

        - :term:`HyperCore`

        - :term:`HyperEVM`

        - :term:`Hyperliquid`

        - :term:`Smart contract`

        - :term:`Vault`

        - :term:`Lagoon`

        - :term:`USDC`

        - :term:`Precompile`

    Precompile

        A precompile (or precompiled contract) is a :term:`smart contract` whose logic is implemented natively in the :term:`blockchain` node software rather than in :term:`EVM` bytecode. Precompiles are deployed at fixed, low-numbered addresses and execute much faster and cheaper than equivalent :term:`Solidity` code because they bypass EVM interpretation entirely.

        On :term:`Ethereum`, standard precompiles (addresses ``0x01``–``0x0a``) provide cryptographic primitives like ``ecrecover`` (ECDSA signature recovery), SHA-256 hashing, modular exponentiation, and elliptic curve operations. These operations would be prohibitively expensive if implemented in EVM bytecode.

        Some :term:`EVM-compatible` chains extend the precompile set for chain-specific functionality. For example, :term:`HyperEVM` uses precompiles to expose read-only views of :term:`HyperCore` state — such as the vault equity precompile at ``0x0802``, which returns vault equity and lock-up status from the native trading engine. These precompile reads return data from the start of the current block, meaning they show stale state if a :term:`HyperCore Writer` action was submitted in the same block.

        See also

        - :term:`Smart contract`

        - :term:`EVM`

        - :term:`HyperEVM`

        - :term:`HyperCore`

        - :term:`Solidity`

    GRVT

        GRVT (pronounced "gravity") is a :term:`perpetual future` :term:`DEX` built on :term:`ZKsync` technology. GRVT operates as a hybrid exchange combining an off-chain order matching engine with on-chain settlement for high performance and transparency.

        GRVT offers :term:`perpetual future` trading pairs for popular cryptocurrencies. Unlike pure :term:`onchain` perpetual exchanges like :term:`GMX`, GRVT uses an :term:`order book` model with off-chain matching and on-chain settlement, targeting institutional-grade performance while maintaining :term:`self-custodial` properties.

        A key differentiator of GRVT is its native support for trading vaults, called :term:`GRVT Strategy`. These allow verified strategy managers to run professionally managed investment strategies on-chain, where retail investors can allocate capital. All strategies are :term:`non-custodial` — managers control trading but cannot withdraw investor funds.

        GRVT also operates its own in-house :term:`market making` vault called the :term:`GRVT Liquidity Provider` (GLP), similar to :term:`Hyperliquid Provider Vault` on Hyperliquid and :term:`MegaVault` on dYdX.

        GRVT vault data is available through the `Trading Strategy API <https://tradingstrategy.ai/blog/announcing-defi-vault-top-lists-and-api>`__, enabling users to benchmark GRVT vaults against :term:`DeFi` vaults on :term:`Ethereum`, other blockchains, and native vaults on other perpetual futures exchanges.

        More:

        - `GRVT vaults on Trading Strategy <https://tradingstrategy.ai/trading-view/vaults/protocols/grvt>`__

        - `About GRVT <https://help.grvt.io/en/articles/9588408-getting-started>`__

        See also

        - :term:`Perpetual future`

        - :term:`DEX`

        - :term:`Vault`

        - :term:`GRVT Strategy`

        - :term:`GRVT Liquidity Provider`

        - :term:`Order book`

        - :term:`Self-custodial`

        - :term:`Hyperliquid Provider Vault`

        - :term:`MegaVault`

        - :term:`ZKsync`

        - :term:`GMX`

        - :term:`Market making`

    GRVT Strategy

        A GRVT Strategy is a :term:`vault` on the :term:`GRVT` :term:`perpetual future` :term:`DEX` that allows verified strategy managers to run professionally managed investment strategies on-chain. GRVT calls its vault system "Strategies" and it serves as a compliant peer-to-peer on-chain investment marketplace.

        GRVT Strategies are :term:`non-custodial` and built on :term:`ZKsync` technology. Smart contract logic automates the entire investment lifecycle — from accepting deposits to distributing profits. Strategy managers undergo verification, distinguishing the platform from traditional :term:`DeFi` vaults where operator identity is often opaque.

        **How it works**

        - When investors deposit USDT, they receive **shares** representing ownership, minted based on the strategy's current net asset value (NAV)
        - Shares are burned upon redemption and their value fluctuates with strategy performance
        - Positions are updated with a four-hour delay to protect trader edge while giving investors visibility
        - Managers control trading but cannot withdraw investor funds

        **Fee structure**

        - *Management fees (0–4%)*: A continuous daily fee based on total assets under management
        - *Performance fees (0–40%)*: Charged only on profits, calculated on entry/exit price differences at redemption

        **Strategy types** on the platform range from AI-driven trading vaults and market-neutral yield strategies to professionally managed thematic portfolios and DeFi-focused strategies.

        Unlike traditional :term:`DeFi` vaults that expose strategy logic publicly and lack manager identity verification, GRVT adds verified managers, auditable strategies, and curated recommendations.

        More:

        - `GRVT Strategies announcement <https://grvt.io/blog/grvt-strategies-peer-to-peer-on-chain-investment-marketplace/>`__

        - `What is GRVT Strategies? <https://help.grvt.io/en/articles/11424324-what-is-grvt-strategies>`__

        See also

        - :term:`GRVT`

        - :term:`Vault`

        - :term:`Trading strategy`

        - :term:`Non-custodial`

        - :term:`GRVT Liquidity Provider`

        - :term:`ZKsync`

        - :term:`Perpetual future`

        - :term:`DEX`

    GRVT Liquidity Provider

        GRVT Liquidity Provider (GLP) is the in-house :term:`market making` :term:`vault` on the :term:`GRVT` :term:`perpetual future` :term:`DEX`. GLP provides liquidity across GRVT's trading pairs through automated market-making strategies, similar to :term:`Hyperliquid Provider Vault` (HLP) on Hyperliquid and :term:`MegaVault` on dYdX.

        Users can deposit capital into the GLP vault and earn yield from the market-making activity. The vault acts as a counterparty to trades on the platform, earning profits from bid-ask spreads, trading fees, and funding rate payments.

        As a protocol-operated vault, GLP is one of several :term:`GRVT Strategy` vaults available on the platform, but is distinguished by being managed by the GRVT team itself rather than third-party strategy managers.

        More:

        - `GRVT Liquidity Provider (GLP) on Trading Strategy <https://tradingstrategy.ai/trading-view/vaults/grvt-liquidity-provider-glp>`__

        See also

        - :term:`GRVT`

        - :term:`GRVT Strategy`

        - :term:`Vault`

        - :term:`Market making`

        - :term:`Liquidity`

        - :term:`Market neutral <Market neutral strategy>`

        - :term:`Delta neutral`

        - :term:`Hyperliquid Provider Vault`

        - :term:`MegaVault`

        - :term:`Perpetual future`

        - :term:`DEX`

    Hierarchical Risk Parity

        In :term:`quantitative finance` and :term:`portfolio construction`, Hierarchical Risk Parity (HRP) is a portfolio optimization that aims to allocate risk more effectively across assets compared to traditional methods like :term:`mean-variance optimisation`.

        Developed by Marcos López de Prado, HRP leverages the hierarchical structure of asset correlations to create diversified portfolios that are less sensitive to estimation errors in expected returns and covariance matrices.

        **Key Concept**

        HRP focuses on risk allocation rather than capital allocation alone. It uses the correlation structure of assets to group them into clusters and then allocates risk (typically measured as :term:`variance` or :term:`volatility`) across these clusters in a balanced way. Unlike traditional methods that rely heavily on precise estimates of expected returns (which are notoriously hard to predict), HRP primarily depends on the :term:`covariance matrix`, which is relatively more stable.

        **Steps in HRP**

        1. *Hierarchical Clustering*:
            - Start with the correlation matrix of asset returns.
            - Use a clustering algorithm (often based on a distance metric derived from correlations) to group assets into a hierarchical tree (dendrogram). Assets with similar behavior (high correlation) are clustered together, while dissimilar assets are separated.
            - This process doesn’t require predefined clusters—it dynamically identifies relationships based on the data.
        2. *Recursive Bisection*:
            - The hierarchical tree is split recursively into smaller sub-clusters.
            - At each split, the algorithm calculates the total risk (:term:`variance`) of the portfolio and allocates it inversely proportional to the risk contribution of each sub-cluster. This ensures that riskier clusters receive less weight.
        3. *Weight Allocation*:
            - Portfolio weights are assigned at the asset level by propagating the risk allocations back through the hierarchy.
            - The result is a set of weights where risk is distributed more evenly across the portfolio, avoiding over-concentration in any single asset or group of assets.

        **Advantages of HRP**

        - *Robustness*: It reduces reliance on fragile inputs like expected returns, focusing instead on the covariance structure, which is easier to estimate accurately.
        - *Diversification*: By balancing risk across clusters, HRP avoids the extreme concentration often seen in :term:`mean-variance optimisation` (e.g., putting all weight in a few assets).
        - *No Matrix Inversion*: Unlike Markowitz’s mean-variance optimization, HRP doesn’t require inverting the covariance matrix, which can be unstable when assets are highly correlated or the matrix is ill-conditioned.
        - *Intuitive*: The hierarchical structure reflects natural groupings in the market (e.g., sectors, asset classes), making it easier to interpret.

        **Limitations**

        - *Correlation Focus*: HRP assumes the correlation matrix is a good representation of risk relationships, but this may not always hold (e.g., during market crises when correlations spike).
        - *No Return Optimization*: It doesn’t explicitly maximize expected returns, which might be a drawback for investors with strong views on future performance.
        - *Complexity*: The clustering and recursive process can be computationally intensive for very large portfolios.

        **Example**

        Imagine a portfolio with stocks from tech (highly correlated within the sector) and bonds (less correlated with stocks). HRP would:

        1. Cluster tech stocks together and bonds separately based on their correlation patterns.
        2. Allocate risk between the tech cluster and bond cluster, ensuring neither dominates the portfolio’s risk profile.
        3. Assign weights to individual assets within each cluster, balancing their contributions.

        In practice, if tech stocks are volatile, HRP might give them a lower total weight compared to a naive equal-weight approach, but it would still diversify within the tech cluster to avoid over-reliance on a single stock.

        Comparison to Other Methods

        - *Equal Weighting*: Simpler but ignores risk and correlation.
        - :term:`Mean-Variance Optimisation`: Optimises for return and risk but is sensitive to input errors.
        - *Risk Parity*: Allocates risk equally across assets but doesn’t account for hierarchical relationships like HRP does.

        HRP strikes a balance—it’s more sophisticated than basic risk parity and more practical than mean-variance optimization, making it popular in modern portfolio management, especially for large, complex portfolios.

        See also

        - `Hierarchical Risk Parity on Wikipedia <https://en.wikipedia.org/wiki/Hierarchical_Risk_Parity>`__

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`Rebalance`

        - :term:`Volatility`

        - :term:`Variance`

        - :term:`Mean-variance optimisation`

        - :term:`Covariance matrix`

        - :term:`Portfolio construction`

    Covariance matrix

        In :term:`quantitative finance`, a covariance matrix is a mathematical tool used to describe the relationships between the returns of multiple assets in a portfolio. It’s a square matrix that captures both the variance of individual asset returns (how much each asset’s returns fluctuate) and the covariance between pairs of assets (how their returns move together). This matrix is a cornerstone of :term:`portfolio theory <portfolio construction>`, especially in risk management and optimization techniques like mean-variance analysis or :term:`Hierarchical Risk Parity`.

        **Role in Quantitative Finance**

        - *Portfolio Risk Calculation*: This captures both individual asset risks and how they interact, allowing for diversification benefits (negative or low covariances reduce total risk).
        - *Optimization*: In mean-variance optimization (Markowitz), the covariance matrix helps find the portfolio with the minimum risk for a given return or the maximum return for a given risk.
        - *Hierarchical Risk Parity*: it’s used to cluster assets and allocate risk based on their correlation structure.
        - *Diversification*: Assets with low or negative covariance provide :term:`diversification`, reducing portfolio risk. Dividing each pair’s covariance by the product of its return standard deviations gives its :term:`Pearson correlation`. A zero off-diagonal covariance indicates :term:`non-correlation` for two assets with positive volatility.
        - *Statistical arbitrage (stat arb)*: the covariance matrix plays a critical role in identifying and exploiting pricing inefficiencies in financial markets while managing risk. Stat arb strategies rely on statistical relationships between asset prices or returns, often using mean-reverting properties, and the covariance matrix helps quantify these relationships, assess portfolio risk, and optimize positions.

        See also

        - `Covariance matrix <https://en.wikipedia.org/wiki/Covariance_matrix>`__
        - :term:`Quantitative finance`
        - :term:`Trading strategy`
        - :term:`Portfolio construction`
        - :term:`Volatility`
        - :term:`Variance`
        - :term:`Hierarchical Risk Parity`

    Mean-Variance Optimisation

        In :term:`quantitative finance`, Mean-Variance Optimization (MVO) is a :term:`portfolio construction` framework that balances risk and return. Developed by Harry Markowitz in 1952, it underpins Modern Portfolio Theory (MPT) and emphasizes diversification to achieve efficient portfolios.

        **Key Concepts**

        - **Mean (Expected Return)**: The average return an asset is anticipated to generate.
        - :term:`Variance` (Risk): A measure of how much an asset’s returns fluctuate over time.
        - **Covariance**: Indicates how two assets’ returns move relative to each other (e.g., rising or falling together).
        - **Efficient Frontier**: A curve representing portfolios that offer the highest return for a specific risk level or the lowest risk for a target return.

        **Portfolio Return and Risk**

        - The expected return of a portfolio is the weighted average of its individual assets’ returns.
        - Portfolio risk depends not only on individual asset risks but also on how assets interact (covariance). Diversification reduces risk when assets are not perfectly correlated.

        **Optimization Goal**

        - Maximize returns for a given risk tolerance **or** minimize risk for a target return.
        - Investors specify constraints, such as budget limits (weights summing to 100%) or restrictions on short-selling.

        **Efficient Frontier**

        - Portfolios on the efficient frontier are optimal—no other portfolio offers a better risk-return tradeoff.
        - Lower correlation between assets improves diversification, pushing the frontier upward (higher returns for the same risk).

        **Assumptions**

        1. Investors are rational and prefer lower risk for the same return.
        2. Returns follow a normal distribution (symmetrical, no extreme outliers).
        3. No transaction costs, taxes, or liquidity constraints.
        4. Single-period investment horizon (no :term:`rebalancing <rebalance>` over time).

        **Implementation Steps**

        1. **Estimate Inputs**: Forecast expected returns, risks (variances), and pairwise covariances for all assets.
        2. **Define Constraints**: Ensure portfolio weights add to 100% and comply with restrictions (e.g., no short-selling).
        3. **Optimize**: Use computational tools to find weights that align with the investor’s :term:`risk-adjusted return` goals.

        **Limitations**

        - **Input Sensitivity**: Small errors in return or covariance estimates can drastically alter the optimal portfolio.
        - **Simplified Risk Measure**: Variance ignores tail risks (e.g., market crashes) and liquidity risks.
        - **Static Approach**: Assumes market conditions and investor goals remain constant over time.
        - **Normality Assumption**: Real-world returns often exhibit skewness and fat tails.

        **Extensions and Alternatives**

        - :term:`Hierarchical Risk Parity`: Allocates risk equally across assets instead of capital.
        - **Black-Litterman Model**: Combines market equilibrium with investor views.
        - **Tangency Portfolio**: Maximizes return per unit of risk (:term:`Sharpe` ratio).
        - **Multi-Period Models**: Address dynamic rebalancing and changing goals.

        See also

        - `Modern portfolio theory on Wikipedia <https://en.wikipedia.org/wiki/Modern_portfolio_theory>`__
        - :term:`Quantitative finance`
        - :term:`Quantitative finance`
        - :term:`Trading strategy`
        - :term:`Portfolio construction`
        - :term:`Risk-adjusted return`
        - :term:`Volatility`
        - :term:`Variance`
        - :term:`Hierarchical Risk Parity`
        - :term:`Covariance matrix`
        - :term:`Sharpe`
        - :term:`Rebalance`

    MegaVault

        MegaVault is a feature on the dYdX :term:`perpetual future` :term:`DEX`, specifically within the dYdX Chain ecosystem, designed to enhance liquidity and provide users with a way to earn passive yield. It allows users to deposit :term:`USDC` (a stablecoin pegged to the U.S. dollar) into a centralized :term:`liquidity pool`, which is then used to support automated market-making strategies across various markets on the dYdX Chain. In return, depositors can earn yield from sources such as profits and losses (PnL) on vault positions, :term:`funding rate` payments, and a share of the protocol’s trading fee revenue.

        Here’s how MegaVault works at a high level:

        - **Liquidity Provision**: When users deposit USDC into MegaVault, these funds are allocated to multiple “sub-vaults,” each tied to a specific market on dYdX. These sub-vaults employ automated market-making strategies to provide liquidity, ensuring smooth trading and sufficient market depth across the platform, including for newly listed markets.
        - **Yield Generation**: Depositors earn a yield based on the performance of MegaVault’s market-making activities and a portion of the protocol’s revenue (e.g., trading fees). The yield is variable and depends on factors like market conditions, vault performance, and :term:`total value locked (TVL) <Total value locked (TVL)>` in the vault. For example, as more users deposit USDC, the yield may dilute across participants.
        - **Flexibility**: Users can deposit USDC into MegaVault at any time and typically withdraw their funds whenever they choose, though withdrawals may incur “slippage” (a potential cost) depending on the vault’s positions and market conditions. In certain cases, such as deposits tied to launching new markets, funds may be locked for a period (e.g., 30 days), but this applies only to specific scenarios.
        - **Governance and Operation**: Initially, MegaVault relies on an “operator” elected through dYdX’s governance process to manually manage tasks like allocating USDC between sub-vaults and adjusting market-making parameters (e.g., quoting strategies). Over time, these processes may become fully automated. The dYdX community also governs aspects like the share of protocol revenue allocated to MegaVault (currently set at 25% as of March 24, 2025, per recent community decisions).

        MegaVault is a key part of the “dYdX Unlimited” upgrade, launched to address liquidity challenges in decentralized finance (DeFi), particularly for derivatives markets. It aims to make trading more efficient by ensuring liquidity is available instantly, even for permissionless market listings, while offering depositors a passive income opportunity without requiring active trading. However, it’s not risk-free—yields are not guaranteed, and losses are possible depending on market performance and vault strategies.

        A similar vault on Hyperliquid is called :term:`Hyperliquid Provider Vault`. MegaVault market-making algorithms
        are proprietary and `operated by Greave as writing of this <https://dydx.forum/t/proposal-to-set-greave-as-the-dydx-megavault-operator/3129>`__.

        See also

        - `MegaVault announcement <https://www.dydx.xyz/blog/deep-dive-megavault>`__

        - `Megavault FAQ <https://help.dydx.trade/en/articles/240151-megavault-faq>`__

        - :term:`Vault`

        - :term:`Market making`

        - :term:`Liquidity`

        - :term:`Market neutral <Market neutral strategy>`

        - :term:`Delta neutral`

        - :term:`Quantitative finance`

        - :term:`Trading strategy`

        - :term:`Hyperliquid Provider Vault`

        - :term:`AMM`

        - :term:`Perpetual future`

        - :term:`DEX`

    Velvet Capital

        `Velvet Capital <https://www.velvet.capital/>`__ is a :term:`vault` :term:`protocol` for :term:`EVM` blockchains.

        Velvet provides vaults where users can invest portfolios run by asset managers in
        :term:`DeFi` ecosystem. Velvet is available on :term:`BNB Smart Chain` and other :term:`EVM-compatible`
        blockchains.

        See

        - `Velvet Capital <https://www.velvet.capital/>`__

        - :term:`Vault`

        - :term:`Protocol`

        - :term:`EVM`

        - :term:`BNB Smart Chain`

        - :term:`EVM-compatible`

    GMX

        GMX is a :term:`perpetual future <perpetual future>` ("perp") :term:`DEX` for :term:`EVM` blockchains.

        GMX offers dozens of perp trading pairs for popular cryptocurrencies like BTC, ETH and SOL.
        GMX is so-called pure :term:`onchain` market with high degree of decentralisation. Thus, GMX has
        high :term:`composability` with other :term:`decentralised finance` :term:`protocols <protocol>`.
        This allows users :term:`longing` and :term:`shorting` different asset prices with :term:`leverage`
        onchain.

        GMX is one of the oldest pure onchain perpetual future market places still running. GMX mainly operates on Arbitrum,
        but has expanded to include cross-chain functionality.
        `GMX saw a hacking incident in July 2025 from which it recovered <https://www.google.com/search?q=gmx+hack&sca_esv=53f892ddff1617d9&hl=en&ei=-A3JaNPhK9yxwPAPoueP8Q8&start=10&sa=N&sstk=Ac65TH6389bl2w7it5NOm9PYcB84kQsMy3g3h7SI5jDpQxdQ9yJ0SNQe2uotMiMya0GtFAxg6GGRazcWSoMNNmG5kuQJAn-eDIwtzA&ved=2ahUKEwjTvcHL3dyPAxXcGBAIHaLzI_4Q8NMDegQIChAW&biw=1376&bih=928&dpr=2>`__.

        GMX has its own :term:`liquidity pools <liquidity pool>` for :term:`market making` where pool users can provide liquidity
        and take the other side of the trade. There are `GLP vaults <https://x.com/GMX_IO/status/1831403607972892737?lang=en>`__
        in GMX v2 and older GLP vaults in GMX v1. GLV is the index pool of GMX's markets,
        rebalancing liquidity to its best-performing GM pools and generating fees from them.
        As a result, GLV offers liquidity providers a balanced instrument with stable risk-adjusted returns and high capital efficiency.

        There are multiple third-party DeFi vaults built on the top of GMX, like `Umami's GM vaults <https://umami.finance/vaults>`__
        following :term:`ERC-4626` standard.

        GMX price formation relies on its multi-asset liquidity pool (GLP) and a "virtual" :term:`AMM` (vAMM) model that uses
        Chainlink oracles for price data instead of a traditional :term:`order book`.
        When users trade, the vAMM calculates the price based on the ratio of assets in the GLP pool,
        and price feeds from Chainlink ensure accurate pricing for fixed-price trades.
        Unlike standard AMMs, GMX's vAMM shifts risk to :term:`liquidity providers <liquidity provider>` (LPs) in the GLP pool,
        with traders paying a fee that is split between the GMX token holders and the GLP LPs.

        GMX can be programmatically accessed using the `eth_defi` Python package,
        which connects directly to JSON-RPC nodes and interacts with GMX :term:`smart contracts <smart contract>`.
        The Python API supports opening and closing leveraged positions, reading historical and current
        market data (open interest, volume, funding rates, borrowing rates), token swaps,
        liquidity provision (GM/GLV deposits and withdrawals), order tracking, and gas monitoring.
        The main entry point is the ``GMXClient`` class which coordinates trading via ``GMXTrading``,
        market data via ``GMXMarketData``, order management via ``GMXOrderManager``,
        and liquidity management via ``GMXLiquidityManager``.

        More:

        - `GMX Python API documentation in eth_defi package <https://web3-ethereum-defi.tradingstrategy.ai/api/gmx/>`__

        See also

        - :term:`Perpetual future`

        - :term:`Decentralised finance`

        - :term:`Vault`

        - :term:`Protocol`

        - :term:`EVM`

        - :term:`DEX`

        - :term:`AMM`

        - :term:`Order book`

        - :term:`Leverage`

        - :term:`Smart contract`

        - :term:`Liquidity provider`

    CCXT

        In :term:`quantitative finance`, CCXT is a popular software development library for abstracting integration
        with different cryptocurrency exchanges.

        CCXT is one of the most popular open source libraries for trading automation for cryptocurrencies. Traders use it to
        connect to different cryptocurrency exchanges to automatically execute trades and :term:`trading strategies <trading strategy>`.
        CCXT supports ~200 different cryptocurrency exchanges.

        Use cases include

        * Algorithmic Trading: Build and backtest trading strategies using historical data or real-time feeds, leveraging CCXT's ability to fetch data and execute trades across exchanges.
        * Arbitrage: Identify and exploit price differences between exchanges by using CCXT to monitor and trade on multiple platforms simultaneously.
        * Portfolio Management: Monitor and manage cryptocurrency holdings across multiple exchanges.
        * Market Analysis: Collect and analyze large datasets for statistical modeling, machine learning, or technical analysis.
        * Risk Management: Use CCXT to fetch real-time data for calculating metrics like volatility, Value-at-Risk (VaR), or portfolio exposure.

        Benefits of CCXT are
        * Saves Time: Abstracts away the complexity of dealing with different exchange APIs.
        * Scalability: Supports a wide range of exchanges, making it easy to scale strategies across platforms.
        * Community-Driven: Actively maintained with contributions from developers worldwide.
        * Open-Source: Free to use and customizable for specific needs.

        CCXT is developed in domain-specific language variation of TypeScript, and API bindings are generated for
        multiple programming languages, including :term:`Python`, JavaScript, PHP, Rust and C#.

        CCXT supports :term:`spot markets <spot market>` and :term:`perpetual futures <perpetual future>`.

        More about CCXT:

        - `CCXT home page <https://github.com/ccxt/ccxt>`__

        See also

        - :term:`Market making`

        - :term:`Python`

        - :term:`CEX`

        - :term:`DEX`

        - :term:`Trading strategy`

        - :term:`Algorithmic trading`

        - :term:`Perpetual future`

    Hemi

        Hemi is an :term:`EVM-compatible` blockchain.

        Hemi is a modular Layer-2 blockchain designed to bridge the gap between Bitcoin and Ethereum, creating a unified "supernetwork." Its primary goal is to bring Ethereum's smart contract capabilities to the Bitcoin ecosystem, unlocking new possibilities for decentralized finance (DeFi) on the world's original cryptocurrency. By doing so, Hemi aims to address Bitcoin's limited programmability while leveraging its robust security, offering developers a platform to build powerful cross-chain applications. This interoperability allows for the seamless transfer of assets and data between the two largest blockchain networks.

            At its core, Hemi employs several key technological innovations to achieve this integration. The Hemi Virtual Machine (hVM) is an Ethereum Virtual Machine (EVM)-compatible environment that includes a full Bitcoin node, enabling smart contracts to directly access and interact with Bitcoin's data. Security is paramount, and Hemi utilizes a unique Proof-of-Proof (PoP) consensus mechanism, which anchors its state to the Bitcoin blockchain. This process provides Hemi with Bitcoin-level security and finality. Furthermore, Hemi facilitates cross-chain asset transfers through a system called "Tunnels," which are designed to be more secure and trust-minimized than traditional blockchain bridges.

        See also

        - :term:`EVM-compatible`

        - :term:`EVM`

        - :term:`DEX`

        - :term:`Decentralised finance`

    Katana

        Katana is an :term:`EVM-compatible` blockchain.

        Katana is a Layer 2 blockchain specifically designed to enhance the :term:`decentralised finance` ecosystem by tackling the prevalent issues of fragmented liquidity and unsustainable yields. Developed in collaboration with Polygon Labs and GSR, Katana provides a comprehensive platform that integrates liquidity aggregation, yield optimization, and privacy features. By creating a unified environment, it aims to offer deeper liquidity and more reliable returns for both individual and institutional users. The native token of the Katana network is KAT, which is utilized for governance, fee sharing, and various incentive programs within the ecosystem.

        At its core, Katana operates on Polygon's Agglayer, which allows for seamless interoperability between different blockchains. This architecture enables Katana to consolidate liquidity from various sources into a select few core applications, such as a decentralized exchange (:term:`DEX`) (Sushi), a :term:`lending protocol` (Morpho), and a perpetuals decentralized exchange (Vertex). A key feature is the "VaultBridge," which automatically deploys bridged assets into low-risk, yield-generating strategies on the Ethereum network. The returns from these strategies are then funneled back into the Katana ecosystem to provide sustainable incentives for its users, creating a more capital-efficient and user-friendly DeFi experience.

        See also

        - :term:`EVM-compatible`

        - :term:`EVM`

        - :term:`DEX`

        - :term:`Decentralised finance`

    Plasma

        Plasma is an :term:`EVM-compatible` blockchain.

         Plasma is a standalone Layer-1 blockchain meticulously engineered to optimize global stablecoin payments, distinguishing it from the earlier Ethereum scaling solution of the same name. Its primary mission is to provide a high-throughput, low-cost, and user-friendly infrastructure for stablecoins like USDT. To achieve this, Plasma introduces several key innovations, most notably the ability to conduct zero-fee USDT transfers. This is made possible through a "paymaster" system that subsidizes the gas costs for simple transactions, removing a significant barrier to entry for mainstream users who may not want to hold a separate native token (XPL) just to pay for transaction fees.

        At its technical core, Plasma operates on a consensus mechanism called PlasmaBFT, which is a variation of the HotStuff protocol, enabling fast transaction finality in under a second. The network is also fully :term:`EVM-compatible`, meaning developers can easily migrate decentralized applications from Ethereum or build new ones using the familiar Solidity programming language and developer tools. This focus on both performance and ease of development positions Plasma to support a wide range of applications beyond simple payments, including remittances, payroll, and various :term:`decentralised finance` (DeFi) protocols that rely on the stability and efficiency of stablecoin transactions.

        See also

        - :term:`EVM-compatible`

        - :term:`EVM`

        - :term:`DEX`

        - :term:`Decentralised finance`

    Linea

        Linea is an :term:`EVM-compatible` blockchain.

        Linea is a Layer 2 (L2) scaling solution designed to enhance the :term:`Ethereum` network by providing faster, cheaper transactions while maintaining full compatibility with Ethereum's ecosystem. Developed primarily by ConsenSys in collaboration with the Ethereum open-source community, including partners like ENS and Status, Linea operates as a zkEVM rollup—a zero-knowledge Ethereum Virtual Machine that uses cryptographic proofs to bundle off-chain transactions and settle them securely on Ethereum mainnet. This architecture ensures Ethereum equivalence, meaning developers can seamlessly deploy decentralized applications (dApps) using familiar Ethereum tools and smart contracts without modifications, while benefiting from features like rapid settlement, ultra-low fees, and up to 10x improved zero-knowledge proving performance compared to general zkVMs.

        A core focus of Linea is strengthening Ethereum's economic model by driving value back to the mainnet; for instance, every transaction burns :term:`Ether` (with 20% of fees dedicated to this), promoting scarcity and long-term value for ETH. It also introduces capital-efficient mechanisms like native staking on bridged ETH, which generates yields for :term:`decentralised finance` liquidity providers, and an Ecosystem Council comprising major players such as MetaMask, Aave, Chainlink, and others to manage a large fund for ecosystem growth. The LINEA token, which mirrors Ethereum's Genesis distribution without insider allocations, serves to incentivize builders, users, public goods, and Ethereum R&D, aligning the network's incentives closely with Ethereum's overall success.

        See also

        - :term:`EVM-compatible`

        - :term:`EVM`

        - :term:`DEX`

        - :term:`Decentralised finance`

        - :term:`DEX`

    MetaMask mUSD

        MetaMask USD (mUSD) is a US Dollar-backed :term:`stablecoin` launched by MetaMask, the popular :temr:`self-custodial` cryptocurrency :term:`wallet` developed by ConsenSys. Introduced in August 2025 as the first wallet-native stablecoin, mUSD is designed to simplify cryptocurrency interactions by being fully integrated into the MetaMask ecosystem. It operates on :term:`Ethereum` and :term:`Linea` blockchains, allowing users to easily buy, hold, trade, swap, and spend the stablecoin directly within the wallet without needing external exchanges. Backed by partnerships like Stripe's Bridge for stability and security, mUSD maintains a 1:1 peg to the USD and emphasizes user control over funds in a non-custodial manner.

        Beyond basic holding, mUSD offers features like earning passive income through MetaMask's Stablecoin Earn, powered by :term:`Aave`, where users can deposit stablecoins such as USDC, USDT, or DAI to generate yields directly in the wallet. It also integrates with trading tools, including perpetual futures, and a rewards program that lets users earn points for holding mUSD. The stablecoin saw rapid adoption, with its circulating supply exceeding $100 million.

        See also

        - :term:`Stablecoin`

        - :term:`Lending pool`

        - :term:`Passive strategy`

        - :term:`Drawdown`

    Aster

        Aster DEX is a decentralized :term:`perpetual futures <perpetual future>` exchange (perp :term:`DEX`) designed for traders of all levels, offering seamless on-chain trading with features like low fees, deep liquidity, multichain support, and leverage up to 1001x. Backed by YZI Labs and linked to Changpeng Zhao (CZ), the former Binance CEO, it aims to rival established platforms like Hyperliquid.

        The platform supports a wide range of cryptocurrencies and is expanding its offerings, with plans to introduce blue-chip stock perpetuals (e.g., NVDA, TSLA) already live and commodities like oil and gold, plus forex pairs, slated for rollout by the end of 2025. Aster's token, ASTER, powers the ecosystem, with governance and staking features to enhance user engagement. It has gained traction for its high-performance infrastructure and focus on fair trading rules, positioning itself as a next-gen DEX amid growing competition in :term:`onchain` trading.


        :term:`USDF` is a native, yield-bearing :term:`stablecoin` issued by Aster.

        See also

        - :term:`Perpetual future`

        - :term:`DEX`

        - :term:`USDF`

    USDF

        USDF is a native, yield-bearing :term:`stablecoin` issued by :term:`Aster`, designed to maintain a 1:1 peg with USDT while providing passive returns to holders through interest accrual. It is fully collateralized by USDT deposits, which Aster allocates to generate yields via :term:`delta-neutral <delta hedged>` strategies and other mechanisms, allowing users to earn :term:`APY <Annual Percentage Yield (APY)>` >5% without exposing them to significant :term:`volatility`. Users can mint USDF by depositing USDT, stake it to receive asUSDF for enhanced yields, and utilize it in looping strategies on platforms like Lista DAO to borrow and reinvest for compounded returns. As of recent data, USDF has seen rapid growth, with over $370 million minted and its supply expanding 4x in a single week, reflecting strong adoption in the BNB Chain ecosystem.

        USDF is deeply integrated into Aster DEX as part of its Aster Earn suite, serving as a key collateral asset for perpetual futures trading and enhancing user incentives through airdrop points multipliers (e.g., 1.2x on certain markets). This creates a flywheel effect where users deposit USDT to mint USDF, stake for yields, and trade on Aster's multi-chain platform.  Positioned as a competitor to projects like Ethena on BSC, USDF drives Aster's growth by turning idle capital into productive assets.

        - :term:`Aster`

        - :term:`Stablecoin`

        - :term:`Delta hedged`

        - :term:`Annual Percentage Yield (APY)`

    Euler

        Euler Finance is a :term:`self-custodial`, permissionless :term:`decentralised finance` :term:`lending protocol` built on :term:`Ethereum`, enabling users to lend and borrow a wide range of long-tail crypto assets with flexible collateral options and market-leading risk-adjusted rates. Launched in 2021 and redesigned as Euler V2 following a significant exploit, the protocol emphasizes modularity, security, and capital efficiency, allowing any asset to serve as collateral for lending markets. It operates as a "DeFi super app" with features like isolated lending pools and advanced risk management, positioning it as a second-generation platform for efficient borrowing and lending in the crypto ecosystem.

        The Euler Vault Kit (EVK) is a core component of Euler V2, providing a modular framework for developers to create customizable credit :term:`vaults <vault>` — extended ERC-4626 compliant vaults that add borrowing functionality to passive lending pools. EVK enables permissionless, composable lending markets by handling base authentication, vault access logic, and operations, while integrating with the Ethereum Vault Connector (EVC) for enhanced interoperability and yield generation through external strategies. This toolkit empowers builders to tailor vaults for specific assets or risk profiles, fostering a broader modular lending ecosystem within DeFi.

        See also

        - :term:`Lending protocol`

        - :term:`Self-custodial`

        - :term:`Delta hedged`

        - :term:`Decentralised finance`

        - :term:`Vault`

        - :term:`ERC-4626`

    Selling volatility

        In :term:`quantitative finance`, "selling volatility" (also known as being :term:`short volatility`, "short vol" or "selling vol") refers to implementing :term:`trading strategies <trading strategy>` that profit when market :term:`volatility` decreases, remains stable, or when realized (actual) volatility turns out lower than the implied volatility priced into financial instruments. This is often done by selling options contracts, such as calls, puts, straddles, or strangles, where the seller collects a premium upfront. If the underlying asset's price doesn't move significantly (i.e., low volatility), the options may expire worthless, allowing the seller to retain the premium as profit. However, this approach carries substantial risk, as a sudden spike in volatility can lead to large losses—often described as "picking up pennies in front of a steamroller." Other methods include shorting volatility futures (e.g., VIX futures), exchange-traded products like inverse volatility ETFs, or variance swaps. These strategies are common in hedge funds and proprietary trading desks, where quantitative models forecast volatility to identify overpriced implied vol for selling.

        In cryptocurrency trading, the concept is similar but adapted to the crypto ecosystem's unique characteristics, such as 24/7 markets and inherently high baseline volatility driven by factors like low :term:`liquidity`, speculation, and sentiment swings. Selling volatility typically involves selling options on cryptocurrencies like Bitcoin or Ethereum through centralized exchanges (e.g., Deribit, OKX) or decentralized platforms. Traders might sell call or put options to collect premiums, betting that crypto prices won't fluctuate wildly beyond the strike prices before expiration. In perpetual futures markets, :term:`delta-neutral <Delta hedged>` strategies can also mimic short vol positions by hedging :term:`spot market` exposure while profiting from funding rates during low-vol periods. The appeal in crypto stems from elevated implied volatilities (often 50-100% annualized for major coins), but the risks are amplified due to potential flash crashes or extreme price swings, making it a high-stakes quant strategy for experienced traders.

        Vaults using this strategy: `options <https://tradingstrategy.ai/vaults/strategies/options>`__ and `risk premium harvesting <https://tradingstrategy.ai/vaults/strategies/risk-premium-harvest>`__ vaults.

        See also

        - :term:`Volatility`

        - :term:`Trading Strategy Protocol`

        - :term:`Algorithmic trading`

        - :term:`Technical analysis`

        - :term:`Automated trading strategy`

        - :term:`Delta hedged`

        - :term:`Spot market`

        - :term:`Short volatility`

        - :term:`Long volatility`

        - :term:`Options`

    Short volatility

        A short volatility ("short vol") position or :term:`trading strategy` makes money when markets stay calm and loses money when prices move sharply. Its profit falls as :term:`volatility` rises: it earns when realised volatility turns out lower than the volatility priced into options, or simply when prices stay within a range, and it loses when large moves happen. The most direct way to be short volatility is to sell :term:`options`; the mechanics are described under :term:`selling volatility`. Many strategies that never touch an option have the same exposure, so the term describes how a strategy behaves, not only which instruments it trades. The opposite exposure is :term:`long volatility`.

        The profile resembles selling insurance: frequent small gains from collecting a premium, and rare large losses when the insured event happens. In option terms the position has negative gamma, also called being short convexity: the payoff is concave, so losses accelerate as the move grows. Returns are negatively skewed with a fat left tail, the losses tend to arrive together with market crashes and liquidity crises, and a long calm track record can show a high :term:`Sharpe` ratio and a small :term:`maximum drawdown` until the first large move. Traders describe this as "picking up pennies in front of a steamroller". Short volatility is not the same as being short the asset: a :term:`delta neutral` position can be long or short volatility depending on its gamma.

        Short volatility strategies are paid because many investors want protection against large moves and pay for it. Option implied volatility has historically been higher on average than the volatility that followed. Sellers of options and variance swaps collect this gap, called the volatility or variance risk premium, in exchange for crash risk (Carr and Wu 2009; Bakshi and Kapadia 2003).

        **Typical short volatility strategies**

        - *Option selling*: covered calls, cash-secured puts, short straddles and strangles, iron condors and option-writing vaults. See :term:`selling volatility`.

        - *Short volatility products*: short VIX futures, short variance swaps and inverse volatility exchange-traded products. The XIV inverse VIX note lost most of its value on 5 February 2018, when the VIX more than doubled in a day, and was then terminated.

        - *Market making and liquidity provision*: a :term:`market making` strategy or an AMM :term:`liquidity provider` sells immediacy and loses to informed traders on large moves. An AMM position is short gamma, which shows up as :term:`impermanent loss` and :term:`loss-versus-rebalancing <Loss-Versus-Rebalancing (LVR)>`; trading fees are the premium (Milionis et al. 2022). Market-making vaults such as a :term:`Hyperliquid Provider Vault` have the same profile.

        - *Mean reversion and statistical arbitrage*: :term:`mean reversion` and :term:`statistical arbitrage` strategies buy dips and sell rallies, earning while prices oscillate and losing when a move keeps going instead of reverting.

        - *Carry and basis trades*: currency carry trades, :term:`cash and carry` and :term:`funding rate` harvesting earn a steady yield in calm markets and lose in sudden unwinds, funding reversals or liquidations of the hedge leg. Brunnermeier, Nagel and Pedersen (2008) show that currency carry returns carry crash risk.

        - *Merger and risk arbitrage*: Mitchell and Pulvino (2001) find that merger arbitrage returns resemble those of selling uncovered index put options: small gains in flat and rising markets, large losses in sharp declines.

        - *Leveraged yield*: :term:`recursive looping` and other leveraged lending positions earn a spread while prices are stable and face :term:`liquidation` in sharp moves.

        - *Cross-sectional momentum after panics*: Daniel and Moskowitz (2016) show that after bear markets the short side of a momentum portfolio behaves like a short call option, which makes the strategy short volatility in rebounds. See :term:`momentum crash`.

        Hidden short volatility can be spotted by checking whether a strategy's returns are negatively skewed, whether its worst periods coincide with spikes in implied volatility indices such as VIX or :term:`DVOL`, and whether its returns plotted against the market's form a concave shape. Tail measures such as :term:`expected shortfall` and :term:`risk of ruin` describe the risk better than volatility or the Sharpe ratio.

        Vault strategy categories with this profile include `options <https://tradingstrategy.ai/vaults/strategies/options>`__, `risk premium harvesting <https://tradingstrategy.ai/vaults/strategies/risk-premium-harvest>`__, `market making <https://tradingstrategy.ai/vaults/strategies/market-making>`__, `liquidity provider <https://tradingstrategy.ai/vaults/strategies/liquidity-provider>`__, `mean reversion <https://tradingstrategy.ai/vaults/strategies/mean-reversion>`__, `statistical arbitrage <https://tradingstrategy.ai/vaults/strategies/statistical-arbitrage>`__, `carry trade <https://tradingstrategy.ai/vaults/strategies/carry-trade>`__, `funding rate arbitrage <https://tradingstrategy.ai/vaults/strategies/funding-rate-arbitrage>`__, `lending looping <https://tradingstrategy.ai/vaults/strategies/lending-looping>`__, `grid trading <https://tradingstrategy.ai/vaults/strategies/grid-trading>`__ and `martingale-like <https://tradingstrategy.ai/vaults/strategies/martingale-like>`__ vaults. See also :term:`martingale strategy` and :term:`grid trading`.

        Literature and references:

        - Peter Carr and Liuren Wu, `Variance Risk Premiums <https://doi.org/10.1093/rfs/hhn038>`__, *Review of Financial Studies* 22(3), 2009.

        - Gurdip Bakshi and Nikunj Kapadia, `Delta-Hedged Gains and the Negative Market Volatility Risk Premium <https://doi.org/10.1093/rfs/hhg002>`__, *Review of Financial Studies* 16(2), 2003.

        - Joshua D. Coval and Tyler Shumway, `Expected Option Returns <https://doi.org/10.1111/0022-1082.00352>`__, *Journal of Finance* 56(3), 2001.

        - Roni Israelov and Lars N. Nielsen, `Covered Calls Uncovered <https://doi.org/10.2469/faj.v71.n6.1>`__, *Financial Analysts Journal* 71(6), 2015.

        - Mark Mitchell and Todd Pulvino, `Characteristics of Risk and Return in Risk Arbitrage <https://doi.org/10.1111/0022-1082.00401>`__, *Journal of Finance* 56(6), 2001.

        - Markus K. Brunnermeier, Stefan Nagel and Lasse H. Pedersen, `Carry Trades and Currency Crashes <https://doi.org/10.1086/593088>`__, *NBER Macroeconomics Annual* 23, 2008.

        - Kent Daniel and Tobias J. Moskowitz, `Momentum Crashes <https://doi.org/10.1016/j.jfineco.2015.12.002>`__, *Journal of Financial Economics*, 2016.

        - Jason Milionis, Ciamac C. Moallemi, Tim Roughgarden and Anthony Lee Zhang, `Automated Market Making and Loss-Versus-Rebalancing <https://arxiv.org/abs/2208.06046>`__, 2022.

        - Nassim Nicholas Taleb, *Dynamic Hedging: Managing Vanilla and Exotic Options*, Wiley, 1997.

        See also

        - :term:`Long volatility`

        - :term:`Selling volatility`

        - :term:`Volatility`

        - :term:`Options`

        - :term:`DVOL`

        - :term:`Gamma hedged`

        - :term:`Delta neutral`

        - :term:`Market making`

        - :term:`Liquidity provision`

        - :term:`Impermanent loss`

        - :term:`Mean reversion`

        - :term:`Cash and carry`

        - :term:`Funding rate`

        - :term:`Momentum crash`

        - :term:`Expected shortfall`

        - :term:`Drawdown`

        - :term:`Negative convexity`

    Long volatility

        A long volatility ("long vol") position or :term:`trading strategy` gains when prices move sharply or :term:`volatility` rises, and tends to lose a little in calm markets. It takes the other side of :term:`short volatility`: it buys the insurance that short volatility strategies sell. The most direct way to be long volatility is to buy :term:`options`, for example puts or straddles; many strategies that never trade options have the same exposure.

        The profile is convex, with positive gamma: small, steady losses while nothing happens, often called premium bleed or negative carry, and large gains during crashes, squeezes and other extreme moves. Returns are positively skewed. Because sellers of protection earn a risk premium on average, being long volatility on its own usually has a low or negative expected return (Carr and Wu 2009). Its value is the payoff during crises, when most other assets and short volatility strategies lose, so it is used to hedge portfolios and to cut their :term:`drawdowns <drawdown>`.

        **Typical long volatility strategies**

        - *Option buying*: long puts and calls, straddles and strangles, and tail-risk hedging programmes that buy far out-of-the-money puts.

        - *Delta-hedged long options (gamma scalping)*: holding options and trading the underlying to stay :term:`delta hedged`. The position earns when realised volatility exceeds the implied volatility paid for the options. See :term:`gamma hedged`.

        - *Long volatility products*: long VIX futures or calls, long variance swaps and, in crypto, long :term:`DVOL` futures.

        - *Trend-following*: :term:`trend-following` and time-series momentum strategies behave like long volatility. Fung and Hsieh (2001) show that trend-follower returns resemble those of lookback straddles. Moskowitz, Ooi and Pedersen (2012) find that time-series momentum earns its best returns in extreme up and down markets, a pattern they call the "smile". Hurst, Ooi and Pedersen (2017) find that trend-following performed well during most of the largest drawdowns of a 60/40 portfolio over more than a century, often called "crisis alpha". Unlike options, trend-following has to see a move develop before it profits, so it protects better against prolonged sell-offs than against one-day crashes, and it loses in choppy, range-bound markets.

        - *Breakout strategies*: entering when price breaks out of a range, which pays off when ranges give way to large moves and loses on false breakouts.

        Two related ideas are often confused with long volatility. Cross-sectional :term:`momentum` is not reliably long volatility, because it can crash in rebounds after panics; see :term:`momentum crash`. Volatility targeting, as in :term:`volatility-based position sizing`, cuts exposure when volatility rises (Moreira and Muir 2017); it changes position size but does not by itself make a strategy profit from large moves.

        Pairing long and short volatility strategies is a common way to balance a portfolio: the short volatility leg earns in calm periods and the long volatility leg pays off in crises.

        Vaults using related strategies: `trend-following <https://tradingstrategy.ai/vaults/strategies/trend-following>`__ and `options <https://tradingstrategy.ai/vaults/strategies/options>`__ vaults. See also :term:`anti-martingale strategy`.

        Literature and references:

        - William Fung and David A. Hsieh, `The Risk in Hedge Fund Strategies: Theory and Evidence from Trend Followers <https://doi.org/10.1093/rfs/14.2.313>`__, *Review of Financial Studies* 14(2), 2001.

        - Tobias J. Moskowitz, Yao Hua Ooi and Lasse Heje Pedersen, `Time Series Momentum <https://doi.org/10.1016/j.jfineco.2011.11.003>`__, *Journal of Financial Economics* 104(2), 2012.

        - Brian Hurst, Yao Hua Ooi and Lasse Heje Pedersen, `A Century of Evidence on Trend-Following Investing <https://doi.org/10.3905/jpm.2017.44.1.015>`__, *Journal of Portfolio Management* 44(1), 2017.

        - Peter Carr and Liuren Wu, `Variance Risk Premiums <https://doi.org/10.1093/rfs/hhn038>`__, *Review of Financial Studies* 22(3), 2009.

        - Alan Moreira and Tyler Muir, `Volatility-Managed Portfolios <https://doi.org/10.1111/jofi.12513>`__, *Journal of Finance* 72(4), 2017.

        - Nassim Nicholas Taleb, *Dynamic Hedging: Managing Vanilla and Exotic Options*, Wiley, 1997.

        See also

        - :term:`Short volatility`

        - :term:`Volatility`

        - :term:`Options`

        - :term:`DVOL`

        - :term:`Gamma hedged`

        - :term:`Delta hedged`

        - :term:`Trend-following`

        - :term:`Momentum`

        - :term:`Momentum crash`

        - :term:`Drawdown`

        - :term:`Volatility-Based Position Sizing`

        - :term:`Positive convexity`

    Positive convexity

        A position or :term:`trading strategy` has positive convexity when its profit grows faster than the market move that causes it. Plotted against the price of the underlying asset, its value bends upwards: gains speed up as the market moves in its favour, and losses slow down as the market moves against it. Mathematically, the second derivative of value with respect to price (or yield) is positive. The opposite is :term:`negative convexity`.

        The term comes from two places in finance:

        - *Options*: a bought option has positive gamma, the rate at which its delta changes as the underlying moves. A long call becomes more like the underlying as the price rises and less like it as the price falls, so it keeps most of the upside and caps the downside at the premium paid. See :term:`options` and :term:`gamma hedged`.

        - *Bonds*: an ordinary fixed-rate bond gains more when yields fall than it loses when yields rise by the same amount. Bond analysts measure this with convexity, the second-order term after duration.

        Positive convexity benefits from large moves in either direction. By Jensen's inequality, a convex payoff is worth more on average than the payoff of the average move, and the gap grows with :term:`volatility`. This is why positive convexity and :term:`long volatility` describe the same exposure. The benefit is not free. Option buyers pay a premium and lose it through time decay, and bonds with more convexity offer lower yields, because the market prices convexity in. The typical cost is a small, steady loss in calm markets, and the typical return distribution is positively skewed: many small losses and a few large gains.

        **Positive convexity in trading strategies**

        In strategy and :term:`vault` descriptions, "positive convexity" or "+convexity" usually means that the strategy aims to capture large market moves in either direction, without necessarily trading options. The common way to do this is :term:`trend-following`: the strategy goes long in sustained rises and short in sustained declines, so its profit grows with the size of the trend. Fung and Hsieh (2001) show that trend-follower returns resemble those of lookback straddles. Dao, Nguyen, Deremble, Lempérière, Bouchaud and Potters (2016) show that the profit of a trend-following strategy equals the difference between long-term and short-term realised variance, which makes it convex in the trend-filter time scale. Man Group (2022) compares trend-following with rolling straddles on the S&P 500 and finds that straddles are more convex over one month, while trend is more convex over three months and costs less.

        Strategy-based convexity differs from option convexity in three ways:

        - It depends on the price path. A trend-follower profits from a move that builds over its look-back window, not from a sudden jump. A one-day crash can hit it before it has turned short.

        - It shows only at the strategy's own time scale. A six-month trend system can look convex on quarterly returns and linear on daily ones.

        - It loses in choppy, range-bound markets, where it keeps entering and exiting on false signals. This is its version of option premium.

        Other ways to build convex exposure are :term:`stop losses <stop loss>` and :term:`trailing stop losses <trailing stop loss>`, which cut losing trades and keep winning ones, breakout entries and :term:`anti-martingale <anti-martingale strategy>` sizing such as pyramiding, which adds to positions only while they are working.

        **How to check a convexity claim**

        Plot the strategy's returns against the market's returns over the same periods. A convex strategy shows a smile: its best results come in the largest up and down markets (Moskowitz, Ooi and Pedersen 2012). Treynor and Mazuy (1966) test this by adding a squared market-return term to a regression of fund returns on market returns: a positive coefficient means a convex profile. Henriksson and Merton (1981) use an option-like regression with separate up-market and down-market betas. Check the result at several return horizons, and check positive skew and the strategy's results during past crashes. Many small wins and a few large losses point to :term:`negative convexity` instead, whatever the strategy is called.

        Vaults using related strategies: `trend-following <https://tradingstrategy.ai/vaults/strategies/trend-following>`__ and `options <https://tradingstrategy.ai/vaults/strategies/options>`__ vaults.

        Literature and references:

        - William Fung and David A. Hsieh, `The Risk in Hedge Fund Strategies: Theory and Evidence from Trend Followers <https://doi.org/10.1093/rfs/14.2.313>`__, *Review of Financial Studies* 14(2), 2001.

        - Tung-Lam Dao, Trung-Tu Nguyen, Cyril Deremble, Yves Lempérière, Jean-Philippe Bouchaud and Marc Potters, `Tail Protection for Long Investors: Trend Convexity at Work <https://arxiv.org/abs/1607.02410>`__, *Journal of Investment Strategies*, 2016.

        - Man Group, `Creating Portfolio Convexity: Trend Versus Options <https://www.man.com/insights/creating-portfolio-convexity>`__, 2022.

        - Tobias J. Moskowitz, Yao Hua Ooi and Lasse Heje Pedersen, `Time Series Momentum <https://doi.org/10.1016/j.jfineco.2011.11.003>`__, *Journal of Financial Economics* 104(2), 2012.

        - Jack L. Treynor and Kay K. Mazuy, Can Mutual Funds Outguess the Market?, *Harvard Business Review* 44(4), 1966.

        - Roy D. Henriksson and Robert C. Merton, `On Market Timing and Investment Performance. II. Statistical Procedures for Evaluating Forecasting Skills <https://doi.org/10.1086/296144>`__, *Journal of Business* 54(4), 1981.

        - Frank J. Fabozzi, *Bond Markets, Analysis, and Strategies*, Pearson (convexity of bond prices).

        - Nassim Nicholas Taleb, *Dynamic Hedging: Managing Vanilla and Exotic Options*, Wiley, 1997.

        - Nassim Nicholas Taleb, *Antifragile: Things That Gain from Disorder*, Random House, 2012.

        See also

        - :term:`Negative convexity`

        - :term:`Long volatility`

        - :term:`Trend-following`

        - :term:`Anti-martingale strategy`

        - :term:`Options`

        - :term:`Gamma hedged`

        - :term:`Volatility`

        - :term:`Stop loss`

    Negative convexity

        A position or :term:`trading strategy` has negative convexity when its value bends downwards as the market moves: gains slow down or stop as the market moves in its favour, and losses speed up as it moves against it. The second derivative of value with respect to price (or yield) is negative, so the payoff is concave. It is the opposite of :term:`positive convexity` and describes the same exposure as :term:`short volatility`.

        The two textbook examples are:

        - *Sold options*: a sold option has negative gamma. The seller's gain is capped at the premium received, while the loss grows with the size of the move. See :term:`selling volatility`.

        - *Callable bonds and mortgage-backed securities*: when interest rates fall, borrowers refinance and repay early, so the price rises less than an ordinary bond's would; when rates rise, repayments slow and the security behaves like a longer bond just as its price falls. Hanson (2014) shows that investors hedging this mortgage convexity buy and sell government bonds in the direction of the rate move, which amplifies yield moves.

        Investors take negative convexity because they are paid for it. The seller of an option collects a premium, a callable bond pays a higher yield than a non-callable one, and a market maker earns a spread. The result is frequent small gains and rare large losses, a negatively skewed return distribution, and a track record that can look smooth until the first large move. By Jensen's inequality, a concave payoff loses value as :term:`volatility` rises, so the position also loses when the market prices in more risk.

        **Negative convexity in trading strategies and DeFi**

        - *AMM liquidity provision*: the value of a constant-product :term:`liquidity provider` position grows with the square root of the price ratio, a concave function. The loss against holding is :term:`impermanent loss`, and a :term:`CLMM` position is more concave inside its range. Fees are the premium (Milionis et al. 2022).

        - *Option-selling vaults*: covered calls, cash-secured puts and other option-writing strategies.

        - *Market making*, :term:`grid trading`, :term:`mean reversion` and :term:`martingale <martingale strategy>` strategies, which add to positions as the price moves against them.

        - *Leveraged yield and carry*: :term:`recursive looping`, :term:`cash and carry` and :term:`funding rate` harvesting, which earn steadily and face forced unwinds or :term:`liquidation` in sharp moves.

        Dealers and hedgers who are short convexity and :term:`delta hedge <delta hedged>` have to buy as prices rise and sell as they fall. When many hold the same exposure, their hedging adds to the move.

        Negative convexity is found by the same checks as positive convexity: a frown instead of a smile when strategy returns are plotted against market returns, a negative coefficient on the squared market-return term in a Treynor and Mazuy (1966) regression, negative skew, and losses that coincide with spikes in implied volatility. Tail measures such as :term:`expected shortfall` and :term:`risk of ruin` describe the risk better than the :term:`Sharpe` ratio.

        Vault strategy categories with this profile include `options <https://tradingstrategy.ai/vaults/strategies/options>`__, `liquidity provider <https://tradingstrategy.ai/vaults/strategies/liquidity-provider>`__, `market making <https://tradingstrategy.ai/vaults/strategies/market-making>`__, `grid trading <https://tradingstrategy.ai/vaults/strategies/grid-trading>`__, `martingale-like <https://tradingstrategy.ai/vaults/strategies/martingale-like>`__ and `lending looping <https://tradingstrategy.ai/vaults/strategies/lending-looping>`__ vaults.

        Literature and references:

        - Samuel G. Hanson, `Mortgage Convexity <https://doi.org/10.1016/j.jfineco.2014.05.002>`__, *Journal of Financial Economics* 113(2), 2014.

        - Jason Milionis, Ciamac C. Moallemi, Tim Roughgarden and Anthony Lee Zhang, `Automated Market Making and Loss-Versus-Rebalancing <https://arxiv.org/abs/2208.06046>`__, 2022.

        - Peter Carr and Liuren Wu, `Variance Risk Premiums <https://doi.org/10.1093/rfs/hhn038>`__, *Review of Financial Studies* 22(3), 2009.

        - Frank J. Fabozzi, *Bond Markets, Analysis, and Strategies*, Pearson (negative convexity of callable bonds and mortgage-backed securities).

        - Nassim Nicholas Taleb, *Dynamic Hedging: Managing Vanilla and Exotic Options*, Wiley, 1997.

        See also

        - :term:`Positive convexity`

        - :term:`Short volatility`

        - :term:`Selling volatility`

        - :term:`Liquidity provider`

        - :term:`Impermanent loss`

        - :term:`Market making`

        - :term:`Martingale strategy`

        - :term:`Grid trading`

        - :term:`Gamma hedged`

        - :term:`Expected shortfall`

    Martingale strategy

        A martingale strategy increases the size of a position after each loss, so that a single win recovers all earlier losses plus a small profit. The name comes from an 18th-century betting system: double the stake after every lost coin flip, and the first win leaves you one unit ahead. In trading, "martingale" or "martingale-like" describes any :term:`position sizing` rule that adds to a losing position in growing amounts, usually inside a :term:`mean reversion` strategy that expects the price to bounce back.

        A typical trading version places a ladder of buy orders below the current price, each larger than the one before (for example 1.5 to 2 times), and a :term:`take profit` slightly above the average entry price. Each new fill lowers the average entry, so a smaller rebound closes the whole position in profit. Crypto bots, :term:`grid trading` systems and some market-making :term:`vaults <vault>` use this pattern. :term:`Averaging down` is the same idea without the growing size.

        **Why it looks good and why it fails**

        Most price moves partially reverse, so most ladders close in profit. The result is a very high win rate, a smooth :term:`equity curve` and a high :term:`Sharpe` ratio, until a move keeps going. Position size grows geometrically: with doubling, after n losses the total committed is 2ⁿ − 1 units and the next order is 2ⁿ units. A trader who starts with 1% of capital has committed 63% after six losing steps and cannot place the seventh order of 64%. At that point the strategy holds its largest position at its worst price, and with :term:`leverage` it faces :term:`liquidation`. One such event can erase years of small gains.

        The mathematics is unforgiving. In a fair game, no staking system changes the expected profit when capital and time are finite; this follows from Doob's optional stopping theorem. A martingale only reshapes the distribution: many small wins, a rare ruinous loss, and a :term:`risk of ruin` that approaches certainty the longer the strategy runs. Arbitrage pricing theory excludes doubling strategies for the same reason, since with unlimited credit they would be a money machine (Harrison and Kreps 1979). A martingale-like strategy can be profitable only if the underlying signal has a real edge, and then the sizing rule adds tail risk on top of that edge instead of creating it.

        The profile is hidden :term:`short volatility`: steady income in calm, range-bound markets and large losses in strong trends and crashes. :term:`Backtests <backtest>` flatter it, because a short history may contain no move large enough to exhaust the ladder. Goetzmann, Ingersoll, Spiegel and Welch (2007) show that doubling-type strategies can inflate the Sharpe ratio and other performance measures without skill. Brown and Steenbeek (2001) show that Nick Leeson's trading, which brought down Barings Bank in 1995, followed a doubling strategy. Signs to check are a win rate close to 100%, a :term:`Maximum Adverse Excursion (MAE)` that grows with position size, and the distance to liquidation at the deepest ladder level. See :term:`Kelly criterion` for sizing that shrinks after losses and :term:`anti-martingale strategy` for the opposite approach.

        Vaults using this approach: `martingale-like <https://tradingstrategy.ai/vaults/strategies/martingale-like>`__, `grid trading <https://tradingstrategy.ai/vaults/strategies/grid-trading>`__ and `mean reversion <https://tradingstrategy.ai/vaults/strategies/mean-reversion>`__ vaults.

        Literature and references:

        - J. L. Doob, *Stochastic Processes*, Wiley, 1953.

        - Lester E. Dubins and Leonard J. Savage, *How to Gamble If You Must: Inequalities for Stochastic Processes*, McGraw-Hill, 1965.

        - J. Michael Harrison and David M. Kreps, `Martingales and Arbitrage in Multiperiod Securities Markets <https://doi.org/10.1016/0022-0531(79)90043-7>`__, *Journal of Economic Theory* 20(3), 1979.

        - Stephen J. Brown and Onno W. Steenbeek, `Doubling: Nick Leeson's Trading Strategy <https://doi.org/10.1016/S0927-538X(01)00004-X>`__, *Pacific-Basin Finance Journal* 9(2), 2001.

        - William Goetzmann, Jonathan Ingersoll, Matthew Spiegel and Ivo Welch, `Portfolio Performance Manipulation and Manipulation-proof Performance Measures <https://doi.org/10.1093/rfs/hhm025>`__, *Review of Financial Studies* 20(5), 2007.

        See also

        - :term:`Anti-martingale strategy`

        - :term:`Averaging down`

        - :term:`Grid trading`

        - :term:`Kelly criterion`

        - :term:`Mean reversion`

        - :term:`Short volatility`

        - :term:`Position sizing`

        - :term:`Risk of ruin`

        - :term:`Maximum Adverse Excursion (MAE)`

        - :term:`Maximum drawdown`

        - :term:`Liquidation`

        - :term:`Stop loss`

    Anti-martingale strategy

        An anti-martingale strategy, also called a reverse martingale, increases position size after gains and reduces it after losses. It is the opposite of a :term:`martingale strategy`. In trading the best-known form is pyramiding: adding to a winning position as the price moves in its favour, often while moving a :term:`trailing stop loss` up behind it.

        Because exposure grows only when the trade is working, losses are taken on small positions and gains on large ones. The result is many small losses, a low win rate and occasional large wins: a convex profile, similar to :term:`long volatility`. It fits :term:`trend-following` and breakout strategies, where a few long trends pay for many false starts. The costs are a worse average entry price as the position grows, and giving back profit when a trend reverses sharply after the last addition.

        Sizing as a fixed fraction of current equity is also anti-martingale, because the amount at risk grows with the account after wins and shrinks after losses. This includes fixed fractional sizing, the :term:`Kelly criterion` and :term:`volatility-based position sizing`. Shrinking after losses keeps the :term:`risk of ruin` low, where a martingale drives it towards certainty.

        Vaults using this approach: `trend-following vaults <https://tradingstrategy.ai/vaults/strategies/trend-following>`__.

        Literature and references:

        - Ralph Vince, *The Mathematics of Money Management: Risk Analysis Techniques for Traders*, Wiley, 1992.

        - Van K. Tharp, *Trade Your Way to Financial Freedom*, 2nd edition, McGraw-Hill, 2006.

        - William Fung and David A. Hsieh, `The Risk in Hedge Fund Strategies: Theory and Evidence from Trend Followers <https://doi.org/10.1093/rfs/14.2.313>`__, *Review of Financial Studies* 14(2), 2001.

        See also

        - :term:`Martingale strategy`

        - :term:`Kelly criterion`

        - :term:`Trend-following`

        - :term:`Long volatility`

        - :term:`Position sizing`

        - :term:`Trailing stop loss`

        - :term:`Momentum`

    Pyramiding

        See :term:`anti-martingale strategy`.

    Grid trading

        Grid trading is a :term:`trading strategy` that places buy and sell :term:`limit orders <limit order>` at preset price intervals above and below a reference price, forming a grid. Each time the price falls one step, the grid buys; each time it rises one step, it sells. Every completed down-and-up step earns the grid spacing as profit, without any forecast of direction. Grid bots are common on crypto exchanges, on both the :term:`spot market` and :term:`perpetual futures <perpetual future>`.

        A grid earns while the price oscillates inside its range. The risk is a move out of the range. In a sustained fall the grid keeps buying and ends up holding its largest inventory at a loss; in a sustained rise a spot grid sells out early and misses the move, and a short or neutral futures grid accumulates a losing short. The profile is :term:`short volatility`, like an AMM :term:`liquidity provider`: steady income from range-bound trading against exposure to trends and breakouts. A :term:`CLMM` liquidity position is in effect a continuous grid, and grid profits net of inventory losses compare to trading fees net of :term:`impermanent loss`.

        Chen, Chen and Jang (2025) show that under simple assumptions the expected return of a traditional grid is essentially zero, and propose a variant that resets the grid dynamically. The practical conclusion is that a grid's profit depends on choosing the range, the spacing relative to :term:`volatility` and trading fees, and the rule for what to do when price leaves the range.

        Variants differ in how they size orders. An equal-size grid is a form of :term:`mean reversion` and :term:`market making`. A grid whose buy orders grow as the price falls is a :term:`martingale strategy`. With :term:`leverage`, the lowest grid level has to sit above the :term:`liquidation` price for the whole inventory. Grid trading is unrelated to :term:`grid search`, which is a method for optimising strategy parameters.

        Vaults using this approach: `grid trading <https://tradingstrategy.ai/vaults/strategies/grid-trading>`__, `martingale-like <https://tradingstrategy.ai/vaults/strategies/martingale-like>`__ and `market making <https://tradingstrategy.ai/vaults/strategies/market-making>`__ vaults.

        Literature and references:

        - Kai-Yuan Chen, Kai-Hsin Chen and Jyh-Shing Roger Jang, `Dynamic Grid Trading Strategy: From Zero Expectation to Market Outperformance <https://arxiv.org/abs/2506.11921>`__, 2025.

        - Jason Milionis, Ciamac C. Moallemi, Tim Roughgarden and Anthony Lee Zhang, `Automated Market Making and Loss-Versus-Rebalancing <https://arxiv.org/abs/2208.06046>`__, 2022.

        See also

        - :term:`Martingale strategy`

        - :term:`Averaging down`

        - :term:`Mean reversion`

        - :term:`Market making`

        - :term:`Short volatility`

        - :term:`Limit order`

        - :term:`CLMM`

        - :term:`Impermanent loss`

        - :term:`Liquidity provision`

    Averaging down

        Averaging down means buying more of an asset after its price has fallen below your entry, which lowers the average entry price of the position. For example, buying one unit at 100 and another at 80 gives an average of 90, so the position breaks even at 90 instead of 100. For a short position the mirror image is adding as the price rises.

        Automated versions are sold as "DCA bots" on crypto trading platforms: after an initial order, the bot places further "safety orders" each time the price drops by a set step, then closes everything at a :term:`take profit` above the average entry. This is not the same as :term:`dollar cost averaging <Dollar cost averaging (DCA)>` in the investing sense, which buys a fixed amount on a time schedule whatever the price does. A DCA bot adds only to a losing position, and when each safety order is larger than the last it is a :term:`martingale strategy`.

        Averaging down improves the break-even price at the cost of a larger position in an asset that is moving against you. It pays when prices revert, which is why it appears inside :term:`mean reversion` strategies, and it loses most when a fall continues: the position is largest at the bottom. Without a limit on the number of additions and a :term:`stop loss` or maximum loss for the whole position, the tail risk is that of :term:`short volatility`.

        Discretionary traders are also drawn to it for psychological reasons. Investors tend to hold losing positions too long and sell winners too early, a pattern called the disposition effect (Shefrin and Statman 1985; Odean 1998), and adding to a loser postpones realising the loss. Averaging down as a planned rule with a fixed budget, as in scaling into a value position, differs from adding to avoid admitting a mistake.

        Vaults using this approach: `martingale-like <https://tradingstrategy.ai/vaults/strategies/martingale-like>`__ and `mean reversion <https://tradingstrategy.ai/vaults/strategies/mean-reversion>`__ vaults.

        Literature and references:

        - Hersh Shefrin and Meir Statman, `The Disposition to Sell Winners Too Early and Ride Losers Too Long: Theory and Evidence <https://doi.org/10.1111/j.1540-6261.1985.tb05002.x>`__, *Journal of Finance* 40(3), 1985.

        - Terrance Odean, `Are Investors Reluctant to Realize Their Losses? <https://doi.org/10.1111/0022-1082.00072>`__, *Journal of Finance* 53(5), 1998.

        See also

        - :term:`Martingale strategy`

        - :term:`Grid trading`

        - :term:`Dollar cost averaging (DCA)`

        - :term:`Mean reversion`

        - :term:`Short volatility`

        - :term:`Position sizing`

        - :term:`Stop loss`

        - :term:`Maximum Adverse Excursion (MAE)`

    DCA bot

        See :term:`averaging down`.

    Kelly criterion

        The Kelly criterion is a :term:`position sizing` formula that gives the fraction of capital to risk on each bet or trade in order to maximise the long-run growth rate of the capital. John L. Kelly Jr. derived it at Bell Labs in 1956, and Edward O. Thorp applied it to blackjack and then to investing.

        For a bet that wins with probability p and pays b units per unit staked, the Kelly fraction is f* = p − (1 − p) / b. With a 55% chance of winning an even-money bet (b = 1), f* = 0.55 − 0.45 = 0.10, so the bet is 10% of current capital. For a trading strategy with normally distributed returns, the equivalent is f* = μ / σ², the expected excess return divided by the :term:`variance` of returns, which is the optimal :term:`leverage`. With no edge the formula gives zero: do not bet.

        Because the stake is a fraction of current capital, it shrinks after losses and grows after gains. Kelly sizing is therefore an :term:`anti-martingale strategy`, and under its assumptions it never loses the whole capital, unlike a :term:`martingale strategy`. Betting more than Kelly lowers long-run growth and raises :term:`drawdowns <drawdown>`; betting twice the Kelly fraction reduces the growth rate to about zero.

        In practice the inputs are estimates, and overestimating the edge leads to overbetting. Full Kelly also produces deep drawdowns even with correct inputs. Most practitioners use fractional Kelly, commonly half, which gives about three quarters of the growth rate with half the volatility (Thorp 2006; MacLean, Thorp and Ziemba 2011). The formula assumes the return distribution is known and stable, and that losses are bounded as modelled. It is unsafe for strategies with rare large losses, such as :term:`short volatility`, where a short sample understates the tail and Kelly recommends too much leverage.

        Literature and references:

        - J. L. Kelly Jr., `A New Interpretation of Information Rate <https://doi.org/10.1002/j.1538-7305.1956.tb03809.x>`__, *Bell System Technical Journal* 35(4), 1956.

        - Edward O. Thorp, `The Kelly Criterion in Blackjack, Sports Betting, and the Stock Market <https://doi.org/10.1016/B978-044453248-0.50015-0>`__, in *Handbook of Asset and Liability Management*, Elsevier, 2006.

        - Leonard C. MacLean, Edward O. Thorp and William T. Ziemba (editors), `The Kelly Capital Growth Investment Criterion: Theory and Practice <https://doi.org/10.1142/7598>`__, World Scientific, 2011.

        See also

        - :term:`Position sizing`

        - :term:`Anti-martingale strategy`

        - :term:`Martingale strategy`

        - :term:`Risk of ruin`

        - :term:`Leverage`

        - :term:`Volatility-Based Position Sizing`

        - :term:`Drawdown`

        - :term:`Sharpe`

    Automatic deleverage

        In cryptocurrency :term:`perpetual futures trading <perpetual future>`, "automatic deleverage" (often abbreviated as ADL or auto-deleverage) refers to a risk management mechanism implemented by exchanges to prevent systemic losses when a trader's position becomes bankrupt and the platform's insurance fund cannot fully absorb the resulting shortfall. This typically occurs in :term:`highly volatile <volatility>` markets where liquidations happen at prices worse than the bankruptcy price, leading to uncovered losses.

        **How ADL works**

        1. **Triggering ADL**: When a position is liquidated but cannot be closed at or better than its bankruptcy price (the price at which the position's value equals zero after accounting for margin and fees), the exchange's insurance fund steps in to cover the difference. If multiple such events deplete the fund below a certain threshold (e.g., when the fund's balance plus the liquidated position's unrealized P&L and margin ≤ 0), ADL is activated as a last resort to restore the fund.

        2. **Ranking and Selection**: Profitable positions on the opposite side of the liquidated trade (e.g., longs if a short is bankrupt, or vice versa) are ranked for deleveraging. Ranking is typically based on a combination of profit percentage and leverage, prioritizing the most profitable and highly leveraged positions. For example:
           - On some platforms, it's calculated as Leveraged Returns = Position P&L (%) × Position Margin Rate (for isolated margin positions in profit).
           - On others, it's Leverage PnL% = Position's PnL% × Effective Leverage, with higher positive values deleveraged first.
           Exchanges often display an ADL indicator (e.g., 1-5 lights) to warn users of their risk level based on this ranking.

        3. **Execution**: Selected positions are partially or fully closed at the bankruptcy price of the liquidated position, with the proceeds contributing to the insurance fund. This offsets the losses without the exchange bearing them. Active orders on affected positions are canceled, and traders are notified via email or app. Fees may apply, such as maker fees for the deleveraged trader.

        **Risks and considerations**

        ADL can shock even experienced traders by forcibly reducing winning positions, potentially locking in profits prematurely or at unfavorable prices. It amplifies risks in crypto's 24/7, high-volatility environment, where flash crashes can trigger mass liquidations. To mitigate, traders can use lower leverage, monitor ADL indicators, or employ hedging strategies (e.g., :term:`delta-neutral <delta hedged>` across :term:`spot markets <spot market>` and futures), which may lower ranking priority. While rare, ADL events have occurred during major market moves, like crypto crashes, affecting platforms such as Bybit, OKX, Binance, and others.

        See also

        - :term:`Perpetual future`

        - :term:`Volatility`

        - :term:`Trading strategy`

        - :term:`Market neutral strategy`

        - :term:`Delta hedged`

    Cascading liquidation

        Cascading liquidation, also known as a liquidation cascade, refers to a chain reaction in cryptocurrency markets where an initial wave of forced position closures triggers further :term:`liquidations <liquidation>`, often resulting in rapid and amplified price declines. This phenomenon is particularly prevalent in leveraged trading environments, such as :term:`perpetual futures <perpetual future>` or :term:`margin trading` on crypto exchanges, where traders borrow funds to amplify their positions. When the market moves against these positions (e.g., a sharp price drop for long positions), accounts fall below required margin levels, prompting automated liquidations to repay borrowed funds. The selling pressure from these closures pushes prices even lower, hitting more liquidation thresholds and creating a self-reinforcing downward spiral.

        ** How cascading liquidations occur**

        1. **Initial Trigger**: A market event, such as negative news, regulatory announcements, or a sudden sell-off, causes prices to drop. Highly leveraged positions (e.g., 10x or higher) are the first to hit liquidation prices, where the exchange force-sells the collateral.

        2. **Domino Effect**: The forced sales increase supply in the market, driving prices down further. This activates liquidations for positions with slightly higher thresholds, compounding the sell-off. In extreme cases, this can lead to flash crashes, where prices plummet temporarily before recovering.

        3. **Market-Wide Impact**: Cascades often spread beyond a single asset due to correlations in crypto (e.g., Bitcoin's drop affecting altcoins). They are more common in bear markets with low confidence, high speculation, and over-leveraged participants. Exchanges may implement mechanisms like insurance funds or :term:`auto-deleverage <Automatic deleverage>` to mitigate systemic risks, but these aren't always sufficient during high volatility.

        ### Risks and Consequences
        - Heightened :term:`volatility`: Rapid price swings can erode market confidence and lead to broader instability.
        - Massive losses: Traders face not just position closures but also slippage (worse execution prices) and fees, potentially wiping out accounts.
        - Systemic fffects: In interconnected markets, one cascade can trigger others, as seen in events like the 2020 "Crypto Black Thursday" (Bitcoin's value halved amid COVID-19 panic) or the 2021 Bitcoin crash from $60,000 to $30,000 due to regulatory fears.

        **Prevention strategies**

        To avoid being caught in a cascade, traders can:
        - Use lower :term:`leverage` to increase buffer against price swings.
        - Set :term:`stop loss` orders to exit positions before liquidation thresholds.
        - Monitor :term:`open interest`, :term:`funding rates <funding rate>`, and market news for signs of over-leveraging.
        - Diversify across assets and maintain sufficient account balances to handle margin calls.

        While cascading liquidations highlight the risks of crypto's 24/7, high-leverage ecosystem, they also create opportunities for contrarian traders who anticipate rebounds after the dust settles in the form of "buy the dip" :term:`trading strategies <trading strategy>`.

        See also

        - :term:`Perpetual future`

        - :term:`Volatility`

        - :term:`Liquidation`

        - :term:`Leverage`

        - :term:`Stop loss`

        - :term:`Automatic deleverage`

    Recursive looping

        Recursive looping means borrowing against an investment and reinvesting the borrowed money, potentially repeating the process to increase the position.
        The investment serves as :term:`collateral`, assets pledged to secure a loan from lenders through a :term:`lending protocol`.
        The borrower owes those lenders money; they are not borrowing from themselves.

        This creates :term:`leverage`: a larger investment than the investor's own money could buy.
        A vault may automate buying assets, pledging them, borrowing and reinvesting.
        Returns depend on income from the entire investment minus interest on the debt and other costs.

        **Hypothetical example**

        Suppose an investor supplies 100 USDC and borrows a further 200 USDC to hold 300 USDC worth of investments for one year.
        If the investments earn 5%, they generate 15 USDC; if borrowing costs 3% on the 200 USDC debt, interest costs 6 USDC.
        The remaining 9 USDC is a 9% return on the investor's 100 USDC, before fees.

        If borrowing instead costs 8% for that year, interest is 16 USDC, leaving a 1 USDC loss even though the investments earned income.
        These simplified figures assume unchanged asset prices and balances, simple annual interest, no compounding and no fees; they are not current rates or an offer.
        A 10% fall in the investment's price would separately lose 30 USDC, or 30% of the investor's original money, before interest and fees.

        Borrowing rates, collateral prices and market rules can change the outcome.
        Insufficient collateral can trigger :term:`liquidation`, and limited :term:`liquidity` can make repaying debt or selling investments difficult.
        Price-feed errors and software failures can also cause losses.

        See `Morpho's variable-rate market documentation <https://docs.morpho.org/learn/concepts/blue/>`__ for the underlying lending mechanics, and :term:`principal token` for an example of buying a token below its redemption value.

        See also :term:`decentralised finance`.

    FreqTrade

        FreqTrade is a popualr open-source :term:`algorithmic trading` software written in :term:`Python` for cryptocurrency markets. It allows users to develop, :term:`backtest`, and deploy automated trading strategies across multiple exchanges.

        FreqTrade supports various order types, risk management features, and technical indicators, making it a versatile tool for both novice and experienced traders looking to implement systematic trading approaches in the crypto space.

        FreqTrade is based on :term:`CCXT` connector.

        See also

        - :term:`Algorithmic trading`

        - :term:`Python`

        - :term:`CCXT`

        - :term:`DEX`

        - :term:`Backtest`

    Mainnet fork

        A mainnet fork is a local copy of a live blockchain's state used for development and testing.
        By forking mainnet, developers get a local :term:`EVM` environment that mirrors the real chain -
        including all deployed :term:`smart contracts <smart contract>`, token balances, and protocol state -
        without spending real assets or affecting production systems.

        Mainnet forks are essential for:

        - Testing :term:`smart contract` interactions against real protocol deployments (e.g. swapping on :term:`Uniswap`, borrowing on Aave)

        - Simulating complex :term:`DeFi <decentralised finance>` transactions before executing them onchain

        - Debugging failed transactions by replaying them locally

        - Developing trading strategies that interact with live :term:`liquidity` pools

        The most common tool for creating mainnet forks is
        `Anvil <https://book.getfoundry.sh/reference/anvil/>`__,
        part of the `Foundry <https://book.getfoundry.sh/>`__ toolkit for :term:`EVM` development.
        Anvil spins up a local :term:`JSON-RPC` node that fetches and caches state from a remote RPC endpoint.
        Other tools include Hardhat Network and Ganache (deprecated).

        A typical Anvil mainnet fork command:

        .. code-block:: shell

            anvil --fork-url https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY

        This starts a local node at ``http://localhost:8545`` with the full Ethereum mainnet state
        available for read and write operations.

        See also

        - :term:`EVM`

        - :term:`Smart contract`

        - :term:`JSON-RPC`

        - :term:`Fork`

        - :term:`Decentralised finance`

        - :term:`Liquidity`

    Ulcer Index

        The Ulcer Index (UI) is a downside-risk measure that quantifies the depth and
        persistence of percentage :term:`drawdowns <drawdown>` from earlier highs.
        Peter Martin developed it in 1987; he and Byron McCann first described it in
        their 1989 book *The Investor's Guide to Fidelity Funds*. Its name reflects
        the investor discomfort associated with a deep or prolonged loss.

        Unlike standard deviation, which treats gains and losses symmetrically, UI
        only increases when the measured value is below a previous high. It is the
        root mean square of percentage drawdowns: squaring gives deep drawdowns more
        weight, and a drawdown that persists over several observations contributes at
        each observation. A lower UI therefore indicates a less severe history of
        drawdown over the chosen sample. UI is useful when upside :term:`volatility`
        is not considered a risk, such as in evaluating a long-only investment or a
        capital-preservation strategy.

        UI is complementary to the :term:`Calmar ratio` and :term:`maximum drawdown`.
        Those measures are driven by one worst peak-to-trough episode, whereas UI
        incorporates every drawdown observation in its measurement window. This does
        not make UI immune to short or unrepresentative histories: the look-back
        period, sampling frequency, and whether the sample includes stressed markets
        can all materially affect it.

        **Formula**

        .. code-block:: text

            D_i = 100 × (P_i / max(P_{i-N+1}, ..., P_i) - 1)
            UI_N = sqrt((D_{i-N+1}² + ... + D_i²) / N)

        Here ``P_i`` is the price or portfolio value at observation *i*, ``D_i`` is
        its percentage drawdown, and *N* is the look-back length. This is the common
        rolling-indicator implementation: each drawdown is measured against the
        highest value in its own preceding *N*-period window, then the most recent
        *N* squared drawdowns are averaged. A portfolio-analysis implementation may
        instead use the running high from the start of a fixed evaluation period;
        reports should state which convention, frequency, and look-back were used.
        For an investment comparison, use the same dates and total-return series for
        every asset, including distributions, fees, costs, and slippage where
        applicable.

        **Pros**

        - Captures both depth and persistence of drawdowns in a single number
        - Uses all drawdown observations rather than only the worst episode
        - Penalises large drawdowns more heavily than small ones
        - Focuses on downside only, unlike standard deviation

        **Cons**

        - Sensitive to the look-back, sampling frequency, and price or total-return series chosen
        - Has no universal "good" threshold; values are comparable only when calculated consistently
        - Does not directly estimate loss probabilities or :term:`tail risk <Expected shortfall>`

        Literature and references:

        - Peter G. Martin, `Ulcer Index and UPI Measure Investment Risk and Risk-Adjusted Performance <https://www.tangotools.com/ui/ui.htm>`__.

        - `Ulcer Index on StockCharts <https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/ulcer-index>`__.

        See also

        - :term:`Martin ratio`

        - :term:`Drawdown`

        - :term:`Maximum Drawdown`

        - :term:`Calmar ratio`

        - :term:`Risk-adjusted return`

        - :term:`Sortino`

        - :term:`Sharpe`

    Martin ratio

        The Martin ratio, also called the Ulcer Performance Index (UPI), is a
        :term:`risk-adjusted return` measure. It divides an investment's excess return
        by its :term:`Ulcer Index`, using drawdown severity as the risk measure rather
        than total standard deviation (as in the :term:`Sharpe` ratio) or downside
        deviation (as in the :term:`Sortino` ratio). Peter Martin introduced the
        measure alongside UI.

        A higher Martin ratio indicates more excess return for each unit of measured
        drawdown risk. Because UI incorporates the depth and persistence of all
        drawdown observations in the selected window, the ratio penalises a strategy
        that remains below prior highs more than one that quickly recovers from a
        similar decline. It is therefore a useful complement to the :term:`Calmar ratio`,
        whose denominator is only the single worst :term:`maximum drawdown`.
        It does not, however, eliminate the need for adequate history or a consistent
        calculation window.

        **Formula**

        .. code-block:: text

            Martin ratio = (R_p - R_f) / UI

        ``R_p`` is the portfolio's total return, ``R_f`` is the return on the chosen
        :term:`risk-free rate` investment, and ``UI`` is the Ulcer Index. The return
        and risk-free rate must use the same evaluation period and annualisation
        convention; the UI must be calculated from the same period's value series.
        Comparisons are meaningful only when all candidates use the same dates,
        frequency, return treatment, and UI convention.

        **Pros**

        - Relates excess return to both the depth and persistence of drawdowns
        - Uses all drawdown observations, not just the single worst episode
        - Complements variance-based measures such as :term:`Sharpe` and :term:`Sortino`
        - Easy to calculate once the :term:`Ulcer Index` is available

        **Cons**

        - Sensitive to the UI look-back, sampling frequency, and return convention
        - A high value can reflect an unusually benign sample that omitted a major drawdown
        - Less widely reported than :term:`Sharpe` or :term:`Sortino`

        Literature and references:

        - Peter G. Martin, `Ulcer Index and UPI Measure Investment Risk and Risk-Adjusted Performance <https://www.tangotools.com/ui/ui.htm>`__.

        - `Ulcer function and Martin-ratio example in thinkorswim <https://toslc.thinkorswim.com/center/reference/thinkScript/Functions/Tech-Analysis/Ulcer>`__.

        See also

        - :term:`Ulcer Index`

        - :term:`Sharpe`

        - :term:`Sortino`

        - :term:`Calmar ratio`

        - :term:`Risk-adjusted return`

        - :term:`Maximum Drawdown`

    Expected shortfall

        Expected Shortfall (ES), also known as Conditional Value at Risk (CVaR), Average Value at Risk (AVaR), or Expected Tail Loss (ETL), is a :term:`risk-adjusted return` measure that quantifies the average loss in the worst *q*% of scenarios. While Value at Risk (VaR) answers "what is the most I can lose at a given confidence level?", Expected Shortfall goes further and asks "if losses exceed that VaR threshold, how bad are they on average?" This makes it a true :term:`tail risk <volatility>` measure — it looks beyond the cliff edge rather than merely identifying where it is.

        Expected Shortfall is a *coherent* risk measure, meaning it satisfies the mathematical properties of sub-additivity, monotonicity, positive homogeneity, and translation invariance. VaR, by contrast, is not sub-additive: two portfolios can each have acceptable VaR individually, yet their combination can have a worse VaR than the sum of the parts. This theoretical superiority is one reason the Basel Committee's Fundamental Review of the Trading Book (FRTB) framework shifted bank capital requirements from VaR at 99% to Expected Shortfall at the 97.5% confidence level.

        For algorithmic :term:`trading strategy` evaluation, a useful derived metric is the *Return-to-CVaR ratio* — the annualised return divided by the Expected Shortfall at a chosen quantile (typically 95% or 99%). This ratio directly measures how much return a strategy earns per unit of tail risk assumed, and it is far more informative than raw :term:`Sharpe` for strategies with skewed or fat-tailed return distributions. Strategies that look attractive on a Sharpe basis can reveal hidden fragility when measured against CVaR, because occasional catastrophic losses drag the Expected Shortfall up even if day-to-day volatility appears benign.

        **Formula**

        .. code-block:: text

            ES_α = -(1 / (1-α)) × ∫ from α to 1 of VaR_γ dγ

        In discrete terms: sort returns from worst to best, take the worst (1−α)% of them, and compute their average. For example, ES at the 95% level is the average of the worst 5% of returns.

        **Pros**

        - Captures the severity of tail losses, not just their threshold
        - Coherent risk measure (sub-additive), unlike VaR
        - Adopted by Basel FRTB for bank capital requirements
        - Return-to-CVaR ratio is more informative than :term:`Sharpe` for fat-tailed strategies

        **Cons**

        - Requires more data than VaR to estimate accurately, especially at extreme quantiles
        - Harder to :term:`backtest` reliably because tail events are rare by definition
        - Estimation can be sensitive to distributional assumptions (historical vs. parametric vs. Monte Carlo)
        - Less intuitive to communicate to non-technical stakeholders than simple drawdown metrics

        `Expected Shortfall on Wikipedia <https://en.wikipedia.org/wiki/Expected_shortfall>`__.

        `Man Group — Covering Your Tail: The Case for Expected Shortfall <https://www.man.com/insights/covering-your-tail-expected-shortfall>`__.

        `QuantInsti — CVaR calculation in Python and Excel <https://blog.quantinsti.com/cvar-expected-shortfall/>`__.

        See also

        - :term:`Sharpe`

        - :term:`Sortino`

        - :term:`Maximum Drawdown`

        - :term:`Risk-adjusted return`

        - :term:`Volatility`

        - :term:`Drawdown`

        - :term:`Trading strategy`

        - :term:`Backtest`

    Probabilistic Sharpe ratio

        The Probabilistic Sharpe Ratio (PSR), introduced by Marcos López de Prado in 2012, computes the probability that a strategy's true :term:`Sharpe` ratio exceeds a given benchmark threshold, accounting for the uncertainty inherent in finite samples. A raw Sharpe of 1.5 means nothing if it was measured over 20 trades with heavy-tailed returns — PSR quantifies exactly how confident you should be that the observed Sharpe is not a statistical fluke. This makes it an essential diagnostic for anyone evaluating :term:`backtest` results or comparing :term:`trading strategy` candidates.

        The key insight is that the standard error of the Sharpe ratio depends not only on the sample size but also on the skewness and kurtosis of returns. Strategies with negative skew (occasional large losses) or high kurtosis (fat tails) require much longer track records before their Sharpe estimates become reliable. PSR incorporates all four moments of the return distribution into a single probability statement. A related concept is the *Minimum Track Record Length (MinTRL)* — the smallest number of observations needed for the measured Sharpe to be statistically significant at a given confidence level. López de Prado showed that for typical hedge fund return distributions, MinTRL can easily exceed several years of monthly data.

        Building on PSR, Bailey and López de Prado introduced the :term:`deflated Sharpe ratio` (DSR), which further corrects for multiple-testing bias. When a researcher tries hundreds of parameter combinations and reports only the best one, the winning Sharpe is inflated by selection bias. DSR adjusts the PSR threshold upward based on the number of independent trials, providing a more honest assessment of whether a strategy genuinely outperforms or merely won a data-mining lottery. Together, PSR and DSR form a rigorous statistical framework that belongs in every quant's :term:`overfitting` detection toolkit.

        **Formula**

        .. code-block:: text

            PSR(SR*) = Φ( (SR̂ - SR*) / σ̂(SR̂) )

            where σ̂(SR̂) = sqrt( (1 - γ₃·SR̂ + (γ₄-1)/4·SR̂²) / (N-1) )

        ``SR̂`` is the estimated Sharpe, ``SR*`` is the benchmark Sharpe, ``Φ`` is the standard normal CDF, ``γ₃`` is skewness, ``γ₄`` is kurtosis, and ``N`` is the sample size.

        **Pros**

        - Provides a probability, not just a point estimate, making Sharpe comparisons statistically rigorous
        - Accounts for non-normality (skewness and kurtosis) that inflates naive Sharpe estimates
        - The Deflated Sharpe Ratio extension corrects for multiple-testing / data-mining bias
        - Defines Minimum Track Record Length — how long you must observe before trusting a Sharpe

        **Cons**

        - Requires estimates of skewness and kurtosis, which are themselves noisy in small samples
        - Does not replace domain judgment — a high PSR on a fundamentally flawed strategy is still meaningless
        - The correction assumes independent trials, which may not hold when parameter sets are correlated
        - Adds analytical complexity that can be a barrier for practitioners unfamiliar with the framework

        `López de Prado — The Sharpe Ratio Efficient Frontier (SSRN) <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1821643>`__.

        `Bailey & López de Prado — The Deflated Sharpe Ratio (SSRN) <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551>`__.

        `QuantConnect — Probabilistic Sharpe Ratio <https://www.quantconnect.com/research/17112/probabilistic-sharpe-ratio/>`__.

        `Portfolio Optimizer — PSR and Minimum Track Record Length <https://portfoliooptimizer.io/blog/the-probabilistic-sharpe-ratio-hypothesis-testing-and-minimum-track-record-length-for-the-difference-of-sharpe-ratios/>`__.

        See also

        - :term:`Sharpe`

        - :term:`Overfitting`

        - :term:`Backtest`

        - :term:`Risk-adjusted return`

        - :term:`Sortino`

    Longest drawdown duration

        The longest drawdown duration (also called maximum drawdown duration) is the maximum time elapsed between two consecutive peaks in a strategy's :term:`equity curve`. While :term:`maximum drawdown` measures *depth* — how far the portfolio fell — longest drawdown duration measures *time* — how long the investor had to endure being underwater before recovering to a new high. Many practitioners and allocators argue that duration is psychologically harder to bear than depth: a −5% drawdown that lasts 36 months can feel worse and cause more redemptions than a sharp −17% drop that recovers in six months.

        Bailey and López de Prado's *Triple Penance Rule* (2014) provides a useful heuristic: on average, recovery from a drawdown takes approximately 2–3 times longer than the drawdown's formation period. So if a strategy spent 4 months declining to its trough, expect roughly 8–12 months to claw back to a new high. This asymmetry means that a strategy's longest drawdown duration is typically much larger than investors anticipate from looking at depth alone. Reporting both the longest duration and the *average recovery time* (mean time from trough back to previous peak across all drawdown episodes) gives a fuller picture of the investor experience.

        For strategy comparison and allocation decisions, drawdown duration metrics complement depth-based ratios like the :term:`Calmar ratio` and the :term:`Ulcer Index`. A strategy might have a modest maximum drawdown of −8% but a longest duration of 18 months — signalling that it grinds sideways for extended periods, which can be disastrous for impatient capital. Conversely, a volatile strategy with a deeper −20% max drawdown but a longest duration of only 3 months may be easier to stick with. Reporting duration alongside depth helps allocators match strategies to their investors' realistic patience horizons.

        **Pros**

        - Captures the psychological and operational pain of being underwater for extended periods
        - Complements depth-based metrics like :term:`maximum drawdown` and :term:`Calmar ratio`
        - The Triple Penance Rule provides a useful heuristic for setting recovery expectations
        - Helps allocators filter out strategies that grind sideways for months despite moderate depth

        **Cons**

        - Highly sample-dependent — a longer backtest almost always produces a longer maximum duration
        - Does not distinguish between a flat, low-volatility underwater period and a wild, choppy one
        - Requires clearly defined peak detection, which can vary with return frequency (daily vs. monthly)
        - Less standardised across reporting platforms than depth-based drawdown metrics

        `RCM Alternatives — How Deep, How Long? <https://www.rcmalternatives.com/2013/10/the-2-important-drawdown-measurements-how-deep-how-long/>`__.

        `Morgan Stanley — Drawdowns and Recoveries <https://www.morganstanley.com/im/publication/insights/articles/article_drawdownsandrecoveries_ltr.pdf>`__.

        `MetricGate — Drawdown Analysis <https://metricgate.com/docs/drawdown-analysis/>`__.

        See also

        - :term:`Maximum Drawdown`

        - :term:`Drawdown`

        - :term:`Average recovery time`

        - :term:`Calmar ratio`

        - :term:`Ulcer Index`

        - :term:`Equity curve`

    Average recovery time

        Average recovery time is the mean number of periods it takes a :term:`trading strategy` or portfolio to climb from the trough of a :term:`drawdown` back to its previous :term:`equity curve` peak, averaged across all drawdown episodes in the measurement window. While the :term:`longest drawdown duration` captures the single worst-case underwater spell, average recovery time provides a more representative view of how quickly a strategy typically heals after losses. Together with :term:`maximum drawdown` depth and longest duration, it forms a three-dimensional picture of drawdown risk: how deep, how long at worst, and how long on average.

        The *Triple Penance Rule* by Bailey and López de Prado (2014) offers a rough guide: recovery from a drawdown tends to take 2–3× as long as the drawdown's formation. A strategy that declines over 5 trades should expect roughly 10–15 trades to recover. This asymmetry arises because recovering from a −20% loss requires a +25% gain — losses and gains are not symmetric in percentage terms. Strategies with high :term:`volatility` may recover faster in calendar time but can also form deeper troughs, while low-volatility strategies recover slowly even from shallow dips, leading to surprisingly long average recovery times.

        For allocators, average recovery time is a practical due-diligence metric. A strategy that claims a low :term:`maximum drawdown` but has a long average recovery time may be frustrating to hold in practice: capital sits idle or slowly bleeds, opportunity cost mounts, and investor patience erodes. Comparing average recovery time across strategies with similar return profiles reveals which ones bounce back efficiently versus which ones spend most of their life grinding back to break-even. It is especially useful alongside :term:`exposure-adjusted CAGR`, since a strategy with low time-in-market may show clean returns but glacially slow recoveries when it *is* invested.

        **Pros**

        - Provides a more representative view of recovery behaviour than worst-case duration alone
        - Helps identify strategies that grind sideways even with moderate drawdown depth
        - Pairs well with :term:`longest drawdown duration` for a full duration risk profile
        - Intuitive for allocators: directly answers "how long will I typically wait to get back to even?"

        **Cons**

        - Averaging can mask bimodal recovery patterns (quick recoveries mixed with very slow ones)
        - Sensitive to how drawdown episodes are defined (threshold, frequency of returns)
        - A short backtest may not contain enough episodes for a stable average
        - Does not capture the *path* of recovery — a V-shaped bounce and a slow grind both count equally

        See also

        - :term:`Longest drawdown duration`

        - :term:`Maximum Drawdown`

        - :term:`Drawdown`

        - :term:`Equity curve`

        - :term:`Calmar ratio`

        - :term:`Risk-adjusted return`

    Exposure-adjusted CAGR

        Exposure-adjusted CAGR is the :term:`Compound Annual Growth Rate (CAGR)` normalised by the fraction of time a :term:`trading strategy` actually holds positions in the market. It is calculated as ``CAGR / Exposure``, where exposure (also called :term:`time in market`) is expressed as a decimal between 0 and 1. A strategy that achieves a 15% CAGR but is only invested 50% of the time has an exposure-adjusted CAGR of 30%, reflecting its true capital efficiency. Without this adjustment, a low-exposure strategy can appear deceptively attractive — or deceptively boring — relative to a fully invested benchmark.

        The metric matters because idle cash is not free. A strategy that is only 27% invested might show a modest 8% CAGR and low :term:`drawdown`, but its exposure-adjusted CAGR of ~30% reveals that the alpha signal is actually powerful when active. Conversely, it also reveals the opportunity cost: that 73% of the time, capital sits uninvested and could be deployed elsewhere (in a risk-free asset, a second uncorrelated strategy, or even :term:`yield farming` on stablecoins). Exposure-adjusted CAGR helps allocators decide whether to run a low-exposure strategy standalone or to stack it with complementary strategies that fill the idle periods.

        In :term:`backtest` evaluation, exposure-adjusted CAGR is essential for fair comparison. Ranking strategies purely by raw CAGR conflates signal quality with exposure level. A trend-following system that sits in cash during sideways markets will always show a lower raw CAGR than a buy-and-hold benchmark, even if its per-exposure returns are far superior. By normalising for time in market, the metric creates a level playing field. It pairs naturally with :term:`turnover` analysis — high exposure-adjusted CAGR combined with low :term:`turnover` and low :term:`cost drag` is the hallmark of an efficient, implementable strategy.

        **Formula**

        .. code-block:: text

            Exposure-Adjusted CAGR = CAGR / Exposure

            where Exposure = fraction of periods with open positions (0 to 1)

        **Pros**

        - Reveals true capital efficiency by normalising returns for time in market
        - Enables fair comparison between strategies with different exposure levels
        - Highlights hidden alpha in low-exposure strategies that look modest on raw CAGR
        - Quantifies opportunity cost of idle capital

        **Cons**

        - Assumes uninvested capital earns zero, which may not reflect reality (cash can earn risk-free rate)
        - Can inflate apparent quality of strategies that trade very rarely — a single lucky trade at 1% exposure produces a huge adjusted CAGR
        - Does not account for the practical difficulty of deploying idle capital elsewhere
        - Should always be reported alongside raw CAGR and exposure level, never in isolation

        See also

        - :term:`CAGR`

        - :term:`Time in Market`

        - :term:`Risk-adjusted return`

        - :term:`Backtest`

        - :term:`Turnover`

        - :term:`Equity curve`

    Turnover

        In :term:`portfolio construction`, turnover measures how frequently a strategy replaces its holdings over a given period. It is typically expressed as the fraction of the portfolio's total value that is bought or sold during the period. A turnover of 100% (or 1.0×) means the entire portfolio was effectively replaced once; a turnover of 500% means it was replaced five times. For two-sided measurement, turnover counts both buys and sells; the one-sided convention counts only one direction. The specific convention matters when comparing numbers across platforms and papers.

        Turnover is one of the most important reality checks for any :term:`backtest`. A strategy that looks spectacular on paper may be completely unimplementable if it requires daily full-portfolio :term:`rebalance` cycles. Every trade incurs costs — commissions, bid-ask spreads, market impact, and slippage — and these compound multiplicatively against returns. The relationship is roughly linear at low turnover but becomes punishing at high levels: López de Prado and others have documented that across quantitative strategies, higher turnover systematically erodes cents-per-share profitability. A useful heuristic from Kakushadze (2015) is that the number of independent alpha signals in a portfolio is bounded by volume / turnover — meaning that high-turnover strategies need vastly more liquidity to sustain their edge.

        Closely related to turnover are *rebalance volume* (the dollar or share volume needed to execute each rebalance) and :term:`cost drag` (the cumulative performance reduction from transaction costs). Together, these three metrics form a "fragility triangle" that separates robust live strategies from :term:`overfitting` paper optima. A strategy should be evaluated with realistic turnover, estimated costs, and rebalance volumes *before* its Sharpe or CAGR are considered. The best practice is to simulate execution with volume-dependent market-impact models (e.g., Almgren–Chriss) and report net-of-cost returns alongside gross returns.

        **Formula**

        .. code-block:: text

            One-sided Turnover = (1/2) × Σ |w_i,t - w_i,t-1|

            where w_i,t is the weight of asset i at time t

        **Pros**

        - Directly quantifies implementation burden and cost exposure
        - Catches :term:`overfitting` — overfit strategies tend to have unnaturally high turnover
        - Easy to compute from any backtest with position weights
        - Pairs naturally with :term:`cost drag` analysis for net-of-cost evaluation

        **Cons**

        - One-sided vs. two-sided conventions can cause confusion when comparing across sources
        - Raw turnover does not distinguish between high-cost and low-cost trades (e.g., large-cap vs. small-cap)
        - A low-turnover strategy is not automatically good — it may simply be stale or unresponsive
        - Does not capture timing of trades within a rebalance period (e.g., concentrated vs. spread execution)

        `Kakushadze — Performance v. Turnover (arXiv) <https://arxiv.org/pdf/1509.08110>`__.

        See also

        - :term:`Rebalance`

        - :term:`Cost drag`

        - :term:`Portfolio construction`

        - :term:`Overfitting`

        - :term:`Backtest`

        - :term:`Risk-adjusted return`

    Cost drag

        Cost drag is the cumulative reduction in a :term:`trading strategy`'s performance caused by transaction costs — commissions, bid-ask spreads, slippage, market impact, borrowing costs for shorts, and exchange fees. It represents the gap between a strategy's gross (paper) returns and its net (implementable) returns. For high-:term:`turnover` strategies, cost drag can easily consume 30–60% of gross alpha, turning a seemingly attractive :term:`backtest` into a net-negative live system. This makes cost drag one of the most important diagnostics for separating robust strategies from fragile paper optima.

        The components of cost drag interact in non-obvious ways. Bid-ask spread costs scale linearly with :term:`turnover`, but market impact costs scale *super-linearly* with trade size relative to available volume — meaning that doubling position size more than doubles the impact cost. For small-cap or illiquid instruments, even modest :term:`rebalance` volumes can move the market against the strategy. Models like Almgren–Chriss provide a framework for estimating these costs as a function of trade size, urgency, and daily volume. The practical implication is that strategies optimised for maximum gross :term:`Sharpe` often have very different optimal parameters when costs are included, because the cost-minimising and alpha-maximising objectives are in tension.

        In strategy development, cost drag analysis should be performed *during* the optimisation process, not as an afterthought. Reporting gross and net returns side by side, along with the :term:`turnover` and average cost-per-trade assumptions, allows allocators to assess whether a strategy's edge survives implementation. A strategy with a gross Sharpe of 2.0 but 400% annual turnover in illiquid mid-caps may net a Sharpe below 1.0. Conversely, a strategy with a gross Sharpe of 1.2 and 50% annual turnover in liquid large-caps may net a Sharpe of 1.1 — making it the superior live choice despite appearing weaker on paper. This is why cost drag, :term:`turnover`, and rebalance volume should always be considered as a group.

        **Pros**

        - Reveals the true implementability of a strategy by bridging the gross-to-net gap
        - Catches "paper optima" that look great in :term:`backtest` but cannot survive real trading
        - Forces realistic assumptions about execution quality into the research process
        - Helps size positions and set rebalance frequency to maximise net (not gross) returns

        **Cons**

        - Accurate cost estimation requires detailed market microstructure data (spreads, volumes, impact)
        - Cost models can themselves be overfit to historical conditions that may not persist
        - Costs vary significantly across brokers, venues, and market regimes — a single estimate may not generalise
        - Non-obvious interactions between impact, timing, and order routing make precise estimation difficult

        See also

        - :term:`Turnover`

        - :term:`Rebalance`

        - :term:`Overfitting`

        - :term:`Backtest`

        - :term:`Sharpe`

        - :term:`Risk-adjusted return`

    Walk-forward analysis

        Walk-forward analysis (WFA) is a :term:`backtest` validation methodology that tests a :term:`trading strategy` by repeatedly optimising parameters on an in-sample window, then evaluating performance on the immediately following out-of-sample window, and rolling both windows forward through time. Unlike a single train/test split, WFA produces a chain of out-of-sample results that together reveal whether the strategy's edge persists across different market regimes — or whether it was merely :term:`overfitting` to a particular historical period. It is widely considered the gold standard for parameter validation in quantitative trading.

        A common measure of performance retention is :term:`walk-forward efficiency` (WFE). Closely related is the *walk-forward win rate across slices* — the proportion of out-of-sample windows where the optimised parameter set remains in the top quartile of all tested configurations. A strategy that wins 70%+ of slices demonstrates genuine parameter stability; one that wins only 30% is fragile and sample-dependent, regardless of its aggregate performance.

        The practical design of walk-forward analysis involves several critical choices. The in-sample window must be long enough to capture meaningful market cycles but not so long that it includes stale, irrelevant data. The out-of-sample window must be long enough to produce statistically meaningful results but not so long that the parameters grow stale before re-optimisation. Common splits include 2–5 years in-sample with 3–12 months out-of-sample. The number of parameters being optimised also matters: more parameters require longer in-sample windows and produce lower walk-forward efficiency, reinforcing the principle that simpler models generalise better. WFA should be combined with :term:`probabilistic Sharpe ratio` analysis and :term:`cost drag` estimation for a complete robustness assessment.

        **Pros**

        - The strongest single defence against :term:`overfitting` — forces strategies to prove themselves on unseen data
        - Produces multiple out-of-sample evaluations, enabling statistical assessment of parameter stability
        - Walk-forward efficiency and slice win rate provide clear, quantitative robustness metrics
        - Mimics how real traders operate — periodically re-optimising as new data arrives

        **Cons**

        - Computationally expensive — each slice requires a full optimisation cycle
        - Results are sensitive to window length, step size, and re-optimisation frequency choices
        - Can still be overfit if the walk-forward design itself is tuned (meta-overfitting)
        - Shorter out-of-sample windows may not contain enough data for reliable performance estimation

        `Interactive Brokers — Deep Dive into Walk Forward Analysis <https://www.interactivebrokers.com/campus/ibkr-quant-news/the-future-of-backtesting-a-deep-dive-into-walk-forward-analysis/>`__.

        `QuantInsti — Walk-Forward Optimization <https://blog.quantinsti.com/walk-forward-optimization-introduction/>`__.

        `Walk-forward optimization on Wikipedia <https://en.wikipedia.org/wiki/Walk_forward_optimization>`__.

        `AmiBroker — Walk-forward testing guide <https://www.amibroker.com/guide/h_walkforward.html>`__.

        See also

        - :term:`Overfitting`

        - :term:`Backtest`

        - :term:`Probabilistic Sharpe ratio`

        - :term:`Sharpe`

        - :term:`Risk-adjusted return`

        - :term:`Turnover`

    Blockchain

        A blockchain is a distributed, immutable ledger technology that records transactions across a decentralised network of computers. Each transaction is cryptographically secured and permanently recorded in blocks, making the transaction history transparent and tamper-proof. In the context of :term:`decentralised finance`, blockchains serve as the foundational infrastructure where :term:`smart contracts <smart contract>` execute financial transactions, manage :term:`tokens <token>` and operate :term:`protocols <protocol>` without intermediaries. Popular blockchains for DeFi include :term:`Ethereum`, :term:`BNB Smart Chain`, :term:`Avalanche` and various :term:`Layer 2` networks.

        See also

        - :term:`Smart contract`

        - :term:`EVM`

        - :term:`EVM-compatible`

        - :term:`Onchain`

        - :term:`Decentralised finance`

        - :term:`Token`

        - :term:`Wallet`

        - :term:`Protocol`

    Ethereum

        Ethereum is the world's leading :term:`smart contract` platform and the primary infrastructure for :term:`decentralised finance` and :term:`algorithmic trading` protocols. As a :term:`proof-of-stake` :term:`blockchain`, Ethereum enables self-executing smart contracts that automate complex financial transactions without intermediaries. The network hosts the largest concentration of trading :term:`liquidity pools <liquidity pool>`, :term:`lending protocols <lending protocol>` and :term:`decentralised exchanges <decentralised exchange>`. Transactions are settled on the mainnet or on :term:`Layer 2` scaling solutions, with :term:`gas fees <gas fee>` denominated in :term:`Ether` (ETH).

        See also

        - :term:`Ether`

        - :term:`EVM`

        - :term:`EVM-compatible`

        - :term:`Smart contract`

        - :term:`Decentralised finance`

        - :term:`Gas fee`

        - :term:`Layer 2`

    ZKsync

        ZKsync is an :term:`Ethereum` :term:`Layer 2` scaling solution built on zero-knowledge rollup technology that enables fast, low-cost transactions while inheriting Ethereum's security. Unlike optimistic rollups which require a 7-day challenge period, ZKsync achieves near-instant finality through cryptographic proofs. ZKsync Era is :term:`EVM-compatible`, allowing existing Ethereum :term:`smart contracts <smart contract>` to run with minimal modification. Key :term:`decentralised finance` protocols on ZKsync include the :term:`GRVT` perpetual futures exchange.

        See also

        - :term:`Ethereum`

        - :term:`EVM-compatible`

        - :term:`Layer 2`

        - :term:`GRVT`

        - :term:`Perpetual future`

        - :term:`DEX`

    Hedge fund

        A hedge fund is a pooled investment vehicle that employs sophisticated strategies to generate returns, often including :term:`leveraged <leverage>` positions, derivatives, :term:`short-selling <shorting>` and :term:`algorithmic trading` methods. Hedge funds are major practitioners of :term:`high-frequency trading`, :term:`factor investing` and systematic :term:`quantitative analysis` approaches that rely on data analysis and :term:`machine learning` models. They are distinguished from mutual funds by their ability to use :term:`leverage`, take :term:`short positions <shorting>` and pursue :term:`market neutral strategies <market neutral strategy>`.

        See also

        - :term:`Algorithmic trading`

        - :term:`Quantitative analysis`

        - :term:`Trading strategy`

        - :term:`Market neutral strategy`

        - :term:`High-frequency trading`

        - :term:`Alpha generation platform`

        - :term:`Factor investing`

    Liquidity provision

        Liquidity provision is the act of depositing assets into a :term:`liquidity pool`, typically on an :term:`AMM`-based :term:`decentralised exchange`, to facilitate trading and earn :term:`swap fees <swap fee>`. When users provide liquidity, they receive LP tokens representing their share of the pool and become exposed to :term:`impermanent loss` if the deposited asset prices diverge. Liquidity provision is a :term:`passive strategy` that allows anyone to participate in :term:`market making` and earn trading fees without specialised infrastructure. Advanced forms include concentrated :term:`liquidity <CLMM>` provision, where capital is deployed within specific price ranges for greater efficiency.

        Vaults using this strategy: `liquidity provider <https://tradingstrategy.ai/vaults/strategies/liquidity-provider>`__ and `AMM market making <https://tradingstrategy.ai/vaults/strategies/market-making-amm>`__ vaults.

        See also

        - :term:`Liquidity provider`

        - :term:`Liquidity pool`

        - :term:`AMM`

        - :term:`CLMM`

        - :term:`Swap fee`

        - :term:`Market making`

        - :term:`Impermanent loss`

        - :term:`Delta neutral`

        - :term:`Short volatility`

    Moving average

        A moving average is a :term:`technical indicator` that smooths price data by computing a constantly updated average price over a specified time period. The two primary types are the Simple Moving Average (SMA), which weights all prices equally, and the :term:`EMA` (Exponential Moving Average), which gives more weight to recent prices and reacts faster to price changes. Moving averages are foundational in :term:`algorithmic trading` strategies, including :term:`trend-following` and crossover approaches where a shorter-period moving average crossing above or below a longer-period moving average signals trade entries or exits.

        See also

        - :term:`EMA`

        - :term:`Technical indicator`

        - :term:`Trading strategy`

        - :term:`Trend`

        - :term:`Trend-following`

        - :term:`Mean reversion`

    Volatility basket

        A volatility basket is a :term:`portfolio construction` approach that groups multiple assets together, typically weighted by their individual :term:`volatility` characteristics, to create a diversified trading position. The combined volatility of the basket is often lower than that of individual assets traded separately due to diversification effects. Volatility baskets are commonly used in :term:`algorithmic trading` to manage risk exposure while capturing returns across a set of correlated or uncorrelated assets.

        See also

        - :term:`Volatility`

        - :term:`Portfolio construction`

        - :term:`Trading strategy`

        - :term:`Risk-adjusted return`

        - :term:`Exposure`

    Impermanent loss

        Impermanent loss is the temporary decline in value that occurs when a :term:`liquidity provider` deposits assets into an :term:`AMM` :term:`liquidity pool`, compared to simply holding those assets. It arises when the prices of pooled tokens diverge from their initial ratio, causing the AMM's constant product formula to rebalance holdings in a way that leaves the LP with less value than if they had held the assets outside the pool. The loss is called "impermanent" because it can be reversed if token prices return to their original ratio before the LP withdraws, though in practice losses often become permanent. LPs earn :term:`swap fees <swap fee>` which can offset impermanent loss in stable or low-volatility markets.

        See also

        - :term:`AMM`

        - :term:`Liquidity provider`

        - :term:`Liquidity pool`

        - :term:`Liquidity provision`

        - :term:`Swap fee`

        - :term:`Bonding curve`

        - :term:`Loss-Versus-Rebalancing (LVR)`

        - :term:`Short volatility`

    Funding rate

        A funding rate is a periodic fee exchanged between :term:`long <longing>` and :term:`short <shorting>` position holders in :term:`perpetual future` contracts to keep the derivative's price anchored to the underlying asset's :term:`spot market` price. Funding rates enable :term:`delta neutral` :term:`cash and carry` strategies, where traders earn passive income by simultaneously holding opposite positions in spot and perpetual markets while remaining hedged against price movements.

        **How it works**

        - *Positive funding rate*: The perpetual contract trades above the spot price (contango). :term:`Long <longing>` position holders pay :term:`short <shorting>` position holders. This is the most common state during :term:`bull markets <bull market>`, when demand from leveraged longs exceeds shorts.
        - *Negative funding rate*: The perpetual contract trades below the spot price (backwardation). Short position holders pay long position holders. This typically occurs during sharp sell-offs or bearish sentiment when shorts outnumber longs.

        **Calculation**

        On most cryptocurrency :term:`perpetual future` exchanges, the funding rate is composed of two parts:

        - *Interest rate component*: A fixed base rate representing the cost of holding the position (often 0.01% per period on many exchanges).
        - *Premium/discount component*: Derived from the difference between the perpetual contract's mark price and the spot index price. When the perp trades at a premium to spot, this component is positive; when at a discount, it is negative.

        The funding payment a trader receives or pays is: ``Funding Payment = Position Size × Funding Rate``. Only traders holding :term:`open positions <open position>` at the moment of the funding snapshot are affected — if you open and close a position between funding intervals, you pay or receive nothing.

        **Funding intervals and rate conventions**

        Exchanges express funding rates at different intervals, which makes direct comparison tricky:

        - *Hourly rate*: Some exchanges like :term:`Hyperliquid` and dYdX charge funding every hour. A typical hourly rate might be 0.001% to 0.005%.
        - *8-hour rate*: The most common interval, used by Binance, Bybit, and OKX. A typical 8-hour rate is 0.01% (the default/baseline). Funding is settled three times per day.
        - *Annualised rate (APR)*: To compare across intervals and against other yield sources, funding rates are often annualised. An 8-hour rate of 0.01% annualises to approximately ``0.01% × 3 × 365 = 10.95% APR``. An hourly rate of 0.00125% annualises to ``0.00125% × 24 × 365 = 10.95% APR``. Annualised rates make it easy to benchmark funding yield against :term:`lending protocol` rates, staking yields, or traditional fixed income.

        During extreme market conditions, annualised funding rates can spike to 100%+ APR or go deeply negative, creating both risks and opportunities for :term:`market neutral <market neutral strategy>` strategies.

        **How order book activity drives the funding rate**

        The funding rate is ultimately determined by the trading activity on the :term:`order book`. When bullish traders place aggressive market buy orders and raise their limit buy (bid) prices on the perpetual contract, they push the perp's mark price above the spot index — widening the premium and increasing the funding rate. Conversely, when bearish traders hit the bid with market sell orders or stack limit sell (ask) orders at lower prices, they drive the mark price below spot, pushing funding negative.

        The balance of resting :term:`limit orders <limit order>` on the book also matters: a thick wall of bids below the current price supports the premium and keeps funding elevated, while heavy ask-side liquidity above the price suppresses it. On CLOB-based perpetual :term:`DEXes <decentralised exchange>` like :term:`Hyperliquid`, :term:`GRVT`, and dYdX, this :term:`order book` dynamic is transparent and fully visible on-chain, whereas on centralised exchanges the same mechanics operate but with less visibility into order flow.

        **Relationship between funding rate and open interest**

        Funding rate and :term:`open interest` are two sides of the same coin in :term:`perpetual future` markets. Open interest tells you *how much* capital is committed to open contracts, while funding rate tells you *which direction* that capital is leaning — and how much the dominant side is paying for its conviction.

        - *High open interest amplifies funding rate impact*: When open interest is large, even a modest funding rate transfers substantial value between longs and shorts each interval. For example, at 0.01% per 8 hours on $10 billion of open interest, $1 million changes hands every funding period. This creates a strong economic incentive for the paying side to close positions, which acts as a self-correcting mechanism pulling the perp price back toward spot.
        - *Funding rate drives open interest changes*: Persistently high positive funding attracts new :term:`short <shorting>` positions from arbitrageurs and :term:`cash and carry` traders who collect funding income, increasing open interest. Conversely, very high funding costs drive overleveraged :term:`longs <longing>` to close, decreasing open interest. Negative funding has the reverse effect — it attracts new longs and pushes out shorts.
        - *Divergence as a warning signal*: When open interest rises rapidly while funding stays flat or low, it may indicate that both sides are entering equally (balanced new positioning). But when open interest rises alongside extreme funding, it signals a dangerous one-sided buildup. :term:`Liquidation` cascades in these conditions are especially violent because the large open interest provides fuel for a chain reaction of forced closures.
        - *Post-liquidation reset*: After a :term:`liquidation` cascade, both metrics normalise together — open interest drops as positions are forcefully closed, and funding rate resets toward baseline as the directional imbalance is cleared. This often marks a local bottom (after long liquidations) or local top (after short liquidations).

        :term:`Delta neutral` strategies like :term:`Ethena` continuously monitor both open interest and funding rate to size their positions and assess the sustainability of funding yield — high funding is only profitable if it persists, and high open interest on one side is a leading indicator that it may not.

        Vaults using this: `funding rate arbitrage vaults <https://tradingstrategy.ai/vaults/strategies/funding-rate-arbitrage>`__.

        See also

        - :term:`Perpetual future`

        - :term:`Futures`

        - :term:`Open interest`

        - :term:`Order book`

        - :term:`Cash and carry`

        - :term:`Delta neutral`

        - :term:`Spot market`

        - :term:`Leverage`

        - :term:`Longing`

        - :term:`Shorting`

        - :term:`Open position`

        - :term:`Ethena`

        - :term:`Hyperliquid`

        - :term:`Short volatility`

    Collateral

        Collateral is an asset deposited as security to borrow funds in :term:`decentralised finance` :term:`lending protocols <lending protocol>` and :term:`leveraged <leverage>` trading. In DeFi lending, collateral must typically exceed the borrowed amount (overcollateralisation), with protocols enforcing a loan-to-value (LTV) ratio that determines maximum borrowable amounts, commonly 60-80% depending on asset risk. When collateral value drops below protocol thresholds relative to outstanding debt, positions trigger automatic :term:`liquidation`, where the collateral is sold to repay loans and protect the protocol from insolvency.

        See also

        - :term:`Lending protocol`

        - :term:`Leverage`

        - :term:`Liquidation`

        - :term:`Aave`

        - :term:`Decentralised finance`

        - :term:`Lending pool`

        - :term:`Recursive looping`

    Flash loan

        A flash loan is an uncollateralised loan in :term:`decentralised finance` that must be borrowed and repaid within a single atomic :term:`blockchain` transaction. Flash loans enable traders and protocols to access large amounts of capital instantly without upfront :term:`collateral`, provided they repay the loan amount plus a fee before the transaction completes. If the borrower cannot repay, the entire transaction reverts automatically, eliminating credit risk for the lender. Common use cases include arbitrage across :term:`decentralised exchanges <decentralised exchange>`, :term:`liquidations <liquidation>` of undercollateralised positions and :term:`collateral` swaps.

        See also

        - :term:`Lending protocol`

        - :term:`Aave`

        - :term:`Smart contract`

        - :term:`MEV`

        - :term:`Liquidation`

        - :term:`Decentralised finance`

    DAO

        A Decentralised Autonomous Organisation (DAO) is a :term:`protocol`-governed entity managed collectively by its :term:`token` holders through :term:`onchain` voting, without centralised leadership. DAOs use :term:`smart contracts <smart contract>` to enforce governance rules, manage treasuries and execute decisions transparently. In :term:`decentralised finance`, DAOs govern major protocols like MakerDAO and :term:`Uniswap`, allowing token holders to vote on fee structures, treasury allocation, risk parameters and protocol upgrades. The governance structure creates transparent, community-driven oversight that reduces single points of failure compared to :term:`traditional finance`.

        See also

        - :term:`Protocol`

        - :term:`Smart contract`

        - :term:`Decentralised finance`

        - :term:`Token`

        - :term:`Non-custodial`

        - :term:`Onchain`

    Staking

        Staking is the process of locking cryptocurrency into a :term:`smart contract` to participate in :term:`blockchain` network validation, particularly on :term:`proof-of-stake` networks like :term:`Ethereum`. Stakers deposit assets as :term:`collateral` and earn rewards for validating transactions and proposing blocks. Unlike :term:`yield farming`, staking directly secures the blockchain network rather than earning fees from :term:`liquidity provision`. Liquid staking derivatives allow users to earn staking rewards while retaining access to their capital through tradable derivative tokens, making staking yields composable with other :term:`DeFi` strategies.

        See also

        - :term:`Proof-of-stake`

        - :term:`Ether`

        - :term:`Ethereum`

        - :term:`Decentralised finance`

        - :term:`Yield farming`

        - :term:`Real yield`

        - :term:`Annual Percentage Yield (APY)`

    Layer 2

        Layer 2 (L2) solutions are secondary :term:`blockchain` networks built on top of a base layer like :term:`Ethereum` that process transactions off-chain before settling results in compressed batches on the main chain. They enable higher throughput and lower :term:`gas fees <gas fee>` by shifting computational load off-chain while inheriting the security of the underlying blockchain. Common types include optimistic rollups (used by Arbitrum and Optimism) and zero-knowledge rollups (used by :term:`ZKsync`). Layer 2 networks are increasingly important for :term:`decentralised finance` as they make trading, :term:`swaps <swap>` and strategy execution more cost-effective.

        See also

        - :term:`Ethereum`

        - :term:`EVM-compatible`

        - :term:`Gas fee`

        - :term:`ZKsync`

        - :term:`Decentralised finance`

        - :term:`Onchain`

    Depeg

        A depeg occurs when a :term:`stablecoin` loses its intended peg to an underlying asset, typically the US dollar, causing it to trade meaningfully away from its target price. Depegs can result from liquidity shocks, reserve backing issues, smart contract failures or loss of market confidence. Notable examples include the TerraUSD (UST) collapse in 2022, where the algorithmic stablecoin fell from $1 to near zero, and temporary :term:`USDC` depegs during banking crises. Depeg risk is a critical consideration for :term:`trading strategies <trading strategy>` that hold or rely on stablecoin positions.

        See also

        - :term:`Stablecoin`

        - :term:`USDC`

        - :term:`Risk-adjusted return`

        - :term:`Decentralised finance`

        - :term:`Trading strategy`

    Wrapped token

        A wrapped token is a :term:`token` that represents an equivalent amount of a native cryptocurrency from another :term:`blockchain`, enabling assets to be used on non-native chains. Examples include WBTC (Wrapped Bitcoin on Ethereum) and WETH (Wrapped Ether), which maintain a 1:1 ratio with their underlying assets through custodians or :term:`smart contracts <smart contract>`. Wrapped tokens are :term:`ERC-20` compatible and increase cross-chain utility and :term:`liquidity` by allowing assets to participate in :term:`decentralised finance` applications on chains where they are not natively available.

        See also

        - :term:`Token`

        - :term:`ERC-20`

        - :term:`Bridge`

        - :term:`Decentralised finance`

        - :term:`Smart contract`

    Bridge

        A cross-chain bridge is a :term:`protocol` that facilitates asset transfers between different :term:`blockchains <blockchain>` using lock-and-mint or burn-and-mint mechanisms. Bridges allow users to move :term:`tokens <token>` from one chain to another, typically creating :term:`wrapped tokens <wrapped token>` on the destination chain. While bridges enable cross-chain :term:`DeFi` composability, they represent significant security risks; bridge exploits have resulted in billions of dollars in losses. Users should carefully evaluate bridge security, audits and trust assumptions before transferring assets.

        See also

        - :term:`Wrapped token`

        - :term:`Smart contract`

        - :term:`Blockchain`

        - :term:`Decentralised finance`

        - :term:`Token`

    Sandwich attack

        A sandwich attack is a type of :term:`MEV` exploitation on :term:`decentralised exchanges <decentralised exchange>` where an attacker places two transactions around a victim's trade: a frontrun transaction before and a backrun transaction after. The attacker's frontrun trade moves the market price against the victim, causing greater :term:`slippage`, and the backrun trade captures the profit from the artificially created price difference. Sandwich attacks are automated by bots monitoring the public mempool for pending :term:`swap` transactions. Setting tight :term:`slippage` tolerances can limit the profitability of sandwich attacks.

        See also

        - :term:`MEV`

        - :term:`Frontrunning`

        - :term:`Slippage`

        - :term:`Decentralised exchange`

        - :term:`Swap`

    Frontrunning

        Frontrunning is a :term:`MEV` strategy where an automated bot monitors the public mempool for pending transactions and places its own transaction ahead by paying higher :term:`gas fees <gas fee>` to gain execution priority. In :term:`decentralised finance`, frontrunners exploit advance knowledge of upcoming trades to profit from the price movements those trades will cause. While frontrunning is illegal in :term:`traditional finance`, its status in decentralised markets remains a subject of debate. Solutions to mitigate frontrunning include private mempools, commit-and-reveal schemes and protocols like MEV Blocker.

        See also

        - :term:`MEV`

        - :term:`Sandwich attack`

        - :term:`Slippage`

        - :term:`Gas fee`

        - :term:`Decentralised exchange`

    Proof-of-stake

        Proof-of-stake (PoS) is a :term:`blockchain` consensus mechanism where validators are selected to propose and validate new blocks based on the amount of cryptocurrency they :term:`stake <staking>` as :term:`collateral`. Validators earn rewards from newly minted tokens and transaction fees for honest participation, but face "slashing" penalties if they act maliciously or go offline. :term:`Ethereum` transitioned from proof-of-work to proof-of-stake in September 2022 ("The Merge"), reducing energy consumption by over 99%. Proof-of-stake enables :term:`staking` as a passive income strategy and forms the economic security foundation for :term:`decentralised finance` applications built on top.

        See also

        - :term:`Staking`

        - :term:`Ethereum`

        - :term:`Ether`

        - :term:`Blockchain`

        - :term:`Decentralised finance`

        - :term:`Real yield`

        - :term:`Trading strategy`

    DVOL

        DVOL (Deribit Implied Volatility Index) is a :term:`volatility` index that measures the 30-day forward-looking annualized implied volatility of Bitcoin and Ethereum :term:`options`. It is calculated using a variance swap methodology applied to options across the two expiries nearest to 30 days, with the resulting variance interpolated and smoothed via an exponential moving average. DVOL serves a similar role for crypto markets as the VIX does for equities, providing a single number that captures the market's expectation of future price swings.

        Traders use DVOL and DVOL futures to gain pure exposure to volatility movements independent of directional price risk, enabling strategies such as volatility hedging, :term:`selling volatility`, and mean reversion trading on vol levels. DVOL is published by the Deribit exchange.

        `Read more about DVOL <https://insights.deribit.com/exchange-updates/dvol-deribit-implied-volatility-index/>`__.

        See also

        - :term:`Volatility`

        - :term:`Options`

        - :term:`Selling volatility`

        - :term:`Delta hedged`

        - :term:`Short volatility`

        - :term:`Long volatility`

    Fama-French factors

        The Fama-French factors are a set of equity :term:`risk factors <factor investing>` introduced by Eugene Fama and Kenneth French to explain the cross-section of stock returns beyond the single market factor of the :term:`CAPM <Capital asset pricing model>`. The original 1993 three-factor model adds **SMB** (Small Minus Big, a size premium) and **HML** (High Minus Low, a :term:`value <Value factor>` premium based on book-to-market) to the market factor. The 2015 five-factor model further adds **RMW** (Robust Minus Weak profitability) and **CMA** (Conservative Minus Aggressive investment).

        Each factor is constructed as a :term:`long-short <Long-short>` portfolio: for example HML is long cheap (high book-to-market) stocks and short expensive ones. Fama and French maintain free monthly data libraries that researchers use as benchmarks and building blocks.

        Example: in Green Lark's :term:`Sharpe`-optimal long-only blend of ten beta-hedged Fama-French and :term:`AQR` factors (1963-2026), the optimiser dropped every plain Fama-French factor in favour of the refined :term:`AQR` versions such as :term:`HML-Devil`.

        Literature and references:

        - Eugene F. Fama and Kenneth R. French, `Common Risk Factors in the Returns on Stocks and Bonds <https://doi.org/10.1016/0304-405X(93)90023-5>`__, Journal of Financial Economics, 1993.

        - Eugene F. Fama and Kenneth R. French, `A Five-Factor Asset Pricing Model <https://doi.org/10.1016/j.jfineco.2014.10.010>`__, Journal of Financial Economics, 2015.

        - `Kenneth French Data Library <https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html>`__.

        See also

        - :term:`Factor investing`

        - :term:`Value factor`

        - :term:`HML-Devil`

        - :term:`AQR`

    AQR

        AQR Capital Management is a quantitative asset manager co-founded by Cliff Asness, John Liew and others in 1998, known for academically grounded :term:`factor investing` research. Beyond managing money, AQR publishes a widely cited public data library of refined factor returns that improve on the classic :term:`Fama-French factors`.

        AQR's signature factors include :term:`QMJ <Quality Minus Junk (QMJ)>` (quality), :term:`HML-Devil` (an improved value factor), :term:`UMD <Up Minus Down (UMD)>` (momentum) and :term:`BAB <Betting Against Beta (BAB)>` (low-beta). These often dominate the raw Fama-French versions in :term:`portfolio construction` because of cleaner construction and better risk-adjusted returns.

        Example: a :term:`mean-variance <Mean-Variance Optimisation>` Sharpe-optimal long-only portfolio of ten beta-hedged Fama-French and AQR factors allocated entirely to AQR factors — :term:`QMJ <Quality Minus Junk (QMJ)>` 37%, :term:`HML-Devil` 31%, :term:`UMD <Up Minus Down (UMD)>` 25%, :term:`BAB <Betting Against Beta (BAB)>` 7% — reaching :term:`Sharpe` 1.50 versus 1.00 for an equal-weight blend.

        Literature and references:

        - `AQR Data Sets and Factor Library <https://www.aqr.com/Insights/Datasets>`__.

        See also

        - :term:`Fama-French factors`

        - :term:`Quality Minus Junk (QMJ)`

        - :term:`HML-Devil`

        - :term:`Betting Against Beta (BAB)`

    Quality Minus Junk (QMJ)

        QMJ is a :term:`factor <factor investing>` from :term:`AQR` that goes long high-quality stocks and short low-quality ("junk") stocks. Quality is defined as a composite of profitability, growth, safety (low risk) and payout — companies that are profitable, stable, growing and shareholder-friendly. The factor captures the empirical finding that high-quality firms earn higher risk-adjusted returns than junk, even though investors arguably should pay a premium for quality.

        Example: QMJ carried the largest weight (37%) in Green Lark's :term:`Sharpe`-optimal long-only factor portfolio.

        Literature and references:

        - Clifford S. Asness, Andrea Frazzini and Lasse Heje Pedersen, `Quality Minus Junk <https://doi.org/10.1007/s11142-018-9470-2>`__, Review of Accounting Studies, 2019.

        See also

        - :term:`AQR`

        - :term:`Factor investing`

        - :term:`Betting Against Beta (BAB)`

    HML-Devil

        HML-Devil is :term:`AQR`'s improved version of the classic Fama-French :term:`HML value factor <Value factor>`. The original HML ranks stocks on book-to-market using a book value and a price both lagged to the prior fiscal year-end, so the price in the ratio can be stale by up to 18 months. HML-Devil instead uses the most recent (current) price together with the lagged book value, which makes the value signal more timely. Andrea Frazzini and Cliff Asness titled the paper "The Devil in HML's Details" because this seemingly minor construction choice materially changes the factor's returns.

        HML-Devil is a strong diversifier for :term:`momentum <Momentum>`: because it reacts to current prices, it loads against recent winners and tends to rally during a :term:`momentum crash`, making it a natural hedge for a momentum-heavy book even when its standalone :term:`Sharpe` is modest.

        Example: despite a weak standalone Sharpe, HML-Devil received a large 31% weight in the optimal long-only portfolio precisely because it hedges the heavy :term:`UMD <Up Minus Down (UMD)>` momentum exposure — it was very useful in the post-GFC momentum crash of 2009.

        Literature and references:

        - Clifford S. Asness and Andrea Frazzini, `The Devil in HML's Details <https://doi.org/10.3905/jpm.2013.39.4.049>`__, Journal of Portfolio Management, 2013.

        See also

        - :term:`Value factor`

        - :term:`Fama-French factors`

        - :term:`Momentum crash`

        - :term:`AQR`

    Up Minus Down (UMD)

        UMD (also called MOM or WML, Winners Minus Losers) is the academic :term:`momentum <Momentum>` factor: a :term:`long-short <Long-short>` portfolio that is long stocks with the strongest trailing returns (typically the past 12 months, skipping the most recent month) and short the weakest. It captures the well-documented tendency of recent winners to keep outperforming recent losers over the following months.

        UMD is one of the most robust factors across markets and asset classes, but it is prone to severe, sudden reversals known as :term:`momentum crashes <Momentum crash>`, which is why it is usually paired with a :term:`value <Value factor>` hedge such as :term:`HML-Devil`.

        Example: UMD held a 25% weight in the Sharpe-optimal long-only factor portfolio, the dominant directional bet that the value sleeve was chosen to hedge.

        Literature and references:

        - Narasimhan Jegadeesh and Sheridan Titman, `Returns to Buying Winners and Selling Losers <https://doi.org/10.1111/j.1540-6261.1993.tb04702.x>`__, Journal of Finance, 1993.

        - Mark M. Carhart, `On Persistence in Mutual Fund Performance <https://doi.org/10.1111/j.1540-6261.1997.tb03808.x>`__, Journal of Finance, 1997.

        See also

        - :term:`Momentum`

        - :term:`Momentum crash`

        - :term:`HML-Devil`

    Betting Against Beta (BAB)

        BAB is a :term:`factor <factor investing>` from :term:`AQR` that exploits the low-beta anomaly: low-:term:`beta <Beta-hedged>` assets earn higher risk-adjusted returns than high-beta assets, contrary to the :term:`CAPM <Capital asset pricing model>`. The BAB factor goes long a leveraged basket of low-beta securities and short a de-leveraged basket of high-beta securities, so that each leg has a market beta of one. The economic story is that leverage-constrained investors bid up high-beta assets to chase returns, leaving low-beta assets cheap.

        Example: BAB took the smallest weight (7%) in Green Lark's Sharpe-optimal long-only factor portfolio.

        Literature and references:

        - Andrea Frazzini and Lasse Heje Pedersen, `Betting Against Beta <https://doi.org/10.1016/j.jfineco.2013.10.005>`__, Journal of Financial Economics, 2014.

        See also

        - :term:`AQR`

        - :term:`Beta-hedged`

        - :term:`Factor investing`

    Beta-hedged

        A position or factor is beta-hedged when its exposure to the broad market (its :term:`market beta <Beta>`) has been neutralised, typically by shorting an index or futures in proportion to the position's beta. What remains is the idiosyncratic or factor-specific return, stripped of the general up-and-down of the market.

        Beta-hedging matters in :term:`factor investing` research because comparing raw factor returns can be misleading if some factors carry hidden market exposure. Hedging out beta isolates the pure factor premium, making :term:`Sharpe` ratios comparable across factors. It is the factor-research analogue of :term:`delta hedging <Delta hedged>` in options.

        Example: the ten Fama-French and AQR factors in Green Lark's study were each beta-hedged before the :term:`mean-variance <Mean-Variance Optimisation>` optimisation, so the optimiser allocated across clean factor premia rather than across disguised market exposure.

        See also

        - :term:`Market neutral strategy`

        - :term:`Delta hedged`

        - :term:`Capital asset pricing model`

        - :term:`Factor investing`

    Momentum crash

        A momentum crash is a sudden, severe drawdown in a :term:`momentum <Momentum>` strategy (such as :term:`UMD <Up Minus Down (UMD)>`) that occurs when beaten-down "loser" stocks rebound violently, usually during a sharp market reversal following a panic. Because momentum is short the losers, a rebound rally inflicts large losses precisely when the broad market is recovering.

        The canonical example is spring 2009: after the Global Financial Crisis bottom in March 2009, the most distressed stocks rallied hardest, and momentum strategies suffered one of their worst drawdowns on record. Momentum crashes are partly predictable — they tend to follow bear markets and high-volatility regimes — which motivates dynamic scaling and pairing momentum with a :term:`value <Value factor>` hedge like :term:`HML-Devil`.

        Example: Green Lark notes that HML-Devil "is very useful" in the post-GFC momentum crash of 2009, which is why a value factor earns a large weight alongside a heavy momentum position.

        Literature and references:

        - Kent Daniel and Tobias J. Moskowitz, `Momentum Crashes <https://doi.org/10.1016/j.jfineco.2015.12.002>`__, Journal of Financial Economics, 2016.

        See also

        - :term:`Momentum`

        - :term:`Up Minus Down (UMD)`

        - :term:`HML-Devil`

        - :term:`Drawdown`

        - :term:`Short volatility`

    Value factor

        The value factor captures the long-run tendency of cheap stocks — those with a low price relative to fundamentals such as book value, earnings or cash flow — to outperform expensive ("growth") stocks. In the :term:`Fama-French factors` model it is represented by **HML** (High Minus Low book-to-market), a :term:`long-short <Long-short>` portfolio long cheap stocks and short expensive ones.

        Value is strongly negatively correlated with :term:`momentum <Momentum>`, which makes the two classic complements in :term:`portfolio construction`: value typically performs well exactly when momentum suffers a :term:`momentum crash`. Refined implementations such as :term:`AQR`'s :term:`HML-Devil` improve the original HML by using current rather than stale prices.

        Example: Green Lark's Sharpe-optimal long-only factor portfolio gave the value sleeve (:term:`HML-Devil`) a 31% weight specifically to hedge its large momentum position.

        Literature and references:

        - Eugene F. Fama and Kenneth R. French, `The Cross-Section of Expected Stock Returns <https://doi.org/10.1111/j.1540-6261.1992.tb04398.x>`__, Journal of Finance, 1992.

        - Clifford S. Asness, Tobias J. Moskowitz and Lasse Heje Pedersen, `Value and Momentum Everywhere <https://doi.org/10.1111/jofi.12021>`__, Journal of Finance, 2013.

        See also

        - :term:`Fama-French factors`

        - :term:`HML-Devil`

        - :term:`Momentum`

        - :term:`Factor investing`

    Long-short

        A long-short portfolio holds long positions in assets expected to rise and short positions in assets expected to fall, so its return comes from the spread between the two legs rather than from the direction of the overall market. Academic :term:`factors <factor investing>` such as :term:`HML <Value factor>`, :term:`UMD <Up Minus Down (UMD)>` and :term:`QMJ <Quality Minus Junk (QMJ)>` are constructed as long-short portfolios, going long the high-ranked decile and short the low-ranked decile.

        When the long and short legs are sized so that net market exposure is roughly zero, the portfolio is also :term:`market neutral <Market neutral strategy>` and :term:`beta-hedged`. A long-only portfolio, by contrast, can only take positive weights and cannot short — an important constraint in the optimisation that produced Green Lark's all-:term:`AQR` factor blend.

        See also

        - :term:`Market neutral strategy`

        - :term:`Beta-hedged`

        - :term:`Factor investing`

    Capital asset pricing model

        The Capital Asset Pricing Model (CAPM) relates an asset's expected return to
        its :term:`beta`, or sensitivity to the overall market. Expected return is
        the :term:`risk-free rate` plus beta times the expected excess market return.
        Under CAPM, market risk is the compensated risk; return unexplained by that
        market exposure is called :term:`alpha <Alpha>`.

        Decades of research document violations of CAPM that motivate :term:`factor investing`: the :term:`size and value premia <Fama-French factors>`, the :term:`momentum <Momentum>` effect, and the low-beta anomaly behind :term:`BAB <Betting Against Beta (BAB)>` all earn returns CAPM cannot explain. **Beta** in CAPM is also what gets neutralised when a factor is :term:`beta-hedged`.

        Literature and references:

        - William F. Sharpe, `Capital Asset Prices: A Theory of Market Equilibrium under Conditions of Risk <https://doi.org/10.1111/j.1540-6261.1964.tb02865.x>`__, Journal of Finance, 1964.

        See also

        - :term:`Beta-hedged`

        - :term:`Beta`

        - :term:`Alpha`

        - :term:`Factor investing`

        - :term:`Betting Against Beta (BAB)`

    BTC beta

        BTC beta, or Bitcoin beta, measures the sensitivity of an asset, strategy, or
        portfolio's returns to returns on Bitcoin. It is the usual beta calculation
        with BTC as the benchmark: a beta of 1 means that the subject has historically moved by about
        1% when BTC moved by 1%; 1.5 indicates larger co-movement; 0 indicates no
        linear BTC exposure; and a negative beta indicates a tendency to move in the
        opposite direction. It measures historical co-movement, not a prediction or
        a causal relationship.

        For matched return observations over a stated look-back window, BTC beta is
        conventionally estimated either as the slope of a regression on BTC returns
        or as:

        .. code-block:: text

            BTC beta = Covariance(asset returns, BTC returns) / Variance(BTC returns)

        The result depends materially on the asset or portfolio being measured, the
        BTC price series, return frequency, currency, and sampling window. In crypto,
        this measure is useful for separating an altcoin or strategy's broad Bitcoin
        exposure from its :term:`alpha <Alpha>` relative to BTC. It is also used for
        traditional portfolios: then it describes their exposure to Bitcoin risk and
        should normally be estimated alongside equity and bond factors, rather than
        interpreted as a stand-alone risk measure.

        BTC beta should not be confused with *Bitcoin's beta* to an equity index such
        as the S&P 500. In the former, BTC is the benchmark and the other asset is the
        subject; in the latter, BTC is the subject and the equity index is the
        benchmark. Neither version is stable through time, especially in markets with
        changing correlations and volatility.

        Literature and references:

        - Zhenhua Huang, Man Xie and Youhong Zhang, `Managing cryptocurrency risk exposures in equity portfolios: Evidence from high-frequency data <https://doi.org/10.1016/j.intfin.2025.102123>`__, *Journal of International Financial Markets, Institutions and Money*, 2025.

        See also

        - :term:`Capital asset pricing model`

        - :term:`Beta`

        - :term:`Alpha`

        - :term:`Beta-hedged`

        - :term:`Benchmark`

        - :term:`Volatility`

    Tokenised fund

        A tokenised fund is a regulated investment fund whose shares are issued and
        recorded as :term:`tokens <token>` on a blockchain, instead of (or in parallel to)
        entries in a traditional transfer agent's share register.
        Investors hold fund shares as :term:`ERC-20`-style token balances at their
        blockchain addresses, and share transfers settle :term:`onchain`.

        **Fund**: a fund is a pooled investment vehicle — money from many investors is
        combined and managed according to a mandate, with each investor owning shares
        that represent a proportional claim on the pool's assets. The share price is
        set by the fund's net asset value (NAV). Traditional examples include mutual
        funds, money market funds and :term:`hedge funds <hedge fund>`.

        **Tokenisation**: tokenisation means representing ownership of an asset as a
        blockchain token. The legal asset (fund share, bond, real estate) continues to
        exist in the real world — the token is its transferable ownership record.
        Tokenised funds are one of the fastest-growing classes of
        :term:`real-world assets (RWA) <RWA>`, because tokenisation gives fund shares
        properties they never had before: near-instant 24/7 transferability, use as
        :term:`collateral` in :term:`decentralised finance`, programmability via
        :term:`smart contracts <smart contract>`, and settlement without layers of
        intermediaries.

        Notable examples:

        - **BUIDL (BlackRock USD Institutional Digital Liquidity Fund)** — launched in
          March 2024 by BlackRock with Securitize as tokenisation platform and transfer
          agent. BUIDL holds cash, US Treasury bills and repurchase agreements
          (see :term:`US Treasury note`), targets a stable $1 token value, and accrues
          daily dividends paid out monthly as new tokens. Originally on
          :term:`Ethereum`, it expanded to multiple chains and quickly became the
          largest tokenised fund, crossing $1 billion in assets. Circle offers a
          facility to redeem BUIDL tokens for the USDC :term:`stablecoin`, making it
          near-instantly liquid.

        - **JLTXX (JPMorgan OnChain Liquidity-Token Money Market Fund)** — launched in
          May 2026 by J.P. Morgan Asset Management on the public Ethereum blockchain,
          its second tokenised money market fund. JLTXX is backed by US Treasuries and
          repos, accepts both cash and :term:`stablecoins <stablecoin>` for
          subscriptions, and is designed to support stablecoin issuers under the US
          GENIUS Act. It is available to qualified institutional investors
          (minimum investment $1 million) via the Morgan Money platform, and grew to
          roughly $700 million in onchain assets within two months of launch.

        **Similarities with vaults**: like a :term:`vault`, a tokenised fund pools
        assets from multiple investors, is managed according to a strategy or mandate,
        and issues onchain share tokens whose value tracks the underlying assets —
        conceptually both are "deposit assets, receive shares" structures, and both may
        expose deposits and redemptions through the same token standards, such as
        :term:`ERC-4626` or the asynchronous :term:`ERC-7540` extension.

        **Differences from vaults**: a vault is a :term:`self-custodial`
        :term:`smart contract` structure — the rules live in code, anyone (in
        permissionless vaults) can deposit or withdraw at any time, and the assets under
        management are typically other onchain tokens. A tokenised fund is a regulated,
        :term:`custodial` legal entity: the underlying assets (e.g. Treasury bills) are
        held offchain by a custodian, the token is a representation of a legal share
        register entry, transfers are usually restricted to KYC-verified, whitelisted
        addresses, NAV is computed by a fund administrator rather than read from
        onchain prices, and investors' rights come from securities law rather than
        from smart contract code. In short: a vault's trust anchor is code, a
        tokenised fund's trust anchor is regulation — with the token as the
        distribution and settlement layer. Vault protocols such as :term:`Lagoon` and
        :term:`Enzyme protocol` increasingly blur this line by wrapping regulated
        share classes and offchain strategies into onchain vault interfaces.

        See also

        - :term:`RWA`

        - :term:`Vault`

        - :term:`ERC-4626`

        - :term:`ERC-7540`

        - :term:`Stablecoin`

        - :term:`US Treasury note`

        - :term:`Hedge fund`

        - :term:`Token`

        - :term:`ERC-20`

        - :term:`Self-custodial`

        - :term:`Custodial`

        - :term:`Onchain`

        - :term:`Decentralised finance`

    Basis point

        A basis point (bp, plural bps) is 0.01 percentage points, or 0.0001 in decimal form.
        If a trading fee falls from 0.10% to 0.08%, the saving is 2 bps per fill.
        On 50,000 USD of executed orders that reduces :term:`transaction cost` by 10 USD.

    Net asset value

        Net asset value (NAV) is what remains for investors after subtracting liabilities from the value of all assets at the same valuation time.
        Suppose a fund holds 40,000 USD in cash and positions marked at 180,000 USD, and owes 20,000 USD.
        Its NAV is 200,000 USD. With 10,000 shares outstanding, NAV per share is 20 USD.

        Issuing 500 shares at that price adds 10,000 USD to total NAV while leaving NAV per share at 20 USD.
        To assess investment performance, distinguish investor flows from gains and losses, including :term:`unrealised profit and loss` on open positions.

        The SEC's investor glossary gives both the fund-level and per-share calculations.
        See `Net Asset Value <https://www.investor.gov/introduction-investing/investing-basics/glossary/net-asset-value>`__.

    Multistrategy

        A multistrategy combines two or more trading strategies in one :term:`portfolio`.
        Each strategy manages a share of the capital called a :term:`sleeve`.
        The benefit is :term:`diversification`: when sleeves earn their returns at different times,
        a gain in one can cushion a loss in another. See :term:`non-correlation`.

        Two common ways to allocate capital across sleeves are:

        - **Equal weighting** gives each sleeve the same share of capital. With two sleeves,
          each receives 50%, so the more volatile sleeve can have a larger effect on portfolio returns.
        - **Inverse volatility weighting** gives each sleeve a weight proportional to the reciprocal
          of its estimated :term:`volatility`, then scales the weights to sum to 100%.
          For two sleeves with annualised volatilities of 10% and 20%, the target weights are
          two-thirds and one-third, respectively.

        At each :term:`rebalance`, the manager can update the volatility estimates using sleeve returns
        measured over the same dates. Two sleeves can both receive large inverse-volatility weights
        even if they hold similar positions. Their :term:`covariance matrix` helps assess that shared exposure.

        Browse `vaults tagged Multistrategy on Trading Strategy <https://tradingstrategy.ai/vaults/strategies/multistrategy>`__.

        See also

        - :term:`Sleeve`
        - :term:`Portfolio construction`
        - :term:`Diversification`
        - :term:`Non-correlation`

        Research and literature

        - Victor DeMiguel, Lorenzo Garlappi and Raman Uppal, `Optimal Versus Naive Diversification: How Inefficient Is the 1/N Portfolio Strategy? <https://doi.org/10.1093/rfs/hhm075>`__, compares equal capital weights with estimated portfolio weights out of sample.

    Diversification

        Diversification means spreading capital across assets or strategies whose returns move differently.
        In a :term:`multistrategy`, the :term:`covariance matrix` of :term:`sleeve` returns shows how much their fluctuations can offset each other for a given allocation.
        For example, splitting capital equally between two equally volatile strategies with
        :term:`non-correlation` reduces portfolio volatility to about 71% of either strategy's volatility.
        If both have the same positive expected excess return, the combination preserves that expected
        excess return and improves the portfolio's expected :term:`Sharpe` ratio.
        For instance, if each sleeve has 10% annual volatility and a 5% expected annual excess return,
        each has a Sharpe ratio of 0.50. At zero correlation the equal-weight portfolio has about 7.1%
        annual volatility and a Sharpe ratio of about 0.71. At a correlation of +1, the portfolio has
        the same 10% volatility and 0.50 Sharpe ratio as either sleeve.
        The benefit can shrink if the strategies start losing money together in a market downturn.

        See also

        - :term:`Multistrategy`
        - :term:`Non-correlation`
        - :term:`Covariance matrix`
        - :term:`Sharpe`

        Research and literature

        - Harry Markowitz, `Portfolio Selection <https://doi.org/10.1111/j.1540-6261.1952.tb01525.x>`__, shows how portfolio variance depends on the weights and pairwise covariances of the holdings.

    Non-correlation

        Two return series are uncorrelated when their :term:`Pearson correlation` is zero.
        This means they have no linear relationship over the period measured. Both can still
        lose money in the same period. Their covariance is also zero (see :term:`covariance matrix`).
        See :term:`Spearman rank correlation` for association between ranks and :term:`diversification` for the effect on portfolio risk.

        For example, suppose a market return takes three equally likely values of −2%, 0% and +2%.
        A sleeve earns +1%, −1% and +1%, respectively. Its return depends entirely on the size of the
        market move, yet its correlation with the signed market return is zero. In live data, a
        near-zero sample correlation can also mask changes in the relationship over time.

        See also

        - :term:`Pearson correlation`
        - :term:`Spearman rank correlation`
        - :term:`Covariance matrix`
        - :term:`Diversification`

        Research and literature

        - J. L. Rodgers and W. A. Nicewander, `Thirteen Ways to Look at the Correlation Coefficient <https://doi.org/10.1080/00031305.1988.10475524>`__, examines interpretations of Pearson's correlation coefficient.

    Portfolio sleeve
    Sleeve
    Substrategy
    Subportfolio

        A sleeve groups positions and their allocated capital under one mandate within a larger :term:`portfolio`.
        In a :term:`multistrategy`, each sleeve runs an individual strategy, also called a substrategy or subportfolio.
        For example, a report might attribute 25% of starting :term:`net asset value` to :term:`trend-following` and the rest to cash.
        If the sleeve gains 8% and cash earns zero, its contribution to the portfolio return is 2 percentage points, assuming no transfers during the period.
        Where allocations change, calculate contributions over the subperiods in which those weights applied.

        Two sleeves can trade the same asset under different rules. For example, a trend-following sleeve
        might buy after a price rise while a :term:`mean reversion` sleeve sells. Tracking their positions
        separately lets the manager see what each strategy earned even when the trades offset at portfolio level.
        Browse `vaults tagged Multistrategy on Trading Strategy <https://tradingstrategy.ai/vaults/strategies/multistrategy>`__.

        See also

        - :term:`Multistrategy`
        - :term:`Portfolio`
        - :term:`Net asset value`
        - :term:`Rebalance`

        Research and literature

        - `Orion's guide to managed-account sleeves <https://orionadvisorservices.my.site.com/OrionSupportApp/s/article/Guidance-on-Sleeves-and-Associated-Areas>`__ shows how sleeves within one custodial account can follow different models and have their performance reported separately.

    Weighted average cost

        Weighted average cost (WAC) is the acquisition cost per unit still held under average-cost accounting.
        Buying 30 units at 40 USD and 10 at 60 USD gives a WAC of (1,200 + 600) / 40 = 45 USD before fees.
        Selling 10 units at 50 USD books 50 USD of :term:`realised profit and loss` and leaves the other 30 with the same 45 USD unit cost.
        A later purchase changes that average. Include acquisition fees consistently when comparing it with a sale price.

        For an application to eligible US mutual fund shares, the IRS illustrates how to divide total acquisition cost by the number of shares held.
        See `the IRS average-basis example <https://www.irs.gov/faqs/capital-gains-losses-and-sale-of-home/mutual-funds-costs-distributions-etc/mutual-funds-costs-distributions-etc-1>`__.

    Volume-weighted average price

        Volume-weighted average price (VWAP) weights each execution price by the quantity traded.
        Divide total traded value by total units. A purchase of 20 units at 99 and 80 at 101 has a fill VWAP of 100.60.
        If market VWAP for the same instrument, venue and execution window was 100.80, the buyer paid 0.20 less per unit before fees.
        For a seller, a higher fill VWAP is favourable. State the window because its start and end determine which trades enter the benchmark.
        See also :term:`slippage`.

        Busseti and Boyd use market VWAP as the benchmark for a broker splitting a large order into smaller trades, accounting for uncertainty about how much volume will trade during the session.
        See `Volume Weighted Average Price Optimal Execution <https://web.stanford.edu/~boyd/papers/vwap_opt_exec.html>`__.

    Best bid and offer

        The best bid and offer (BBO) are the highest displayed buy quote and lowest displayed sell quote on a venue's :term:`order book` at a given instant.
        Quotes of 49.95 and 50.05 have a :term:`bid-ask spread` of 0.10, or 20 basis points relative to their midpoint of 50.
        If only 12 units are offered at 50.05, a buyer seeking 20 immediately may pay a higher price for the remainder.
        A narrower spread lowers the quoted cost of crossing the book for quantities available at those quotes.

        Coinbase Exchange exposes the best quotes and sizes at level 1 and offers deeper snapshots at levels 2 and 3.
        See `the Coinbase Exchange order-book API <https://docs.cdp.coinbase.com/api-reference/exchange-api/rest-api/products/get-product-book>`__.

    Maker order

        A maker order adds available quantity to an :term:`order book`. Its resting quantity earns the venue's maker fee treatment when another order trades against it.
        For example, a bid at 49 can wait behind earlier bids at the same price. It may earn a rebate if filled, but can miss the trade if the market rises.
        A single :term:`limit order` can generate both maker and :term:`taker <taker order>` fills if only part executes on arrival.

        Coinbase Advanced applies maker fees to fills against the resting remainder of a partially matched order.
        See `Coinbase Advanced fees <https://help.coinbase.com/en/coinbase/trading-and-funding/advanced-trade/advanced-trade-fees>`__.

    Taker order

        A taker order consumes resting :term:`liquidity` and its immediate fills incur the venue's taker fee schedule.
        A buy :term:`limit order` for ten units at 52 can take six offered at 51 and four at 52.
        Its :term:`volume-weighted average price` is 51.40. The price limit protects against paying more than 52, so an order may fill only partly.

        Coinbase Exchange matches incoming taker orders against open maker orders under price, display and time priority.
        See `Coinbase Markets Trading Rules <https://www.coinbase.com/legal/trading_rules>`__.

    Post-only order

        A post-only order instructs the venue to accept a :term:`limit order` only on terms that allow maker fills.
        Suppose a trader submits a bid at 75 while the lowest offer is 76. If the offer falls to 75 in transit, the bid would take liquidity.
        A venue that rejects crossing post-only orders will reject this bid. Check the venue's handling rule when modelling the fill rate of a :term:`maker order`.

        Coinbase documents rejection of the full order if any part would execute immediately.
        See `Coinbase's order-type documentation <https://help.coinbase.com/en/pro/trading-and-funding/orders/overview-of-order-types-and-settings-stop-limit-market>`__.

    Order book imbalance

        Order book imbalance (OBI) compares displayed buying and selling quantities in a snapshot of the :term:`order book`.
        With bid quantity B and ask quantity A over the same chosen depth, a common measure is (B − A) / (B + A).
        Depths of 90 and 30 units give +0.50. Zero means equal depth, and values approaching −1 indicate a book concentrated on the offer side.
        The ratio is undefined for an empty book. Quotes can be cancelled, so a large positive reading describes available depth and cannot assure a price rise.
        Compare snapshots at the same depth and see :term:`order flow imbalance` for changes between snapshots.

        Gould and Bonart found that best-quote imbalance helped predict the next midpoint move in ten liquid Nasdaq stocks. The improvement over their baseline was greater for large-tick stocks.
        See `Queue Imbalance as a One-Tick-Ahead Price Predictor in a Limit Order Book <https://arxiv.org/abs/1512.03492>`__.

    Order flow imbalance

        Order flow imbalance (OFI) measures net changes in demand at the :term:`best bid and offer` over an interval.
        At unchanged quotes, add increases in bid size and decreases in ask size, and subtract changes in the opposite directions.
        Adding 40 units to the bid and cancelling 15 on the offer gives +55 units even with zero trading volume.

        When the best bid improves, count the new bid queue as added demand. When it falls, count the departed queue as lost demand.
        Apply the opposite signs on the offer side and sum the event contributions.
        Cont, Kukanov and Stoikov found a stronger short-horizon price response to a given imbalance in shallower books.
        See `The Price Impact of Order Book Events <https://arxiv.org/abs/1011.6402>`__.

        Xu, Gould and Howison extend the measure to several book levels. Adding deeper levels improved the fit to price changes over the same interval in their Nasdaq sample.
        See `Multi-Level Order-Flow Imbalance in a Limit Order Book <https://arxiv.org/abs/1907.06230>`__.

    Volatility risk premium

        The volatility risk premium (VRP), quoted in volatility points, is option-implied :term:`volatility` minus expected realised volatility for the same asset and horizon under a common sign convention.
        An annualised implied volatility of 35% against a 30% annualised forecast over the option's remaining month gives a premium of 5 volatility points.
        A positive estimate favours :term:`selling volatility` if the forecast holds and the premium covers costs. An unexpected large move can overwhelm it.

        Historical studies can substitute subsequently realised volatility, which was unknown when the position opened.
        State whether a report uses volatility or squared volatility. Carr and Wu study the related premium in variance units in `Variance Risk Premiums <https://doi.org/10.1093/rfs/hhn038>`__.

        Bollerslev, Tauchen and Zhou used the gap between model-free implied and realised variance to study market return predictability. The variance gap predicted quarterly market excess returns in their sample.
        See `Expected Stock Returns and Variance Risk Premia <https://www.federalreserve.gov/econres/feds/expected-stock-returns-and-variance-risk-premia.htm>`__.

    Holdout set

        A holdout set is a portion of the data reserved to evaluate a rule chosen on other observations.
        For a chronological :term:`backtest`, a researcher might use four years to select the trading rule, freeze its parameters and run it once on year five.
        If the researcher changes an exit after seeing year five, that year has informed the selection. An independent final evaluation then needs fresh observations.
        Leave enough time at the boundary for training trades or return labels to finish before evaluation begins.

        Cawley and Talbot show how repeatedly optimising against a noisy validation score can bias the reported performance and discuss evaluating the full model-selection procedure on separate data.
        See `On Over-fitting in Model Selection and Subsequent Selection Bias in Performance Evaluation <https://www.jmlr.org/papers/v11/cawley10a.html>`__.

    Walk-forward efficiency

        Walk-forward efficiency (WFE) measures how much of a fitted strategy's performance carried into the next unseen period of a :term:`walk-forward analysis`.
        One return-based convention divides annualised out-of-sample return by annualised in-sample return, using the same fee assumptions.
        If those returns are 9% and 15%, WFE is 0.60. With positive fitted performance, 1 means full retention and a negative value means a subsequent loss.

        A small positive denominator can produce an impressive ratio from modest gains, and two losses can produce a positive ratio.
        Report both returns and state how windows were combined. Averaging window ratios can give a different result from comparing aggregate returns.

        Robert Pardo covers how to construct and evaluate successive fitting and test periods in the `Walk-Forward Analysis chapter of The Evaluation and Optimization of Trading Strategies <https://onlinelibrary.wiley.com/doi/abs/10.1002/9781119196969.ch11>`__.

    Combinatorially symmetric cross-validation

        Combinatorially symmetric cross-validation (CSCV) tests how reliably the process of picking a winning strategy transfers to other parts of the same history.
        Align all candidates' returns by date and divide the history into equal contiguous blocks. With six blocks, there are 20 ways to choose three for selection.
        For each choice, select the best candidate by a fixed metric such as :term:`Sharpe`, then rank that same candidate among its peers on the remaining three blocks.

        The ranks give an estimate of the :term:`probability of backtest overfitting`. Some selections use dates later than their evaluation dates.
        Use :term:`walk-forward analysis` to simulate the information available at successive trading decisions.
        Bailey, Borwein, López de Prado and Zhu describe the procedure in `The Probability of Backtest Overfitting <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253>`__.

        The worked examples show how the same splits can also reveal performance decay from selection to evaluation.
        See `the full paper and examples <https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf>`__.

    Probability of backtest overfitting

        The probability of backtest overfitting (PBO) estimates how often choosing the best candidate in sample leads to a below-median rank among the same candidates out of sample.
        In :term:`combinatorially symmetric cross-validation`, count those splits and divide by the number evaluated.
        If the selected winner ranks below the median on 14 of 20 splits, PBO is 70%. Selection has usually favoured a candidate that subsequently lagged its peers.

        Lower values indicate more consistent relative selection under the specified metric and candidate set.
        Even a consistently top-ranked candidate can lose money when all candidates lose. Report the held-out returns alongside the ranks.

        Bailey and colleagues illustrate the rank diagnostic on investment strategy searches and also measure the frequency of losses on the held-out blocks.
        See `The Probability of Backtest Overfitting <https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf>`__.

    Deflated Sharpe ratio

        The deflated Sharpe ratio (DSR) applies the :term:`probabilistic Sharpe ratio` to the winner of a strategy search.
        Its benchmark is the Sharpe ratio expected from the best trial under a no-skill assumption, estimated using the dispersion of trial Sharpes and the :term:`effective number of independent trials`.
        The observed winner's return history supplies the sample length, skewness and kurtosis used to estimate uncertainty.

        DSR is on a probability scale. A value of 0.97 clears a prespecified 95% evidence threshold against the adjusted benchmark, while 0.80 falls short.
        A broader search raises the hurdle for the same observed Sharpe, all else equal.
        See Bailey and López de Prado, `The Deflated Sharpe Ratio <https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551>`__.

        The authors' worked Treasury trading example starts with an annualised Sharpe ratio of 2.5. The statistical hurdle rises once it accounts for the other configurations tested.
        See `the full paper and worked example <https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf>`__.

    Effective number of independent trials

        The effective number of independent trials estimates how many distinct chances a search had to produce a strong result by luck.
        For example, if 40 :term:`backtest` runs consist of identical copies of four mutually independent return histories, the effective count is four.
        With partially correlated variants the count must be estimated. A report using clusters of correlated returns should give the similarity measure and clustering threshold.
        Include unsuccessful trials in the search history. Understating its breadth can inflate the :term:`deflated Sharpe ratio`.

        Bailey and López de Prado outline one approach based on average correlation among trial returns in Appendix A.3 of `The Deflated Sharpe Ratio <https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf#page=14>`__.

    Time-series momentum

        Time-series momentum (TSMOM) uses the direction of an instrument's own past return as a :term:`trend-following` signal.
        For example, a monthly futures rule might go long each contract with a positive trailing 12-month excess return and short each contract with a negative one.
        If all returns are positive, all signals are long. The return sign sets direction, while :term:`position sizing` determines how much risk each contract contributes.

        Moskowitz, Ooi and Pedersen studied this rule across equity index, bond, commodity and currency contracts.
        See :ref:`their time-series momentum study <example-time-series-momentum>` and compare :term:`cross-sectional momentum`.

        Huang and colleagues re-examined the futures evidence. They found weak evidence that an individual contract's past 12-month return predicts its next return and showed that pooled test statistics can overstate the evidence.
        See `Time series momentum: Is it there? <https://scholars.hkbu.edu.hk/en/publications/time-series-momentum-is-it-there-2/>`__.

    Cross-sectional momentum

        Cross-sectional momentum ranks assets by their past returns over a common window and buys the leaders, sometimes also shorting the laggards.
        Suppose three assets returned −2%, −7% and −12%. A long-short rule buys the first and shorts the third.
        With equal dollar legs it profits if the first subsequently outperforms the third by enough to cover costs. A long-only version can lose even if it picks the strongest asset.

        Jegadeesh and Titman formed winner and loser portfolios of US stocks to test persistence in those relative rankings.
        See `Returns to Buying Winners and Selling Losers <https://doi.org/10.1111/j.1540-6261.1993.tb04702.x>`__ and :term:`momentum crash`.

        Asness, Moskowitz and Pedersen studied momentum across eight markets and asset classes. They found that momentum returns shared common variation across markets, which matters when sizing exposures across strategies.
        See `Value and Momentum Everywhere <https://doi.org/10.1111/jofi.12021>`__.

    Dual momentum

        Dual momentum combines a peer ranking (:term:`cross-sectional momentum`) with a test of the winner's own performance (:term:`time-series momentum`).
        In Gary Antonacci's framework, the two decisions are which risky asset to own and whether to hold risky assets at all.
        Suppose the strongest equity fund gained 2% over the lookback while Treasury bills earned 3%.
        A rule requiring the winner to beat bills would move to its defensive holding for the next period. The choice of hurdle and defensive holding both affect reported returns.
        See the discussion of Antonacci in :doc:`Momentum <learn/momentum>`.

        Antonacci tests relative strength and absolute-return filters across several asset pairs and compares the combination with using either filter alone.
        See `Risk Premia Harvesting Through Dual Momentum <https://doi.org/10.2139/SSRN.2042750>`__.

    Residual momentum

        Residual momentum ranks assets on the part of their past returns left over after accounting for common factors such as the market.
        For each observation, subtract the return fitted by the factor model from the observed return, then aggregate those residuals over the ranking window.
        A stock returning 6% in a month when its fitted return was 9% contributes a −3 percentage point residual. Strong raw performance can therefore coincide with weak residual performance.

        Blitz, Huij and Martens used volatility-adjusted residual returns to rank equities in `Residual Momentum <https://pure.eur.nl/en/publications/residual-momentum/>`__ (2011).
        Estimate factor exposures with data available at the ranking date to avoid :term:`look-ahead bias`. See also :term:`factor neutralisation`.

    Cross-sectional reversal

        Cross-sectional reversal takes the opposite side of recent relative performance. It buys laggards, shorts leaders, or does both in anticipation of a change in their ranking.
        If two stocks rose 1% and 5% last week, the first is the relative loser. A paired reversal trade profits before costs if that stock outperforms the second over the holding period.
        Lehmann studied weekly winner-loser reversals in `Fads, Martingales, and Market Efficiency <https://www.nber.org/papers/w2533>`__ (published in 1990).
        At short horizons the :term:`bid-ask spread` on entry and exit can absorb much of a measured reversal. Compare :term:`cross-sectional momentum`.

    Breakout trading

        Breakout trading opens a position when price passes a boundary fixed by an earlier trading range.
        A :term:`Donchian channel` rule might buy on a close above the highest high of the preceding 20 sessions.
        If that high was 105 and today's price reaches 107 but closes at 104, an intraday trigger fires and the closing trigger stays silent.
        In a :term:`backtest`, record the trigger and the first executable price separately. A gap can carry the fill well beyond the boundary.

        Brock, Lakonishok and LeBaron tested trading-range breaks on the Dow Jones Industrial Average.
        Sullivan, Timmermann and White extended the test to a larger family of rules and used a bootstrap to account for data snooping.
        See `Simple Technical Trading Rules and the Stochastic Properties of Stock Returns <https://doi.org/10.1111/j.1540-6261.1992.tb04681.x>`__ and `Data-Snooping, Technical Trading Rule Performance, and the Bootstrap <https://doi.org/10.1111/0022-1082.00163>`__.

    Donchian channel

        A Donchian channel describes the range of the last N bars of :term:`OHLCV` data. Its upper and lower bands are the maximum high and minimum low, and its centre is their arithmetic mean.
        If the last 20 completed sessions span 80 to 100, the centre is 90. A subsequent print at 101 crosses yesterday's upper band.
        For :term:`breakout trading`, lag the channel by one bar when testing a new high. Including the current high in the maximum makes a strict break above it impossible.

        For an implementation reference with all three bands, see `TradingView's Donchian channel calculation <https://www.tradingview.com/support/solutions/43000502253-donchian-channels-dc/>`__.

    Pullback entry

        A pullback entry buys a retreat within an established uptrend or sells a rally within a downtrend.
        A rule might require price above its 100-day :term:`moving average`, then bid 2% below the latest close.
        After a close at 50, the bid is 49. A continuing rally can leave the order unfilled, while a trend reversal can fill it on the way down.
        Compare the fill rate and subsequent returns of these bids with entering immediately. See :term:`limit order`.

        Connors Research gives a stock example that combines a low ConnorsRSI reading with a limit bid below the signal day's close.
        See the entry rules in the `ConnorsRSI Pullback Strategy Guidebook <https://alvarezquanttrading.com/wp-content/uploads/2016/05/ConnorsRSIGuidebook.pdf#page=17>`__.

    Support reclaim

        A support reclaim occurs when price trades below a level previously identified as support, then recovers above it.
        Suppose yesterday's low of 40 is the chosen level. A session that trades at 39 and closes at 41 qualifies under a closing-confirmation rule.
        A :term:`backtest` that requires the close can submit an order after that observation. Crediting the trade with an entry at 39 would introduce :term:`look-ahead bias`.

        Carol Osler analysed orders at a large foreign exchange bank and found that stop-loss and take-profit orders clustered around round numbers, where traders often set support and resistance.
        See `Currency Orders and Exchange-Rate Dynamics <https://www.newyorkfed.org/research/staff_reports/sr125>`__.

    Volatility contraction pattern

        The volatility contraction pattern (VCP), described by Mark Minervini in `Trade Like a Stock Market Wizard <https://www.mheducation.com/highered/mhp/product/trade-like-stock-market-wizard-how-achieve-super-performance-stocks-any-market.html>`__, is a :term:`breakout trading` setup with successively shallower declines within a price base.
        For example, peak-to-trough pullbacks of 16%, 9% and 4% show narrowing swings. Traders also look for lighter volume during the final contraction.
        A rule can use the high of that final swing as its buy trigger. To reproduce the pattern in a :term:`backtest`, specify when each swing becomes identifiable and how volume is compared across swings.

    Ichimoku cloud

        The Ichimoku cloud is the area between two forward-plotted lines used to judge trend direction.
        In the conventional daily settings, first take the midpoint of the highest high and lowest low over each of 9, 26 and 52 sessions.
        The first leading span averages the 9- and 26-session midpoints. The second is the 52-session midpoint. Both are drawn 26 sessions ahead.

        If the spans plotted at today's date are 96 and 100, a close at 103 is above the cloud and passes a common bullish trend filter.
        A close at 98 is inside it. To reproduce the chart in a :term:`backtest`, compare today's close with spans calculated 26 sessions earlier.
        Reversing that alignment can introduce :term:`look-ahead bias`.

        For the formulas and plot offsets, see `TradingView's Ichimoku Cloud documentation <https://www.tradingview.com/support/solutions/43000589152-ichimoku-cloud/>`__.

    Supertrend

        Supertrend is a :term:`technical indicator` that tracks a trailing price boundary and switches trend direction when price breaches it.
        Start with the bar's high-low midpoint and add or subtract a multiple of :term:`average true range (ATR)`.
        A midpoint of 100, ATR of 2 and multiplier of 3 give initial bands of 94 and 106.

        In an uptrend the active lower band ratchets upward as new lower bands rise. A close below the trailing level turns the trend down and activates the upper band.
        A larger multiplier requires a wider adverse move from the reference price, usually reducing switches at the cost of a slower exit.
        Specify the ATR lookback and whether the rule waits for the close.

        TradingView documents how its implementation carries both bands forward and determines which band is active at each close.
        See `the Supertrend calculation and trend rules <https://www.tradingview.com/support/solutions/43000634738-supertrend/>`__.

    Pairs trading

        Pairs trading buys one instrument and shorts a related one when their prices diverge, seeking to profit as the gap closes.
        Suppose one share of A usually trades near twice the price of B. With A at 105 and B at 50, a trader shorts one A and buys two B.
        If A reaches 106 and B reaches 53, the spread falls from 5 to zero and the trade gains 5 before fees and borrow costs.
        A change in the relationship can leave a widening loss on both legs combined.

        Gatev, Goetzmann and Rouwenhorst matched stocks by the historical distance between normalised prices. Other methods use :term:`cointegration` to estimate a :term:`hedge ratio`.
        See `Pairs Trading: Performance of a Relative-Value Arbitrage Rule <https://doi.org/10.1093/rfs/hhj020>`__.

        For a worked cryptocurrency example, Leung and Nguyen estimate cointegrating portfolios and use deviations from the estimated relationship as entry signals.
        See `Constructing Cointegrated Cryptocurrency Portfolios for Statistical Arbitrage <https://doi.org/10.1108/SEF-08-2018-0264>`__.

    Cointegration

        Price series that drift over time are cointegrated if a fixed linear combination of them is stationary, with fluctuations around a stable level.
        In :term:`pairs trading`, a candidate spread might be the price of A minus 1.5 times the price of B.
        Strong :term:`Pearson correlation` between daily returns can coexist with a spread that wanders for years.

        In the Engle–Granger procedure, estimate a long-run relation and test its residuals for a unit root using cointegration-specific critical values.
        Rejection supports a stationary spread over the fitted period. Its trading value also depends on how quickly it converges, costs and whether the relationship persists.
        See Engle and Granger, `Co-integration and Error Correction <https://doi.org/10.2307/1913236>`__ (1987).

        The original paper also relates cointegration to error correction, which models how changes in the individual series respond to departures from their long-run relationship.
        See `the full Engle–Granger paper <https://users.ssc.wisc.edu/~behansen/718/EngleGranger1987.pdf>`__.

    Hedge ratio

        A hedge ratio specifies the offsetting exposure required per unit of the position being hedged. Its units depend on how the hedge is estimated.
        A portfolio with market :term:`beta` of 1.2 needs about 120,000 USD short in a beta-one index to offset the estimated market exposure of a 100,000 USD long.
        For futures, divide that dollar amount by the notional value per contract to obtain the order quantity.
        By contrast, a :term:`pairs trading` regression in share prices can give a ratio in shares of B per share of A. Assess a hedge by the exposure remaining after execution.

        Ederington tests minimum-variance hedges for spot positions using futures. When the spot and futures price changes are expressed in compatible units, that hedge ratio is their covariance divided by the variance of the futures price change.
        See `The Hedging Performance of the New Futures Markets <https://doi.org/10.1111/j.1540-6261.1979.tb02077.x>`__.

    Dollar-neutral portfolio

        A dollar-neutral portfolio has equal long and short market values in the reporting currency at the time of measurement.
        With 60,000 USD on each side, net dollar exposure is zero and gross exposure is 120,000 USD.
        If the longs have :term:`beta` of 1.4 and the shorts 0.8, a 1% market rise implies an estimated gain of 840 − 480 = 360 USD from market exposure alone.
        A :term:`market neutral strategy` targeting zero beta would need to adjust its holdings or :term:`hedge ratio`.

        Frazzini and Pedersen illustrate a different construction. Their betting-against-beta factor scales the dollar sizes of its low- and high-beta legs so that each has the same estimated beta exposure.
        See `Betting Against Beta <https://www.nber.org/papers/w16601>`__.

    Funding-rate carry

        Funding-rate carry seeks income from recurring payments on a :term:`perpetual future`, usually with an offsetting spot or futures position.
        Where a positive :term:`funding rate` means longs pay shorts, buying spot and shorting 50,000 USD of the perpetual earns 5 USD at a settlement rate of 1 basis point.
        If financing and trading costs allocated to that interval total 7 USD, net carry is −2 USD before any change in the spot–perpetual spread.
        A favourable current rate can reverse at the next settlement. Report receipts on actual notional and returns on the capital committed to both legs.

        Ackerer, Hugonnier and Jermann model how funding links perpetual futures prices to spot. For a concrete settlement example, Hyperliquid documents its payment calculation and sign convention.
        See `Perpetual Futures Pricing <https://www.nber.org/papers/w32936>`__ and `Hyperliquid's funding rules <https://hyperliquid.gitbook.io/hyperliquid-docs/trading/funding>`__.

    Constant-mix strategy

        A constant-mix strategy trades back to fixed portfolio weights on a schedule or when weights cross a tolerance band.
        Suppose a portfolio starts with 50 USD in stock and 50 USD in cash. After the stock gains 20%, total value is 110 USD.
        Restoring equal weights means selling 5 USD of stock. A subsequent price fall triggers buying at the next :term:`rebalance`.
        Perold and Sharpe's `Dynamic Strategies for Asset Allocation <https://web.stanford.edu/class/msande348/papers/PeroldSharpe.pdf>`__ explains why this rule benefits from reversals and can lag :term:`buy and hold` in a sustained trend.
        See :doc:`Portfolio construction <learn/portfolio-construction>`.

    Volatility harvesting

        Volatility harvesting seeks to increase compounded portfolio growth by repeatedly rebalancing assets whose relative prices fluctuate.
        In the :term:`constant-mix strategy` example, rebalancing leaves 55 USD each in stock and cash after the stock rises 20%.
        If the stock then returns to its starting price, the shares are worth 55 / 1.20, or 45.83 USD. Together with cash the portfolio holds 100.83 USD, against 100 USD for :term:`buy and hold`.

        The 0.83 USD advantage depends on the reversal and excludes :term:`transaction cost`. If the stock instead keeps rising, the rebalance has reduced the position in the winner.
        Compare compounded returns after costs over the same price path and starting allocation.

        Willenbrock compares rebalanced and buy-and-hold portfolios and traces the rebalanced portfolio's diversification return to trades that sell assets after relative gains and buy after relative declines.
        See `Diversification Return, Portfolio Rebalancing, and the Commodity Return Puzzle <https://arxiv.org/abs/1109.1256>`__.

    Time stop

        A time stop closes a position once a specified holding period expires. A :term:`cross-sectional reversal` rule might expect convergence within three sessions and exit on the fourth session's open.
        This releases capital even when the price has barely moved. A price-based :term:`stop loss` can still close the trade earlier.
        To evaluate the deadline, compare net returns and time invested across holding periods on a :term:`holdout set`.

        Kitapbayev and Leung study a finite liquidation deadline for a mean-reverting position and show how the optimal exit boundary changes as the deadline approaches.
        See `Mean Reversion Trading with Sequential Deadlines and Transaction Costs <https://arxiv.org/abs/1707.03498>`__.
