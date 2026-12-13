# LLM-SOC-Alert-Triage-Literature-Review
Mini literature review of five papers on LLM-based SOC alert triage: classification, FP/FN verdicts, multi-agent investigation, reliability and generalisation. Secondary research.
# Mini Literature Review: LLM-Based SOC Alert Triage

**Research Type:** Secondary Research  
**Status:** Initial Mini Literature Review  
**Papers Reviewed:** 5 (2 Core Papers + 3 Supporting Papers)  
**Primary Research:** Not conducted

---

## 1. Overview

This repository presents an initial mini literature review exploring the application of Large Language Models (LLMs) in Security Operations Center (SOC) alert triage.

The review examines five research papers to understand existing approaches, methodologies, datasets, findings, and limitations.

The main focus is on LLM-based security alert classification, particularly the challenges associated with False Positives (FP), False Negatives (FN), reliability, and generalisation across different cyberattack scenarios.

The review also identifies a potential research gap and suggests a possible direction for future research.

## 2. Research Objectives

- Understand how LLMs are being used in SOC alert classification and triage.
- Examine existing approaches to reducing false-positive and false-negative verdicts.
- Explore the role of multi-agent architectures in SOC investigations.
- Analyse the findings and limitations of existing research.
- Identify potential areas that require further investigation.

## 3. Areas Reviewed

- LLM-based security alert classification and prioritisation.
- False Positive (FP) and False Negative (FN) verdicts.
- Zero-shot and few-shot prompting.
- Contextual information in alert investigation.
- Multi-agent architectures for SOC operations.
- Evidence-based security investigations.
- Reliability and generalisation across cyberattack scenarios.

---

## 4. Research Papers Reviewed

The five selected papers are divided into two categories based on their relevance to the research topic.

### A. Core Research Papers

These papers directly investigate LLM-based alert classification, prioritisation, and SOC triage.

### Paper 1: Let the Alerts Speak: LLM-Based IDS Alert Interpretation for SOC Triage

**Authors:** Alina Schärmer et al.  
**Year:** 2026  
**Publication:** ARES 2026 International Workshops.

**Paper:** https://link.springer.com/chapter/10.1007/978-3-032-35579-9_19

**Objective:**

To investigate how LLMs can interpret IDS alerts, distinguish attack-related alerts from false positives, and assist SOC analysts during alert triage.

**Methodology:**
- Evaluated ChatGPT 4o and Gemini 2.5 Flash Lite.
- Compared zero-shot, one-shot, and two-shot prompting.
- Examined the effect of additional system logs, configuration information, and contextual descriptions.

**Dataset:**
- 200 IDS alerts: 100 attack-related and 100 benign.
- Simulated enterprise network environment.
- Alert sources included AMiner, Suricata, and Wazuh.

**Key Findings:**
- Zero-shot prompting achieved approximately 31% attack-alert identification.
- Few-shot examples improved attack-alert identification to approximately 75%.
- Additional contextual information helped improve classification performance.
- Attack-type identification was less reliable than binary attack/no-attack classification.

**Limitations:**
- Relatively small evaluation dataset.
- Time-based labelling may introduce classification errors.
- Few-shot examples represented the same attack execution types as the evaluated alerts.
- Performance may not generalise to different tools, environments, or attack variants.
- Cost, privacy, reliability, and reproducibility remain practical concerns.

### Paper 2: Possibilities and Limitations of Using Large Language Models (LLMs) for Alert Classification and Prioritisation in SOCs

**Authors:** Matthias Rieger, Atif Shah, Abu Alam, and Md. Jakir Hossain.  
**Year:** 2026  
**Publication:** Expert Systems with Applications.

**Paper:** https://doi.org/10.1016/j.eswa.2026.133194

**Objective:**

To evaluate the capabilities and limitations of LLMs in SOC alert classification and prioritisation.

**Methodology:**
- Evaluated eight general-purpose LLMs.
- Examined True Positive and False Positive classification.
- Evaluated alert prioritisation into low, medium, high, and critical categories.
- Compared LLM performance with traditional machine learning models, including Logistic Regression, Random Forest, and Linear SVM.

**Dataset:**
- 178 manually labelled security alerts.
- Included True Positive and False Positive alerts.

