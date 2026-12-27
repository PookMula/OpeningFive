# Opening Five • GitHub Pages setup

This is an independent NBA first-field-goal research dashboard. Free throws are excluded. The model estimates a single game's opening scorer and evaluates past forecasts. It cannot guarantee wins or weekly returns.

## Upgrade an existing GitHub site

1. Extract the ZIP. Keep the existing repository and URL to preserve browser data. Download a backup of your earlier site before replacing files.
2. On the main branch, put index.html, update.py, history.py, espn.py, prepare.py, deploy_check.py, season.json, names.json and capture.cjs at the repository root. Replace the older versions. You may upload the tests and this README too. Never upload only the ZIP.
3. Under Settings → Pages → Build and deployment, select GitHub Actions. Ensure Actions is enabled. The workflow needs permission to publish Pages and write a dedicated data branch. Use a repository where you permit those operations. Check Actions quotas before enabling the frequent schedule.
4. Replace .github/workflows/pages.yml with the included file. When uploading in a browser, edit that exact path or use Add file → Create new file, type .github/workflows/pages.yml, then paste workflow-copy.txt in full. The text file is an identical visible copy. Keep only one Pages deployment workflow. Commit to main.
5. Open Actions → Opening Five. Inspect the first run and approve the Pages environment if your repository requires it. You can also choose Run workflow on main. The site link appears under Settings → Pages. Open the HTTPS link on your phone. Add it to your home screen in Safari or Chrome.
6. Select Actions → Opening Five → Run workflow on main. The final step opens the published URL in a mobile-sized Chrome window and tests direct ESPN access. Inspect its JSON report and the Data checks screen on your phone. A direct access failure can happen even if the hosted snapshot works. A successful response does not guarantee confirmed starters. Check again during the last ten minutes. Scheduled runs can start late.

## Coverage and corrections

OpeningFive-Coverage.csv lists every checked final from October 20 to December 26, 2026 ET. ESPN provided 466 finals over 68 dates, with 460 eligible for starter modeling. Six have an opening shooter or team scorer outside the starting ten. The November 30 Denver tip was reconciled to the NBA game book. November 23 Spurs at Kings is missing the opening jump in both sources. No tip is credited. The two supplemental book links appear in the CSV. Counts establish agreement with the returned ESPN schedule. They cannot detect a game omitted altogether by the provider.

