# 🚀 TrustOps AI
### Prompt Versioning • Regression Testing • Intelligent Release Monitoring

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black?style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Making Every AI Release More Reliable, Measurable and Trustworthy.**

</div>

---

# 🌐 01. Project Overview

**TrustOps AI** is an intelligent LLMOps platform designed to test, evaluate, version and safely manage changes in Large Language Model applications.

In modern AI applications, even a small prompt modification can affect response quality, accuracy, latency and cost.

TrustOps AI introduces an automated evaluation and release pipeline that checks prompt changes before they reach users.

Instead of blindly deploying every update, developers can test, compare, evaluate and approve changes with confidence.

### 🎯 Our Mission

To make AI application updates safer by combining automated testing, intelligent evaluation, performance measurement and reliable rollback mechanisms.

---

# ⚠️ 02. The Problem We Solve

Traditional software testing often relies on predictable outputs. LLM applications are different because their responses can vary between runs.

| Problem | Impact |
|---|---|
| ❌ Prompt changes | Unexpected response quality degradation |
| ❌ Hallucinations | Incorrect or misleading answers |
| ❌ Unstable outputs | Different results across repeated runs |
| ❌ Increased latency | Slower AI applications |
| ❌ Higher token usage | Increased operational costs |
| ❌ No version tracking | Difficult recovery from failed changes |

### 💡 Our Solution

TrustOps AI creates a structured testing pipeline that identifies risky prompt changes before release.

---

# ✨ 03. Core Features

| Feature | What it does |
|---|---|
| 📝 Prompt Version Control | Saves every prompt as a numbered, immutable version. |
| 🧪 Regression Testing | Checks whether new prompts break existing behaviour. |
| 🤖 LLM Evaluation | Uses property checks and an LLM judge to evaluate responses. |
| 📊 Quality Comparison | Compares candidate and live prompt performance. |
| 🚦 Intelligent Release Gate | Decides PASS, BLOCK or INCONCLUSIVE. |
| 🔄 Rollback System | Restores a previously approved prompt version. |
| 🎯 Judge Calibration | Measures AI judge agreement with human evaluations. |
| 📈 Performance Dashboard | Displays quality, latency and token cost metrics. |
| 🚀 Canary Release | Tests a candidate release before full promotion. |

---

# 🏗️ 04. System Architecture

```mermaid
flowchart TB
    U(["👨‍💻 Developer"])
    P["📝 Prompt Version Manager"]
    DB[("🗄️ SQLite Database")]
    T["🧪 Regression Test Engine"]
    L["🤖 LLM Application"]
    E["🧠 Evaluation Engine"]
    M["📊 Metrics Analyzer"]
    G{"🚦 Intelligent Release Gate"}
    PASS["🟢 PASS"]
    BLOCK["🔴 BLOCK"]
    REVIEW["🟡 INCONCLUSIVE"]
    R["🚀 Release Promotion"]
    RB["🔄 Rollback"]
    D["📈 Dashboard"]

    U --> P
    P <--> DB
    P --> T
    T --> L
    L --> E
    E --> M
    M --> G
    G --> PASS
    G --> BLOCK
    G --> REVIEW
    PASS --> R
    R --> DB
    BLOCK --> RB
    REVIEW --> D
    R --> D
    RB --> D

    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764
    classDef cyan fill:#cffafe,stroke:#0891b2,color:#164e63
    classDef orange fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

    class U blue
    class P,T,E purple
    class L,M cyan
    class G orange
    class PASS,R green
    class BLOCK,RB red
    class REVIEW,D orange
```

---

# 🔄 05. How the Platform Works

```mermaid
flowchart TD
    A(["START"]) --> B["Create or Modify Prompt"]
    B --> C["Save New Prompt Version"]
    C --> D["Execute Regression Test Suite"]
    D --> E["Collect Multiple LLM Responses"]
    E --> F["Evaluate Response Quality"]
    F --> G["Measure Latency and Token Cost"]
    G --> H["Compare Candidate vs Live Version"]
    H --> I{"Release Gate"}
    I -->|PASS| J["Promote Candidate"]
    I -->|BLOCK| K["Reject Candidate"]
    I -->|INCONCLUSIVE| L["Manual Review"]
    J --> M["Record Release History"]
    K --> N["Keep Existing Live Version"]
    L --> M
    M --> O(["END"])
    N --> O

    style A fill:#dbeafe,stroke:#2563eb,color:#111
    style B fill:#e0e7ff,stroke:#4f46e5,color:#111
    style C fill:#ede9fe,stroke:#7c3aed,color:#111
    style D fill:#f3e8ff,stroke:#9333ea,color:#111
    style E fill:#cffafe,stroke:#0891b2,color:#111
    style F fill:#ccfbf1,stroke:#0d9488,color:#111
    style G fill:#fef3c7,stroke:#d97706,color:#111
    style H fill:#ffedd5,stroke:#ea580c,color:#111
    style I fill:#fed7aa,stroke:#c2410c,color:#111
    style J fill:#dcfce7,stroke:#16a34a,color:#111
    style K fill:#fee2e2,stroke:#dc2626,color:#111
    style L fill:#fef9c3,stroke:#ca8a04,color:#111
```

