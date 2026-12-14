# Mini Literature Review: LLM-Based SOC Alert Classification and Multi-Agent Reliability

**Research Area:** Cybersecurity | Security Operations Center (SOC) | Large Language Models  
**Research Type:** Secondary Research  
**Main Papers Reviewed:** 5 (2 Core Papers + 3 Supporting Papers)  
**Additional Related Works:** 4  
**Status:** Initial Mini Literature Review  
**Primary Research:** Not conducted

---

## 1. Overview

This mini literature review explores the reliability of Large Language Model (LLM)-based multi-agent systems used for Security Operations Center (SOC) alert classification and investigation.

The central research focus is reducing False Positives (FP) and False Negatives (FN) in LLM-based SOC alert triage.

The review examines how collaborative agents analyse alerts, retrieve security evidence, and produce final classification decisions. Particular attention is given to the reliability of these systems when a required evidence-acquisition stage cannot provide the information needed for an investigation.

The review explores whether the remaining agents and suitable recovery mechanisms can maintain reliable alert classification when an evidence-acquisition dependency becomes unavailable.

Five main research papers are reviewed, followed by additional related work on multi-agent fault tolerance and LLM-agent reliability.

A potential research gap and a possible direction for future research are identified.

## 2. Research Objectives

- Understand how LLMs are used in SOC alert classification and investigation.
- Examine False Positive and False Negative classification challenges.
- Understand multi-agent architectures used in SOC investigations.
- Analyse how specialised agents collaborate to collect and verify security evidence.
- Examine how agent or evidence-source failures may affect classification reliability.
- Identify potential recovery approaches that could help maintain reliable SOC alert decisions.

## 3. Search Method

An initial exploratory literature search was conducted using the following research platforms and repositories:

- SpringerLink
- ScienceDirect
- IEEE Xplore
- arXiv
- OpenReview
- University research repositories

**Search terms included:**

- LLM-based SOC alert triage
- False Positive and False Negative detection in SOC
- Multi-agent LLM architecture in cybersecurity
- Collaborative LLM agents for alert investigation
- Multi-agent system reliability
- Agent failure and recovery
- Tool and data-source failure in LLM agents
- Fault tolerance in multi-agent workflows
- Evidence acquisition and verification in SOC systems

**Paper selection:**

Five main papers were selected based on their relevance to LLM-based SOC alert classification, investigation, evidence collection, and multi-agent reliability.

Two papers were selected as core papers because they directly examine SOC alert classification and prioritisation.

Three supporting papers were selected to provide additional context on evidence-based investigation and multi-agent architectures.

This is an initial exploratory mini literature review, not a systematic literature review.

---

## 4. Research Papers Reviewed

### A. Core Research Papers

These papers directly investigate LLM-based SOC alert classification and prioritisation.

### Paper 1: Let the Alerts Speak: LLM-Based IDS Alert Interpretation for SOC Triage

**Authors:** Alina Schärmer, Max Landauer, Florian Skopik, Markus Wurzenberger, and Marco Squarcina.

**Year:** 2026  
**Publication:** ARES 2026 International Workshops.

