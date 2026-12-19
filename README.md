# Which Pitching Skills Drive Runs Allowed? — STAT 325 Final Project

Final project for **STAT 325: Data Analysis and Linear Models** (Case Western Reserve
University, Fall 2026): *Which Pitching Skills Drive Runs Allowed? A Regression Analysis of
2026 Major League Pitchers*. It uses multiple linear regression on 2026 MLB pitching
statistics to find out which pitching skills explain how many runs a pitcher allows, and how
much each one matters.

**Read the paper:** [`Final_Paper.pdf`](Final_Paper.pdf)

## Research question

**Which pitching skills best explain how many runs a pitcher allows, and how much does each
one matter?**

- How strongly are strikeouts, walks, home runs and hit batters per nine innings each
  associated with ERA, holding the others fixed?
- Do those effects differ between left- and right-handed pitchers, or between starters and
  relievers?
- Does a pitcher's tendency to induce ground balls rather than fly balls help explain run
  prevention beyond those rates?

## Repository contents

| File | What it is |
|---|---|
| `Final_Paper.pdf` | The final paper (introduction, methods, results, discussion, conclusion). |
| `Final_Project_Code.Rmd` | R Markdown source with all of the code behind the paper, in the order the paper uses it. |
| `Final_Project_Code.pdf` | The knitted code file, with its output. |
| `mlb_2026_pitchers.csv` | The dataset: 2026 regular-season season totals from the MLB Stats API, one row per pitcher (868 pitchers, 74 columns), downloaded Oct 28, 2026. Traded pitchers have one combined row. |
| `project-updates/` | The earlier project updates: research questions, introduction and methods drafts. |

## Data and variables

- **Response:** ERA, the earned runs a pitcher allows per nine innings.
- **Predictors:** strikeouts, walks, home runs and hit batters per nine innings (the four
  outcomes behind FIP), the ground-out-to-air-out ratio, throwing hand, and role (starter or
  reliever). Runs, hits and opponents' batting averages are left out because they either feed
  into ERA directly or mostly reflect the defense.
- **Cleaning:**
  - MLB writes innings in thirds (200.2 means 200⅔), so innings were converted to decimals
    before computing rates.
  - Only pitchers with **at least 40 innings** are kept, which removes the 56 position players
    who pitched in lopsided games and the extreme ERAs that come from a few innings. That
    leaves **389 pitchers** with ERAs from 1.01 to 7.34 (median 3.86).
  - Because 164 pitchers both started and relieved, a pitcher counts as a **starter** if at
    least half of his appearances were starts. The sample has 183 starters, 206 relievers and
    119 left-handers, with no missing values.

## Methods and results

1. **Full model.** ERA regressed on all seven predictors explains 53.8% of the variation, and
   every VIF is below 1.3.
2. **Model selection.**
   - Partial F-tests found no evidence that the effects of the five rates differ by role
     (F = 0.40, p = 0.848) or by throwing hand (F = 0.76, p = 0.576).
   - The ground-out-to-air-out ratio (p = 0.964) and throwing hand (p = 0.576) were not
     significant, and dropping both together did not worsen the model (F = 0.16, p = 0.854).
     Stepwise AIC selection removed the same two, and the reduced model has a lower AIC
     (939.7 vs. 943.4).
3. **Transformation.** The reduced model's residuals were right-skewed (Shapiro-Wilk
   p < 0.001). The Box-Cox log-likelihood peaked at **λ̂ = 0.54** with a 95% CI of 0.33 to
   0.75, which excludes 1, so the model was refit with **√ERA** as the response.
4. **Diagnostics.**
   - Shapiro-Wilk still rejects (W = 0.990, p = 0.009), but the departure is mild and n = 389.
   - No strong pattern against the fitted values (score test p = 0.316), but residual
     variance is larger for relievers (χ² = 20.58, p < 0.001). An innings-weighted refit left
     every predictor significant (all p < 0.005) with similar coefficients.
   - Repeating the selection tests on the square-root scale gave the same results
     (all p > 0.5).
   - No pitcher is influential (largest Cook's distance 0.033, against a cutoff of 0.89). Four
     relievers have studentized residuals beyond ±3; removing them changes no coefficient by
     more than 0.05, so they were kept.
5. **Final model** (n = 389, R² = 0.548, F = 93.05 on 5 and 383 df, p < 0.001; every predictor
   significant at the 1% level):

   ```
   sqrt(ERA) = 1.537 − 0.041·K/9 + 0.095·BB/9 + 0.350·HR/9 + 0.120·HBP/9 + 0.065·Starter
   ```

   For a pitcher at the median ERA of 3.86, the change in ERA is (√3.86 + β̂)² − 3.86:

   | Term | Estimate | 95% CI | p-value | Change in ERA |
   |---|---|---|---|---|
   | Strikeouts per 9 | −0.041 | −0.052 to −0.029 | < 0.001 | −0.158 |
   | Walks per 9 | 0.095 | 0.074 to 0.116 | < 0.001 | +0.381 |
   | Home runs per 9 | 0.350 | 0.303 to 0.397 | < 0.001 | +1.498 |
   | Hit batters per 9 | 0.120 | 0.055 to 0.186 | < 0.001 | +0.487 |
   | Starter (vs. reliever) | 0.065 | 0.022 to 0.107 | 0.003 | +0.258 |

6. **Train/test check.** The data were split at random (`set.seed(325)`) into 272 training
   pitchers (70%) and 117 testing pitchers (30%). Refit on the training set, the coefficients
   kept the same signs and similar sizes. The RMSE was **0.88 runs** on the testing set
   (0.77 on the training set), against **1.20** for predicting the mean, and the predictions
   explain **46.3%** of the variation in testing-set ERA. Predictions ran slightly low on
   average (by 0.14 runs), and misses were larger for relievers (average absolute error 0.77
   vs. 0.59 runs for starters).

## Key findings

- Strikeouts, walks, hit batters and home runs together explain a little over half of the
  variation in ERA among regular pitchers, and each one matters on its own.
- **Home runs are by far the most costly per event:** about +1.50 runs of ERA per extra home
  run per nine, roughly three to four times an extra walk or hit batter and about nine times
  the benefit of an extra strikeout. These costs are close to the fixed FIP weights (1.44 per
  HR, 0.33 per BB or HBP, −0.22 per K, per nine innings).
- Across the real spread of pitchers, a one-standard-deviation change moves a typical
  pitcher's ERA by about 0.65 runs for home runs, 0.39 for walks, 0.29 for strikeouts and only
  0.15 for hit batters.
- Handedness added nothing, and there was no evidence the rates are worth more in one role
  than the other. Starters allow about a quarter of a run more than relievers with the same
  rates.
- Ground-ball tendency added nothing beyond the other rates; the ground-out-to-air-out ratio
  is correlated with home run rate (r = −0.30).

The fielding-independent view of pitching held up well in 2026. Limitations: one season of
observational data, no park, defense or batted-ball quality adjustments, and a 40-inning
cutoff, so the results apply to regular pitchers.

## Reproducing the analysis

You need R with `tidyverse`, `MASS`, `car`, `knitr` and `rmarkdown`, plus a LaTeX
installation for PDF output. Keep the CSV in the same folder as the `.Rmd`, then run:

```r
rmarkdown::render("Final_Project_Code.Rmd")
```

## Data source

MLB Advanced Media. (2026). *MLB Stats API: 2026 regular-season pitching statistics*
[Data set]. https://statsapi.mlb.com/

Author: Ravi Corrie
