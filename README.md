# What Drives a Pitcher's ERA? — STAT 325 Final Project

Final project for **STAT 325: Data Analysis and Linear Models** (Case Western Reserve
University, Fall 2026). It uses multiple linear regression on 2026 MLB pitching statistics
to find out which pitching skills explain how many runs a pitcher allows, and how much each
one matters.

## Research question

**Which pitching skills best explain how many runs a pitcher allows, and how much does each
one matter?**

- How much do strikeouts, walks, home runs and hit batters per nine innings affect ERA?
- Do those effects differ between left- and right-handed pitchers, or between starters and
  relievers?
- Does getting ground balls instead of fly balls matter once those rates are accounted for?

## Repository contents

| File | What it is |
|---|---|
| `mlb_2026_pitchers.csv` | The dataset: 2026 regular-season season totals from the MLB Stats API, one row per pitcher (868 pitchers, 74 columns), downloaded Oct 28, 2026. Traded pitchers have one combined row. Rows are sorted by ERA. |
| `Project Update 1 - Research Questions.pdf` | The research question and sub-questions. |
| `Project Update 2 - Introduction.docx` | Introduction: background (McCracken's work on balls in play, FIP) and why the question matters. |
| `Project Update 3 - Methods.docx` | Methods: data source, the response and predictors, and how the data were cleaned. |
| `Project Update 4 - Results.Rmd` | R Markdown source for the analysis and the results write-up. |
| `Project Update 4 - Results.pdf` | The knitted results report. |

## Data and variables

- **Response:** `era`, which is earned runs allowed per nine innings.
- **Predictors** (all computed from season totals using decimal innings):
  strikeouts per 9 (K/9), walks per 9 (BB/9), home runs per 9 (HR/9), hit batters per 9
  (HBP/9), ground-out-to-air-out ratio (`groundOutsToAirouts`), throwing hand (`throws`),
  and role.
- **Cleaning:**
  - Only pitchers with **at least 40 innings** are kept, which leaves **389 pitchers**.
    This drops the 56 position players who pitched in blowouts, along with the extreme ERAs
    that come from tiny samples.
  - A pitcher counts as a **starter** if at least half of his appearances were starts.
    That gives 183 starters and 206 relievers. The sample has 270 right-handers and 119
    left-handers.
- Runs, hits, WHIP and opponents' batting average are left out as predictors, because they
  either feed directly into ERA or mostly measure the defense.

## Methods and results (summary)

1. **Full model.** ERA was regressed on all seven predictors. It explains R² = 0.538 of the
   variation, and every VIF is below 1.3.
2. **Model selection.**
   - Partial F-tests found no interactions with role (p = 0.85) or with throwing hand
     (p = 0.58).
   - The ground-out/air-out ratio and throwing hand could both be dropped (F = 0.16,
     p = 0.85). Stepwise AIC selection agreed.
3. **Transformation.** The residuals were right-skewed. Box-Cox gave λ̂ = 0.54 with a 95%
   CI of 0.33 to 0.75, so the response was changed to **√ERA**.
4. **Diagnostics.**
   - No observation was influential (largest Cook's distance was 0.033).
   - Residual variance was larger for relievers. An innings-weighted refit was run as a
     sensitivity check and did not change the conclusions.
5. **Final model** (n = 389, R² = 0.549, every predictor significant at the 1% level):

   ```
   sqrt(ERA) = 1.537 − 0.041·K/9 + 0.095·BB/9 + 0.350·HR/9 + 0.120·HBP/9 + 0.065·Starter
   ```

   For a pitcher at the median ERA of 3.86, the model gives these changes in ERA:
   - One more home run per 9 innings: about **+1.50**
   - One more hit batter per 9: **+0.49**
   - One more walk per 9: **+0.38**
   - One more strikeout per 9: **−0.16**
   - Being a starter rather than a comparable reliever: **+0.26**
6. **Validation.** On a 70/30 train/test split (`set.seed(325)`), the test RMSE was
   **0.88 runs**, against 1.20 for predicting the mean, with a test R² of 0.46.

Getting ground balls adds nothing once strikeout, walk, home run and hit-batter rates are in
the model. That agrees with the idea behind Fielding Independent Pitching (FIP).

## Reproducing the analysis

You need R (developed on 4.3.3) with `tidyverse`, `MASS`, `car`, `knitr` and `rmarkdown`,
plus a LaTeX installation for PDF output. Keep the CSV in the same folder as the `.Rmd`,
then run:

```r
rmarkdown::render("Project Update 4 - Results.Rmd")
```

## Data source

MLB Advanced Media. (2026). *MLB Stats API: 2026 regular-season pitching statistics*
[Data set]. https://statsapi.mlb.com/

Author: Ravi Corrie
