📌 Historical Trading Data Analysis

📊 Objective

Analyze historical trading and account data to extract insights on trader performance, risk exposure, and trading patterns over time. Build metrics and visualizations to support decision-making and strategy optimization.

📂 Project Structure

Historical_Trading_Analysis.ipynb
data/
├── trades.csv
├── accounts.csv
outputs/
├── daily_pnl_chart.png
├── leverage_distribution.png
└── summary_table.csv

⚙️ Methodology

Data preprocessing: Missing value handling, duplicate removal, timestamp conversion, daily aggregation

Feature engineering: Daily PnL, win rate, average trade size, leverage distribution, long/short ratio

Visual analytics: Trend charts, trader comparisons, leverage usage, trade type distributions

Bonus insights: Correlation between leverage and PnL, identifying high/low-performing traders

📈 Key Insights

Top-performing traders often use moderate leverage, reducing extreme risk.

Win rates and average trade sizes vary significantly across accounts.

Long trades slightly outperform short trades on average.

Periods of clustered high-risk trades lead to greater PnL volatility.

💡 Strategy Recommendations

Optimize leverage usage to balance risk and reward.

Monitor high-risk periods to mitigate potential losses.

Focus on consistent top performers for portfolio allocation or mentoring.

Apply predictive modeling for forecasting trader performance and risk exposure.

▶️ How to Run

pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Historical_Trading_Analysis.ipynb

📌 Author

Pina Solanki
