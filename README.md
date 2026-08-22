# 📈 QuantAgent India

### AI-Powered Stock Market Analysis for Indian Equities

QuantAgent India is an **AI-powered stock analysis platform** designed to analyze selected Indian stocks using **technical indicators, trend analysis, chart-pattern analysis, risk management, and Large Language Models (LLMs)**.

The project combines quantitative analysis with AI agents to generate an easy-to-understand market analysis containing a **BUY/SELL decision, confidence level, trend, support/resistance, entry price, stop loss, take profit, and risk-reward ratio**.

> ⚠️ **Disclaimer:** QuantAgent India is an educational and research project. It does not provide financial advice or guaranteed predictions. Stock-market investments involve risk.

---

## 🚀 Features

### 📊 1. Technical Indicator Analysis

QuantAgent India calculates multiple technical indicators from historical OHLCV stock data:

* **RSI — Relative Strength Index**
* **MACD — Moving Average Convergence Divergence**
* **ROC — Rate of Change**
* **Stochastic Oscillator**
* **Williams %R**

The indicators are interpreted into plain-English signals such as:

* Overbought / Oversold
* Bullish / Bearish momentum
* Neutral conditions
* Possible price acceleration
* Possible reversal conditions

---

### 📈 2. Trend Analysis

The trend agent analyzes recent price data using regression-based trendlines.

It calculates:

* Current price
* Trend direction
* Trend slope
* Support level
* Resistance level
* Distance from support/resistance
* Trendline convergence

The system classifies the market into:

```text
Uptrend
Downtrend
Sideways
```

---

### 🧠 3. AI-Powered Decision Agent

The **Decision Agent** combines multiple analysis components:

```text
Technical Indicators
        +
Chart Pattern Analysis
        +
Trend Analysis
        ↓
     Groq LLM
        ↓
BUY / SELL Decision
        ↓
Risk Management
        ↓
Final Analysis
```

The LLM receives the indicator, pattern, and trend reports and produces:

* BUY / SELL decision
* Confidence level
* Short reasoning

Supported confidence levels:

```text
High
Medium
Low
```

---

### 🔍 4. Chart Pattern Analysis

The Pattern Agent analyzes recent price behavior and compares it against common chart patterns, including:

* Double Bottom
* Double Top
* Ascending Triangle
* Descending Triangle
* Falling Wedge
* Rising Wedge
* Bullish Flag
* Bearish Flag
* V-shaped Reversal
* Rounded Bottom
* Head and Shoulders
* Inverse Head and Shoulders
* Sideways Rectangle

The pattern analysis is performed using historical price characteristics and an LLM-based interpretation.

---

### 🛡️ 5. Dynamic Risk Management

QuantAgent India calculates a potential trade setup using support and resistance levels.

The system provides:

| Metric            | Description                       |
| ----------------- | --------------------------------- |
| Entry Price       | Current/latest analyzed price     |
| Stop Loss         | Dynamically calculated risk level |
| Take Profit       | Dynamically calculated target     |
| Risk/Reward Ratio | Potential reward relative to risk |
| Risk Level        | Low / Medium / High               |
| Potential Profit  | Estimated price difference        |
| Potential Loss    | Estimated price difference        |

Risk classification is based on the calculated risk/reward relationship.

---

### 💬 6. AI Stock Chatbot

The project includes an interactive **Streamlit chatbot** powered by Groq LLM.

Users can ask questions such as:

```text
Should I buy Reliance?
Analyze TCS
Give me analysis for INFY
What about SBI?
Is HDFC Bank a good buy?
```

The chatbot:

1. Identifies the stock mentioned by the user.
2. Runs the QuantAgent analysis.
3. Generates a structured response.
4. Displays technical and risk information in an easy-to-understand format.

---

### 📊 7. Interactive Stock Dashboard

The Streamlit dashboard provides an interactive interface for analyzing stocks.

Users can select:

* Stock
* Daily / Weekly timeframe

The dashboard displays:

