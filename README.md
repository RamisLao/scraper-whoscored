# WhoScored Scraper

A Python web scraper that builds a dataset of football player statistics from [whoscored.com](https://www.whoscored.com): how players attack, defend and pass, and what their strengths and weaknesses are.

## Context

I built this in 2018 for **Marakana Sports**, a San Francisco startup I co-founded and worked at as CTO. Our goal was to make soccer scouting easier, and to help discover talent in remote places that often don't get these opportunities.

The first step was data-driven research into which traits make a player more likely to have a successful career. This scraper collected performance data for that research, alongside the player profiles from my [Transfermarkt scraper](https://github.com/RamisLao/data_scraper_transfermarkt). With what we learned, we built **Combine.ai**, a mobile app where players measured their skills with computer vision and mini-games, competed in a global ranking, and got noticed by scouts. You can read more about it in [my portfolio](https://ramislao.craftedmayhem.studio/).

The scraper went through **470 leagues and cups, about 690 teams and 18,650 players**, and the final dataset has **about 17,900 players**, in [`whoscored_data.csv`](whoscored_data.csv).

> ⚠️ This is a 2018 project. WhoScored has changed its pages since then, so the scraper will most likely not work as is. It's here as a record of the work, not as a maintained tool.

## What it collects

One row per player, with 31 columns:

| Group | Columns |
|---|---|
| Summary | Goals, assists, yellow and red cards (all per 90 minutes), shots per game, pass success %, rating |
| Defensive | Tackles, interceptions, fouls, offsides won, clearances, times dribbled past, blocks |
| Offensive | Dribbles, times fouled, offsides, times dispossessed |
| Passing | Key passes, average passes, crosses, long balls, through balls |
| Shot zones | Shots from outside the box, the six-yard box and the penalty area |
| Profile | Playing positions (with apps, goals, assists and rating for each), strengths, weaknesses, style of play |

Goals, assists and cards are turned into **per-90-minute** values, so players with different playing time can be compared. Any value the page doesn't have is saved as `Undefined`.

A second script, [`get_players_historical_data.py`](get_players_historical_data.py), collects the same statistics **season by season**, with the team and tournament for each season.

## How it works

WhoScored builds its pages with JavaScript, so the scraper drives a real browser with **Selenium**. It clicks through each player's statistics tabs (summary, defensive, offensive, passing, detailed) and waits for each table to load before reading it with Beautiful Soup.

It goes down the site one level at a time, and each step saves its results to a file for the next step:

| Step | Script | Output |
|---|---|---|
| 1 | [`get_tiers_urls.py`](get_tiers_urls.py) | every league and cup, in `tiers_urls/` |
| 2 | [`get_teams_urls.py`](get_teams_urls.py) | every team in those leagues, in `teams_urls/` |
| 3 | [`get_players_urls.py`](get_players_urls.py) | every player in those teams, grouped by team, in `players_urls/` |
| 4 | [`get_players_data.py`](get_players_data.py) | the player statistics, in `players_data/` |

Shared code is in [`helper_functions.py`](helper_functions.py) (file reading and writing, text cleanup) and [`selenium_func.py`](selenium_func.py) (starting and stopping the browser).

The scraper is built to survive failures over a long run:

- Every step can **restart from a given team and player index**, so a stopped run picks up where it left off.
- Each page gets **several attempts**, and every success and failure is written to a log with its index.
- Requests are **spaced out by 1–5 seconds**, to keep the load on the site low.
- After the main run, `get_pending_players()` finds the players whose data came back incomplete, so they can be scraped again. `join_datasets()` merges all the passes, and `to_csv()` writes the final CSV.

## Running it

The scraper runs on **Python 2.7**, with `selenium`, `beautifulsoup4`, `lxml` and `unidecode`.

1. Download the [ChromeDriver](https://chromedriver.chromium.org/downloads) that matches your Chrome version. Set its path in `PATH_TO_DRIVER` and your browser's path in `PATH_TO_BROWSER`, both in `selenium_func.py`. (The `chromedriver` in this repo is a 2018 macOS build.)
2. Run `python get_tiers_urls.py`. When the browser opens, you have 10 seconds to click **All Leagues & Cups** and select **All**, so the page lists every league.
3. Run `python get_teams_urls.py`, then `python get_players_urls.py`.
4. Run `python get_players_data.py`. The bottom of the script has a call for each stage (scrape, find pending players, join, export to CSV): uncomment the one you need.

## Built with

Python · Selenium · Beautiful Soup · lxml · Unidecode
