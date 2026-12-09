# Awesome Quant Trading [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> Collection de ressources open source sur les actions et le trading quantitatif (v1, version intégrant les décisions d'arbitrage de la fenêtre 1 du 2026-11-29). Style aligné sur awesome-generative-ai.
> Les étoiles, la licence et la date de dernier push sont recopiés mot pour mot des réponses mesurées de l'API REST de GitHub (double vérification indépendante par deux canaux) ; `[Archived]` = dernier push antérieur au 2024-11-27 (plus de 2 ans).
> L'instantané d'audit complet et les métadonnées de vérification article par article sont disponibles dans [`data/catalog-audit.json`](data/catalog-audit.json) ; les entrées sont publiées sous CC0-1.0 et chaque dépôt inclus reste soumis à sa propre licence open source.
🌐 [简体中文](../../README.md) · [English](../en/README.md) · [Español](../es/README.md) · **Français** · [हिन्दी](../hi/README.md)
## Contents

- [Données et plateformes de données](#données-et-plateformes-de-données)
- [Frameworks de recherche](#frameworks-de-recherche)
- [Moteurs de backtest](#moteurs-de-backtest)
- [Systèmes de trading et exécution](#systèmes-de-trading-et-exécution)
- [Bibliothèques de calcul quantitatif](#bibliothèques-de-calcul-quantitatif)
- [Ressources d'apprentissage et bibliographie](#ressources-dapprentissage-et-bibliographie)
- [Candidats clos par décision (fenêtre 1, 2026-11-29)](#candidats-clos-par-décision-fenêtre-1-2026-11-29)

## Données et plateformes de données

- [Open-Dev-Society/OpenStock](https://github.com/Open-Dev-Society/OpenStock) — Plateforme open source de données de marché agrégeant cotations et données multi-marchés (ancre de démarrage) — ⭐ 22295 · `TypeScript` · `AGPL-3.0` · push 2026-11-22
- [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) — Bibliothèque de téléchargement de données Yahoo Finance, standard de fait des données de marché gratuites — ⭐ 26014 · `Python` · `Apache-2.0` · push 2026-11-26
- [OpenBB](https://github.com/openbq-org/OpenBB) — Terminal open source de recherche en investissement, données multi-sources et espace de travail d'analyse (l'ancienne URL OpenBB-finance/OpenBB renvoie une redirection 301 ; nom canonique openbq-org/OpenBB, reconfirmé par le responsable le 2026-11-27) — ⭐ 75778 · `Python` · `NOASSERTION` · push 2026-11-25
- [akfamily/akshare](https://github.com/akfamily/akshare) — Collecteur de données full stack adapté à l'écosystème sinophone, couvrant actions A, contrats à terme, fonds et macroéconomie — ⭐ 23491 · `Python` · `MIT` · push 2026-11-25
- [alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py) — SDK Python officiel d'Alpaca, API de cotations et de trading sans commission — ⭐ 1613 · `Python` · `Apache-2.0` · push 2026-11-26

## Frameworks de recherche

- [qusong0627/QuantMind](https://github.com/qusong0627/QuantMind) — Plateforme quantitative multi-marchés native IA, intégrant les écosystèmes Qlib/RD-Agent (ancre de démarrage) — ⭐ 2025 · `Python` · `AGPL-3.0` · push 2026-11-26
- [microsoft/qlib](https://github.com/microsoft/qlib) — Plateforme d'investissement quantitatif par IA de Microsoft, du niveau données aux facteurs ML et aux stratégies, bout en bout — ⭐ 50616 · `Python` · `MIT` · push 2026-11-04
- [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) — Framework multi-agents LLM d'automatisation de R&D de Microsoft, pilotant la découverte de facteurs et l'itération des modèles — ⭐ 15512 · `Python` · `MIT` · push 2026-10-21
- [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) — Framework bout en bout et tutoriels de reinforcement learning financier — ⭐ 17190 · `Jupyter Notebook` · `MIT` · push 2026-11-18

## Moteurs de backtest

- [mementum/backtrader](https://github.com/mementum/backtrader) — Framework Python classique de backtest piloté par événements — ⭐ 23814 · `Python` · `GPL-3.0` · push 2024-08-19
- [stefan-jansen/zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) — Successeur activement maintenu du moteur de backtest hérité de Quantopian — ⭐ 2022 · `Python` · `Apache-2.0` · push 2026-11-25
- [quantopian/zipline](https://github.com/quantopian/zipline) — Moteur de backtest hérité Quantopian piloté par événements (source historique) — ⭐ 20271 · `Python` · `Apache-2.0` · push 2024-02-13
- [polakowo/vectorbt](https://github.com/polakowo/vectorbt) — Bibliothèque performante de backtest et d'analyse vectorisés — ⭐ 9960 · `Python` · `NOASSERTION` · push 2026-11-11

## Systèmes de trading et exécution

- [QuantConnect/Lean](https://github.com/QuantConnect/Lean) — Moteur open source de QuantConnect, backtest et trading en direct multi-actifs (actions, contrats à terme, crypto) — ⭐ 22737 · `C#` · `Apache-2.0` · push 2026-11-25
- [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) — Robot open source de trading quantitatif de crypto-monnaies, stratégies, backtest et exécution intégrés — ⭐ 57311 · `Python` · `GPL-3.0` · push 2026-11-26
- [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) — Robot de tenue de marché open source, intégrant places d'échange on-chain et centralisées — ⭐ 21411 · `Python` · `Apache-2.0` · push 2026-11-26
- [jesse-ai/jesse](https://github.com/jesse-ai/jesse) — Framework Python léger de trading crypto et de backtest — ⭐ 8839 · `Python` · `MIT` · push 2026-11-23
- [pysystemtrade](https://github.com/pst-group/pysystemtrade) — Système de trading systématique de contrats à terme de niveau production par Rob Carver (renommé de robcarver17/pysystemtrade vers pst-group, reconfirmé par le responsable le 2026-11-27) — ⭐ 3643 · `Python` · `GPL-3.0` · push 2026-11-02

## Bibliothèques de calcul quantitatif

- [lballabio/QuantLib](https://github.com/lballabio/QuantLib) — Bibliothèque fondamentale de finance quantitative en C++ (tarification, gestion du risque, courbes de taux) — ⭐ 7809 · `C++` · `NOASSERTION` · push 2026-11-26
- [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python) — Wrapper Python de la bibliothèque d'indicateurs techniques TA-Lib — ⭐ 12434 · `Cython` · `BSD-2-Clause` · push 2026-11-21
- [cvxpy/cvxpy](https://github.com/cvxpy/cvxpy) — Langage de modélisation d'optimisation convexe, socle courant de l'optimisation de portefeuille — ⭐ 6403 · `C++` · `Apache-2.0` · push 2026-11-26
- [goldmansachs/gs-quant](https://github.com/goldmansachs/gs-quant) — Bibliothèque Python quantitative open source de Goldman Sachs (backtest, portefeuille, connecteurs de données) — ⭐ 14475 · `Python` · `Apache-2.0` · push 2026-11-26
- [matplotlib/mplfinance](https://github.com/matplotlib/mplfinance) — Extension de graphiques financiers pour Matplotlib (chandeliers, indicateurs techniques) — ⭐ 4473 · `Python` · `NOASSERTION` · push 2024-08-08 **[Archived]**
- [xgboosted/pandas-ta-classic](https://github.com/xgboosted/pandas-ta-classic) — Fork successeur faisant consensus dans la communauté de l'ancien twopirllc/pandas-ta (supprimé), distribué sous forme de paquet PyPI indépendant, 250+ indicateurs techniques et figures chandelières — ⭐ 494 · `Python` · `MIT` · push 2026-11-27 (inclus sur décision de la fenêtre 1)

## Ressources d'apprentissage et bibliographie

- [« XQuant : tout le monde est trader quantitatif »](https://github.com/xingwudao/xquant-beginner) — Dépôt open source du livre officiel d'accompagnement (ancre de démarrage) : backtest, évaluation des risques et recherche de facteurs depuis zéro avec l'IA et Python — ⭐ 901 · `TypeScript` · `NOASSERTION` · push 2026-11-02 · la page d'édition indépendante n'a pas d'URL faisant autorité ; les deux canaux retiennent le dépôt GitHub d'accompagnement
- [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) — Dépôt de code d'accompagnement du livre « Machine Learning for Trading » — ⭐ 22080 · `Jupyter Notebook` · `MIT` · push 2026-11-25
- [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) — La plus grande liste Awesome de ressources de finance quantitative — ⭐ 30938 · `Python` · licence mesurée none · push 2026-11-27
- [wangzhe3224/awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) — Liste sélectionnée de ressources de trading systématique et d'apprentissage automatique — ⭐ 5423 · `HTML` · `MIT` · push 2026-11-23

## Candidats clos par décision (fenêtre 1, 2026-11-29)

- ~~[twopirllc/pandas-ta](https://github.com/twopirllc/pandas-ta)~~ — Décision : le successeur faisant consensus dans la communauté est confirmé être **xgboosted/pandas-ta-classic**, déjà inclus dans le tableau « Bibliothèques de calcul quantitatif » ci-dessus. Fondement de la décision : double collecte en aveugle par deux canaux + troisième canal du responsable ; les project_urls (Homepage/Repository/Bug Tracker) du paquet PyPI pandas-ta-classic pointent mécaniquement vers ce dépôt, le cœur de l'API a renvoyé 200 en test mesuré avec concordance octet pour octet, et la recherche par nom complet classe en tête 494★ contre 4★ pour le deuxième, sans consensus à égalité. Dossier de vérification dans `data/catalog-audit.json` (section `window1_adjudication_20261129`).
- ~~[enzoadduci/awesome-quantative-finance](https://github.com/enzoadduci/awesome-quantative-finance)~~ — Décision : **exclu** (double canal concordant). L'orthographe d'origine et la variante quantitative renvoient toutes deux 404 sur le cœur de l'API en test mesuré, l'utilisateur propriétaire n'existe pas non plus, et la recherche par nom complet ne renvoie aucun dépôt homonyme ; l'exclusion est maintenue, sans nouveau point de blocage ajouté.
- Comptage après la fenêtre : 28 inclus (27+1) · 0 en attente de vérification · 1 exclu et clos · 0 URL dupliquée

## Notes de vérification

- Double vérification indépendante par deux canaux : collecte initiale exhaustive par l'analyste-chercheur (30 archives de réponses API brutes) + re-collecte en aveugle d'un vérificateur indépendant sur la liste de 12+1 instantanés (13 archives) ; sur les 12 éléments chevauchants, licence et date de push concordent à 100 %, les étoiles ne dérivent que de ±1 selon la fenêtre d'échantillonnage ; les deux renommages de dépôts ont été re-testés et confirmés par le responsable lui-même.
- Format des entrées et classification conformes à la norme awesome-repo-curator ; aucune URL fictive ; toutes les entrées incluses ont un enregistrement mesuré de HTTP 200.
