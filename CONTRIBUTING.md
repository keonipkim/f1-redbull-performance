# Contributing

You report a data error or propose a change through a GitHub issue or a pull request on [keonipkim/f1-redbull-performance](https://github.com/keonipkim/f1-redbull-performance).

Maintainer procedures, including sync order and the fields each script preserves, are in [MAINTAINING.md](MAINTAINING.md).

## Before you begin

- The license is MIT. See [LICENSE](LICENSE).
- The dashboard is static HTML, CSS, and JavaScript. You work from a clone of the repository.
- Data sync uses Python 3 and the scripts in `scripts/`. Those scripts use the Python standard library only.
- You need network access to run a Jolpica or OpenF1 sync, and to preview the page, because Chart.js and Luxon load from a CDN.

## Reporting an error

You open an issue when a result, a strategy block, or a view is wrong.

**Before you begin**

- You know the season and the round.
- You know the source: Jolpica, OpenF1, Formula1.com, or an FIA document.

**Procedure**

1. Open a [new issue](https://github.com/keonipkim/f1-redbull-performance/issues/new).
2. Name the season, the Grand Prix, and the round.
3. State the value the dashboard shows and the value the source shows.
4. Link the source.
5. For a broken view, name the season selected in the dashboard and attach a screenshot.

**Results**

The issue contains enough detail to reproduce the error.

**What to do next**

When you can make the correction yourself, propose the change in a pull request.

## Proposing a change

You propose a change on a branch from `main`, with one concern per pull request.

**Before you begin**

- You can push a branch to this repository, or you work from a fork.
- For a race-record change, you ran the relevant sync with `--dry-run` before you edit generated fields by hand. The Jolpica sync overwrites grid, finish, and points. Put hand-authored text in `note`. See [MAINTAINING.md](MAINTAINING.md).

**Procedure**

1. Create a branch from `main`.
2. Make the change. Follow [MAINTAINING.md](MAINTAINING.md) for a data refresh, a driver, a circuit, a note, or a script edit.
3. Preview the dashboard from the repository root:

   ```bash
   python3 -m http.server
   ```

   Open `http://127.0.0.1:8000/`.
4. Open a pull request into `main`.

**Results**

The pull request contains one concern, and the description follows [Describing the pull request](#describing-the-pull-request).

**What to do next**

Describe the change in the pull request so a reviewer can check the source.

## Describing the pull request

You describe the change so a reviewer can check the season, the source, and what you ran.

**Procedure**

1. State the season and the round when the change touches a race record or a strategy block.
2. Name the source: Jolpica, OpenF1, Formula1.com, or an FIA document.
3. Attach a screenshot when the change is visual.
4. List the commands you ran, including `--dry-run`, the write, and `--check` when you refreshed data.

**Results**

A reviewer can match the diff to a source and to the sync output.

## What maintainers check

A maintainer accepts a pull request that meets these conditions:

- The pull request covers one concern.
- Generated race-record fields come from `scripts/sync-jolpica.py`. Hand-authored edits are limited to notes, the roster, profiles, media paths, and circuit metadata.
- A strategy block comes from `scripts/sync-openf1.py`, and that refresh follows the Jolpica refresh for the same Grand Prix.
- A change to `css/styles.css` or to a file in `js/` updates the `?v=` token on the stylesheet link and on all four local script tags in `index.html`.
- Data and code that land on `main` publish through GitHub Pages. The live site updates from that push.
