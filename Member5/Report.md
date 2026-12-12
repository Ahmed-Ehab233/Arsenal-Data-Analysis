# Key Players & Player Performance Analysis
## Arsenal – Premier League 2024/25 and 2025/26

**Course:** Data Visualization  
**Faculty:** Faculty of Computer and Data Sciences, Alexandria University  
**Tool:** Microsoft Power BI

---

# 1. Introduction

Individual player performance plays an important role in a football team's success. Players contribute to their teams in different ways, including scoring goals, creating scoring opportunities, maintaining defensive stability, and participating consistently throughout the season.

This project analyzes Arsenal players' performances across the 2024/25 and 2025/26 Premier League seasons. It focuses on identifying the players who made the greatest contributions in important statistical categories and examining differences in player performance between the two seasons.

The main research question is:

**Which Arsenal players contributed the most goals, assists, clean sheets, and minutes played?**

To answer this question, an interactive Power BI report was developed. The report presents player rankings, season comparisons, and performance indicators through different visualizations.

In addition to total goals and assists, the analysis considers player efficiency using per-90-minute statistics. This provides additional context when comparing players with different amounts of playing time.

# 2. Data Sources

Two datasets from different sources were used in this analysis.

## 2.1 FBref – 2025/26 Season

The 2025/26 player statistics were collected from FBref and exported into CSV format.

The dataset contains player information and performance statistics, including:

- Player name, nationality, position, and age.
- Matches played and starting appearances.
- Total minutes played.
- Total goals and assists.
- Goals plus assists.
- Non-penalty goals.
- Goals and assists per 90 minutes.
- Yellow and red cards.

These statistics were used to identify Arsenal's leading players in attacking contributions and playing time during the 2025/26 season.

## 2.2 Kaggle – 2024/25 Season

A Premier League player statistics dataset obtained from Kaggle was used for the 2024/25 season.

The original dataset contained player statistics from different Premier League clubs. It was filtered to retain Arsenal players only.

The dataset includes:

- Player information and appearances.
- Goals and assists.
- Minutes played.
- Clean sheets.
- Tackles and interceptions.
- Clearances and blocks.
- Goalkeeper statistics, including saves and save percentage.
- Additional attacking and defensive performance indicators.

The wider range of statistics in this dataset allowed the analysis to examine defensive and goalkeeper performance for the 2024/25 season.

# 3. Data Cleaning and Preparation

Data cleaning and preparation were performed using Power Query in Microsoft Power BI. The purpose was to improve data consistency, remove unnecessary records, and prepare the datasets for analysis.

## 3.1 FBref Dataset – 2025/26

The original FBref CSV export contained multiple header rows and repeated column names because statistics were organized into different groups.

The following preparation steps were performed:

1. Removed the additional header row and promoted the correct row to column headers.
2. Renamed columns to provide clear and descriptive names.
3. Distinguished total statistics from per-90 statistics. For example, total goals and goals per 90 were assigned separate names.
4. Removed the unnecessary `Matches` column, which contained links rather than useful statistical information.
5. Assigned appropriate data types to text, whole-number, and decimal columns.
6. Corrected numeric values containing thousands separators before converting them into whole numbers.
7. Removed summary rows such as `Squad Total` and `Opponent Total`, retaining individual player records only.
8. Replaced missing values with zero in selected counting-statistic columns for players with no appearances.
9. Kept per-90 statistics blank when a player had no playing time, since these rates are undefined without minutes played.
10. Added a `Season` column containing the value `2025/26`.

After cleaning, the dataset contained 28 individual player records.

## 3.2 Kaggle Dataset – 2024/25

The Kaggle dataset was already structured with column headers, but additional preparation was required.

The following steps were performed:

1. Filtered the `Club` column to retain Arsenal players only.
2. Renamed selected columns to use consistent naming conventions.
3. Checked and assigned appropriate data types to the columns.
4. Converted percentage fields into numeric decimal values so they could be used correctly in calculations and formatted as percentages.
5. Checked the dataset for missing values and duplicate player records.
6. Added a `Season` column containing the value `2024/25`.

