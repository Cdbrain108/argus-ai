# Argus AI — Automated Exploratory Data Analyst

**Argus AI** is an autonomous exploratory data analysis (EDA) platform. Upload a CSV or Excel dataset (or load a bundled sample) to get an instant 0–100 dataset health score, automated univariate/bivariate/multivariate statistics, interactive charts, PDF reports, and a LangGraph AI analyst backed by an AST-sandboxed Python execution engine.

- **Live Web App (Firebase Hosting):** [https://argus-eda.web.app](https://argus-eda.web.app)

---

## 1. System Architecture & LangGraph Analyst Flow

Natural-language questions are routed through a modular LangGraph `StateGraph` ([backend/agents/graph.py](backend/agents/graph.py)) operating over `AnalystState`:

```mermaid
flowchart TD
    START([User Data Question]) --> planner[1. planner]
    planner -->|meta_identity / dataset_suggestions / out_of_domain| conversational[2. conversational]
    planner -->|known deterministic intent| canned_tool[3. canned_tool]
    planner -->|custom / multi-column query| sandbox_code[4. sandbox_code]

    sandbox_code -->|AST/runtime error| self_correct[5. self_correct]
    self_correct -->|retry| sandbox_code
    self_correct -->|max retries| explainer

    canned_tool --> explainer[6. explainer]
    sandbox_code -->|verified result| explainer
    conversational --> END([Response])
    explainer --> END
```

### How Each Node & Agent Works

1. **`planner` ([backend/agents/planner.py](backend/agents/planner.py)):**
   Initialized per dataset profile as `Planner(profile)`, extracting `self.column_names`. `classify_intent()` runs fast deterministic heuristics first (returning immediately if confidence `>= 0.8`) and falls back to LLM classification across 13 intents mapped in `INTENT_TO_TOOL`:
   - Deterministic intents (`summary_overview`, `distribution_analysis`, `relationship_analysis`, `correlation_analysis`, `feature_importance`, `outlier_detection`, `missing_value_analysis`, `data_cleaning`, `multivariate`) route to `canned_tool`.
   - `custom` routes to `sandbox_code`.
   - `meta_identity`, `dataset_suggestions`, and `out_of_domain` route to `conversational`.
2. **`canned_tool` ([backend/tools/registry.py](backend/tools/registry.py), [backend/agents/tool_router.py](backend/agents/tool_router.py)):**
   Executes exact Pandas / SciPy / scikit-learn primitives (histograms, Pearson/Spearman correlation, Chi-Square, Random Forest feature importance, PCA + K-Means) with zero LLM arithmetic.
3. **`sandbox_code` & `self_correct` ([backend/sandbox/runner.py](backend/sandbox/runner.py), [backend/sandbox/validator.py](backend/sandbox/validator.py)):**
   Generates dynamic Pandas code for custom multi-column queries and enforces a **dual-gate security sandbox**:
   - **Gate 1 — Static Python AST Inspector:** Parses code with `ast.parse` and blocks forbidden imports (`os`, `sys`, `subprocess`), `exec`/`eval`/`__import__`, and dunder attribute access.
   - **Gate 2 — Isolated Multiprocessing Child Sandbox:** Executes validated code with restricted globals and a strict timeout watchdog; errors loop through `self_correct` for automatic repair.
4. **`explainer` ([backend/services/narration.py](backend/services/narration.py)):**
   Translates the verified statistical output into plain-English findings.

---

## 2. Tech Stack & Repository Layout

- **Backend:** FastAPI, LangGraph, Pandas, NumPy, SciPy, scikit-learn, Python `ast` + `multiprocessing` sandbox
- **Frontend:** React 18, Vite, Firebase Hosting & Auth ([firebase.json](firebase.json))
- **Deployment:** Multi-stage [Dockerfile](Dockerfile) (Node 20 frontend build + Python 3.12 FastAPI runner) & Firebase Hosting

```text
.
├── backend/
│   ├── main.py              # FastAPI app factory & static SPA serving
│   ├── agents/
│   │   ├── graph.py         # 6-node LangGraph AnalystState workflow
│   │   ├── planner.py       # Heuristic + LLM intent classifier (13 intents)
│   │   ├── orchestrator.py  # AgentOrchestrator session & explanation handler
│   │   └── tool_router.py   # Intent -> deterministic tool dispatcher
│   ├── analysis/            # Overview health score, univariate, bivariate, multivariate
│   ├── sandbox/             # AST validator & multiprocessing child runner
│   ├── tools/registry.py    # Deterministic statistical tool registry
│   └── api/                 # REST endpoints (datasets, analysis, cleaning, chat, reports)
├── frontend/                # React + Vite SPA deployed to Firebase Hosting
├── Dockerfile               # Production container build
└── firebase.json            # Firebase Hosting config (target: argus-eda)
```
