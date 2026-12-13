# Data Wizards guide

Welcome. This repo is the **Deep Analytics** site
(<https://vermillion94.github.io/BeerLeagueStats/>): every number on it is
computed here, from the league's public data, and you can change any of it.

- **[DATA.md](DATA.md)**: what's in the data and how the tables connect.
- **[CONTRIBUTING.md](CONTRIBUTING.md)**: run it on your machine and send a change.
- **This file**: every analysis, what it measures, how, and where the code is.

What's not here: the **rating formula** (how player prices are set) lives on the
league website and isn't shared. Published ratings are in the data
(`user.salary`, `season_team.playerSalaries`), so you're welcome to study them.
The plain-language version is the website's ratings guide.

## How the site is built

```
website  ──nightly──▶  data/beerleague_backup_<date>.db   (public export, SQLite)
                              │
                     build_site.py   runs every analysis once
                              │
                     docs/data/index.json + season_<id>.json
                              │
                     docs/index.html + app.js   (GitHub Pages, static)
```

`.github/workflows/sync-db.yml` downloads the export, runs `build_site.py` and
commits the JSON every night. The page is plain HTML/JS reading that JSON: no
server. `streamlit_app.py` is the older interactive dashboard over the same
`app/` code (`streamlit run streamlit_app.py`).

| File | What it is |
|---|---|
| `app/data_loader.py` | All SQL. Every function returns a DataFrame; no logic. |
| `app/league.py` | `Season`: one season loaded once, with the website's own standings rules. Start here. |
| `app/elo.py` | Glicko-2 team ladder and win probabilities. |
| `app/report_card.py` | How well the ladder predicted games it hadn't seen. |
| `app/insights.py` | Ladder snapshots, model vs. crowd forecasts, calibration, storylines, draft and side stats, lead conversion. |
| `app/playoff.py` | Monte Carlo playoff odds, what-if pins, series leverage. |
| `app/impact_factor.py` | Impact Factor (Player of the Week) and the value board. |
| `app/labs.py` | The stats lab: cause vs. coincidence. |
| `app/extras.py` | Title odds, win conditions, team styles, champion extras, awards, items. |
| `app/config.py` | Thresholds and display limits, all in one place. |
| `build_site.py` | Runs the analyses and writes the site's JSON. |
| `app/charts.py`, `viz.py`, `styling.py`, `theme.py` | Charts and styling for the Streamlit dashboard. |

---

## Standings and seeding — `app/league.py`

**What:** the season table, exactly as the league website computes it.

**How:**
- Only **regular-season series** count. Out-of-group exhibitions (`series.isOog`), playoff series and unfilled seed slots never do.
- **Dropped teams:** a *void* drop erases every series against them; a *forfeit* drop gives every opponent a series win with no games.
- **Tiebreakers:** series wins → game wins → head-to-head series wins inside the tied group → team name (only as a last resort, so the order is stable).
- **Two-group seasons** seed the playoffs cross-group: each group sends its top half, interleaved A1, B1, A2, B2…; the group whose winner has the better record takes the odd seeds.
- **KDA** is always (ΣK + ΣA) / ΣD on totals.
- A player's team in a game comes from the game result, not today's roster, so subs and players in two leagues land on the right team.

**Code:** `Season`, `order_teams`, `player_table`, `champion_table`, `team_table`.

## Team ladder (Glicko-2) — `app/elo.py`

**What:** a chess-style rating for every team, updated after every game, plus
the win probability of any matchup.

**How:**
- **Starting point:** each team's salary total, scaled linearly onto 1100–1300 (cheapest to most expensive roster), with rating deviation (RD) 200. Without salaries: 1200 and RD 300.
- **Each game** is a standard Glicko-2 update (τ = 0.5, starting volatility 0.06). Beating a higher-rated team gains more; losing to a lower-rated one costs more. Games are processed once, in order (week, series, game).
- **Win probability** is the Glicko expectation, made less confident when either RD is high, then **shrunk halfway toward 50%** (`PROB_SHRINK = 0.5`). A walk-forward backtest on seasons 5–6 found raw Glicko odds about twice too extreme for a league this size; shrinking makes "62%" mean 62%. The ladder ratings themselves aren't shrunk.
- **Series odds** from per-game probability p: Bo3 = p²(3 − 2p), Bo5 = p³(10 − 15p + 6p²). A Bo2 can draw, so it reports 2-0 / 1-1 / 0-2 instead.
- Pre-season games (NULL week) are left out.

**Code:** `compute_elo_through_week`, `win_probability`, `series_win_probability`, `bo2_outcome_probs`, `salary_seeding`.

**Open questions:** Is 0.5 still the right shrink with more seasons of data?
Should the salary seed fade, or is one pass enough?

## Model report card — `app/report_card.py`

**What:** keeps the ladder honest. For every completed game, what did it
predict *before* the game, and what happened?

**How:** walk-forward. The prediction for a week-N game uses ratings through
week N − 1 (salary seeds for week 1), so it never sees the result it's judged
on. Reports hit rate, **Brier score** (mean squared error of the probability;
0.25 is a coin flip, lower is better), results by week and the biggest upsets.

**Code:** `build_report_card`.

## Forecasts: model vs. crowd — `app/insights.py`

**What:** pre-series odds for every series, next to the Crystal Ball crowd
(the share of players who picked each side), and how each did.

**How:**
- `series_forecasts`: model odds from games in earlier weeks only, joined with `series_prediction` picks.
- `forecast_scorecard`: on the same series, who called more winners.
- `calibration`: when a side was given X%, how often it actually won. A well-calibrated forecaster's 70% favourites win about 70% of the time.

## Playoff odds and what-ifs — `app/playoff.py`

**What:** each team's chance of making the playoffs and of each seed, the
"what if X beats Y" pins on the site, and which remaining series matter most.

**How:**
- Monte Carlo over the unplayed regular-season series. Each series is rolled to an **exact score** (2-0, 2-1, …) from the calibrated per-game probability, because game wins are the first tiebreaker.
- Each simulated season is ranked with the website's standings rules (above), including drops, exhibitions and cross-group seeding.
- `seed_probabilities`: P(seed = k), make/miss, average seed and wins.
- `apply_scenarios`: the subset of simulations where your pinned results happened (the site's what-if picker).
- `leverage`: for each remaining series, P(make playoffs | team 1 wins) − P(make | team 2 wins). The biggest swings are the games that matter.

## Title odds — `app/extras.py`

**What:** each team's chance to reach each round and win it all.

**How:** rolls the real bracket the website generated (labels like `WB-R2-M3`;
the winner of round r match m goes to round r+1 match ⌈m/2⌉), or a standard
seeded bracket if none exists yet. Series already played keep their real
winner; the rest use the ladder's calibrated odds.

**Code:** `real_bracket`, `seeded_bracket`, `title_odds`.

## Impact Factor (Player of the Week) — `app/impact_factor.py`

**What:** one 0–100 score per player per game, for Player of the Week and the
value board.

**How:**
1. **Metrics per game.** KDA (capped at 15); kill participation; team damage share; vision/min; CS/min; solo kills; multi-kill bonus (triple 0.5, quadra 0.8, penta 1.0); **playmaking** = CC seconds/min ÷ 5 + 0.3 × outnumbered kills + 2 × epic steals; **objective damage/min**; **support value** = (shields + heals on teammates)/min + 50 × saves.
2. **Percentile within role.** A support's CC is ranked against supports, a mid's damage against mids. (The old whole-pool scaling gave supports zero Player of the Week wins in 19 weeks.)
3. **Weighted sum:** kill participation 0.24, KDA 0.16, damage share 0.14, playmaking 0.12, objective damage 0.08, support value 0.08, vision 0.07, solo kills 0.05, CS 0.03, multi-kills 0.03.
4. **Win bonus:** × 1.15 if the team won.
5. **Rescaled** to 0–100 across the pool.

**Player of the Week** averages a player's games that week (so a 2-0 and a 2-1
compare fairly). The **value board** averages over the season and divides by
the player's rating: high = doing more than the price tag says.

**Code:** `WEIGHTS`, `compute_impact_factors`, `player_of_the_week`, `season_value_board`.

**Open questions:** the weights are judgement calls; do they predict wins? Is
the win bonus fair to good players on losing teams?

## The stats lab — `app/labs.py`

Analyses that try to separate cause from "the team that was already winning
also did this". Gold leads use team gold at 15:00 (from `player_stats.gold15`).

- **`gold_curve`: how much is a 15-minute gold lead worth?** Fits P(win) = sigmoid(k × lead in thousands) with no intercept, so an even game is a coin flip by construction (Newton's method). Reports the win chance at +1k and +3k, and the lead needed for 75% (ln 3 / k) and 90% (ln 9 / k).
- **`even_games`: do objectives win games, or do winning teams take objectives?** Compares win rates after first blood, first tower, more dragons/barons/heralds/kills across all games and across only games within 1,500 gold at 15:00.
- **`lane_leads`: which lane's lead matters most?** The same fit per lane, on games where that lane was ahead at 15.
- **`damage_mix`: does a physical/magic split matter?** Win rate by the team's share of physical damage, in five bands.
- **`counterpicks`: does picking after your lane opponent help?** Pairs each player with their lane opponent and uses site-draft pick order. For the player who picked second: win rate, average gold lead at 15, and how often they were ahead at 15, overall and by lane. Also lists the most-used blind picks, the safest and riskiest blind picks (by lead at 15), and the best counterpicks.

## Win conditions, team styles, champions, awards, items — `app/extras.py`

- **`win_conditions`**: what wins games in this league: dragons, barons, heralds, early leads.
- **`team_styles`**: one card per team, how they win, in tags and numbers.
- **`champion_extras`**: champions never picked, explorer picks, duos, lane matchups.
- **`fun_awards`**: season superlatives and single-game records.
- **`item_table`**: completed-item pick and win rates.

## Storylines, draft and side stats, lead conversion — `app/insights.py`

- **`storylines`**: the few things worth saying about a week (upsets, streaks, Player of the Week…), most interesting first. Weights are in `app/config.py` (`STORY_WEIGHT_*`).
- **`draft_summary` and `side_by_week`**: blue vs. red win rate and first-pick facts from the site draft (blue side picks first).
- **`lead_conversion`**: win rate by team gold lead at 15:00, in buckets.

---

## Ideas to start with

- Does the Impact Factor predict wins better than KDA alone? Fit the weights instead of choosing them.
- Is the playoff simulator calibrated? Re-run past seasons from mid-season and compare.
- Does a team's ladder rating predict next season better than its salary?
- Champion pools: does a wider pool win more, especially in fearless series?

Questions about any of this: ask in the Data Wizards channel on Discord.
