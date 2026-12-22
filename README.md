# Portfolio Website

The source for my personal site: <https://www.swaminathansankaran.com>

I write each project up as a finding: the question, what I built, what the
evidence says, and where it stops. Each one opens in plain language for anyone
reading, has an "Under the hood" paragraph for engineers, and has one figure
drawn from the project's own results.

The site is plain HTML, CSS and JavaScript, with no build step and no
dependencies. It opens in a dark "night" theme, with a light "day" theme a
click away.

## Run it locally

From this folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy

Vercel hosts the site from this repository. Pushing to `main` publishes it;
pushing any other branch makes a preview. There is no build command, and the
site is served from the repository root.

## What's where

- `index.html`: every word on the page, in the order it appears
- `styles.css`: colors for both themes, layout and the chart styles
- `script.js`: the charts and the page's small interactions (the index menu,
  the theme toggle, the copy-email button, scroll effects)
- `assets/`: résumé PDF, photo, school logos and skill icons

The findings, in page order, and the figures `script.js` draws for them:

| Finding | Project | Figure |
| --- | --- | --- |
| 01 | Video recommender | Fig. 1: each retriever's rank on the logged test and with full information, and the ranking step's gain |
| 02 | Ad-targeting study | Fig. 2: extra visits as each ranking targets more users, and the ad's lift measured three ways |
| 03 | Home-value price ranges | Fig. 3: how often sale prices landed inside their 90% range, by price tier, and resales above the range |
| 04 | LLM benchmark for earnings releases | Fig. 4: one release read under two prompts, and the open-model scorecard |
| 05 | Grid forecast audit | Fig. 5: every operator's 2025 forecast skill; Fig. 6: the scroll-driven five-step chart |
| 06 | Retraining and drift | Fig. 7: the retraining loop and the before/after bars |
| 07 | Grounding probes | Fig. 8: share of probes answered correctly, the missed left/right pairs, and where the misses landed |
| 08 | Tampered CT scans | Fig. 9: the 16 CT slices the model reads, and how the five designs scored |

## Where the chart numbers come from

The chart data sits near the top of `script.js` and copies each project's own
results files:

- Video recommender ([jinnn11/kuairec-two-stage](https://github.com/jinnn11/kuairec-two-stage)):
  `results/headline.json`.
- Ad-targeting study ([jinnn11/criteo-exposure-uplift](https://github.com/jinnn11/criteo-exposure-uplift)):
  the curves from `docs/data/curves.json` (the pre-registered estimator, user
  budgets, sampling rate 1); the three lift estimates from `results/audit.json`.
- Home-value price ranges ([jinnn11/cook-county-avm-conformal](https://github.com/jinnn11/cook-county-avm-conformal)):
  coverage by price tier from `results/coverage_grid.json`; the resale shares
  from the H4 table in its README.
- Grid forecast audit ([jinnn11/grid-forecast-audit](https://github.com/jinnn11/grid-forecast-audit)):
  national error from `results/figures/national_by_year.csv`; each operator's
  2025 error and skill from `results/figures/q1_mape_2025.csv`; California ISO
  and Southwest Power Pool by year from `results/figures/q2_mape_by_year.csv`.
  The corrected values come from the audit's "All corrections" variant, run
  with the repository's own code (`grid_audit.audit`); California ISO's 2025
  values match `results/audit.md`.
- The other findings: the numbers in each project's README.

## When something changes

1. Update the finding's text in `index.html`.
2. Update its chart data in `script.js`.
3. After editing `styles.css` or `script.js`, bump the `?v=` on its link in
   `index.html` so browsers fetch the new file.
4. If the résumé changes, replace `assets/swaminathan_resume.pdf` and bump the
   `?v=` on every link to it.

The charts use two series colors, vermilion and blue, checked for color-vision
deficiency on both themes. A legend or a direct label always says which series
is which, so color is never the only cue.