### 📌 Release Gate Modes

| Gate Mode | Purpose |
|---|---|
| No Gate | Allows every change. |
| Exact Match | Checks exact response matches. |
| Average Score | Compares average evaluation scores. |
| Noise-Aware Gate | Considers repeated-run variation and confidence intervals. |

The noise-aware gate considers response quality alongside meaningful latency and cost changes.

---

# 🧠 06. Intelligent Evaluation Engine

TrustOps AI uses two evaluation approaches.

### A. Property-Based Evaluation

- `contains` – Checks required content.
- `not_contains` – Detects unwanted content.
- `regex` – Validates response patterns.
- `max_length` – Checks response length.
- `valid_json` – Validates JSON responses.
- `refusal_expected` – Checks expected refusals.

### B. LLM-as-a-Judge

An LLM evaluates the quality of generated responses and provides a validated score.

The judge is calibrated against human-labelled answers to understand how reliably it evaluates responses.

### C. Statistical Comparison

We use:

- Repeated test runs.
- Paired bootstrap confidence intervals.
- Accuracy.
- Cohen's Kappa.
- Confusion matrix.

---

# 📊 07. Performance Metrics

The platform measures the reliability of both the LLM application and its release gate.

| Metric | Meaning |
|---|---|
| 🎯 Catch Rate | Percentage of bad changes detected. |
| ⚠️ False Alarm Rate | Percentage of harmless changes incorrectly blocked. |
| 🤝 Cohen's Kappa | Agreement between human labels and AI judge. |
| ⏱️ Latency | Time taken to generate responses. |
| 💰 Token Cost | Estimated cost of model usage. |
| 🔄 Rollback Time | Time required to restore an earlier version. |
| 📉 Run-to-Run Noise | Variation between repeated evaluations. |

### 📈 Evaluation Dashboard Concept

```mermaid
flowchart LR
    A["📥 Test Results"] --> B["📊 Quality Analysis"]
    A --> C["⏱️ Latency Analysis"]
    A --> D["💰 Cost Analysis"]
    B --> E["📈 Dashboard"]
    C --> E
    D --> E
    E --> F["🚦 Release Decision"]

    style A fill:#dbeafe,stroke:#2563eb,color:#111
    style B fill:#ede9fe,stroke:#7c3aed,color:#111
    style C fill:#cffafe,stroke:#0891b2,color:#111
    style D fill:#fef3c7,stroke:#d97706,color:#111
    style E fill:#dcfce7,stroke:#16a34a,color:#111
    style F fill:#ffedd5,stroke:#ea580c,color:#111
```

*Dashboard charts will display actual evaluation results once the platform is implemented.*

---

# 💻 08. Technology Stack

| Layer | Technology |
|---|---|
| Programming | Python 3.10+ |
| Backend | FastAPI |
| Language Model | Ollama |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Visualization | Chart.js |
| Testing | Pytest |
| CI/CD | GitHub Actions |
| Packaging | Docker |
| Version Control | Git & GitHub |

---

# 📁 09. Project Structure

