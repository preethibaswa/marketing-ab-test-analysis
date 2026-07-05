# Marketing A/B Test — Business Report

**Test:** New ad campaign (variant) vs Public Service Announcement (control)
**Sample:** 100,000 users
**Primary metric:** Conversion rate
**Analyst:** \[Your Name]
**Date:** \[Analysis Date]

\---

## 🎯 Recommendation: **Ship the new ad campaign.**

The new campaign converts users at a meaningfully higher rate than the control, the difference is statistically robust, and the test had sufficient statistical power to trust the result. Roll it out to 100% of traffic, with a follow-up review after 30 days.

\---

## 📊 Headline Results

|Metric|Control (PSA)|Variant (Ad)|Difference|
|-|-|-|-|
|Users|4,038|95,962|—|
|Conversions|88|2,784|—|
|**Conversion rate**|**2.18%**|**2.90%**|**+0.72 pp**|
|Relative lift|—|—|**+33.1%**|

**Statistical confidence**

* p-value: **0.007** (well below the 0.05 threshold)
* 95% confidence interval for the lift: **\[+0.26 pp, +1.18 pp]**
* Achieved statistical power: **82%**

The entire confidence interval lies above zero, meaning we are 95% confident the true lift is positive — not a fluke.

\---

## 💡 What This Means for the Business

If the campaign were rolled out to a similar audience of 1 million users:

* At the **worst plausible end** of the confidence interval (+0.26 pp), we'd expect roughly **2,600 additional conversions** vs the PSA baseline.
* At the **most likely lift** (+0.72 pp), we'd expect roughly **7,200 additional conversions**.
* At the **best plausible end** (+1.18 pp), we'd expect roughly **11,800 additional conversions**.

Even the conservative scenario represents a substantial commercial win.

\---

## 🔍 Segment Insights — Where the Lift Comes From

Not all users respond equally. Breaking down the lift by day of week and time of day surfaces where the campaign works best:

**Strongest days**

* **Friday:** +1.82 pp lift
* **Saturday:** +1.82 pp lift

**Weakest day**

* **Tuesday:** slight negative lift (variant underperformed by \~0.5 pp) — likely noise given the small control cell, but worth monitoring.

**Best time window**

* **Afternoon (12 PM – 5 PM):** +1.08 pp lift — the strongest hour-bucket response.

**Recommended tactical follow-up:** consider concentrating ad spend on Fridays, Saturdays, and weekday afternoons to maximize incremental conversion.

\---

## ✅ Experiment Validity Checks

Before trusting the result, three checks were performed:

1. **Sample Ratio Mismatch (SRM):** The actual 96/4 split matched the intended split (χ² p = 0.54). Randomization worked as designed.
2. **Covariate balance:** Ad exposure (mean and median `total ads` per user) was nearly identical across the two groups, confirming the groups were comparable before the test began.
3. **Statistical robustness:** The two-proportion z-test and an independent chi-square test agreed on the conclusion (both p < 0.01).

The experiment is internally valid.

\---

## ⚠️ Caveats \& Considerations

* **Imbalanced group sizes.** The control cell was small (\~4,000 users) by design. Power was still sufficient (82%), but future tests should consider a slightly larger control cell (\~7,500 users) for stronger inference on smaller effects.
* **Segment-level noise.** With only \~4K control users spread across 7 days and 24 hours, some day-of-week and hour-of-day breakdowns are noisy. Directional insights are valid; precise segment-level effect sizes are not.
* **Novelty effect not measured.** This test measured performance during the campaign window. A portion of the lift may reflect users responding to *newness* rather than the creative itself. Recommend a follow-up read at 30 and 60 days post-launch to check for wear-out.
* **No revenue metric.** Conversion rate was the only metric analyzed. Before final commitment, verify that converted users from the variant have equivalent (or better) average order value than those from control.

\---

## 📋 Suggested Next Steps

1. **Ship the variant** to 100% of traffic within the next sprint.
2. **Monitor** conversion rate weekly for the first 30 days to catch novelty wear-out.
3. **Verify** downstream metrics (revenue per conversion, retention) are not degrading.
4. **Follow up** with a segment-specific test: does concentrating spend on Fri/Sat afternoons produce even higher ROI?

\---

## 🔬 Methodology Note

* **Test:** Two-proportion z-test (two-sided), α = 0.05
* **Confidence intervals:** Wilson score interval for group rates; Wald interval for the difference
* **Effect size:** Cohen's h
* **Power analysis:** `statsmodels.stats.power.NormalIndPower`
* **Sanity checks:** Chi-square goodness-of-fit (SRM), chi-square test of independence (result agreement)

Full reproducible analysis available in `notebooks/AB\_Test\_Analysis.ipynb`.

\---

*Prepared by \[Preethi Baswa] · \[preethibaswa@gmail.com] · \[www.linkedin.com/in/preethi-baswa-128a8b250]*

