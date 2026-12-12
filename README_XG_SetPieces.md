# Member 3: Expected Goals & Set Pieces

**Page:** xG & Set Pieces (Arsenal, 2025/26)
**Questions:**
- Q3: Did Arsenal score more or concede fewer goals than expected (xG and xGA)?
- Q4: What share of Arsenal's goals came from set pieces and what share from open play?
- Team questions: How good was Arsenal at corners and direct free kicks? How well did they convert shots by shot type?

## 1. Data

| Source | File | Season |
|--------|------|--------|
| Understat | shots.csv | 2025/26 |
| Understat | fixtures.csv | 2025/26 |

Columns used from `shots`: `fixture_id`, `side`, `minute`, `result`, `understat_xg`, `situation`, `shot_type`. Columns used from `fixtures`: `fixture_id`, `date`, `home`, `away`.
`shots` has 9,524 shots. `fixtures` has 380 matches (15 Aug 2025 to 24 May 2026). Understat is used because FBref no longer has xG.

## 2. Power Query

| Query | Role | Load |
|-------|------|------|
| shots | Fact table, one row per shot | on |
| fixtures | Used to add match date and team names to each shot | on |

Cleaning steps on `shots`:

1. Change the `Source` path of every table loaded from GitHub to the local file.
2. Add `IsGoal`, a column that marks if the shot is a goal. It was read as text, so change its type to Whole Number. `SUM` does not work on text.
3. Add `GoalType`: `Open Play` if `situation = "OpenPlay"`, otherwise `Set Piece` (corners, other set pieces, direct free kicks, penalties).
4. Merge with `fixtures` on `fixture_id`. Expand `date`, `home` and `away`.
5. Add `HomeTeam_Clean` and `AwayTeam_Clean`, which shorten team names (Manchester City becomes Man City) so they match the other members' tables.
6. Add `Team`, the team that took the shot, from `side` (`h` = home team, `a` = away team). `shots.csv` has no team name.
7. Merge with `25/26season` on date and team, and bring in `Matchweek` so shots can link to the matchweek table.
8. Own goals: 41 shots have `result = "OwnGoal"`. Understat records them for the team of the player who scored them. They were moved to the team that benefited and counted as goals (`IsGoal = 1`). Own goals have xG = 0.

Checks: Arsenal 71 goals scored and 27 conceded, the same as the official table.

## 3. Data model

Fact: `shots`. Dimensions: `DimTeam`, `DimMatchweek` (built by Member 1).
Relationships (Many to One, dimension to fact):

- `DimTeam[Team]` to `shots[Team]`
- `DimMatchweek[Matchweek]` to `shots[Matchweek]`

Calculated column in `shots`:

```dax
Opponent = IF(shots[Team] = shots[home], shots[away], shots[home])
```

`Opponent` is the team each shot was taken against. It makes xGA possible.

## 4. DAX measures

| Measure | Purpose |
|---------|---------|
| Total xG, Total Goals, Total Shots | Base measures |
| xG Difference | Goals minus xG |
| Set Piece Goals, Open Play Goals, Set Piece % | Open play vs set pieces |
| Corner Goals, Direct FK Goals | Goals from corners and direct free kicks |
| Corner Goals Arsenal / Others, Direct FK Goals Arsenal / Others | Same measures split so Arsenal has its own colour |
| Goals Against (shots) | Goals the team conceded |
| xGA (shots) | xG of the shots taken against the team |
| Conversion Rate | Goals divided by shots |

