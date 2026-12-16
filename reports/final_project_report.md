# IPLytics – Final Project Report

## 1. Executive Summary & Project Objective

**IPLytics – IPL Player Performance Analytics Dashboard** is a college Data Visualization and Sports Analytics project analyzing Indian Premier League (IPL) match and player performance across 10 seasons (**2008–2017**). Using Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Streamlit, Oracle SQL, and Power BI modeling specifications, the project transforms raw ball-by-ball and match-level CSV records into validated cricket KPIs, a 3NF relational database design, interactive dashboards, and downloadable analytical reports.

---

## 2. Methodology & Architecture

The project was built incrementally across seven structured phases:

1. **Phase 1 – Environment & Project Setup:** Verified dataset accessibility (`matches.csv` and `deliveries.csv`), created the modular directory layout (`Data/`, `src/`, `pages/`, `sql/`, `assets/`, `reports/`), configured an isolated Python 3.14.5 virtual environment (`.venv`), and launched a verified starter Streamlit application.
2. **Phase 2 – Data Cleaning & Exploratory Data Analysis ([src/data_cleaning.py](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/src/data_cleaning.py), [src/eda.py](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/src/eda.py)):**
   - Audited schema, missing values, duplicates, and cricket-domain invariants while preserving raw CSVs untouched.
   - Standardized `'Rising Pune Supergiants'` → `'Rising Pune Supergiant'`, imputed 7 missing Dubai `city` values, dropped the 100%-null `umpire3` column, and imputed `'Unknown'` for 1 missing `umpire1`/`umpire2` match (`id=5`).
   - Investigated and resolved 9 `(match_id, inning, over, ball)` collisions (and 1 apparent exact duplicate in `match_id=221, inning=1, over=4`) caused by 10th-ball wrapping back to `1`—preserving all **150,460** valid deliveries.
   - Produced 8 static `.png` charts, 4 interactive Plotly `.html` dashboards, and [reports/data_quality_report.md](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/reports/data_quality_report.md).
3. **Phase 3 – Player Performance Analytics Engine ([src/analytics.py](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/src/analytics.py)):**
   - Implemented cricket-law batting and bowling metrics (`batting_stats.csv`, `bowling_stats.csv`, `season_stats.csv`, `player_rankings.csv`, `player_comparison.csv`) and documented formulas in [reports/kpi_definitions.md](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/reports/kpi_definitions.md).
   - Handled cricket edge cases: non-striker crease appearances (preventing negative not-outs on 35 non-striker run-outs), `retired hurt` (9 cases excluded from dismissals), wides vs. no-balls, team `penalty_runs` (2 cases excluded from bowler runs conceded), Super Over exclusion from career/season player stats (`is_super_over == 0`), safe zero-division (`NaN`), and `DENSE_RANK` tie handling.
4. **Phase 4 – Oracle SQL Relational Database ([sql/](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/sql/schema.sql)):**
   - Designed a 6-table 3NF Oracle 12c+ schema (`TEAMS`, `PLAYERS`, `MATCHES`, `DELIVERIES`, `PLAYER_BATTING_STATS`, `PLAYER_BOWLING_STATS`) visualized in [assets/ER_Diagram.png](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/assets/ER_Diagram.png).
   - Created Oracle DDL, staging/ETL load scripts, 6 views, 10 analytical queries, and 5 validation queries documented in [reports/sql_documentation.md](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/reports/sql_documentation.md).
5. **Phase 5 – Interactive Streamlit Dashboard ([app.py](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/app.py), [pages/](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/pages/01_Overview.py)):**
   - Built a dark-themed 7-page interactive dashboard (**Overview**, **Batting Analytics**, **Bowling Analytics**, **Player Comparison**, **Season Analysis**, **Team Analysis**, **Venue Analysis**) powered by Plotly and cached Python loaders reusing `src/analytics.py`.
