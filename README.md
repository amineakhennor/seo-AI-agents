# 🚀 SEO Research Autonomous Agent

A production-ready, modular Autonomous Agent built to automate market research and SEO content strategy. This project was developed as a capstone for the "5-Day AI Agents: Intensive Vibe Coding Course" by Google & Kaggle.

## 🎯 The Vision
Most SEO research is manual and time-consuming. This agent acts as a **Digital Strategist**, autonomously gathering live web data and turning it into a structured SEO report, so marketers can focus on execution rather than data gathering.

## 🏗️ Architecture Design (Local-First)
This project follows a decoupled **Agentic Architecture**, optimized for privacy and efficiency:

* **Core Logic:** Modular Python-based agent split into `agent.py` (orchestration), `tools.py` (web research), and `prompts.py` (prompt engineering).
* **Real Web Research:** The agent doesn't just "ask the LLM to imagine" data — it performs a live search via DuckDuckGo's HTML endpoint, extracts titles and snippets, and feeds that real data to the model as grounding context.
* **Local Inference:** Built on a **Local-first Architecture** using **Ollama**, ensuring low latency, data privacy, and zero dependency on paid external LLM APIs.
* **Robustness:** Input validation, tool-failure handling, and clear system-level error messages (e.g. when Ollama isn't running or a search returns nothing).

## 🛠️ Tech Stack
- **Language:** Python 3.x
- **LLM Engine:** Ollama (Llama 3.2)
- **Search:** DuckDuckGo HTML endpoint + BeautifulSoup (no API key required)
- **Framework:** Custom Agentic Workflow (Vibe Coding SDLC)
- **Environment:** Designed for scalable, modular deployment

## ⚙️ How it Works
1. **Input:** User provides a topic via the `main.ipynb` notebook.
2. **Autonomous Research (Tool Use):** `search_web()` queries DuckDuckGo and extracts real result titles/snippets for the topic.
3. **Analysis:** The gathered data is passed to the local LLM, which acts as an SEO Strategist to identify keywords, gaps, and strategies — grounded in the actual research data, not hallucinated.
4. **Output:** Generates a professional, structured Markdown report saved automatically to `outputs/`.

## 📂 Project Structure
```
SEO-Research-Agent-Capstone/
├── main.ipynb              # Entry point notebook
├── requirements.txt        # Pinned dependencies
├── README.md               # Project documentation
├── src/
│   ├── agent.py             # Orchestrates the research → analysis pipeline
│   ├── tools.py              # search_web() — live DuckDuckGo scraping
│   └── prompts.py            # System + task prompt templates
└── outputs/
    └── report_ai_trends.md   # Example generated report
```

## 🚀 Future Roadmap (Scalability)
- [ ] Integration with live Search APIs (e.g. Tavily or Serper) for higher-volume, rate-limit-safe research
- [ ] Multi-agent collaboration (Research Agent + Copywriter Agent)
- [ ] Automated report delivery via email

## 🧠 The "Vibe Coding" Journey
This project is more than just code; it represents a transition into **Agentic Engineering**. Over the course of 5 intensive days, I moved from traditional scripting to building autonomous agents that can reason, adapt, and scale.

- **Day 1-2:** Mastered the shift in SDLC and the power of modular architectural design.
- **Day 3-4:** Learned to bridge the gap between AI intelligence and real-world utility through "Harness Engineering," including giving the agent a real tool (web search) instead of relying on the LLM's memory alone.
- **Day 5:** Transformed a technical concept into a production-ready asset, with proper error handling, pinned dependencies, and a real, working end-to-end run.

---

## 👨‍💻 About the Author
**Amine Akhennor** | Software Engineer & Senior Graphics Designer

With a Master's degree in Software Engineering and over 10 years of experience in Digital & Brand Strategy, I sit at the intersection of **Creative Design** and **High-Performance Development**.

My work focuses on bridging the gap between aesthetic visual communication and robust software architecture. Whether it's crafting high-end digital identities for the F&B sector or building autonomous AI agents for SEO automation, my goal is to deliver solutions that are as functional as they are visually impactful.

**Explore my professional work:**
- **Portfolio:** [amineakhennor.fwh.is](https://amineakhennor.fwh.is)
- **LinkedIn:** [linkedin.com/in/akhennoramine](https://www.linkedin.com/in/akhennoramine/)
