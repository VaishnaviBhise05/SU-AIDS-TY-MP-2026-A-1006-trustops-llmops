# TrustOps AI

**Prompt Versioning, Regression Gating and Rollback for Language Model Applications in Continuous Delivery**

Mini Project 2026–27 | TY B.Tech AI & DS | Sanjivani University | Handbook Problem Code: **MP-12.3** | Domain: MLOps and LLMOps

## 1. Project Identity

| Item | Details |
|---|---|
| Project Title | Prompt Versioning, Regression Gating and Rollback for Language Model Applications in Continuous Delivery |
| Short Name | TrustOps AI |
| Handbook Code | MP-12.3 |
| Domain | Domain 12: MLOps and LLMOps |
| Related Roles | MLOps / Platform Engineer, Forward Deployed Engineer |
| Level | L2 this semester; extended towards L3 in final year |
| Programme | TY B.Tech AI & DS, Sanjivani University |
| Division | A |
| Guide | Satyanarayana Jitendra |
| GitHub Repository | https://github.com/VaishnaviBhise05/SU-AIDS-TY-MP-2026-A-1006-trustops-llmops |

### Team Members

| Name | PRN | GitHub | Main Responsibility |
|---|---|---|---|
| Vaishnavi Nitin Bhise | 2124UDSF1006 | [@VaishnaviBhise05](https://github.com/VaishnaviBhise05) | LLM Application, FastAPI, Docker |
| Srushti Navnath Jamdar | 2124UDSF1030 | [@Srushti0300](https://github.com/Srushti0300) | Test Suite, Annotation, Judge Calibration |
| Pranjal Dhananjay Dhamane | 2124UDSF1035 | [@prajudhamane8010](https://github.com/prajudhamane8010) | Versioning, CI Gate, Canary and Rollback |

## 2. Problem Statement

Language model applications depend heavily on prompts to generate useful and accurate responses. When developers modify a prompt or model, they often release the changes without sufficient testing. Even a small change can silently introduce:

- Incorrect or irrelevant answers.
- Hallucinations and inconsistent responses.
- Increased response time and latency.
- Higher token usage and operational costs.
- Unexpected changes in response quality.

TrustOps AI aims to solve this with a free, local-first release pipeline that versions prompts, tests every change against a regression suite, evaluates response quality, and blocks potentially harmful releases before they reach users. It also measures how reliable the release gate itself is.

### Why Is This Problem Difficult?

- **Variable LLM outputs:** the same prompt can produce different responses across runs.
- **Exact matching limitations:** exact text matching is not enough to evaluate responses.
- **Judge reliability:** an LLM judge can be wrong and must be compared against human labels.
- **False decisions:** a gate may block harmless changes or allow harmful ones.
- **Quality vs cost:** a change may improve quality while increasing latency or token cost.

## 3. Requirements

### 3.1 Functional Requirements

1. **Prompt Versioning:** store every prompt change as an immutable, numbered version with metadata and a diff view.
2. **Regression Test Management:** maintain normal, edge, adversarial and past-failure test cases, with JSONL import and export.
3. **Repeated Test Execution:** run the suite multiple times and record responses, latency, tokens and cost.
4. **Response Evaluation:** property checks (`contains`, `not_contains`, `regex`, `max_length`, `valid_json`, `refusal_expected`) and an LLM judge that returns a validated score.
5. **Version Comparison:** compare candidate and live versions using paired bootstrap confidence intervals.
6. **Release Gate Modes:** No Gate, Exact Match, Average Score and Noise-Aware Gate.
7. **Safe Release Management:** canary release, promotion with a stored gate result, one-command rollback and append-only release history.
8. **Judge Calibration:** compare judge results with human labels using accuracy, Cohen's Kappa and a confusion matrix.
9. **Gate Reliability Experiment:** run induced bad and harmless edits and report catch rate and false-alarm rate per gate mode.
10. **Dashboard and CLI:** a web dashboard and command-line scripts.

### 3.2 Non-Functional Requirements

- Runs from a fresh GitHub clone using only the README instructions.
- Uses free and open-source tools.
- No secrets, private data or model weights in Git.
- Reproducible runs using fixed seeds and temperature 0 where possible.
- Failures, limitations and output variance are reported honestly.
- Lightweight enough to run on a laptop.

### 3.3 Non-Goals This Semester

Complete hallucination and safety suites, full production monitoring, multi-model support, cloud deployment and additional programming languages are future work.

## 4. Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Programming Language | [Python 3.10+](https://www.python.org/) | Core development |
| Backend API | [FastAPI](https://fastapi.tiangolo.com/) | API development |
| Database | [SQLite](https://www.sqlite.org/) | Prompt versions, test results and release history |
| Local Language Model | [Ollama](https://ollama.com/) | Running models locally |
| Testing | [pytest](https://docs.pytest.org/) | Automated testing |
| CI/CD | [GitHub Actions](https://docs.github.com/actions) | Continuous integration |
| Packaging | [Docker](https://docs.docker.com/) and Docker Compose | Application packaging |
| Frontend | HTML, CSS, JavaScript | Dashboard interface |
| Visualization | [Chart.js](https://www.chartjs.org/) | Charts and evaluation results |

## 5. Dataset

There is no ready-made dataset for this project, so the team creates and maintains it. Sources, licences, row counts and splits will be documented in `DATA_CARD.md`.

### 5.1 Dataset Components

| Component | Target Size | Description |
|---|---|---|
| Regression Test Suite | 150–300 cases | Test questions for a demo FAQ assistant |
| Human Labels | About 100 answers | Labelled acceptable or not by at least two team members |
| Bad Prompt Edits | 30+ | Deliberately harmful prompt changes |
| Harmless Prompt Edits | 30+ | Changes that should not cause significant quality loss |

### 5.2 Test Case Categories

- **Normal:** common user questions and expected responses.
- **Edge:** unusual or boundary-condition inputs.
- **Adversarial:** inputs designed to challenge the prompt.
- **Past-failure:** questions based on previously observed failures.

### 5.3 Data Preparation

- Test cases are written from a permitted source, such as public college FAQ pages, with credit.
- Each test case has relevant property checks.
- Human labels follow a written labelling guide, with at least two team members.
- Public dataset licences, if used, are checked and recorded.
- Dataset splits and row counts are documented.

## 6. How the Problem Is Solved

TrustOps AI follows a structured workflow to test prompt changes and manage releases safely.

### 6.1 System Workflow

```mermaid
flowchart TD
    A["Prompt change"] --> B["Version store"] --> C["Regression suite"] --> D["Repeated Ollama runs"]
    D --> E["Property checks + LLM judge"] --> F["Compare with live"] --> G{"CI gate"}
    H["Human labels"] -.->|calibrate| E
    G -->|PASS| I["Canary release"] --> J["Live"]
    G -->|BLOCK| K["Blocked"]
    G -->|INCONCLUSIVE| L["Review results"]
    J -->|if something breaks| M["Rollback"]
    classDef blue fill:#4A8FD6,stroke:#336699,color:#fff
    classDef teal fill:#2A9D8F,stroke:#1F7268,color:#fff
    classDef red fill:#D4567A,stroke:#9A3E59,color:#fff
    classDef green fill:#5BB45F,stroke:#428345,color:#fff
    classDef gold fill:#D9A421,stroke:#9D7718,color:#fff
    class A,C,D blue
    class B,F teal
    class E,G,K,M red
    class J green
    class H,I,L gold
```

### 6.2 Main Working Steps

1. **Versioning:** every prompt change becomes an immutable, numbered version with metadata, so releases can be reproduced and reversed.
2. **Testing:** each version runs on the regression suite multiple times, because outputs vary.
3. **Scoring:** responses are scored by property checks and an LLM judge. The judge's agreement with human labels is measured with accuracy and Cohen's Kappa.
4. **Comparison:** the candidate is compared with the live version using a paired bootstrap confidence interval, considering quality, latency and cost.
5. **Release Gate:** the noise-aware gate checks whether a quality drop is larger than run-to-run variation and the set threshold, and whether latency or cost rose meaningfully.
6. **Safe Release:** canary release, promotion after a stored PASS, and one-command rollback. A forced override is recorded with a reason.
7. **Gate Evaluation:** deliberately bad and harmless edits measure the gate's catch rate and false-alarm rate.

### 6.3 Release Gate Decision

```mermaid
flowchart LR
    A["Candidate vs live<br/>quality, latency, cost"] --> B{"Noise-aware gate"}
    B -->|conditions met| C["PASS"]
    B -->|unacceptable drop| D["BLOCK"]
    B -->|not enough evidence| E["INCONCLUSIVE"]
    style A fill:#4A8FD6,stroke:#336699,color:#fff
    style B fill:#D4567A,stroke:#9A3E59,color:#fff
    style C fill:#5BB45F,stroke:#428345,color:#fff
    style D fill:#D4567A,stroke:#9A3E59,color:#fff
    style E fill:#D9A421,stroke:#9D7718,color:#fff
```

| Decision | Meaning |
|---|---|
| PASS | Candidate satisfies the release conditions |
| BLOCK | Candidate shows unacceptable degradation |
| INCONCLUSIVE | Evidence is insufficient for a reliable decision |

### 6.4 Our Contribution

- A measured evaluation of release gate reliability using catch rate and false-alarm rate.
- A noise-aware gate decision based on repeated runs and confidence intervals.
- Joint consideration of quality, latency and cost in release decisions.
- A free, local-first setup that runs on a laptop.

We do not claim to be the first tool of this kind.

### 6.5 Baselines

1. A single well-written prompt without a gate.
2. No Gate: every change is released.
3. Exact-Match Gate.
4. Average-Score Gate without noise handling.

### 6.6 Metrics and Success Criterion

**Metrics:** gate catch rate, false-alarm rate, judge agreement with human labels (Cohen's Kappa), run-to-run variation, latency, token usage and cost, and rollback time.

**Success criterion:** to be agreed with the project guide. An example target is that the noise-aware gate catches clearly more harmful changes than the average-score gate with a low false-alarm rate, and the full demonstration works from a fresh clone.

## 7. Related Work and Existing Solutions

| Existing Tool | Relevant Capability | Link |
|---|---|---|
| Langfuse | Prompt management and prompt CI/CD | [Langfuse Prompt CI/CD](https://langfuse.com/resources/engineering/prompt-cicd) |
| Promptfoo | Prompt testing and CI/CD integration | [Promptfoo CI/CD](https://promptfoo.dev/docs/integrations/ci-cd/) |
| promptreg | Open-source Python package for prompt regression testing | [promptreg](https://pypi.org/project/promptreg/) |

**Our focus:** combining immutable versioning, repeated regression testing, noise-aware release decisions, judge calibration, catch-rate and false-alarm evaluation, and safe promotion and rollback.

## 8. Risks

| Risk | Possible Impact | Mitigation Plan |
|---|---|---|
| Small local model is a weak judge | Incorrect evaluations | Report judge agreement honestly and try a larger local model if possible |
| Noisy results with few test cases | Unreliable gate decisions | Repeated runs, confidence intervals and a larger suite |
| Human labelling workload | Delays in dataset preparation | Start early and use two raters on a subset |
| Scope growth | Complexity and delays | Keep the non-goals binding |

## 9. Reference Papers

1. L. Zheng, W.-L. Chiang, Y. Sheng, et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena," *NeurIPS 2023, Datasets and Benchmarks Track*. [arXiv](https://arxiv.org/abs/2306.05685) · [NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract.html)
   *Relevance:* limitations and biases of LLM judges, motivating calibration against human labels.
2. M. T. Ribeiro, T. Wu, C. Guestrin, S. Singh, "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList," *ACL 2020*, pp. 4902–4912. [arXiv](https://arxiv.org/abs/2005.04118) · [ACL Anthology](https://aclanthology.org/2020.acl-main.442/) · [DOI](https://doi.org/10.18653/v1/2020.acl-main.442) · [Code](https://github.com/marcotcr/checklist)
   *Relevance:* behavioural testing with test properties instead of only exact text matching.
3. B. Efron, "Bootstrap Methods: Another Look at the Jackknife," *Annals of Statistics*, 1979.
   *Relevance:* statistical foundation for bootstrap confidence intervals.
4. J. Cohen, "A Coefficient of Agreement for Nominal Scales," *Educational and Psychological Measurement*, 1960.
   *Relevance:* foundation for Cohen's Kappa.
5. D. Sculley et al., "Hidden Technical Debt in Machine Learning Systems," *NeurIPS 2015*.
   *Relevance:* motivates reliable testing and release management.

> References 1 and 2 were checked online. References 3 to 5 must be verified before final submission. The final report requires 12–20 references.

## 10. Handbook Compliance and Sources

This project follows the Mini Project Handbook 2026–27, AI & DS, Sanjivani University: problem MP-12.3, repository rules (Section 3.2) and the week-by-week plan (Section 2.2).

**Repository naming convention:** `SU-AIDS-TY-MP-2026-<DIV>-<TEAM>-<slug>`

### Team Development Guidelines

- Every member contributes through individual branches and pull requests.
- Maintain a weekly progress log at `docs/weekly_log.md`.
- Never commit secrets, private data or model weights.
- Declare the use of AI coding assistants in the report's tooling appendix.
- Every member must be able to explain the project code.
- Keep the repository organised and the README updated.

**TrustOps AI:** making LLM prompt releases more reliable and testable.