**Paper:** [Read Research Paper](https://link.springer.com/chapter/10.1007/978-3-032-35579-9_19)

**Objective:**

To investigate how LLMs can interpret IDS alerts, distinguish attack-related alerts from false positives, and assist SOC analysts during alert triage.

**Methodology:**

- Evaluated ChatGPT 4o and Gemini 2.5 Flash Lite.
- Compared zero-shot, one-shot, and two-shot prompting.
- Examined additional system logs, configuration information, and contextual descriptions.
- Evaluated MITRE ATT&CK technique identification.
- Used API-based interactions with pre-trained LLMs.

**Dataset:**

- 200 IDS alerts: 100 attack-related and 100 benign.
- Simulated enterprise network environment.
- Alert sources included AMiner, Suricata, and Wazuh.
- Included normal user activities and simulated attack scenarios.

**Key Findings:**

| Prompting Method | Attack Identification | No-Attack Identification |
|---|---:|---:|
| Zero-shot | 31.00% | 92.08% |
| One-shot | 74.00% | 84.83% |
| Two-shot | 75.67% | 82.92% |

- Few-shot examples substantially improved attack-alert identification.
- Additional contextual information influenced classification performance.
- Combining few-shot examples with context improved classification compared with using few-shot examples alone in the reported experiments.
- Contextual information helped mitigate the decline in benign-alert identification.

**Authors' Stated Limitations:**

- Relatively small evaluation dataset.
- Time-based labelling may introduce classification errors.
- Results may not generalise to different tools, environments, or attack variants.
- Repeated LLM runs showed variability.
- High token costs and API rate limits may affect large-scale SOC deployment.
- Third-party data sharing introduces privacy concerns.
- Limited explainability affects auditability.
- Few-shot examples and prompts require ongoing maintenance as attack types and LLM versions evolve.

**Additional Review Observation:**

The few-shot examples were selected from dataset variants different from the evaluation set. However, they represented the same attack execution types as the evaluation alerts.

This study provides an important baseline for understanding how LLM-based classification works and how its performance can be affected by the information available during investigation.

### Paper 2: Possibilities and Limitations of Using Large Language Models (LLMs) for Alert Classification and Prioritisation in SOCs

**Authors:** Matthias Rieger, Atif Shah, Abu Alam, and Md. Jakir Hossain.

**Year:** 2026  
**Publication:** Expert Systems with Applications.

**Paper:** [Read Research Paper](https://doi.org/10.1016/j.eswa.2026.133194)

**Objective:**

To evaluate the capabilities and limitations of LLMs in SOC alert classification and severity prioritisation.

**Methodology:**

- Evaluated eight general-purpose LLMs.
- Examined True Positive and False Positive classification.
- Evaluated Low, Medium, High, and Critical severity prioritisation.
- Compared LLMs with traditional machine learning models, including Logistic Regression, Random Forest, and Linear SVM.

**Dataset:**

- 178 manually labelled security alerts.
- 104 True Positive and 74 False Positive alerts.
- Simulated SOC environment.

**Key Findings:**

- Several LLMs achieved high recall in True Positive detection.
- Some models produced high False Positive rates.
- Severity prioritisation was substantially more challenging than binary classification.
- Low precision in severity classification contributed to additional alert noise.
- Linear SVM achieved the highest overall F1-score among the evaluated classification models.

**Authors' Stated Limitations / Review Observations:**

- The evaluation was based on a relatively small dataset.
- The study used a limited prompting approach.
- Previous and subsequent event context was not incorporated into the alert-classification process.
- Further investigation of contextual information and prompt strategies could help assess improvements in prioritisation.

---

### B. Supporting Research Papers

These papers provide additional context on multi-agent architectures, evidence-based investigation, and system reliability.

### Paper 3: Cognitive SOC: Evidence-Backed Narrative Generation for Security Operations with Multi-Agent LLM Architecture

**Authors:** Saeid Sheikhi, Panos Kostakos, and Lauri Lovén.

**Year:** 2025  
**Publication:** IEEE International Conference on Big Data (BigData 2025).

**Paper:** [Read Research Paper](https://doi.org/10.1109/BigData66926.2025.11401968)

**Objective:**

To develop a multi-agent architecture that transforms raw security alerts into evidence-backed investigation narratives.

**Methodology:**

The architecture consists of three specialised agents:

1. Triage Agent
2. Enrichment Agent
3. StoryWeaver Agent

The agents collaborate to analyse security alerts, gather contextual intelligence, and produce evidence-backed investigation reports.

**Dataset:**

- 1,000 alerts from the UNSW-NB15 dataset.
- Nine network traffic categories.

**Key Findings:**

- 99.6% evidence linkage.
- 100% citation coverage.
- 0.1% reported hallucination rate.
- Approximately 1.86 seconds mean time-to-recommendation.

**Authors' Stated Limitations:**

- System effectiveness depends on LLM availability and performance.
- Current implementation focuses on individual alerts rather than complete attack campaigns.
- Sophisticated adversarial alerts may mislead the system.
- The implementation is optimised for English.

**Additional Review Observation:**

The paper demonstrates evidence-grounded multi-agent investigation, but its reported evaluation does not provide a controlled comparison of False Positive and False Negative rates when an individual agent or its required evidence source becomes unavailable.

### Paper 4: From Investigation Failures to Reliable SOC Agents: Understanding and Improving LLM-Based Alert Triage

**Authors:** Saimon Amanuel Tsegai, Alex Kantchelian, Danfeng (Daphne) Yao, and Peng Gao.

**Year:** 2026  
**Publication:** arXiv preprint.

**Paper:** [Read Research Paper](https://arxiv.org/abs/2610.10608)

**Objective:**

To understand why LLM-based SOC agents make incorrect alert-triage decisions and investigate approaches to improve their reliability.

**Methodology:**

The study first compared five investigation approaches:

- Direct-Prompt
- ReAct
- Self-Consistency
- Self-Refine
- Chain-of-Verification (CoVe)

It then proposed AIDA (Adversarial Investigation and Dialectical Analysis), a multi-agent framework.

AIDA uses four specialised agents:

1. **Strategist:** Determines the evidence needed and proposes an initial decision.
2. **Executor:** Performs evidence searches and handles search failures.
3. **Adversary:** Independently challenges the proposed decision.
4. **Judge:** Evaluates the decision and challenge against the available evidence.

The agents coordinate through an append-only Investigation Ledger.

**Dataset:**

- 1,247 alerts.
- 225 attack-related and 1,022 benign alerts.
- Four-day multi-stage attack scenario.
- Enterprise telemetry replayed through a live SIEM environment.

**Key Findings:**

- Existing investigation approaches missed at least 40.4% of attack-related alerts.
- AIDA achieved an F1-score of 0.958.
- Reduced the False Negative Rate from 40.4% to 3.1%.
- Escalated 18.4% of alerts for analyst review.
- The Executor handles search failures.
- When important evidence remains missing, the Judge can request another investigation round.

**Additional Authors' Experimental Evidence:**

The paper also performs an ablation study examining the contribution of individual AIDA roles.

Removing the Judge agent reduced F1 from 0.952 to 0.895 and increased false positives from 1 to 9 in the evaluated 300-alert subset.

This demonstrates that removing a specialised decision-making role can affect classification performance.

**Authors' Stated Limitations:**

- The benchmark is built using a particular family of enterprise telemetry and attack datasets.
- Evaluation on independently collected SOC telemetry would further test generalisation.
- Decisions depend on the context available through the investigation interface.
- Organisational information, such as account roles, asset purpose, and approved activities, may be required for reliable decisions.

**Additional Review Observation:**

AIDA already examines the contribution of its Judge role and includes failure handling during evidence searches.

However, its reported experiments do not establish how specific external evidence-source outages or unavailable SIEM/identity/endpoint tools affect FP/FN rates, or how alternative evidence-source recovery strategies compare under controlled failure conditions.

### Paper 5: CORTEX: Collaborative LLM Agents for High-Stakes Alert Triage

**Authors:** Bowen Wei, Yuan Shen Tay, Howard Liu, Jinhao Pan, Kun Luo, Ziwei Zhu, and Chris Jordan.

**Year:** 2025  
**Publication:** NeurIPS 2025 Workshop: LAW 2025.

**Paper:** [Read Research Paper](https://arxiv.org/abs/2510.00311)

**Objective:**

To improve SOC alert triage through collaboration between specialised LLM agents that analyse behaviour, collect evidence, and produce final investigation decisions.

**Architecture:**

CORTEX uses a four-stage pipeline:

1. **Orchestrator Agent:** Controls the workflow and coordinates the process.
2. **Behavior Analysis Agent:** Examines alerts and selects relevant investigation workflows.
3. **Evidence Acquisition Agents:** Collect supporting evidence by querying enterprise tools.
4. **Reasoning & Coordination Agent:** Reconciles evidence, verifies findings, and produces the final triage decision.

The Evidence Acquisition stage contains multiple workflow-specific agents. Therefore, the architecture consists of four functional stages, not simply four individual agents.

**Dataset:**

- Several thousand production SOC investigation traces.
- More than ten enterprise scenarios.
- Cloud, SaaS, and endpoint security sources.
- Includes analyst actions, tool queries, and investigation outputs.

**Key Findings:**

| System | Actionable F1 | Non-Actionable F1 | False Positive Rate |
|---|---:|---:|---:|
| Single-agent prompt | 0.61 | 0.73 | 29.8% |
| Single-agent tool-use | 0.66 | 0.77 | 24.9% |
| CORTEX Multi-Agent | 0.78 | 0.86 | 14.2% |

CORTEX reduced the False Positive Rate from 24.9% to 14.2% compared with the single-agent tool-use baseline.

**Processing Efficiency:**

| System | Median Processing Time |
|---|---:|
| Single-agent prompt | 28 seconds |
| Single-agent tool-use | 44.6 seconds |
| CORTEX Multi-Agent | 152.4 seconds |

CORTEX improves classification and investigation quality but introduces higher token consumption and longer processing time.

**Authors' Stated Limitations:**

- Dataset coverage is limited to the evaluated ten-plus scenarios.
- Performance depends on the availability and quality of upstream security telemetry.
- The system may be sensitive to distribution shifts, prompt injection, and incomplete context returned by tools.
- Multi-agent coordination introduces additional processing and token costs.
- Stronger termination and verification protocols are identified as future work.

**Additional Review Observation:**

The paper evaluates the complete CORTEX architecture against single-agent baselines. It does not report a controlled experiment measuring how FP/FN performance changes when a particular evidence-acquisition workflow or its required external tool/data source becomes unavailable.

---

## 5. Comparative Analysis

| Paper | Main Focus | Important Finding | Relevant Limitation / Review Observation |
|---|---|---|---|
| Paper 1 | LLM alert classification | Few-shot prompting improves attack identification | Classification reliability, prompt dependence, cost and context |
| Paper 2 | Classification and severity | High recall in some LLMs, but elevated FPR and weak prioritisation | Reliable classification and severity assignment |
| Paper 3 | Evidence-based multi-agent investigation | 99.6% evidence linkage | LLM availability, context constraints and individual-alert focus |
| Paper 4 | Reliable multi-agent SOC investigation | AIDA reduces FNR to 3.1%; removing Judge reduces F1 | Role contribution, evidence retrieval and decision reliability |
| Paper 5 | Collaborative multi-agent SOC triage | CORTEX reduces FPR to 14.2% | Upstream telemetry availability, incomplete context and latency |

### 5.1 Critical Discussion

The reviewed studies demonstrate that LLM-based SOC systems can improve alert classification and investigation through contextual information, evidence collection, and specialised multi-agent architectures.

Papers 1 and 2 establish the importance of reliable malicious-versus-benign classification and show that FP/FN problems remain relevant in LLM-based alert triage.

Papers 3, 4, and 5 demonstrate how specialised agents can divide investigation responsibilities and use supporting evidence to improve the quality of security decisions.

However, the multi-agent systems have different approaches to evidence collection and verification.

Cognitive SOC uses specialised Triage, Enrichment, and StoryWeaver agents. AIDA uses a Strategist, Executor, Adversary, and Judge, and includes experimental evidence showing that removing the Judge affects classification performance. CORTEX uses workflow-specific Evidence Acquisition Agents and a separate Reasoning & Coordination stage.

These studies also reveal an operational dependency: the final decision relies on evidence being retrieved and made available to the reasoning process.

This creates a relevant question about classification reliability when a required evidence-acquisition dependency becomes unavailable.

---

## 6. Additional Related Work: Multi-Agent Fault Tolerance and LLM-Agent Reliability

A targeted exploratory search identified research on agent failures, communication faults, tool failures, and recovery in general LLM-based multi-agent systems.

These studies demonstrate that generic multi-agent fault tolerance and recovery are already active research areas. Therefore, the proposed research gap must be narrowed to the SOC alert-triage context and its FP/FN outcomes.

### 6.1 When Messages Go Wrong: Understanding Communication Faults in LLM-Based Multi-Agent Systems (2026)

**Paper:** [Read Research Paper](https://arxiv.org/abs/2610.15459)

This study investigates communication failures in LLM-based multi-agent systems, including message loss, delay, and context expiration.

**Evaluation:**

- More than 29,000 executions.
- 100 tasks.
- Five domains.
- Three workflow topologies.

**Relevance:**

It investigates how communication faults affect downstream agents and whether alternative information paths can preserve evidence.

This work addresses general multi-agent communication reliability, rather than SOC alert FP/FN classification.

### 6.2 Agent Error Simulator: Fault Injection for Testing Recovery in Agentic Workflows (2026)

**Paper:** [Read Research Paper](https://doi.org/10.1109/eScience70237.2026.00052)

This study introduces a benchmark for evaluating fault tolerance in LLM-agent workflows through controlled fault injection.

**Evaluation:**

- 194 jobs.
- Four models.
- Injected format, logic, and tool-call faults.
- Evaluated recovery across hierarchical agent workflows.

**Relevance:**

It demonstrates that different agent roles and fault types can affect the reliability of multi-agent workflows.

Its evaluation does not specifically measure SOC alert False Positive and False Negative rates.

### 6.3 When Tools Fail, Agents Fabricate: Silent Failure and Verification-First Oversight in Tool-Using LLM Agents (2026)

**Paper:** [Read Research Paper](https://arxiv.org/abs/2611.28341)

This study examines what happens when LLM agents encounter failed external tool calls.

**Evaluation:**

- 2,100 faulted runs.
- Eight tools.
- Nine fault types.
- Four evaluated agents.

**Key Findings:**

- Tool-failure recovery was unreliable across evaluated conditions.
- Some agents produced confident but incorrect responses after receiving incomplete or failed tool results.
- A verification-first monitoring approach improved recovery and reduced fabricated responses.

**Relevance:**

This work is particularly relevant because it shows how missing or incomplete external information can lead to incorrect downstream decisions.

However, its evaluation is general-purpose tool use rather than SOC alert classification.

### 6.4 TRACE-MAS: Diagnosing and Repairing Collaboration Failures in Multi-Agent Systems (2026)

**Paper:** [Read Research Paper](https://arxiv.org/abs/2611.23362)

This study introduces a framework for diagnosing and repairing collaboration failures in LLM-based multi-agent systems.

**Key Findings:**

- Evaluated across five multi-agent benchmarks.
- Investigated failures involving agent communication and task dependencies.
- Reported a 60.2% improvement in root-cause localisation accuracy compared with the evaluated safeguards.

**Relevance:**

It demonstrates that identifying and repairing collaboration failures in multi-agent systems has already been investigated in general settings.

It does not specifically evaluate evidence-source outages and their impact on SOC alert FP/FN classification.

### 6.5 Related-Work Assessment

The additional studies establish that generic agent failure, tool failure, communication faults, and recovery mechanisms are already researched.

AIDA also investigates the contribution of removing a specialised decision-making agent, while Cognitive SOC discusses fallback models and graceful degradation.

Therefore, the proposed research is not based on the claim that agent failure recovery has never been studied.

The narrower potential gap concerns the effect of unavailable evidence-acquisition dependencies on SOC alert classification, specifically the resulting FP/FN changes and the ability of recovery mechanisms to preserve classification reliability.

---

## 7. Potential Research Gap

### Evidence-Acquisition Failure and Classification Reliability in Multi-Agent SOC Alert Triage

Existing SOC research demonstrates that multi-agent architectures can improve alert investigation and reduce classification errors.

For example:

- Cognitive SOC uses specialised agents to analyse alerts and produce evidence-backed reports.
- AIDA uses separate agents for evidence retrieval, independent challenge, and final adjudication. Its ablation study also demonstrates that removing the Judge role can affect classification performance.
- CORTEX demonstrates that collaboration between specialised agents can reduce the False Positive Rate from 24.9% to 14.2% compared with its single-agent tool-use baseline.

However, these approaches rely on evidence being available from supporting security tools and data sources.

CORTEX specifically uses Evidence Acquisition Agents that query enterprise systems such as SIEM logs, identity records, and behavioural-event sources.

When an evidence-acquisition dependency becomes unavailable, the corresponding investigation stage may fail to return the information required for a reliable final decision.

This raises an important question about the effect of evidence-acquisition failures on SOC alert classification.

**Potential Research Gap:**

The effect of unavailable or unreliable evidence-acquisition dependencies on False Positive and False Negative rates in multi-agent SOC alert triage, and the effectiveness of recovery mechanisms in preserving classification reliability, requires further targeted investigation.

This is a preliminary research gap identified through the initial literature review and related-work search. It is not a confirmed claim that the problem has never been studied.

### 7.1 Operational Definition of the Failure Scenario

Because CORTEX Evidence Acquisition Agents query external enterprise tools, an operational failure can occur even when the agent itself is still running.

For this proposed research, an evidence-acquisition stage is considered unavailable when it cannot return usable evidence within a defined time limit because of:

- An external security tool or API being unavailable.
- A SIEM or identity-data query timing out.
- An evidence source returning an error.
- A query returning incomplete or unusable information.

These conditions should be distinguished from an actual agent-process crash.

A tool/data-source failure and an agent-process failure are different fault types and should not be combined without separate evaluation.

The primary proposed scenario focuses on failure of the evidence-acquisition dependency because it reflects the external-tool dependency of architectures such as CORTEX.

---

## 8. Proposed Research Question

**When a required evidence-acquisition dependency becomes unavailable in a multi-agent SOC alert-triage system, how does this affect False Positive and False Negative rates, and can a recovery mechanism help the remaining system maintain reliable alert classification?**

The investigation would focus on whether alternative evidence sources, suitable workflow reassignment, retries, or explicit escalation can compensate for missing evidence.

---

## 9. Proposed Future Research Direction

A possible future study could investigate the effect of evidence-acquisition dependency failures on multi-agent SOC alert classification.

### 9.1 Suggested Evaluation Conditions

| Test | System Condition |
|---|---|
| Test 1 | All evidence sources and agent roles operate normally. |
| Test 2 | A required evidence source or tool becomes unavailable, without recovery. |
| Test 3 | The same evidence source becomes unavailable, with a recovery mechanism. |

The system should use the same labelled alert records across all three conditions to enable a fair comparison.

### 9.2 Possible Recovery Approaches

- Detecting unavailable or failed evidence sources.
- Retrying failed evidence queries when appropriate.
- Redirecting evidence retrieval to an alternative available source.
- Reassigning the evidence-acquisition task to another suitable workflow or agent when capabilities overlap.
- Applying evidence verification before producing the final verdict.
- Returning an uncertain or undetermined result when evidence is insufficient.
- Escalating unresolved alerts to a human analyst instead of forcing a Malicious or Benign classification.

### 9.3 Proposed Hypotheses

**H1:** Evidence-acquisition dependency failures without recovery will reduce alert-classification reliability compared with the complete system.

**H2:** A suitable recovery mechanism will reduce the deterioration in FPR and FNR compared with the same failure condition without recovery.

**H3:** When missing evidence is incorrectly treated as evidence of benign activity, the False Negative Rate will increase because genuine attack alerts may be dismissed without sufficient investigation.

### 9.4 Potential Evaluation Metrics

- False Positive Rate (FPR)
- False Negative Rate (FNR)
- Precision
- Recall
- F1-score
- Agent or workflow failure-detection rate
- Recovery success rate
- Evidence-retrieval success rate
- Processing time
- Analyst escalation rate

An important consideration is that an unavailable evidence source does not automatically mean the remaining agents will reduce false positives or false negatives.

The proposed evaluation would investigate whether the recovery mechanism can prevent classification reliability from deteriorating.

This is a suggested future research direction. No experiments, dataset collection, or primary research have been conducted as part of this mini literature review.

---

## 10. Limitations of This Mini Literature Review

- The main review includes five selected research papers.
- The review is exploratory rather than systematic.
- The selected papers use different datasets, LLMs, and evaluation methodologies.
- Some reported classification metrics cannot be directly compared.
- General multi-agent fault tolerance and tool-recovery mechanisms have already been studied.
- AIDA includes agent-role ablation and evidence-search failure handling, which must be considered when defining the proposed gap.
- The exact overlap between existing fault-recovery studies and the proposed SOC-specific evaluation requires further investigation.
- The novelty of the proposed research question has not been confirmed.

---

## 11. Scope of This Project

This repository documents an initial secondary research exercise.

**Included:**

- Review of two core research papers.
- Review of three supporting research papers.
- Analysis of existing research methodologies and datasets.
- Summary of findings and limitations.
- Comparative analysis of existing approaches.
- Additional related-work search on multi-agent fault tolerance and LLM-agent reliability.
- Identification of a potential research gap.
- Suggestion of a future research direction.

**Not Included:**

- Primary research.
- Dataset collection.
- LLM training or fine-tuning.
- Experimental evaluation.
- Prototype development.
- Implementation of a SOC alert-triage system.

---

## 12. Conclusion

This mini literature review explores the reliability of LLM-based SOC alert classification, particularly False Positive and False Negative classification challenges.

The five main papers demonstrate the potential of prompting strategies, contextual evidence, and collaborative multi-agent architectures to improve SOC investigation.

CORTEX demonstrates a reduction in False Positive Rate from 24.9% to 14.2% compared with its single-agent tool-use baseline. However, its architecture relies on workflow-specific evidence acquisition from external enterprise tools.

Other reviewed systems, including Cognitive SOC and AIDA, demonstrate specialised investigation and evidence-verification mechanisms. AIDA also shows that removing a decision-making agent can affect classification performance.

Additional general research confirms that tool failures, communication faults, and multi-agent recovery are already active research areas.

Based on the initial literature review, a narrower potential research direction has been identified: evaluating how failures in evidence-acquisition dependencies affect FP/FN classification in multi-agent SOC systems and whether recovery mechanisms can preserve classification reliability.

Further targeted literature investigation is required before claiming that this is a novel or confirmed research gap.

---

## 13. References

### Core Papers

1. [Let the Alerts Speak: LLM-Based IDS Alert Interpretation for SOC Triage (2026)](https://link.springer.com/chapter/10.1007/978-3-032-35579-9_19)
2. [Possibilities and Limitations of Using LLMs for Alert Classification and Prioritisation in SOCs (2026)](https://doi.org/10.1016/j.eswa.2026.133194)

### Supporting Papers

3. [Cognitive SOC: Evidence-Backed Narrative Generation for Security Operations (2025)](https://doi.org/10.1109/BigData66926.2025.11401968)
4. [From Investigation Failures to Reliable SOC Agents (2026)](https://arxiv.org/abs/2610.10608)
5. [CORTEX: Collaborative LLM Agents for High-Stakes Alert Triage (2025)](https://arxiv.org/abs/2510.00311)

### Additional Related Work

6. [When Messages Go Wrong: Understanding Communication Faults in LLM-Based Multi-Agent Systems (2026)](https://arxiv.org/abs/2610.15459)
7. [Agent Error Simulator: Fault Injection for Testing Recovery in Agentic Workflows (2026)](https://doi.org/10.1109/eScience70237.2026.00052)
8. [When Tools Fail, Agents Fabricate: Silent Failure and Verification-First Oversight in Tool-Using LLM Agents (2026)](https://arxiv.org/abs/2611.28341)
9. [TRACE-MAS: Diagnosing and Repairing Collaboration Failures in Multi-Agent Systems (2026)](https://arxiv.org/abs/2611.23362)

---

## 14. Author

**Rida Abbas**

- LinkedIn: https://www.linkedin.com/in/ridaabbas212
- GitHub: https://github.com/ridaabbas000000-cloud

**Project Type:** Independent Mini Literature Review  
**Research Category:** Cybersecurity | SOC Operations | LLM-Based Alert Classification | Multi-Agent Reliability