* BUY / SELL decision
* Confidence
* Risk level
* Risk/Reward ratio
* Entry price
* AI reasoning
* Candlestick price chart
* RSI chart

---

## 🏢 Supported Indian Stocks

QuantAgent India currently supports **25 Indian stocks**:

|  # | Company                   | Ticker     |
| -: | ------------------------- | ---------- |
|  1 | Reliance Industries       | RELIANCE   |
|  2 | Tata Consultancy Services | TCS        |
|  3 | Infosys                   | INFY       |
|  4 | HDFC Bank                 | HDFCBANK   |
|  5 | ICICI Bank                | ICICIBANK  |
|  6 | Hindustan Unilever        | HINDUNILVR |
|  7 | State Bank of India       | SBIN       |
|  8 | Bharti Airtel             | BHARTIARTL |
|  9 | Wipro                     | WIPRO      |
| 10 | Larsen & Toubro           | LT         |
| 11 | Adani Enterprises         | ADANIENT   |
| 12 | Kotak Mahindra Bank       | KOTAKBANK  |
| 13 | Axis Bank                 | AXISBANK   |
| 14 | HCL Technologies          | HCLTECH    |
| 15 | ITC                       | ITC        |
| 16 | Sun Pharmaceutical        | SUNPHARMA  |
| 17 | Maruti Suzuki             | MARUTI     |
| 18 | Bajaj Finance             | BAJFINANCE |
| 19 | Tech Mahindra             | TECHM      |
| 20 | Titan Company             | TITAN      |
| 21 | UltraTech Cement          | ULTRACEMCO |
| 22 | Nestlé India              | NESTLEIND  |
| 23 | Power Grid Corporation    | POWERGRID  |
| 24 | ONGC                      | ONGC       |
| 25 | NTPC                      | NTPC       |

---

# 🏗️ Project Architecture

```text
                         ┌──────────────────────┐
                         │   Indian Stock Data  │
                         │      Yahoo Finance   │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Data Preprocessing   │
                         │   & Feature Loading  │
                         └──────────┬───────────┘
                                    │
                 ┌──────────────────┼──────────────────┐
                 │                  │                  │
                 ▼                  ▼                  ▼
        ┌────────────────┐ ┌────────────────┐ ┌────────────────┐
        │   Technical    │ │    Pattern     │ │     Trend      │
        │   Indicators   │ │     Agent      │ │     Agent      │
        └───────┬────────┘ └───────┬────────┘ └───────┬────────┘
                │                  │                  │
                └──────────────────┼──────────────────┘
                                   ▼
                         ┌──────────────────────┐
                         │     Groq LLM         │
                         │   Decision Agent     │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Risk Management    │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Final Stock Analysis │
                         └──────────┬───────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
          ┌──────────────────┐             ┌──────────────────┐
          │ Streamlit        │             │ AI Stock         │
          │ Dashboard        │             │ Chatbot          │
          └──────────────────┘             └──────────────────┘
```

---

# 📂 Project Structure

