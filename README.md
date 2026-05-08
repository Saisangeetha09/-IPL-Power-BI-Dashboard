# -IPL-Power-BI-Dashboard
PL Analytics Dashboard | Power BI

## 📌 Project Overview
An end-to-end IPL Analytics Dashboard built 
using Python for data cleaning and Power BI 
for visualization, analyzing 18 seasons of 
IPL data from 2008 to 2026.

---

## 🛠️ Tools & Technologies
| Tool        | Purpose                    |
|-------------|----------------------------|
| Python      | Data Cleaning & Processing |
| Pandas      | Data Manipulation          |
| Jupyter     | Notebook Environment       |
| Power BI    | Dashboard & Visualization  |
| DAX         | Measures & Calculations    |
| Power Query | Data Transformation        |

---

## 📂 Dataset
- **Source:** Kaggle — IPL Complete Dataset
- **Original Rows:** 2,83,678 (ball-by-ball)
- **After Cleaning:** 2,74,010 rows
- **Duplicates Removed:** 9,668 rows
- **Seasons:** 2008 – 2026 (18 seasons)

---

## 🧹 Data Cleaning (Python)
- Dropped 29 irrelevant/null columns
- Filled null values:
  - wicket_kind → "Not Out"
  - player_out → "Not Out"
  - extra_type → "Normal Delivery"
  - stage → "League Stage"
- Fixed data types (date, integer, text)
- Created Season_Year column
- Removed 9,668 duplicate rows
- Split into 4 clean tables

---

## 📊 Data Model (Star Schema)
ipl_deliveries (Main Table)
|
| match_id (Many to One)
|
ipl_matches (Match Info)
ipl_batting  (Batting Stats - Standalone)
ipl_bowling  (Bowling Stats - Standalone)

---

## 📁 Files
| File | Rows | Description |
|------|------|-------------|
| ipl_deliveries.csv | 2,74,010 | Ball-by-ball data |
| ipl_matches.csv | 1,193 | Match level data |
| ipl_batting.csv | 2,801 | Player batting stats |
| ipl_bowling.csv | 2,087 | Player bowling stats |
| iplcleaning.ipynb | — | Python cleaning code |

---

## 📈 Dashboard Pages
### Page 1 — Overview
- Total Matches, Runs, Wickets, Sixes
- Run Trend Across Seasons
- Matches by Team
- Bat vs Field Decision

### Page 2 — Batting Analysis
- Top 10 Run Scorers
- Strike Rate vs Batting Average
- Run Flow by Over
- Most Sixes
- Season & Team Slicers

### Page 3 — Bowling Analysis
- Top 10 Wicket Takers
- Wicket Types (Donut)
- Wickets by Over
- Economy vs Bowling SR
- Season & Team Slicers

### Page 4 — Team Performance
- Team-wise Total Runs
- Powerplay vs Death Overs
- Toss Impact %
- Team Performance Over Seasons
- Season, Team & Stage Slicers
  
## 🏆 Key Insights
- 🏏 **V Kohli** — Top Run Scorer (8,585 runs)
- 🎳 **YS Chahal** — Top Wicket Taker (221 wickets)
- 🏟️ **Mumbai Indians** — Most Matches Played
- 🎯 **65%** teams choose to Field after winning toss
- 📈 Run scoring has increased significantly post 2020
- 💥 **14,122** Sixes hit across all seasons
ktha**
- LinkedIn: [your linkedin link]
- GitHub: [your github link]
