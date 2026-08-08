# UK Housing Affordability: A Regional Risk Analysis

## Business Question
Which UK regions have seen the fastest growth in house prices relative to income, and what does that mean for mortgage lending risk?

## Key Findings
- **London remains the least affordable region** — a median property costs 14.4x the average person's annual income (2023), nearly double the North East's 7.5x ratio.
- **Affordability improved everywhere from 2021-2023** (contrary to expectation), driven by house prices flatlining while incomes kept rising — not by prices falling. London saw the largest improvement (-10.5%).
- **A clear north-south divide in risk**: London, South East, and East of England form a "High Risk" affordability tier; North East, North West, and Yorkshire and The Humber remain "Low Risk."
- Transaction volumes have declined since a 2021 peak (stamp duty holiday effect), settling at ~900K sales/year by 2025.

![Affordability Risk by Region](risk_tier_chart.png)
![Affordability Level vs Trend](affordability_scatter.png)
![House Price Trends](price_trends.png)

## Business Implications
Housing affordability risk in the UK is not evenly distributed — it's concentrated in London, the South East, and East of England, where price-to-income ratios (13-14x) are roughly double the North East's (7.5x). This suggests lenders and policymakers may benefit from treating regional affordability risk differently rather than applying a single national standard.

The 2021-2023 improvement in these ratios came from house prices flatlining while incomes grew — not from prices falling — meaning the underlying affordability gap remains structurally wide and could re-widen if price growth resumes outpacing income growth.

## Data Sources
- [HM Land Registry Price Paid Data](https://www.gov.uk/government/statistical-data-sets/price-paid-data-downloads) (2021-2025) — 5M+ individual property transactions, England and Wales
- [ONS Regional Gross Disposable Household Income](https://www.ons.gov.uk) (1997-2023) — regional income estimates, ITL1 level

## Methodology
1. Cleaned and combined 5 years of transaction-level Price Paid Data (~5.03M rows)
2. Removed implausible transactions (<£10,000); retained legitimate high-value sales, using median (not mean) for regional summaries to avoid distortion
3. Mapped 115 county/unitary authority names to 10 ITL1 regions
4. Reshaped and cleaned ONS income data; scoped affordability analysis to 2021-2023 (data overlap period)
5. Calculated price-to-income ratio by region and year; classified into risk tiers

## Limitations
- ONS income data available only through 2023; price data extends to 2025
- England and Wales only (Land Registry does not cover Scotland/Northern Ireland)
- Regional-level analysis only; does not capture local authority-level variation

## Files
- `notebook.ipynb` — full analysis
- `data/` — raw data (not included in repo due to size; see Data Sources above to download)

## Tools
Python, pandas, matplotlib