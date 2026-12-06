# NeuroRoute — Adaptive Intelligence Orchestration Engine

> Don't just route intelligence. Design, execute and optimise how intelligence works.

## Overview

NeuroRoute is an adaptive intelligence orchestration engine that analyses computational requests, explores different execution strategies, compares their trade-offs and executes the selected strategy through an intelligent workflow engine.

Instead of directly assigning a request to a single AI model or processing pipeline, NeuroRoute evaluates multiple possible approaches and helps users make an informed execution decision.

Every strategy is represented as a Directed Acyclic Graph (DAG), allowing the system to coordinate different models, tools and processing components through a structured execution pipeline.

The platform focuses on making AI execution **adaptive, measurable, explainable and user-controlled.**

## Core Workflow

NeuroRoute follows a structured execution lifecycle:

1. **Request Understanding** – Analyses the user's natural-language request and converts it into a structured task representation.
2. **Capability Discovery** – Identifies the available models, tools, processing components and execution capabilities.
3. **Strategy Generation** – Composes 2–3 distinct execution strategies based on the request and available capabilities.
4. **Strategy Comparison** – Evaluates strategies across quality, cost, latency, token consumption, privacy, validation depth and complexity.
5. **User Approval** – Presents the strategies for inspection and requires explicit user approval before execution.
6. **Adaptive Execution** – Executes the approved DAG through a real orchestration engine with dependency management, parallel processing, retries and conditional routing.
7. **Dynamic Replanning** – Detects failures or validation issues and adapts execution by switching components or restructuring the workflow.
8. **Telemetry & Explainability** – Records execution metrics and explains the decisions, component selections, failures and adaptations.

## Key Features

### Intelligent Strategy Generation

- Generates multiple execution approaches for a single request.
- Represents each strategy as a structured DAG.
- Selects components according to task requirements and available capabilities.

### Strategy Comparison

- Compares execution strategies using multiple evaluation dimensions.
- Displays quality, cost, latency, tokens, privacy and complexity.
- Provides recommendations with supporting explanations.

### Adaptive Execution Engine

- Dependency-aware task execution.
- Parallel execution of independent branches.
- Conditional routing and fallback mechanisms.
- Retry and timeout handling.
- Pause, resume and cancellation support.
- Dynamic workflow replanning.

### Multi-Provider AI Integration

Supports integration with multiple AI providers:

- Google Gemini
- Groq
- Cloudflare Workers AI
- Anthropic
- OpenAI-compatible APIs
- Local Ollama models

Provider availability and connectivity can be tested through the Model & Capability Registry.

### Explainability & Validation

- Intermediate result validation.
- Evidence and agreement checks.
- Component-level execution traces.
- Failure analysis and replanning explanations.
- Clear distinction between deterministic and LLM-generated outputs.

### Execution Analytics

- Node-level execution duration.
- Token consumption tracking.
- Configured cost estimation.
- Execution history and telemetry.
- Strategy-level performance analysis.

### Multi-User Authentication

- User registration and login.
- PBKDF2-HMAC-SHA256 password hashing.
- HTTP-only session cookies and Bearer token authentication.
- User-specific data isolation.
- Independent ephemeral demo sessions.

## Execution Modes

NeuroRoute supports two execution modes.

**1. Deterministic Mode**

Works without external AI API credentials using local computational components.

Includes:

- PDF text extraction.
- Document segmentation and chunking.
- TF-IDF and BM25 retrieval.
- Hybrid information retrieval.
- Classification and aspect analysis.
- TextRank summarisation.
- Evidence validation.
- Statistical analysis using Pandas and NumPy.
- AST-whitelisted mathematical evaluation.

**2. LLM Mode**

Integrates external and local language models for tasks requiring generative intelligence and model-based processing.

Provider credentials are configured through environment variables. Provider failures and rate limits can trigger fallback mechanisms where compatible alternatives are available.

## Technology Stack

| Layer                  | Technologies                                                        |
| ---------------------- | ------------------------------------------------------------------- |
| Frontend               | React, TypeScript, Vite                                             |
| UI & Styling           | Tailwind CSS                                                        |
| Workflow Visualization | React Flow                                                          |
| State Management       | Zustand                                                             |
| Analytics              | Recharts                                                            |
| Backend                | Python, FastAPI                                                     |
| Database               | SQLite, SQLAlchemy                                                  |
| Validation             | Pydantic                                                            |
| AI Integration         | Gemini, Groq, Cloudflare, Anthropic, OpenAI-compatible APIs, Ollama |
| Document Processing    | pypdf, PDFium                                                       |
| Data Processing        | Pandas, NumPy, Scikit-learn                                         |
| Testing                | Pytest, Vitest, Playwright                                          |

## Project Structure

```text
NeuroRoute/
│
├── backend/
│   ├── app/
│   │   ├── api/              # API routes and serializers
│   │   ├── core/             # Configuration and settings
│   │   ├── database/         # Database configuration
│   │   ├── models/           # Database models
│   │   ├── schemas/          # Pydantic schemas
│   │   └── services/
│   │       ├── intelligence/ # Request analysis and strategy generation
│   │       ├── capabilities/ # Capability and component registry
│   │       ├── providers/    # AI provider integrations
│   │       ├── orchestration/# DAG validation and execution engine
│   │       ├── processing/   # Document and text processing
│   │       └── telemetry/    # Execution analytics
│   │
│   ├── tests/
│   └── scripts/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── store/
│   └── dist/
│
├── docs/
│   ├── architecture.md
│   ├── api.md
│   ├── implementation-checklist.md
│   └── demo-guide.md
│
├── .env.example
├── run.sh
├── dev.sh
└── README.md
```

## Getting Started

### Requirements

- Python 3.10+
- Node.js 18+

### Run the Application

```bash
./run.sh
```

This installs the required dependencies, builds the frontend and starts the application.

Access the platform at:

```text
http://127.0.0.1:8000
```

### Development Mode

```bash
pip install -r backend/requirements-dev.txt

cd frontend
npm install
cd ..

./dev.sh
```

### Configure AI Providers

Copy the environment template:

```bash
cp .env.example .env
```

Add the required provider credentials to enable external or local LLM integrations.

API credentials remain on the backend and are not exposed to the frontend.

## Demo

NeuroRoute includes a bundled sample research paper and a preconfigured demonstration workflow.

1. Open the Overview page.
2. Select **Load the demo request**.
3. Submit the research-paper analysis request.
4. Generate and compare the available strategies.
5. Inspect the recommended strategy.
6. Approve and execute the selected workflow.
7. Monitor the execution graph and live events.
8. Explore the final results, validation, execution trace and explainability report.

Controlled failure scenarios are also available to demonstrate fallback mechanisms and adaptive replanning.

Refer to [docs/demo-guide.md](docs/demo-guide.md) for the complete demonstration script.

## Testing & Verification

Backend tests:

```bash
cd backend
python -m pytest -q
```

Frontend tests:

```bash
cd frontend
npm test
```

Frontend production build:

```bash
npm run build
```

End-to-end smoke test:

```bash
cd backend
python scripts/smoke.py
```

Browser automation:

```bash
python backend/scripts/e2e_browser.py
```

## Design Philosophy

NeuroRoute is built around three principles:

- **User Control:** Execution strategies are presented for approval before execution.
- **Adaptability:** Workflows can respond to failures and changing execution conditions.
- **Transparency:** Every decision, execution step and adaptation can be inspected.

The objective is not simply to execute an AI request, but to understand how it can be executed, evaluate the available approaches and continuously improve the execution process.

---

**NeuroRoute — Intelligence, Orchestrated.**
