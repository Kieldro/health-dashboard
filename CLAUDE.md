# Health Dashboard

Personal health metrics dashboard (site URL and personal values: git-ignored `CLAUDE.local.md` / `personal.json`; **this repo is public, never commit them**).

## Tech Stack
- Static site: HTML + vanilla JS + CSS (no build tools)
- Charts: Chart.js v4.4.7 (CDN) + date-fns adapter + zoom plugin + hammer + annotation plugin 3.0.1
- Server: Python stdlib `ThreadingHTTPServer` (`serve.py`) on port 8888
- Deployment: Cloudflare Tunnel → public hostname (no auth — intentional)
- Auto-start: systemd user service (`health-dashboard.service`)

## Data Pipeline
Source-of-truth is SQLite at `~/HealthData/DBs/garmin.db`, populated daily at
**12:00 CDT** by ONE cron line running `~/repos/garmin-sync/run_pipeline.sh` — a
locked (`flock ~/repos/garmin-sync/.pipeline.lock`), sequential run of these steps
(a failed step is recorded and alerted, not fatal; ~17 min, mostly garmindb):
1. `garmindb` — Garmin Connect (sleep, RHR, HRV, VO2, runs, weight, activity FIT records); `--latest`
2. `renpho_sync` — Renpho scale → `weight` (upsert; a scale reading beats Garmin's profile weight), `body_fat` (INSERT OR IGNORE)
3. `sync_v2` — Garmin daily stats → JSON masters in `data/master/`
4. `merge_daily` — stitches `unified_daily.json`; upserts today/yesterday's `sleep`/`resting_hr`/`daily_summary` from the JSON masters (garmindb never fetches the current day)
5. `workout_sync` — lifting logs from two Google Sheets → `workout_*`
6. `mfp_sync` — MyFitnessPal food diary → `nutrition_daily` (calories + protein/carbs/fat/sugar/sodium per logged day; re-reads the last 14 days). No public API: reads the web diary with python-myfitnesspal in its own `venv-mfp`, logged in with Chrome's MFP cookies (cached in `data/.mfp_cookies.json`). Logged out → `MFP LOGGED OUT:` and the step fails; fix by logging in to myfitnesspal.com in Chrome
7. `strava_sync` — Strava activities + HR streams (Strava deactivated the API app 2026-07-01: logs one `STRAVA INACTIVE:` line, exits 0)
8. `strava_merge` — merges into `running_activities`
9. `garmin_streams` — per-second HR streams from Garmin FIT records for runs with no Strava stream (`strava_streams/garmin-<id>.json`; Strava's copy wins if both exist)
10. `hr_recovery` — 60s HR drop from peak per run
11. `run_weather`: outdoor temperature and dew point per outdoor run → `data/master/run_weather.json`, from a free weather-history API (hourly values interpolated to the run's midpoint, matched in UTC). Only one fixed city-centre point and a date range are ever sent, never a run's coordinates. Incremental: asks only for the dates of runs that still lack a value; a network failure fails the step and leaves the file as it was
12. `backup` — `backup_garmin_db.sh`: newest 14 garmin.db snapshots + 7 `data/master` tarballs, copied to `the second disk`

Also: `garmin-sync.timer` runs `sync_v2` then `merge_daily` at 23:00 and 00:00
(same lock; unit in `~/.config/systemd/user/garmin-sync.service`, not in a repo)
— `sync_v2` alone only refreshes the JSON masters, so without the merge the DB
kept the noon snapshot of steps/stress/body battery until the next noon. And
cron runs `health_check.sh` every 15 min — it polls `/api/health` and sends an
ntfy/desktop alert when the status CHANGES (stale, recovered, unreachable).
Each run writes `data/pipeline_status.json`, which `/api/health` reads.

Some derived data (HR streams, HR-recovery JSON) also lives in
`~/repos/garmin-sync/data/master/`. The dashboard never writes; it only reads
(garmin.db is opened `mode=ro`).

## API endpoints (served by `serve.py`)
All return JSON. `Cache-Control: no-store` on `/api/*`, all entry points
(`*.html`/`*.js`/`*.css`/`/`) **and every non-200/304 response**; `max-age=3600`
only on 200/304 binary assets (images/fonts). Gzip-encoded when client sends
`Accept-Encoding: gzip`. HEAD is routed through the same private-path guard as
GET (see Gotchas). Plain-HTTP visits (per Cloudflare's `X-Forwarded-Proto` /
`CF-Visitor`) get a 301 to https; https responses carry HSTS; every response
carries a CSP + `nosniff`/`X-Frame-Options`/`Referrer-Policy`.

| Route | Source | Shape |
|---|---|---|
| `/api/weight` | `weight` | `{date, weight}` |
| `/api/bodyfat` | `body_fat` | `{date, bodyfat}` |
| `/api/dexa` | `bodyspec_scans` | `{date, bodyfat}` |
| `/api/measurements` | `measurements` | `{date, neck, waist, stomach, hips, chest, right_bicep, …}` |
| `/api/goals` | `personal.json` | `{weightLbs, bodyFatPct, rhrBpm, hrvMs, vo2max, hrRecovery60Bpm}` |
| `/api/rhr` | `resting_hr` | `{date, rhr}` |
| `/api/hrv` | `hrv` | `{date, hrv}` |
| `/api/vo2max` | `vo2max` | `{date, vo2max}` |
| `/api/activities` | `running_activities` | `{date, start_time, distance, duration, avg_hr, max_hr, calories, vo2max}` |
| `/api/workout-volume` | `workout_weeks` | `{week, total_exercises, total_sets, training_days}` |
| `/api/lift-progression` | `workout_exercises` | `{week, exercise, top_weight, top_reps, max_reps}` |
| `/api/workout-sets` | `workout_sets` | `{week, exercise, set_num, weight, reps}` (reps ≤ 100; timed holds ≤ 500 s) |
| `/api/hr-recovery` | `hr_recovery.json` | `{date, recovery, name}` (sport=running) |
| `/api/lactate-threshold` | `lactate_threshold.json` | `{date, lthr, pace, ftp}` (Garmin LT snapshot; pace = min/mi, speed decoded m/s÷10) |
| `/api/zone-minutes` | `strava_streams/*` | `{week, z1, z2, z3, z4, z5}` (runs only; time-weighted; cached by mtime) |
| `/api/pace-at-hr` | `strava_streams/*` + `run_weather.json` | `{date, pace, minutes, hr, temp_f, dew_point_f}` (one row per run, several per date possible; pace = min/mi at 140 bpm, minutes = steady blocks used, hr = their mean; temp_f / dew_point_f = outdoor air at the run's midpoint, null when unknown; cached with zone-minutes' file signature plus the weather file; not health-checked) |
| `/api/sleep` | `sleep` | `{date, total, deep, light, rem, awake, score, spo2}` (minutes; 0-min nights and daytime naps skipped) |
| `/api/steps` | `daily_summary` | `{date, steps, step_goal}` |
| `/api/stress` | `daily_summary` | `{date, stress}` (daily avg; Garmin's `-1` no-data value dropped) |
| `/api/body-battery` | `daily_summary` | `{date, high, low}` |
| `/api/nutrition` | `nutrition_daily` | `{date, calories, protein, carbs, fat}` (MyFitnessPal; logged days only, not health-checked) |
| `/api/health` | DB + JSON + `pipeline_status.json` | `{status, checked_at, stale[], sources[{name, latest, age_days, max_age_days, ok}], pipeline}` — **200 fresh / 503 stale**; thresholds in `HEALTH_*_SOURCES` |
| `/api/version` | `git log` | `{sha, date}` (cached by `.git/logs/HEAD` mtime) |
| `/api/routes` | `API_ROUTES` | `["/api/…", …]` — drives architecture.html live |
| `/api/schema` | `sqlite_master` | `[{table, columns[]}]` — drives architecture.html live |
| `/api/cron` | `crontab -l` + `run_pipeline.sh` + timer | `[{time, name, via?, step?, steps?}]` — expands the pipeline line into its `step` lines (the `*/15` health-check line is not listed); drives architecture.html live |

## Frontend
- `index.html` — six `#hash`-switched "pages": Overview (KPI landing) / Body / Sleep / Daily / Running / Lifts. Header has the GitHub and architecture links; the page nav + range presets (1M/3M/6M/YTD/1Y/All) sit in a sticky `.toolbar` below it that stays pinned while scrolling (switching page from it scrolls back to the top).
- `data.js` — fires `Promise.allSettled` of all `/api/*` fetches, returns a `data` object; a failed endpoint keeps its last good response (or `[]` on first load). Computes derived series (7-day MA weight, Navy BF%, weekly mileage incl. zero weeks, sleep-stage hours, etc.).
- `app.js` — creates 30 Chart.js charts. `rebuildCharts()` is idempotent and re-callable (used for the 6h auto-refresh, skipped while the tab is hidden) so DOM state is preserved; a refresh where fetches failed keeps the charts and retries on the next tab visit. Noisy daily series are drawn faint under a bold moving average (`dailyDefaults` / `averageDefaults`). A page-wide notice appears when the newest steps row is 2+ days old (`updateSyncNotice`). Every card has a freshness chip (red when stale; lift cards show "N of M lifts active"). Legend items toggle series: click hides/shows, double-click shows only that one (again: all); remembered per chart in localStorage (`legendHidden`). A dataset's `group` (default: its label) ties companions to its legend item — a lift's set dots, trendline and PR star (`annosForGroup`) hide with its line. Lift charts' y-axis fits the visible working-set lines only (`WorkingSetFit`); warm-up dots and trendlines outside that range are cut off. Wheel zoom needs Ctrl in the grid (plain wheel zooms only the expanded view). Touch: in the grid a vertical swipe on a chart scrolls the page and a horizontal one pans x; the expanded view pans both axes. A zoomed or panned chart shows a "Reset zoom" button (`markZoomed`). X-axis labels are short and never rotated, and the tick unit follows the visible span (`xScale`: "Feb", "Feb 14"; the year rides on January / the first tick); tooltip titles are `Tue, Nov 3, 2026`. All date math is local-calendar-day.
- `styles.css` — dark theme, CSS grid layout, skeleton-pulse loading state. Each canvas sits in a fixed-height `.chart-box` (don't size canvases with `!important` — that drew charts squashed).
- `architecture.html` — self-contained architecture diagram (also served at `/architecture.html`).

## Charts (current roster)
**Overview page**: KPI cards (latest value + goal gap + sparkline) — Weight · Body Fat · RHR · HRV · VO2 · Lactate Threshold · Last Run · This Week · Sleep Score · Steps. Each card is a link that opens its chart expanded (`#chart/<canvasId>`; ✕/Esc/Back return to Overview). The sparkline spans the header's range and redraws with the presets; RHR/HRV/Sleep Score/Steps draw their 7-day average, the headline number stays the latest reading. A card whose value is over 7 days old gets the charts' amber/red "N ago" chip (`staleClass`); Steps shows the last *finished* day, not today's partial count.
**Body page** (6): Weight Trend · Body Fat % (Renpho + Navy + DEXA) · Body Measurements · Limb Measurements · Resting HR · HRV
**Sleep page** (2): Sleep Duration & Stages (deep/REM/light stacked, 7h goal) · Sleep Score (+30d MA)
**Daily page** (4): Daily Steps (vs adaptive goal) · Stress (+30d MA) · Body Battery (daily low→high range) · Nutrition (MyFitnessPal calories bars + protein/carbs/fat grams, right axis)
**Running page** (10): Pace at 140 bpm (a faint dot per run + 28-day median; y axis reversed, up = faster; each run's outdoor temperature as faint orange dots on a right °F axis, hotter = up) · Efficiency Factor · 5K HR + Pace · Long Run Distance · Weekly Mileage (+ VO2 Max line, right axis) · VO2 Max · HR Recovery · Weekly HR Zone Minutes · Training Log (bubble) · Lactate Threshold (LT HR + pace, dual-axis)
**Lifts page** (8): Weekly Volume · Upper Body Machines · Upper Body DB · Lower Body — Legs · Lower Body — Hip/Core · Lower Body BB/DB · Bodyweight (Pull-ups/V-ups/Push-ups/Calf/Gripper/Front Lever + Dead Hang) · Neck (dot size = weight). The roster per chart is one table, `LIFT_CHARTS` in app.js — add a lift there when the programme changes (old lifts stay as history). The first column must be the exercise name exactly as `workout_sync.py` normalizes it (`db row`, not `row db`) — a mismatch is silent: the series just draws empty.

## Development
```bash
python3 serve.py                            # local dev on :8888
PORT=18900 python3 serve.py                 # scratch copy (also GARMIN_DB=, GARMIN_SYNC_DIR=)
systemctl --user restart health-dashboard   # apply serve.py changes
node --check app.js                         # JS syntax check (no test suite)
```

After editing static files (`*.js`, `*.css`, `*.html`), no restart needed —
served live. After editing `serve.py`, restart the service.

## Services
- `systemctl --user status health-dashboard.service` — Python server
- `sudo systemctl status cloudflared.service` — Cloudflare Tunnel
- Logs: `logs/dashboard.log`

## Constants & filters
- Height for Navy BF% and all goals: `personal.json` (served as `/api/goals`; height never leaves the server, `/api/measurements` adds `navy`)
- HRmax for zone bins = **200 bpm**
- Weight converted from kg via `* 2.20462`
- Run-vs-walk filter (data.js `processRuns`): **avg HR ≥ 110 AND pace ≤ 18 min/mi** — every row in `running_activities` was recorded as "running" on the watch, walks included, so sport can't separate them; nothing faster than 12 min/mi has HR < 110. **Known gap:** pace uses elapsed `duration_sec`, so a run session with long standing rests is dropped as a walk and is missing from Weekly Mileage, while Zone Minutes and HR Recovery include it. Garmin's `movingDuration` is in `data/master/activities.json` but not in the DB.
- PR stars (lift charts, `prAnnotation`; the text label is hidden on a grid card showing more than 3 lifts, shown when expanded or isolated): rank by estimated 1-rep max (Epley: `weight·(1+reps/30)`) across **every set** in `/api/workout-sets`, not raw weight — so 100×10 outranks 100×9; label shows `weight×reps`. Bodyweight/rep-only lifts rank by reps.
- Daily weight = the **last Renpho reading between 04:00 and 12:00** local (else the first one after noon). Older days are only rewritten when the stored value isn't a scale reading at all (`renpho_sync.py`).
- Body-fat goal is on the **DEXA scale**: the KPI gap and goal line compare against the latest DEXA scan, never the Renpho number (which is just a function of weight).
- Weight-lift trend curves (`liftTrendCurve`): each week's best estimated 1RM (Epley, reps capped at 20), time-weighted average with a 3-week half-life, full history, scaled by one constant so its peak meets the lift's heaviest top set (keeps it on the lbs axis without overshooting). Rep-only charts (Bodyweight, Neck) keep a plain linear trend.
- Moving averages (30-day, 90-day) are calendar-day windows, not sample counts.
- 5K filter: 2.8–3.5 mi distance, 8–12 min/mi pace
- Long runs: ≥ 5 miles
- HR-recovery: min peak HR 165, sport=running only
- Pace at 140 bpm (`serve.py` `PACE_*`, `_steady_blocks`): each run stream's heart rate and distance are resampled to a 1 s grid (linear over nulls). After the first 360 s, every consecutive 60 s block counts as steady when its speed is 1.9 to 5.5 m/s, the 60 s before it was also at least 1.9 m/s, the two speeds differ by at most 12% and HR moves at most 8 bpm inside the block. Blocks with mean HR 130 to 150 are scaled to 140 proportionally (`v * 140 / hr`); the run's value is `26.8224 / median(scaled v)` in min/mi. A run needs 300 samples, a distance series and at least 5 such blocks, otherwise it is left out (hard workouts and very easy jogs never enter the band). A block that touches a hole of more than 10 s between real samples (pause, sensor dropout; `MAX_SAMPLE_GAP_S`) is dropped, since interpolation would draw it perfectly steady. Known non-runs are excluded the same way as zone minutes. The chart's trend line is the median of the runs in the trailing 28 calendar days (`PACE_TREND_DAYS`, `computeMedian` in app.js).
- Sleep: 0-minute nights (watch not worn) skipped; stage stack = deep + REM + light ≈ total sleep

## Gotchas
- `garmin.db` is the only writable state — backed up as the pipeline's last step (newest 14 kept, plus a copy on the second disk). Any manual script that writes it must hold `flock ~/repos/garmin-sync/.pipeline.lock`.
- All exercise normalization happens in `~/repos/garmin-sync/workout_sync.py` (substring matching, order-sensitive: more-specific patterns must come first). `machine row` / `plate loaded row` / `high row` are deliberately NOT folded into `row machine` — they are different machines; all of them predate 2026 except one week, so the YTD chart is unaffected.
- `training_days` in `workout_weeks` is only meaningful for weeks whose sheet tab has weekday headers (2026-01-31 on); the dashboard doesn't display it.
- Hammer (zoom plugin) sets inline `touch-action: none` on every canvas, which blocked page scrolling on a phone; `styles.css` overrides it to `pan-y` in the grid (the one deliberate `!important`) and `pan.mode` in app.js drops to `'x'` for touch there.
- Annotation animations are off globally (`Chart.defaults.plugins.annotation.animations = false`): a card resize mid-animation used to strand goal lines at the wrong pixel.
- The CSP in `serve.py` must keep allowing `static.cloudflareinsights.com` / `cloudflareinsights.com`: Cloudflare's edge injects its analytics beacon for browsers only, so origin/curl tests never see it. Inline `<script>` blocks are allowed by hash computed from the served HTML.
- A chart that stops updating is usually upstream: check `curl -s localhost:8888/api/health` and `~/repos/garmin-sync/data/pipeline_status.json` first.
- Static web root is the repo dir (source, `.git/`, `logs/`, the systemd unit all live here). `_is_private_path` allow-lists only `.html/.css/.js/.svg/.png/.ico/.webmanifest` and blocks dotfiles/`logs/`; **both GET and HEAD** enforce it (the inherited `do_HEAD` bypassed it before — see serve.py).
- Reps cell supports drop-set notation like `"13,7,7"` → 3 mini-sets via `parse_reps()`.
- Run temperature (`_weather_of` in serve.py): `run_weather.json` has one row per outdoor run, keyed by Garmin activity id. A stream named `garmin-<id>.json` is matched by id; one named after a Strava id is matched by start time (within `WEATHER_MATCH_S`, 180 s), so two runs on one day each get their own value. Treadmill runs, runs far from home and runs the sync has not fetched yet have none (null, no dot). The watch's own temperature is not used: it sits on the wrist and reads far too warm. A missing weather file only means every temperature is null.
- HR-recovery is measured from **peak HR** within the interval (not end-of-effort). A fallback path snaps to the global peak HR if no speed-based interval captured post-effort data.
