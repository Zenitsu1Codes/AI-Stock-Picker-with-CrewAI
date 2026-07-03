# 📈 AI Stock Picker with CrewAI

An intelligent **multi-agent stock research and recommendation system** built using **CrewAI**, **Groq/OpenAI-compatible LLMs**, and **SerpAPI**. The system automatically discovers trending companies, performs financial research, analyzes investment potential, and recommends the best stock based on current market conditions.

The project demonstrates how multiple specialized AI agents can collaborate using **hierarchical task delegation**, **persistent memory**, and **tool calling** to solve a real-world investment research problem.

---

# ✨ Features

* 🤖 Multi-agent architecture using CrewAI
* 🔍 Finds trending companies in a selected sector
* 🌐 Performs real-time web research using SerpAPI
* 📊 Analyzes market position and future outlook
* 💹 Evaluates investment potential
* 🧠 Long-term, short-term, and entity memory
* 📲 Sends push notifications using ntfy.sh
* 📋 Structured outputs using Pydantic models
* ⚡ Hierarchical agent workflow with a manager agent

---

# 🛠 Tech Stack

* Python
* CrewAI
* CrewAI Tools
* SerpAPI
* OpenAI / Groq Compatible LLM
* Pydantic
* SQLite
* RAG Storage
* Python Dotenv
* Requests

---

# 📂 Project Structure

```text
stock-picker/
│
├── main.py
├── crew.py
├── requirements.txt
├── README.md
|
├── config/
│   ├── agents.yaml
│   └── tasks.yaml
│
├── tools/
|   |──push_tool.py
|
└── memory/
    ├── long_term_memory_storage.db
    └── ...
```

---

# 🧠 Architecture

```text
                   User
                     │
                     ▼
               Manager Agent
                     │
      ┌──────────────┼──────────────┐
      ▼                             ▼
Trending Company Agent      Financial Research Agent
      │                             │
      └──────────────┬──────────────┘
                     ▼
             Stock Picker Agent
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
     Push Notification      Final Recommendation
```

---

# ⚙️ Workflow

1. The **Trending Company Finder** searches for companies currently making headlines.
2. The **Financial Researcher** performs detailed analysis on each company.
3. The **Stock Picker Agent** compares all research and selects the strongest investment opportunity.
4. A **custom notification tool** sends the recommendation through **ntfy.sh**.
5. Memory components store useful information for future executions.

---

# 🧠 Memory System

The project uses CrewAI's built-in memory system:

* **Long-Term Memory**

  * SQLite database for persistent knowledge

* **Short-Term Memory**

  * RAG-based contextual memory for the current execution

* **Entity Memory**

  * Tracks companies and important entities across tasks

---

# 🚀 Installation

Clone the repository.

```bash
git clone https://github.com/Zenitsu1Codes/AI-Stock-Picker-with-CrewAI.git

cd stock-picker
```

Install dependencies.

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the project root.

```env
OPENAI_API_KEY=your_openai_api_key

SERPAPI_API_KEY=your_serpapi_api_key

OPENAI_MODEL=gpt-4o-mini
```

> If using Groq through an OpenAI-compatible endpoint, configure the appropriate API base URL and API key.

---

# ▶️ Run the Project

```bash
python main.py
```

The crew will:

* Search for trending technology companies
* Research each company
* Compare investment opportunities
* Recommend the best stock
* Send a push notification

---

# 📊 Example Output

```text
Trending Companies

• NVIDIA
• AMD
• Microsoft

↓

Research Report

↓

Investment Analysis

↓

Best Stock Recommendation

↓

Push Notification Sent
```

---

# 📚 Learning Outcomes

This project demonstrates:

* Multi-Agent AI Systems
* CrewAI Framework
* Hierarchical Agent Collaboration
* Tool Calling
* AI Memory Management
* Web Research Automation
* Financial Analysis with LLMs
* Structured Outputs using Pydantic
* Custom CrewAI Tools

---

# 🔮 Future Improvements

* Portfolio optimization
* Risk scoring
* Stock price prediction
* Technical indicator analysis
* Yahoo Finance integration
* Alpha Vantage integration
* Historical performance charts
* Email and Telegram notifications
* Web dashboard with Streamlit

---

# 👨‍💻 Author

**Harsh Asarsa**

AI • Python • Multi-Agent Systems • CrewAI • Automation

If you found this project useful, consider giving it a ⭐ on GitHub.
:::
