# Arsenal Premier League 2025/26 – Data Visualization Project

## Project Overview

This project investigates the factors behind Arsenal's success in the 2025/26 Premier League season through interactive data visualization and analysis using Microsoft Power BI.

The main question guiding this project is:

**Why did Arsenal win the 2025/26 Premier League?**

We analyze match results, attacking and defensive performance, expected goals (xG), set pieces, home and away performance, and individual player contributions to understand what made Arsenal successful.

## Project Objectives

The project aims to:

- Analyze the Premier League title race throughout the 2025/26 season.
- Evaluate Arsenal's attacking and defensive performance compared with league averages and other top teams.
- Compare actual goals with expected goals (xG) and expected goals against (xGA).
- Investigate goals scored from open play and set pieces.
- Compare Arsenal's home and away performance.
- Compare Arsenal's performance in 2025/26 with the 2024/25 season.
- Identify the key players through goals, assists, clean sheets, and playing time.
- Compare Arsenal's results against top-six teams and the remaining teams.

## Data Sources

The project uses multiple football data sources:

| Source | Main Usage |
|---|---|
| [Football-Data.co.uk](https://www.football-data.co.uk/) | Premier League match results and match statistics |
| [FBref](https://fbref.com/) | Player performance, goals, assists, and playing time |
| [Understat](https://understat.com/) | Expected goals (xG), expected goals against (xGA), and shot data |
| [Kaggle](https://www.kaggle.com/) | Supplementary and historical datasets, subject to validation |

For detailed information about the collected datasets, their contents, and preparation notes, see:

**[Data Sources Documentation](docs/data_sources.md)**

## Tools & Technologies

- **Microsoft Power BI** – Data visualization and interactive dashboards.
- **Power Query** – Data cleaning and transformation.
- **DAX** – Calculated measures, rankings, and analytical calculations.
- **Google Sheets / Microsoft Excel** – Initial data inspection and preparation.
- **Git & GitHub** – Version control and team collaboration.

## Repository Structure

```text
Arsenal-Data-Visualization/
│
├── data/
│   ├── raw/
│   │   ├── fbref/
│   │   ├── football-data.co.uk/
│   │   ├── understat/
│   │   └── kaggle/
│   │
│   └── processed/
│
├── docs/
│   ├── data_sources.md
│   ├── data_dictionary.md
│   ├── data_cleaning.md
│   └── data_model.md
│
├── Arsenal.pbix
├── README.md
└── Data_Visualization_Project.pdf
```

*Note: The repository structure may be updated as the project develops.*

## Dashboard Structure

The planned Power BI report is organized into the following analytical sections:

1. **Season Overview & Title Race** – Key performance indicators and title race progression.
2. **Attack & Defence** – Goals scored, goals conceded, and comparisons with other teams.
3. **Expected Goals & Set Pieces** – xG, xGA, and goal situations.
4. **Home/Away & Big Games** – Home and away performance and results against top-six teams.
5. **Key Players & Additional Insights** – Player contributions and additional team analysis.

## Team Members

This project is developed collaboratively by a team of five members.

| Member | Contribution |
|---|---|
| Member 1 | To be updated |
| Member 2 | To be updated |
| Member 3 | To be updated |
| Member 4 | To be updated |
| Member 5 | To be updated |

## Project Status

<em>Currently in progress.</em>

The team is working on data collection, inspection, cleaning, data modeling, and dashboard development.

## Deliverables

- Power BI report (`.pbix`).
- Final project report (`.pdf`).
- Data sources and preparation documentation.
- Interactive dashboard with analytical findings.

## Disclaimer

This project is developed for educational purposes as part of a Data Visualization course. All data sources will be documented, and datasets will be inspected and validated before being used in the final analysis.
