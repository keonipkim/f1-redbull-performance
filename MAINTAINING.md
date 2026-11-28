# Maintaining this repository

These procedures are how you refresh race data, publish the dashboard, and edit roster or code without losing hand-authored fields.

Jolpica is the open motorsport results database at `https://api.jolpi.ca/ergast/`. It supplies race records and championship points. OpenF1 is the public session API at `https://api.openf1.org/`. It supplies tyre stints, pit stops, and weather from 2023 onward. GitHub Pages hosts this repository as a static site from the `main` branch. The live site is [https://keonipkim.com/f1-redbull-performance/](https://keonipkim.com/f1-redbull-performance/).

The license is MIT. See [LICENSE](LICENSE).

## Repository map

| Path | Role |
| --- | --- |
| `index.html` | Page structure. Loads Chart.js and Luxon from a CDN, then the local scripts. |
| `css/styles.css` | Layout, theme, and series colors. |
| `js/config.js` | Maps teams, drivers, and tyre compounds onto those colors. |
| `js/data.js` | Loads `data/f1-data.json` and derives standings, head-to-head scores, and circuit history. |
| `js/charts.js` | Chart.js charts. |
| `js/app.js` | Renders the dashboard. |
| `data/f1-data.json` | Seasons, circuits, race records, and strategy blocks. |
| `scripts/sync-jolpica.py` | Rewrites race records and standings from Jolpica. |
| `scripts/sync-openf1.py` | Writes strategy blocks from OpenF1 onto 2023+ race records. |
| `assets/drivers/`, `assets/cars/` | Portraits and chassis shots. |

A race record is one Grand Prix in a season: round, name, circuit, date, winner, and a result for each Red Bull driver. A strategy block is the OpenF1 session key, weather summary, tyre stints, and pit stops stored on a 2023+ race record.

`scripts/sync-jolpica.py` rewrites, for the season you sync:

- Race records (grid, finish, points, fastest lap, sprint points)
- `rivalConstructorStandings`, `rivalDriverStandings`, and `teamPosition`, unless the Jolpica standings snapshot is behind the race records
- `scheduledRounds`
- `meta.generated` and the generated portion of `meta.note`

The same script keeps:

- The driver roster, `profiles`, `photo`, `car`, `carImage`, `carMeta`, and `rounds` windows
- A result `note` when the same round and the same driver still exist
- A DNF `status` already stored on that result
- Grid `0` when the preserved note mentions a pit lane
- An existing strategy block on the race and on each result

The live site updates when the new `data/f1-data.json` is on `main`. GitHub Pages rebuilds after the push. The CDN can take a few minutes to serve the new file.

## Previewing the dashboard locally

You preview the dashboard in a browser before you publish a data update or a code change.

**Before you begin**

- Python 3 is available on the command line.
- Your working directory is the repository root.
- The machine can reach jsDelivr. The page loads Chart.js and Luxon from that CDN.

**Procedure**

1. Start a local web server:

   ```bash
   python3 -m http.server
   ```

2. Open `http://127.0.0.1:8000/` in a browser.
3. Stop the server with Ctrl+C when you finish the preview.

**Results**

The page fetches `data/f1-data.json` and renders the dashboard. Opening `index.html` directly from the filesystem blocks that fetch, and the page stays empty.

**What to do next**

Refresh race results, or change dashboard code and return to this preview.

## Refreshing race results

You refresh race records from Jolpica after a Grand Prix so the dashboard shows the latest results and championship standings.

Run this procedure before [Refreshing race strategy](#refreshing-race-strategy). Jolpica owns grid, finish, points, and notes. OpenF1 owns the strategy block.

**Before you begin**

- Python 3 is available, and the machine can reach `https://api.jolpi.ca/`.
- The season key already exists under `seasons` in `data/f1-data.json`, and that season has a `drivers` array. The script exits when the key is missing. See [Adding a season](#adding-a-season).

**Procedure**

1. From the repository root, run a dry run. The default season is the latest key in the data file. Append `--season <year>` when you must pin the year.

   ```bash
   python3 scripts/sync-jolpica.py --dry-run
   python3 scripts/sync-jolpica.py --dry-run --season 2026
   ```

2. Read the summary. Confirm the latest Grand Prix, the completed-round count, and the team points. Read each warning before you write the file. A warning names an unmapped driver, a circuit with no metadata, a points mismatch, or standings the script left unchanged because the API snapshot is behind the race records.
3. Write the file with the same season flag you used for the dry run:

   ```bash
   python3 scripts/sync-jolpica.py
   python3 scripts/sync-jolpica.py --season 2026
   ```

4. Confirm the completed-round count matches Jolpica. This command does not write the file. Exit 0 means the counts match. Exit 1 means the local file is behind.

   ```bash
   python3 scripts/sync-jolpica.py --check
   python3 scripts/sync-jolpica.py --check --season 2026
   ```

5. Compare the new race record with the classification on [Formula1.com](https://www.formula1.com/en/results).

**Results**

`data/f1-data.json` contains the Jolpica race records for that season. Roster, profiles, photos, editorial notes, and existing strategy blocks remain in place. A driver who is absent from `DRIVER_ID_MAP` in `scripts/sync-jolpica.py` is omitted, and the summary names that Jolpica `driverId`.

**What to do next**

For a Grand Prix in 2023 or later, refresh race strategy. Then publish the data update.

## Refreshing race strategy

You attach a strategy block from OpenF1 after the Jolpica refresh for that Grand Prix. OpenF1 covers the 2023 season and later. The 2021 and 2022 seasons stay as race records only. The page reads the stored block and does not call OpenF1.

**Before you begin**

- The race record for that Grand Prix is already in `data/f1-data.json`.
- The machine can reach `https://api.openf1.org/`.
- You allow about 10 to 15 minutes when you refresh every season from 2023 onward. The script waits about two seconds between requests.

**Procedure**

1. From the repository root, run a dry run for the season you refreshed. Omit `--season` when you intend to refresh every season from 2023 onward.

   ```bash
   python3 scripts/sync-openf1.py --dry-run --season 2026
   ```

2. Write the strategy blocks:

   ```bash
   python3 scripts/sync-openf1.py --season 2026
   ```

3. Confirm every matched race already has a strategy block. This command does not write the file. Exit 0 means each matched race has a block. Exit 1 means at least one matched race is missing one.

   ```bash
   python3 scripts/sync-openf1.py --check --season 2026
   ```

**Results**

Each matched race has a session key and a weather summary. Each Red Bull result on that race has tyre stints and pit stops. Grid, finish, points, and notes stay as the Jolpica refresh wrote them.

**What to do next**

Publish the data update.

## Publishing a data update

You publish by pushing `data/f1-data.json` to `main`. The live site updates from that push.

**Before you begin**

- You refreshed race results and, for a 2023+ Grand Prix, race strategy.
- You previewed the dashboard locally.

**Procedure**

1. Stage the data file:

   ```bash
   git add data/f1-data.json
   ```

2. Commit with the season and the latest Grand Prix in the message:

   ```bash
   git commit -m "Data: sync 2026 through Las Vegas GP"
   ```

3. Push the `main` branch:

   ```bash
   git push origin main
   ```

**Results**

GitHub Pages rebuilds the site from `main`. After the rebuild, and after the CDN catches up, [the live site](https://keonipkim.com/f1-redbull-performance/) shows the new race record.

## Adding a driver or a circuit

You add a driver or a circuit when a Jolpica sync warns that a driver id is unknown or that a circuit key has no metadata. You add a season before the first sync of a new year.

### Adding a driver

You register a Red Bull driver so the next Jolpica sync writes that driver's race records and the dashboard can show the roster.

**Before you begin**

- You know the Jolpica `driverId` (for example `hadjar`).
- You have a portrait to store under `assets/drivers/`. Images already in the repo are Wikimedia Commons files used for illustration.

**Procedure**

1. Map the Jolpica id to the local id in `DRIVER_ID_MAP` in `scripts/sync-jolpica.py`. The local id is the key you use in the data file and in `js/config.js`.
2. Add a driver object to that season's `drivers` array in `data/f1-data.json` with `id`, `name`, `code`, `number`, and `photo`.
3. For a partial-season stint, set `rounds` to the round numbers that driver started. The standings view then leaves the championship position blank for that driver. The Jolpica sync uses drivers who have no `rounds` window as the full-season points floor when it builds rival driver standings.
4. When the driver uses a different chassis shot from the rest of the season, set `car`, `carImage`, and `carMeta` on that driver object. Otherwise the card uses the season `car` and `carImage`.
5. Assign a series color in `DRIVER_SLOT` in `js/config.js`. Verstappen uses `--series-1`. The teammate seat uses `--series-3`. A third driver in the same season uses `--series-5`.
6. Optional: Add a `profiles` object for that driver id on the season. The radar chart includes a driver only when this object exists. The sync script does not write profiles. Each profile uses `qualifying`, `racePace`, `racecraft`, `consistency`, `tyreManagement`, and `wetWeather`.
7. Run [Refreshing race results](#refreshing-race-results) again so the race records include the driver.
8. When you edited `js/config.js`, complete [Changing dashboard code](#changing-dashboard-code).

**Results**

The next Jolpica sync writes race records for the mapped driver. The roster, photo path, `rounds` window, and profile you added stay in the file.

**What to do next**

Preview the dashboard, then publish.

### Adding a circuit

You add circuit metadata so the Circuits view can label a Grand Prix the Jolpica sync already records.

**Before you begin**

- You know the Jolpica `circuitId`.
- You have the circuit name, location, country, length in kilometres, lap count, and type (`Permanent` or `Street`).

**Procedure**

1. Add an entry to `CIRCUIT_MAP` in `scripts/sync-jolpica.py` when the dashboard key differs from the Jolpica id with underscores removed. `"americas"` maps to `"cota"`. When you omit an entry, the script uses the Jolpica id with underscores removed.
2. Add an object under `circuits` in `data/f1-data.json` with `name`, `location`, `country`, `lengthKm`, `laps`, and `type`.
3. Run [Refreshing race results](#refreshing-race-results) again.

**Results**

The race record's `circuit` value matches a key in `circuits`, and the sync summary no longer warns that the circuit is missing.

**What to do next**

Preview the Circuits view, then publish the data update.

### Adding a season

You add a season skeleton so the first Jolpica sync of a new year has a place to write race records.

**Before you begin**

- The previous season in `data/f1-data.json` is the template.
- You know the chassis name and which drivers start the year.

**Procedure**

1. Add a new key, such as `"2027"`, under `seasons`. Use the previous season as the shape, and leave its race history out of the new object.
2. Set `car`, `carImage`, and `drivers` for the new year. Add a `profiles` entry only for a driver you want on the radar chart.
3. Set `races`, `rivalConstructorStandings`, and `rivalDriverStandings` to empty arrays.
4. Run the Jolpica refresh with `--season` set to the new year.

**Results**

The sync writes race records, standings, `scheduledRounds`, and `teamPosition` into the new season. The roster and media paths you set remain.

**What to do next**

Refresh race strategy when the season is 2023 or later, preview, and publish.

## Correcting an editorial note

You correct a note when a classification or a race detail needs text that Jolpica does not store on its own.

**Before you begin**

- You have the source: Formula1.com or an FIA document.
- You know whether the text belongs on one driver's result or in the season banner, `meta.note`.

### Correcting a result note

You store the detail on the result so the next Jolpica sync copies it forward.

**Procedure**

1. Open the race record for that round in `data/f1-data.json`.
2. Set `note` on that driver's result to the sentence you want the dashboard to keep. A pit-lane start uses a note that contains `pit lane` or `pit-lane`.
3. For a retirement, set `status` to the label you want shown.
4. Run [Refreshing race results](#refreshing-race-results).

**Results**

The sync copies `note` when the same round and the same driver still exist. When the note mentions a pit lane, the sync sets `grid` to `0`. The sync keeps `status` while that result is still a DNF.

**What to do next**

Preview the race, then publish the data update. A note-only change does not need an OpenF1 refresh.

### Keeping a classification sentence in the season banner

You keep an extra classification sentence across Jolpica syncs by teaching the script to append it.

**Procedure**

1. Put the race detail on the result `note` when it describes one driver. Use `meta.note` for a season-level classification that the generated banner must also carry.
2. Expect the next Jolpica sync to replace `meta.note` with a generated sentence. That sentence names the data sources and the latest Grand Prix in the file.
3. Keep this sentence in `meta.note` when you still want it appended, character for character: `Monaco 2026 uses the FIA International Court of Appeal classification of 4 September 2026.`
4. To keep a new classification sentence, add the same presence check in `sync_season` in `scripts/sync-jolpica.py`, beside the Monaco sentence, and include that exact sentence in `meta.note`.

**Results**

The banner updates to the latest Grand Prix on every Jolpica sync. The script appends a classification sentence only when that exact sentence is already in `meta.note` and the script checks for it. Any other free-form rewrite of `meta.note` is replaced on the next sync.

**What to do next**

Preview the footer note, then publish.

## Changing dashboard code

You bump the cache token after you edit a dashboard script or the stylesheet, so GitHub Pages clients load the new file.

**Before you begin**

- You edited `css/styles.css`, `js/config.js`, `js/data.js`, `js/charts.js`, or `js/app.js`.
- You previewed the change on the local server.

**Procedure**

1. In `index.html`, set the `?v=` query on the stylesheet link and on all four local script tags to the same new token. Use the date you ship the change, as `YYYYMMDD`. The current token is `20261125`.
2. Keep the script order: `js/config.js`, `js/data.js`, `js/charts.js`, `js/app.js`.
3. Commit `index.html` with the files you changed, and push `main`. Describe the code change in the commit message. Reserve the `Data: sync …` message for a commit that contains only `data/f1-data.json`.

**Results**

Browsers that cached the previous files request the new URLs. GitHub Pages serves the updated dashboard after the push to `main`.

**What to do next**

Open the live site after the Pages rebuild and confirm the change.
