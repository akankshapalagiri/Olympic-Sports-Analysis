Olympic Games Analytics (1896–2016)An end-to-end Business Intelligence and Data Analytics project analyzing 120 years of Olympic Games history (1896–2016) using PostgreSQL and Power BI. Structured around a 5-pillar MECE (Mutually Exclusive, Collectively Exhaustive) framework, the dashboard answers 18 core analytical questions across 51 Olympic editions, 66 sports, 757 events, 129K+ unique athletes, and 231 National Olympic Committees (NOCs).Project OverviewDataset: Historical Olympic Games dataset (1896–2016) stored in PostgreSQL 18.Data Model: 11 normalized tables (city, sport, medal, games, noc_region, event, person, games_city, person_region, games_competitor, competitor_event) connected in a clean relational schema—without relying on a denormalized flat table or adding extra calculated columns.Measures Architecture: All metrics are centralized inside a dedicated _Measures table using DAX (KEEPFILTERS, CROSSFILTER, DISTINCTCOUNT, and CONTAINSSTRING).Report Design: 5 interactive Power BI report pages with a unified left-hand navigation rail and dynamic slicers (season, games_year, sport_name, gender, games_name).MECE Analytical Framework & Dashboard PagesPageMECE PillarAnalytical Focus & Key Questions Covered (Q1–Q18)1. Olympic OverviewExecutive SummaryOverall scale (51 Games, 29 Summer, 22 Winter, 66 Sports, 757 Events), seasonal split (Q1), decade distribution (Q2), and top repeat host cities (Q3).2. Sports & EventsProgram & EventsSummer vs. Winter sport distribution (Q4), top sports by event count (Q5, Q7), participation trends by sport over time (Q6), event growth (Q9), and Men/Women/Mixed event breakdown (Q8).3. ParticipantsAthlete ProfilesCompetitor demographics (129K unique athletes), gender distribution (Q10), top participating countries (Q11), and average participant age across editions (Q12).4. Medal AnalysisMedal & Regional PowerOverall medal tally (38.8K medals across Gold, Silver, Bronze), medals awarded per edition (Q13), all-time Gold medal leaders (Q14), and medal distribution across sports (Q15).5. Regional AnalysisParticipation & GeographyGrowth of participating NOCs per edition from 12 in 1896 to 207 in 2016 (Q16), top regions by athlete volume (Q17), and medal breakdown by region (Q18).Key Insights

Global Expansion: Participating NOCs grew 17x from 12 in Athens 1896 to 207 in Rio 2016, while Olympic cadence rose to 5–6 editions per decade after the 1994 Summer/Winter stagger.

Gender Parity Trajectory: Female athlete representation climbed from 2.2% in 1900 to 45% in 2016, alongside steady growth in Women's and Mixed events.

Medal & Sport Concentration: The top five nations capture over 45% of all Olympic gold medals (led by the USA with 2,638 golds), while Athletics, Swimming, and Rowing account for roughly 25% of all medals awarded.

Repeat Host Cities: London and Athens lead all host cities with 3 Olympic Games each, followed by Paris, Los Angeles, Innsbruck, and St. Moritz with 2 editions each.

Repository Structure

├── Dashboard/
│   └── Olympic_Games_Analytics.pbix       # 5-page Power BI report & data model
├── Documentation/
│   ├── MECE_Breakdown                # MECE analytical framework & problem breakdown
│   └── Olympic_Games_Presentation.pptx    # 15-slide executive presentation
└── README.md                              # Project documentation
