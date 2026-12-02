# Premier League Injuries: Do Players Return to Form?

**[Interactive Tableau dashboard](https://public.tableau.com/app/profile/lexi.melville/viz/InjuryAnalysis_17926827762260/PremierLeagueInjuryAnalysis23-34)** · **[Tableau workbook (.twbx)](Injury%20Analysis.twbx)** · **[Presentation slides](https://www.icloud.com/keynote/01d5z7PxoA26aF1oeDmWj_9Kg#Injury_Analysis_Python_Project)**

> **Follow-up project:** I extended this analysis to five seasons in an interactive app with a SQL database. **[Open the Soccer Injury Tracker](https://soccer-injury-tracker.streamlit.app/)** · [Code](https://github.com/leximelvi/Soccer-Injury-Tracker-App)

<img width="989" height="786" alt="Screenshot 2026-12-02 at 9 42 29 AM" src="https://github.com/user-attachments/assets/311b6d22-b7da-4818-8eee-3c14b7f35555" />

## The problem

When a key player gets hurt, managers have to decide whether to keep starting them, move them to the bench, or let them go. Fans, fantasy players, and bettors face the same question: **once a player comes back, are they still the same player?**

I looked at every injury across seven Premier League clubs in the 2023-24 season to find out which factors best predict whether a player returns to form.

## The data

- **118 injuries** to **73 players** at Arsenal, Aston Villa, Brentford, Burnley, Everton, Newcastle, and Tottenham
- For each injury: player age, position, injury type, dates out, and match ratings for the **3 games before** and **3 games after** the injury
- Source: https://www.kaggle.com/datasets/amritbiswas007/player-injuries-and-team-performance-dataset/data

## Approach

1. **Cleaning** (`Injury Data Clean Up.ipynb`)
   - Standardized more than 30 inconsistent injury labels (for example, "Knee surgery," "meniscus injury," and "Cruciate ligament surgery" all became *Knee Injury*)
   - Parsed the date text, filled players still out at season's end with the last day of the season, and calculated days missed
   - Converted ratings to numbers, treated "N.A." as missing, and averaged each player's 3 games before and after injury
2. **Grouping:** split players by age (under 27, 27 and older) and by injury history (one injury vs. multiple injuries)
3. **Analysis:** compared ratings before and after injury by injury type, age group, injury history, and team
4. **Visualization:** built the charts in Python (`Final Visuals.ipynb`) and an interactive Tableau dashboard

## Key findings

- **Knee injuries were the only common injury that made players worse.** Average rating fell from **6.38 to 6.11** after a knee injury. Hamstring (6.23 → 6.47) and ankle (6.39 → 6.44) ratings actually rose slightly.
- **Injury type mattered more than age.** I expected older players to struggle most. Instead, injury type was the clearest signal.
- **Young players with a single injury were the most predictable.** For players under 27 with one injury, their rating before the injury lined up closely with their rating after (correlation 0.63). For every other group it was much weaker (0.13 to 0.27).
- **Injuries weren't spread evenly.** Newcastle had the most injuries (34), and knee injuries made up more than half of Burnley's.

**Takeaway for clubs:** a knee injury deserves extra caution when deciding whether a returning player goes straight back into the starting lineup.

*Limits:* one season, seven teams, and three matches on either side of each injury, so these are patterns worth testing on more data rather than firm rules.

*Tested on more data:* in my [follow-up app](https://soccer-injury-tracker.streamlit.app/), I reran this analysis on five seasons (644 absences). The knee finding held: ratings still dropped after knee injuries. The 0.63 correlation for young players with one injury didn't: across all seasons it fell to 0.26, so it was most likely due to the small 2023-24 sample.

## What's next

I turned this analysis into an ongoing project: **[Soccer Injury Tracker](https://soccer-injury-tracker.streamlit.app/)** ([code](https://github.com/leximelvi/Soccer-Injury-Tracker-App)), a Python app with a SQL database that covers five seasons and adds:

- Days out and return to form for every injury type, with filters for season, team, position, age, and injury history
- How much each team misses an injured player, by position (losing the goalkeeper hurts most)
- Sourced corrections to the raw data and an adjustment for the 2020 COVID shutdown
- A check of every finding in this project against the larger dataset

## How to run it

```bash
git clone https://github.com/leximelvi/Injury-Analysis-Project.git
cd Injury-Analysis-Project
pip install pandas numpy matplotlib scipy plotly highlight-text jupyter
jupyter notebook
```

Then open the notebooks in this order:

| Notebook | What it does |
|---|---|
| `Injury Data Clean Up.ipynb` | Cleans `player_injuries_impact.csv` and saves the result as `latest_season.csv` |
| `Preliminary Visuals.ipynb` | Early exploratory charts |
| `Final Visuals.ipynb` | Final charts used in the presentation |

### Open the Tableau workbook

`Injury Analysis.twbx` is a packaged workbook, so the data is built in and nothing needs to be connected. To open it:

1. Click [`Injury Analysis.twbx`](Injury%20Analysis.twbx) above, then click **Download raw file**.
2. Open it in [Tableau Public](https://www.tableau.com/products/public/download) (free) or Tableau Desktop.

Prefer not to download anything? The [online dashboard](https://public.tableau.com/app/profile/lexi.melville/viz/InjuryAnalysis_17926827762260/PremierLeagueInjuryAnalysis23-34) shows the same views.

## Files

| File | Description |
|---|---|
| `player_injuries_impact.csv` | Raw data from Kaggle |
| `latest_season.csv` | Cleaned 2023-24 data used for analysis and the dashboard |
| `Injury Data Clean Up.ipynb` | Data cleaning |
| `Preliminary Visuals.ipynb` | Exploratory charts |
| `Final Visuals.ipynb` | Final charts |
| `Injury Analysis.twbx` | Tableau workbook with data included |

## Tools

Python (pandas, NumPy, SciPy, Matplotlib, Plotly) · Tableau Desktop / Tableau Public · Jupyter

---
**Alexandra Melville** · [LinkedIn](https://www.linkedin.com/in/alexandra-melville)
