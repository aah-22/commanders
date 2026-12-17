# commanders — build guide

*Started 2026-09-25. This is the source of truth for architecture and phases; CLAUDE.md points here. It follows the
structure of draft-engine's build guide so the two portfolio projects read the same way.*

## §0 What you are building

A public, read-only Washington Commanders front-office dashboard. Nightly nflverse ingest → Postgres → FastAPI →
Angular, with MLflow-tracked models that grade acquisitions and rank targets. **No betting or odds content.**

A public, read-only Commanders front office dashboard: nightly nflverse ingest → Postgres → FastAPI → Angular, with
MLflow-tracked models that grade acquisitions and rank targets. DevSecOps is a first-class deliverable (every CI gate
from draft-engine plus SBOM, CodeQL, secret scanning, Dependabot, signed images).

### Architecture

```
nflverse (nflreadpy)                           Coolify Compose resource `commanders` on the Droplet
 pbp · participation · player stats · snaps     ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
 rosters · draft picks · contracts (OTC)   ──►  │ ingest (cron)│─►│ Postgres 16  │◄─│ api (FastAPI)│◄─ tunnel ◄─ commanders.caabi.dev
 schedules · teams · pfr adv stats · NGS        │ + models     │  │ read-only    │  │ read-only    │            │
        │                                       └──────┬───────┘  │ api user     │  └──────────────┘   web (nginx-unprivileged,
        └── MLflow (mlflow.caabi.dev): dataset lineage,│ models,   └──────────────┘                     Angular build) ◄─┘
            metrics, registry aliases `champion`       └── model_outputs table
```


## §1 Decisions

| Decision | Choice | Why |
|---|---|---|
| Repo | new `aah-22/commanders` | own CI, Sonar project and Coolify resource; keeps draft-engine's CI fast |
| Frontend | Angular 22 standalone + signals (OnPush everywhere), ngx-echarts on `echarts/core` | the caabi.dev site is Angular; canvas charts handle play-level series |
| Backend | FastAPI + Postgres 16, GET-only, read-only DB role | mirrors draft-engine; least privilege on the public path |
| Data | nflverse via `nflreadpy` (pbp, participation ≤ 2025, FTN charting ≥ 2022, player/team stats, snaps, rosters, depth charts, injuries, contracts, draft picks, trades, PFR adv stats, NGS) | free, versioned, well-keyed; `load_pbp` ≈ 50k plays × 372 cols per season; FTN carries the pre-snap picture participation no longer does |
| Odds | none | not a betting site: `vegas_wp`, spread, total and moneyline columns are never mirrored |
| Models | `production-projection`, `acquisition-value`, `position-impact` in MLflow, alias `champion`, gate = beats champion and a naive baseline | the GM lens needs a projection, a cost model and a need weighting |
| Access | public, no Cloudflare Access | portfolio piece; abuse handled by edge cache + rate limits |
| Deploy | one Python image (API + scheduled jobs) + nginx web + Postgres, Coolify Compose, tunnel ingress | same operational shape as fantasy.caabi.dev |

## §2 Phases and definitions of done

0. **Scaffold + CI** — repo, Angular hello page with palette, FastAPI `/health`, compose, ci.yml with all quality
   jobs green, Sonar project, Dependabot. DoD: CI green on main, `docker compose up` serves the page locally.
1. **Ingest + schema** — alembic migrations, backfill 2016–2026, nightly job, lineage in MLflow. DoD: row counts per
   table logged; `SELECT count(*) FROM nfl.plays WHERE season=2026` matches nflverse.
2. **Season dashboard** (built) — `gm.team_game_summary` + `gm.standings`, `/api/v1/season/{season}/summary|league|games`,
   the dashboard page (record strip, EPA trend vs league, league scatter, down × distance heatmap, games table).
   DoD: every team-game's nflverse-convention passing/rushing EPA matches `nfl.team_game_stats` within 0.01
   (`tests/test_derive.py`, and `REAL_PBP_DB=… pytest tests/test_derive.py` against a real ingest); warm
   `/summary` under 50 ms; the page renders 2026 through the latest complete week with league ranks.
3. **Drive & play explorer** — `/api/v1/games/*`, the explorer page with filters. DoD: any 2026 WAS game browsable.
   Built: drive points reconcile to the final score on every 2026 game (checked on 2026_01_WAS_PHI: 24 drives, 22–24).
