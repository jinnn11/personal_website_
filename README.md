# Portfolio Website

The source for my personal site: <https://www.swaminathansankaran.com>

It shows eight projects in statistics, machine learning, AI and data
engineering. Each one is written up the same way: the question, what I found,
one number that sums it up, and a figure drawn from the project's own results.
The technical details are one click away for anyone who wants them. After the
projects come my experience, education, skills and a little about me.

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
- `assets/`: résumé PDF, photo, and company and school logos. The icons in
  `assets/skills/` aren't used by the page right now.

The projects, in page order, and the figures `script.js` draws for them:

| Project | Name | Figure |
| --- | --- | --- |
| 01 | Home-value price ranges | Fig. 1: how often sale prices landed inside their 90% range, by price tier, and resales above the range |
| 02 | Ad-targeting study | Fig. 2: extra visits as each ranking targets more users, and the ad's lift measured three ways |
| 03 | LLM benchmark for earnings reports | Fig. 3: one release read under two prompts, and the open-model scorecard |
| 04 | SEC filings agent | Fig. 4: one question answered by a single search and by the agent, and both scores by type of question |
| 05 | Video recommender | Fig. 5: each retriever's rank on the logged test and with full information, and the ranking step's gain |
| 06 | When to retrain | Fig. 6: the retraining loop, and how many retrains each policy used and what they gained |
| 07 | US electricity forecasts | Fig. 7: every operator's 2025 forecast skill; Fig. 8: the scroll-driven five-step chart |
| 08 | Grounding probes | Fig. 9: share of probes answered correctly, the missed left/right pairs, and where the misses landed |

## Where the chart numbers come from

The chart data sits near the top of `script.js` and copies each project's own
results files:

- Home-value price ranges ([jinnn11/cook-county-avm-conformal](https://github.com/jinnn11/cook-county-avm-conformal)):
  coverage by price tier from `results/coverage_grid.json`; the resale shares
  from the H4 table in its README.
- Ad-targeting study ([jinnn11/criteo-exposure-uplift](https://github.com/jinnn11/criteo-exposure-uplift)):
  the curves from `docs/data/curves.json` (the pre-registered estimator, user
  budgets, sampling rate 1); the three lift estimates from `results/audit.json`.
- SEC filings agent ([jinnn11/sec-filings-agent](https://github.com/jinnn11/sec-filings-agent)):
  the scores by type of question from `results/by_type.csv`, with the overall
  scores from `results/summary.csv`; the example question from
  `data/test_questions.jsonl`, and both systems' steps and answers to it from
  their saved runs in `results/runs/`.
- Video recommender ([jinnn11/kuairec-two-stage](https://github.com/jinnn11/kuairec-two-stage)):
  `results/headline.json`.
- US electricity forecasts ([jinnn11/grid-forecast-audit](https://github.com/jinnn11/grid-forecast-audit)):
  national error from `results/figures/national_by_year.csv`; each operator's
  2025 error and skill from `results/figures/q1_mape_2025.csv`; California ISO
  and Southwest Power Pool by year from `results/figures/q2_mape_by_year.csv`.
  The corrected values come from the audit's "All corrections" variant, run
  with the repository's own code (`grid_audit.audit`); California ISO's 2025
  values match `results/audit.md`.
- The other three projects: the numbers in each project's own write-up (its
  README, and `RESULTS.md` where there is one).

## When something changes

1. Update the project's text in `index.html`.
2. Update its chart data in `script.js`.
3. After editing `styles.css` or `script.js`, bump the `?v=` on its link in
   `index.html` so browsers fetch the new file.
4. If the résumé changes, replace `assets/swaminathan_resume.pdf` and bump the
   `?v=` on every link to it.

The charts use two series colors, vermilion and blue, checked for color-vision
deficiency on both themes. A legend or a direct label always says which series
is which, so color is never the only cue.
