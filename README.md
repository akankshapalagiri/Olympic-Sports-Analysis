# Olympic Sports Analysis (1896–2016)

An end-to-end exploratory data analysis and interactive business intelligence project analyzing 120 years of Olympic Games history (1896–2016). Built using **PostgreSQL**, **Microsoft Excel**, and **Power BI**, structured around a five-pillar **MECE (Mutually Exclusive, Collectively Exhaustive)** framework.

---

## Project Overview

This repository covers historical Olympic data across Summer and Winter editions, examining long-term growth in participating nations, event evolution, athlete demographics, host cities, and regional medal dominance. The workflow spans relational database querying, spreadsheet pivot analysis, and a 5-page interactive Power BI dashboard.

### Tools & Technologies
* **Database:** PostgreSQL 18 (pgAdmin) — relational schema querying across 11 normalized tables
* **Spreadsheet Analysis:** Microsoft Excel — Pivot Tables, Pivot Charts, and EDA calculations
* **Business Intelligence:** Power BI Desktop — star-schema data modeling, DAX measures (`_Measures` table), cross-filtering, and multi-page interactive reporting
* **Documentation & Presentation:** MECE analytical framework, executive report, and slide deck

---

## Data Model (11 Normalized Tables)

Rather than relying on a flat file, the Power BI report connects directly to the normalized relational tables:
* **Fact / Bridge Tables:** `games_competitor`, `competitor_event`, `games_city`, `person_region`
* **Dimension Tables:** `games`, `city`, `sport`, `event`, `person`, `noc_region`, `medal`
* **Measures Table:** `_Measures` (dedicated table housing all DAX calculations without adding calculated columns or rows)


## MECE Breakdown & Power BI Dashboard Structure

The analysis answers **18 core business questions** organized across **5 interactive dashboard pages** with a shared left-hand navigation rail and dynamic slicers (`season`, `games_year`, `sport_name`, `gender`, `games_name`):

### 1. Olympic Overview (`Executive Summary`)
* **Focus:** Overall Games volume, Summer vs. Winter split, decade distribution, and top host cities (Q1–Q3).
* **Visuals:** KPI Cards (`Total Games`, `Summer Games`, `Winter Games`, `Total Sports`, `Total Events`), Donut Chart (`Games by Season`), Clustered Column Charts (`Games Distribution Across Decades`, `Top 10 Host Cities`).

### 2. Sports & Events (`Program & Events`)
* **Focus:** Sport distribution across seasons, event volume per sport, participation trends over time, and gender balance across Men's, Women's, and Mixed events (Q4–Q9).
* **Visuals:** Clustered Column & Bar Charts (`Events by Season`, `Top Sports by Event Count`, `Events by Gender`), Line Chart (`Athlete Participation by Sport Over Time`).

### 3. Participants (`Athlete Profiles`)
* **Focus:** Athlete gender split, age distribution across Games, and top participating nations (Q10–Q12).
* **Visuals:** KPI Cards (`Total Participants`, `Male Participants`, `Female Participants`, `Average Age`), Donut Chart (`Participants by Gender`), Clustered Column & Bar Charts (`Age Distribution Across Games`, `Top 10 Countries by Participants`).

### 4. Medal Analysis (`Medal & Regional Power`)
* **Focus:** Overall Gold, Silver, and Bronze tallies, top gold-winning countries, medal breakdown across sports, and medal growth across editions (Q13–Q15).
* **Visuals:** KPI Cards (`Total Medals`, `Gold Medals`, `Silver Medals`, `Bronze Medals`), Clustered & Stacked Bar Charts (`Top 10 Countries by Gold Medals`, `Medal Distribution by Sport`), Line Chart (`Medals Awarded Across Olympic Years & Seasons`).

### 5. Regional Analysis (`Participation & Geography`)
* **Focus:** Expansion of participating NOCs over time, top regions by athlete volume, and regional medal distribution (Q16–Q18).
* **Visuals:** KPI Cards (`Total NOCs`, `Total Participants`, `Total Medals`), Line Chart (`Participating Regions / NOCs by Olympic Year`), Clustered & Stacked Bar Charts (`Top 10 Regions by Participants`, `Medal Distribution by Region`).

---

## Key Insights

* **Global Expansion:** Participating NOCs, total events, and athlete delegations grew steadily from 1896 through 2016 across both Summer and Winter editions.
* **Event & Gender Evolution:** While Men's events represent the largest historical share, Women's and Mixed events expanded significantly in later decades, driving overall program growth.
* **Concentration of Medals & Participation:** A core group of traditional Olympic nations and flagship sports (such as Athletics, Swimming, and Gymnastics) accounts for a substantial share of total entries and medals awarded.

---

## Repository Structure

```text

├── Dashboard/
│   └── Olympic_Games_Analytics.pbix       # 5-page Power BI report & data model
├── Documentation/
│   ├── MECE_Breakdown                # MECE analytical framework & problem breakdown
│   └── Olympic_Games_Presentation.pptx    # 15-slide executive presentation
└── README.md                              # Project documentation


├── sql/                  # PostgreSQL queries answering the 18 EDA questions
├── excel/                # Pivot tables, charts, and exploratory analysis workbook
├── powerbi/              # Interactive 5-page Power BI report (.pbix)
├── docs/                 # MECE breakdown document and project summary
└── presentation/         # 15-slide executive presentation deck