**Key Findings:**
- Several LLMs achieved high recall in alert classification.
- Some models produced high false-positive rates.
- Alert prioritisation was more challenging than binary classification.
- Linear SVM achieved the highest overall F1-score among the evaluated classification models.

**Limitations / Review Observations:**
- Evaluation was based on a relatively small dataset of 178 alerts.
- Results need to be interpreted within the scope of the dataset and evaluation environment.
- Further evaluation across diverse SOC environments and attack scenarios would help establish broader generalisation.

---

### B. Supporting Research Papers

These papers provide additional research context on multi-agent architectures, evidence-based investigation, and LLM reliability in SOC environments.

### Paper 3: Cognitive SOC: Evidence-Backed Narrative Generation for Security Operations with Multi-Agent LLM Architecture

**Authors:** Saeid Sheikhi, Panos Kostakos, and Lauri Lovén.  
**Year:** 2025  
**Publication:** IEEE International Conference on Big Data (BigData 2025).

**Paper:** https://doi.org/10.1109/BigData66926.2025.11401968

**Objective:**

To develop a multi-agent LLM system that transforms raw security alerts into evidence-backed investigation narratives.

**Methodology:**

The architecture consists of three specialised agents:

- Triage Agent
- Enrichment Agent
- StoryWeaver Agent

The system integrates threat intelligence, MITRE ATT&CK, Sigma rules, and CVE information.

**Dataset:**
- 1,000 alerts selected from the UNSW-NB15 dataset.
- Covered nine traffic categories.

**Key Findings:**
- Achieved 99.6% evidence linkage.
- Achieved 100% citation coverage.
- Reported a 0.1% hallucination rate.
- Mean time-to-recommendation was approximately 1.86 seconds.

**Limitations:**
- Analyses individual alerts rather than correlating entire attack campaigns.
- Sophisticated adversarial alerts may mislead the system.
- System performance depends on LLM availability and capability.
- Current implementation is optimised for English.

### Paper 4: From Investigation Failures to Reliable SOC Agents: Understanding and Improving LLM-Based Alert Triage

**Authors:** Saimon Amanuel Tsegai et al.  
**Year:** 2026  
**Publication:** arXiv preprint.

**Paper:** https://arxiv.org/abs/2610.10608

**Objective:**

To understand why LLM-based SOC agents make incorrect alert-triage decisions and investigate approaches to improve their reliability.

**Methodology:**
- Introduced ALERT-BENCH for interactive SOC alert-triage evaluation.
- Compared five investigation approaches.
- Proposed AIDA (Adversarial Investigation and Dialectical Analysis), a multi-agent framework.
- Used independent challenge and evidence-based adjudication to review decisions.

**Dataset:**
- 1,247 alerts from a multi-stage attack scenario.
- Enterprise telemetry replayed through a live SIEM environment.

**Key Findings:**
- Existing investigation approaches missed at least 40.4% of attack-related alerts.
- AIDA achieved an F1-score of 0.958.
- Reduced the false-negative rate from 40.4% to 3.1%.
- Escalated 18.4% of alerts for analyst review.

**Limitations / Review Observations:**
- The reported evaluation used alerts from a particular multi-stage attack scenario.
- Further evaluation across independent datasets and different attack scenarios would help establish generalisation.
- The reported results should be interpreted within the scope of the benchmark.

### Paper 5: CORTEX: Collaborative LLM Agents for High-Stakes Alert Triage

**Authors:** Bowen Wei, Yuan Shen Tay, Howard Liu, Jinhao Pan, Kun Luo, Ziwei Zhu, and Chris Jordan.  
**Year:** 2025  
**Publication:** arXiv preprint.

**Paper:** https://arxiv.org/abs/2510.00311

**Objective:**

To improve SOC alert investigation through a collaborative multi-agent LLM architecture that uses external evidence and specialised agent roles.

**Methodology:**

CORTEX uses specialised agents for:

- Behaviour Analysis
- Evidence Acquisition
- Reasoning and Coordination

The agents collaborate to investigate alerts, retrieve evidence, and produce auditable triage decisions.