```text
Quantagent_India/
│
├── agents/
│   └── agents/
│       └── __init__.py
│
│   ├── decision_agent.py
│   ├── pattern_agent.py
│   ├── risk_agent.py
│   └── trend_agent.py
│
├── chatbot/
│   └── chatbot_app.py
│
├── dashboard/
│   └── dashboard_app.py
│
├── data/
│   ├── ADANIENT_daily.csv
│   ├── AXISBANK_daily.csv
│   ├── BAJFINANCE_daily.csv
│   ├── BHARTIARTL_daily.csv
│   ├── HCLTECH_daily.csv
│   ├── HDFCBANK_daily.csv
│   ├── HINDUNILVR_daily.csv
│   ├── ICICIBANK_daily.csv
│   ├── INFY_daily.csv
│   ├── ITC_daily.csv
│   ├── KOTAKBANK_daily.csv
│   ├── LT_daily.csv
│   ├── MARUTI_daily.csv
│   ├── NESTLEIND_daily.csv
│   ├── NTPC_daily.csv
│   ├── ONGC_daily.csv
│   ├── POWERGRID_daily.csv
│   ├── RELIANCE_daily.csv
│   ├── SBIN_daily.csv
│   ├── SUNPHARMA_daily.csv
│   ├── TCS_daily.csv
│   ├── TECHM_daily.csv
│   ├── TITAN_daily.csv
│   ├── ULTRACEMCO_daily.csv
│   └── WIPRO_daily.csv
│
├── tools/
│   ├── check_data.py
│   ├── compute_indicators.py
│   ├── fetch_data.py
│   └── generate_chart.py
│
├── accuracy_comparison.py
├── accuracy_results.csv
│
├── test_all_stocks.py
├── test_decision.py
├── test_indicators.py
├── test_pattern.py
├── test_trend_risk.py
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

# 🛠️ Tech Stack

### Programming & Data

* Python
* Pandas
* NumPy
* Scikit-learn

### Financial Data & Analysis

* Yahoo Finance
* yfinance
* Technical Analysis (`ta`)
* OHLCV historical data
* Statistical trend analysis

### Artificial Intelligence

* Groq API
* Llama 3.3 70B
* AI-powered analytical agents
* Natural-language stock analysis

### Visualization & Interface

* Streamlit
* Plotly
* Matplotlib / mplfinance

### Other Tools

* python-dotenv
* Requests
* XGBoost
* Git & GitHub

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/soumyajena2005-cloud/QuantAgent-India.git
```

## 2. Navigate to the Project

```bash
cd QuantAgent-India/Quantagent_India
```

## 3. Create a Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

## 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 API Configuration

QuantAgent India uses the **Groq API** for AI-powered analysis.

Create a Groq API key and configure it as an environment variable:

```text
GROQ_API_KEY=your_api_key_here
```

For Streamlit deployment, add the key to:

```text
.streamlit/secrets.toml
```

Example:

```toml
GROQ_API_KEY = "your_api_key_here"
```

### Important

Never commit your API keys, bot tokens, passwords, or other secrets to GitHub.

If a secret has accidentally been exposed in Git history, **revoke/rotate it immediately** and move it to environment variables or Streamlit Secrets.

---

# ▶️ Running the Dashboard

From the `Quantagent_India` directory:

```bash
streamlit run dashboard/dashboard_app.py
```

The dashboard will open in your browser.

---

# 💬 Running the AI Chatbot

Run:

```bash
streamlit run chatbot/chatbot_app.py
```

You can then ask questions about supported stocks using natural language.

Example:

```text
Analyze Reliance
```

or:

```text
Should I buy TCS?
```

---

# 📥 Updating Stock Data

The project includes a data-fetching utility:

```bash
python tools/fetch_data.py
```

This script uses Yahoo Finance to download daily historical data for the supported stocks and stores the results inside:

```text
data/
```

The current data pipeline is designed around historical daily stock data.

---

# 📊 Technical Indicators

The indicator engine calculates:

### RSI

Measures momentum and identifies potential overbought or oversold conditions.

```text
RSI > 70 → Overbought
RSI < 30 → Oversold
```

### MACD

Used to analyze momentum and trend direction.

### ROC

Measures the percentage change in price over a defined period.

### Stochastic Oscillator

Helps identify momentum and potential overbought/oversold conditions.

### Williams %R

Another momentum indicator used to identify potential extreme price conditions.

---

# 🧪 Testing

The repository includes multiple test scripts.

### Test all supported stocks

```bash
python test_all_stocks.py
```

### Test technical indicators

```bash
python test_indicators.py
```

### Test decision agent

```bash
python test_decision.py
```

### Test pattern analysis

```bash
python test_pattern.py
```

### Test trend and risk analysis

```bash
python test_trend_risk.py
```

These scripts help verify that the individual components work across the supported stock datasets.

---

# 📈 Model / Accuracy Experiment

The repository also contains:

```text
accuracy_comparison.py
accuracy_results.csv
```

