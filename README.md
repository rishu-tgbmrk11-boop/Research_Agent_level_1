# Research Agent 🤖

[![Live demo](https://img.shields.io/badge/Live%20demo-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://researchagentlevel1.streamlit.app/)

A research assistant built on the **planning pattern**: it breaks a question into sub-questions, searches the web for each one, and writes a structured answer with source URLs.

## How it works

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
