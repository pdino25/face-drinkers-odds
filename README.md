# The Face Drinkers League: Title Odds

Playoff and title odds for **The Face Drinkers League**, a 12-team half-PPR fantasy football league, computed with a Monte Carlo simulation of the rest of the season and the playoffs.

**Live site:** https://pdino25.github.io/face-drinkers-odds/

## What it shows

- **Odds:** title, finals, playoff, bye, best-record and most-points chances for every team, plus projected records and seeds.
- **Next week:** win probabilities for each upcoming matchup.
- **Bracket:** the playoff bracket with seeds, scores, win chances and each team's chance to reach every round.
- **Rosters:** every team's lineup, with injury tags from the league site.
- **Update:** paste new results or rosters, add injury adjustments, then download a new `data.js` to commit.

## How the model works

1. Each team's strength is its points per game, shrunk toward the league average to correct for luck (empirical-Bayes shrinkage).
2. Weekly score swing (standard deviation) is measured from the season's scores.
3. The remaining schedule (through week 14) and the playoffs (weeks 15–17) are simulated 25,000 times in the browser, with any injury adjustments added for the weeks they cover.
4. Standings use wins, then total points as the tiebreaker.
5. The playoffs use a fixed bracket (1 plays the 4/5 winner, 2 plays the 3/6 winner). Final playoff scores are used as played; a game in progress keeps its current score plus a projection for the starters still to play (`aLeft`/`bLeft` in `data.js`).

Everything runs client-side in plain JavaScript; there is no build step and no server.

## Updating the data

1. Open the site's **Update** tab.
2. Paste the week's results from the league's Schedule page (and the Rosters page, if rosters changed).
3. Click **Download data.js**, then upload it to this repo with **Add file → Upload files** and commit.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The page: layout, styles, simulation and update tools |
| `data.js` | League data: settings, schedule and scores, rosters, adjustments |
