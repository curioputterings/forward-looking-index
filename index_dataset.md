# Four-Pillar Composite Country Index: Real Indicator Dataset & Build Metadata

## TL;DR
- This deliverable provides real, attributable indicator values for 64 countries/territories across four pillars, drawn entirely from World Bank, IMF, UN/WHO/UNESCO/UNICEF, OECD, Notre Dame ND-GAIN, Our World in Data/Ember/Global Carbon Project, and Mercer/CFA — each tagged with year and source.
- Coverage is strongest for World Bank/UN series (near-universal) and weakest for PISA (non-participants such as India, most Gulf states, most of Sub-Saharan Africa, and national-level China are excluded) and the Mercer pension index (48 retirement income systems in 2024 only); all gaps are explicitly marked "missing."
- For the live build: World Bank, WHO GHO and OWID/Ember offer open/free APIs; ND-GAIN, UN WPP and the Human Capital Index require bulk CSV download; the Mercer Global Pension Index and PISA full mean-score tables are PDF/proprietary and must be hand-transcribed.

## Key Findings (data access & build planning)

**Access types by source:**
- **OPEN / FREE API:** World Bank Open Data API (R&D `GB.XPD.RSDV.GD.ZS`; GFCF `NE.GDI.FTOT.ZS`; WGI government effectiveness `GE.EST`; education `SE.XPD.TOTL.GD.ZS`; under-5 mortality `SH.DYN.MORT`; 65+ share `SP.POP.65UP.TO.ZS`; old-age dependency `SP.POP.DPND.OL`; HCI `HD.HCI.OVRL`); WHO GHO OData (HALE, life expectancy); Our World in Data grapher CSV endpoints (renewables share, CO₂ per capita, child mortality); Ember; ILOSTAT; OECD SDMX.
- **BULK CSV DOWNLOAD:** ND-GAIN Country Index (CC-BY licence, 2004–2023 zip from gain.nd.edu); UN World Population Prospects 2024; World Bank Human Capital Index database; V-Dem.
- **PROPRIETARY / PDF-ONLY:** Mercer CFA Institute Global Pension Index (PDF report; 48 systems in 2024, 52 in 2025); OECD PISA full mean-score tables (PDF / Excel annexes B1).

