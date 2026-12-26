# BuildPulse

An AI-powered CI/CD health and bottleneck analyzer that turns raw software build logs into clear, actionable insights.

---

## What It Does

When software teams write code, automated systems ("CI/CD pipelines") test and package that code hundreds or thousands of times. Over time, these systems produce massive spreadsheets of build logs—recording whether each build **passed**, **failed**, or **errored**, and how long it took.

Reading thousands of rows of build logs by hand is nearly impossible. **BuildPulse** acts like an automated health checkup for your software delivery pipeline:

- **Build Health:** Shows how often builds succeed vs. fail across projects.
- **Bottlenecks:** Pinpoints which projects or stages are taking way too long.
- **Failure Patterns:** Highlights which projects break most often and whether failures come from code bugs or infrastructure errors.
- **Plain-Language Recommendations:** Uses an AI assistant to explain *why* things are slowing down or breaking, and suggests concrete next steps—no data-science or Python expertise required to read the results.

---

## How It Works (Technical Architecture)

Under the hood, BuildPulse combines **deterministic process mining** with **agentic AI**:

```text
┌─────────────────────┐
│   CI/CD Build Logs  │  (TravisTorrent CSV)
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Process Analyzer  │  (PM4Py + Pandas)
│  - Load & validate  │
│  - Compute metrics  │
│  - Build DFG graph  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Structured Metrics │  (BuildAnalysisResult)
│  - Success rates    │
│  - Duration stats   │
│  - Bottlenecks      │
└──────────┬──────────┘
           │
     ┌─────┼─────────────────┐
     │     │                 │
     ▼     ▼                 ▼
┌──────────┐ ┌────────────┐ ┌──────────────┐
│  Agent   │ │Vector Store│ │ LLM Reporter │
│(LangGraph)│ │ (ChromaDB) │ │ (LangChain)  │
│ - Tools  │ │ - Embed    │ │ - Templates  │
│ - ReAct  │ │ - Search   │ │ - Sections   │
└────┬─────┘ └─────┬──────┘ └──────┬───────┘
     │       ◄─────┘               │
     ▼                             ▼
┌──────────┐              ┌──────────────┐
│ Dynamic  │              │  Markdown    │
│ Analysis │              │  Report      │
└──────────┘              └──────────────┘
```

