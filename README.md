# TrustOps AI: Project Document

**Prompt Versioning, Regression Gating and Rollback for Language Model Applications in Continuous Delivery**

Mini Project 2026–27 | TY B.Tech AI & DS | Sanjivani University | Handbook problem code **MP-12.3**

## 1. Project identity

| Item | Details |
|---|---|
| Project title | Prompt Versioning, Regression Gating and Rollback for Language Model Applications in Continuous Delivery |
| Short name | TrustOps AI |
| Handbook code | MP-12.3 (LLMOps: Prompt Versioning, Regression Testing and Rollback) |
| Domain | Domain 12: MLOps and LLMOps |
| Related roles (per handbook) | MLOps / Platform Engineer, Forward Deployed Engineer |
| Level | L2 this semester; extended towards L3 (deployed and monitored) in final year |
| Programme | TY B.Tech AI & DS, Sanjivani University |
| Division / Team number | [A] / [TEAM] |
| Guide |Satyanarayana Jitendra |
| GitHub repository | https://github.com/[username]/SU-AIDS-TY-MP-2026-[DIV]-[TEAM]-trustops-llmops |

### Team members

| Name | PRN | GitHub username | Main responsibility |
|---|---|---|---|
| Vaishnavi Nitin Bhise | 2124UDSF1006 | https://github.com/VaishnaviBhise05 | LLM application, FastAPI, Docker |
| Srushti Navnath Jamdar | 2124UDSF1030 | https://github.com/Srushti0300 | Test suite, annotation, judge calibration |
| Pranjal Dhananjay Dhamane | 2124UDSF1035 | https://github.com/prajudhamane8010 | Versioning, CI gate, canary and rollback |

## 2. Problem statement

Teams change the prompt or model of an LLM application and often ship it with little testing. A change can silently cause wrong answers, hallucinations, slower replies or higher cost. We build a free, local-first release pipeline for LLM applications that versions prompts, tests each change against a regression suite, and blocks bad releases before users see them. We also measure how reliable the release gate itself is.

### Why the problem is hard

- LLM output varies between runs, so a single test run can mislead.
- Exact text matching does not work; quality must be judged by properties and by a judge.
- An LLM judge can be wrong, so it must be checked against human labels.
- A gate that fires on harmless changes gets switched off; a gate that misses real breaks gives false safety.
- A change can improve quality but increase latency or cost.

## 3. Requirements

### Functional requirements