```dax
Total xG = SUM(shots[understat_xg])
Total Goals = SUM(shots[IsGoal])
Total Shots = COUNTROWS(shots)
xG Difference = [Total Goals] - [Total xG]

Set Piece Goals = CALCULATE([Total Goals], shots[GoalType] = "Set Piece")
Open Play Goals = CALCULATE([Total Goals], shots[GoalType] = "Open Play")
Set Piece % = DIVIDE([Set Piece Goals], [Total Goals], 0)

Corner Goals = CALCULATE([Total Goals], shots[situation] = "FromCorner")
Direct FK Goals = CALCULATE([Total Goals], shots[situation] = "DirectFreekick")

Corner Goals Arsenal = IF(SELECTEDVALUE(shots[Team]) = "Arsenal", [Corner Goals])
Corner Goals Others = IF(SELECTEDVALUE(shots[Team]) <> "Arsenal", [Corner Goals])
Direct FK Goals Arsenal = IF(SELECTEDVALUE(shots[Team]) = "Arsenal", [Direct FK Goals])
Direct FK Goals Others = IF(SELECTEDVALUE(shots[Team]) <> "Arsenal", [Direct FK Goals])

Goals Against (shots) =
VAR t = SELECTEDVALUE(shots[Team])
RETURN CALCULATE([Total Goals], REMOVEFILTERS(shots[Team]), shots[Opponent] = t)

xGA (shots) =
VAR t = SELECTEDVALUE(shots[Team])
RETURN CALCULATE([Total xG], REMOVEFILTERS(shots[Team]), shots[Opponent] = t)

Conversion Rate = DIVIDE([Total Goals], [Total Shots])
```

`REMOVEFILTERS(shots[Team])` removes the team shown on the chart. `shots[Opponent] = t` keeps only the shots taken against that team.

## 5. Visuals built

| Visual | Type | Title (finding) |
|--------|------|-----------------|
| Open play vs set pieces | Donut | Arsenal scored over a third of their goals (38%) from set pieces |
| Shots by type | Table | Arsenal's left foot converted only 7% of shots, well below their right foot (15%) and head (17%) |
| Goals by minute | Line | Arsenal's goals peaked right after half-time (45-60 min), with Open Play driving the scoring |
| Goals against vs xGA | Line and clustered column | Arsenal conceded the fewest goals (27) and allowed the least xGA in the league (34.5) |
| xG vs Goals | Scatter | Arsenal scored 71 goals, well above the league average, but below their own xG |
| Goals vs xG by team | Clustered column | Arsenal scored 8 fewer goals than their xG (71 vs 79), so their title came from defence, not finishing |
| Corners and direct free kicks | Stacked bar | Arsenal scored 19 goals from corners, the most in the league |

Findings:

- **Q3:** Arsenal scored 71 goals from 79.0 xG, about 8 below expected. They conceded 27 from 34.5 xGA, the fewest goals and the lowest xGA in the league (Manchester City were next with 48.6). Arsenal's title came from defence, not from finishing above their xG.
- **Q4:** 27 of 71 goals (38%) came from set pieces and 44 (62%) from open play. Corners gave 19 goals (including 3 own goals from corners), the most in the league, ahead of Tottenham with 18. Direct free kicks gave 0 goals. Most goals came between minute 45 and 60 (17: 12 open play, 5 set pieces).

| Shot type | Shots | Goals | xG | Conversion |
|-----------|-------|-------|----|------------|
| Right foot | 242 | 37 | 36.99 | 15.3% |
| Head | 106 | 18 | 21.28 | 17.0% |
| Left foot | 205 | 14 | 20.51 | 6.8% |
| Other body part | 4 | 2 | 0.21 | 50.0% |
| Total | 557 | 71 | 78.98 | 12.7% |

## 6. Design

- Canvas 16:9, 1920 x 1080 (same as the other pages).
- Header band copied from the Attack & Defence page, with the Arsenal logo and the page title.
- Arsenal is red, all other teams are blue.
- Every chart title states the finding.

## 7. Gotchas and limits

- `IsGoal` was text, so `SUM` failed with "The function SUM cannot work with values of type String". Changing it to Whole Number fixed it.
- A measure without a team filter sums the whole league. Filter by team in the visual or in the measure.
- Own goals have no xG, so Goals vs xG is approximate.
- All teams conceded fewer goals than their xGA, so Arsenal's xGA gap (8.5) is close to the league average (9.0). The finding is that Arsenal allowed the least xG, not that they beat their xGA by more than others.
- Set pieces include penalties and own goals that came from set pieces.
- The shot table counts own goals as shots, so total shots (557) is slightly higher than the real number.
- `shots.csv` covers 2025/26 only, so there is no 2024/25 comparison on this page.
- xG is a model and differs between providers.
