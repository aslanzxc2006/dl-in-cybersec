---
description: Course rules and requirements extracted strictly from the Deep Learning in Cybersecurity (DLC) syllabus (2026–2027).
---

# Deep Learning in Cybersecurity (DLC) — Course Rules

All rules below are extracted strictly from the course syllabus (`Deep Learning in Cybersecurity`, Code: `DLC`, 6B06301 – Cybersecurity, Academic Year 2026–2027).

## 1. Technology & Datasets
- **Primary framework:** PyTorch (MLP, CNN, RNN/LSTM/GRU, autoencoder, Transformer).
- **Environment:** Jupyter notebooks for experiments and reproducible assignment reports.
- **Baselines, data preparation & metrics:** `scikit-learn`, `NumPy`, `pandas`, `matplotlib`.
- **Version control:** Git for project repositories, experiment history, and individual contribution tracking.
- **Datasets:** `CIC-IDS2017`, `PhiUSIIL Phishing URL Dataset`, `Loghub (HDFS_v1)`, `EMBER`.
- **Compute & services:** Paid APIs and services are not required. Reduced datasets and compact models are permitted when working without a GPU.

## 2. Data Privacy & Safety
- Use **only open, anonymised, or synthetic data**.
- Analyse URLs **only as strings** and malware **only through prepared static features**.
- Scanning third-party systems or uploading confidential operational data is **strictly prohibited**.

## 3. Experimental Validity & Evaluation
- Prepare data with **independent train / validation / test splits** and **no information leakage** (including preventing overlapping sessions and time windows across splits).
- Always compare neural models against **classical baselines on the exact same splits**.
- Evaluate and compare models using: **PR-AUC**, **F1**, **precision**, **recall**, **false positive rate (FPR)**, and **computational cost**, accompanied by **error analysis**.
- Select operating thresholds on **validation data** only.
- High accuracy alone does not earn a high grade; a valid negative result is acceptable.

## 4. Academic Integrity & Generative AI
- Cite all reused code, data, and models.
- Plagiarism, fabricated metrics, falsification of results, and submitting the same work for credit in multiple courses without prior consent are **strictly prohibited**.
- Generative AI tools may only be used when **explicitly allowed by the instructor**. When permitted, disclose the tool used, its purpose, and verified contributions; undisclosed AI-generated content or results count as plagiarism.
- Document each student's contribution via **Git version history** and an **individual contribution statement**.

## 5. Assignments (25 points each)
- **Assignment 1 (Week 2):** Leakage-free data preparation and MLP-based intrusion detection on `CIC-IDS2017`, compared with classical baselines (logistic regression and a tree-based model) on the same splits.
- **Assignment 2 (Week 4):** Character-level CNN for phishing URLs (`PhiUSIIL`) and LSTM/GRU for log sequences (`Loghub HDFS_v1`), each compared with a classical baseline, with error analysis.
- **Assignment 3 (Week 7):** Autoencoder-based anomaly detection and compact Transformer URL classification compared with earlier models, with feature attributions/explanations, probability calibration, and validation threshold selection.
- **Assignment 4 (Week 9):** Robustness evaluation under bounded perturbations with one mitigation (e.g., adversarial training), plus an inference and monitoring prototype (data/concept drift) with a model card.

## 6. Research Project (Midterm, Endterm & Final Defence)
- Completed individually or in teams of up to 3 students; one work uploaded to Moodle per team, defended individually.
- Track chosen in Week 1 (`phishing URL detection`, `intrusion detection under distribution shift`, `log anomaly detection`, `malware detection`, `robustness of neural detectors`); topic and non-duplicate research hypothesis approved in Week 2 (outside topics require instructor approval and data available in Week 1).
- **Midterm — Project Milestone 1 (Week 5, 50 points):** Research question, related-work matrix of **6–10 papers**, dataset and split description, baseline results, and short presentation.
- **Endterm — Project Milestone 2 (Week 10, 50 points):** Main experiments run with **at least 3 random seeds**, **ablation** of one design choice, **robustness or distribution-shift evaluation**, draft paper-style report, and presentation of main results.
- **Final Exam — Project Defence (40% of overall grade):**
  - Deliverables: reproducible repository, neural and classical baselines, **6–10-page paper-style report**, **model card**, **6–8-slide presentation**, and peer review of another team's experiment.
  - Format: demonstration up to **7 minutes** + individual questions up to **3 minutes** per student.
  - Grading weights: 10% research question, literature gap & threat model; 20% data, baseline & experimental validity; 20% implementation, reproducibility & report; 25% metrics, error analysis, robustness & limitations; 25% demonstration & individual questions.

## 7. Submissions, Deadlines & Language
- **Overall grade:** `0.3 × 1st Attestation + 0.3 × 2nd Attestation + 0.4 × Final Exam`.
- **Deadlines:** Upload to Moodle by the end of Weeks 2, 4, 7, 9 (assignments), Week 5 (Midterm), and Week 10 (Endterm), and defend at the scheduled session. Late upload or missed defence = **0 points** (unless officially approved).
- **Language:** All defences (assignments, project milestones, and final exam) must be conducted in **English**; defending in another language incurs a **30% deduction** of the maximum points (30 points for the final exam).
