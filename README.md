# 🚀 TrustOps AI

### Intelligent LLM Testing, Evaluation & Monitoring Platform

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge\&logo=python)" />   \<img src="[https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge\&logo=fastapi)" />   \<img src="[https://img.shields.io/badge/Ollama-Local%20LLM-black?style=for-the-badge](https://img.shields.io/badge/Ollama-Local%20LLM-black?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge\&logo=sqlite)" />   \<img src="[https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge\&logo=githubactions)" /> \</p>

\<p align="center">   \<b>Making AI applications more reliable, testable and trustworthy.\</b> \</p>

---

## 📌 1. About the Project

**TrustOps AI** is an intelligent LLM testing and evaluation platform designed to improve the reliability of Large Language Model (LLM) applications.

When developers modify AI prompts or models, the application may produce incorrect answers, lower-quality responses, increased latency or higher costs.

TrustOps AI solves this problem by introducing prompt versioning, automated regression testing, evaluation and safe release management.

Our platform tests prompt changes before they reach users and helps developers identify problems early.

## 🎯 2. Problem Statement

LLM applications can behave differently even when only a small prompt change is made.

Common problems include:

- Incorrect or inconsistent AI responses.
- Unexpected quality degradation.
- Increased response time.
- Higher token and API costs.
- Difficulty tracking previous prompt versions.
- No reliable way to prevent bad prompt releases.

**Our solution:** Build a testing and release pipeline that evaluates every prompt change before deployment.

## 💡 3. Key Features

| Feature                 | Description                                                       |
| ----------------------- | ----------------------------------------------------------------- |
| 📝 Prompt Versioning    | Store and track every prompt version.                             |
| 🧪 Regression Testing   | Test new prompts against previous test cases.                     |
| 🤖 AI Evaluation        | Evaluate response quality using property checks and an LLM judge. |
| 📊 Performance Analysis | Compare quality, latency and token costs.                         |
| 🚦 Release Gate         | PASS, BLOCK or INCONCLUSIVE decisions.                            |
| 🔄 Rollback             | Restore a previous prompt version.                                |
| 🎯 Judge Calibration    | Compare AI judge results with human labels.                       |
| 📈 Dashboard            | Visualize testing and evaluation results.                         |

## 🛠️ 4. Technology Stack

| Technology            | Purpose                                |
| --------------------- | -------------------------------------- |
| Python 3.10+          | Main programming language              |
| FastAPI               | Backend API                            |
| Ollama                | Run local language models              |
| SQLite                | Store prompt versions and test results |
| HTML, CSS, JavaScript | Frontend                               |
| Chart.js              | Data visualization                     |
| Pytest                | Automated testing                      |
| Git & GitHub          | Version control                        |
| GitHub Actions        | Continuous integration                 |
| Docker                | Application packaging                  |

## 🏗️ 5. System Architecture

```mermaid
flowchart TD
    A["👨‍💻 Developer"] --> B["📝 Prompt Version Manager"]
    B --> C["🧪 Regression Test Suite"]
    C --> D["🤖 LLM Application"]
    D --> E["📊 Evaluation Engine"]
    E --> F["📈 Quality, Latency & Cost Analysis"]
    F --> G{"🚦 Release Gate"}
    G -->|PASS| H["🚀 Promote Release"]
    G -->|BLOCK| I["⛔ Block Release"]
    G -->|INCONCLUSIVE| J["🔍 Review Results"]
    H --> K["📊 Dashboard"]
    I --> K
    J --> K
    H --> L["🔄 Rollback Available"]

    classDef user fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef process fill:#ede9fe,stroke:#7c3aed,color:#3b0764
    classDef model fill:#cffafe,stroke:#0891b2,color:#164e63
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d

    class A user
    class B,C,E,F,K process
    class D model
    class G decision
    class H,L success
    class I,J danger
```

## 🔄 6. How TrustOps AI Works

```mermaid
flowchart LR
    A["Create Prompt"] --> B["Save Version"]
    B --> C["Run Tests"]
    C --> D["Evaluate Responses"]
    D --> E["Compare Results"]
    E --> F{"Release Decision"}
    F -->|PASS| G["Promote"]
    F -->|BLOCK| H["Reject"]
    F -->|INCONCLUSIVE| I["Review"]
    G --> J["Release History"]
    H --> J
    I --> J

    style A fill:#dbeafe,stroke:#2563eb,color:#111
    style B fill:#e0e7ff,stroke:#4f46e5,color:#111
    style C fill:#f3e8ff,stroke:#9333ea,color:#111
    style D fill:#cffafe,stroke:#0891b2,color:#111
    style E fill:#fef3c7,stroke:#d97706,color:#111
    style F fill:#ffedd5,stroke:#ea580c,color:#111
    style G fill:#dcfce7,stroke:#16a34a,color:#111
    style H fill:#fee2e2,stroke:#dc2626,color:#111
    style I fill:#fef9c3,stroke:#ca8a04,color:#111
```

### Workflow Explanation

1. Create a new AI prompt.
2. Save it as a numbered version.
3. Run the regression test suite.
4. Evaluate the AI responses.
5. Compare the new version with the live version.
6. Decide whether to PASS, BLOCK or review the release.
7. Promote the approved version or roll back when required.

## 🧠 7. Evaluation System

TrustOps AI evaluates responses using two methods:

**1. Property-based checks**

- Contains required words.
- Does not contain unwanted words.
- Regular expression validation.
- Maximum response length.
- Valid JSON format.
- Expected refusal checks.

**2. LLM-as-a-Judge**

An LLM judge evaluates response quality and provides a validated score.

Its accuracy is compared against human evaluations to measure reliability.

## 📊 8. Performance Metrics

The platform measures:

| Metric           | Purpose                                               |
| ---------------- | ----------------------------------------------------- |
| Gate Catch Rate  | Measures how many bad changes are detected.           |
| False Alarm Rate | Measures how often harmless changes are blocked.      |
| Cohen's Kappa    | Measures agreement between AI judge and human labels. |
| Latency          | Measures response time.                               |
| Token Cost       | Measures token usage and estimated cost.              |
| Rollback Time    | Measures how quickly an earlier version is restored.  |

### Release Gate Decisions

```mermaid
flowchart TD
    A["Evaluate Candidate Prompt"] --> B{"Compare with Live Version"}
    B -->|Quality acceptable| C["PASS ✅"]
    B -->|Significant quality drop| D["BLOCK ❌"]
    B -->|Insufficient evidence| E["INCONCLUSIVE ⚠️"]

    style C fill:#bbf7d0,stroke:#16a34a,color:#14532d
    style D fill:#fecaca,stroke:#dc2626,color:#7f1d1d
    style E fill:#fef3c7,stroke:#d97706,color:#78350f
```

## 📁 9. Project Folder Structure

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

*The structure will be expanded as development progresses.*

## 📅 10. Development Roadmap

```mermaid
flowchart TD
    A["Phase 1: Project Setup"] --> B["Phase 2: FastAPI Backend"]
    B --> C["Phase 3: LLM Integration"]
    C --> D["Phase 4: Regression Testing"]
    D --> E["Phase 5: Response Evaluation"]
    E --> F["Phase 6: Prompt Versioning"]
    F --> G["Phase 7: Release Gate"]
    G --> H["Phase 8: Dashboard"]
    H --> I["Phase 9: Testing & Documentation"]

    style A fill:#dbeafe,stroke:#2563eb,color:#111
    style B fill:#e0e7ff,stroke:#4f46e5,color:#111
    style C fill:#ede9fe,stroke:#7c3aed,color:#111
    style D fill:#f3e8ff,stroke:#9333ea,color:#111
    style E fill:#cffafe,stroke:#0891b2,color:#111
    style F fill:#ccfbf1,stroke:#0d9488,color:#111
    style G fill:#fef3c7,stroke:#d97706,color:#111
    style H fill:#ffedd5,stroke:#ea580c,color:#111
    style I fill:#dcfce7,stroke:#16a34a,color:#111
```

## 💻 11. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd TrustOps-AI
```

### Step 2: Create Virtual Environment

```bash
python -m venv venv
```

### Step 3: Activate Environment

**Windows:**

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Backend

```bash
uvicorn backend.main:app --reload
```

Open the API documentation:

```text
http://127.0.0.1:8000/docs
```

*Run commands as the corresponding modules are implemented.*

## 👥 12. Team Members

| Team Member               | GitHub                                                   | Responsibility                            |
| ------------------------- | -------------------------------------------------------- | ----------------------------------------- |
| Vaishnavi Nitin Bhise     | [@VaishnaviBhise05](https://github.com/VaishnaviBhise05) | LLM Application, FastAPI, Docker          |
| Srushti Navnath Jamdar    | [@Srushti0300](https://github.com/Srushti0300)           | Test Suite, Annotation, Judge Calibration |
| Pranjal Dhananjay Dhamane | [@prajudhamane8010](https://github.com/prajudhamane8010) | Versioning, CI Gate, Canary and Rollback  |

## 🔬 13. Dataset

The project uses a team-created dataset containing:

- 150–300 regression test cases.
- Approximately 100 human-labelled answers.
- 30+ deliberately bad prompt edits.
- 30+ harmless prompt edits.

The dataset will be documented in `DATA_CARD.md`, including its source, licence, row counts and splits.

## 🌟 14. Our Contribution

Our project focuses on:

- Noise-aware release decisions using repeated runs and confidence intervals.
- Measuring the reliability of the release gate itself.
- Considering quality, latency and cost together.
- Providing a free, local-first platform that can run on a laptop.

## 🔮 15. Future Scope

Possible future extensions include:

- Hallucination and safety evaluation suites.
- Full production monitoring.
- Multi-model support.
- Cloud deployment.
- Additional language support.

## 📚 16. References

1. [LLM-as-a-Judge – NeurIPS 2023](https://arxiv.org/abs/2306.05685)
2. [CheckList: Behavioral Testing of NLP Models](https://arxiv.org/abs/2005.04118)
3. [Langfuse – Prompt CI/CD](https://langfuse.com/resources/engineering/prompt-cicd)
4. [Promptfoo – CI/CD Integration](https://promptfoo.dev/docs/integrations/ci-cd/)
5. [FastAPI Documentation](https://fastapi.tiangolo.com/)
6. [Ollama Documentation](https://ollama.com/)

---

## ❤️ 17. Project Vision

> Making every AI prompt change measurable, testable and reversible.

**TrustOps AI — Building Trust in Every AI Release.**

\<p align="center">
&#x20; ⭐ If you find this project interesting, consider giving it a star!
\</p>

\<p align="center">
&#x20; \<b>Made with ❤️ by Team TrustOps AI\</b>
\</p>