4. **GM views + models** — contracts/draft/rosters, `acquisitions`, `positional_need`, three MLflow models with
   promotion gate, report cards + target board pages. DoD: every 2025–26 arrival has a card; targets list has cost,
   age, projection and the run_id behind it. Built: `gm.player_season_production`, `gm.acquisitions`,
   `gm.positional_need`, `ml.model_outputs` (migration `0005`), `models/` (train / score / evaluate), `/v1/gm/*`,
   `/v1/models`, the Acquisitions, Targets and About pages.
5. **Hardening + deploy** — Trivy/SBOM/cosign/CodeQL/gitleaks in CI, rate limiting, headers, Coolify resource,
   tunnel, DEPLOY.md, caabi.dev link. DoD: public URL up, all CI gates enforced, runbook written.


## §3 MLflow access
`api/mlflow_auth.py` (copied from draft-engine) adds the Cloudflare Access service-token headers to every MLflow
request when `CF_ACCESS_CLIENT_ID` / `CF_ACCESS_CLIENT_SECRET` are set; on the Droplet the jobs use the internal
`http://<ip>:5000` route with both empty. Experiment `commanders`; runs are told apart by their `stage` tag.

## §4 Scaffold (phase 0, done)
`pyproject.toml` (extras `pipeline`, `models`, `dev`; ruff `E,F,I,B,UP,S`, line length 120), `api/` with `/health`,
`/ready`, `/v1/meta/freshness` (cached, `Cache-Control`), slowapi limiter keyed on `CF-Connecting-IP`, CORS
`GET/HEAD` only; `db/schema.py` + Alembic (`0001_phase0`: `ops.pipeline_runs`, `nfl.games`); `web/` Angular
workspace with the palette, lazy routes (`/season`, `/explorer/:gameId`, `/gm/acquisitions`, `/gm/targets`,
`/players/:id`), `ApiService`, `FreshnessBanner`, `StatTile`, ECharts theme; nginx config with security headers;
Dockerfiles; `docker-compose.yml`; `db/init/01_roles.sql` (SELECT-only `commanders_ro`); CI (`quality-python`,
`quality-web`, `config-scan`, `gitleaks`, `sonar`, `images` with Trivy + CycloneDX SBOM, `deploy`), CodeQL,
Dependabot.

## §5 Data model and ingest (phase 1, built)

Implemented as `ingest/sources.py` (asset → release URL, natural key, kept columns), `ingest/loaders.py` (pure
polars transforms, unit-tested on synthetic frames), `ingest/upsert.py` (`INSERT … ON CONFLICT DO UPDATE` in 5k-row
chunks; SQLite for tests), `ingest/lineage.py` (MLflow no-op-when-unreachable tracker, a `log_input` dataset per
source) and `ingest/run.py` (`--nightly` | `--full --seasons 2016-2026` | `--season N --jobs a,b`). Tables live in
`db/schema.py` (`MIRRORS`), migration `0002`. Each asset's digest is kept in `ops.dataset_versions`, so an unchanged
file is skipped and still logged; a missing asset (not published yet) is logged as a failed job without sinking the
run. Design notes that shaped it:

