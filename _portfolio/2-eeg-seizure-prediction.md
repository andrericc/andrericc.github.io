---
title: "Epileptic Seizure Prediction from EEG"
excerpt: "An explainable pipeline that predicts seizures from scalp EEG by tracking the complexity of brain activity. Signal processing · Random Forest · CHB-MIT"
collection: portfolio
permalink: /portfolio/eeg-seizure-prediction/
header:
  teaser: projects/eeg.jpg
---

**Predicting epileptic seizures before they happen** by tracking the complexity of brain activity with Wavelet Packet Entropy (WPE), with a Random Forest that raises the alarm.

<p align="center"><img src="/images/projects/eeg_chb16.jpg" alt="WPE and predicted probability over 10 hours for patient chb16" width="760"/></p>

**Highlights**
- **Complexity, not energy:** the pipeline looks for a change in the order of brain activity before a seizure.
- **Patient-specific polarity calibration:** entropy rises before seizures in some patients and falls in others; correcting this raises the mean AUC from 0.55 to 0.68.
- **Clinically oriented evaluation:** 42 of 44 seizures predicted (95.5%), median warning time of 27 minutes, 0.25 false alarms per hour.
- **Rigorous protocol:** leave-one-patient-out validation on 20 patients, ablation study, nested threshold selection and Wilcoxon tests.

<p align="center"><img src="/images/projects/eeg_pipeline.jpg" alt="Pipeline overview" width="760"/></p>

[Code and paper on GitHub](https://github.com/andrericc/eeg-seizure-prediction-wpe) · With G. Scarponi (equal contribution). A version of this work is under review.
