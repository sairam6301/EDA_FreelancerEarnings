# EDA_FreelancerEarnings
Task: Exploratory Data Analysis  Questions I want to answer Which platforms and job categories earn the most? Does experience level change earnings and hourly rate? Do Fixed and Hourly projects differ in earnings? Does marketing spend increase earnings? Which client regions pay best?
# CodeAlpha Data Analytics Internship: EDA on Freelancer Earnings

Exploratory Data Analysis of freelancer earnings across platforms, job categories, regions and experience levels.

## Dataset
Kaggle: *Freelancer Earnings and Job Trends* (`freelancer_earnings_bd.csv`)
1,950 freelancers, 15 columns (platform, job category, experience level, client region, earnings, hourly rate, success rate, marketing spend and more).

## Questions
1. Which platforms and job categories earn the most?
2. Does experience level change earnings and hourly rate?
3. Do Fixed and Hourly projects differ in earnings?
4. Does marketing spend increase earnings?
5. Which client regions pay best?

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels (Google Colab)

## Method
Data quality checks, distributions and outliers, group comparisons, correlation analysis, t-test, ANOVA and Tukey post-hoc test.

## Key Findings
- Earnings are very similar across platforms (about $4,923 to $5,068 average, under 3% gap). ANOVA p = 0.97.
- Job category, client region, project type and payment method showed no significant effect on earnings (all p > 0.4).
- Marketing spend has almost no relationship with earnings (r = 0.04).
- **Experience level was the only significant factor (ANOVA p = 0.027)**, but not as expected: Intermediate freelancers earned the most ($5,268), while Experts ($4,856) earned no more than Beginners ($4,933).
- Tukey post-hoc: [paste result here, e.g. which pair has reject = True]

## Limitations
- No missing values or duplicates, and weak relationships everywhere, which suggests the dataset may be synthetic. Results should not be generalized to the real freelance market.
- Six tests were run, so the one significant result may be a chance finding.

## Files
- `CodeAlpha_EDA_FreelancerEarnings.ipynb`: full analysis
- `freelancer_earnings_bd.csv`: dataset

## Charts
(Add 3 screenshots: earnings by experience level, marketing spend scatter, correlation heatmap)