The comparison script is intended for experimentation with different predictive approaches, including:

* Linear Regression
* Random Forest
* XGBoost
* QuantAgent-related analysis

The results should be treated as **experimental evaluation rather than a guarantee of future market performance**.

Financial prediction accuracy can vary significantly depending on:

* Dataset
* Time period
* Market conditions
* Feature selection
* Evaluation methodology
* Training/test split

---

# 🔄 End-to-End Workflow

```text
1. Load historical stock data
            ↓
2. Clean and preprocess OHLCV data
            ↓
3. Calculate technical indicators
            ↓
4. Analyze price patterns
            ↓
5. Calculate trend/support/resistance
            ↓
6. Generate AI-based analysis
            ↓
7. Generate BUY/SELL decision
            ↓
8. Calculate risk management levels
            ↓
9. Display results
            ↓
10. Dashboard / Chatbot
```

---

# 💡 Example Output

For a supported stock, QuantAgent India can produce an analysis containing:

```text
Stock: RELIANCE

Decision: BUY
Confidence: Medium

Trend: Uptrend

Support: ₹XXXX
Resistance: ₹XXXX

Entry Price: ₹XXXX
Stop Loss: ₹XXXX
Take Profit: ₹XXXX

Risk Level: Medium
Risk/Reward Ratio: 1:X

Technical Indicators:
RSI: XX
MACD: XX

AI Reasoning:
...
```

> Values shown above are illustrative only.

---

# 🌟 Why QuantAgent India?

Traditional stock analysis often requires users to manually combine multiple sources of information.

QuantAgent India attempts to bring several analytical components into one workflow:

```text
Technical Analysis
       +
Trend Analysis
       +
Pattern Analysis
       +
AI Interpretation
       +
Risk Management
       ↓
Unified Stock Analysis
```

This makes the project useful as an **educational demonstration of how AI agents, quantitative analysis, financial data, and interactive applications can work together**.

---

# 🔮 Future Improvements

Possible future enhancements include:

* [ ] Real-time market-data streaming
* [ ] More Indian stocks
* [ ] Portfolio analysis
* [ ] Portfolio optimization
* [ ] Backtesting framework
* [ ] News sentiment analysis
* [ ] Financial-news integration
* [ ] LSTM / Transformer-based forecasting
* [ ] More advanced feature engineering
* [ ] Automated daily market reports
* [ ] Improved AI-agent orchestration
* [ ] User authentication
* [ ] Cloud deployment
* [ ] Mobile-friendly interface
* [ ] Historical prediction tracking
* [ ] Performance monitoring
* [ ] More advanced risk metrics

---

# ⚠️ Disclaimer

QuantAgent India is strictly an **educational and research-oriented project**.

The BUY/SELL decisions, technical indicators, AI-generated explanations, support/resistance levels, risk levels, and other outputs are generated for experimentation and educational purposes.

They should **not be considered financial advice, investment recommendations, or guarantees of future market performance**.

Always conduct independent research and consult a qualified financial professional before making investment decisions.

---

# 👨‍💻 Author

## Soumya Ranjan Jena

**B.Tech Computer Science Engineering**
**KIIT University, Bhubaneswar**

### GitHub

https://github.com/soumyajena2005-cloud

### Project Repository

https://github.com/soumyajena2005-cloud/QuantAgent-India

---

# ⭐ Support the Project

If you find **QuantAgent India** useful or interesting:

⭐ Star the repository
🍴 Fork the repository
🐛 Report issues
💡 Suggest improvements

---

## 🔖 Keywords

```text
QuantAgent
Quantitative Finance
Stock Market Analysis
Indian Stock Market
Artificial Intelligence
Machine Learning
AI Agents
Financial Analytics
Technical Analysis
Predictive Analytics
Stock Prediction
Python
Pandas
NumPy
Scikit-learn
XGBoost
Groq
Llama
Streamlit
Plotly
Yahoo Finance
RSI
MACD
Risk Management
```