Raw mirrors (idempotent upserts keyed as nflverse keys them): `games` (schedules; game_id), `plays` (pbp; game_id,
play_id — ~50k rows/season, index on (season, posteam), (season, defteam)), `participation` (offense/defense personnel
per play), `player_game_stats` (player_id, season, week), `snaps` (pfr_player_id → gsis, game), `rosters_weekly`,
`draft_picks`, `contracts` (OTC: player, team, apy, guaranteed, years, per-season cap hits, is_active),
`players` (ids crosswalk from load_ff_playerids + rosters), `teams`, **`ftn_charting`** (built with the game
insights, migration `0006`: FTN's per-play charting from 2022 — `qb_location` U / S / P, `n_offense_backfield`,
`n_defense_box`, `n_blitzers`, `n_pass_rushers`, `read_thrown`, `starting_hash` and the `is_*` flags for no huddle,
motion, play action, screen, RPO, trick play, out of pocket, interception-worthy, throw-away, catchable, contested,
created reception, drop, sneak and QB-fault sack as 0/1 — keyed (game_id, play_id) like `plays`; nflverse writes "0" /
0 on kickoffs and punts, so readers keep `qb_location in (U, S, P)` and `n_defense_box >= 3`; the `ftn_charting`
season job runs right after `plays` and skips seasons before 2022).
Derived (`ingest/derive/`, rebuilt per season as the last `--nightly` job, delete-then-upsert inside the run's
transaction): **`gm.team_game_summary`** (built; one row per team-game: offense `off_*` and defense `def_*` = allowed
— EPA/play, success %, explosive %, pass/rush EPA, dropback success, early-down EPA, pass rate and PROE on neutral
downs, third-down conversion, red-zone TD %, sack rate, drives, points per drive, average start, turnovers, plus each
rate's denominator and the rank among the teams that played that week) and **`gm.standings`** (built; cumulative
regular-season record per team per week, bye weeks carried forward, Pythagorean win %, division/conference rank by
win % → point differential → points for — not the full NFL tie-breakers). The play filters live in
`ingest/derive/filters.py`: display metrics use `play_type in (pass, run)`, non-null EPA, no aborted snaps (kneels,
spikes and penalty no-plays are already outside that); `nflv_pass_epa` / `nflv_rush_epa` reproduce nflverse's
`stats_team` convention (`qb_epa` over pass + spike, `epa` over run + kneel incl. aborted) purely so the derive can be
cross-checked against the `nfl.team_game_stats` mirror. Later phases add `player_season_production`
(per-position production metrics + league percentiles + age), `acquisitions` (WAS arrivals since 2025: how (FA / trade /
draft / waiver), date, contract at arrival), `positional_need` (per position: starter production vs league median,
contract years left, age), `model_outputs` (model name/version, player, season, value, run_id).

### Ingest cadence
One-off backfill 2016–2026 (pbp is the heavy one; run per season with `nflreadpy` caching on the volume). Nightly
Coolify scheduled task `ingest` (05:00 ET) for the current season; weekly `derive` after Monday night; monthly
`contracts`/`draft` refresh. Each job logs a `mlflow.log_input` dataset lineage row (pattern:
draft-engine `pipeline/ingest.py:137-142`) and a summary run tagged `stage`. nflverse release timing: pbp for a
Sunday lands overnight; the job re-tries and marks `games.stats_complete`.


## §6 The GM lens: metrics and models (phase 4)

- **Production**: per position, EPA/play (QB), EPA/target & YAC/target share (WR/TE), EPA/carry & success (RB),
  pressure rate & run stop % (DL/EDGE from pfr adv stats), coverage targets/EPA allowed (DB, from participation +
  pbp), snap share; all as season-to-date value and league percentile at position.
- **Production vs cost**: production percentile minus APY percentile at position (from `contracts`) — the acquisition
  report-card headline number; plus trend by week.
- **Positional need index**: for each WAS position group, starter production percentile vs league, contract years
  remaining, age vs position aging curve → need score 0–100.
- **Models in MLflow** (experiment `commanders/2026`, registry aliases `champion`, promotion gate = beats champion and
  a naive last-season baseline on hold-out MAE):
  1. `production-next` — next-season production percentile from age, last two seasons' production, snap share, draft
     capital (gradient boosting; hold-out by season).
  2. `acquisition-value` — expected production percentile per $ of APY at signing, used to grade arrivals and to
     price targets.
  3. `target-rank` — need-weighted score for pending FAs (contract ends after this season) and productive players on
     teams ≤ .350 win %, with age, projected production, estimated cost.
- Model outputs are written to `model_outputs` nightly; the API serves them with run_id for lineage.

Built (phase 4), with the simplifications that made it shippable from the data nflverse actually publishes:
- **Position groups** (`ingest/derive/positions.py`): QB RB WR TE OL IDL ED LB CB S ST, resolved from the most precise
  source first (OTC contract position → depth-chart slot → 2025+ coarse roster position → `nfl.players`). One headline
  metric per group: QB EPA/play over attempts + sacks + carries, RB EPA/touch, WR/TE EPA/target, IDL/ED PFR pressures
  per defensive snap, LB splash plays (TFL + sacks + PD + INT + FF) per snap among linebackers on 40%+ of the defensive snaps, CB/S PFR passer rating allowed
  (low is good, percentile flipped), OL and ST snap share (no public per-lineman production stat; availability is the
  honest proxy). Participation data stops at 2025, so no coverage-EPA or personnel metrics.
