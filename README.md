<div align="center">

# 🔎 Research Agent

**Ask a question, get a web-researched answer with its sources**

<a href="https://researchagentlevel1.streamlit.app/"><img src="https://img.shields.io/badge/live%20demo-open-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="live demo: open"/></a>
<img src="https://img.shields.io/badge/model-gpt--oss--120b%20on%20Groq-F55036?style=flat-square" alt="model: gpt-oss-120b on Groq"/>
<img src="https://img.shields.io/badge/search-Tavily-0EA5E9?style=flat-square" alt="search: Tavily"/>
<img src="https://img.shields.io/badge/pattern-planning-8B5CF6?style=flat-square" alt="pattern: planning"/>

</div>

[![Research Agent explaining conformal prediction](docs/images/demo.png)](https://researchagentlevel1.streamlit.app/)

<div align="center"><sub>Real answer from the live app. The demo sleeps when idle: if you see "Zzzz", press the wake-up button.</sub></div>

A research assistant built on the **planning pattern**: it breaks a question into sub-questions, searches the web for each one, and writes a structured answer with source URLs.

## How it works

```mermaid
flowchart LR
    Q([Question]) --> P[Plan<br/>sub-questions]
    P --> S[web_search<br/>Tavily]
    S --> D{Enough<br/>evidence?}
    D -->|no, under 5 turns| S
    D -->|yes| W[Write report]
    D -->|nothing found twice| K[Answer from own knowledge<br/>and say so]
    W --> R([Report with links])
    K --> R
```

1. **Plan:** the system prompt makes the model split the question into researchable sub-questions.
2. **Search:** for each one it calls `web_search` (Tavily API, top 2 results with URLs).
3. **Synthesise:** it combines the findings into one structured report and cites every source.

The model (`groq:openai/gpt-oss-120b` by default) is one string in the code, so swapping providers through aisuite is a one-line change.

## Guardrails against loops and hallucinations

- **Tool-call cap:** `max_turns=5` stops runaway search loops.
- **Give-up rule:** if search returns nothing useful after 2 attempts, the agent stops searching, answers from its own knowledge, and **says clearly** that it found no external sources.
- **Disambiguation:** the prompt pins down ambiguous terms (for example, "aisuite" is a Python library, not ASUS software).
- **Clean fallback:** if the run ends without a final answer, the last agent message is shown instead of crashing.

## Run it

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```
GROQ_API_KEY=...
TAVILY_API_KEY=...
```

```bash
streamlit run app_test1.py    # web app (set up for Streamlit Cloud)
python main.py                # terminal version
```

## Files

| File | Purpose |
|---|---|
| `main.py` | Terminal agent loop |
| `app_test1.py` | Streamlit web app, including a runtime patch for a Groq `reasoning_content` error on Streamlit Cloud |
| `tools_real.py` | Tavily web search tool |

**Stack:** Python · aisuite · Groq · Tavily · Streamlit
