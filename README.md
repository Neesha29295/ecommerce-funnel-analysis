# E-Commerce Funnel Drop-off Analysis
**Tools:** Python · Pandas · Matplotlib · Seaborn

## Business Problem
Identify where users drop off in the purchase funnel and 
quantify the revenue impact of improving conversion rates.

## Dataset
Multi-Category E-Commerce Events — 500,000 events (Nov 2019)  
Source: Kaggle

## Key Findings
- 🔴 95.15% of viewers never add to cart — biggest funnel leak
- 🔴 Overall View→Purchase conversion is only 7.97%
- 🟡 Cart bypass behaviour detected — possible tracking gap
- 🟢 0.1% conversion improvement = $28,007 revenue impact

## Recommendations
1. Improve product page CTA to reduce View→Cart drop-off
2. Audit purchase tracking to fix cart bypass gap
3. Run targeted campaigns during peak activity hours
4. Re-target high abandonment categories

## Files
| File | Description |
|------|-------------|
| `funnel_analysis.ipynb` | Full analysis notebook |
| `funnel.png` | Conversion funnel chart |
| `abandonment_by_category.png` | Category abandonment rates |
| `hourly_activity.png` | Hourly activity patterns |