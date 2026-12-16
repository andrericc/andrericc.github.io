---
title: "Seizure coverage and warning burden after a single-event update of scalp EEG models"
collection: publications
category: underreview
permalink: /publication/single-event-update-seizure-forecasting/
excerpt: 'When a new patient starts EEG monitoring, can a model trained on other patients be improved using their first recorded seizure? A strict chronological replay on CHB-MIT that reports seizure coverage together with warning burden.'
date: 2026-12-01
citation: 'G. Scarponi, A. Ricci, I. E. Tibermacine, C. Napoli. &quot;Seizure coverage and warning burden after a single-event update of scalp EEG models.&quot; <i>Under review</i>.'
---

A retrospective study on the CHB-MIT scalp EEG database. A seizure warning model trained on other patients is updated with a regularized logistic step using a new patient's **first qualifying seizure**, and the frozen and updated models are then replayed on the **same later recordings**.

**Design highlights**
- Strictly chronological evaluation: past-only feature computation, participant-level source training and a fixed alarm threshold for both models.
- Event-level outcomes reported together with warning burden: seizures warned, false alarms per hour and the fraction of monitored time spent in warning.
- Dynamic Wavelet Packet Entropy compared with static entropy, relative bandpower and time-domain features, with participant-bootstrap intervals and random-alarm references.

**Finding:** after the update all five representations warned of more seizures, but they also spent more time in warning, and the gain for the primary entropy model was small and imprecise. Whether a single-event update improves warning timing at comparable exposure remains open.
