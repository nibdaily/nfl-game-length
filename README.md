# NFL game length, 2025–2026: 465 games timed

Data behind the NibDaily study **[NFL Game Length Study 2026: 465 Games Timed, Team by Team](https://nibdaily.com/nfl-game-length-study/)**.

How long does an NFL game really take on the clock on the wall? We timed every game from the opening kickoff to the snap of the last play, using the time-of-day stamp on each play in [nflverse](https://github.com/nflverse/nflverse-data) play-by-play data.

## Key findings (regular season, 449 games)

| Measure | Result |
|---|---|
| Median game | 3:02 |
| Average game | 3:04 |
| Overtime games (median) | 3:28 |
| 2026 vs 2025, Weeks 1–13 (average) | 3:06 vs 3:03 |
| Thursday night / Monday night (median) | 3:06 / 2:59 |
| 30 or fewer total points / 61+ points (median) | 2:56 / 3:10 |
| Quarters, median real minutes (Q1 / Q2 / halftime / Q3 / Q4) | 38 / 47 / 14 / 39 / 44 |

## Files

| File | Rows | What it is |
|---|---|---|
| `data/nfl_game_length_2025_2026.csv` | 465 | One row per game: 2025 regular season (272), 2025 playoffs (13), 2026 regular season Weeks 1–13 (180) |
| `data/nfl_team_median_game_length.csv` | 32 | Median and mean length of each team's regular-season games |
| `notebooks/nfl-game-length-starter.ipynb` | – | Starter analysis that reproduces the numbers above |

### Columns: `nfl_game_length_2025_2026.csv`

| Column | Description |
|---|---|
| `game_id` | nflverse game ID: season_week_AWAY_HOME |
| `season` | 2025 or 2026 |
| `season_type` | REG = regular season, POST = playoffs |
| `week` | Week number; playoff weeks continue the count (19–22) |
| `game_date` | Game date (YYYY-MM-DD) |
| `home_team`, `away_team` | nflverse team abbreviations (LA = Rams, LAC = Chargers) |
| `roof` | outdoors, dome, closed or open (retractable), per nflverse |
| `divisional_game` | True if both teams are in the same division |
| `kickoff_local_hour` | Kickoff hour from nflverse `start_time`. **This is U.S. Eastern Time, not stadium-local time.** |
| `weekday` | Day of the week |
| `time_slot` | NibDaily grouping by weekday and Eastern kickoff hour |
| `game_minutes` | Wall-clock minutes from the first play to the snap of the last play (commercials, reviews and halftime included) |
| `overtime` | True if the game went to overtime |
| `plays` | Number of play records in the game |
| `total_points` | Combined final score |
| `q1_minutes` | First play of Q1 to first play of Q2 |
| `q2_minutes` | First play of Q2 to last play of Q2 |
| `halftime_minutes` | Last play of Q2 to first play of Q3 |
| `q3_minutes` | First play of Q3 to first play of Q4 |
| `q4_minutes` | First play of Q4 to last play of Q4. **Overtime is not included** (it is in `game_minutes`). |
| `excluded_long_stoppage` | True for 3 games with a gap of more than 1 hour between two plays; left out of averages |

## Method and limits

- **Source:** nflverse play-by-play files for 2025 and 2026, pulled 5 December 2026.
- **Measured:** real (wall-clock) time from the opening kickoff to the snap of the last play. Pregame and postgame shows are not included; the true final whistle comes a few seconds after the last snap.
- **Long stoppages:** three games had a gap of more than one hour between two plays (Panthers at Jaguars and Cowboys at Eagles, Week 1 2025; Browns at Buccaneers, Week 2 2026). They are kept in the file but flagged and left out of averages.
- **Limits:** time stamps belong to play records, so a game's start and end can be off by a few seconds. Single-team medians rest on 27–29 games and should be read as rough.
- **Updates:** we plan to refresh the data after the 2026 regular season.

## License and credit

Data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), built on nflverse data (CC BY 4.0).
Please credit **"NibDaily analysis of nflverse data"** and link to https://nibdaily.com/nfl-game-length-study/ .

**DOI:** [10.5281/zenodo.25286816](https://doi.org/10.5281/zenodo.25286816) (archived on Zenodo)

Also on Kaggle: https://www.kaggle.com/datasets/nibdaily/nfl-game-length-2025-2026-465-games-timed

Questions or a custom cut of the data: nibdaily@gmail.com
