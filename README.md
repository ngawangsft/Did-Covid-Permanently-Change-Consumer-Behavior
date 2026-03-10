# Has Inflation Permanently Changed Consumer Behaviour in the U.S.?
## Overview
After COVID hit, the U.S. economy experienced one of the largest shocks in modern history. Prices surged, interest rates jumped from near-zero to over 5%, and stimulus payments temporarily boosted household income. But once things settled, an important question remained:
**Did these events only disrupt consumer behavior temporarily, or did they permanently reshape how Americans spend, save, and borrow?**
Using economic data from FRED (Federal Reserve Economic Data), this project explores ten years of U.S. economic indicators and tests whether consumer behavior returned to its pre-COVID trajectory or shifted onto a completely new path.

## Business Problem
Understanding whether inflation permanently changed consumer behavior matters for policymakers, businesses, and investors. If the shock was temporary, pre-COVID economic patterns should eventually return. But if behavior structurally changed, older assumptions about spending, saving, and borrowing may no longer apply.
**Objective:**  
Analyze key economic indicators and build counterfactual forecasts to determine whether the pandemic-era inflation shock caused a lasting shift in U.S. consumer behavior.

## Highlights & Key Results
The analysis was broken into two main phases: **exploration** and **forecast testing**.

### Economic Shock
- CPI increased **32.8% since pre-COVID levels**, showing that prices never returned to their previous trend.
- The **Fed funds rate** jumped from an average of **0.63% pre-COVID to 4.84% post-shock**, ending the era of cheap borrowing.
- Real disposable income temporarily surged due to stimulus but slowed sharply once those programs ended.

### Consumer Behavior Changes
- Consumer spending rose **28.9% nominally**, but after adjusting for inflation, real growth is minimal.
- The **saving rate collapsed** from pandemic highs (~31%) to about **5%**, lower than pre-COVID levels.
- **Consumer credit expanded by 51%**, suggesting households increasingly relied on borrowing.

### Financial Stress Signals
- **Consumer sentiment fell over 23%** from pre-COVID levels.
- **Delinquency rates surged more than 50%** after stimulus support ended.
- Retail sales growth slowed significantly after the initial pandemic recovery.

### Counterfactual Forecasts
We built forecasts using pre-COVID trends to estimate what the economy **would have looked like without the pandemic shock**.

Results showed clear structural breaks:
- CPI ended **15% higher than the predicted pre-COVID trend**
- Consumer sentiment fell **far below even the worst expected scenario**

These gaps suggest the pandemic did not just create a temporary disruption—it permanently shifted consumer behavior.

## Quick Summary
| Step | Analysis | Key Insight |
|-----|-----|-----|
| 1 | Inflation, rates, income | Prices up 32.8%, interest rates sharply higher |
| 2 | Spending, saving, credit | Real spending flat, savings lower, credit up 51% |
| 3 | Financial stress indicators | Sentiment down, delinquencies rising |
| 4 | Retail activity | Spending growth slowed significantly |
| 5 | Counterfactual forecasts | Pre-COVID economic trends no longer hold |

## Tools & Technologies
Python, pandas, numpy, matplotlib, seaborn, statsmodels, scikit-learn, Jupyter Notebook

## Dataset
All datasets were sourced from **FRED (Federal Reserve Economic Data)** and include key economic indicators such as:

- CPI (inflation)
- Consumer spending
- Saving rate
- Consumer credit
- Unemployment
- Consumer sentiment
- Retail sales
- Interest rates
- Delinquency rates
- Real disposable income

The data was merged into a single **master dataset with monthly observations from 2010–2025**.

## How to Run
1. Clone or download the repository.
2. Place the CSV files inside a `datasets/` folder.
3. Open `inflation_consumer_behavior.ipynb` in Jupyter Notebook or VS Code.
4. Run the notebook cells to reproduce the full analysis, visualizations, and forecasts.