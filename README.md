# Awesome Quant Trading [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> 股票与量化交易开源资源合集：数据与数据平台、研究框架、回测引擎、交易系统与执行、量化计算库、学习资源与书单。
> [Archived] = 长期无更新。条目采用 CC0-1.0 发布，各收录仓库遵循其自身开源协议。

🌐 **简体中文** · [English](locales/en/README.md) · [Español](locales/es/README.md) · [Français](locales/fr/README.md) · [हिन्दी](locales/hi/README.md)
## Contents

- [数据与数据平台](#数据与数据平台)
- [研究框架](#研究框架)
- [回测引擎](#回测引擎)
- [交易系统与执行](#交易系统与执行)
- [量化计算库](#量化计算库)
- [学习资源与书单](#学习资源与书单)

## 数据与数据平台

- [Open-Dev-Society/OpenStock](https://github.com/Open-Dev-Society/OpenStock) — 开源市场数据平台，聚合行情与多市场数据（种子锚点） — ⭐ 22295 · `TypeScript` · `AGPL-3.0` · push 2026-11-22
- [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) — Yahoo Finance 数据下载库，免费行情数据的事实标准 — ⭐ 26014 · `Python` · `Apache-2.0` · push 2026-11-26
- [OpenBB](https://github.com/openbq-org/OpenBB) — 开源投研终端，多源数据与分析工作台（原 OpenBB-finance/OpenBB 请求 301 重定向，规范名 openbq-org/OpenBB，负责人 2026-11-27 复核确认） — ⭐ 75778 · `Python` · `NOASSERTION` · push 2026-11-25
- [akfamily/akshare](https://github.com/akfamily/akshare) — 中文生态友好的全栈数据获取器，覆盖 A 股/期货/基金/宏观 — ⭐ 23491 · `Python` · `MIT` · push 2026-11-25
- [alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py) — Alpaca 官方 Python SDK，免佣行情与交易 API — ⭐ 1613 · `Python` · `Apache-2.0` · push 2026-11-26
- [Hithink-Tech-Org/Financial-API](https://github.com/Hithink-Tech-Org/Financial-API) — 同花顺官方 A 股金融数据服务，REST API/MCP/Node CLI/Python SDK 四路接入，覆盖实时行情、历史日K、涨跌停池、龙虎榜、热榜与财报（公开接入范围不含分钟K/tick/Level-2/港美股行情） — ⭐ 6250 · `HTML` · `MIT` · push 2026-12-14
- [komako-workshop/digital-oracle](https://github.com/komako-workshop/digital-oracle) — 免 API Key 的宏观与真实世界价格图谱兼零依赖 MCP 服务/Agent Skill，聚合 Polymarket、Kalshi、FRED、CFTC、GPU/LLM 价格、上海金溢价、航运与 A 股等 34 个数据源 — ⭐ 1058 · `Python` · `MIT` · push 2026-12-17

## 研究框架

- [qusong0627/QuantMind](https://github.com/qusong0627/QuantMind) — AI 原生多市场量化平台，集成 Qlib/RD-Agent 生态（种子锚点） — ⭐ 2025 · `Python` · `AGPL-3.0` · push 2026-11-26
- [microsoft/qlib](https://github.com/microsoft/qlib) — 微软 AI 量化投资平台，数据层到 ML 因子到策略端到端 — ⭐ 50616 · `Python` · `MIT` · push 2026-11-04
- [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) — 微软 LLM 多智能体研发自动化框架，驱动因子挖掘与模型迭代 — ⭐ 15512 · `Python` · `MIT` · push 2026-10-21
- [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) — 金融强化学习端到端框架与教程 — ⭐ 17190 · `Jupyter Notebook` · `MIT` · push 2026-11-18

## 回测引擎

- [mementum/backtrader](https://github.com/mementum/backtrader) — 经典 Python 事件驱动回测框架 — ⭐ 23814 · `Python` · `GPL-3.0` · push 2024-08-19
- [stefan-jansen/zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) — Quantopian 遗产回测引擎的活跃维护后继 — ⭐ 2022 · `Python` · `Apache-2.0` · push 2026-11-25
- [quantopian/zipline](https://github.com/quantopian/zipline) — Quantopian 遗产事件驱动回测引擎（历史源头） — ⭐ 20271 · `Python` · `Apache-2.0` · push 2024-02-13
- [polakowo/vectorbt](https://github.com/polakowo/vectorbt) — 高性能向量化回测与分析库 — ⭐ 9960 · `Python` · `NOASSERTION` · push 2026-11-11

## 交易系统与执行

- [QuantConnect/Lean](https://github.com/QuantConnect/Lean) — QuantConnect 开源引擎，股票/期货/加密多资产回测与实盘 — ⭐ 22737 · `C#` · `Apache-2.0` · push 2026-11-25
- [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) — 开源加密货币量化交易机器人，策略/回测/执行一体化 — ⭐ 57311 · `Python` · `GPL-3.0` · push 2026-11-26
- [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) — 开源做市机器人，链上/中心化交易场所集成 — ⭐ 21411 · `Python` · `Apache-2.0` · push 2026-11-26
- [jesse-ai/jesse](https://github.com/jesse-ai/jesse) — 轻量 Python 加密交易框架与回测器 — ⭐ 8839 · `Python` · `MIT` · push 2026-11-23
- [pysystemtrade](https://github.com/pst-group/pysystemtrade) — Rob Carver 生产级系统化期货交易系统（原 robcarver17/pysystemtrade 重命名至 pst-group，负责人 2026-11-27 复核确认） — ⭐ 3643 · `Python` · `GPL-3.0` · push 2026-11-02

## 量化计算库

- [lballabio/QuantLib](https://github.com/lballabio/QuantLib) — C++ 量化金融基础库（定价/风控/收益率曲线） — ⭐ 7809 · `C++` · `NOASSERTION` · push 2026-11-26
- [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python) — TA-Lib 技术指标库的 Python 封装 — ⭐ 12434 · `Cython` · `BSD-2-Clause` · push 2026-11-21
- [cvxpy/cvxpy](https://github.com/cvxpy/cvxpy) — 凸优化建模语言，组合优化常用基座 — ⭐ 6403 · `C++` · `Apache-2.0` · push 2026-11-26
- [goldmansachs/gs-quant](https://github.com/goldmansachs/gs-quant) — 高盛开源量化 Python 库（回测/组合/数据连接器） — ⭐ 14475 · `Python` · `Apache-2.0` · push 2026-11-26
- [matplotlib/mplfinance](https://github.com/matplotlib/mplfinance) — Matplotlib 金融图表扩展（K 线/技术指标） — ⭐ 4473 · `Python` · `NOASSERTION` · push 2024-08-08 **[Archived]**
- [xgboosted/pandas-ta-classic](https://github.com/xgboosted/pandas-ta-classic) — 原 twopirllc/pandas-ta（已删除）的社区共识后继 fork，独立 PyPI 包发行，250+ 技术指标与蜡烛图形态 — ⭐ 494 · `Python` · `MIT` · push 2026-11-27
- [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) — 量化交易数学函数库兼 MCP 服务（150 工具，期权定价/Kelly 仓位可直接调用），内置多重检验校正与 Deflated Sharpe，喂日收益率 CSV 即可判定回测过拟合偏差 — ⭐ 3814 · `Python` · `MIT` · push 2026-12-10

## 学习资源与书单

- [《XQuant：人人都是量化交易员》](https://github.com/xingwudao/xquant-beginner) — 官方配套开源书仓库（种子锚点）：用 AI 与 Python 从零跑通回测、风险评估与因子研究 — ⭐ 901 · `TypeScript` · `NOASSERTION` · push 2026-11-02
- [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) — 《Machine Learning for Trading》书籍配套代码仓库 — ⭐ 22080 · `Jupyter Notebook` · `MIT` · push 2026-11-25
- [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) — 最大规模的量化金融资源 Awesome 清单 — ⭐ 30938 · `Python` · license 字段实测 none · push 2026-11-27
- [wangzhe3224/awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) — 系统化交易与机器学习资源精选清单 — ⭐ 5423 · `HTML` · `MIT` · push 2026-11-23