- **`gm.player_season_production`** (`ingest/derive/production.py`): every player with stats, snaps or a roster row in
  the season; `production_pct` is the percentile among the group's *qualified* players (season-total floors in
  `positions.MIN_SAMPLE`, e.g. 60 QB plays, 12 WR targets, 8 CB targets), `cost_pct` the APY percentile among the
  group's contracted players; age at 1 Sep, years of experience, draft slot, the active contract and years left.
- **`gm.acquisitions`** (`ingest/derive/acquisitions.py`): draft picks, trades received (a player drafted with a
  traded pick counts as a draft arrival: nflverse puts his id on the pick's row) and free-agent signings (an
  active contract with the team signed that year by someone not on the previous season's final roster — a re-signing
  is not an arrival); the card carries the player's most recently signed contract.
- **`gm.positional_need`** (`ingest/derive/need.py`): starters = top-N by snap share (`positions.STARTERS`);
  need = 50 × (1 − starters' mean percentile, 0.5 when the group has no metric) + 25 × share expiring this season
  + 25 × share past the group's aging mark (`positions.AGING`). Special teams gets no need score and no targets
  (`positions.NEED_GROUPS`): its only metric is snap share, which says nothing about a kicker.
- **Models** (`models/`): `production-next` and `acquisition-value` are `HistGradientBoostingRegressor` pipelines
  (one-hot position group + numeric features) trained on `gm.player_season_production` across seasons, validated on
  the latest target season held out, refit on everything, logged with `skops` trusted types and registered; promoted
  to `champion` only when validation MAE beats both the current champion's and the naive baseline's (this season's
  percentile for the projection, the cost percentile for value). `target-rank` is a tracked formula, not a learned
  model: need/100 × projected percentile × 0.7 past the aging mark, over players not on the team whose contract ends this
  season (years left counts to the later of signed + years − 1 and the deal's last season with a base salary over $2M, so
  exercised fifth-year options count and void years do not). Players on longer deals are never targets: there is no public
  trade-request data. A pending free agent on a team at ≤ .350 is flagged in `reason`. `models.score` writes `ml.model_outputs`
  (delete-then-insert per model and season; model rows carry the champion's run id, formula rows the score run's);
  `models.evaluate` re-scores the latest completed season pair out of sample. All three jobs run without MLflow
  (`--no-mlflow` or an unreachable server) and record a `pipeline_runs` row.


## §7 API
### API (FastAPI, read-only, `GET` only, cached with an in-process TTL + `Cache-Control`, `slowapi` rate limit, CORS
locked to commanders.caabi.dev; Postgres role `api_ro` with SELECT only)
Built (phase 2; nginx strips the `/api` prefix, so the FastAPI paths are `/v1/...`): `/api/v1/season/{season}/summary?team=`
(standing, per-week rows with the game date, plays-weighted season aggregate with league ranks through the last
complete week, league weekly EPA quartiles, next game, down × distance success cells), `/api/v1/season/{season}/league`
(every team's aggregate), `/api/v1/season/{season}/games?team=` (the schedule with each played game's summary).
`team` must be an upper-case 2–3 letter abbreviation (422 otherwise); an unknown season is 404. Queries are Core
selects in `api/queries/season.py` with the ≤ 32 × 18-row aggregations in Python, so SQLite and Postgres behave alike.
Built (phase 3): `/api/v1/games/{game_id}?team=` (header, `played`, the focus team's previous / next played game, drives
folded from the plays in Python with pass + run counts, yards, EPA, `fixed_drive_result` and points from the score
progression — the score at the next drive's first play, or the final score for the last drive, minus the score at this
drive's first play, so the drive points always sum to the final; the home team's win-probability trace closed with the
result; the focus team's down × distance cells for this game against the league season rate) and
`/api/v1/games/{game_id}/plays?posteam=&down=&distance=&rz=&drive=&type=&qtr=&tag=` (`type` ∈ all / scrimmage /
pass / run / special; `qtr` 1–4 or 5 for overtime; `tag` ∈ play_action / screen / rpo / motion / blitz / light_box /
pressure / scramble / explosive / no_huddle / penalty / big_swing; game order; every row carries the FTN charting
columns and `charted`). The focus team is the configured one when it played, else the home team, so every game is
browsable. A malformed id is 422, an unknown one 404. Queries in `api/queries/game.py`.
Built (game insights): `/api/v1/games/{game_id}/insights?team=` — for the focus team and the opponent (`teams[0]`,
`teams[1]`) the offense's `efficiency` (from `gm.team_game_summary`, with the week's rank where it ranks the
metric), `tendencies` (dropback rate, PROE, alignment, tempo, play action, screens, RPO, motion, scrambles, pressure
taken, depth of target, blitzes and boxes faced), `by_down`, `splits` (QB alignment, dropback vs run, pass and run
direction, target depth, box counts faced), `situations` (third and fourth down, red zone, late downs, sacks,
turnovers), `defense` (allowed and generated: EPA, success, explosive, third down, red zone, points per drive,
takeaways, sacks, pressure, blitz rate, rushers, light boxes) with `defense_splits`, the `quarters` line, and the
`players` the offense ran through; plus the game's `scoring` plays (a try folds into its touchdown) and
`impact_plays` (the ten biggest win-probability swings, from the home side). Every number is a `Stat` (value, n,
league, league_n, rank, teams, kind, better) or a `Split` of `Share`s; the league is pooled (Σ numerators / Σ
denominators) over the season through the last complete week, from `gm.team_game_summary` for the derived metrics
and from one aggregate select over `nfl.plays` ⟕ `nfl.ftn_charting` for the play-level ones; the play filters are
the derive's (`ingest/derive/filters.py`). FTN-backed stats are null with n 0 for a game not charted yet
(`charted: false`); `played: false` returns the shells. Folding in `api/queries/insights.py`; expectations worked by
hand in `tests/test_insights_api.py` from `tests/seed.py` (`EXTRA`, `FTN`, `INSIGHT_PLAYERS`).
Built (phase 4): `/api/v1/gm/acquisitions?season=&since=` (cards for arrivals `since`–`season`, default this season
and the two before it, graded over every qualified season the player has spent on the team since arriving —
snap-weighted production percentile against the snap-weighted expectation, the value model's where it has scored that
season, else the cost percentile, labelled `basis` — with this season's production shown alongside; `models.score`
scores `acquisition-value` for every season in that window), `/api/v1/gm/need?season=` (need rows with the starters
behind each), `/api/v1/gm/targets?season=&position=&per_group=` (from `ml.model_outputs` `target-rank`, or the same
formula applied on request with `live: true` until the nightly score has run; top `per_group` per position unless one
is asked for), `/api/v1/models` (per model and season the version, run id and rows, plus the last ingest / train /
score / evaluate jobs). Queries in `api/queries/gm.py`.
Planned: `/api/players/{id}` · `/api/players/{id}/games` ·
`/api/gm/acquisitions?season=` · `/api/gm/need` · `/api/gm/targets?position=` · `/api/models` (versions, metrics, run
links) · `/health`.


