# TrustOps AI

## Prompt Versioning, Regression Gating and Rollback for Language Model Applications in Continuous Delivery

**Mini Project 2026–27 | TY B.Tech AI & DS | Sanjivani University**  
**Handbook Problem Code:** MP-12.3  
**Domain:** MLOps and LLMOps

---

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

**GitHub Repository:**  
`https://github.com/[username]/SU-AIDS-TY-MP-2026-[DIV]-[TEAM]-trustops-llmops`

### Team Members

| Name | PRN | GitHub | Main Responsibility |
|---|---|---|---|
| Vaishnavi Nitin Bhise | 2124UDSF1006 | [@VaishnaviBhise05](https://github.com/VaishnaviBhise05) | LLM Application, FastAPI, Docker |
| Srushti Navnath Jamdar | 2124UDSF1030 | [@Srushti0300](https://github.com/Srushti0300) | Test Suite, Annotation, Judge Calibration |
| Pranjal Dhananjay Dhamane | 2124UDSF1035 | [@prajudhamane8010](https://github.com/prajudhamane8010) | Versioning, CI Gate, Canary and Rollback |

---

## 2. Problem Statement

Language Model applications depend heavily on prompts to generate useful and accurate responses. When developers modify a prompt or model, they often release the changes without sufficient testing.

Even a small change can silently introduce problems such as:

- Incorrect or irrelevant answers.
- Hallucinations and inconsistent responses.
- Increased response time and latency.
- Higher token usage and operational costs.
- Unexpected changes in response quality.

**TrustOps AI** aims to solve this problem by developing a free, local-first release pipeline for Language Model applications.

The platform will version prompts, test every change against a regression test suite, evaluate response quality, and block potentially harmful releases before they reach users.

It will also measure how reliable the release gate itself is.

### Why Is This Problem Difficult?

1. **Variable LLM Outputs:** The same prompt can produce different responses across multiple runs.
2. **Exact Matching Limitations:** Exact text matching is not sufficient to evaluate language model responses.
3. **Judge Reliability:** An LLM judge can make incorrect evaluations and must be compared against human labels.
4. **False Decisions:** A release gate may block harmless changes or allow harmful changes.
5. **Quality vs Cost:** A prompt change may improve response quality while increasing latency or token costs.

---

## 3. Requirements

### 3.1 Functional Requirements

The system will provide the following functionalities:

1. **Prompt Versioning:** Store every prompt change as an immutable, numbered version with metadata and a diff view.

2. **Regression Test Management:** Maintain test cases covering normal, edge, adversarial, and past-failure scenarios, with JSONL import and export.

3. **Repeated Test Execution:** Run the regression suite against prompt versions multiple times and record responses, latency, tokens, and cost.

4. **Response Evaluation:** Evaluate responses using property checks such as:
   - `contains`
   - `not_contains`
   - `regex`
   - `max_length`
   - `valid_json`
   - `refusal_expected`

   An LLM judge will also evaluate responses and return a validated score.

5. **Version Comparison:** Compare candidate and live prompt versions using paired bootstrap confidence intervals.

6. **Release Gate Modes:** Provide four gate modes:
   - No Gate
   - Exact Match
   - Average Score
   - Noise-Aware Gate

7. **Safe Release Management:** Support canary release, promotion with a stored gate result, one-command rollback, and append-only release history.

8. **Judge Calibration:** Compare LLM judge results against human labels using accuracy, Cohen's Kappa, and a confusion matrix.

9. **Gate Reliability Experiment:** Run deliberately induced bad and harmless prompt edits and report catch rate and false-alarm rate for each gate mode.

10. **Dashboard and CLI:** Provide a web dashboard and command-line scripts to manage and monitor the testing and release process.

### 3.2 Non-Functional Requirements

- The project must run from a fresh GitHub clone using only the README instructions.
- Use free and open-source tools.
- No secrets, private data, or model weights should be stored in Git.
- Support reproducible runs using fixed seeds and temperature 0 wherever possible.
- Report failures, limitations, and output variance honestly.
- Keep the application lightweight and suitable for local laptop execution.

### 3.3 Non-Goals This Semester

The following features are outside the current project scope and may be considered future work:

- Complete hallucination and safety testing suites.
- Full production monitoring.
- Multi-model support.
- Cloud deployment.
- Support for additional programming languages.

---

## 4. Tech Stack

The project will use the following technologies:

| Layer | Technology | Purpose |
|---|---|---|
| Programming Language | [Python 3.10+](https://www.python.org/) | Core development |
| Backend API | [FastAPI](https://fastapi.tiangolo.com/) | API development |
| Database | [SQLite](https://www.sqlite.org/) | Prompt versions, test results, and release history |
| Local Language Model | [Ollama](https://ollama.com/) | Running language models locally |
| Testing Framework | [pytest](https://docs.pytest.org/) | Automated testing |
| CI/CD | [GitHub Actions](https://docs.github.com/actions) | Continuous integration |
| Packaging | [Docker](https://docs.docker.com/) and Docker Compose | Application packaging |
| Frontend | HTML, CSS, JavaScript | Dashboard interface |
| Data Visualization | [Chart.js](https://www.chartjs.org/) | Charts and evaluation results |

---

## 5. Dataset

There is no ready-made dataset specifically designed for this project. Therefore, the dataset will be created and maintained by the team.

All dataset details, including sources, licences, row counts, and splits, will be documented in `DATA_CARD.md`.

### 5.1 Dataset Components

| Component | Target Size | Description |
|---|---:|---|
| Regression Test Suite | 150–300 cases | Test questions for a demo FAQ assistant |
| Human Labels | About 100 answers | Answers labelled acceptable or not acceptable by at least two team members |
| Bad Prompt Edits | 30+ | Deliberately introduced harmful prompt changes |
| Harmless Prompt Edits | 30+ | Prompt changes that should not cause significant quality degradation |

### 5.2 Test Case Categories

The regression test suite will include:

- **Normal Cases:** Common user questions and expected responses.
- **Edge Cases:** Unusual or boundary-condition inputs.
- **Adversarial Cases:** Inputs designed to challenge the prompt.
- **Past-Failure Cases:** Questions based on previously observed failures.

### 5.3 Data Preparation

- Test cases will be written using a permitted source, such as publicly available college FAQ pages, with proper credit.
- Each test case will contain relevant property checks.
- Human labels will be created using a written labelling guide.
- At least two team members will participate in labelling.
- Public dataset licences, if applicable, will be checked and recorded.
- Dataset splits and row counts will be documented.

---

## 6. How the Problem Is Solved

TrustOps AI follows a structured workflow to test prompt changes and manage releases safely.

### 6.1 System Workflow

```mermaid
flowchart TD
    A["Prompt Modification"] --> B["Create New Prompt Version"]
    B --> C["Run Regression Test Suite"]
    C --> D["Evaluate Responses"]
    D --> E["Compare Candidate vs Live"]
    E --> F["Release Gate Decision"]

    F -->|PASS| G["Canary Release"]
    F -->|BLOCK| H["Block Release"]
    F -->|INCONCLUSIVE| I["Further Testing Required"]

    G --> J["Promote Release"]
    J --> K["Monitor Release Results"]

    K -->|Failure| L["Rollback"]
    K -->|Successful| M["Release History"]

    H --> N["Review Prompt Changes"]
    I --> C
    L --> M

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style F fill:#fef3c7,stroke:#d97706,color:#111827
    style G fill:#dcfce7,stroke:#16a34a,color:#111827
    style H fill:#fee2e2,stroke:#dc2626,color:#111827
    style I fill:#f3e8ff,stroke:#9333ea,color:#111827
    style L fill:#fee2e2,stroke:#dc2626,color:#111827
```

### 6.2 Main Working Steps

**1. Versioning**

Every prompt change becomes an immutable, numbered version with metadata. This makes it possible to reproduce previous releases and return to an earlier version.

**2. Testing**

Each prompt version is executed against the regression test suite multiple times because LLM outputs can vary between runs.

**3. Scoring**

Responses are evaluated using property checks and an LLM judge. The judge's agreement with human labels is measured using accuracy and Cohen's Kappa.

**4. Comparison**

The candidate prompt version is compared with the live version using a paired bootstrap confidence interval. Changes in response quality, latency, and cost are also considered.

**5. Release Gate**

The noise-aware gate identifies whether a quality drop is larger than normal run-to-run variation and the defined threshold. Meaningful increases in latency or cost are also considered.

The gate produces one of three decisions:

| Decision | Meaning |
|---|---|
| PASS | Candidate version satisfies the release conditions |
| BLOCK | Candidate version shows unacceptable degradation |
| INCONCLUSIVE | Available evidence is insufficient for a reliable decision |

**6. Safe Release**

The system supports canary release, promotion after a stored PASS result, and one-command rollback. A forced override must be recorded with a reason.

**7. Gate Evaluation**

The system tests deliberately bad and harmless prompt edits to measure the gate's catch rate and false-alarm rate.

### 6.3 Release Gate Decision

```mermaid
flowchart TD
    A["Candidate Prompt"] --> B["Repeated Test Runs"]
    B --> C["Calculate Quality, Latency and Cost"]
    C --> D["Compare with Live Version"]
    D --> E{"Evidence Sufficient?"}

    E -->|No| F["INCONCLUSIVE"]
    E -->|Yes| G{"Significant Degradation?"}

    G -->|Yes| H["BLOCK"]
    G -->|No| I["PASS"]

    style F fill:#f3e8ff,stroke:#9333ea,color:#111827
    style H fill:#fee2e2,stroke:#dc2626,color:#111827
    style I fill:#dcfce7,stroke:#16a34a,color:#111827
```

### 6.4 Our Contribution

The project focuses on four main contributions:

- A measured evaluation of release gate reliability using catch rate and false-alarm rate.
- A noise-aware gate decision based on repeated runs and confidence intervals.
- Joint consideration of response quality, latency, and cost in release decisions.
- A free, local-first setup that can run on a laptop.

**We do not claim to be the first tool of this kind.**

### 6.5 Baselines

The proposed approach will be compared against:

1. A single well-written prompt without a gate.
2. No Gate — every prompt change is released.
3. Exact-Match Gate.
4. Average-Score Gate without noise handling.

### 6.6 Metrics and Success Criterion

**Evaluation Metrics**

- Gate Catch Rate.
- Gate False-Alarm Rate.
- Judge agreement with human labels (Cohen's Kappa).
- Run-to-run output variation.
- Response latency.
- Token usage and cost.
- Rollback time.

**Success Criterion**

The success criterion will be agreed upon with the project guide.

An example target is that the noise-aware gate catches clearly more harmful prompt changes than the average-score gate while maintaining a low false-alarm rate, and that the complete demonstration works from a fresh GitHub clone.

---

## 7. Related Work and Existing Solutions

Several existing tools already provide some capabilities related to prompt testing, evaluation, and monitoring.

Our project will study and compare these tools to identify the specific contribution of TrustOps AI.

| Existing Tool | Relevant Capability | Link |
|---|---|---|
| Langfuse | Prompt management and prompt CI/CD workflows | [Langfuse Prompt CI/CD](https://langfuse.com/resources/engineering/prompt-cicd) |
| Promptfoo | Prompt testing and CI/CD integration | [Promptfoo CI/CD](https://promptfoo.dev/docs/integrations/ci-cd/) |
| promptreg | Open-source Python package for prompt regression testing | [promptreg](https://pypi.org/project/promptreg/) |

### Our Project's Focus

TrustOps AI focuses on combining:

- Immutable prompt versioning.
- Repeated regression testing.
- Noise-aware release decisions.
- Judge calibration against human labels.
- Catch-rate and false-alarm evaluation.
- Safe promotion and rollback.

---

## 8. Risks

| Risk | Possible Impact | Mitigation Plan |
|---|---|---|
| Small local model is a weak judge | Incorrect response evaluations | Report judge agreement honestly and try a larger local model if possible |
| Noisy results with few test cases | Unreliable gate decisions | Use repeated runs, confidence intervals, and a larger test suite |
| Human labelling workload | Delays in dataset preparation | Start labelling early and use two raters on a subset |
| Scope growth | Project complexity and delays | Keep the defined non-goals binding |

---

## 9. Reference Papers

The following papers provide the research foundation for the project.

**1. Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena**

L. Zheng, W.-L. Chiang, Y. Sheng, et al., NeurIPS 2023, Datasets and Benchmarks Track.

- Paper: https://arxiv.org/abs/2306.05685
- NeurIPS: https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract.html

**Relevance:** Explains limitations and biases of LLM-based judges, motivating the calibration of our judge against human labels.

**2. Beyond Accuracy: Behavioral Testing of NLP Models with CheckList**

M. T. Ribeiro, T. Wu, C. Guestrin, S. Singh, ACL 2020, pp. 4902–4912.

- Paper: https://arxiv.org/abs/2005.04118
- ACL Anthology: https://aclanthology.org/2020.acl-main.442/
- DOI: https://doi.org/10.18653/v1/2020.acl-main.442
- Code: https://github.com/marcotcr/checklist

**Relevance:** Supports behavioural testing of language models using test properties instead of relying only on exact text matching.

**3. Bootstrap Methods: Another Look at the Jackknife**

B. Efron, Annals of Statistics, 1979.

**Relevance:** Provides the statistical foundation for bootstrap confidence intervals.

**4. A Coefficient of Agreement for Nominal Scales**

J. Cohen, Educational and Psychological Measurement, 1960.

**Relevance:** Provides the foundation for Cohen's Kappa, used to measure agreement between human annotators and the LLM judge.

**5. Hidden Technical Debt in Machine Learning Systems**

D. Sculley et al., NeurIPS 2015.

**Relevance:** Explains technical debt in machine learning systems and motivates reliable testing and release management.

**Reference Note:** References 1 and 2 were checked online. References 3 to 5 must be verified before final submission. The final project report requires 12–20 references. Additional references should be added as the team reads and verifies more papers.

---

## 10. Handbook Compliance and Sources

This project follows the **Mini Project Handbook 2026–27, AI & DS, Sanjivani University**, specifically:

- Problem MP-12.3.
- Repository rules (Section 3.2).
- Week-by-week project plan (Section 2.2).

### Repository Naming Convention

```text
SU-AIDS-TY-MP-2026-<DIV>-<TEAM>-<slug>
```

### Team Development Guidelines

- Every team member must contribute through individual branches and pull requests.
- Maintain a weekly progress log at `docs/weekly_log.md`.
- Never commit secrets, private data, or model weights to GitHub.
- Declare the use of AI coding assistants in the report's tooling appendix.
- Every team member must understand and be able to explain the project code.
- Keep the repository organised and the README updated as development progresses.

---

**TrustOps AI — Making LLM Prompt Releases More Reliable, Testable, and Reversible.**
