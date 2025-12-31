# Exploring the Limits of EEG Decoding with ERP-Guided Analysis

## Repository Structure
This repository contains:

- **EEG_Decoding_Limits_ERP_Guided.ipynb**  
  A single Jupyter notebook implementing preprocessing, ERP analysis, feature extraction, decoding, and statistical evaluation.

- **README.md**  
  This document, serving as the project report.

Notebook outputs are cleared for readability. All key results and figures are included in this document.

---

## Overview
Decoding cognitive or sensory states from EEG signals is a central goal in computational neuroscience and brain–computer interface research. While many studies report successful decoding, fewer systematically examine the **conditions under which decoding fails**, particularly in **low signal-to-noise ratio (SNR)** regimes.

In this project, we investigate the feasibility and limits of decoding **auditory vs. visual stimulus conditions** from EEG data using the **MNE-Python sample dataset**. Rather than maximizing classification accuracy at all costs, we adopt a **neurophysiology-guided** and **statistically rigorous** approach to assess whether meaningful information is decodable from the available EEG signals.

---

## Dataset
- **Source:** MNE-Python sample dataset  
- **Modality:** EEG (subset of a primarily MEG-focused dataset)  
- **Task:** Auditory vs. visual stimulus presentation  
- **Rationale:**  
  This dataset provides a realistic test case for **low-SNR EEG decoding**, as it was not designed specifically for classification or BCI applications.

---

## Methods

### Preprocessing
- Band-pass filtering: **1–30 Hz**  
- Epoching: **−200 ms to 800 ms** relative to stimulus onset  
- Baseline correction: **−200 to 0 ms**

### ERP Analysis
Before applying machine learning, **event-related potentials (ERPs)** were examined for auditory and visual conditions.  
Clear condition-dependent spatiotemporal differences were observed at the averaged (evoked) level, motivating further feature-based analysis.

### Feature Extraction (ERP-guided)
Feature design was explicitly guided by known neurophysiology.

#### Temporal windows
- **Early sensory window:** 80–200 ms  
- **Late cognitive window:** 300–500 ms  

#### Feature types
- **Band power** (theta, alpha, beta) using Welch PSD (window-adaptive FFT length)  
- **Time-domain features:**  
  - Mean amplitude  
  - Root-mean-square (RMS) amplitude  

Features were averaged across channels to reduce dimensionality and emphasize global dynamics.

### Trial Averaging
To improve SNR, **mini-batch trial averaging (5 trials per sample)** was applied prior to classification.  
This step reflects a realistic compromise between single-trial decoding and purely evoked analysis.

---

## Classification Models
Interpretable linear models were selected to avoid overfitting and maintain alignment with neurophysiological assumptions:

- **Linear Discriminant Analysis (LDA)** — shrinkage = auto  
- **Logistic Regression** — L2 regularization  
- **Linear Support Vector Machine (SVM)**  

All models were evaluated using **stratified 5-fold cross-validation**.

---

## Statistical Evaluation
To assess whether decoding performance exceeded chance level, **permutation testing (100 permutations)** was performed for each model.  
This step is critical for avoiding overinterpretation of noisy EEG classification results.

---

## Results
Across all models, classification performance remained close to chance level:

- **Accuracy ≈ 0.60** (with high variance across folds)  
- **Permutation test p-values > 0.17** for all classifiers  

While ERP differences were clearly observable at the averaged level, these differences did **not** translate into robust or statistically significant decoding performance at the (mini-)trial level.

---

## Interpretation
These results highlight an important but often underreported reality in EEG-based decoding:

> **Observable ERP differences do not necessarily imply decodability at the single- or few-trial level.**

In this dataset, limitations are likely driven by:

- Low EEG SNR  
- High trial-to-trial variability  
- Dataset design optimized for MEG rather than EEG decoding  

---

## Conclusion
This project demonstrates a **negative but informative result**:  
Under realistic constraints, EEG decoding of auditory vs. visual stimuli in the MNE sample dataset is **not statistically reliable**, even with neurophysiology-informed feature engineering and appropriate linear classifiers.

Such analyses are crucial for understanding the **limits of inference from neural data** and for guiding future dataset selection, experimental design, and modeling approaches in computational neuroscience and **AI4Neuro** research.

