# Yulu Case Study: Demand for Shared Electric Cycles

## Problem
Yulu has seen a dip in revenue. Which factors (working day, season,
weather) significantly affect the demand for shared electric
cycles, and how well do they explain it?

## Dataset
10,886 hourly records (Jan 2011 to Dec 2012), 12 columns: datetime,
season, holiday, workingday, weather, temp, atemp, humidity,
windspeed, casual, registered, count.

## Tools
Python, pandas, NumPy, SciPy, Matplotlib, Seaborn

## Methods
Data cleaning, IQR outlier check, univariate and bivariate EDA,
correlation analysis, assumption checks (Shapiro-Wilk, Levene,
Q-Q plots), 2-sample t-test, one-way ANOVA with Tukey post-hoc,
Kruskal-Wallis and Mann-Whitney robustness checks, chi-square
test of independence

## Key Insights
- Working day vs non-working day: no significant difference in
  average demand (193 vs 189 rentals/hour, p = 0.226), but the
  pattern differs (commute peaks at 8 AM and 5-6 PM vs a midday peak)
- Weather matters: clear weather averages ~205 rentals/hour vs ~119
  in light rain/snow (about 42% lower)
- Season matters: season 3 is highest (~234), season 1 lowest (~116)
- Weather and season are dependent, but the effect is small in practice
- 2012 demand was about 65% higher than 2011

## Recommendations
Stock cycles and charged batteries for commute peaks, plan fleet
and promotions around season, use weather-based offers, and collect
more drivers (location, price, events) to build a predictive model.

## Files
- Yulu_Case_Study.pdf: full report with code, charts and insights

## Author
Geetha 
