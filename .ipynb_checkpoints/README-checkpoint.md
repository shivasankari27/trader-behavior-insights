# Trader Behavior Insights under Fear & Greed Market Sentiment

## Overview
This project analyzes how Bitcoin market sentiment influences trader behavior and performance. By combining historical trader data from Hyperliquid with the Bitcoin Fear & Greed Index, the analysis uncovers patterns in profitability, win rate, and risk-taking across different sentiment regimes.

The goal is to derive actionable insights that can support smarter, risk-aware trading strategies in crypto markets.

---

## Datasets Used

### 1. Historical Trader Data (Hyperliquid)
Contains trade-level information including:
- Account identifier
- Execution price
- Trade direction (Long / Short)
- Position size (USD)
- Trade timestamp
- Closed Profit and Loss (PnL)

### 2. Bitcoin Fear & Greed Index
Provides daily market sentiment classified into:
- Extreme Fear
- Fear
- Neutral
- Greed
- Extreme Greed

---

## Methodology
- Loaded and cleaned both datasets
- Parsed and aligned timestamps at the daily level
- Engineered performance and risk-related features such as:
  - Win rate
  - Average PnL
  - Position size as a risk proxy
- Merged trader data with corresponding daily sentiment
- Conducted statistical analysis and visualizations to compare behavior across sentiment regimes

---

## Key Findings
- Average PnL and win rate increase as market sentiment shifts from Fear to Greed
- Extreme Greed periods show the highest profitability but also higher risk exposure
- Extreme Fear periods have the lowest win rates and reduced trading success
- Neutral sentiment provides relatively stable and moderate outcomes
- Market sentiment is a strong indicator of trader risk appetite

---

## Trading Recommendations
- Use sentiment as a position-sizing and risk-management signal rather than a direct entry signal
- Reduce exposure during Extreme Greed to manage downside risk
- Avoid aggressive trading during Extreme Fear periods
- Combine sentiment indicators with technical and volatility-based signals for robustness

---

## Project Structure
