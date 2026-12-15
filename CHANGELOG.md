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