## §8 Angular pages
### Angular (v22, standalone + signals, OnPush, ngx-echarts; routes = pages)
`/season` Season dashboard (built: `features/season/` — `RecordStrip` six tiles, `EpaTrendChart` offense/defense by
week over the league median and inter-quartile band with bye weeks as gaps, `LeagueScatterChart` offense vs defense
EPA with WAS highlighted and median lines, `DownDistanceHeatmap` success-rate gap to the league with thin cells
dimmed, `GameResultsTable`; every chart has a table twin under "Table view"; ECharts registered once in
`core/echarts-setup.ts` for the app and the specs; fixtures in `features/season/testing/`),
`/explorer/:gameId` Game insights (built: `features/explorer/` — `GameHeader` score line with prev / next arrows,
the quarter line score and a jump-to-game select; a sticky `SectionRail` of chips (Story · Matchup · Drives ·
Offense · Defense · Situations · Big plays · Plays) with IntersectionObserver scroll-spy over `section` anchors;
`GameStory` with three to five sentences from the pure `takeaways()` (result and EPA, then the largest departures
from the league — pass lean with PROE, alignment, play action / screens / motion, pressure, third down, red zone, the
second-half swing, the biggest WP play — each linking to its section) and a glossary; `MatchupCompare` mirrored bars
focus-gold / opponent-grey with the league tick and the week's rank, table twin; `WinProbChart` home win probability
on elapsed time with quarter gridlines; `DriveChart` EPA per drive, click-to-filter; `TendencyPanel` for offense and
defense with a team toggle, every `Split` as a labelled bar list (never a stacked bar with labels inside), the
rates as cells with n and a neutral "+14.6 pp vs NFL" (green / red only where `better` says so, samples under 10
muted, "not charted yet" for FTN rows the week has not published); the season `DownDistanceHeatmap` reused with a
game caption; `SituationsTable` both offenses against the league; `ImpactPlays` the eight biggest swings from the
focus team's side with a "plays of this drive" link and the players who moved the game; `PlayFiltersBar` (offense,
type, quarter, down, distance, drive, "show only" tag, red zone) whose state lives in the URL query string so a
filtered view is a link; `PlayTable` with clock, score, down & distance, ball spot, the alignment letter, chips for
TD / INT / FUM / sack / hit / scramble / flag / 1st / PA / screen / RPO / motion / no huddle / blitz n / light box /
stacked box, EPA coloured beyond ±0.5, the WP swing in the tooltip, and the WP and ball-on columns hidden under
640 px; `/explorer` alone lists the team's played games with a W / L / T chip and the offense's EPA; the season game
table links each played row through; `core/format.ts` has `clock`, `yardline`, `downDistance`, `fmtStat`,
`fmtDelta`, `ppGap`, `cleanDesc`),
`/gm/acquisitions` report cards (built: `features/gm/acquisitions-page.ts` — `ValueScatterChart` production vs cost
percentile with the fair line, a sortable table filtered by arrival season and how, `GradeChip` A–F, the metric
value with its sample and whether the expectation came from the model or the cost percentile),
`/gm/targets` target board (built: `NeedChart` bars worst-first with the starters table, then the ranked targets with
the position filter in the URL and a `live` chip when computed on request), `/about` (built:
`features/about/about-page.ts` — data lineage, the three models explained, `/api/v1/models` inventory and last jobs),
`/players/:id` Player page (game log, percentiles, contract; not built). Palette: `#c9a233` on `#0a0a0a`, panels
`#111111`.


