# Member 1: Title Race Analysis

Page: **Title Race** (Arsenal vs Man City, 2025/26)
Question: *How did Arsenal's points grow week by week compared with their rivals, and when did they go top for good?*

## 1. Data

| Source | File | Season |
|---|---|---|
| football-data.co.uk | `E0.csv` | 2025/26 |
| football-data.co.uk | `E0 (1).csv` | 2024/25 |

Columns used: `Date`, `HomeTeam`, `AwayTeam`, `FTHG`, `FTAG`, `Referee`.
Team names follow football-data (e.g. `Man City`, `Man United`).

## 2. Power Query

| Query | Role | Load |
|---|---|---|
| `25/26raw` | CSV import, `Date` typed with locale | off |
| `24/25raw` | CSV import, `Date` typed with locale | off |
| `25/26season` | Fact table, one row per team per match | on |
| `24/25season` | Fact table, same shape | on |

**Cleaning steps**
1. Import each CSV with *Transform Data* (not Load).
2. `Date` is `dd/mm/yyyy`: *Change Type → Using Locale → English (United Kingdom)*. The US default swaps day and month.
3. Build each season table from its raw query: keep the six columns, type `FTHG`/`FTAG` as whole numbers, then turn each match into two rows (home view and away view).
4. Add `Venue`, `Points` (3/1/0), `Result` (W/D/L).
5. Add `Matchweek`: group by `Team`, sort by `Date`, add an index from 1. This is each team's game number in date order, as the brief defines it.

Columns in each season table: `Date, Team, Opponent, GF, GA, Venue, Referee, Points, Result, Matchweek`.
Checks: 760 rows per table, 38 rows per team, Arsenal 85 pts, Man City 78 pts.

Seasons are kept in separate tables so a measure can never mix them by accident.

## 3. Data model

- Facts: `25/26season`, `24/25season`
- Dimensions: `DimTeam` (all teams from both seasons), `DimMatchweek` (1 to 38)
- Relationships (one-to-many, single direction, dimension to fact):
  - `DimTeam[Team]` to `Team` in both fact tables
  - `DimMatchweek[Matchweek]` to `Matchweek` in both fact tables

```
DimTeam = DISTINCT(UNION(VALUES('25/26season'[Team]), VALUES('24/25season'[Team])))
DimMatchweek = SELECTCOLUMNS(GENERATESERIES(1,38,1), "Matchweek", [Value])
```

## 4. DAX measures

| Measure | Purpose |
|---|---|
| `Points` | Points for the current filter |
| `GD` | Goals for minus goals against |
| `Cumulative Points` | Running total of points by matchweek |
| `Cumulative GD` | Running goal difference, used as tie-break |
| `League Position` | Rank by points then GD at each matchweek (25/26 teams only) |
| `Arsenal vs City Gap` | Arsenal cumulative points minus City's |
| `Top For Good Matchweek` | First matchweek from which Arsenal stayed 1st (7) |
| `Arsenal Points`, `City Points`, `Title Margin` | KPI cards (85, 78, 7) |
| `Arsenal Wins` | KPI card (26) |
| `Wins`, `Draws`, `Losses` | Results chart (filtered to the teams shown) |

```
Points = SUM('25/26season'[Points])

GD = SUM('25/26season'[GF]) - SUM('25/26season'[GA])

Cumulative Points = CALCULATE([Points], FILTER(ALL(DimMatchweek[Matchweek]), DimMatchweek[Matchweek] <= MAX(DimMatchweek[Matchweek])))

Cumulative GD = CALCULATE([GD], FILTER(ALL(DimMatchweek[Matchweek]), DimMatchweek[Matchweek] <= MAX(DimMatchweek[Matchweek])))

League Position = RANKX(FILTER(ALL(DimTeam[Team]), NOT ISBLANK([Cumulative Points])), [Cumulative Points]*1000 + [Cumulative GD], , DESC, Dense)

Arsenal vs City Gap = CALCULATE([Cumulative Points], DimTeam[Team]="Arsenal") - CALCULATE([Cumulative Points], DimTeam[Team]="Man City")

Top For Good Matchweek = MAXX(FILTER(ALL(DimMatchweek[Matchweek]), CALCULATE([League Position], DimTeam[Team]="Arsenal") <> 1), DimMatchweek[Matchweek]) + 1

Arsenal Points = CALCULATE([Points], DimTeam[Team]="Arsenal")
City Points = CALCULATE([Points], DimTeam[Team]="Man City")
Title Margin = [Arsenal Points] - [City Points]

Arsenal Wins = CALCULATE(COUNTROWS('25/26season'), '25/26season'[Result]="W", DimTeam[Team]="Arsenal")
Wins = CALCULATE(COUNTROWS('25/26season'), '25/26season'[Result]="W")
Draws = CALCULATE(COUNTROWS('25/26season'), '25/26season'[Result]="D")
Losses = CALCULATE(COUNTROWS('25/26season'), '25/26season'[Result]="L")
```

## 5. Visuals built so far

- 4 KPI cards (multi-row card): Arsenal Points 85, Arsenal Wins 26, Top Since Matchweek 7, Title Margin 7
- Clustered column: Wins, Draws, Losses for Arsenal and Man City (26/7/5 vs 23/9/6)
- Line chart: Cumulative Points by Matchweek, Arsenal vs Man City (City level on points at matchweek 33; Arsenal finished 7 clear)

Still to build: Arsenal vs City Gap line, League Position line (reversed Y axis), Team and Matchweek slicers.

## 6. Design

- Canvas 16:9, header band with title and subtitle, KPI cards in a row, charts below
- Arsenal red `#EF0107`, City sky blue `#6CABDD`
- Save the colours as a theme so every page matches

## 7. Gotchas and limits

- Multi-row card has its own **Background** setting, separate from General → Effects. That was the white block.
- A measure without a team filter sums the whole league (e.g. `Wins` showed 276). Filter by team in the measure or the visual.
- Relationships must exist before the KPI measures work (a missing `DimTeam` link showed ~1K instead of 85).
- Matchweek is each team's own game number, so postponed games can put teams on different dates at the same matchweek. League position is approximate. The tie-break uses points then goal difference, not the official table rules.
