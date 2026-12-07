# Phase 1 — Project Design and Research Methodology

> **Document Scope:** This document defines the research design, methodology, evaluation framework, and hypotheses for **Robust Machine Learning Under Distribution Shift**. All contents represent the experimental plan and testable hypotheses only. **No experimental results exist at this stage.**

---

## 1. Phase 1 — Project Design and Research Methodology

Phase 1 establishes the foundational research methodology and experimental architecture prior to dataset ingestion or model implementation. Every component specified herein is a pre-registered design element or a testable hypothesis rather than an empirical finding.

---

## 2. Research Motivation / Background

Machine learning models evaluated solely on held-out samples from their training distribution often fail to reflect real-world deployment conditions, where underlying data distributions shift across space and time. Without a structured baseline comparison against in-distribution performance, it is impossible to isolate the degradation caused specifically by distribution shift from general model underperformance.

This project investigates how tabular machine learning models behave when transferred across geographic boundaries and temporal periods on tabular census data. To ensure rigorous scientific inference, the methodology explicitly defines shift dimensions, distinguishes between distinct model families, operationalizes reliability through measurable calibration and subgroup metrics, and enforces strict controls against data leakage and selection bias before any experiments are executed.

---

## 3. Main Research Question

* **Original Formulation:** How does distribution shift affect the performance and reliability of different machine learning models?
* **Refined Research Question:** *How does distribution shift, across geographic and temporal dimensions, affect the predictive performance and the reliability (calibration and subgroup consistency) of different classes of machine learning models on tabular census data?*

### Methodological Clarifications

The core scientific intent remains unchanged, with three previously broad concepts explicitly operationalized for empirical measurement:

* **"Distribution shift"** is scoped to **geographic and temporal** dimensions, reflecting the shift structures supported by the data.
* **"Reliability"** is operationalized as **calibration and subgroup consistency**, providing concrete, measurable criteria.
* **"Different models"** is structured into **different classes of models** (linear, tree-based, and neural), framing the comparison at the model-family level.

---

## 4. Research Questions (RQs)

* **RQ1 (Performance degradation):** How much does predictive performance drop when a model trained on one distribution is evaluated on another, compared with its in-distribution performance?
* **RQ2 (Model comparison):** Do different model families (linear, tree-based, neural) degrade by different amounts under the same shift?
* **RQ3 (Shift type):** Is the degradation different for geographic shift, temporal shift, and combined shift?
* **RQ4 (Calibration):** Does the reliability of predicted probabilities (calibration) degrade under shift, and does it degrade differently from accuracy-type metrics?
* **RQ5 (Subgroup behavior):** Does shift affect demographic subgroups unevenly, so that average performance hides larger drops for specific groups?
* **RQ6 (Relation to shift magnitude):** Does the size of the degradation relate to how large the measured shift is between source and target?

---

## 5. Hypotheses (H1–H6)

Each hypothesis below is a **testable expectation based on prior reasoning**. A hypothesis may be confirmed, rejected, or found inconclusive once experiments are executed; none of the statements below represent empirical findings.

| ID | Hypothesis | Linked RQ | Falsification / Rejection Criterion |
| :--- | :--- | :--- | :--- |
| **H1** | Performance on a shifted target is lower than on held-out source data for all models. | RQ1 | No meaningful drop, or a drop within the noise of repeated runs. |
| **H2** | The size of the drop is not identical across model families. | RQ2 | Drops are statistically indistinguishable across models. |
| **H3** | Geographic and temporal shifts produce different degradation patterns. | RQ3 | The same drop pattern is observed for both shift types. |
| **H4** | Calibration error increases under shift, even when ranking metrics change less. | RQ4 | Calibration remains unchanged under shift. |
| **H5** | At least some subgroups show larger drops than the overall average. | RQ5 | Uniform performance drops are observed across all subgroups. |
| **H6** | Larger measured shift is associated with larger performance drop. | RQ6 | No association is observed between shift magnitude and performance drop. |

### Notes on Hypothesis Formulation

* **Non-directional framing in H2:** H2 posits that performance drops *differ* across model families rather than asserting that a specific family is superior. Asserting a directional advantage without prior literature justification would constitute an unsubstantiated guess presented as a hypothesis. Any directional hypotheses introduced later must be justified via literature and stated *prior* to running experiments.
* **Testing H1 rather than assuming it:** While H1 is highly plausible, mild shifts may produce negligible degradation; therefore, it is treated strictly as a testable claim.
* **Value of null or rejected results:** Predictions can fail, and a rejected hypothesis constitutes a legitimate and informative scientific outcome.

---

## 6. Experimental Design and Logic

### Core Experimental Workflow

Models are trained exclusively on a designated **source** distribution and subsequently evaluated on two distinct test partitions:

1. **In-Distribution (ID) Test Set:** Held-out samples drawn from the *same* source distribution.
2. **Out-of-Distribution (OOD) Test Set:** Samples drawn from a different geographic state, a different temporal year, or both.

The **performance gap** (`ID − OOD`) isolates the causal impact of the distribution shift. Without an ID baseline, poor OOD performance cannot be distinguished from an inherently weak model.

### Per-Experiment Execution Pipeline

```text
Source data ─► Split (Train / Validation / ID-Test)
                 │
                 ├─► Train model on Train, tune hyperparameters on Validation
                 │
                 ├─► Evaluate on ID-Test       ─► ID Metrics
                 └─► Evaluate on OOD Target(s) ─► OOD Metrics
                                                    │
                                             Gap = ID − OOD
