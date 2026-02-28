# 🚀 MCP Multi-Agent AI System (LangGraph + BrightData + GPT-4.1)

This project demonstrates how to build a **tool-enabled Agentic AI system** using:

* 🔹 GPT-4.1 (LLM Brain)
* 🔹 MCP (Model Context Protocol)
* 🔹 BrightData Web Search Tool
* 🔹 LangChain & LangGraph
* 🔹 Multi-Agent Supervisor Orchestration

It shows how modern AI systems move beyond chatbots and become **real-world decision-making agents capable of using live tools and collaborating in teams.**

---

# 📌 What is MCP?

**MCP (Model Context Protocol)** is a standard protocol that allows AI models to connect to external tools and data sources.

Normally, LLMs can only generate responses from training data.
With MCP, LLMs can:

* Perform live web searches
* Access APIs
* Query databases
* Execute tools
* Retrieve real-time information

In simple words:

> MCP is like a universal connector that allows AI models to safely use external tools.

---

# 🧠 Project Overview

This project contains two main implementations:

---

## 1️⃣ Single-Agent Web Search System (`main.py`)

A ReAct-based AI agent that:

* Connects to BrightData MCP server
* Performs live web searches
* Fetches real-time information
* Responds with structured answers

### Example Query:

```
Tell me available flights from Bangalore to Delhi on Dec 1 2025
```

### How It Works:

1. The agent reasons about the user query
2. It calls BrightData MCP web search tools
3. Retrieves live web results
4. Returns structured response

This demonstrates **tool-calling AI using MCP + GPT-4.1**.

---

## 2️⃣ Multi-Agent Stock Recommendation System (`multi_agent_demo.py`)

This system simulates a professional financial research team using multiple AI agents.

### 👨‍💼 Agents Created:

| Agent                         | Role                               |
| ----------------------------- | ---------------------------------- |
| 📊 Stock Finder Agent         | Selects 2 promising NSE stocks     |
| 📈 Market Data Agent          | Fetches price, RSI, volume, trends |
| 📰 News Analyst Agent         | Summarizes recent news & sentiment |
| 💰 Price Recommendation Agent | Gives Buy/Sell/Hold decision       |

### 🧑‍💼 Supervisor Agent

A supervisor manages the workflow:

* Assigns tasks one-by-one
* Ensures completion
* Prevents parallel conflicts
* Produces final structured output

This demonstrates **multi-agent orchestration architecture using LangGraph Supervisor**.

---

# 🏗 Architecture Flow

```
User Query
   ↓
Supervisor Agent
   ↓
Specialized Agents
   ↓
BrightData MCP Tools
   ↓
Live Web Data
   ↓
Structured Final Output
```

---

# 🛠 Technologies Used

* Python 3.10+
* OpenAI GPT-4.1
* LangChain
* LangGraph
* LangGraph Supervisor
* MCP (Model Context Protocol)
* BrightData MCP Server
* AsyncIO
* python-dotenv

---

# ⚙ Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/yourrepo.git
cd yourrepo
```

---

## 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 3️⃣ Create `.env` File

Create a `.env` file in the root directory:

```
OPENAI_API_KEY=your_openai_api_key
BRIGHT_DATA_API_TOKEN=your_brightdata_token
WEB_UNLOCKER_ZONE=unblocker
BROWSER_ZONE=scraping_browser
```

---

## 4️⃣ Run Single Agent

```bash
python main.py
```

---

## 5️⃣ Run Multi-Agent System

```bash
python multi_agent_demo.py
```

---

# 🎯 Real-World Use Cases

This architecture can be extended to build:

* 📈 Stock Trading Assistants
* 💳 Fintech Risk & Credit Analysis Agents
* ✈ Travel Search & Booking Systems
* 📰 News Monitoring & Sentiment Analysis Tools
* 🏢 Enterprise Knowledge Assistants
* 📊 Business Intelligence Automation
* 🛡 Fraud Detection Support Systems

---

# ⭐ Key Learning Outcomes

This project demonstrates:

* MCP-based Tool Integration
* ReAct Agent Architecture (Reason + Act)
* Multi-Agent Collaboration
* Supervisor-Orchestrated Workflow
* Real-Time Web Search Integration
* Structured Decision-Making Systems