## §9 DevSecOps, container, deploy
### DevSecOps (CI job names)
`py-quality` (ruff, bandit, pip-audit, pytest --cov, coverage to Sonar) · `web-quality` (npm ci, eslint,
`ng test --watch=false --browsers=ChromeHeadless`, `ng build`, `npm audit --audit-level=high`) · `codeql` (python +
javascript) · `secrets` (gitleaks) · `sonar` (SonarCloud with both coverage reports) · `images` (build api + web,
Trivy CRITICAL/HIGH exit 1, `trivy sbom` CycloneDX attached as artifact, cosign keyless sign) · `deploy` (Coolify
webhook, main only, gated on secret presence) · Dependabot for pip/npm/actions weekly. Runtime: non-root containers,
nginx-unprivileged with CSP/X-Frame-Options/Referrer-Policy headers, read-only DB role for the API, ingest user
separate, secrets only in Coolify.

### Deployment
`docker-compose.yml`: `web` (nginx, 8080), `api` (8000), `db` (postgres:16-alpine, named volume), ingest runs as
Coolify scheduled tasks in the `api` image (`python -m ingest.nightly`). Tunnel ingress `commanders.caabi.dev →
http://<web ip>:8080` above the 404 catch-all, `cloudflared tunnel route dns`, no Access application. Cloudflare
handles HSTS/TLS; nginx proxies `/api/` to the api service so the site is same-origin.


Deployment steps live in `docs/DEPLOY.md`.

## §10 Runbook
- Nightly: `nightly-ingest` 05:10 ET, `nightly-score` 06:30 ET; weekly `weekly-train` / `weekly-evaluate` Tue 07:00.
- Re-derive a season after a code change: `python -m ingest.run --season 2026 --jobs derive`.
- After deploying phase 4: `python -m ingest.run --full --jobs derive` (fills `gm.player_season_production` for every
  season the models train on; a few minutes), then `python -m models.train --all` and `python -m models.score`. Until
  the score job has run, the target board computes on request and the report cards grade against the cost percentile.
- Models need at least two seasons of qualified production to hold one out; with fewer, `train` logs "skipped" and
  exits 0. A candidate that does not beat both the champion and the naive baseline is registered but not promoted.
