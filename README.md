# 🌍 Country Development & Economic Performance Dashboard

**An interactive, multi-page Power BI dashboard that compares economic, health, demographic and trade indicators across 260+ countries and territories.**

![Power BI](https://img.shields.io/badge/Tool-Microsoft%20Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX-blue)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> _"Better Insights Today For a Stronger Tomorrow."_

**Author:** Maryam Ahmed Abdullatif · [LinkedIn](https://www.linkedin.com/in/maryamghanem23) · [GitHub](https://github.com/mariemahmedghanem) · [Email](mailto:mariemahmedghanem@gmail.com)
## 🖼 Dashboard Preview

![Executive Overview](images/01_executive_overview.png)
![Health & Education Analysis](images/02_health_analysis.png)
![Economic Performance](images/03_economic_performance.png)
![Country Details](images/04_country_details.png)
---

## 📌 Table of Contents
1. [Business Problem](#-business-problem)
2. [Dataset](#-dataset)
3. [What I Did](#-what-i-did)
4. [Data Model & DAX](#-data-model--dax)
5. [Dashboard Pages](#-dashboard-pages)
6. [Key Insights](#-key-insights)
7. [Strategic Recommendations](#-strategic-recommendations)
8. [Tools & Skills](#-tools--skills)
9. [Repository Contents](#-repository-contents)
10. [How to Use](#-how-to-use)
11. [Contact](#-contact)

---

## 🎯 Business Problem

An international economic research organization needs a **centralized analytical dashboard** to monitor and compare development indicators across countries and regions. Senior management needs interactive reporting to:

- Compare economic performance between countries
- Monitor health, population and trade indicators
- Identify high-growth and low-growth economies
- Understand the relationship between economic, health and demographic factors
- Support strategic policy and investment decisions

My role was a **Business Intelligence / Data Analyst**: take the raw data, prepare it, model it and deliver an executive-ready interactive dashboard with insights and recommendations.

## 📂 Dataset

| Property | Details |
|---|---|
| **File** | `Country Data Comparison.csv` |
| **Granularity** | One row per country / territory |
| **Size** | ~263 records × 45 indicators |
| **Themes** | Population · GDP and economy · Health · Life expectancy · Inflation · Imports and exports · Birth and death rates · Energy · Infrastructure |

**Data-quality observations**
- Several indicators have many missing values (oil and natural gas fields are missing for more than half of the records), so the analysis focuses on well-populated indicators such as GDP, population, life expectancy, inflation, trade and birth/death rates.
- The file contains aggregate entities (for example *European Union*) alongside individual countries, which matters when ranking or comparing countries.

## 🔄 What I Did

1. **Data understanding** – Explored the 45 indicators and classified them into numerical, categorical and geographical fields, and into logical groups: economic, health, population and trade indicators.
2. **Data preparation in Power Query** – Imported the dataset, checked and corrected data types, handled missing values, and cleaned the columns used in the analysis.
3. **Feature engineering** – Created three analytical categories to make country comparison easier: `GDP Category`, `Growth Indicator Category` and `Development Level`.
4. **Modeling & DAX** – Built reusable measures for the executive KPIs and for demographic comparison, and set the country field as a geographic category for map visuals.
5. **Dashboard design** – Built a 5-page report with a consistent theme, custom icons, a landing page with navigation, and interactive filtering.
6. **Interactivity** – Added slicers, Top N filters, cross-filtering and a drill-through page with a back button.
7. **Insights & recommendations** – Added written insights and recommendations directly inside the dashboard.

## 🧮 Data Model & DAX

**Calculated columns**

| Column | Purpose |
|---|---|
| `GDP Category` | Groups countries by economic size |
| `Growth Indicator Category` | Classifies countries by economic growth performance |
| `Development Level` | Classifies countries by overall development level |

**Measures**

| Measure | Purpose |
|---|---|
| `Total Population` | Population KPI |
| `Average GDP` | Average economic size for the current selection |
| `Average Life Expectancy` | Health KPI |
| `Highest GDP Country` | Dynamically returns the top economy |
| `Lowest Inflation Country` | Dynamically returns the most price-stable economy |
| `Average Birth Rate` / `Average Death Rate` | Demographic comparison |
| `Birth Death Combined` | Supports the birth vs. death rate comparison |

All KPIs respond dynamically to slicers and cross-filtering.

## 📊 Dashboard Pages

The report has **5 pages**:

**1. Welcome Page** – Landing page with a page navigator to every analysis area.

**2. Executive Overview** – High-level snapshot for management.
- KPI cards: Total Population, Average GDP, Average Life Expectancy, Highest GDP Country, Lowest Inflation Country
- Interactive world map colored by development level
- GDP comparison by country (Top N), population distribution (donut), birth vs. death rate
- Slicers: Country, GDP Category, Growth Indicator Category

**3. Health & Education Analysis**
- Life expectancy and fertility rate by development level
- Birth rate vs. death rate
- HIV/AIDS prevalence (bar chart and treemap)
- Country table with health KPIs
- Slicers: Country, GDP Category, Development Level

**4. Economic Performance Analysis**
- Imports vs. exports
- Inflation by country
- GDP, real growth and industrial production growth (treemap)
- Growth category distribution (donut)
- Written panels for analytical insights and strategic recommendations

**5. Country Details (Drill-through)** – Right-click any country and choose **Drill through** to open a country profile with GDP, GDP per capita, life expectancy, inflation, birth/death rates and exports vs. imports, plus a **Back** button.

## 🔍 Key Insights

Findings supported by the dataset (individual countries, excluding regional aggregates):

1. **Wealth and health move together.** GDP per capita and life expectancy are positively correlated (r ≈ 0.6, and ≈ 0.73 with GDP per capita on a log scale), with diminishing returns at higher income levels.
2. **Large life-expectancy gaps.** Values range from roughly 34 to 83.5 years, with a median of about 72 years.
3. **Child health is the strongest health signal.** Infant mortality has a very strong negative correlation with life expectancy (r ≈ −0.89).
4. **Price stability relates to better health outcomes.** Higher inflation is moderately associated with lower life expectancy (Spearman ρ ≈ −0.43).
5. **Economic power is concentrated.** The United States and China are the largest economies by GDP, while the median country is far smaller.
6. **Trade imbalances are concentrated.** Germany, Japan and Saudi Arabia lead in trade surplus, while the United States has the largest trade deficit.

## 💡 Strategic Recommendations

1. **Healthcare:** Prioritize healthcare investment and child-health programs in countries with low life expectancy.
2. **Inflation control:** Develop economic stabilization and support strategies for high-inflation economies.
3. **Growth and investment:** Focus investment and policy support on economies with strong growth potential, and monitor trade balances to reduce dependency risks.

## 🛠 Tools & Skills

| Area | Details |
|---|---|
| **Used in this project** | Microsoft Power BI, Power Query, DAX |
| **Visualization** | KPI cards, map, donut, treemap, bar and column charts, tables, slicers, drill-through, page navigator |
| **Other skills** | Tableau, Python, Pandas |

## 🗂 Repository Contents

| File | Description |
|---|---|
| [`bigpowerpiproject2.pbix`](bigpowerpiproject2.pbix) | The Power BI dashboard |
| [`Country Data Comparison.csv`](Country%20Data%20Comparison.csv) | The dataset |
| `README.md` | Project documentation |

## ▶️ How to Use

1. Download `bigpowerpiproject2.pbix` from this repository.
2. Open it with **Power BI Desktop** (free from Microsoft).
3. Use the slicers, click any visual to cross-filter, and right-click a country → **Drill through → Country Details**.

## 📬 Contact

**Maryam Ahmed Abdullatif** – Data Analyst | Power BI · DAX · Power Query · Tableau · Python · Pandas

- 📧 Email: [mariemahmedghanem@gmail.com](mailto:mariemahmedghanem@gmail.com)
- 💼 LinkedIn: [linkedin.com/in/maryamghanem23](https://www.linkedin.com/in/maryamghanem23)
- 🐙 GitHub: [github.com/mariemahmedghanem](https://github.com/mariemahmedghanem)