**Dataset:**
- Production SOC investigation traces.
- Enterprise scenarios covering more than ten scenarios.
- Includes analyst actions, tool queries, and investigation outputs.

**Key Findings:**
- Achieved an actionable F1-score of 0.78.
- Reduced the false-positive rate to 14.2%, compared with 24.9% for the strongest single-agent tool-use baseline.
- Improved evidence-based investigation and decision quality.

**Limitations:**
- Evaluation coverage remains limited to the scenarios represented in the dataset.
- Performance depends on the availability and quality of security telemetry.
- Sensitive to distribution shifts, prompt injection, and incomplete contextual information.
- Multi-agent coordination increases processing time and token consumption.

---

## 5. Comparative Analysis

The reviewed studies demonstrate that LLMs can support SOC alert classification, prioritisation, and investigation.

However, different approaches address different aspects of SOC operations.

| Research Area | What Existing Studies Demonstrate |
|---|---|
| Alert Classification | LLMs can distinguish malicious and benign alerts, but performance varies. |
| Prompt Engineering | Few-shot examples and additional context can influence classification performance. |
| Alert Prioritisation | Correctly assigning alert severity remains challenging. |
| Multi-Agent Architecture | Specialised agents can improve investigation and evidence collection. |
| Evidence-Based Investigation | Linking decisions to supporting evidence can improve transparency. |
| Reliability | Performance can be affected by missing context, dataset coverage, and distribution shifts. |

Overall, the reviewed research demonstrates progress in LLM-assisted SOC operations while highlighting challenges involving reliability and generalisation.

---

## 6. Potential Research Gap

### Cross-Variant Generalisation of LLM-Based SOC Alert Triage

The core paper, *Let the Alerts Speak*, identifies a limitation concerning the generalisability of its results.

Its few-shot examples were derived from the same attack execution types as the alerts being interpreted. Therefore, the authors note that the observed performance may not generalise to other tools, environments, or attack variants.

This raises an important question:

**Can LLM-based SOC alert-triage systems maintain reliable classification performance when encountering different execution variants of an attack technique that are not represented in their few-shot examples?**

Although existing studies demonstrate improvements in LLM-based alert triage, the extent to which these systems generalise across different attack execution variants requires further investigation.

This is a potential research gap identified through the initial literature review, not a confirmed claim of novelty.

---

## 7. Proposed Future Research Direction

**Suggested Direction:**

Exploring the generalisation and reliability of LLM-based SOC alert triage across different attack execution variants.

A possible future study could investigate how LLM-based SOC assistants perform when handling different execution variants of the same attack technique, particularly when those variants are not represented in the provided examples.

Potential areas of investigation include:

- Classification reliability across different attack execution variants.
- Changes in False Positive and False Negative verdicts.
- The influence of few-shot examples on unseen execution variants.
- The effect of additional security context on classification performance.
- Consistency of LLM decisions across different alert sources.

This direction is suggested for future investigation. No experiments or primary research have been conducted as part of this mini literature review.

---

## 8. Scope of This Project

This repository documents an initial secondary research exercise.

**Included:**
- Review of two core research papers.
- Review of three supporting research papers.
- Analysis of research methodologies and datasets.
- Summary of findings and limitations.
- Comparative analysis of existing approaches.
- Identification of a potential research gap.
- Suggestion of a future research direction.

**Not Included:**
- Primary research.
- Dataset collection.
- LLM development or fine-tuning.
- Experimental evaluation.
- Prototype development.
- Implementation of a SOC alert-triage system.

---

## 9. Conclusion

This mini literature review explores the growing application of Large Language Models in Security Operations Center alert triage.

The five reviewed studies demonstrate different approaches to alert classification, prioritisation, evidence-based investigation, and multi-agent collaboration.

The review also highlights the importance of evaluating LLM reliability across different attack scenarios and execution variants.

Based on the initial findings, cross-variant generalisation has been identified as a potential direction for further research.

---

## 10. Author

**Rida Abbas**

- LinkedIn: https://www.linkedin.com/in/ridaabbas212
- GitHub: https://github.com/ridaabbas000000-cloud

**Project Type:** Independent Mini Literature Review  
**Research Category:** Cybersecurity | SOC Operations | Large Language Models