```text
TrustOps-AI/
│
├── backend/
│   └── main.py
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── prompts/
│   └── prompt_versions.py
│
├── evaluation/
│   ├── evaluator.py
│   └── judge.py
│
├── tests/
│   ├── test_prompts.py
│   └── test_regression.py
│
├── data/
│   └── DATA_CARD.md
│
├── docs/
│   └── weekly_log.md
│
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

# 🗺️ 10. Development Roadmap

```mermaid
flowchart TD
    A["01. Project Setup"] --> B["02. Backend Development"]
    B --> C["03. Local LLM Integration"]
    C --> D["04. Regression Test Suite"]
    D --> E["05. Response Evaluation"]
    E --> F["06. Prompt Versioning"]
    F --> G["07. Release Gate"]
    G --> H["08. Canary & Rollback"]
    H --> I["09. Dashboard & CI/CD"]
    I --> J["10. Testing & Documentation"]

    classDef phase1 fill:#dbeafe,stroke:#2563eb,color:#111
    classDef phase2 fill:#ede9fe,stroke:#7c3aed,color:#111
    classDef phase3 fill:#cffafe,stroke:#0891b2,color:#111
    classDef phase4 fill:#dcfce7,stroke:#16a34a,color:#111
    classDef phase5 fill:#fef3c7,stroke:#d97706,color:#111

    class A,B phase1
    class C,D phase2
    class E,F phase3
    class G,H phase4
    class I,J phase5
```

---

# 🧪 11. Dataset

Our project uses a team-created dataset.

| Dataset Component | Target Size |
|---|---:|
| Regression Test Cases | 150–300 |
| Human-Labelled Answers | Approximately 100 |
| Deliberately Bad Prompt Edits | 30+ |
| Harmless Prompt Edits | 30+ |

Test categories include:

- Normal cases
- Edge cases
- Adversarial cases
- Past-failure cases

Dataset sources, licences, row counts and splits will be documented in `DATA_CARD.md`.

---

# ⚙️ 12. Installation and Setup

### Prerequisites

- Python 3.10 or above.
- Git.
- Ollama.
- Docker (for containerized execution).

### Step 1: Clone Repository

```bash
git clone YOUR_REPOSITORY_URL
cd TrustOps-AI
```

### Step 2: Create Virtual Environment

```bash
python -m venv venv
```

### Step 3: Activate Environment

Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Start Backend

```bash
uvicorn backend.main:app --reload
```

### Step 6: Open API Documentation

```text
http://127.0.0.1:8000/docs
```

*These instructions will be finalized as the corresponding modules are developed.*

---

# 👥 13. Team TrustOps AI

| Member | Responsibility |
|---|---|
| **Vaishnavi Nitin Bhise** | LLM Application, FastAPI, Docker |
| **Srushti Navnath Jamdar** | Test Suite, Annotation, Judge Calibration |
| **Pranjal Dhananjay Dhamane** | Versioning, CI Gate, Canary & Rollback |

### 🤝 Collaboration

We work together using GitHub branches, commits and pull requests to maintain code quality and track project progress.

---

# 🌟 14. Our Unique Contribution

What makes TrustOps AI valuable?

1. **Noise-aware evaluation:** Uses repeated runs and confidence intervals to make better release decisions.
2. **Gate reliability measurement:** Evaluates how often the gate catches bad changes and incorrectly blocks harmless changes.
3. **Multi-dimensional decisions:** Considers quality, latency and cost together.
4. **Local-first architecture:** Uses free and open-source tools to run on a laptop.
5. **Safe releases:** Supports canary promotion and rollback.

---

# 🔮 15. Future Enhancements

Potential extensions beyond this semester's scope:

- Advanced hallucination and safety evaluation.
- Full production monitoring.
- Multi-model support.
- Cloud deployment.
- Multilingual evaluation.

---

# 📚 16. References

1. [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)
2. [Beyond Accuracy: Behavioral Testing of NLP Models with CheckList](https://arxiv.org/abs/2005.04118)
3. [Langfuse – Prompt CI/CD](https://langfuse.com/resources/engineering/prompt-cicd)
4. [Promptfoo – CI/CD Integration](https://promptfoo.dev/docs/integrations/ci-cd/)
5. [FastAPI Documentation](https://fastapi.tiangolo.com/)
6. [Ollama Documentation](https://ollama.com/)
7. [SQLite Documentation](https://www.sqlite.org/docs.html)
8. [GitHub Actions Documentation](https://docs.github.com/actions)

---

# 🔐 17. Project Guidelines

- Free and open-source tools only.
- Never commit API keys, secrets or private model weights.
- Keep test results reproducible.
- Report failures and evaluation variance honestly.
- Maintain weekly progress logs.
- Use branches and pull requests for team collaboration.
- Declare AI coding assistants in the final report.

---

<div align="center">

## 💙 TRUSTOPS AI

### "Test Before You Trust. Evaluate Before You Release."

**Building Trust in Every AI Release.**

Made with ❤️ by Team TrustOps AI

</div>
