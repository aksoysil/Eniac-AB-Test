# Eniac A/B Testing Analysis

## Project Overview

This project analyzes an A/B testing experiment conducted for Eniac's e-commerce homepage. The objective is to evaluate different homepage button versions and identify which design generates the highest click-through rate (CTR).

## Objectives

- Compare the click-through rates of four homepage button versions (A, B, C and D).
- Evaluate statistical significance using hypothesis testing.
- Conduct pairwise comparisons with Bonferroni correction.
- Explore secondary engagement metrics to support the final recommendation.

## Methodology

- Exploratory Data Analysis (EDA)
- Click-through rate (CTR) calculation
- Chi-square test of independence
- Pairwise post-hoc comparisons
- Bonferroni correction
- Data visualization

## Tools & Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy and Jupyter Notebook.

## Project Structure

- `data/`: Original experiment datasets.
- `notebooks/`: Jupyter notebook containing the analysis.
- `README.md`: Project documentation.
- `requirements.txt`: Python dependencies.

## Results

Four homepage button versions (A, B, C and D) were evaluated based on their click-through rates (CTR):

- Version A: 2.21%
- Version B: 1.25%
- Version C: 2.29%
- Version D: 0.85%

Pairwise post-hoc comparisons using the Bonferroni-adjusted significance threshold (α = 0.00833) revealed statistically significant differences between all version pairs except A and C.

Versions A and C achieved significantly higher CTRs than B and D. Version D had the lowest observed CTR.

## Conclusion

The results indicate that versions A and C are the strongest-performing alternatives in terms of click-through rate. Although version C achieved the highest observed CTR, its performance was not statistically significantly different from version A.

Further evaluation of secondary engagement metrics, including drop-off rate and homepage return rate, would help assess the user experience and support the final design recommendation.