# PurpleLoop | Project + Research Documentation

*Working research proposal • 21 November 2026*

# Part 2 — Research Proposal

## PurpleLoop: Autonomous, Verification-Driven Detection Engineering

## 1. Title of the Research

PurpleLoop: Autonomous, Verification-Driven Detection Engineering — A Local, Evidence-Linked Framework for Retrieval-Grounded Sigma Synthesis, Offline Replay, Bounded Repair, Robustness Testing, and Alert-Budgeted Rule Selection.

## 2. Introduction

Cyber threat intelligence (CTI) reports and behavior descriptions often communicate adversary activity in narrative form. Operational detection, however, requires precise rules that match the event fields, types, and telemetry actually available in a given environment. Sigma provides a portable format for describing detection logic, but portability of syntax does not ensure that a rule is observable, executable, or suitably selective in a particular endpoint dataset.

Recent research explores LLM-based rule generation, structured intermediate representations, feedback-driven synthesis, and end-to-end CTI-to-detection workflows [1–6]. These directions make it important to evaluate generated rules using recorded telemetry and benign exposure rather than textual similarity alone. PurpleLoop proposes a local Windows-centered workflow in which an LLM proposes candidate Sigma rules, but deterministic profiling and offline replay supply the verification evidence.

The project links each candidate to its source scenario, captured EVTX, field profile, validation output, revision history, and final portfolio decision. It also evaluates robustness on reviewed held-out behavior-preserving variations and measures operational cost through unique benign alerts per 1,000 host-hours.

## 3. Problem Statement

The central problem is that an AI-generated detection rule may be syntactically valid yet operationally unsupported: its predicates may depend on fields that are not present, the rule may miss the recorded target behavior, or it may trigger on benign activity. Existing approaches to rule generation and feedback provide useful foundations, but PurpleLoop will investigate whether field-profile grounding, replay-driven bounded repair, explicit variation testing, and portfolio optimization can improve the measured trade-off between detection coverage and benign alert burden in a reproducible local Windows telemetry setting.

## 4. Research Objectives

- Create immutable, run-linked evidence records from researcher-authored scenario briefs to event references and rule hashes.
- Profile observed Windows telemetry fields, including field type, presence, and non-null rate.
- Generate retrieval-grounded Sigma candidates with evidence references and explicit abstention when telemetry support is insufficient.
- Validate candidates through syntax parsing, field/type checks, and offline replay against recorded event data.
- Compare no-repair, judge-only, and replay-feedback repair with a bounded revision budget.
- Measure robustness on independently reviewed, held-out behavior-preserving recorded variations.
- Select a rule portfolio that maximizes verified ATT&CK coverage under a fixed benign-alert budget and rule-count limit.
- Implement the pipeline locally with reproducible manifests, hashes, versions, and analyst review.
- Compare human-authored reference rules, direct one-shot LLM candidates, full PurpleLoop, component ablations, and model/resource costs.

## 5. Proposed Methodology

### Research design

The study uses a controlled, paired experimental design. The core campaign targets 8–15 Windows ATT&CK techniques/sub-techniques, with 3–5 independent captures per technique where feasible. A five-case MVP is used to validate the complete engineering path before corpus expansion. A 30–60 technique campaign is a stretch target only if independent data and reviewer capacity support it.

### Data collection and ground truth

Researchers will author and version scenario briefs before capture. Authorized lab activity will be recorded as raw EVTX with source, timestamps, host pseudonym, collector configuration, capture hash, run ID, and expected behavior evidence. A reviewer will verify expected event IDs against the operator diary and raw telemetry; disagreement and resolution will be documented. The benign corpus will include routine user activity, administration, software installation/maintenance, and normal lab workload.

Development, validation, and locked final test splits will be separated by capture, session, or host-day. Duplicates and sibling variants from the same source will not cross splits. RAG excludes evaluation baseline rules and near duplicates; test labels are withheld from generation and tuning. Technique observability and model abstention will both be reported.

### System workflow

The workflow comprises case selection, run management, authorized recording import, EVTX collection, field profiling, retrieval, local LLM synthesis, rule validation and replay, bounded repair, variation hardening, portfolio optimization, dashboard/export, and audit/drift tracking. System architecture is detailed in Part 3.

### Experimental arms and ablations

- **A** — Analyst-authored reference Sigma rules created from the same brief and development access.
- **B** — Direct one-shot LLM-generated rules without the complete PurpleLoop pipeline.
- **C** — Full PurpleLoop using field profiles, retrieval, validation, replay feedback, and the selected workflow.
- **Repair comparison:** same initial candidate evaluated as no repair, judge-only, and replay-feedback repair; maximum two revisions for each repair arm.
- **Ablations:** remove RAG, repair, hardening, and optimizer individually. Hold the candidate pool constant when comparing portfolio-selection algorithms.

### Metrics and analysis

| Metric | Definition / reporting rule |
|--------|-----------------------------|
| Validity | Compatible rules divided by all candidate rules. |
| Run recall | Eligible positive runs in which expected behavior is detected divided by eligible positive runs; also show all enrolled run outcomes. |
| Benign alert burden | Unique benign alerts per 1,000 host-hours, together with the raw alert count and observed host-hours. |
| Robustness | Detected valid held-out behavior-preserving variations divided by all valid held-out variations. |
| Verified coverage | Number/weight of techniques supported by lab-observed behavior and a rule that passes the evaluation protocol; lab-observed behavior and ATT&CK mapping are separate fields. |
| Resources | Latency/runtime, model/token usage, peak memory, failure rate, repair count, and solver status. |

