---
title: "Wavelet Packet Entropy as a Dynamic Biomarker for Epileptic Seizure Prediction from EEG Signals"
collection: publications
category: underreview
permalink: /publication/wpe-seizure-prediction
excerpt: 'An explainable seizure prediction pipeline that tracks the complexity of scalp EEG with Wavelet Packet Entropy, corrects its patient-specific direction, and raises alarms with a Random Forest. Evaluated leave-one-patient-out on CHB-MIT.'
date: 2026-12-01
citation: 'A. Ricci, G. Scarponi, et al. &quot;Wavelet Packet Entropy as a Dynamic Biomarker for Epileptic Seizure Prediction from EEG Signals.&quot; <i>Under review</i>.'
---

Most seizure prediction methods look for high-energy events in the EEG. This work tracks the opposite signal: a change in the *order* of brain activity before a seizure, measured as the Shannon entropy of the wavelet packet energy distribution.

**Highlights**
- Patient-specific polarity calibration: entropy rises before seizures in some patients and falls in others, and correcting this raises the mean AUC from 0.55 to 0.68.
- Event-level clinical metrics: 42 of 44 seizures predicted, median warning time of 27 minutes, 0.25 false alarms per hour.
- Leave-one-patient-out validation, ablation study and paired Wilcoxon tests on the CHB-MIT database.

Code: [github.com/andrericc/eeg-seizure-prediction-wpe](https://github.com/andrericc/eeg-seizure-prediction-wpe)
