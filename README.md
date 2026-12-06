# F1 Performance Dashboard

Interactive client-side web dashboard analyzing Formula 1 constructor performance from 2021 to the current 2026 season, with strong emphasis on championship runs and driver-level comparisons.

Built as a single-page application using vanilla HTML, CSS, and JavaScript.

### Documentation

- [MAINTAINING.md](MAINTAINING.md) — standard operating procedures for refreshing data, publishing the site, and editing drivers, circuits, and notes.
- [CONTRIBUTING.md](CONTRIBUTING.md) — how to report a data error and open a pull request.

### Key Features
- Global season selector (2021–2026, including the in-progress 2026 season)
- Championship overview with wins, podiums, points, poles, and fastest laps
- Head-to-head comparison of any two team drivers in a season
- Driver performance explorer with places gained/lost analysis
- Circuit-by-circuit historical performance
- Race strategy from 2023 onward: tyre stints, pit stops, and session weather
- Interactive visualizations including line charts, stacked bars, radar, and doughnut charts
- Responsive design with light/dark theme support (dark by default)

### Live Demo
https://keonikim.com/f1-redbull-performance/

### Tech Stack
- HTML5, CSS3, Vanilla JavaScript
- Chart.js for data visualization
- Luxon for date handling

### Data Source
Per-race records compiled from official Formula 1 results via the open [Jolpica/Ergast](https://api.jolpi.ca/ergast/) motorsport results database, cross-checked against [Formula1.com results](https://www.formula1.com/en/results). Season and championship statistics are computed client-side from the raw race records. 2026 data runs through the Abu Dhabi Grand Prix (round 23 of 23). Monaco 2026 uses the FIA International Court of Appeal classification of 4 September 2026.

Supporting references: [OpenF1](https://openf1.org/) (tyre stints, pit stops, and race weather from 2023 onward, synced into this file), [FIA documents](https://www.fia.com/documents), [Jolpica-F1 repo](https://github.com/jolpica/jolpica-f1). The original Ergast API is deprecated past 2024. Jolpica remains the source for results and championship points. OpenF1 does not cover 2021–2022.

### Refreshing after a Grand Prix

The commands below are the quick path. The full procedure, including the order of the two syncs and what each script preserves, is in [MAINTAINING.md](MAINTAINING.md).

Sync the latest Red Bull race/sprint results and championship standings into `data/f1-data.json`:

```bash
# See what would change (no write)
python3 scripts/sync-jolpica.py --dry-run

# Apply update for the latest season in the file
python3 scripts/sync-jolpica.py

# Or pin a year / check if local data is behind Jolpica
python3 scripts/sync-jolpica.py --season 2026
python3 scripts/sync-jolpica.py --check
```

The script preserves editorial DNF notes, radar profiles, photo paths, and any OpenF1 strategy already stored on a race. After a good sync, commit and push — this repo is a static GitHub Pages site, so **the live site updates only when the updated JSON is on `main`** (Pages rebuilds after the push; CDN may take a few minutes).

```bash
git add data/f1-data.json
git commit -m "Data: sync 2026 through latest GP"
git push origin main
```

### Race strategy (2023 onward)

Tyre stints, pit-stop timing, and a one-line weather summary come from the public [OpenF1](https://openf1.org/) API. They are stored on each 2023+ race in `data/f1-data.json` and do not replace Jolpica results. The page never calls OpenF1 itself.

After a Jolpica sync for a new Grand Prix, pull strategy for that season (or leave `--season` off to refresh 2023 onward):

```bash
# See what would change (no write)
python3 scripts/sync-openf1.py --dry-run --season 2026

# Write strategy onto the race records
python3 scripts/sync-openf1.py --season 2026

# Exit 0 when every matched race already has strategy
python3 scripts/sync-openf1.py --check
```

A full refresh waits about two seconds between requests, so 2023–2026 takes roughly 10–15 minutes. Then commit and push the JSON the same way as a results sync. The live site updates only from that push.

### Media
Driver portraits and car shots live under `assets/drivers/` and `assets/cars/`. Paths are optional fields on each season driver (`photo`, plus `carImage` / `car` when that driver should not share the season chassis shot) and season (`carImage`). Images are Wikimedia Commons sources used for illustration; replace with your own assets as needed.

Chassis photos are year-specific: RB16B (2021), RB18 (2022), RB19 (2023), RB20 (2024), RB21 (2025), RB22 (2026). Hadjar's 2026 card uses his own RB22 (Liauzh, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0)). Lawson's 2026 card uses a 2026 portrait (Yu Chu Chin, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)) and his VCARB 03 (Liauzh, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0)).

### Driver Coverage
- **2021–2024:** Max Verstappen and Sergio Pérez (the full-season pairing in all four years)
- **2025:** Verstappen, Liam Lawson (rounds 1–2), and Yuki Tsunoda (round 3 onward)
- **2026:** Verstappen and Isack Hadjar; Liam Lawson substituted at the Dutch, Italian, and Spanish Grands Prix (rounds 12–14) after Hadjar's wrist injury. Hadjar returned at the Azerbaijan Grand Prix (round 15). Verstappen took Red Bull's first 2026 win at the Bahrain Grand Prix in Malaysia (round 16), then won the Singapore sprint and Grand Prix from pole (round 17). Hadjar started that race from the pit lane after a sprint power-unit retirement and no qualifying time. At the United States Grand Prix (round 18) Verstappen qualified P2 and finished P3; Hadjar qualified P3 and finished P6. Verstappen won the Mexico City Grand Prix (round 19) from fifth after a one-place penalty, his third win of 2026; Hadjar recovered to P9 after an opening-lap spin. At the Brazilian Grand Prix (round 20) Norris won, Verstappen finished P2 from 21st after a 30-place power-unit penalty, and Hadjar finished P3 from fifth. At the Las Vegas Grand Prix (round 21) Verstappen won from pole, his fourth win of 2026; Hadjar qualified P4 and finished P15. At the Qatar Grand Prix (round 22) Antonelli won; Verstappen qualified P6 and finished P4, and Hadjar qualified P5 and finished P8 after opening-lap car damage. At the Abu Dhabi Grand Prix (round 23) Verstappen started P4 and won on the penultimate lap, his fifth win of 2026, and set the fastest lap; Hadjar took his maiden pole and finished P8