6. **Phase 6 – Power BI Star-Schema Preparation ([src/powerbi_prep.py](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/src/powerbi_prep.py), [reports/powerbi_documentation.md](file:///c:/Users/krish/OneDrive/Desktop/IPLytics/reports/powerbi_documentation.md)):**
   - Built Power BI dimension/bridge tables (`dim_teams.csv`, `dim_players.csv`, `dim_seasons.csv`, `team_season_stats.csv`), Star-Schema relationship mappings, DAX measures, and a 6-page manual Power BI Desktop guide.
7. **Phase 7 – Final Testing & Validation:**
   - Re-ran all Python pipelines, verified all 465 batters, 356 bowlers, 10 seasons, and 13 teams directly against ball-by-ball records, cross-checked SQL logic in SQLite, verified all 7 Streamlit pages via `AppTest`, and finalized documentation.

---

## 3. Tools & Technologies

| Layer | Technologies Used |
| --- | --- |
| **Data Engineering & Analytics** | Python 3.14.5, Pandas 3.1.2, NumPy 2.5.5 |
| **Static & Interactive Visualization** | Matplotlib 3.11.2, Seaborn 0.13.2, Plotly 7.2.0 |
| **Web Application Framework** | Streamlit 1.68.0 |
| **Relational Database & BI** | Oracle SQL (12c+ DDL/Queries/Views — prepared), SQLite (local SQL verification), Power BI Desktop (manual blueprint) |
| **Version Control & Hosting** | Git, GitHub, Render (deployment target) |

---

## 4. Key Analytical Results (Verified from Cleaned Datasets)

### 4.1 Tournament Scale (2008–2017)
- **Matches Played:** `636` (`626` normal, `7` tied with Super Overs, `3` no-result)
- **Total Deliveries:** `150,460` (`145,267` legal deliveries, `4,575` wides, `618` no-balls, `81` Super Over deliveries)
- **Total Runs:** `194,354` (all deliveries) / `194,141` (regular innings)
- **Total Wickets:** `7,438` dismissals (`6,673` bowler-credited; `765` non-bowler dismissals: `755` run-outs, `9` retired hurt, `1` obstructing the field)
- **Active Franchises & Players:** `13` standardized teams; `547` unique players (`465` batters, `356` bowlers)

### 4.2 Career Leaders (Regular Innings)
- **Top Run Scorers:** `SK Raina` (`4,540` runs, `157` inn, `34.14` avg, `139.09` SR), `V Kohli` (`4,418` runs, `37.44` avg), `RG Sharma` (`4,207` runs), `G Gambhir` (`4,132` runs), `DA Warner` (`4,014` runs, `40.55` avg).
- **Top Batting Averages (`>= 20` innings):** `CH Gayle` (`41.20`), `DA Warner` (`40.55`), `LMP Simmons` (`39.96`), `SE Marsh` (`39.95`), `JP Duminy` (`39.86`).
- **Top Strike Rates (`>= 300` balls faced):** `AD Russell` (`173.41`), `GJ Maxwell` (`164.39`), `KH Pandya` (`158.42`), `V Sehwag` (`155.44`); `CH Gayle` and `RR Pant` tie at `DENSE_RANK` `5` (`151.21`).
- **Top Wicket Takers:** `SL Malinga` (`154` wickets, `6.87` econ, `19.01` avg), `A Mishra` (`134`), `Harbhajan Singh` (`127`), `PP Chawla` (`126`), `DJ Bravo` (`122`).
- **Best Economy Rates (`>= 50` overs):** `SP Narine` (`6.33`), `R Ashwin` (`6.55`), `A Kumble` (`6.58`), `GD McGrath` (`6.61`), `Rashid Khan` (`6.63`).

### 4.3 Team, Season & Venue Highlights
- **Most Successful Franchises:** `Mumbai Indians` (`92` wins, `3` titles: `2013, 2015, 2017`), `Chennai Super Kings` (`79` wins, `2` titles: `2010, 2011`), `Kolkata Knight Riders` (`77` wins, `2` titles: `2012, 2014`).
- **Highest-Scoring Season:** `2013` (`76` matches, `22,602` total runs; `22,541` regular innings; `MEK Hussey` `733` runs; `DJ Bravo` `32` wickets).
- **Peak Individual Season:** `V Kohli` in `2016` (`973` runs, `152.03` SR).
- **Top Venues:** `M Chinnaswamy Stadium` (`66` matches, `311.15` avg match runs), `Eden Gardens` (`61` matches), `Feroz Shah Kotla` (`60` matches), `Wankhede Stadium` (`57` matches).

---

## 5. Limitations & Verification Scope

1. **Historical Coverage:** The dataset spans IPL seasons `2008`–`2017` (`636` matches); seasons `2018`+ are outside the dataset scope.
2. **Metadata Gaps in Raw Data:** `umpire3` was 100% missing (`636/636`) and removed; 2 Super Over `run out` deliveries (`match_id=536`) lack `fielder` names; historical venue renames (e.g., Pune and Mohali) remain preserved by era.
3. **Oracle Database Execution:** No Oracle Database server or `sqlplus`/`sqlldr` client is installed in this environment. All Oracle SQL scripts are syntax-audited and prepared for Oracle 12c+, while relational query equivalence was verified locally via Python `sqlite3`.
4. **Power BI Desktop `.pbix`:** Power BI Desktop is not installed in this environment; all Star-Schema CSVs, DAX formulas, and page blueprints are ready, and building/saving the `.pbix` file requires manual execution in Power BI Desktop.

---

## 6. Conclusion

**IPLytics** delivers a complete, reproducible analytics pipeline from raw ball-by-ball CSVs to an interactive 7-page dark-themed Streamlit web application, backed by cricket-law KPI verification, Oracle SQL warehouse scripts, and Power BI Star-Schema preparation. Every metric reported across all dashboards and documentation traces directly to verified records in the underlying IPL dataset.