**Direction & comparability flags (critical for re-weighting):**
- **Government debt (% GDP):** lower is treated as more forward-looking, but the direction is genuinely tricky — Japan (≈235%) and Singapore (≈175%) carry high debt for structural reasons (domestic savings base; Singapore's debt is fully asset-backed and not a deficit artifact). Apply direction cautiously or expose as a context toggle.
- **CO₂ per capita:** a **context** indicator only. Lower means lower emissions but is *not* a virtue measure — it penalizes cold-climate, heavily industrial, and petrostate economies (e.g., Qatar 43.6 t, Norway 7.9 t despite being a clean-grid leader). Do not score it as simple "good/bad."
- **PISA:** non-participation is common (India did not participate in 2022; most Gulf states except UAE/Qatar; most of Sub-Saharan Africa; Russia's 2022 data not representative; China tested only 4 provinces in 2018 and could not collect 2022 data). Mark missing — never impute.
- **Renewables share:** reference years are mixed (European countries 2025 via Eurostat, most others 2024, a handful 2023). Flag this heterogeneity; for strict uniformity pull the OWID `share-electricity-renewables` CSV filtered to a single year.
- **Human Capital Index:** the 2020 vintage is the latest full comparable release (the World Bank's HCI+ country briefs were updated April 2026 but as per-country briefs, not a single comparable table). Still has the broadest coverage of any child-outcome composite.
- **WGI:** the World Bank's "WGI 2.0" revision (released 15 December 2025) recalculated history back to 1996 and added an absolute 0–100 scale anchored to fixed benchmark countries, drawing on 35 cross-country sources. The values below use the classic −2.5 to +2.5 estimate (Kaufmann & Kraay), 2024 — verify against the primary World Bank API at build time, as the figures here are via the TradingEconomics mirror of `GE.EST`.

## Details — Per-Pillar Indicator Tables

### Indicator metadata summary

| Indicator | Units | Direction | Source | Series/code | Cadence | Access |
|---|---|---|---|---|---|---|
| R&D expenditure | % GDP | higher=better | World Bank/UNESCO/OECD | GB.XPD.RSDV.GD.ZS | annual | API |
| Gross fixed capital formation | % GDP | higher=better (proxy) | World Bank | NE.GDI.FTOT.ZS | annual | API |
| Government effectiveness | −2.5..+2.5 | higher=better | World Bank WGI | GE.EST | annual | API |
| Govt gross debt | % GDP | lower=better* | IMF WEO | GGXWDG_NGDP | biannual | API/datamapper |
| ND-GAIN overall | 0–100 | higher=better | Notre Dame ND-GAIN | — | annual | bulk CSV |
| Renewables share of electricity | % | higher=better | Ember/OWID | — | annual | API/CSV |
| CO₂ per capita | tonnes | context | Global Carbon Project/EDGAR/OWID | — | annual | API/CSV |
| Old-age dependency / 65+ share | % | context (higher=older) | UN WPP / World Bank | SP.POP.DPND.OL / SP.POP.65UP | annual | API/CSV |
| Mercer pension index | 0–100 + grade | higher=better | Mercer CFA | — | annual | PDF |
| HALE / life expectancy | years | higher=better | WHO GHO | — | ~3yr | OData |
| Education expenditure | % GDP | higher=better | World Bank/UNESCO | SE.XPD.TOTL.GD.ZS | annual | API |
| PISA mean | score | higher=better | OECD PISA | — | 3yr | PDF |
| Under-5 mortality | per 1,000 | lower=better | UN IGME/World Bank | SH.DYN.MORT | annual | API |
| Human Capital Index | 0–1 | higher=better | World Bank | HD.HCI.OVRL | irregular | bulk CSV |

### PILLAR 1 — Forward-looking-ness / anticipatory governance

R&D % GDP (World Bank/OECD/UNESCO compilation, year noted); Gross fixed capital formation **not transcribed here — pull from World Bank `NE.GDI.FTOT.ZS` at build (exists for nearly all 60+)**; Government effectiveness (WGI 2024, −2.5..+2.5); Government gross debt % GDP (IMF WEO, 2026 figure/projection per IMF–Wikipedia compiled table). Foresight institutions hand-curated 0/1/2 ordinal where known.

| Country | R&D %GDP (yr) | Gov effectiveness 2024 | Govt debt %GDP | Foresight body note |
|---|---|---|---|---|
| Norway | 1.94 (2021) | 1.80 | 42.7 | — |
| Sweden | 3.42 (2021) | 1.60 | 33.7 | — |
| Finland | 2.99 (2021) | 1.74 | 86.4 | **2** — Committee for the Future, made permanent in 2000; the world's first and only permanent parliamentary committee dedicated to the future (17 MPs, all parties) |
| Denmark | 2.81 (2021) | 2.02 | 26.6 | — |
| Iceland | 2.81 (2021) | 1.56 | 52.9 | — |
| Germany | 3.14 (2021) | 1.19 | 65.4 | — |
| Netherlands | 2.31 (2021) | 1.63 | 43.3 | — |
| Switzerland | 3.36 (2021) | 2.13 | 36.9 | — |
| Austria | 3.26 (2021) | 1.33 | 82.9 | — |
| Belgium | 3.43 (2021) | 1.04 | 106.4 | — |
| France | 2.22 (2021) | 1.14 | 116.3 | — |
| United Kingdom | 2.91 (2021) | 1.16 | 103.9 | **1** — Well-being of Future Generations (Wales) Act 2015 created the Future Generations Commissioner for Wales (Derek Walker since 2023), supporting 56 public bodies; sub-national, not UK-wide |
| Ireland | 1.13 (2021) | 1.59 | 36.7 | — |
| Italy | 1.45 (2021) | 0.61 | 137.3 | — |
| Spain | 1.43 (2021) | 0.75 | 100.6 | — |
| Portugal | 1.73 (2022) | 0.99 | 91.8 | — |
| Poland | 1.44 (2021) | 0.42 | 60.7 | — |
| Czechia | 2.00 (2021) | 1.11 | 44.2 | — |
| Greece | 1.46 (2021) | 0.15 | 142.2 | — |
| Japan | 3.30 (2021) | 1.63 | 234.9 | — |
| South Korea | 4.93 (2021) | 1.40 | 54.5 | — |
| Singapore | 2.16 (2020) | 2.32 | 174.9 | **2** — Centre for Strategic Futures (est. 2009), part of the Strategy Group, Prime Minister's Office since 1 July 2015; evolved from the 1995 PMO Scenario Planning Office |
| China | 2.43 (2021) | 0.68 | 96.3 | — |
| United States | 3.46 (~2021) | 1.22 | 120.5 | — |
| Canada | 1.55 (2022) | 1.52 | 112.5 | — |
| Australia | 1.83 (2019) | 1.59 | 50.9 | — |
| New Zealand | 1.45 (2021) | 1.53 | 55.3 | — |
| Saudi Arabia | 0.46 (2022) | 0.80 | 34.8 | — |
| UAE | 1.50 (2021) | 1.60 | 32.8 | **1** — Ministry of Cabinet Affairs / Future Foresight function |
| Qatar | 0.68 (2021) | 1.20 | 40.5 | — |
| Kuwait | 0.08 (2022) | missing | 7.4 | — |
| Bahrain | 0.10 (2014) | 0.70 | 141.4 | — |
| Oman | 0.28 (2022) | missing | 35.4 | — |
| Israel | 5.56 (2021) | 1.15 | 69.1 | — |
| Turkey | 1.40 (2021) | −0.25 | 26.7 | — |
| Iran | 0.79 (2019) | −1.02 | 39.9 | — |
| India | 0.65 (2020) | 0.48 | 50.4 | — |
| Indonesia | 0.28 (2020) | 0.58 | 41.0 | — |
| Brazil | 1.15 (2020) | −0.55 | 92.0 | — |
| Mexico | 0.27 (2022) | −0.20 | 60.7 | — |
| Argentina | 0.52 (2021) | −0.38 | 73.1 | — |
| Chile | 0.33 (2020) | 0.72 | 43.0 | — |
| Colombia | 0.29 (2020) | −0.08 | 59.7 | — |
| Peru | 0.16 (2022) | missing | 33.7 | — |
| South Africa | 0.60 (2020) | −0.26 | 79.6 | — |
| Nigeria | 0.28 (2019) | −0.85 | 52.5 | — |
| Kenya | 0.41 (2022) | −0.30 | 68.3 | — |
| Egypt | 1.02 (2022) | −0.24 | 86.6 | — |
| Morocco | 0.66 (2010) | missing | 68.9 | — |
| Vietnam | missing | 0.13 | 33.6 | — |
| Thailand | 1.21 (2021) | 0.17 | 64.5 | — |
| Malaysia | 0.95 (2020) | 0.88 | 70.1 | — |
| Philippines | 0.32 (2018) | 0.15 | 58.1 | — |
| Bangladesh | missing | −0.70 | 40.3 | — |
| Pakistan | 0.16 (2021) | −0.58 | 83.6 | — |
| Russia | 0.94 (2022) | −0.71 | 21.4 | — |
| Ukraine | 0.33 (2022) | −0.36 | 110.0 | — |
| Kazakhstan | 0.12 (2022) | missing | 25.4 | — |
| Ethiopia | 0.27 (2017) | −0.77 | 41.8 | — |
| Ghana | 0.38 (2010) | −0.09 | 66.4 | — |
| Rwanda | 0.76 (2019) | 0.39 | 77.6 | — |
| Bolivia | 0.16 (2009) | −0.64 | 92.4 | — |
| Sri Lanka | 0.12 (2020) | missing | missing | — |
| Taiwan | missing | missing | 24.0 | — |
| Hong Kong | 1.07 (2022) | missing | 11.8 | — |

*Government effectiveness "missing" entries (Kuwait, Oman, Peru, Morocco, Kazakhstan, Sri Lanka, Taiwan, Hong Kong) exist in the World Bank `GE.EST` API for most of these and should be pulled directly at build; they were simply not captured in the compiled snapshot used here.

### PILLAR 2 — Climate resilience / readiness

ND-GAIN overall (2023 scores, 0–100 — the latest in the 2004–2023 release); renewables share of electricity (Ember/OWID, year noted); CO₂ per capita (EDGAR 2024 report, year 2023 data, production/territorial, tonnes). **ND-GAIN Readiness and Vulnerability sub-components are available separately in the bulk CSV and should be ingested at build — they are not individually transcribed here.**

| Country | ND-GAIN 2023 | Renewables % elec (yr) | CO₂ t/capita 2023 |
|---|---|---|---|
| Norway | 75.5 | 99 (2025) | 7.86 |
| Finland | 73.3 | 56 (2025) | 5.73 |
| Switzerland | 72.0 | 65 (2025) | 3.87 |
| Denmark | 70.9 | 91 (2025) | 4.56 |
| Singapore | 70.6 | 5 (2024) | 9.38 |
| Sweden | 69.8 | 71 (2025) | 3.43 |
| United Kingdom | 69.7 | 52 (2025) | 4.42 |
| New Zealand | 69.3 | 85 (2024) | 7.22 |
| Austria | 69.0 | 84 (2025) | 6.65 |
| Germany | 69.0 | 59 (2025) | 7.06 |
| Australia | 68.9 | 35 (2024) | 14.21 |
| Iceland | 68.6 | 100 (2023) | 8.79 |
| South Korea | 68.5 | 10 (2024) | 11.04 |
| Canada | 68.2 | 64 (2024) | 14.91 |
| France | 67.2 | 26 (2025) | 4.25 |
| United States | 66.8 | 24 (2024) | 13.83 |
| Netherlands | 65.9 | 51 (2025) | 7.09 |
| Japan | 65.8 | 23 (2024) | 7.54 |
| Czechia | 64.7 | 17 (2025) | 8.52 |
| Ireland | 64.2 | 48 (2025) | 6.50 |
| Portugal | 62.8 | 81 (2025) | 3.58 |
| Belgium | 62.6 | 39 (2025) | 7.18 |
| Israel | 61.7 | 11 (2023) | 4.13 |
| Poland | 61.5 | 31 (2025) | 7.63 |
| Spain | 61.0 | 56 (2025) | 4.68 |
| UAE | 60.2 | 9 (2024) | 20.22 |
| Chile | 59.9 | 70 (2024) | 4.45 |
| Greece | 59.9 | 50 (2025) | 4.69 |
| Italy | 59.8 | 49 (2025) | 5.19 |
| Kazakhstan | 59.6 | missing | missing |
| Qatar | 59.6 | 0.24 (2024) | 43.55 |
| China | 58.7 | 34 (2024) | 9.24 |
| Russia | 58.4 | 17 (2025) | 14.45 |
| Saudi Arabia | 58.2 | 2 (2024) | 17.15 |
| Malaysia | 56.9 | 20 (2024) | 8.30 |
| Kuwait | 55.4 | missing | missing |
| Turkey | 55.3 | 43 (2025) | 5.13 |
| Bahrain | 54.6 | missing | missing |
| Oman | 54.2 | missing | missing |
| Morocco | 53.1 | missing | missing |
| Thailand | 52.7 | 15 (2024) | 3.94 |
| Ukraine | 52.4 | 21 (2025) | 3.17 |
| Argentina | 49.6 | 34 (2024) | 3.93 |
| Iran | 49.6 | 5 (2024) | 9.10 |
| Brazil | 49.1 | 87 (2024) | 2.20 |
| Peru | 49.0 | missing | missing |
| Mexico | 48.7 | 21 (2024) | 3.52 |
| Colombia | 48.4 | missing | missing |
| Indonesia | 48.4 | 18 (2024) | 2.41 |
| Vietnam | 48.1 | 42 (2024) | 3.69 |
| South Africa | 48.1 | 13 (2024) | 6.56 |
| Egypt | 47.0 | 11 (2024) | 2.31 |
| Philippines | 45.6 | 22 (2024) | 1.41 |
| India | 45.5 | 20 (2024) | 2.07 |
| Sri Lanka | 45.5 | missing | missing |
| Ghana | 45.0 | 39 (2023) | 0.74 |
| Rwanda | 43.3 | 57 (2023) | 0.12 |
| Bolivia | 41.7 | missing | missing |
| Kenya | 40.3 | 92 (2024) | 0.38 |
| Pakistan | 39.2 | 33 (2024) | 0.91 |
| Nigeria | 38.6 | 23 (2024) | 0.58 |
| Ethiopia | 38.5 | 100 (2023) | 0.14 |
| Bangladesh | 35.5 | 2 (2024) | 0.71 |
| Taiwan / Hong Kong | missing (ND-GAIN excludes both) | — | — |

*"Missing" renewables/CO₂ entries (Kazakhstan, Kuwait, Bahrain, Oman, Morocco, Peru, Colombia, Sri Lanka, Bolivia) all exist in Ember and EDGAR/Global Carbon Project respectively and should be pulled at build; they were outside the country set returned in the compiled snapshot.

### PILLAR 3 — Age-readiness

65+ share % (CIA World Factbook 2024 via Wikipedia; a close proxy for the World Bank/UN `SP.POP.65UP` series); Mercer CFA Global Pension Index 2024 overall score + grade (the 2024 edition benchmarks **48** retirement income systems and covers 65% of world population; the 2025 edition expanded to **52**, adding Kuwait, Namibia, Oman and Panama, with Singapore becoming the first Asian country to reach an A-grade — those are not used here). **Old-age dependency ratio (`SP.POP.DPND.OL`), HALE and life expectancy (WHO GHO) should be pulled from APIs at build — they exist for nearly all 60+ and are flagged missing here.**

| Country | 65+ share % (2024) | Mercer 2024 (grade) |
|---|---|---|
| Norway | 19.1 | 75.4 (B) |
| Sweden | 20.8 | 74.3 (B) |
| Finland | 23.5 | 75.9 (B) |
| Denmark | 20.8 | 81.6 (A) |
| Iceland | 17.1 | 83.4 (A) |
| Germany | 23.7 | 67.3 (B) |
| Netherlands | 20.7 | 84.8 (A) |
| Switzerland | 20.3 | 71.5 (B) |
| Austria | 21.2 | 74.1 (B) |
| Belgium | 20.2 | 68.6 (B) |
| France | 22.0 | 68.0 (B) |
| United Kingdom | 19.3 | 71.6 (B) |
| Ireland | 15.8 | 67.0 (B) |
| Italy | 23.6 | 56.3 (C) |
| Spain | 20.9 | 63.3 (C+) |
| Portugal | 22.3 | 67.0 (B) |
| Poland | 19.8 | 56.8 (C) |
| Czechia | 20.5 | missing |
| Greece | 23.6 | missing |
| Japan | 29.5 | 56.3 (C) |
| South Korea | 19.3 | 52.2 (C) |
| Singapore | 14.3 | 78.7 (B+) |
| China | 14.4 | 56.5 (C) |
| United States | 18.5 | 60.4 (C+) |
| Canada | 21.0 | 68.4 (B) |
| Australia | 17.0 | 76.7 (B+) |
| New Zealand | 16.9 | 68.3 (B) |
| Saudi Arabia | 4.4 | 59.5 (C) |
| UAE | 2.2 | 61.8 (C) |
| Qatar | 1.5 | missing |
| Kuwait | 3.6 | missing (added in 2025 edition) |
| Bahrain | 4.3 | missing |
| Oman | 4.0 | missing (added in 2025 edition) |
| Israel | 12.3 | 74.0 (B) |
| Turkey | 9.6 | 46.3 (D) |
| Iran | 7.0 | missing |
| India | 6.8 | 44.0 (D) |
| Indonesia | 8.0 | 50.2 (C) |
| Brazil | 10.9 | 55.8 (C) |
| Mexico | 8.2 | 54.7 (C) |
| Argentina | 12.8 | 49.7 (C) |
| Chile | 13.6 | 74.9 (B) |
| Colombia | 11.2 | 58.6 (C) |
| Peru | 8.0 | missing |
| South Africa | 7.5 | 52.0 (C) |
| Nigeria | 3.4 | missing |
| Kenya | 3.4 | missing |
| Egypt | 5.6 | missing |
| Morocco | 8.4 | missing |
| Vietnam | 8.3 | 53.5 (C) |
| Thailand | 15.1 | 50.0 (C) |
| Malaysia | 8.4 | 60.2 (C) |
| Philippines | 5.6 | 45.8 (D) |
| Bangladesh | 7.8 | missing |
| Pakistan | 4.9 | missing |
| Russia | 17.8 | missing |
| Ukraine | 19.9 | missing |
| Kazakhstan | 9.6 | missing |
| Ethiopia | 3.4 | missing |
| Ghana | 4.4 | missing |
| Rwanda | 3.1 | missing |
| Bolivia | 7.0 | missing |
| Sri Lanka | 12.4 | missing |
| Taiwan | 18.8 | missing (Mercer reports a Taiwan score within Asia coverage; transcribe from 2024 PDF at build) |
| Hong Kong | 21.9 | missing (Mercer reports Hong Kong SAR; integrity sub-score 87.5 in 2024) |

### PILLAR 4 — Investment in the future (child well-being & education)

Education expenditure % GDP (World Bank/UNESCO, year noted); PISA 2022 mean of the three subjects (OECD, computed average; OECD itself does not publish a combined score, so this is a commentator composite — note in metadata); under-5 mortality per 1,000 live births (UN IGME / World Bank, 2023); Human Capital Index 2020 (World Bank, 0–1).

| Country | Educ %GDP (yr) | PISA 2022 mean | U5MR 2023 | HCI 2020 |
|---|---|---|---|---|
| Norway | 3.97 (2022) | 474.3 | 2.4 | 0.77 |
| Sweden | 7.57 (2021) | 487.7 | 2.5 | 0.80 |
| Finland | 6.54 (2021) | 495.0 | 2.3 | 0.80 |
| Denmark | 5.30 (2022) | 490.7 | 3.4 | 0.76 |
| Iceland | 7.14 (2022) | 447.3 | 2.6 | 0.75 |
| Germany | 4.54 (2022) | 482.3 | 3.7 | 0.75 |
| Netherlands | 5.05 (2022) | 480.0 | 4.0 | 0.79 |
| Switzerland | 4.89 (2022) | 498.0 | 3.9 | 0.76 |
| Austria | 4.77 (2022) | 491.3 | 3.1 | 0.75 |
| Belgium | 6.36 (2021) | 494.3 | 3.6 | 0.76 |
| France | 5.43 (2021) | 478.3 | 4.3 | 0.76 |
| United Kingdom | 4.96 (2022) | 486.3 | 4.5 | 0.78 |
| Ireland | 3.01 (2021) | 504.0 | 3.8 | 0.79 |
| Italy | 4.22 (2021) | 476.7 | 2.8 | 0.73 |
| Spain | 4.32 (2022) | 477.3 | 3.1 | 0.73 |
| Portugal | 4.78 (2021) | 477.7 | 3.2 | 0.77 |
| Poland | 4.67 (2021) | 495.3 | 4.4 | 0.75 |
| Czechia | 4.80 (2021) | 486.0 | 2.6 | 0.75 |
| Greece | 4.08 (2021) | 436.3 | 3.7 | 0.69 |
| Japan | 3.24 (2022) | 533.0 | 2.4 | 0.80 |
| South Korea | 4.87 (2021) | 523.3 | 2.8 | 0.80 |
| Singapore | 2.19 (2023) | 559.7 | 2.1 | 0.88 |
| China | 4.02 (2022) | missing (4-province 2018 only, not comparable) | 6.2 | 0.65 |
| United States | 5.43 (2021) | 489.3 | 6.5 | 0.70 |
| Canada | 4.14 (2022) | 506.3 | 5.1 | 0.80 |
| Australia | 5.21 (2022) | 497.3 | 3.7 | 0.77 |
| New Zealand | 5.23 (2022) | 494.7 | 4.7 | 0.78 |
| Saudi Arabia | 5.11 (2023) | 387.3 | 6.2 | 0.58 |
| UAE | 3.89 (2021) | 426.7 | 5.0 | 0.67 |
| Qatar | 3.23 (2020) | 414.0 | 6.0 | 0.64 |
| Kuwait | 5.03 (2023) | missing | 8.8 | 0.56 |
| Bahrain | 1.99 (2022) | missing | 8.6 | 0.65 |
| Oman | 4.20 (2022) | missing | 10.4 | 0.61 |
| Israel | 6.46 (2022) | 465.7 | 3.4 | 0.73 |
| Turkey | 2.61 (2022) | 461.7 | 12.8 | 0.65 |
| Iran | 2.93 (2023) | missing | 11.8 | 0.59 |
| India | 4.12 (2022) | missing (did not participate) | 27.7 | 0.49 |
| Indonesia | 1.28 (2023) | 369.3 | 20.6 | 0.54 |
| Brazil | 5.50 (2021) | 397.3 | 14.4 | 0.55 |
| Mexico | 4.25 (2021) | 406.7 | 12.5 | 0.61 |
| Argentina | 4.81 (2022) | 395.0 | 9.6 | 0.60 |
| Chile | 5.00 (2021) | 434.7 | 7.2 | 0.65 |
| Colombia | missing | 401.7 | 12.0 | 0.61 |
| Peru | 4.24 (2023) | 402.3 | 15.8 | 0.61 |
| South Africa | 6.15 (2023) | missing | 34.7 | 0.43 |
| Nigeria | 0.35 (2022) | missing | 104.9 | 0.36 |
| Kenya | 3.96 (2023) | missing | 39.9 | 0.55 |
| Egypt | missing | missing | 17.5 | 0.49 |
| Morocco | 6.02 (2023) | 356.3 | 16.6 | 0.50 |
| Vietnam | 2.89 (2022) | 467.7 | 20.0 | 0.69 |
| Thailand | 2.52 (2023) | 394.0 | 9.2 | 0.61 |
| Malaysia | 3.63 (2023) | 424.7 | 8.1 | 0.61 |
| Philippines | 3.62 (2023) | 352.7 | 26.9 | 0.52 |
| Bangladesh | 1.78 (2023) | missing | 30.6 | 0.46 |
| Pakistan | 1.87 (2023) | missing | 58.5 | 0.41 |
| Russia | 4.05 (2022) | missing (2022 not representative) | 4.5 | 0.68 |
| Ukraine | 5.93 (2022) | 439.7 | 8.1 | 0.63 |
| Kazakhstan | 4.46 (2022) | 411.3 | 9.6 | 0.63 |
| Ethiopia | 3.74 (2022) | missing | 46.5 | 0.38 |
| Ghana | 2.91 (2022) | missing | 37.1 | 0.45 |
| Rwanda | 4.92 (2023) | missing | 40.0 | 0.38 |
| Bolivia | 7.58 (2022) | missing | 23.1 | missing (not in HCI 2020) |
| Sri Lanka | 1.83 (2023) | missing | 6.1 | 0.60 |
| Taiwan | missing | 533.0 | missing | missing (not in WB series) |
| Hong Kong | 3.80 (2023) | 520.0 | missing | 0.81 |

## Recommendations

**Staged build order (do in this sequence):**
1. **Stand up the World Bank Open Data API client first** — it single-handedly covers R&D, GFCF, government effectiveness, education spending, under-5 mortality, 65+ share, old-age dependency and HCI for ~60 of 64 countries. This is the highest-leverage adapter.
2. **Add the IMF WEO/datamapper, OWID grapher CSV, WHO GHO OData and Ember feeds** for debt, CO₂ per capita, renewables, HALE/LE. These are open and resolve the Pillar 2 and Pillar 3 gaps flagged "missing" above (Kazakhstan, Kuwait, Bahrain, Oman, Morocco, Peru, Colombia, Sri Lanka renewables/CO₂; all old-age dependency and HALE).
3. **Hand-transcribe the two PDF/proprietary sources last:** Mercer Global Pension Index 2024 (48 systems — also grab the Taiwan and Hong Kong SAR scores that exist in the PDF but were absent from the press snapshot) and OECD PISA 2022 Annex B1 mean scores.
4. **Ingest ND-GAIN, UN WPP and HCI as bulk CSV** at the same time as step 2; pull the ND-GAIN Readiness and Vulnerability sub-components, not just the overall, since the task requested them.

**Dashboard mechanics:**
- Normalize each indicator 0–1 via min-max across the country set, **inverting** lower-is-better indicators (government debt, CO₂ per capita, under-5 mortality) before weighting.
- Expose CO₂ per capita and government debt as **context toggles** users can switch off, given their direction is contested.
- Default to equal pillar weights but let users re-weight; recompute composites client-side.

**Thresholds that should change the treatment:**
- If a country is missing >40% of a pillar's indicators (e.g., Gulf states and most of Sub-Saharan Africa on Pillar 4 due to PISA non-participation; many on Pillar 3 due to Mercer non-coverage), render the pillar as **partial/greyed** rather than imputing — imputation here would manufacture signal that does not exist.
- Taiwan and Hong Kong should be flagged as **structurally incomplete** (absent from ND-GAIN and several UN/World Bank series); consider a "data-rich subset" view that excludes them and other sparse rows for cleaner cross-country ranking.

## Caveats
- **Mercer pension index** covers only 48 retirement income systems in 2024 (Netherlands #1 at 84.8; the index ranges 44.0–84.8). The Gulf states except where noted, plus Russia, Ukraine, Kenya, Nigeria, Egypt, Pakistan, Bangladesh, Kazakhstan, Ethiopia, Ghana, Rwanda, Bolivia, Sri Lanka, Iran, Qatar, Peru, Greece and Czechia are not covered — marked missing. The 2025 edition (52 systems) added Kuwait, Namibia, Oman and Panama.
- **PISA non-participants** (India, Kuwait, Bahrain, Oman, Iran, South Africa, Nigeria, Kenya, Egypt, Bangladesh, Pakistan, Ethiopia, Ghana, Rwanda, Bolivia, Sri Lanka, China at national level, Russia for representativeness) are marked missing. The PISA "mean" used is a three-subject average that the OECD itself does not officially publish as a combined score.
- **R&D years vary widely (2009–2022)** — latest available is used and vintage noted; Bahrain (2014), Ghana (2010) and Bolivia (2009) are notably stale and should be refreshed or flagged in the build.
- **HCI is the 2020 release** (latest full comparable table); Bolivia, Taiwan and a few others are absent from it.
- **WGI Government Effectiveness 2024 values** here are via the TradingEconomics mirror of World Bank `GE.EST`; cross-check against the primary World Bank API in the build, especially after the December 2025 "WGI 2.0" methodology revision.
- **Government debt figures** blend IMF 2026 figures/projections from a compiled IMF–Wikipedia table; for a single consistent vintage, pull `GGXWDG_NGDP` directly from the IMF WEO at build.
- **Renewables-share reference years are mixed** (Europe 2025, most others 2024, a few 2023) — acceptable for a context indicator but should be harmonized to one year if the indicator is given heavy weight.
- **Gross fixed capital formation (Pillar 1)** was not transcribed in this pass; it is fully available from World Bank `NE.GDI.FTOT.ZS` and must be pulled at build to complete Pillar 1.