# Marketing A/B Test Analysis 🎯

Statistical analysis of a marketing campaign A/B test with 100,000 users. Tested whether a new ad campaign drove higher conversion than a control PSA.

## 📌 Headline Result
- Control conversion: **2.18%** | Variant conversion: **2.90%**
- Absolute lift: **+0.72 pp** | Relative lift: **+33.1%**
- p-value: **0.007** | 95% CI: [+0.26 pp, +1.18 pp]
- ✅ **Recommendation: Ship the variant.**

## 🔧 Tools
Python · pandas · scipy · statsmodels · matplotlib · seaborn

## 📁 Repository Structure
- `notebooks/AB_Test_Analysis.ipynb` — full statistical analysis
- `data/marketing_ab_test.csv` — dataset (100,000 users)
- `report.md` — business-facing report with recommendation

## 🧪 Methods Used
- Sample Ratio Mismatch (SRM) check
- Two-proportion z-test
- Chi-square test of independence
- 95% confidence intervals (Wilson, Wald)
- Power analysis (Cohen's h)
- Segment analysis by day and hour

## 🚀 How to Reproduce
```bash
pip install -r requirements.txt
jupyter notebook notebooks/AB_Test_Analysis.ipynb
```

## 👤 Author
[Preethi Baswa] · [www.linkedin.com/in/preethi-baswa-128a8b250] · [preethibaswa@gmail.com]