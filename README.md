# Multi-Agent AI Research System with LangChain

An automated multi-agent research assistant (**ResearchMind**) built with **LangChain**, **OpenAI (`gpt-4o-mini`)**, **Tavily Search**, **BeautifulSoup**, and **Streamlit**. Four specialized agents and LCEL chains collaborate sequentially—searching the web, scraping primary sources, drafting a structured research report, and critiquing the final output.

---

## Table of Contents

- [Features](#features)
- [Architecture & Pipeline Design](#architecture--pipeline-design)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Author](#author)

---

## Features

- **4-Stage Multi-Agent Pipeline:**
  1. **Search Agent (`build_search_agent`):** Uses `web_search` (Tavily API, top 5 results) to gather titles, URLs, and snippets on a topic.
  2. **Reader Agent (`build_reader_agent`):** Selects the most relevant URL from search output and uses `scrape_url` (`requests` + `BeautifulSoup`) to strip boilerplate HTML (`script`, `style`, `nav`, `footer`) and extract up to 3,000 characters of clean text.
  3. **Writer Chain (`writer_chain`):** LCEL chain (`writer_prompt | llm | StrOutputParser()`) that synthesizes search snippets and scraped content into a structured report with *Introduction*, *Key Findings*, *Conclusion*, and *Sources*.
  4. **Critic Chain (`critic_chain`):** LCEL chain (`critic_prompt | llm | StrOutputParser()`) that evaluates the generated report with a `Score: X/10`, *Strengths*, *Areas to Improve*, and a *One line verdict*.
- **Interactive Streamlit Web App (`app.py`):** Displays live pipeline progress cards, collapsible raw search/scraped outputs, rendered Markdown report with `.md` download button, and critic evaluation panel.
- **CLI Runner (`pipeline.py`):** Allows running the full 4-step `run_research_pipeline(topic)` directly from the terminal.

---

## Architecture & Pipeline Design

```mermaid
flowchart LR
    Topic["User Research Topic"] --> SearchAgent["1. Search Agent\n(gpt-4o-mini + web_search)"]
    SearchAgent -- "Tavily API (max 5 results)" --> SearchRes["Search Results\n(Titles, URLs, Snippets)"]
    SearchRes --> ReaderAgent["2. Reader Agent\n(gpt-4o-mini + scrape_url)"]
    ReaderAgent -- "HTTP GET + BeautifulSoup" --> Scraped["Scraped Article Text\n(up to 3,000 chars)"]
    SearchRes --> Combine["Combined Research Context"]
    Scraped --> Combine
    Combine --> WriterChain["3. Writer Chain (LCEL)\nStructured Markdown Report"]
    WriterChain --> Report["Final Report\n(Intro, Findings, Conclusion, Sources)"]
    Report --> CriticChain["4. Critic Chain (LCEL)\nScore + Strengths + Improvements"]
```

---

## Project Structure

```text
Multi-Agent-AI-Research-System-with-LangChain/
├── app.py               # Streamlit UI ("ResearchMind") with step status cards, report viewer & .md export
├── pipeline.py          # CLI entry point & run_research_pipeline() orchestrator
├── agents.py            # Search Agent, Reader Agent, writer_chain, and critic_chain definitions (gpt-4o-mini)
├── tools.py             # LangChain @tool definitions: web_search (Tavily) and scrape_url (BeautifulSoup)
├── requirements.txt     # Python dependencies
└── .gitignore           # Ignores .env, __pycache__/, and *.py[cod]
```

---

## Environment Variables

Create a `.env` file in the root directory with the following API keys:

| Variable | Required | Description |
| :--- | :--- | :--- |
| `OPENAI_API_KEY` | Yes | OpenAI API key used by `ChatOpenAI(model="gpt-4o-mini", temperature=0)` in `agents.py` |
| `TAVILY_API_KEY` | Yes | Tavily API key used by `TavilyClient` in `tools.py` for `web_search` |

---

## Getting Started

### Prerequisites

- **Python 3.10+** (recommended)
- Valid **OpenAI** and **Tavily** API keys

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/CHADxr/Multi-Agent-AI-Research-System-with-LangChain.git
   cd Multi-Agent-AI-Research-System-with-LangChain
   ```

2. **Create and activate a virtual environment (recommended):**
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   > **Note:** `app.py` uses **Streamlit** (`streamlit`), so if `streamlit` is not already installed in your environment, install it with `pip install streamlit`.

4. **Configure `.env`:**
   ```env
   OPENAI_API_KEY=your_openai_api_key
   TAVILY_API_KEY=your_tavily_api_key
   ```

---

## Usage

### Streamlit Web UI
```bash
streamlit run app.py
```
Enter a research topic, click **Run Research Pipeline**, inspect the raw search/scraped outputs, download the generated Markdown report, and review the Critic's evaluation.

### CLI Pipeline
```bash
python pipeline.py
```
Enter a research topic when prompted to run all four stages and view the outputs in your terminal.

---

## Author

- **Author:** VinitxDev (`pandeyvinit9555@gmail.com`)
- **Repository:** [CHADxr/Multi-Agent-AI-Research-System-with-LangChain](https://github.com/CHADxr/Multi-Agent-AI-Research-System-with-LangChain)
