# Awesome Quant Trading [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> Colección de recursos de código abierto para valores y trading cuantitativo (v1, versión consolidada según la adjudicación de la Ventana 1 del 2026-11-29). Estilo alineado con awesome-generative-ai.
> stars/license/last_push se transcriben literalmente de respuestas medidas de la API REST de GitHub (verificación independiente por doble canal); [Archived] = último push anterior al 2024-11-27 (más de 2 años).
> La instantánea completa de auditoría y los metadatos de verificación por entrada están en [`data/catalog-audit.json`](data/catalog-audit.json); las entradas se publican bajo CC0-1.0 y cada repositorio incluido sigue su propia licencia de código abierto.
🌐 [简体中文](../../README.md) · [English](../en/README.md) · **Español** · [Français](../fr/README.md) · [हिन्दी](../hi/README.md)
## Contents

- [Datos y plataformas de datos](#datos-y-plataformas-de-datos)
- [Marcos de investigación](#marcos-de-investigación)
- [Motores de backtesting](#motores-de-backtesting)
- [Sistemas de trading y ejecución](#sistemas-de-trading-y-ejecución)
- [Bibliotecas de cálculo cuantitativo](#bibliotecas-de-cálculo-cuantitativo)
- [Recursos de aprendizaje y listas de lectura](#recursos-de-aprendizaje-y-listas-de-lectura)
- [Candidatos adjudicados y cerrados (Ventana 1, 2026-11-29)](#candidatos-adjudicados-y-cerrados-ventana-1-2026-11-29)

## Datos y plataformas de datos

- [Open-Dev-Society/OpenStock](https://github.com/Open-Dev-Society/OpenStock) — Plataforma abierta de datos de mercado que agrega cotizaciones y datos multi-mercado (ancla semilla) — ⭐ 22295 · `TypeScript` · `AGPL-3.0` · push 2026-11-22
- [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) — Librería de descarga de datos de Yahoo Finance, estándar de facto de datos de mercado gratuitos — ⭐ 26014 · `Python` · `Apache-2.0` · push 2026-11-26
- [OpenBB](https://github.com/openbq-org/OpenBB) — Terminal abierta de investigación de inversión con datos multi-fuente y entorno de análisis (la solicitud original a OpenBB-finance/OpenBB devuelve una redirección 301; nombre canónico openbq-org/OpenBB, reconfirmado por el responsable el 2026-11-27) — ⭐ 75778 · `Python` · `NOASSERTION` · push 2026-11-25
- [akfamily/akshare](https://github.com/akfamily/akshare) — Captador de datos full-stack con ecosistema amigable al chino, cubre acciones A/futuros/fondos/macro — ⭐ 23491 · `Python` · `MIT` · push 2026-11-25
- [alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py) — SDK oficial de Python de Alpaca con API de cotizaciones y trading sin comisiones — ⭐ 1613 · `Python` · `Apache-2.0` · push 2026-11-26

## Marcos de investigación

- [qusong0627/QuantMind](https://github.com/qusong0627/QuantMind) — Plataforma cuantitativa multi-mercado nativa de IA, integra el ecosistema Qlib/RD-Agent (ancla semilla) — ⭐ 2025 · `Python` · `AGPL-3.0` · push 2026-11-26
- [microsoft/qlib](https://github.com/microsoft/qlib) — Plataforma de inversión cuantitativa con IA de Microsoft, de extremo a extremo desde la capa de datos a factores ML y estrategias — ⭐ 50616 · `Python` · `MIT` · push 2026-11-04
- [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) — Framework de automatización de I+D multi-agente con LLM de Microsoft, impulsa el descubrimiento de factores y la iteración de modelos — ⭐ 15512 · `Python` · `MIT` · push 2026-10-21
- [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) — Framework y tutoriales de extremo a extremo de aprendizaje por refuerzo financiero — ⭐ 17190 · `Jupyter Notebook` · `MIT` · push 2026-11-18

## Motores de backtesting

- [mementum/backtrader](https://github.com/mementum/backtrader) — Framework clásico de backtesting dirigido por eventos en Python — ⭐ 23814 · `Python` · `GPL-3.0` · push 2024-08-19
- [stefan-jansen/zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) — Sucesor mantenido activamente del motor de backtesting heredado de Quantopian — ⭐ 2022 · `Python` · `Apache-2.0` · push 2026-11-25
- [quantopian/zipline](https://github.com/quantopian/zipline) — Motor de backtesting dirigido por eventos heredado de Quantopian (fuente histórica) — ⭐ 20271 · `Python` · `Apache-2.0` · push 2024-02-13
- [polakowo/vectorbt](https://github.com/polakowo/vectorbt) — Librería de backtesting y análisis vectorizado de alto rendimiento — ⭐ 9960 · `Python` · `NOASSERTION` · push 2026-11-11

## Sistemas de trading y ejecución

- [QuantConnect/Lean](https://github.com/QuantConnect/Lean) — Motor abierto de QuantConnect, backtesting multi-activo y trading en vivo de valores/futuros/cripto — ⭐ 22737 · `C#` · `Apache-2.0` · push 2026-11-25
- [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) — Bot abierto de trading cuantitativo de criptomonedas con estrategias/backtesting/ejecución integrados — ⭐ 57311 · `Python` · `GPL-3.0` · push 2026-11-26
- [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) — Bot de market making abierto con integraciones de lugares on-chain y centralizados — ⭐ 21411 · `Python` · `Apache-2.0` · push 2026-11-26
- [jesse-ai/jesse](https://github.com/jesse-ai/jesse) — Framework ligero de trading cripto y backtester en Python — ⭐ 8839 · `Python` · `MIT` · push 2026-11-23
- [pysystemtrade](https://github.com/pst-group/pysystemtrade) — Sistema de trading sistemático de futuros de nivel de producción de Rob Carver (renombrado de robcarver17/pysystemtrade a pst-group, reconfirmado por el responsable el 2026-11-27) — ⭐ 3643 · `Python` · `GPL-3.0` · push 2026-11-02

## Bibliotecas de cálculo cuantitativo

- [lballabio/QuantLib](https://github.com/lballabio/QuantLib) — Librería base de finanzas cuantitativas en C++ (pricing/riesgo/curvas de rendimiento) — ⭐ 7809 · `C++` · `NOASSERTION` · push 2026-11-26
- [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python) — Envoltura en Python de la librería de indicadores técnicos TA-Lib — ⭐ 12434 · `Cython` · `BSD-2-Clause` · push 2026-11-21
- [cvxpy/cvxpy](https://github.com/cvxpy/cvxpy) — Lenguaje de modelado de optimización convexa, base habitual de la optimización de carteras — ⭐ 6403 · `C++` · `Apache-2.0` · push 2026-11-26
- [goldmansachs/gs-quant](https://github.com/goldmansachs/gs-quant) — Librería cuantitativa abierta en Python de Goldman Sachs (backtesting/cartera/conectores de datos) — ⭐ 14475 · `Python` · `Apache-2.0` · push 2026-11-26
- [matplotlib/mplfinance](https://github.com/matplotlib/mplfinance) — Extensión de gráficos financieros para Matplotlib (velas japonesas/indicadores técnicos) — ⭐ 4473 · `Python` · `NOASSERTION` · push 2024-08-08 **[Archived]**
- [xgboosted/pandas-ta-classic](https://github.com/xgboosted/pandas-ta-classic) — Fork sucesor de consenso comunitario del eliminado twopirllc/pandas-ta, publicado como paquete PyPI independiente, con 250+ indicadores técnicos y patrones de velas japonesas — ⭐ 494 · `Python` · `MIT` · push 2026-11-27 (incluido por la adjudicación de la Ventana 1)

## Recursos de aprendizaje y listas de lectura

- [XQuant: todo el mundo puede ser trader cuantitativo](https://github.com/xingwudao/xquant-beginner) — Repositorio del libro abierto complementario oficial (ancla semilla): backtesting, evaluación de riesgo e investigación de factores desde cero con IA y Python — ⭐ 901 · `TypeScript` · `NOASSERTION` · push 2026-11-02 · la página de publicación independiente no obtuvo una URL autorizada, así que ambos canales toman como referencia el repositorio complementario de GitHub
- [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) — Repositorio de código complementario del libro "Machine Learning for Trading" — ⭐ 22080 · `Jupyter Notebook` · `MIT` · push 2026-11-25
- [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) — La mayor lista Awesome de recursos de finanzas cuantitativas — ⭐ 30938 · `Python` · campo license medido como none · push 2026-11-27
- [wangzhe3224/awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) — Lista selecta de recursos de trading sistemático y aprendizaje automático — ⭐ 5423 · `HTML` · `MIT` · push 2026-11-23

## Candidatos adjudicados y cerrados (Ventana 1, 2026-11-29)

- ~~[twopirllc/pandas-ta](https://github.com/twopirllc/pandas-ta)~~ — Adjudicado: sucesor de consenso comunitario confirmado **xgboosted/pandas-ta-classic**, incluido en la tabla anterior en "Bibliotecas de cálculo cuantitativo". Base de la adjudicación: recolección ciega por doble canal más un tercer canal del responsable; los project_urls (Homepage/Repository/Bug Tracker) del paquete PyPI pandas-ta-classic apuntan mecánicamente a ese repositorio, las pruebas en vivo de la API core devolvieron 200 con respuestas idénticas byte a byte, y la búsqueda por nombre completo lo sitúa primero con 494★ frente a 4★ del segundo, sin consenso empatado. Registro de verificación en `data/catalog-audit.json` (sección `window1_adjudication_20261129`).
- ~~[enzoadduci/awesome-quantative-finance](https://github.com/enzoadduci/awesome-quantative-finance)~~ — Adjudicado: **descartado** (doble canal unánime). La ortografía original y la variante quantitative devuelven 404 medido en la API core, el usuario owner tampoco existe y la búsqueda por nombre completo no encuentra ningún repositorio homónimo; se mantiene el descarte, sin nuevos puntos de control.
- Recuento posterior a la ventana: incluidos 28 (27+1) · pendientes de verificación 0 · descartados y cerrados 1 · URLs duplicadas 0

## Notas de verificación

- Verificación independiente por doble canal: recolección inicial completa del analista de investigación (30 respuestas crudas de API archivadas) más remuestreo ciego de la lista de instantáneas 12+1 por un verificador independiente (13 archivos); en los 12 elementos superpuestos, licencia/fechas de push coincidieron al 100% y las estrellas solo derivaron ±1 por ventanas de muestreo; los dos renombres de repositorios fueron remedidos y confirmados personalmente por el responsable.
- El formato y la clasificación de las entradas siguen la norma awesome-repo-curator; sin URLs ficticias; todas las entradas incluidas tienen registros medidos de HTTP 200.
