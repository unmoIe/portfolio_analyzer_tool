## Problem Statement
**Equity Portfolio Insights AI Tool**
Investors and analysts struggle with quickly understanding the risk, performance, and predictive outlook of a stock portfolio.
While raw price data is accessible, it’s fragmented and non-intuitive to act upon. This project aims to build an AI-powered dashboard that combines:
- Portfolio risk & return analytics,
- Predictive ML insights (e.g., risk spikes, return direction),
- User-friendly visualizations for decision-making.

## Stakeholders & Users
- Students & researchers (learning about finance & ML)
- Retail investors who want quick insights
- Early-stage quants/data scientists building portfolio tools
- Recruiters/interviewers (demoing project work)
- Potential employers (as a showcase of data/ML engineering skills)

## Useful Answers and Decisions
The tool should help answer questions like:
- How has my portfolio performed compared to the market?
- Which stock contributes most to my portfolio’s risk?
- Is my portfolio risk increasing or decreasing?
- What’s the predicted direction of portfolio returns tomorrow?
- What are actionable alerts (e.g., volatility spike, risk concentration)?
These insights support decisions such as:
- Adjusting portfolio weights.
- Hedging against risk spikes.
- Understanding market correlation.

## Known & Unknown Risks
Known Risks:
- ML models may underperform due to noisy financial data.
- Free APIs (yfinance) can have rate limits or downtime.
- Overfitting risk if too many engineered features are used.
Unknown Risks:
- Market regime changes → trained models may fail unexpectedly.
- Future API changes (breaking data pipeline).
- Scalability if users want to track large universes of stocks.

## Lifecycle Mapping
- Data Ingestion → Pull stock/portfolio data from yfinance.
- Data Cleaning → Handle missing values, adjust for splits/dividends.
- Feature Engineering → Returns, volatility, rolling correlations, technical indicators.
- Analytics Layer → Compute risk & return metrics.
- ML Layer → Predictive model (return direction, volatility spike alerts).
- Visualization Layer → Dashboard in Streamlit (charts, KPIs, insights).
- User Interaction → Upload portfolio, select tickers, view results.

## Repository Plan
portfolio_analyser_tool
- data
- notebooks
- src
  - data_loader.py
  - preprocessing.py
  - analytics.py
  - modeling.py
  - dashboard.py
- tests
- READNE.md
- requirements.txt
- config.yaml
- LICENSE

## Data Cleaning Strategy
- Handle missing dates/values → forward fill or drop if small gaps.
- Adjust for stock splits/dividends (handled by yfinance automatically).
- Normalize features (log returns instead of raw prices).
- Outlier handling → winsorization or rolling z-scores.