After filtering, the dataset contained 25 Arsenal player records.

## 3.3 Data Preparation Considerations

The two datasets come from different sources and do not contain exactly the same statistical fields.

Therefore, the comparison between seasons focuses on statistics available in both datasets, particularly goals, assists, and minutes played.

Clean sheets and detailed defensive and goalkeeper statistics are available in the 2024/25 dataset but are not available in the current 2025/26 FBref player file. These metrics are consequently analyzed only where the available data supports them.

# 4. Data Model

A relational data model was developed in Power BI to organize player statistics and enable comparisons between the two seasons.

The model consists of three main tables:

**1. Fact_Player_24_25**

Contains Arsenal player statistics for the 2024/25 season, including attacking, defensive, and goalkeeper performance metrics.

**2. Fact_Player_25_26**

Contains Arsenal player statistics for the 2025/26 season, including goals, assists, minutes played, and per-90 performance metrics.

**3. DimPlayer**

Contains a distinct list of player names collected from both fact tables.

The `DimPlayer` table acts as a shared dimension, allowing the same player to be analyzed across both seasons.

The relationships are:

- `DimPlayer[Player]` → `Fact_Player_24_25[Player]`
- `DimPlayer[Player]` → `Fact_Player_25_26[Player]`

Both relationships use one-to-many cardinality, with single-direction filtering from the player dimension to the fact tables.

A direct relationship between the two fact tables was removed to avoid ambiguous filter paths and maintain a clear model structure.

This design supports player-level analysis and comparisons across seasons without directly connecting the two fact tables.

# 5. DAX Measures

DAX measures were created to calculate player statistics dynamically and support the report's visualizations.

## 5.1 2025/26 Measures

**Arsenal 25-26 Goals**
```dax
Arsenal 25-26 Goals =
SUM(Fact_Player_25_26[Total Goals])
```

**Arsenal 25-26 Assists**
```dax
Arsenal 25-26 Assists =
SUM(Fact_Player_25_26[Total Assists])
```

**Arsenal 25-26 Minutes**
```dax
Arsenal 25-26 Minutes =
SUM(Fact_Player_25_26[Minutes Played])
```

**Arsenal 25-26 Goal Contributions**
```dax
Arsenal 25-26 Goal Contributions =
[Arsenal 25-26 Goals] + [Arsenal 25-26 Assists]
```

**Arsenal 25-26 Avg Goals per 90**
```dax
Arsenal 25-26 Avg Goals per 90 =
AVERAGE(Fact_Player_25_26[Goals per 90])
```

**Arsenal 25-26 Avg Assists per 90**
```dax
Arsenal 25-26 Avg Assists per 90 =
AVERAGE(Fact_Player_25_26[Assists per 90])
```

## 5.2 2024/25 Measures

**Arsenal 24-25 Goals**
```dax
Arsenal 24-25 Goals =
SUM(Fact_Player_24_25[Total Goals])
```

**Arsenal 24-25 Assists**
```dax
Arsenal 24-25 Assists =
SUM(Fact_Player_24_25[Total Assists])
```

**Arsenal 24-25 Minutes**
```dax
Arsenal 24-25 Minutes =
SUM(Fact_Player_24_25[Minutes Played])
```

## 5.3 Season Comparison Measures

These measures calculate the difference between the two seasons.

**Goals Difference**
```dax
Goals Difference =
[Arsenal 25-26 Goals] - [Arsenal 24-25 Goals]
```

**Assists Difference**
```dax
Assists Difference =
[Arsenal 25-26 Assists] - [Arsenal 24-25 Assists]
```

**Minutes Difference**
```dax
Minutes Difference =
[Arsenal 25-26 Minutes] - [Arsenal 24-25 Minutes]
```

