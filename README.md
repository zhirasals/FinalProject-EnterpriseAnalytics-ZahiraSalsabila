# Where Should Washington Add Public EV Chargers?
UAS Enterprise Analytics (ISYS6933003)
Name: Zahira Salsabila Khairunnisa | NIM: 2802496312 | Class: LA18

## Summary
Washington went from 21,794 registered EVs in January 2017 to 295,527 in October 2026, but money for public charging is limited. Looking at it from the side of the WA Department of Commerce (WAEVCP grant program), I forecast the number of EVs in each county for October 2027 and recommend how 754 new public charging ports should be split across the 39 counties.

## Key questions
- KQ1 (descriptive): How much has EV adoption grown from 2017 to 2026, and which counties, types and makes are behind it?
- KQ2 (descriptive): Which counties have the most EVs per public charging port?
- KQ3 (predictive): How many EVs will each county have in October 2027?
- KQ4 (prescriptive): How should 754 new public ports be split across counties?

## Dashboard
https://app.powerbi.com/view?r=eyJrIjoiZGJiYTIyN2YtMjA3ZS00ZjE0LTg4YjctMjI3YzhmMzM4OGNlIiwidCI6IjM0ODViOTYzLTgyYmEtNGE2Zi04MTBmLWI1Y2MyMjZmZjg5OCIsImMiOjEwfQ%3D%3D

## Data sources
| Data | Source | License |
|---|---|---|
| Electric Vehicle Population Data | https://data.wa.gov/d/f6w7-q2d2 | Open Database License (ODbL) 1.0 |
| EV Population Size History By County | https://data.wa.gov/d/3d5d-sdqb | Open Database License (ODbL) 1.0 |
| Alternative Fuel Stations (EV, public, WA) | https://afdc.energy.gov/data_download | Free to use for any purpose, provided as is |

## What's in this repo
- `report/Report_2802496312_ZahiraSalsabilaK.pdf`: final report
- `notebook/Project_Analysis_2802496312_Zahira_Salsabila.ipynb`: the full analysis
- `dashboard/`: Power BI file and screenshots
- `pipeline/data_pipeline.png`: pipeline diagram
- `data/raw/`: original data (D1 is gzipped); `data/processed/`: cleaned data for the dashboard
- `requirements.txt`: library versions

## How to run
Open `notebook/Project_Analysis_2802496312_Zahira_Salsabila.ipynb` in Google Colab, change `REPO_URL` in the first code cell to this repo, then Runtime > Run all (takes about 2 to 5 minutes). To run it locally: `pip install -r requirements.txt`, open the notebook from the `notebook/` folder and run all cells. The SQLite database is created again on every run.

## Use of AI
I used Claude (Anthropic) to help me find the dataset, plan the analysis, get step-by-step code, and draft the report. I ran and checked every cell myself on my own data. More details are in the appendix of the report.
