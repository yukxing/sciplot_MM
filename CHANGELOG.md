# SciPlot YX — Development changelog

This log tracks independent enhancements in the YX fork of [SciPlot](https://github.com/malcmcmreal/sciplot). Entries describe motivation, implementation, validation and upstream contribution status. Dates use YYYY-MM-DD.

## Feature 001 — Custom major tick intervals

- Date: 2026-12-15
- Status: Initial browser validation passed; further testing pending
- Upstream status: Not submitted
- Feature branch: [feature/major-tick-intervals](https://github.com/yukxing/sciplot_MM/tree/feature/major-tick-intervals)

### Motivation

Control crowded axis labels, particularly for geochemical data in ppm, without rescaling the underlying data.

### Changes

- Added independent X and Y major tick interval inputs under Axes → Ticks & grid.
- Blank inputs retain automatic tick spacing.
- Added a fixed-interval locator for eligible linear numeric axes, with fallback for excessive tick counts and invalid intervals.
- Preserved existing radial and polar plot logic and excluded logarithmic and categorical axes from custom intervals.
- Added configuration compatibility handling and README documentation.
- Bumped Python and JavaScript asset versions after the initial browser test exposed stale-resource behaviour.

### Files

`index.html`, `app.js`, `plotter.py`, `README.md`.

### Validation

- [x] Browser scatter plot: X interval 100 ppm and Y interval 50 Ma visibly applied.
- [x] Minor ticks remained visible.
- [x] Displayed regression equation and R² unchanged in the tested plot.
- [ ] Blank/default settings and old project compatibility.
- [ ] Invalid or very small intervals; inverted, logarithmic and categorical axes.
- [ ] Other plot types, multi-panel figures and shared ranges.
- [ ] PDF/SVG/PNG export and saved-project round trip.

No automated regression suite or comprehensive browser test has been completed. The cache fix resolved the observed symptom; the exact cache state was not independently inspected.

### Commits

- [c6f48ff — Add configurable major tick intervals for linear axes](https://github.com/yukxing/sciplot_MM/commit/c6f48ffb674da06649a2e928bc5b41d84b85f9d9)
- [68b40a5 — Bump asset versions to load updated tick locator](https://github.com/yukxing/sciplot_MM/commit/68b40a53c1d711625dea2ea4af40b58b4d46c607)

### Upstream review

Compare against current upstream before submission, resolve overlapping changes, complete relevant validation, and prepare a focused pull request. No pull request has been opened.

## Fix 002 — Individual legend item visibility

- Date: 2026-12-15
- Status: Implemented; browser validation pending
- Upstream status: Not submitted
- Feature branch: [fix/legend-item-visibility](https://github.com/yukxing/sciplot_MM/tree/fix/legend-item-visibility)

### Motivation

Numeric sample IDs collapsed into identical legend keys. Hiding mapped entries could incorrectly remove a regression label because the layout reused unfiltered mapped entries.

### Changes

- Preserve literal sample IDs; normalise changing values only for recognised statistical labels.
- Filter base and mapped legend entries separately before layout.
- Update UI help and asset versions.
- Files: `plotter.py`, `app.js`, `index.html`.

### Validation

- [ ] All nine sample IDs appear independently.
- [ ] Hide and restore a sample, mapped title and regression label independently.
- [ ] Data points and regression line remain unchanged.
- [ ] Test old saved hidden keys, other statistical labels, shared legends and export.
- [ ] Compare current upstream before PR.

Existing saved hidden keys that previously collapsed numeric IDs may need to be cleared. No browser or automated tests have been completed for this fix.

### Commits

- [Independent fix](https://github.com/yukxing/sciplot_MM/commit/58bb298f3f9b3c8a5a70c186d79f9d0734723289)
- [YX integration](https://github.com/yukxing/sciplot_MM/commit/15bc2fa5d5df994193e4e35db0914e1dac0bd992)

## Features 003–004 — Collapsible legend groups and combined colour/shape keys

- Date: 2026-12-15
- Status: Initial browser validation passed (user confirmed; collapsed controls and combined coloured markers visible).
- Upstream status: Not submitted
- Changes: collapse mapped legend groups by default, allow group and individual visibility controls, combine categorical colour and shape keys when their source column and category sets match.
- Files: plotter.py, app.js, index.html.
- Validation: collapsed controls and combined symbols confirmed in scatter plot; detailed toggle behaviour, distinct mapping columns, open markers, shared legends and exports remain undocumented or untested.
- Commit: [ae0b532](https://github.com/yukxing/sciplot_MM/commit/ae0b532a9f9b178565fe1cfac9bbfd27c0ab1e1d).
- Limitations: existing label-based visibility keys are shared across groups with identical labels; shared multi-panel legend controls require further review.

## Feature 005 — Custom histogram appearance

- Date: 2026-12-15
- Status: Implemented; browser validation pending
- Upstream status: Not submitted
- Changes: preset and custom fill colours, independent fill opacity, custom bin edge colour and width. Existing series colours and automatic opacity remain defaults. Bin-statistic colouring retains precedence; outline-only series retain their line width control.
- Files: index.html, app.js, plotter.py.
- Validation pending: single and multiple series, bin-statistic colours, saved projects and export.

## Features 006–007 — Histogram counting uncertainty and uncertainty-aware KDE

- Date: 2026-12-15
- Status: Implemented; testing pending.
- Counting intervals: Poisson sqrt(k), Garwood 95%, binomial SD and Wilson 95%; N is the in-range count per series. Independent error bar styling.
- Independent Gaussian uncertainty-broadened KDE: constant, relative or column uncertainty, 1σ/2σ, separate bandwidth and line styling. Invalid rows omitted from this curve only.
- Defaults off; count/density scaling supported. No browser, numerical or export tests completed.
- Upstream status: Not submitted; separate PR branches pending.

## Fix — Histogram uncertainty runtime and layout

- Date: 2026-12-15
- Removed SciPy dependency from counting intervals; Garwood bounds now use numerical Poisson CDF inversion.
- Moved Uncertainty to the bottom of Plot, visible for histograms only.
- Browser and numerical validation pending.

## Feature 008 — KDE uncertainty envelope

- Date: 2026-12-15
- Optional pointwise 68%/95% Monte Carlo measurement-error envelope, fixed baseline bandwidth, reproducible seed, independent fill styling and central curve visibility.
- Default off; 500 iterations; no new dependencies. Large datasets may render slowly.
- Browser, numerical and export validation pending; upstream not submitted.

## Feature 009 — Inset histogram

- Date: 2026-12-15
- Optional per-panel inset histogram for Cartesian XY plots; column, position, size, bins, colours, opacity, edge width, labels and axis limits configurable.
- Uses union of valid non-excluded main-table series rows; other sheets not included. Default off.
- Browser and export validation pending; upstream not submitted.

## Feature 010 — KDE FWHM annotation

- Date: 2026-12-16
- Optional half-maximum horizontal segment and numeric label for standard KDE; configurable colour, width, style, opacity and label size. Linear interpolation of plotted KDE crossings; highest connected peak region, warning for disconnected regions or missing crossings.
- Default off. Browser, filled KDE and export validation pending; upstream not submitted.

## Contribution workflow

- Keep fork `main` aligned with upstream; use `YX` for the deployed working version.
- Start independent feature/fix branches from an appropriate upstream-aligned base, not from an accumulation of unrelated YX changes.
- Keep one logical feature per upstream pull request. Integrate tested changes into YX separately.
- Record motivation, changes, affected files, commit links, tests and upstream status here.
- Bump the relevant asset version numbers when changing browser-loaded code.
- Use synthetic or public test data; do not commit unpublished research data.
- Do not open upstream pull requests or merge upstream changes without the owner's approval.

## Template for future entries

### Feature/Fix NNN — Title

- Date:
- Status:
- Upstream status:
- Feature branch:

**Motivation:**

**Changes:**

**Files:**

**Validation (passed / pending):**

**Commits:**

**Upstream review / PR link:**
