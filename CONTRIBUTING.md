# Contributing

Changes reach the Deep Analytics site through pull requests that a league
commissioner reviews. Start with [WIZARDS.md](WIZARDS.md) (the analyses) and
[DATA.md](DATA.md) (the data).

## Run it on your machine

You need Python 3.12 (3.11+ works) and git.

```bash
git clone https://github.com/<you>/BeerLeagueStats.git     # your fork
cd BeerLeagueStats
python -m venv .venv
.venv\Scripts\activate          # Windows; on macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

**The data:** the newest public snapshot is in `data/` as
`beerleague_backup_<date>.db`; the nightly sync keeps it current. To refresh
your copy, pull from the main repo:

```bash
git remote add upstream https://github.com/Vermillion94/BeerLeagueStats.git
git pull upstream master
```

**Build and view the site:**

```bash
python build_site.py                   # runs every analysis → docs/data/*.json
python -m http.server 8000 -d docs     # then open http://localhost:8000
```

**Or explore interactively:** `streamlit run streamlit_app.py`, or load a
season in a notebook:

```python
from app.league import latest_db, Season
S = Season(latest_db(), "8")          # season id; see the `season` table
S.ps.head()                           # one row per player per game, tidy
```

## Sending a change

1. Make a branch in your fork: `git checkout -b my-analysis`.
2. Keep analysis logic in `app/` as **pure functions** (DataFrame in, data out, no Streamlit). Add any output the site needs in `build_site.py` and show it in `docs/app.js`.
3. **Don't commit** `data/*.db` or `docs/data/*.json`: the nightly sync regenerates them, and committing them causes conflicts.
4. Run `python build_site.py` and check the page before you open the PR.
5. Open a pull request against `master`. Say what question it answers, how you checked the result, and include a screenshot if the page changes.

A commissioner reviews every PR. Once it's merged, the next nightly build puts
it live.

## Ground rules

- **Use the website's rules.** Standings, tiebreakers and dropped teams are already implemented in `app/league.py`; reuse it so the numbers match the league site.
- **Judge models on data they haven't seen.** Walk-forward: predict week N from weeks before N. `app/report_card.py` and `insights.series_forecasts` show the pattern.
- **Small samples.** A season is ~100–300 games. Show sample sizes, and prefer "we can't tell yet" to a confident wrong number.
- **Be kind about players.** The data is public, but analyses are about the game, not about singling people out.
