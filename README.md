# Awesome Quant Trading [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> 股票与量化交易开源资源合集（v1，2026-11-29 窗口1裁定整合版）。风格对标 awesome-generative-ai。
> stars/license/last_push 逐字转录自 GitHub REST API 实测响应（双通道独立核验）；[Archived] = 最近 push 早于 2024-11-27（超过 2 年）。
> 完整审计快照与逐条核验元数据见 [`data/catalog-audit.json`](data/catalog-audit.json)；条目采用 CC0-1.0 发布，各收录仓库遵循其自身开源协议。

🌐 **简体中文** · [English](locales/en/README.md) · [Español](locales/es/README.md) · [Français](locales/fr/README.md) · [हिन्दी](locales/hi/README.md)
## Contents

- [数据与数据平台](#数据与数据平台)
- [研究框架](#研究框架)
- [回测引擎](#回测引擎)
- [交易系统与执行](#交易系统与执行)
- [量化计算库](#量化计算库)
- [学习资源与书单](#学习资源与书单)
- [已裁决关闭的候选](#已裁决关闭的候选窗口12026-11-29)

## 数据与数据平台

- [Open-Dev-Society/OpenStock](https://github.com/Open-Dev-Society/OpenStock) — 开源市场数据平台，聚合行情与多市场数据（种子锚点） — ⭐ 22295 · `TypeScript` · `AGPL-3.0` · push 2026-11-22
- [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) — Yahoo Finance 数据下载库，免费行情数据的事实标准 — ⭐ 26014 · `Python` · `Apache-2.0` · push 2026-11-26
- [OpenBB](https://github.com/openbq-org/OpenBB) — 开源投研终端，多源数据与分析工作台（原 OpenBB-finance/OpenBB 请求 301 重定向，规范名 openbq-org/OpenBB，负责人 2026-11-27 复核确认） — ⭐ 75778 · `Python` · `NOASSERTION` · push 2026-11-25
- [akfamily/akshare](https://github.com/akfamily/akshare) — 中文生态友好的全栈数据获取器，覆盖 A 股/期货/基金/宏观 — ⭐ 23491 · `Python` · `MIT` · push 2026-11-25
- [alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py) — Alpaca 官方 Python SDK，免佣行情与交易 API — ⭐ 1613 · `Python` · `Apache-2.0` · push 2026-11-26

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
- [xgboosted/pandas-ta-classic](https://github.com/xgboosted/pandas-ta-classic) — 原 twopirllc/pandas-ta（已删除）的社区共识后继 fork，独立 PyPI 包发行，250+ 技术指标与蜡烛图形态 — ⭐ 494 · `Python` · `MIT` · push 2026-11-27（窗口1 裁定收录）

## 学习资源与书单

- [《XQuant：人人都是量化交易员》](https://github.com/xingwudao/xquant-beginner) — 官方配套开源书仓库（种子锚点）：用 AI 与 Python 从零跑通回测、风险评估与因子研究 — ⭐ 901 · `TypeScript` · `NOASSERTION` · push 2026-11-02 · 独立出版页未获权威 URL，双通道以 GitHub 配套仓库为准
- [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) — 《Machine Learning for Trading》书籍配套代码仓库 — ⭐ 22080 · `Jupyter Notebook` · `MIT` · push 2026-11-25
- [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) — 最大规模的量化金融资源 Awesome 清单 — ⭐ 30938 · `Python` · license 字段实测 none · push 2026-11-27
- [wangzhe3224/awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) — 系统化交易与机器学习资源精选清单 — ⭐ 5423 · `HTML` · `MIT` · push 2026-11-23

## 已裁决关闭的候选（窗口1，2026-11-29）

- ~~[twopirllc/pandas-ta](https://github.com/twopirllc/pandas-ta)~~ — 已裁定：确定社区共识后继 **xgboosted/pandas-ta-classic**，已收录至上表「量化计算库」。裁定依据：双通道盲采＋负责人第三通道；PyPI 包 pandas-ta-classic 的 project_urls（Homepage/Repository/Bug Tracker）机械指向该仓库，核心 API 实测 200 逐字节一致，整名检索首位 494★ 对第二名 4★ 无并列共识。核验记录见 `data/catalog-audit.json`（`window1_adjudication_20261129` 节）。
- ~~[enzoadduci/awesome-quantative-finance](https://github.com/enzoadduci/awesome-quantative-finance)~~ — 已裁定：**剔除**（双通道一致）。原拼写与 quantitative 变体核心 API 均实测 404，owner 用户亦不存在，整名检索无同名仓库；维持剔除，不新增卡点。
- 窗口后计数：收录 28（27+1）· 待核验 0 · 剔除关闭 1 · 重复 URL 0

## 核验说明

- 双通道独立核验：研究分析员全量首采（30 份 API 原始响应存档）＋ 独立核验员对 12+1 快照清单盲采复测（13 份存档），重叠 12 项 license/push 日期 100% 一致，stars 仅 ±1 的采样窗口漂移；两处仓库重命名由负责人本人复测确认。
- 条目格式与分类符合 awesome-repo-curator 规范；无虚构 URL；全部收录条目均有实测 HTTP 200 记录。