Precision and event-level false-positive rate will be reported only when labels and denominators are well-defined. Results will show per-technique numerators and denominators, paired differences, and uncertainty. If the number of independent units permits, run- or host-day-clustered bootstrap intervals will be used. For small samples, counts and uncertainty will be emphasized; zero observed alerts will not be interpreted as zero future risk.

### Portfolio optimization

For each rule, define its validation-verified technique coverage and unique benign event set. A binary selection variable chooses rules; coverage variables represent covered techniques; benign-alert variables represent unique alerting events. The objective maximizes weighted verified technique coverage subject to a false-alert cost budget ε and a maximum rule count *k*. Compare naive ranking, greedy selection, and an exact solver on a reduced candidate pool. Freeze validation-selected portfolios before the locked test.

## 6. Tools and Technologies

The planned core stack is Windows Sysmon and Event Logs (EVTX), MITRE ATT&CK, Sigma, Python, Ollama with local 1B–8B model configurations, pySigma, Hayabusa, and Chainsaw on a supported subset. SQLite stores cases, runs, artifacts, rule versions, evaluations, alerts, portfolios, and reviews. DuckDB/Parquet supports event analytics. FastAPI and CLI endpoints expose common validation logic, while Streamlit presents evidence, metrics, and review/export functions. Optional PostgreSQL, Elastic, Splunk, and Wazuh adapters are versioned extensions, not prerequisites for the MVP.

## 7. Expected Outcomes

- A reproducible local pipeline from case manifest to evidence-linked rule portfolio and evaluation report.
- An independently labeled Windows EVTX corpus, benign exposure corpus, capture manifests, and leakage-controlled data splits, subject to license and privacy permissions.
- Versioned Sigma rules with retrieval lineage, parser/replay outcomes, bounded revisions, and abstention reasons.
- Comparative results for field grounding, repair strategy, robustness hardening, portfolio selection, and local model/resource trade-offs.
- A dashboard, analyst-reviewed export examples, thesis, demonstration, reproducibility instructions, and a paper manuscript draft.

## 8. Limitations

- The core campaign is Windows-centered and limited to the selected techniques and available telemetry; it does not establish broad cross-platform effectiveness.
- The study depends on lab permissions, independent captures, benign host-hours, label quality, and reviewer availability.
- Small or correlated samples may limit statistical power and external validity.
- Detection performance on benign simulations must not be described as real-world intrusion detection rate.
- Local model quality, latency, and memory vary by model, quantization, and hardware; requirements must be measured rather than assumed.
- Cross-runner behavior may differ; supported subsets and compatibility must be reported.
- Results and publication outcomes are unknown until the experiments are completed and reviewed.

## 9. References

[1] Wang, H., Xu, M., Guo, Y., Han, W., Lim, H. W., & Dong, J. S. (2026). RulePilot: An LLM-Powered Agent for Security Rule Generation. ICSE 2026 Research Track. https://conf.researchr.org/details/icse-2026/icse-2026-research-track/207/RulePilot-An-LLM-Powered-Agent-for-Security-Rule-Generation

[2] Wen, A., Shieh, K., Jiang, J., Zhang, A., Alkhudair, R., Alomair, B., & Wagner, D. (2026). FoRGe: Feedback-Oriented Rule Generation for Security Log Detection. Information Security Conference 2026. https://people.eecs.berkeley.edu/~daw/papers/forge-isc26.pdf

[3] Ghaffarzadegan, S., Nour, B., Pourzandi, M., Debbabi, M., & Assi, C. (2026). From Threat Intelligence to Detection: Knowledge-Driven Enrichment and Template-Based Rule Grounding for Automated Sigma Rule Generation. arXiv:2608.19011. https://arxiv.org/abs/2608.19011

[4] Chakraborty, A., Ho, S., Cook, A., & Meléndez, M. (2026). CTI-REALM: Benchmark to Evaluate Agent Performance on Security Detection Rule Generation Capabilities. arXiv:2603.13517. https://arxiv.org/abs/2603.13517

[5] Cai, Y., Qiu, J., Li, Q., Cheng, D., & Chen, L. (2026). From Texts to Rules: Generating Sigma Rules with Large Language Models from Cyber Threat Reports. 35th USENIX Security Symposium, 2365–2384. https://www.usenix.org/conference/usenixsecurity26/presentation/cai

[6] Bertiger, A., Filar, B., Luthra, A., Meschiari, S., Mitchell, A., Scholten, S., & Sharath, V. (2025). Evaluating LLM Generated Detection Rules in Cybersecurity. Proceedings of Machine Learning Research, 299, 222–238. https://proceedings.mlr.press/v299/bertiger25a.html

[7] Schwartz, Y., Ben-Shimol, L., Mimran, D., Elovici, Y., & Shabtai, A. (2025). LLMCloudHunter: Harnessing LLMs for Automated Extraction of Detection Rules from Cloud-Based CTI. WWW 2025, 1922–1941. https://doi.org/10.1145/3696410.3714798

[8] Uetz, R., Herzog, M., Hackländer, L., Schwarz, S., & Henze, M. (2024). You Cannot Escape Me: Detecting Evasions of SIEM Rules in Enterprise Networks. 33rd USENIX Security Symposium, 5179–5196. https://www.usenix.org/conference/usenixsecurity24/presentation/uetz
