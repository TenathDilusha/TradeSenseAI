# 🚀 TradeSenseAI

**TradeSenseAI** is a multi-agent GenAI system for stock market analysis that combines technical indicators, fundamental data, and market sentiment to generate intelligent stock recommendations.

Built using **LangGraph, LangChain, and OpenAI**, the system simulates collaborative decision-making between specialized AI agents, enabling scalable and modular financial analysis.

---

## 📌 Project Overview

TradeSenseAI leverages an **agent-based architecture** where each agent focuses on a specific domain:

* 📈 **Technical Analysis Agent** – analyzes price trends and indicators (RSI, MACD, Moving Averages)
* 📊 **Fundamental Analysis Agent** – evaluates financial metrics (P/E ratio, earnings, revenue)
* 📰 **Sentiment Analysis Agent** – extracts market sentiment from news and social data
* 🧠 **Decision Agent** – combines all signals to generate final recommendations

The system processes real-time or historical data and produces actionable insights such as:

* BUY / HOLD / SELL recommendations
* Trend predictions
* Confidence scores

---

## 🧠 Key Features

* Multi-agent architecture using **LangGraph**
* Modular and scalable design
* Integration with financial and news APIs
* LLM-powered reasoning using **OpenAI**
* Extensible for ML-based predictions

---

## 🏗️ Architecture

User Query → Router → Agents → Decision Engine → Output

```
User Query
   ↓
Router Agent
   ↓
[Technical Agent]
[Fundamental Agent]
[Sentiment Agent]
   ↓
Decision Agent
   ↓
Stock Recommendation
```

---

## ⚙️ Tech Stack

* **Backend**: Python (FastAPI)
* **AI Frameworks**: LangChain, LangGraph
* **LLM**: OpenAI API
* **Data Sources**: Yahoo Finance, News APIs
* **ML (optional)**: Scikit-learn / PyTorch
* **Database**: PostgreSQL / MongoDB

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/TradeSenseAI.git
cd TradeSenseAI
```

### 2. Create virtual environment

```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\\Scripts\\activate     # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set environment variables

Create a `.env` file:

```
OPENAI_API_KEY=your_api_key
NEWS_API_KEY=your_news_api_key
```

### 5. Run the application

```bash
python main.py
```

---

## 📊 Example Usage

Input:

```
Should I buy AAPL?
```

Output:

```
Recommendation: HOLD
Technical: Bullish
Fundamental: Neutral
Sentiment: Negative
Confidence: 72%
```

---

## 🧪 Future Improvements

* Add ML-based price prediction models (LSTM, XGBoost)
* Real-time streaming data support
* Interactive dashboard (Next.js)
* Portfolio optimization features

---

## 📚 Learning Outcomes

This project demonstrates:

* Multi-agent system design
* LLM orchestration with LangGraph
* Real-time data processing
* Integration of AI with financial systems

---

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

---

## 📄 License

MIT License

---

## ⭐ Acknowledgements

* OpenAI
* LangChain & LangGraph
* Financial data providers
