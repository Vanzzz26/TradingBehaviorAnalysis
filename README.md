Trader Behavior vs Market Sentiment Analysis

-> Objective

Analyze how market sentiment (Fear/Greed) impacts trader behavior and performance using real trading data from Hyperliquid.
________________________________________
Datasets

•	Bitcoin Fear & Greed Index
•	Hyperliquid Historical Trader Data
________________________________________
Methodology

Data Preparation
•	Converted timestamps and aligned datasets at daily level
•	Handled missing values and ensured proper merging
Feature Engineering
•	Win rate (profit vs loss trades)
•	Trade frequency
•	Trade size (risk proxy)
•	Trader segmentation:
o	High vs Low risk
o	Frequent vs Infrequent traders
o	Profitable vs Loss-making traders
________________________________________
Analysis

Performance vs Sentiment
•	Compared PnL, win rate, and volatility across Fear/Greed
Behavioral Analysis
•	Trade frequency (overtrading detection)
•	Trade size (risk behavior)
•	Long vs Short positioning
Segmentation
•	Identified distinct trader groups with different behaviors
•	Compared activity patterns across sentiment regimes
________________________________________
Predictive Modeling 

•	Model: Random Forest Classifier
•	Target: Trade profitability
•	Features: Trade size, sentiment
Results:
•	Accuracy ≈ 60%
•	Better at predicting losses than profits
________________________________________
Key Insights

•	Most trades are not profitable; gains are driven by few large trades
•	Fear leads to higher activity but lower win rate
•	Greed leads to higher win rate but smaller profits
•	Trader behavior varies significantly across segments
________________________________________
Strategy Recommendations

•	Reduce overtrading during Fear
•	Focus on selective trades during Greed
•	Align trading style with market conditions
________________________________________
How to Run

1.	Clone the repository
2.	Install dependencies:
3.	pip install pandas numpy matplotlib seaborn scikit-learn
4.	Run the notebook:
5.	jupyter notebook
________________________________________
Project Structure
•	notebook.ipynb → Main analysis
•	README.md → Project overview
•	data/ → Datasets

