
# 📊 Market Sentiment vs. Trader Behavior Analysis

An exploratory data analysis examining the relationship between the **Crypto Fear & Greed Index** and real trader performance across **200,000+ trade execution records**.

---

## 🎯 Executive Summary

* **Overconfidence in Greed:** Traders execute significantly higher volume during **Greed** phases, but achieve lower profit margins due to excessive risk-taking and elevated leverage.
* **Disciplined Returns in Fear:** Trading activity drops during **Fear** cycles, yet returns remain stable with significantly lower risk profiles.
* **PnL Disparity:** Extreme Greed and Fear market phases produce the highest average Closed PnL per trade, outperforming neutral market conditions.

---

## 📊 Key Analytical Findings

| Market Sentiment | Trading Activity | Avg Closed PnL ($) | Risk & Leverage Behavior |
| :--- | :--- | :--- | :--- |
| **Extreme Greed** | Moderate | **$205.82** | High leverage, highly selective wins |
| **Greed** | Very High | **$53.99** | Over-trading, higher leverage usage |
| **Neutral** | Baseline | **$27.09** | Standard market activity |
| **Fear** | Low | **$128.29** | Selective entry, controlled risk |
| **Extreme Fear** | Minimal | **$1.89** | Market hesitation, low volume |

---

## 📈 Visualizations

![Average Trader PnL in Fear vs Greed](pnl_chart.png)

---

## 🛠 Tech Stack & Methodology

* **Data Processing:** Python, Pandas, NumPy
* **Data Visualization:** Seaborn, Matplotlib
* **Pipeline:**
  1. Converted IST timestamps to standard date objects across both datasets.
  2. Engineed custom metrics including leverage (`Size USD / Start Position`).
  3. Performed an inner join between trading logs (`historical_data.csv`) and sentiment indices (`fear_greed_index.csv`).

---

## 💡 How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/Omika-somvanshi/Sentiment-Trader-Anaysis.git](https://github.com/Omika-somvanshi/Sentiment-Trader-Anaysis.git)