- After deploying phase 2 on a database ingested before it: `python -m ingest.run --season 2026 --jobs plays,team_game_stats,derive`
  (re-ingests plays so `qb_epa` is populated; the cross-check columns stay null for seasons not re-ingested) and
  `python -m ingest.run --full --jobs team_game_stats,derive` for the earlier seasons.
- A red `nightly-ingest` is usually nflverse not having published yet: the job retries next night; the site's
  freshness banner shows the week the data runs through.
- After deploying the game insights (migration `0006` runs at API start): `python -m ingest.run --full --seasons
  2022-2026 --jobs ftn_charting` once from the api container (a few MB per season; the nightly run keeps the current
  season fresh from then on). Until it has run, the insights show "not charted yet" for the FTN-backed rows and the
  rest of the page works.

## §11 Gotchas

pbp volume (index by season/team; backfill per season); nflverse publishes pbp overnight after games (job retries,
`stats_complete` flag); `nflreadpy` function names/columns drift (pin version, contract test per dataset); OTC
contract coverage is good for veterans, thinner for UDFAs (fall back to rookie-scale by draft slot); defensive
production metrics are noisier than offensive ones (show sample sizes).

Postgres enforces `varchar(n)` and SQLite does not, so a too-narrow mirror column only fails in production: the first
backfill died on a 102-character `college_name`. Every text column in the `nfl` mirrors is therefore unbounded `Text`
(migration `0004` widened the originals); keep it that way when adding a mirror column.


Additional facts verified against `nflreadpy` 0.1.5: `load_participation` stops at 2025; `load_contracts()` `team`
is a nickname or `A/B` string and carries a nested `season_history` (unnest, drop the `Total` row); snaps, PFR
advanced stats and trades are keyed by `pfr_id` (crosswalk via `load_players`); `load_depth_charts` is daily
snapshots from 2025 (thin to one per week) but one row per team-week through 2024 (`club_code`, `depth_team`,
`depth_position`; `loaders.depth_charts_legacy` maps it); `load_pfr_advstats` raises for seasons before 2018
(`run.JOB_FIRST_SEASON` skips them); cache API is `nflreadpy.config.update_config(cache_mode=..., cache_dir=...)`.
Angular 22 (upgraded from 20 on 2026-10-25 by two `ng update` hops, with angular-eslint and ngx-echarts moved to
the matching majors and TypeScript to 6) needs Node ≥ 22.22.3 or ≥ 24.15; the web Dockerfile and CI run Node 24 so a
cached older base image cannot fall under the floor. The 22 migration stamps `ChangeDetectionStrategy.Eager` on
every component to keep the old behaviour and wraps template `?.` reads in a `$safeNavigationMigration` helper;
both were undone: every component is OnPush (angular-eslint 22 requires it, and they read only inputs and signals)
and the formatters already accept `undefined`. Angular majors reach end of life 18 months after release, so plan the
next hop before that.

The production build must keep `optimization.styles.inlineCritical: false` (angular.json). With it on, the 22
toolchain inlines the critical CSS, loads `styles-*.css` with `media="print"` and flips it to `all` from an inline
`<script>` at the end of index.html; nginx's CSP is `script-src 'self'` with no inline allowance, so that script is
blocked and the live site rendered with no stylesheet (blue underlined links, no panels) after the first Angular 22
deploy. The stylesheet is about 1 kB, so inlining gains nothing; loosening the CSP would be the wrong fix.
Reconciling team EPA with nflverse (verified on all 66 2026 team-games): `stats_team.rushing_epa` is `sum(epa)` over
`play_type in (run, qb_kneel)` including aborted snaps, and `passing_epa` is `sum(qb_epa)` (not `epa`) over
`play_type in (pass, qb_spike)` — the two differ on completed passes fumbled away. The `pass`/`rush` flags include
penalty no-plays and exclude scrambles, so they are never the base filter. Three weeks in, ranks swing a lot: the
page prints "of N" beside every rank and dims down × distance cells under 10 plays.

## §12 What to show on caabi.dev
The season dashboard and a target board screenshot; a paragraph on the MLflow lineage (every number on the site
links to the run that produced it) and on the DevSecOps gates (Trivy, SBOM, CodeQL, gitleaks, Sonar) with the
badges.

## §13 CLAUDE.md
See the repository root.
