# 🤖 JIS University — Build with AI: Anatomy of an AI Agent

[![JIS University](https://img.shields.io/badge/Hosted%20By-JIS%20University-blue.svg?style=for-the-badge)](https://www.jisuniversity.ac.in/)
[![Event](https://img.shields.io/badge/Event-Build%20with%20AI-gradient?style=for-the-badge&logo=google)](https://github.com/Anish061106/JIS_Build_with_AI)
[![Model](https://img.shields.io/badge/LLM-Google%20Gemma%204-red.svg?style=for-the-badge&logo=google)](https://openrouter.ai)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg?style=for-the-badge&logo=python)](https://python.org)

Welcome to the official repository for the **JIS University Hosted Agentic AI Event ("Build with AI")**. 

This hands-on workshop repository guides participants through building fully-functional AI agents **from scratch using first principles in plain Python**. By eschewing high-level agent frameworks like CrewAI or LangGraph, this notebook demystifies agentic architectures and reveals how models, execution loops, tools, skills, and sub-agents interact under the hood.

---

## 🎯 Event & Workshop Overview

- **Host Institution:** JIS University
- **Focus Area:** Agentic AI Systems, LLM Tool Use, Autonomous Reasoning & Multi-Agent Delegation
- **Core LLM:** Google DeepMind's open-weight **Gemma 4** (`google/gemma-4-26b-a4b-it:free`) via OpenRouter
- **Philosophy:** *No black-box frameworks.* Build every component step-by-step from zero to a full capstone agent.

---

## 🧠 Architectural Roadmap

The workshop progresses step-by-step through 11 core agentic primitives:

```mermaid
flowchart LR
    A[0. Setup] --> B[1. Model]
    B --> C[2. Scaffolding]
    C --> D[3. Harness]
    D --> E[4. Agent]
    E --> F[5. Context Eng.]
    F --> G[6. Policy]
    G --> H[7. Tool Use]
    H --> I[8. Skills]
    I --> J[9. Sub-agents]
    J --> K[10. Multimodal]
    K --> L[11. Capstone Project]
```

---

## 📚 Notebook Syllabus & Module Breakdown

| Module | Title | Key Concepts Covered | Real-World APIs / Tools |
| :--- | :--- | :--- | :--- |
| **00** | **Setup & Environment** | OpenRouter Client, Free Gemma 4 Initialization, Key Security | `openai`, `OpenRouter API` |
| **01** | **The Model Layer** | Stateless completion, Intent vs. Execution, Limitations | `Gemma 4 (26B/31B)` |
| **02** | **Scaffolding** | System prompts, Schema enforcement, Structured responses | Python Data Classes & JSON |
| **03** | **The Harness** | While-loops, Execution dispatch, Stop conditions | Custom Control Loop |
| **04** | **The Autonomous Agent** | State persistence, Memory buffer, Multi-step loops | Custom Agent Loop |
| **05** | **Context Engineering** | Window trimming, System prompt positioning, Token conservation | Memory Trimming |
| **06** | **Policy & CoT** | Chain-of-Thought reasoning, Policy enforcement, Safety rails | Reasoning Harness |
| **07** | **Tool Use** | Function calling, Dynamic API dispatch, Tool schema design | Open-Meteo & Frankfurter API |
| **08** | **Skills** | Modular procedural knowledge, Dynamic skill injection | File-based Skill Registry |
| **09** | **Sub-Agents** | Task delegation, Master-worker orchestration, Isolation | Hierarchical Agents |
| **10** | **Multimodal Input** | Vision reasoning, Visual verification of real images | Wikimedia Image Processing |
| **11** | **Capstone Project** | End-to-end trip assistant solving Maya's 3-day Tokyo trip | Full System Assembly |

---

## ✈️ Capstone Project: Maya's Tokyo Trip Assistant

To prove these concepts work in the real world, the workshop culminates in **Maya's Travel Assistant**:

- **Real Multi-Day Weather Forecasting:** Uses the live **Open-Meteo API** to check live temperatures & rain forecasts for Tokyo.
- **Dynamic FX Calculation:** Uses the live **Frankfurter API** for real-time JPY exchange rates.
- **Intelligent Itinerary & Packing:** Synthesizes weather and currency data to build custom daily plans and packing lists.
- **Multimodal Visual Audit:** Inspects photo inputs (e.g., packed luggage photos) to verify readiness before departure.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- A free OpenRouter API key (get one at [openrouter.ai/keys](https://openrouter.ai/keys))

### Installation

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Anish061106/JIS_Build_with_AI.git
   cd JIS_Build_with_AI
   ```

2. **Install Dependencies:**
   ```bash
   pip install openai python-dotenv requests
   ```

3. **Configure Environment Variables:**
   Create a `.env` file in the root directory (or copy `.env.example`):
   ```bash
   cp .env.example .env
   ```
   Add your OpenRouter API key inside `.env`:
   ```env
   OPENROUTER_API_KEY=sk-or-v1-your-actual-api-key
   ```

---

## 💻 Running the Notebook

### Option 1: VS Code / Jupyter Desktop
Open `anatomy_of_ai_agent.ipynb` in your preferred editor, select your Python kernel, and execute cells sequentially.

### Option 2: Google Colab
1. Upload `anatomy_of_ai_agent.ipynb` to Google Colab.
2. Click the **Secrets** icon (🔑) in the left sidebar.
3. Add a secret named `OPENROUTER_API_KEY` with your key and enable **Notebook access**.
4. Run all cells.

---

## 📁 Project Structure

```
JIS_Build_with_AI/
├── anatomy_of_ai_agent.ipynb   # Complete workshop Jupyter Notebook
├── .env.example                 # Template for API credentials
├── .gitignore                    # Version control ignore definitions
└── README.md                     # Event & repository documentation
```

---

## 🤝 Acknowledgements & Credits

- **Host:** [JIS University](https://www.jisuniversity.ac.in/) & Google Developer Student Communities
- **Event:** Build with AI Workshop Series
- **Model Provider:** [Google DeepMind Gemma 4](https://deepmind.google/technologies/gemma/)
- **API Infrastructure:** [OpenRouter](https://openrouter.ai/)
- **Free Live APIs:** [Open-Meteo](https://open-meteo.com/) & [Frankfurter](https://www.frankfurter.app/)

---

<p center="align">
  Built with ❤️ for <b>JIS University Build with AI Event</b>
</p>