A positive result indicates a higher total in 2025/26, while a negative result indicates a lower total compared with 2024/25.

# 6. Main Findings and Analysis

The Power BI report uses KPI cards, bar charts, column charts, and scatter plots to explore player performance and compare available statistics across seasons.

The analysis focuses on goals, assists, minutes played, clean sheets, and player efficiency.

## 6.1 Key Player Results

The analysis identified the following leading players in the available datasets:

| Performance Category | Player | Result | Season |
|---|---|---:|---|
| Top Goal Scorer | Viktor Gyökeres | 14 Goals | 2025/26 |
| Top Assist Provider | Leandro Trossard | 6 Assists | 2025/26 |
| Most Minutes Played | David Raya | 3,330 Minutes | 2025/26 |
| Most Clean Sheets | David Raya | 13 Clean Sheets | 2024/25 |

### Top Goal Scorer

Viktor Gyökeres was Arsenal's leading goal scorer in the 2025/26 player dataset, recording 14 goals. His contribution highlights his importance to the team's attacking performance.

### Top Assist Provider

Leandro Trossard recorded the highest number of assists in the 2025/26 dataset, with 6 assists. This demonstrates his contribution to creating goal-scoring opportunities for his teammates.

### Most Minutes Played

David Raya recorded the highest playing time in the 2025/26 dataset, with 3,330 minutes. This indicates his significant involvement throughout the season and his importance to the team's lineup.

### Most Clean Sheets

David Raya recorded 13 clean sheets in the 2024/25 dataset, making him the leading player in this category. Clean sheets represent matches in which the team did not concede any goals and are particularly relevant when evaluating goalkeeper performance.

## 6.2 Player Comparison Between Seasons

The report compares Arsenal players' goals, assists, and minutes played across the 2024/25 and 2025/26 seasons.

Clustered column and bar charts are used to compare each player's statistics between the two seasons.

This comparison helps identify changes in individual contributions, including players who improved their attacking output and players whose playing time increased or decreased.

The comparison also provides context for evaluating player involvement rather than relying only on total goals or assists.

## 6.3 Player Efficiency

Total statistics do not always provide a complete picture of player performance because players have different amounts of playing time.

For this reason, goals per 90 minutes and assists per 90 minutes are used as additional performance indicators.

These metrics help evaluate how frequently players score or assist relative to their playing time.

However, per-90 statistics should be interpreted carefully, especially for players with limited appearances, since a small number of minutes can produce unusually high rates.

# 7. Limitations and Conclusion

## 7.1 Limitations

Several limitations should be considered when interpreting the results:

1. The datasets were collected from different sources, FBref and Kaggle, which may use different collection methods or statistical definitions.
2. The available 2025/26 player dataset does not include clean sheets or the same detailed defensive and goalkeeper statistics available in the 2024/25 dataset.
3. Therefore, clean sheets and detailed goalkeeper performance cannot be compared fairly across both seasons using the current data.
4. Players with no playing time may have missing values for per-90 statistics because these rates cannot be calculated when minutes played are zero.
5. The summed goals in the 2025/26 player dataset should be distinguished from the overall team goal total stated in the project brief, since the two figures may have different data coverage.

## 7.2 Conclusion

This project provides an analysis of Arsenal's individual player contributions across the 2024/25 and 2025/26 Premier League seasons using Microsoft Power BI.

The findings identify Viktor Gyökeres as the leading goal scorer in the 2025/26 dataset with 14 goals, Leandro Trossard as the leading assist provider with 6 assists, and David Raya as the player with the most minutes played in 2025/26, recording 3,330 minutes. David Raya also recorded 13 clean sheets in the 2024/25 dataset.

By combining player statistics, preparing the data, developing a relational model, and creating DAX measures, the report provides an interactive way to explore individual performance.

Overall, the analysis demonstrates the importance of considering multiple performance indicators, including attacking contributions, playing time, defensive performance, and player efficiency, while also recognizing the limitations of the available data.