The optional command `python3 backfill.py 2022-10` saves up to 40 older games per pass. Repeat to resume. Running `python3 backfill.py` without a month processes October through June for 2022–23 through 2025–26, with up to ten passes per month and potentially thousands of requests. Observe provider limits. Review prior-audits/*.json for missing dates, unresolved games, missing tips and pending events. These records stay separate from the model, which already has aggregate priors. Check the monthly manifests against league schedules before replacing any priors. No past injuries or pregame forecasts are reconstructed.

The workflow creates a branch named opening-five-data containing archive.json. Leave this branch intact between upgrades. It stores public game records and automatic forecasts. The workflow never needs your personal access token. If branch protections or organizational policy prevent creation or updates, publishing will stop rather than silently overwriting the record. Prices, manually entered games and browser-only snapshots stay in local storage. The published site and data branch can be public. Check provider terms before redistribution.

## Picks and data quality

The homepage automatically ranks each upcoming game by first made field goal probability. It shows one leading player, the runner-up, the difference in percentage points, the projected opening tip, shot participation, recent scoring, matchup history and relevant absences. The research panel lists both lineup sources and each team's last game in the model. Manual what-if edits do not change these automatic rankings.

- **Model pick** requires both starting fives to be reported, usable injury reports for both teams, fresh checks, matching recent team game dates, identified jumpers, at least eight tracked starts for the leader and a lead of at least one percentage point. These are display heuristics, not validated confidence thresholds. This label does not guarantee the outcome or establish value at any particular price.
- **Provisional** shows the leading estimate and the missing evidence. Checks older than 15 minutes, or three minutes in the final ten minutes, are considered stale. The ESPN schedule audit must be less than 24 hours old. Check times show retrieval, not when the provider last changed its information.
- **Hold** suppresses the pick for reported lineup conflicts, including starters listed out. Unverified schedules produce no picks. Games disappear at their scheduled tip or once listed in progress. No picks are retroactively added for finished games.
- The Results tab grades the first saved forecast, including provisional projections, rather than the final screen refresh. Forecasts are never filled in after tip. Keep the page open for automatic checks. A delayed workflow, sleeping device or missing provider data can delay or prevent updates.

Install all updated files. The background workflow checks the latest completed date for each team and attempts to backfill missing results. A standalone copy without the archive will show provisional estimates.

## Navigation

- **Games** shows only the current Eastern day's scheduled matchups. Game times use the device time zone. Pregame, live and final games are labeled. A missing schedule hides the matchup simulator. Manual edits to starters stay local. Reselect a game to resume automatic lineups.
- **Matchup** shows both starting fives, projected jumpers and a whole-game ranking for each team. Shoot means taking the opening field goal attempt. Make means making that exact attempt. Basket allows earlier misses. Make if taken is a conditional percentage.
- **First possession** shows opening shots, makes and first baskets over 5, 10, 15 and 20 starts. It includes tip-conditioned rates, rest gaps, home and road splits, opponent and exact-lineup samples, changes in team and team opening patterns. Absences and role changes can make small samples misleading.
- **Defense** counts opponent concessions by reported position, scoring method and shot zone. Denominators exclude missing tags. Legacy Jumper tags cannot be treated as exact distances. The NBA feed often gives G/F/C instead of five specific positions. No individual defender or hidden play call is invented. Pick-and-roll, post-up and coach information require explicit tags. Team opening actions are a coaching proxy.
- **Jump balls** separates each player's observed record from the matchup estimate. Both current data and older jump counts inform the baseline. Direct meetings use a 25-jump prior. Unknown tips do not count as losses.
- **Injuries** shows ESPN designations, affected area, report time and availability when provided. Only explicit absences are excluded from estimated fives. The role analysis compares players with starts where all currently absent teammates were missing from the starting five. This is a lineup proxy, not proof of absence from those games. It highlights changes from the last five starters. Status conflicts pause rankings.
- **10,000 sims** simulates through the first made field goal. Repeated runs vary. Each sequence draws the tip winner, possible pre-shot possession change, shooter, shot style when tagged, conversion, turnovers and rebound chances. Follow-up chances use scoring roles and observed putback counts. This separate model can differ from the main ranking. Sparse turnover and offensive rebound samples start at 12% and 25% with 25 pseudo-observations. The 150-step safety cap forces a terminal make. It does not model later game scores.
- **Rankings** compares all eligible players in upcoming games by first basket, opening shot or opening make. Uses automatic lineups and ignores manual scenarios.
- **Performance** tracks yesterday, 7/14/30 days and all settled games. It reports top one, top three, first shooter, calibration bins, Brier score, log loss, player and team performance and a daily three-game record. The original development benchmark remains separate. There is no independent evidence that the new adjustments outperform the original model.
- **Results** lists pregame predictions and the latest 150 actual openings. Record an offered decimal price before tip for a hypothetical one-unit result. The ledger only covers recorded single-player prices. It does not fetch market prices or reproduce book-specific void, promotion, fee or settlement rules.

## What the workflow does

The browser checks automatically when visible, targets ten minutes before each scheduled tip and refreshes about once per minute near tip. A sleeping phone or an open editor can delay visible updates. The background workflow requests checks every five minutes during UTC hours 00–06 and 15–23, hourly otherwise. It normally publishes every quarter hour during active hours, with additional checks during the final ten minutes. Schedules can be delayed or suspended. Disable the workflow in Actions if the run volume is unsuitable.

ESPN supplies games, injury entries and box score starter flags. A RotoWire snapshot supplies projected or explicitly confirmed fives when readable. Missing feeds fall back to prior starters only for a verified matchup. Projected lineups may be wrong. Compare the sources with official pregame announcements.

The importer fetches up to 20 missing completed NBA games per publishing run, starting with recent games. It uses the ESPN daily schedule from October 20, 2026 onward, matched box scores and period-one plays. It skips incomplete games, retries failures and never guesses an unknown outcome. Only games with a full starter sample and eligible scorers enter training. Even a nonstarter scoring first can settle a forecast. Existing imported finals are not automatically revised for later scoring corrections. Retain backups before any manual data repair. The importer is designed for the current season. Review the seed and schedule boundary before using a new season.

The browser and workflow use the same engine. The published archive supersedes the original partial sample by date. Prior seasons since 2022–23 are aggregate counts. The original benchmark remains fixed. The model fits using earlier dates only. The added context weights, absence adjustments and smoothing are experimental. Each listed first-basket probability includes at least that player's opening make probability. Defensive position effects depend on actual tagged history. Rest and coaching figures are descriptive. Important limitations include missing games, inferred team changes, injuries that change after a forecast, and name mismatches.

The first eligible automatic forecast within ten minutes before scheduled tip is saved. A shared workflow record takes precedence over a browser copy. Snapshots use the scheduled time, device or runner clock and pregame status. An unobserved window stays blank. A group of three is captured together before the earliest scheduled game using the three highest individual model leaders from distinct eligible games. Subsequent lineup changes never replace a recorded group. Performance only settles from imported NBA results matched by Eastern game date and away/home teams. Postponements or unusual schedule changes may leave entries pending. Results begin after installation. Repeated simulations do not constitute additional independent observations.

## Verify locally

With Node 22+, Python 3.11+ and lxml installed, run these inside the extracted folder.

```sh
python3 -m pip install 'lxml>=5,<7'
python3 -B test_history.py
python3 -B test_season.py
python3 -B prepare.py
node verify.cjs
python3 -m http.server 8000
```

Open http://localhost:8000 in a browser. The tests use synthetic games, the included history and a mocked page. They do not call live services. verify.cjs checks the shared code, schedule, midnight rollover, tabs, archive lock behavior, date exclusion and 870 matchup simulations. If you change the engine in index.html, keep the same code before the browser startup marker in capture.cjs and retain the server-specific footer.

If data are missing, verify that the correct site is published and the Actions job is running. Check feed.json, archive.json and the time of the last successful deployment. External providers can block automated access or change schemas. The single HTML file works with browser-accessible ESPN feeds and local storage, but the scheduled imports, shared forecast archive and pregame backup require the full deployment.

Sources and implementation references

- https://www.first-touchdown.com/nba/stats
- https://www.espn.com/nba/injuries
- https://www.rotowire.com/basketball/nba-lineups.php
- https://cdn.nba.com/static/json/staticData/scheduleLeagueV2_1.json
- https://github.com/swar/nba_api/tree/master/docs/nba_api/live/endpoints
- https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages

## Supplemental opening records

Derived from the following NBA game books. December 23 attempts through each team’s first field goal were also checked against team logs. Missing or ambiguous records are left for the importer.

- [2026-12-23 · CHA at ORL](https://statsdmz.nba.com/pdfs/20261223/20261223_CHAORL_book.pdf)
- [2026-12-23 · CLE at WAS](https://statsdmz.nba.com/pdfs/20261223/20261223_CLEWAS_book.pdf)
- [2026-12-23 · POR at BOS](https://statsdmz.nba.com/pdfs/20261223/20261223_PORBOS_book.pdf)
- [2026-12-23 · SAS at BKN](https://statsdmz.nba.com/pdfs/20261223/20261223_SASBKN_book.pdf)
- [2026-12-23 · CHI at MIA](https://statsdmz.nba.com/pdfs/20261223/20261223_CHIMIA_book.pdf)
- [2026-12-23 · UTA at NYK](https://statsdmz.nba.com/pdfs/20261223/20261223_UTANYK_book.pdf)
- [2026-12-23 · HOU at PHI](https://statsdmz.nba.com/pdfs/20261223/20261223_HOUPHI_book.pdf)
- [2026-12-23 · TOR at MEM](https://statsdmz.nba.com/pdfs/20261223/20261223_TORMEM_book.pdf)
- [2026-12-23 · MIN at MIL](https://statsdmz.nba.com/pdfs/20261223/20261223_MINMIL_book.pdf)
- [2026-12-23 · OKC at NOP](https://statsdmz.nba.com/pdfs/20261223/20261223_OKCNOP_book.pdf)
- [2026-12-23 · IND at PHX](https://statsdmz.nba.com/pdfs/20261223/20261223_INDPHX_book.pdf)
- [2026-12-23 · DEN at LAL](https://statsdmz.nba.com/pdfs/20261223/20261223_DENLAL_book.pdf)
- [2026-12-23 · DAL at SAC](https://statsdmz.nba.com/pdfs/20261223/20261223_DALSAC_book.pdf)
- [2026-12-23 · GSW at LAC](https://statsdmz.nba.com/pdfs/20261223/20261223_GSWLAC_book.pdf)
- [2026-12-25 · SAS at NYK](https://statsdmz.nba.com/pdfs/20261225/20261225_SASNYK_book.pdf)
- [2026-12-25 · MIA at BOS](https://statsdmz.nba.com/pdfs/20261225/20261225_MIABOS_book.pdf)
- [2026-12-25 · PHI at LAL](https://statsdmz.nba.com/pdfs/20261225/20261225_PHILAL_book.pdf)
- [2026-12-25 · OKC at MIN](https://statsdmz.nba.com/pdfs/20261225/20261225_OKCMIN_book.pdf)
- [2026-12-25 · DEN at GSW](https://statsdmz.nba.com/pdfs/20261225/20261225_DENGSW_book.pdf)
- [2026-12-26 · POR at WAS](https://statsdmz.nba.com/pdfs/20261226/20261226_PORWAS_book.pdf)
