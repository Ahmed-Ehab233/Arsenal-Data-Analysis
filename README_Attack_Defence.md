# Page 2 – Attack & Defence Analysis (Member 2 Documentation)

**Project:** Why did Arsenal win the 2025/26 Premier League?  
**Core Question:** *Did Arsenal win because they scored more or because they conceded less? Compare them with the league average and the top 4.*  
**File Updated:** `Arsenal.pbix` (built on top of Member 1's star schema)

---

## 1. Summary of Findings
* **Answer to the Core Question:** Arsenal won primarily through **elite defence** backed by a top-2 attack.
* **Defence (1st in the league):** Arsenal conceded just **27 goals** (`0.71` per match) and kept **19 clean sheets**—**48% fewer goals conceded** than the league average (`52.25`) and 8 fewer than runners-up Man City (`35`).
* **Attack (2nd in the league):** Arsenal scored **71 goals** (`1.87` per match)—**36% more** than the league average (`52.25`), trailing only Man City (`77`).
* **Consistency:** Arsenal lost only **5 games** (fewest in the league, vs `7.25` for the Top 4 average and `13.8` for the league average), finishing with a **+44 Goal Difference**.

---

## 2. Data Model Additions
No changes were made to Member 1's Power Query steps or existing relationships (`25/26season` remains at Team-Match grain). The following additions were made in DAX:

### A. Calculated Columns added to `DimTeam`
Used to isolate 2025/26 teams (excluding the 3 teams from 2024/25 only: Ipswich, Leicester, Southampton) and classify the final Top 4:
* `Final Points` – Season total points in 2025/26.
* `Final GD` – Season total goal difference in 2025/26.
* `Final GF` – Season total goals scored in 2025/26.
* `Final Rank` – Final 2025/26 league standing (`1` to `20`; `BLANK` for non-2025/26 teams).
* `Is Top 4` – Boolean (`TRUE` for Arsenal, Man City, Man United, Aston Villa).
* `Peer Group` – Categorizes teams into `"Arsenal"`, `"Top 4 (others)"`, `"Rest of league"`, and `"Not in 2025/26"`.

### B. Disconnected Helper Table: `DimBenchmark`
Created to plot `"Arsenal"`, `"Top 4 Avg"`, and `"League Avg"` on a single axis (no relationships):
```dax
DimBenchmark = DATATABLE("Benchmark", STRING, "Sort", INTEGER,
    {{"Arsenal",1},{"Top 4 Avg",2},{"League Avg",3}})
```
*Note: `Benchmark` is sorted by `Sort`.*

---

## 3. DAX Measures Added (in `25/26season`)

### Core Attack & Defence
* `Goals Scored`, `Goals Conceded`, `Matches Played`
* `Goals Scored per Match`, `Goals Conceded per Match`
* `Clean Sheets`, `Win %`

### Arsenal KPIs
* `Arsenal GF` (`71`), `Arsenal GA` (`27`), `Arsenal GD` (`+44`)
* `Arsenal Draws` (`7`), `Arsenal Losses` (`5`), `Arsenal Clean Sheets` (`19`)

### League & Top 4 Benchmarks
* `Teams In League` (`20`)
* `League Avg GF` (`52.25`), `League Avg GA` (`52.25`), `League Avg Wins`, `League Avg Draws`, `League Avg Losses`
* `Top 4 Avg GF` (`68.25`), `Top 4 Avg GA` (`40.25`), `Top 4 Avg Wins`, `Top 4 Avg Draws`, `Top 4 Avg Losses`

### Rankings, Comparisons & Dynamic Title
* `Attack Rank` (Arsenal = `2`), `Defence Rank` (Arsenal = `1`)
* `GF vs League Avg %` (`+36%`), `GA vs League Avg %` (`-48%`)
* `Benchmark GF`, `Benchmark GA`, `Benchmark Wins`, `Benchmark Draws`, `Benchmark Losses`
* `Title Attack vs Defence` – Dynamic insight title used on the benchmark column chart.

---

## 4. Report Pages Built

### Page 2: `Attack & Defence`
* **Page-Level Filter:** `DimTeam[Final Rank]` is not blank (excludes 2024/25-only teams).
* **Header:** Arsenal red (`#DB0007`) banner with the Arsenal crest and page title.
* **4 KPI Cards:** `Arsenal GD` (`44`), `Arsenal GF` (`71`), `Arsenal GA` (`27`), `Arsenal Clean Sheets` (`19`).
* **Scatter Chart (Attack vs Defence):** `Goals Scored` (X) vs `Goals Conceded` (Y, **inverted range** so top-right = best), colored by `Peer Group`, with league average reference lines on both axes.
* **Clustered Column Chart:** Compares `Benchmark GF` and `Benchmark GA` across Arsenal, Top 4 Avg, and League Avg with a dynamic insight title.
* **100% Stacked Bar Chart:** Compares W/D/L share across Arsenal, Top 4 Avg, and League Avg.
* **Top 4 Scorecard (Matrix):** Filtered to `Is Top 4 = TRUE`, showing W/D/L, GF, GA, GD, and per-match rates.
* **Interactivity (`Peer Group` Slicer):** Configured via **Edit Interactions** to filter only the Scatter Chart so KPIs, benchmark charts, and the Top 4 Matrix remain unaffected.

### Hidden Page: `Tooltip - Team`
* Configured as a **Report Page Tooltip** linked to the Scatter Chart on Page 2.
* Displays a 2×4 grid card for the hovered team: `Final Rank`, `Wins`, `Draws`, `Losses`, `Attack Rank`, `Defence Rank`, `Goals Scored per Match`, and `Goals Conceded per Match`, with a dynamic team name title.

---

## 5. Design & Color Standards Used
* **Arsenal Red:** `#DB0007`
* **Navy (Top 4 / Headers):** `#063672`
* **Grey (League Avg / Neutral):** `#9AA0A6`
* **Canvas Background:** `#F3F4F6` with `#FFFFFF` rounded cards.

---

## 6. Handoff Notes for Member 3 (xG & Set Pieces)
1. **Pull Latest First:** Run `git pull` before opening `Arsenal.pbix` to get Page 2 and the new `DimTeam` columns.
2. **Team Name Mapping Warning:** `DimTeam[Team]` uses football-data short names (`Man City`, `Man United`, `Newcastle`, `Nott'm Forest`, `Wolves`), whereas Understat CSVs use full names (`Manchester City`, `Manchester United`, etc.). Map Understat team names in Power Query before relating them to `DimTeam`.
3. **23 Teams in `DimTeam`:** Always apply a visual/page filter (`DimTeam[Final Rank]` is not blank) when displaying 2025/26-only visuals so relegated 2024/25 teams don't appear as blanks.