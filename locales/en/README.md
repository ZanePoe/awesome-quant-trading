# Awesome Quant Trading [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> An awesome list of open-source resources for equities and quantitative trading: data & data platforms, research frameworks, backtesting engines, trading systems & execution, quantitative computing libraries, and learning resources.
> [Archived] = long-term unmaintained. Entries are released under CC0-1.0; each included repository follows its own open-source license.
🌐 [简体中文](../../README.md) · **English** · [Español](../es/README.md) · [Français](../fr/README.md) · [हिन्दी](../hi/README.md)
## Contents

- [Data & Data Platforms](#data--data-platforms)
- [Research Frameworks](#research-frameworks)
- [Backtesting Engines](#backtesting-engines)
- [Trading Systems & Execution](#trading-systems--execution)
- [Quantitative Computing Libraries](#quantitative-computing-libraries)
- [Learning Resources & Reading Lists](#learning-resources--reading-lists)

## Data & Data Platforms

- [Open-Dev-Society/OpenStock](https://github.com/Open-Dev-Society/OpenStock) — Open-source market data platform aggregating quotes and multi-market data (seed anchor) — ⭐ 22295 · `TypeScript` · `AGPL-3.0` · push 2026-11-22
- [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) — Yahoo Finance data download library, the de facto standard for free market data — ⭐ 26014 · `Python` · `Apache-2.0` · push 2026-11-26
- [OpenBB](https://github.com/openbq-org/OpenBB) — Open-source investment research terminal with multi-source data and an analytics workbench (the original OpenBB-finance/OpenBB request returns a 301 redirect; canonical name openbq-org/OpenBB, re-confirmed by the owner on 2026-11-27) — ⭐ 75778 · `Python` · `NOASSERTION` · push 2026-11-25
- [akfamily/akshare](https://github.com/akfamily/akshare) — Full-stack data fetcher friendly to the Chinese ecosystem, covering A-shares/futures/funds/macro — ⭐ 23491 · `Python` · `MIT` · push 2026-11-25
- [alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py) — Official Alpaca Python SDK with commission-free quotes and trading API — ⭐ 1613 · `Python` · `Apache-2.0` · push 2026-11-26
- [Hithink-Tech-Org/Financial-API](https://github.com/Hithink-Tech-Org/Financial-API) — Tonghuashun (HiThink) official A-share financial data service with four access paths — REST API/MCP/Node CLI/Python SDK — covering real-time quotes, historical daily K-lines, limit-up/down pools, dragon-tiger lists, hot rankings and financial statements (the public access scope excludes minute K-lines/tick/Level-2/Hong Kong and US market quotes) — ⭐ 6250 · `HTML` · `MIT` · push 2026-12-14
- [komako-workshop/digital-oracle](https://github.com/komako-workshop/digital-oracle) — Keyless macro and real-world price atlas with a zero-dependency MCP server and Agent Skill, aggregating 34 live sources including Polymarket, Kalshi, FRED, CFTC, GPU/LLM prices, Shanghai gold premium, shipping and A-share quotes — ⭐ 1058 · `Python` · `MIT` · push 2026-12-17

## Research Frameworks

- [qusong0627/QuantMind](https://github.com/qusong0627/QuantMind) — AI-native multi-market quantitative platform integrating the Qlib/RD-Agent ecosystem (seed anchor) — ⭐ 2025 · `Python` · `AGPL-3.0` · push 2026-11-26
- [microsoft/qlib](https://github.com/microsoft/qlib) — Microsoft's AI quantitative investment platform, end to end from data layer to ML factors to strategies — ⭐ 50616 · `Python` · `MIT` · push 2026-11-04
- [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) — Microsoft's LLM multi-agent R&D automation framework driving factor mining and model iteration — ⭐ 15512 · `Python` · `MIT` · push 2026-10-21
- [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) — End-to-end financial reinforcement learning framework and tutorials — ⭐ 17190 · `Jupyter Notebook` · `MIT` · push 2026-11-18

## Backtesting Engines

- [mementum/backtrader](https://github.com/mementum/backtrader) — Classic Python event-driven backtesting framework — ⭐ 23814 · `Python` · `GPL-3.0` · push 2024-08-19
- [stefan-jansen/zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) — Actively maintained successor of the Quantopian legacy backtesting engine — ⭐ 2022 · `Python` · `Apache-2.0` · push 2026-11-25
- [quantopian/zipline](https://github.com/quantopian/zipline) — Quantopian legacy event-driven backtesting engine (historical source) — ⭐ 20271 · `Python` · `Apache-2.0` · push 2024-02-13
- [polakowo/vectorbt](https://github.com/polakowo/vectorbt) — High-performance vectorized backtesting and analytics library — ⭐ 9960 · `Python` · `NOASSERTION` · push 2026-11-11

## Trading Systems & Execution

- [QuantConnect/Lean](https://github.com/QuantConnect/Lean) — QuantConnect open-source engine, multi-asset backtesting and live trading for equities/futures/crypto — ⭐ 22737 · `C#` · `Apache-2.0` · push 2026-11-25
- [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) — Open-source crypto quantitative trading bot with integrated strategy/backtesting/execution — ⭐ 57311 · `Python` · `GPL-3.0` · push 2026-11-26
- [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) — Open-source market-making bot with on-chain and centralized venue integrations — ⭐ 21411 · `Python` · `Apache-2.0` · push 2026-11-26
- [jesse-ai/jesse](https://github.com/jesse-ai/jesse) — Lightweight Python crypto trading framework and backtester — ⭐ 8839 · `Python` · `MIT` · push 2026-11-23
- [pysystemtrade](https://github.com/pst-group/pysystemtrade) — Rob Carver's production-grade systematic futures trading system (renamed from robcarver17/pysystemtrade to pst-group, re-confirmed by the owner on 2026-11-27) — ⭐ 3643 · `Python` · `GPL-3.0` · push 2026-11-02

## Quantitative Computing Libraries

- [lballabio/QuantLib](https://github.com/lballabio/QuantLib) — Foundational C++ quantitative finance library (pricing/risk/yield curves) — ⭐ 7809 · `C++` · `NOASSERTION` · push 2026-11-26
- [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python) — Python wrapper of the TA-Lib technical indicators library — ⭐ 12434 · `Cython` · `BSD-2-Clause` · push 2026-11-21
- [cvxpy/cvxpy](https://github.com/cvxpy/cvxpy) — Convex optimization modeling language, a common base for portfolio optimization — ⭐ 6403 · `C++` · `Apache-2.0` · push 2026-11-26
- [goldmansachs/gs-quant](https://github.com/goldmansachs/gs-quant) — Goldman Sachs' open-source quantitative Python library (backtesting/portfolio/data connectors) — ⭐ 14475 · `Python` · `Apache-2.0` · push 2026-11-26
- [matplotlib/mplfinance](https://github.com/matplotlib/mplfinance) — Matplotlib financial charting extension (candlestick charts/technical indicators) — ⭐ 4473 · `Python` · `NOASSERTION` · push 2024-08-08 **[Archived]**
- [xgboosted/pandas-ta-classic](https://github.com/xgboosted/pandas-ta-classic) — Community-consensus successor fork of the deleted twopirllc/pandas-ta, shipped as an independent PyPI package, with 250+ technical indicators and candlestick patterns — ⭐ 494 · `Python` · `MIT` · push 2026-11-27 (included per the Window 1 adjudication)
- [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) — Quant-trading math function library and MCP server (150 tools, option pricing / Kelly sizing callable directly), with built-in multiple-testing correction and Deflated Sharpe: feed daily-return CSVs to flag backtest overfitting — ⭐ 3814 · `Python` · `MIT` · push 2026-12-10

## Learning Resources & Reading Lists

- [XQuant: Everyone Can Be a Quant Trader](https://github.com/xingwudao/xquant-beginner) — Official companion open-source book repository (seed anchor): run backtesting, risk assessment and factor research from scratch with AI and Python — ⭐ 901 · `TypeScript` · `NOASSERTION` · push 2026-11-02 · no authoritative URL was obtained for the standalone publication page, so both channels use the GitHub companion repository as the reference
- [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) — Companion code repository for the book "Machine Learning for Trading" — ⭐ 22080 · `Jupyter Notebook` · `MIT` · push 2026-11-25
- [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) — The largest Awesome list of quantitative finance resources — ⭐ 30938 · `Python` · license field measured as none · push 2026-11-27
- [wangzhe3224/awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) — Curated list of systematic trading and machine learning resources — ⭐ 5423 · `HTML` · `MIT` · push 2026-11-23
