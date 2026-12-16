# 🌍 GLOBAL ENVIRONMENTAL SUSTAINABILITY & CO₂ EMISSIONS INVESTIGATION 🌳📊

**Author:** Elisha Alal  
**Role:** Data Analyst, UEFI Global  
**Tools:** SQL (SQLite / PostgreSQL), Relational Data Modeling, Quantitative Statistical Analysis, Tableau Public  
**Dataset:** Global Country Information Dataset 2023 [***GLOBAL_DATA_TRENDS.csv***](GLOBAL_DATA_TRENDS.csv)

![Introduction Banner](assets/banner.png)

---

## 📊 Dashboard & Initial Dataset Exploration
[![View Dashboard](https://img.shields.io/badge/View%20on-Tableau%20Public-blue?style=for-the-badge&logo=tableau)]([https://public.tableau.com/views/WORLDSTOPCO2EMISSIONCOUNTRIES/TopEmittersofCO2](https://public.tableau.com/views/THETIMESCO2REPORTS/PATTERNSTOCONSIDER?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))

---

## 📑 Table of Contents

- [Project Overview](#project-overview)
- [Business & Policy Problem](#business--policy-problem)
- [Project Objectives](#project-objectives)
- [Analytical & Environmental Research Questions](#analytical--environmental-research-questions)
- [Dataset Description & Schema](#dataset-description--schema)
- [Tools and Technologies](#tools-and-technologies)
- [Data Exploration and Methodology](#data-exploration-and-methodology)
- [SQL Analysis Screenshots & Execution](#sql-analysis-screenshots--execution)
- [Key Findings and Insights](#key-findings-and-insights)
- [Geographical & Regional Analysis](#geographical--regional-analysis)
- [Land-Use & Sector Analysis](#land-use--sector-analysis)
- [Quantitative & Environmental Risk Analytics (Quant Perspective)](#quantitative--environmental-risk-analytics-quant-perspective)
- [Strategic Environmental & Policy Recommendations](#strategic-environmental--policy-recommendations)
- [Repository Structure](#repository-structure)
- [How to Explore the Project](#how-to-explore-the-project)
- [Assumptions and Limitations](#assumptions-and-limitations)
- [Conclusion](#conclusion)
- [Author](#author)

---

## 🏢 Project Overview
Did you know that the Global environmental degradation is projected to intensify over the coming years, with warming expected to cross the 1.5°C Paris Agreement threshold around 2030 and current policies putting the world on track for roughly 2.6°C to 2.8°C of warming by century's end, this is accroding to the UN Environmental Programme 2030 projection.
This project explores global environmental sustainability across 195 countries using structured SQL querying, relational data analysis, and Tableau visualization. Operating from a global climate economics and public policy perspective, the investigation examines carbon dioxide ($\text{CO}_2$) emissions, forested area percentages, agricultural land distribution, population scaling, and land-use trade-offs.

Using a comprehensive dataset covering country-level attributes, the project investigates patterns in aggregate emissions volume, per-capita carbon footprint intensity, forest ecosystem conservation, and agricultural expansion pressure. The analysis applies SQL querying, filtering, sorting, aggregate functions, grouping, conditional logic, window functions, and subqueries to transform raw global data into actionable intelligence.

---

## 💼 BUSINESS AND POLICY PROBLEM 

Understanding global environmental sustainability requires examining more than aggregate carbon totals. Geographic scale, population density, industrial output, and the inverse relationship between agricultural expansion and forest preservation provide essential perspectives on how ecological pressures are distributed worldwide.

This project uses SQL and Tableau to investigate global environmental disparities, addressing core scenarios in climate policy, international ESG benchmarking, carbon resource allocation, and sustainable land management.

---

## 🎯PROJECT OBJECTIVE 

- Explore the structural characteristics of global carbon emissions and natural resource distribution across 195 nations.
- Identify the highest and lowest reported $\text{CO}_2$ emitters globally and evaluate per-capita intensity.
- Examine forested area percentages and identify nations preserving critical natural carbon sinks.
- Analyze agricultural land distribution and quantify the trade-off between farming expansion and forest conservation.
- Calculate total and average emissions alongside statistical dispersion metrics.
- Investigate quantitative risk metrics, population scaling elasticity, and tail-risk carbon concentration.

---

## ❓ ANALYTICAL QUESTIONS 

The SQL investigation answers a comprehensive battery of analytical questions across multiple environmental domains:

### 1. Core Carbon & Emissions Analysis
1. Which countries have the highest reported total $\text{CO}_2$ emissions?
2. How do total national emissions compare to per-capita emissions intensity?
3. What percentage of global $\text{CO}_2$ emissions is controlled by the Top 10 emitting nations (Tail Risk)?
4. Which countries exceed the global average in carbon emissions?
5. How does population scale drive aggregate emissions output?

### 2. Natural Resources & Land-Use Analysis
1. Which countries have the highest and lowest forested area percentages?
2. Which countries report the highest agricultural land utilization?
3. How do agricultural land percentage and forested area percentage compare across countries?
4. What combined land-use patterns are observed among microstates versus large territorial nations?

### 3. Quantitative & Policy-Oriented Questions
1. What statistical correlation exists between population size, land area, and carbon output?
2. How does land-use competition manifest between agricultural expansion and forest preservation ($r = -0.435$)?
3. How can international organizations (such as the WHO and UNEP) leverage these insights to target environmental health interventions?

---

## 🗂️ DATA DESCRIPTION AND SCHEMA

- **Dataset Source:** Global Country Information Dataset 2023 (Kaggle / FADAQA Tech Scholarship 2.0)
- **Dataset Format:** CSV (`GLOBAL_DATA_TRENDS.csv`)
- **Number of Records:** 195 countries
- **Number of Columns:** 35 (Focused on Environmental Sustainability subset)

### Column Specifications (Environmental Focus)

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `Country` | `TEXT` | Name of the country |
| `Co2-Emissions` | `TEXT` / `REAL` | Carbon dioxide emissions in kilotons (kt) |
| `Forested Area (%)` | `TEXT` / `REAL` | Percentage of land area covered by forests |
| `Agricultural Land( %)` | `TEXT` / `REAL` | Percentage of land area used for agricultural purposes |
| `Population` | `TEXT` / `REAL` | Total population of the country |
| `Land Area(Km2)` | `TEXT` / `REAL` | Total land area in square kilometers |
| `GDP` | `TEXT` / `REAL` | Gross Domestic Product in USD |

---

## 🛠️ TOOLS AND TECHNOLOGY 

- **SQLite / PostgreSQL / Microsoft SQL Server:** Primary database engines for executing relational data cleaning, sanitizing string-formatted metrics, filtering, and aggregation.
- **SQL / T-SQL:** Language utilized for data extraction, string replacement (`REPLACE`), type casting (`CAST(... AS REAL)`), CTEs, and window functions.
- **Tableau Public:** Interactive data visualization, choropleth mapping, and scatter-plot trend analysis.
- **Git & GitHub:** Version control and portfolio documentation.

---

## 🔍 DATA EXPLORATION AND FLOW

The analysis followed a structured analytical workflow:

1. **Data Cleaning & Sanitization:** Addressing raw string formatting (commas in population/emissions and percentage signs in land metrics) using SQL string manipulation functions.
2. **Filtering & Conditional Logic:** Applying `WHERE`, `IS NOT NULL`, and comparative operators to isolate valid environmental records.
3. **Sorting & Ranking:** Utilizing `ORDER BY` and `LIMIT` to establish elite emitter leaderboards.
4. **Aggregate Analysis:** Deploying `SUM()`, `AVG()`, `MAX()`, and `MIN()` for global baseline environmental figures.
5. **Grouped Analysis:** Using `GROUP BY` to summarize metrics across regional and territorial clusters.
6. **Advanced Quantitative Modeling:** Implementing Common Table Expressions (CTEs), derived per-capita calculations, and correlation analysis to evaluate ecological trade-offs.

---

## 🖼️ TABLEAU ANALYSIS VISUALIZATION

***NOTE:*** ***Due to some technical issues, I will be presenting this in the presentation directly where i was analysing the data;MYSQLite.online***
The following visual evidence documents the SQL queries executed and their corresponding outputs:

### 1. Initial Dataset Exploration & CO₂ Cleaning
[![View Dashboard](https://img.shields.io/badge/View%20on-Tableau%20Public-blue?style=for-the-badge&logo=tableau)](https://public.tableau.com/views/THETIMESCO2REPORTS/PATTERNSTOCONSIDER?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)


### 2. Top Emitter Aggregations
[![View Dashboard](https://img.shields.io/badge/View%20on-Tableau%20Public-blue?style=for-the-badge&logo=tableau)](https://public.tableau.com/views/THETIMESCO2REPORTS/PATTERNSTOCONSIDER?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)


### 3. Forested Area Extremes
[![View Dashboard](https://img.shields.io/badge/View%20on-Tableau%20Public-blue?style=for-the-badge&logo=tableau)](https://public.tableau.com/views/THETIMESCO2REPORTS/PATTERNSTOCONSIDER?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)


### 4. Agricultural Land Comparisons
[![View Dashboard](https://img.shields.io/badge/View%20on-Tableau%20Public-blue?style=for-the-badge&logo=tableau)](https://public.tableau.com/views/THETIMESCO2REPORTS/PATTERNSTOCONSIDER?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)


### 5. Per-Capita Normalization Queries
[![View Dashboard](https://img.shields.io/badge/View%20on-Tableau%20Public-blue?style=for-the-badge&logo=tableau)](https://public.tableau.com/views/THETIMESCO2REPORTS/PATTERNSTOCONSIDER?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)


### 6. Land-Use Trade-off Calculations
[![View Dashboard](https://img.shields.io/badge/View%20on-Tableau%20Public-blue?style=for-the-badge&logo=tableau)](https://public.tableau.com/views/THETIMESCO2REPORTS/PATTERNSTOCONSIDER?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

### 8. Advanced Statistical Aggregations
[![View Dashboard](https://img.shields.io/badge/View%20on-Tableau%20Public-blue?style=for-the-badge&logo=tableau)](https://public.tableau.com/views/THETIMESCO2REPORTS/PATTERNSTOCONSIDER?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)


---

## 📈 KEY FINDINGS AND INSIGHTS 

### 1. Global Emissions Baseline

| Metric | Result |
| :--- | ---: |
| Total Countries Analyzed | 195 |
| Total Global $\text{CO}_2$ Emissions | ~33.4 Million Kilotons |
| Top 10 Emitters' Global Share | 69.74% |
| Highest Total Emitter (China) | 9,893,038 kt (29.6%) |
| Highest Per-Capita Emitter (Qatar) | 36.5 Tons / Person |
| Kenya Emissions Baseline | 17,910 kt (0.34 Tons / Person) |

### 2. Natural Resource Extremes

| Metric | Result |
| :--- | ---: |
| Global Mean Forested Area | 32.02% |
| Highest Forest Cover (Suriname) | 98.30% |
| Lowest Forest Cover (Oman / San Marino / Qatar) | 0.00% |
| Global Mean Agricultural Land | 39.12% |
| Highest Agricultural Land (Uruguay) | 82.60% |

---
## PATTERNS FOUND

### 1. Extreme Concentration of $\text{CO}_2$ Emissions (Tail-Risk)
* **The Top 10 Share:** Just 10 countries produce **69.74%** of all global $\text{CO}_2$ emissions, led by China (29.6%), the United States (15.0%), and India (7.2%).
* **Industrial Scale:** Aggregate emissions are heavily concentrated in major industrial and high-population nations, while the remaining 185 countries account for only about 30% of total global carbon output.

### 2. Population and Land Area Scaling ($r = 0.81$)
* **Demographic Driver:** Statistical correlation analysis reveals a strong positive association between population size and total $\text{CO}_2$ emissions ($r = 0.810$), proving that demographic scale and industrial demand are primary drivers of aggregate carbon output.
* **Territorial Scale:** Land area also exhibits a positive correlation with emissions ($r = 0.591$), as large territorial nations consume more energy for transport, heating, and manufacturing.

### 3. Total Volume vs. Per-Capita Intensity Divergence
* **The Inversion Effect:** While massive economies like China and India dominate total volume, normalizing emissions by population reveals that energy-intensive economies and microstates (such as Qatar, Kuwait, and Bahrain) experience the highest individual carbon footprints per capita.
* **Efficiency Disparities:** High-population developing countries maintain much lower per-capita emissions (e.g., India at ~1.76 tons/person) compared to advanced industrial nations.

### 4. The Land-Use Trade-Off ($r = -0.435$)
* **Inverse Relationship:** Comparing forested area percentages against agricultural land percentages reveals a moderate negative correlation ($r = -0.435$).
* **Ecosystem Pressure:** Nations with high agricultural land utilization (such as Uruguay or Kazakhstan exceeding 80%) systematically display compressed forest cover, highlighting a direct global trade-off between farming expansion and natural carbon sink preservation.

## 🌍 GEOGRAPHICAL AND REGIONAL ANALYSIS 

Carbon emissions and natural resources are distributed unevenly across global economic blocks:

| Rank | Region / Economic Hub | Emission Concentration | Key Environmental Dynamic |
| :--- | :--- | :---: | :--- |
| 1 | **East Asia (China)** | 29.6% of Global Total | Heavy industrial output and coal dependency. |
| 2 | **North America (United States)** | 15.0% of Global Total | High per-capita energy consumption (15.25 t/person). |
| 3 | **South Asia (India)** | 7.2% of Global Total | High total volume (2.41M kt) with low per-capita intensity (1.76 t/person). |
| 4 | **Sub-Saharan Africa (Kenya & Regional)** | <0.5% (Kenya: 17.9 kt) | Low industrial emissions; highly vulnerable to climate shocks and deforestation. |

> **Advisory Takeaway:** Total emissions track national scale and population ($r = 0.81$) rather than per-capita efficiency, indicating that climate policy must separate aggregate industrial reduction targets from per-capita sustainability standards.

---

## 🏭 Land-Use & Sector Analysis

Analyzing the interaction between forested land and agricultural expansion reveals critical ecological constraints:

- **The Land-Use Trade-Off ($r = -0.435$):** Statistical modeling confirms a moderate-to-strong inverse relationship between agricultural land utilization and forest cover. As arable farming and pasture expand, forest ecosystems are systematically compressed.
- **Extreme Divergence:** Nations like **Suriname (98.3% forest, 0.6% agriculture)** preserve massive natural carbon sinks, whereas nations like **Uruguay (10.7% forest, 82.6% agriculture)** and **Saudi Arabia (0.5% forest, 80.8% agriculture)** operate under intensive agricultural or arid land constraints.

---

## 📊 Environmental Risk Analytics (Quant Perspective)

To evaluate structural ecological behavior and carbon concentration, advanced quantitative models were executed:
[![View Dashboard](https://img.shields.io/badge/View%20on-Tableau%20Public-blue?style=for-the-badge&logo=tableau)](https://public.tableau.com/views/THETIMESCO2REPORTS/PATTERNSTOCONSIDER?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)


1. **Tail-Risk Concentration:**
   - The **Top 3 emitters** (China, United States, India) control **51.78%** of global $\text{CO}_2$ emissions.
   - The **Top 10 emitters** control **69.74%** of global $\text{CO}_2$ emissions, demonstrating extreme right-skewness and power-law concentration.

2. **Population Scaling Elasticity:**
   - Regression analysis between population and total $\text{CO}_2$ emissions yields a strong positive correlation ($r = 0.810$), proving that demographic scale is a primary driver of aggregate carbon output.

3. **Ecosystem Vulnerability Index:**
   - Combining low forest cover (<10%) with high agricultural pressure (>50%) identifies vulnerable regional microclimates requiring immediate reforestation and sustainable land management grants.

---

## 💡 POLICY RECOMMENDATIONS 

1. **Targeted Industrial Decarbonization for Top Emitters:** Direct international climate finance and carbon-pricing mechanisms toward the Top 10 emitters (accounting for nearly 70% of global output) to achieve maximum marginal reduction in global greenhouse gases.
2. **Ecosystem Preservation Subsidies for High-Forest Nations:** Provide sovereign carbon credits and financial incentives to high-forest nations (such as Suriname, Gabon, and DRC) to protect vital natural carbon sinks from agricultural encroachment.
3. **Climate Adaptation & Clean Energy in Developing Markets:** In regions like East Africa (e.g., Kenya), where industrial emissions are minimal (~0.34 tons/person) but climate vulnerability is acute, policy must prioritize renewable energy expansion, climate-resilient agriculture, and urban air quality management.

---

## 📂 Repository Structure

```text
├── README.md                       # Executive report & analytical summary
├── GLOBAL_DATA_TRENDS.csv          # Raw Global Country Information Dataset 2023
├── environmental_analysis.sql      # Complete SQL script (Cleaning, CTEs, & Aggregations)
├── Top_200_Billionaire_1.png       # SQL execution screenshot 1
├── Top_200_Billionaire_2.png       # SQL execution screenshot 2
├── Top_200_Billionaire_3.png       # SQL execution screenshot 3
├── Top_200_Billionaire_4.png       # SQL execution screenshot 4
├── Top_200_Billionaire_5.png       # SQL execution screenshot 5
├── Top_200_Billionaire_6.png       # SQL execution screenshot 6
├── Top_200_Billionaire_7.png       # SQL execution screenshot 7
├── Top_200_Billionaire_8.png       # SQL execution screenshot 8
├── dashboard.png                   # Executive Tableau dashboard visual
├── introduction.jpg                # Project banner visual
└── zuckerberg.jpg                  # Environmental intensity highlight visual
