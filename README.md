# SU-AIDS-TY-MP-2026-A-1006-trustops-llmops
## Project identity
- **Title:** Prompt Versioning, Regression Gating and Rollback for Language Model
  Applications in Continuous Delivery (TrustOps AI)
- **Handbook code:** MP-12.3 | **Level:** L2 now, L3 in final year
- **Domain:** 12, MLOps and LLMOps
- **Team:** [names, PRNs, GitHub usernames] | **Guide:** [name]
- **Division / team no.:** [DIV] / [TEAM]

## Problem statement
Teams change the prompt or model of an LLM application and ship it with little testing.
A change can silently cause wrong answers, hallucinations, slower replies or higher cost.
We build a free, local-first release pipeline that versions prompts, tests each change
against a regression suite, and blocks bad releases. We also measure how reliable the
release gate itself is.

## Dataset
There is no single ready-made dataset for this problem, so the dataset is built by the team:
- **Test suite (target 150-300 cases):** questions for a demo FAQ assistant, written by
  the team from a source we may legally use (for example our own college's public FAQ
  pages, with credit). Categories: normal, edge, adversarial, past-failure. Each case has
  property checks.
- **Human labels (about 100 answers):** labelled acceptable / not acceptable by at least
  two team members using a written labelling guide, to calibrate the LLM judge and measure
  inter-annotator agreement.
- **Induced edits (30+ bad, 30+ harmless):** prompt changes written by us and labelled
  before the gate is run, for the gate reliability experiment.
- Documented in `DATA_CARD.md`: source, licence, counts, protocol, agreement, known bias.
- If we seed cases from any public dataset, we check its licence in Week 3 and credit it.

## How the problem is solved (approach)
1. **Version** every prompt change as an immutable, numbered file with metadata.
2. **Test** each version on the regression suite, running every case several times because
   LLM output varies.
3. **Score** each response with property checks (not exact text) and an LLM judge, whose
   agreement with human labels is measured (accuracy, Cohen's kappa).
4. **Compare** candidate and live versions with a paired bootstrap confidence interval of
   the score change, plus latency and cost.
5. **Gate:** block only when the quality drop is larger than run-to-run noise and a
   threshold, or when latency or cost rise meaningfully; otherwise pass or report
   inconclusive.
6. **Release safely:** canary release, promotion with a stored gate result, and one-command
   rollback with an append-only history.
7. **Evaluate the gate:** run it on bad and harmless prompt edits and report catch rate and
   false-alarm rate against baseline gates.

## Related work and references
Existing tools (Langfuse, Promptfoo and small open-source packages) already cover parts of
prompt versioning, CI evaluation and rollback; we do not claim to be first.

1. L. Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena," NeurIPS 2023
   (Datasets and Benchmarks), arXiv:2306.05685.
2. M. T. Ribeiro, T. Wu, C. Guestrin, S. Singh, "Beyond Accuracy: Behavioral Testing of NLP
   Models with CheckList," ACL 2020, pp. 4902-4912, doi:10.18653/v1/2020.acl-main.442.
3. B. Efron, "Bootstrap Methods: Another Look at the Jackknife," Annals of Statistics, 1979.
4. J. Cohen, "A Coefficient of Agreement for Nominal Scales," Educational and Psychological
   Measurement, 1960.
5. D. Sculley et al., "Hidden Technical Debt in Machine Learning Systems," NeurIPS 2015.
