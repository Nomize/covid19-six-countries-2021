# 🌍 COVID-19 in Six Countries, 2021

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-data%20pipeline-150458?logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-figures-11557C) ![Reproducible](https://img.shields.io/badge/checks-10%20asserts-2ea44f)

> A reproducible briefing for a public-health observatory: reported COVID-19 cases, deaths and vaccination in Brazil, France, Germany, India, Italy and the UK during 2021.

**[Notebook](covid19_six_countries_2021.ipynb)** · **[Output tables](outputs/)** · **[Figures](figures/)** · **[Portfolio](https://nomize.github.io/Nneoma_Portfolio/)** · *Data Science course, M1 AIRE, Université Paris Cité, Nov 2026*

## At a glance

| | |
|---|---|
| **Questions** | How did reported mortality differ? Did June vaccination coverage relate to July–September deaths? |
| **Data** | Our World in Data `compact.csv`: 6 countries × 365 days = **2,190 rows**, 8 variables |
| **Methods** | quality audit, per-million rates, 7-day rolling means, period aggregation, descriptive comparison |
| **Headline** | **≈9× gap** in 2021 death rates; **no simple link** between vaccination and later deaths |

## Results

| Country | Deaths, 2021 | per million | Fully vaccinated, 30 Jun | Q3 deaths per million |
|---|---:|---:|---:|---:|
| 🇧🇷 Brazil | 426,136 | **2,026** | 12.7% | **387** |
| 🇬🇧 United Kingdom | 83,496 | 1,225 | **48.5%** | 136 |
| 🇮🇹 Italy | 63,643 | 1,067 | 31.8% | 56 |
| 🇫🇷 France | 60,631 | 915 | 32.0% | 64 |
| 🇩🇪 Germany | 70,683 | 841 | 37.2% | 31 |
| 🇮🇳 India | 332,342 | **233** | 4.1% | 35 |

*From [`outputs/country_summary.csv`](outputs/country_summary.csv); rates per 30 June 2021 population.*

| Country | Peak of 7-day cases per million | Date |
|---|---:|---|
| United Kingdom | 2,441 | 31 Dec |
| France | 1,120 | 26 Dec |
| Italy | 1,113 | 31 Dec |
| Germany | 685 | 28 Nov |
| Brazil | 368 | 25 Jun |
| India | 275 | 9 May |

**Reading:**
- **Brazil** fits "low coverage, high deaths", but **India** (lowest coverage, low reported deaths) and the **UK** (highest coverage, higher Q3 deaths than France or Germany) do not.
- India's huge raw count (332k) becomes the **lowest rate** once divided by 1.4 billion people, which is why rates matter.
- Three countries peaked on the **last days of 2021**, so their true peaks fall in 2022.

## Approach

1. **Scope:** filter to the six countries and 2021, checkpoint 2,190 rows.
2. **Audit:** missing values, negative corrections, duplicate keys, population denominators. Weekly reporters (France, Germany) have 313 zero days each: these are real values, not missing data.
3. **Derive:** cases per million and a 7-day rolling mean (first 6 days missing by design).
4. **Aggregate:** 2021 and July–September death totals (only if every day is observed) and the last June vaccination value.
5. **Visualise:** trends on a shared y-axis, bars starting at zero, and a labelled scatter with **no fitted line** (n = 6).
6. **Verify:** 10 final `assert` checks; outputs are regenerated from the raw file on every run.

## Figures

| Cases per million, 7-day average | Vaccination vs Q3 deaths |
|---|---|
| ![](figures/figure1_trends.png) | ![](figures/figure3_vaccination_vs_deaths.png) |

![Mortality 2021](figures/figure2_mortality_2021.png)

## What I learned

- **Missing ≠ zero:** weekly reporting creates zeros that a naive daily analysis would misread.
- Normalising (per million) and choosing denominators changes the story completely.
- With six data points, the honest output is a **description**, not a regression.

## Limitations

Reported figures depend on testing, cause-of-death attribution and age structure, so they are **not** a ranking of health systems. Excess mortality would be the next measure to compare.

## Repository

```
covid19_six_countries_2021.ipynb   full analysis (Restart & Run All)
outputs/daily_table.csv            2,190 country-days + derived columns (per million, 7-day mean)
outputs/country_summary.csv        one row per country (first table above)
figures/                           the three report figures
```

**Run:** download `compact.csv` from [Our World in Data](https://ourworldindata.org/coronavirus), place it next to the notebook and run all cells.
