# Draw luck in the FA Cup and EFL Cup

Which English clubs have had the kindest and harshest cup draws since 2010?

**Draw luck** is how much the actual opponent and home/away venue changed a club's chance of advancing, compared with the average opponent left in that round's draw. It is measured in percentage points of advancing chance. It is a ledger of the draw, not a skill ranking.

The repo also scores live draws: the FA Cup Round 3 draw (Dec 7, 2026) and the EFL Cup semi-final draw (Dec 17, 2026).

## Results

![Average draw luck leaderboard](leaderboard.png)

![FA Cup Round 3 draw](fa_cup_r3_schedule.png)

![EFL Cup semi-finals](efl_cup_semis_schedule.png)

## Run order

1. `Model.ipynb` fits the chance-of-advancing model and writes the luck CSVs (`luck_premier_league.csv`, `luck_all_england.csv`, `luck_fa_cup_r3.csv`, `luck_league_cup_semis.csv`, `luck_by_draw.csv`).
2. `Visualizations.ipynb` downloads the club crests and draws the leaderboard and the two schedule graphics.

Before running, set `FOLDER` in the first cell of both notebooks to your project folder (the one holding the data CSVs: Cup_Results.csv, League_Results_Rankings.csv, Club_Logos_Colours.csv). 
The visualisation notebook also sets a `User-Agent` for Wikimedia downloads: put your own contact email there, because Wikimedia blocks anonymous or fake agents.

```
pip install -r requirements.txt
```

## Data

Results and team-strength ratings come from Sean Elvidge's England football results database:
<https://github.com/seanelvidge/England-football-results>

Files used:

| File | Used for |
|---|---|
| `Cup_Results.csv` | FA Cup and League Cup ties, replays and penalties |
| `League_Results_Rankings.csv` | chronological team-strength ratings (`HomeRank_after`, `AwayRank_after`) and each club's division |
| `Club_Logos_Colours.csv` | crest URLs |

**The CSVs in this repo are a snapshot, not the latest data.** They were downloaded on 2026-12-22 (league results to 2026-12-21). Sean Elvidge's repo is updated nightly and always has the most up-to-date copies: <https://github.com/seanelvidge/England-football-results>. Keeping the snapshot reproduces the published numbers exactly.

To refresh, download the same three files from his repo into your project folder and re-run `Model.ipynb`, then the visualisation notebook. With newer data:

- Historical luck values can shift slightly, because the ratings and results change.
- The "chance to advance now" figures update with the latest ratings. Set `NOW` in the last cell of `Model.ipynb` to your download date.
- The live-draw cell only knows the draws typed into it (FA Cup Round 3 and the EFL Cup semi-finals). Edit the fixtures, dates and `SLOT_TEAM` there for later rounds.

## Method in brief

- **Draws counted:** open draws only, since July 2010. These are FA Cup rounds 1 to the semi-finals, League Cup round 3 to 2023/24, and League Cup round 4 to the semi-finals. League Cup rounds 1 and 2 are regional. Round 3 has been seeded since 2024/25.
- **Chance to advance:** a logistic model, `P(home advances) = sigmoid(b0 + b1 x (home rating - away rating) / 100)`, fitted on past cup ties. Semi-finals are neutral or two-legged, so there is no home edge. Replays and penalties decide drawn ties.
- **Non-league clubs** have no league rating. They get the League Two average rating plus a shift fitted from ties with one unrated side.
- **Luck** = P(advance vs actual opponent and venue) minus the average P(advance) against every other club left in the pool.
- **Leaderboards:** Premier League panels need at least 15 draws while in the Premier League. All-England panels need at least 30 draws (tiers 1 to 4).

## Attribution and licences

- **Code:** the notebooks in this repo are released under the [MIT licence](LICENSE). That licence covers the code only, not the data or the crests below.
- **Data:** English Football League Data, compiled and maintained by Sean Elvidge. Source: <https://github.com/seanelvidge/England-football-results>. Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The luck figures here are derived from that data, with changes: filtered to open cup draws, joined to ratings, and modelled.
- **Club crests:** the images are downloaded from Wikimedia at run time and are not stored in this repo. Club badges are trademarks of their clubs and carry their own usage terms.
  - **Newcastle United:** the Wikimedia link for its crest in `Club_Logos_Colours.csv` returns a 404, so the downloader reports `newcastle utd` as missing. Save a Newcastle crest PNG yourself as `logo_cache/newcastle_utd.png` (the author used one from <https://football-logos.cc/england/newcastle/>; check that site's terms) and the charts will pick it up. Without it, Newcastle just appears without a crest.
- The data source asks to be told about uses of the data.
