# Revenue Leakage Diagnosis: B2B Sales Pipeline Analysis

A RevOps data analysis project that diagnoses where revenue leaks out of a B2B sales pipeline.
Built with Python, pandas, matplotlib, and seaborn.

## Overview

This project analyzes CRM sales pipeline data from MavenTech, a fictitious B2B computer
hardware company. The analysis identifies revenue leakage patterns, calculates core RevOps
metrics, and produces diagnostic visualizations that a VP of Sales would use to make
pipeline decisions.

## Dataset

**Source**: [Maven Analytics CRM Sales Opportunities](https://mavenanalytics.io/data-playground/crm-sales-opportunities)
**License**: Public Domain
**Size**: 8,800+ records across 4 related tables (accounts, products, sales teams, pipeline)

## Key Metrics Calculated

- Win Rate (overall and segmented by product/agent/region)
- Stage Conversion Rates (Prospecting to Engaging to Won)
- Deal Velocity (average and median days to close)
- Pipeline Coverage Ratio
- Revenue Leakage (lost deals + stalled deals)

## Key Findings

## Key Findings

1. **Overall win rate is 63.2%** — roughly 37% of closed deals are lost.
2. **Pipeline coverage is 1.2x** — well below the 3-4x industry benchmark, signaling a lead generation gap.
3. **Total revenue leakage is $6,566,424** — composed of $3,931,290 from lost deals and $2,635,134 from stalled deals.
4. **98% of open deals are stalled** — sitting past the median cycle time with no forward movement.
5. **Won and Lost deals take similar time to close** — reps are not disqualifying losing deals fast enough.
## How to Run

1. Install dependencies: `pip install pandas matplotlib seaborn jupyter`
2. Download the dataset from Maven Analytics and extract to `data/`
3. Open `revops_pipeline_analysis.ipynb` in Jupyter Notebook
4. Run all cells (Cell > Run All)

## Tools Used

- Python 3
- pandas (data wrangling)
- matplotlib + seaborn (visualization)
- Jupyter Notebook (interactive analysis)