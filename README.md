# Football Data Web Scraper

A simple Python project that scrapes historical football match data from [football-data.co.uk](https://www.football-data.co.uk/) using `requests` and `pandas`.

## Overview

This notebook demonstrates a basic web scraping workflow:

1. Dynamically build URLs for CSV files hosted on football-data.co.uk
2. Check each URL's HTTP status before attempting to read it
3. Load successful responses into `pandas` DataFrames
4. Store all DataFrames in a list for further analysis

## Data Source

Match data is pulled from CSV files following this URL pattern:

```
https://www.football-data.co.uk/mmz4281/{season}/{league_code}.csv
```

For example, the English Premier League (`E0`) for the 2025–26 season:
```
https://www.football-data.co.uk/mmz4281/2526/E0.csv
```

### Leagues Covered

| Code | League |
|------|--------|
| E0   | English Premier League |
| E1   | English Championship |
| E2   | English League One |
| E3   | English League Two |

Each CSV includes match results, half-time/full-time scores, and extensive betting odds data (over 130 columns).

## Requirements

```
pandas
requests
```

Install with:
```bash
pip install pandas requests
```

## Usage

Open `web_scraping.ipynb` in Jupyter and run all cells. The notebook will:

1. Loop through league codes `E0`–`E3`
2. Check that each URL returns a `200` status code
3. Read successful URLs directly into a DataFrame via `pd.read_csv()`
4. Store all DataFrames in the `data_frames` list

```python
data_frames[0].head()  # Preview the Premier League data
```

## Extending to Multiple Seasons

The notebook includes an example of how to loop over multiple seasons (2015–2026) by adjusting the season string used in the URL:

```python
for season in range(15, 27):  # 2027 exclusive
    df = pd.read_csv(base_url + str(season) + str(season + 1) + delimeter + league_code + extension)
```

## License

This project is for educational purposes. Data is sourced from [football-data.co.uk](https://www.football-data.co.uk/); please review their terms of use before redistributing the data.