1. **Process Mining (`src/process_analyzer.py`):** Uses [PM4Py](https://pm4py.fit.fraunhofer.de/) to model consecutive builds per project as an event log and generate a **Directly-Follows Graph (DFG)** of build status transitions.
2. **Structured Data Models (`src/models.py`):** Packages all computed statistics into `BuildAnalysisResult` dataclasses for clean JSON serialization and LLM context formatting.
3. **ReAct Agent (`src/agent.py`):** A LangGraph ReAct agent equipped with specialized tools (`analyze_bottlenecks`, `analyze_failures`, `compare_projects`, and historical search) to investigate questions autonomously.
4. **Historical Memory (`src/vector_store.py`):** Persists past analyses in **ChromaDB** using OpenAI embeddings (`text-embedding-3-small`) so the agent can compare current runs against historical trends.
5. **Report Generator (`src/llm_reporter.py`):** Uses LangChain prompt templates (`prompts/`) to produce structured 4-section Markdown reports.
6. **Evaluation & MLOps (`src/evaluation.py`):** Logs experiments to **MLflow**, tracks token cost and latency, computes ROUGE scores, and supports A/B testing across models.

<!-- ### Process Mining Example: TravisTorrent Dataset

The following Directly-Follows Graph (DFG) was generated from 10,000 CI/CD builds across 21 open-source Java projects:

![DFG - Build Status Transitions](docs/dfg-example.png)

- **Nodes** represent build statuses (`passed`, `failed`, `errored`, `canceled`).
- **Edges** show transitions between consecutive builds per project, labeled with frequency.
- Helps spot **recovery rates** (`failed → passed`), **stability** (`passed → passed`), and **infrastructure issues** (`errored` loops). -->

---

## Key Features

- **Agentic Investigation:** ReAct-style LangGraph agent that autonomously queries build metrics and historical runs.
- **Historical Analysis:** ChromaDB vector store with semantic search across past analyses.
- **Process Mining Integration:** PM4Py DFG visualization and duration/failure metrics.
- **A/B Testing & Evaluation:** MLflow tracking, auto-calculated response metrics, user ratings, and quality-vs-cost/latency dashboards.
- **Interactive Web UI:** 4-tab Streamlit app (**Upload**, **Metrics**, **Agent**, **Evaluation**).

---

## Development Phases

- [x] **Phase 1: Data Pipeline & Process Mining**
  - Core data models (`BuildEvent`, `Bottleneck`, `ProjectMetrics`, `BuildAnalysisResult`)
  - `ProcessAnalyzer` with PM4Py Directly-Follows Graph (DFG) visualization and unit tests

- [x] **Phase 2: AI Agent & Report Generation**
  - Provider-agnostic LLM factory (`src/llm_provider.py`) and structured Markdown `LLMReporter`
  - LangGraph ReAct agent (`src/agent.py`) with tools for bottlenecks, failures, and project comparisons

- [x] **Phase 3: Historical Memory & Evaluation**
  - ChromaDB vector store (`src/vector_store.py`) with OpenAI embeddings and semantic history search
  - MLflow experiment tracking, ROUGE scoring, auto-calculated metrics, and A/B testing dashboards

- [x] **Phase 4: Web Application & Deployment**
  - 4-tab Streamlit UI (`app.py`), demo notebook, and Streamlit Community Cloud deployment

- [ ] **Phase 5: Multi-Agent Orchestration & API** *(Upcoming)*
  - LangGraph supervisor, FastAPI REST API, and Docker containerization

---

## Installation & Quick Start

```bash
# Clone repository
git clone https://github.com/shivanirai08/build-pulse
cd build-pulse

# Create virtual environment
python3.11 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Add your OPENAI_API_KEY in .env
```

### Run the Web App

```bash
streamlit run app.py
```

### View MLflow Experiments

```bash
mlflow ui --port 5000
```

### Python Usage

```python
from pathlib import Path
from src.process_analyzer import ProcessAnalyzer
from src.agent import DevFlowAgent

# 1. Load and analyze CI/CD data
analyzer = ProcessAnalyzer()
analyzer.load_data(Path("data/sample/travistorrent_10k.csv"))
result = analyzer.analyze()

# 2. Investigate with the ReAct agent (defaults to gpt-4o-mini)
agent = DevFlowAgent()
print(agent.investigate(result, "Which project has the highest failure rate?"))
```

---

## Project Structure

```text
devflow-analyzer/
├── app.py                  # Streamlit web application
├── src/
│   ├── models.py           # Data classes
│   ├── process_analyzer.py # PM4Py analysis & DFG generation
│   ├── llm_provider.py     # LLM factory
│   ├── llm_reporter.py     # Structured report generation
│   ├── agent.py            # LangGraph ReAct agent with tools
│   ├── vector_store.py     # ChromaDB vector store for history
│   └── evaluation.py       # MLflow tracking & A/B testing
├── prompts/                # Prompt templates
├── tests/                  # Unit tests (114 tests)
├── data/sample/            # Sample datasets
├── outputs/                # Generated reports & figures
├── mlruns/                 # MLflow experiment logs
└── docs/                   # Documentation & decisions
```

## Data Format

BuildPulse works with TravisTorrent-style CSV data. Required columns:

| Column | Description |
|---|---|
| `tr_build_id` | Unique build identifier |
| `gh_project_name` | Project name |
| `tr_status` | Build status (`passed`, `failed`, `errored`) |
| `tr_duration` | Build duration in seconds |
| `gh_build_started_at` | Build timestamp |
