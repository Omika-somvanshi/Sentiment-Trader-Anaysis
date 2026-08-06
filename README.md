# 📊 Market Sentiment vs. Trader Behavior Analysis

An exploratory data analysis investigating how the **Crypto Fear & Greed Index** correlates with real trader performance, position sizing, and profit outcomes across **200,000+ historical trade records**.

---

## 📌 Key Insights & Findings

* **Trade Volume & Sentiment:** Trading activity surges significantly during **Greed** periods as market confidence rises.
* **Profitability Disparity:** Average PnL during **Extreme Greed** ($205.82) and **Fear** ($128.29) significantly outpaces PnL during neutral conditions ($27.09).
* **Leverage & Risk:** Leverage usage spikes during high-greed market phases, signaling heightened trader risk tolerance and overconfidence.
* **Execution Strategy:** Trading during **Fear** periods yields more disciplined, stable, and lower-risk returns despite lower overall trade frequency.

---

## 📈 Visualizations & Key Metrics

### Average PnL by Market Sentiment
| Market Sentiment | Average Closed PnL ($) |
| :--- | :--- |
| **Extreme Greed** | **$205.82** |
| **Fear** | **$128.29** |
| **Greed** | **$53.99** |
| **Neutral** | **$27.09** |
| **Extreme Fear** | **$1.89** |

---

## 🛠️ Tech Stack & Libraries

* **Python 3.x**
* **Pandas** — Data manipulation, datetime extraction, and dataset merging
* **Seaborn & Matplotlib** — Exploratory data analysis & statistical visualization
* **NumPy** — Mathematical operations and feature engineering

---

## 📂 Data Pipeline

1. **Preprocessing**: Parsed IST timestamps into standardized date objects across both datasets.
2. **Feature Engineering**: Mapped categorical sentiment scores (`Fear`, `Greed`, `Neutral`) and calculated leverage ratios (`Size USD / Start Position`).
3. **Data Integration**: Joined trade logs (`historical_data.csv`) with daily market sentiment records (`fear_greed_index.csv`) via inner join on `date`.

---

## 💡 How to Run the Notebook

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Omika-somvanshi/Sentiment-Trader-Anaysis.git](https://github.com/Omika-somvanshi/Sentiment-Trader-Anaysis.git)
   cd Sentiment-Trader-Anaysis