1. Store every prompt change as an immutable, numbered version with metadata and a diff view.
2. Manage a regression test suite (normal, edge, adversarial and past-failure cases) with JSONL import and export.
3. Run the suite against a prompt version with repeated runs, recording response, latency, tokens and cost.
4. Score responses with property checks (contains, not_contains, regex, max_length, valid_json, refusal_expected) and an LLM judge that returns a validated score.
5. Compare a candidate version with the live version using a paired bootstrap confidence interval.
6. Provide four gate modes: no gate, exact match, average score, and a noise-aware gate.
7. Support canary release, promotion with a stored gate result, one-command rollback and an append-only release history.
8. Calibrate the judge against human labels (accuracy, Cohen's kappa, confusion matrix).
9. Run an induced-regression experiment and report catch rate and false-alarm rate per gate mode.
10. Provide a web dashboard and command-line scripts.

### Non-functional requirements

- Runs from a fresh clone using only the README steps.
- Free and open-source tools only; no secrets, data or model weights in git.
- Reproducible runs (fixed seed, temperature 0 where possible).
- Honest reporting: no invented numbers; failures and variance are reported.

### Non-goals this semester

Hallucination and safety suites, full production monitoring, multi-model support, cloud deployment and additional languages. These are future work.

## 4. Tech stack

| Layer | Tool | Link |
|---|---|---|
| Language | Python 3.10+ | https://www.python.org |
| Backend API | FastAPI | https://fastapi.tiangolo.com |
| Storage | SQLite | https://www.sqlite.org |
| Local language model | Ollama | https://ollama.com |
| Tests | pytest | https://docs.pytest.org |
| CI | GitHub Actions | https://docs.github.com/actions |
| Packaging | Docker and docker-compose | https://docs.docker.com |
| Frontend | HTML, CSS, JavaScript, Chart.js | https://www.chartjs.org |

## 5. Dataset

There is no ready-made dataset for this problem, so the dataset is built by the team and documented in `DATA_CARD.md`.

| Part | Size (target) | How it is made |
|---|---|---|
| Regression test suite | 150–300 cases | Questions for a demo FAQ assistant, written by the team from a source we are allowed to use (for example our college's public FAQ pages, credited). Categories: normal, edge, adversarial, past-failure. Each case has property checks. |
| Human labels | about 100 answers | Labelled acceptable or not acceptable by at least two team members using a written labelling guide. Used to calibrate the judge and to measure inter-annotator agreement. |
| Induced prompt edits | 30+ bad and 30+ harmless | Written by the team and labelled before the gate is run, for the gate reliability experiment. |

If any case is seeded from a public dataset, its licence is checked in Week 3 and recorded in the data card. The handbook requires row counts, licence and splits to be recorded.

## 6. How the problem is solved

1. **Version:** every prompt change becomes an immutable, numbered file with metadata, so any release can be reproduced and reversed.
2. **Test:** each version is run on the regression suite several times, because LLM output varies.
3. **Score:** each response is scored by property checks and by an LLM judge. The judge's agreement with human labels is measured with accuracy and Cohen's kappa.
4. **Compare:** the candidate and live versions are compared with a paired bootstrap confidence interval of the score change, plus latency and cost changes.
5. **Gate:** the noise-aware gate blocks only when the quality drop is larger than run-to-run noise and a set threshold, or when latency or cost rise meaningfully. It returns PASS, BLOCK or INCONCLUSIVE with plain-language reasons.
6. **Release safely:** canary release, promotion that requires a stored PASS result (or a recorded forced override with a reason), and one-command rollback.
7. **Evaluate the gate itself:** run the gate on deliberately bad and harmless edits and report catch rate and false-alarm rate against baseline gates.

### Our contribution (what we add to existing tools)

- A measured evaluation of the gate's own reliability (catch rate and false-alarm rate).
- A noise-aware gate decision using repeated runs and a confidence interval.
- Quality, latency and cost considered together in one release decision.
- A free, local-first setup that runs on a laptop.

We do not claim to be the first tool of this kind.

### Baselines

1. A single well-written prompt with no gate (the handbook's required baseline for LLM applications).
2. No gate: ship every change.
3. Exact-match gate.
4. Average-score gate without noise handling.

### Metrics and success criterion

- **Metrics:** gate catch rate, gate false-alarm rate, judge agreement with humans (Cohen's kappa), run-to-run noise, latency, token cost and rollback time.
- **Success criterion:** [to be agreed with the guide; for example, the noise-aware gate catches clearly more bad edits than the average-score gate at a low false-alarm rate, and the demonstration works from a fresh clone.]

## 7. Related work and existing solutions

Existing tools already cover parts of this problem. Our report will compare against them in a table.

- Langfuse, prompt CI/CD guide: https://langfuse.com/resources/engineering/prompt-cicd
- Promptfoo, CI/CD integration: https://promptfoo.dev/docs/integrations/ci-cd/
- promptreg (open-source Python package): https://pypi.org/project/promptreg/

## 8. Risks

| Risk | Plan |
|---|---|
| A small local model is a weak judge | Report judge agreement honestly; try a larger local model if possible |
| Noisy results with few test cases | Repeated runs, confidence intervals, a larger suite |
| Labelling workload | Start labelling early; two raters on a subset |
| Scope growth | Non-goals in the synopsis are binding |

## 9. Reference papers

1. L. Zheng, W.-L. Chiang, Y. Sheng, et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena," *NeurIPS 2023, Datasets and Benchmarks Track*. arXiv:2306.05685. Links: https://arxiv.org/abs/2306.05685 and https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract.html
   *Used for:* the limits of LLM judges (position, verbosity and self-enhancement bias), which is why the judge is calibrated against human labels.
2. M. T. Ribeiro, T. Wu, C. Guestrin, S. Singh, "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList," *ACL 2020*, pp. 4902–4912. Links: https://arxiv.org/abs/2005.04118 , https://aclanthology.org/2020.acl-main.442/ , DOI https://doi.org/10.18653/v1/2020.acl-main.442 , code https://github.com/marcotcr/checklist
   *Used for:* black-box behavioural testing; supports property-based test cases instead of exact text matching.
3. B. Efron, "Bootstrap Methods: Another Look at the Jackknife," *Annals of Statistics*, 1979. *Used for:* the bootstrap confidence interval. (Verify the link on Google Scholar before submission.)
4. J. Cohen, "A Coefficient of Agreement for Nominal Scales," *Educational and Psychological Measurement*, 1960. *Used for:* Cohen's kappa. (Verify the link on Google Scholar before submission.)
5. D. Sculley et al., "Hidden Technical Debt in Machine Learning Systems," *NeurIPS 2015*. *Used for:* the MLOps motivation. (Verify the link on Google Scholar before submission.)

References 1 and 2 were checked online. References 3 to 5 are classic references that must be verified before submission. The final report needs 12 to 20 references, so add more as you read them, and only cite papers you have opened.

## 10. Handbook compliance and sources

- Mini Project Handbook 2026–27, AI & DS, Sanjivani University (provided by the guide): problem MP-12.3, repository rules (Section 3.2), week-by-week plan (Section 2.2).
- Repository name format: `SU-AIDS-TY-MP-2026-<DIV>-<TEAM>-<slug>`.
- Every member commits using branches and pull requests; no secrets, data or model weights in git; weekly log kept in `docs/weekly_log.md`.
- Use of AI coding assistants is declared in the report's tooling appendix, and every member can explain all code line by line.
