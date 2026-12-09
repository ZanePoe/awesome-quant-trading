# Awesome Quant Trading [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> शेयर और क्वांटिटेटिव ट्रेडिंग के ओपन-सोर्स संसाधनों का संग्रह (v1, 2026-11-29 विंडो 1 के निर्णय-एकीकृत संस्करण)। शैली awesome-generative-ai के अनुरूप।
> स्टार/लाइसेंस/अंतिम-पुश GitHub REST API के वास्तविक परीक्षण उत्तरों से अक्षरशः प्रतिलिखित हैं (दो स्वतंत्र चैनलों से स्वतंत्र सत्यापन); `[Archived]` = अंतिम पुश 2024-11-27 से पहले (2 वर्ष से अधिक)।
> पूर्ण ऑडिट स्नैपशॉट और प्रति-प्रविष्टि सत्यापन मेटाडेटा के लिए [`data/catalog-audit.json`](data/catalog-audit.json) देखें; प्रविष्टियाँ CC0-1.0 के तहत प्रकाशित हैं, और प्रत्येक शामिल रिपॉज़िटरी अपनी स्वयं की ओपन-सोर्स लाइसेंस का पालन करता है।
🌐 [简体中文](../../README.md) · [English](../en/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · **हिन्दी**
## Contents

- [डेटा और डेटा प्लेटफ़ॉर्म](#डेटा-और-डेटा-प्लेटफ़ॉर्म)
- [अनुसंधान फ्रेमवर्क](#अनुसंधान-फ्रेमवर्क)
- [बैकटेस्ट इंजन](#बैकटेस्ट-इंजन)
- [ट्रेडिंग सिस्टम और निष्पादन](#ट्रेडिंग-सिस्टम-और-निष्पादन)
- [क्वांटिटेटिव कम्प्यूटेशन लाइब्रेरियाँ](#क्वांटिटेटिव-कम्प्यूटेशन-लाइब्रेरियाँ)
- [सीखने के संसाधन और पुस्तक-सूची](#सीखने-के-संसाधन-और-पुस्तक-सूची)
- [निर्णय से बंद किए गए उम्मीदवार (विंडो 1, 2026-11-29)](#निर्णय-से-बंद-किए-गए-उम्मीदवार-विंडो-1-2026-11-29)

## डेटा और डेटा प्लेटफ़ॉर्म

- [Open-Dev-Society/OpenStock](https://github.com/Open-Dev-Society/OpenStock) — ओपन-सोर्स मार्केट डेटा प्लेटफ़ॉर्म, कोटेशन और बहु-बाज़ार डेटा को एकत्रित करता है (सीड एंकर) — ⭐ 22295 · `TypeScript` · `AGPL-3.0` · push 2026-11-22
- [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) — Yahoo Finance डेटा डाउनलोड लाइब्रेरी, निःशुल्क मार्केट डेटा का de facto मानक — ⭐ 26014 · `Python` · `Apache-2.0` · push 2026-11-26
- [OpenBB](https://github.com/openbq-org/OpenBB) — ओपन-सोर्स निवेश-शोध टर्मिनल, मल्टी-सोर्स डेटा और विश्लेषण वर्कबेंच (मूल OpenBB-finance/OpenBB का अनुरोध 301 रीडायरेक्ट करता है, मानक नाम openbq-org/OpenBB, ज़िम्मेदार द्वारा 2026-11-27 को पुनः सत्यापित) — ⭐ 75778 · `Python` · `NOASSERTION` · push 2026-11-25
- [akfamily/akshare](https://github.com/akfamily/akshare) — चीनी इकोसिस्टम के अनुकूल फुल-स्टैक डेटा एक्रेटर, ए-शेयर/फ्यूचर्स/फंड/मैक्रो को कवर करता है — ⭐ 23491 · `Python` · `MIT` · push 2026-11-25
- [alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py) — Alpaca का आधिकारिक Python SDK, कमीशन-मुक्त कोटेशन और ट्रेडिंग API — ⭐ 1613 · `Python` · `Apache-2.0` · push 2026-11-26

## अनुसंधान फ्रेमवर्क

- [qusong0627/QuantMind](https://github.com/qusong0627/QuantMind) — AI-नेटिव बहु-बाज़ार क्वांटिटेटिव प्लेटफ़ॉर्म, Qlib/RD-Agent इकोसिस्टम को एकीकृत करता है (सीड एंकर) — ⭐ 2025 · `Python` · `AGPL-3.0` · push 2026-11-26
- [microsoft/qlib](https://github.com/microsoft/qlib) — माइक्रोसॉफ्ट का AI क्वांटिटेटिव निवेश प्लेटफ़ॉर्म, डेटा लेयर से ML फैक्टर तक और रणनीति तक एंड-टू-एंड — ⭐ 50616 · `Python` · `MIT` · push 2026-11-04
- [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) — माइक्रोसॉफ्ट का LLM मल्टी-एजेंट R&D स्वचालन फ्रेमवर्क, फैक्टर खोज और मॉडल इटरेशन को चलाता है — ⭐ 15512 · `Python` · `MIT` · push 2026-10-21
- [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) — फाइनेंसial reinforcement learning का एंड-टू-एंड फ्रेमवर्क और ट्यूटोरियल — ⭐ 17190 · `Jupyter Notebook` · `MIT` · push 2026-11-18

## बैकटेस्ट इंजन

- [mementum/backtrader](https://github.com/mementum/backtrader) — क्लासिक Python इवेंट-ड्रिवन बैकटेस्ट फ्रेमवर्क — ⭐ 23814 · `Python` · `GPL-3.0` · push 2024-08-19
- [stefan-jansen/zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) — Quantopian विरासत बैकटेस्ट इंजन का सक्रिय मेंटेन किया गया उत्तराधिकारी — ⭐ 2022 · `Python` · `Apache-2.0` · push 2026-11-25
- [quantopian/zipline](https://github.com/quantopian/zipline) — Quantopian विरासत इवेंट-ड्रिवन बैकटेस्ट इंजन (ऐतिहासिक स्रोत) — ⭐ 20271 · `Python` · `Apache-2.0` · push 2024-02-13
- [polakowo/vectorbt](https://github.com/polakowo/vectorbt) — उच्च-प्रदर्शन वेक्टराइज़्ड बैकटेस्ट और विश्लेषण लाइब्रेरी — ⭐ 9960 · `Python` · `NOASSERTION` · push 2026-11-11

## ट्रेडिंग सिस्टम और निष्पादन

- [QuantConnect/Lean](https://github.com/QuantConnect/Lean) — QuantConnect का ओपन-सोर्स इंजन, शेयर/फ्यूचर्स/क्रिप्टो मल्टी-एसेट बैकटेस्ट और लाइव ट्रेडिंग — ⭐ 22737 · `C#` · `Apache-2.0` · push 2026-11-25
- [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) — ओपन-सोर्स क्रिप्टोक्यूरेंसी क्वांटिटेटिव ट्रेडिंग बॉट, रणनीति/बैकटेस्ट/निष्पादन एकीकृत — ⭐ 57311 · `Python` · `GPL-3.0` · push 2026-11-26
- [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) — ओपन-सोर्स मार्केट-मेकिंग बॉट, ऑन-चेन/केंद्रीकित ट्रेडिंग स्थलों का एकीकरण — ⭐ 21411 · `Python` · `Apache-2.0` · push 2026-11-26
- [jesse-ai/jesse](https://github.com/jesse-ai/jesse) — हल्का Python क्रिप्टो ट्रेडिंग फ्रेमवर्क और बैकटेस्टर — ⭐ 8839 · `Python` · `MIT` · push 2026-11-23
- [pysystemtrade](https://github.com/pst-group/pysystemtrade) — Rob Carver का प्रोडक्शन-ग्रेड सिस्टेमैटिक फ्यूचर्स ट्रेडिंग सिस्टम (मूल robcarver17/pysystemtrade से pst-group में नामबदलाव, ज़िम्मेदार द्वारा 2026-11-27 को पुनः सत्यापित) — ⭐ 3643 · `Python` · `GPL-3.0` · push 2026-11-02

## क्वांटिटेटिव कम्प्यूटेशन लाइब्रेरियाँ

- [lballabio/QuantLib](https://github.com/lballabio/QuantLib) — C++ क्वांटिटेटिव फाइनेंस आधार पुस्तकालय (प्राइसिंग/जोखिम/रिटर्न कर्व) — ⭐ 7809 · `C++` · `NOASSERTION` · push 2026-11-26
- [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python) — TA-Lib तकनीकी संकेतक पुस्तकालय का Python रैपर — ⭐ 12434 · `Cython` · `BSD-2-Clause` · push 2026-11-21
- [cvxpy/cvxpy](https://github.com/cvxpy/cvxpy) — उत्तल अनुकूलन मॉडलिंग भाषा, पोर्टफोलियो अनुकूलन का आम आधार — ⭐ 6403 · `C++` · `Apache-2.0` · push 2026-11-26
- [goldmansachs/gs-quant](https://github.com/goldmansachs/gs-quant) — गोल्डमैन सैक्स की ओपन-सोर्स क्वांटिटेटिव Python लाइब्रेरी (बैकटेस्ट/पोर्टफोलियो/डेटा कनेक्टर) — ⭐ 14475 · `Python` · `Apache-2.0` · push 2026-11-26
- [matplotlib/mplfinance](https://github.com/matplotlib/mplfinance) — Matplotlib के लिए फाइनेंसियल चार्ट एक्सटेंशन (कैंडलस्टिक/तकनीकी संकेतक) — ⭐ 4473 · `Python` · `NOASSERTION` · push 2024-08-08 **[Archived]**
- [xgboosted/pandas-ta-classic](https://github.com/xgboosted/pandas-ta-classic) — मूल twopirllc/pandas-ta (हटाया गया) का सामुदायिक-सहमति उत्तराधिकारी fork, स्वतंत्र PyPI पैकेज के रूप में वितरित, 250+ तकनीकी संकेतक और कैंडलस्टिक पैटर्न — ⭐ 494 · `Python` · `MIT` · push 2026-11-27 (विंडो 1 के निर्णय से शामिल)

## सीखने के संसाधन और पुस्तक-सूची

- [«XQuant: हर कोई क्वांटिटेटिव ट्रेडर है»](https://github.com/xingwudao/xquant-beginner) — आधिकारिक सहायक ओपन-सोर्स पुस्तक रिपॉज़िटरी (सीड एंकर): AI और Python से शून्य से बैकटेस्ट, जोखिम मूल्यांकन और फैक्टर रिसर्च — ⭐ 901 · `TypeScript` · `NOASSERTION` · push 2026-11-02 · स्वतंत्र प्रकाशन पृष्ठ को कोई प्राधिकारिक URL नहीं मिला; दोहरे चैनल ने GitHub सहायक रिपॉज़िटरी को ही आधार माना
- [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) — «Machine Learning for Trading» पुस्तक का सहायक कोड रिपॉज़िटरी — ⭐ 22080 · `Jupyter Notebook` · `MIT` · push 2026-11-25
- [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) — सबसे बड़ी क्वांटिटेटिव फाइनेंस संसाधन Awesome सूची — ⭐ 30938 · `Python` · license फ़ील्ड वास्तविक जाँच में none · push 2026-11-27
- [wangzhe3224/awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) — सिस्टेमैटिक ट्रेडिंग और मशीन लर्निंग संसाधनों की चुनिंदा सूची — ⭐ 5423 · `HTML` · `MIT` · push 2026-11-23

## निर्णय से बंद किए गए उम्मीदवार (विंडो 1, 2026-11-29)

- ~~[twopirllc/pandas-ta](https://github.com/twopirllc/pandas-ta)~~ — निर्णय: सामुदायिक-सहमति उत्तराधिकारी **xgboosted/pandas-ta-classic** तय किया गया, उपरोक्त तालिका «क्वांटिटेटिव कम्प्यूटेशन लाइब्रेरियाँ» में पहले से शामिल। निर्णय-आधार: दोहरे चैनल से अंधे संग्रह + ज़िम्मेदार का तीसरा चैनल; PyPI पैकेज pandas-ta-classic के project_urls (Homepage/Repository/Bug Tracker) यांत्रिक रूप से इसी रिपॉज़िटरी को निर्देशित करते हैं, कोर API वास्तविक जाँच में 200 और अक्षरशः बाइट-से-बाइट समान, और पूरे नाम की खोज में प्रथम 494★ बनाम दूसरे के 4★ — बराबरी का कोई सहमति-उम्मीदवार नहीं। सत्यापन रिकॉर्ड `data/catalog-audit.json` (`window1_adjudication_20261129` अनुभाग) में।
- ~~[enzoadduci/awesome-quantative-finance](https://github.com/enzoadduci/awesome-quantative-finance)~~ — निर्णय: **हटाया गया** (दोहरे चैनल में समान)। मूल वर्तनी और quantitative वैरिएंट — दोनों कोर API वास्तविक जाँच में 404 देते हैं, owner उपयोगकर्ता भी मौजूद नहीं, पूरे नाम की खोज में समान-नाम रिपॉज़िटरी नहीं; हटाने को बरकरार रखा, कोई नया अटका बिंदु नहीं।
- विंडो-पश्चात् गणना: शामिल 28 (27+1) · सत्यापन-प्रतीक्षित 0 · हटाकर-बंद 1 · डुप्लिकेट URL 0

## सत्यापन टिप्पणियाँ

- दोहरे स्वतंत्र चैनल से सत्यापन: अध्ययन-विश्लेषक का पूर्ण प्रथम-संग्रह (30 API कच्चे उत्तर संधारण) + स्वतंत्र सत्यापक द्वारा 12+1 स्नैपशॉट सूची का अंधा पुनः-संग्रह (13 संधारण); 12 ओवरलैप आइटमों पर license/पुश तिथि 100% समान, स्टार केवल ±1 नमूना-खिड़की ड्रिफ्ट; दोनों रिपॉज़िटरी नामबदलाव ज़िम्मेदार ने स्वयं पुनः-जाँच से पुष्टि किए।
- प्रविष्टि-प्रारूप और वर्गीकरण awesome-repo-curator मानक के अनुरूप; कोई काल्पनिक URL नहीं; सभी शामिल प्रविष्टियों के लिए वास्तविक HTTP 200 रिकॉर्ड उपलब्ध।
