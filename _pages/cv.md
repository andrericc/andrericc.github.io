---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download the CV as PDF]({{ base_path }}/files/Andrea_Ricci_CV.pdf)

Education
======
* **MSc in Artificial Intelligence and Robotics**, Sapienza University of Rome, Sep 2024 – Mar 2027 (expected)
  * Programme taught entirely in English
  * Thesis: *Multimodal EEG–fMRI representation learning of brain states*. Supervisor: Prof. Danilo Comminiello
* **BSc in Computer Engineering**, University of Florence, 2024

Publications
======
<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

Projects
======
* **Semantic hazard detection for safe human-robot interaction** · ROS 2, PyTorch Geometric, LLMs · [code](https://github.com/andrericc/semantic-hazard-detection-hri)
  * Graph autoencoder on 3D scene graphs that flags unsafe user commands before a TIAGo robot executes them (ROC-AUC 0.85), trained on 8k interactions labeled offline by an LLM.
  * Deployed on the real robot with speech recognition, adult/child-adaptive responses and spoken explanations; extended in simulation with Nav2 navigation and YOLOv8 object verification.
* **Epileptic seizure prediction from EEG** · signal processing, scikit-learn · [code](https://github.com/andrericc/eeg-seizure-prediction-wpe)
  * Explainable pipeline based on Wavelet Packet Entropy and a Random Forest, with patient-specific polarity calibration, evaluated leave-one-patient-out on the CHB-MIT database with an ablation study and Wilcoxon tests.
  * Basis of a follow-up study, now under review, on updating cross-patient models with a patient's first seizure under strictly chronological evaluation.
* **Personalizing text-to-image diffusion models** · PyTorch, Diffusers · [code](https://github.com/andrericc/text-to-image-personalization)
  * Compared DreamBooth, LoRA and Custom Diffusion on Stable Diffusion with CLIP and DINO metrics, memory and training time.
  * Ported Custom Diffusion to a single NVIDIA H200 (CUDA stack upgrade, patched training pipeline).
* **SilkwormNet: computer vision for silkworm rearing** · PyTorch, OpenCV, SAM · [code](https://github.com/andrericc/silkwormnet)
  * Feeding detection with four classifiers (MobileViTv2: 96% accuracy with 4.4M parameters).
  * Annotation-free segmentation: U-Net trained on pseudo-labels from K-Means, CLAHE/HSV thresholding and SAM.

Skills
======
* **Machine learning:** PyTorch, PyTorch Geometric, scikit-learn, Hugging Face (Transformers, Diffusers), representation learning, generative models, graph neural networks, optimal transport
* **Neural signals:** EEG and fMRI processing, MNE, nilearn, wavelet analysis, statistical testing
* **Computer vision:** segmentation, classification, OpenCV, Segment Anything
* **Robotics:** ROS 2, Nav2, Gazebo
* **Programming and tools:** Python, Java, SQL, Git, Docker, Linux

Honors and activities
======
* **Top performer in an LLM red-teaming challenge**, *Seminars in AI*, Sapienza University of Rome: most successful student at eliciting restricted outputs from frontier language models across several hazard categories.
* **National finalist (top 10 schools in Italy)**, Italian mathematical logic team competition, Cesenatico, with Liceo Scientifico Guido Castelnuovo, Florence.

Work experience
======
* **Sales associate**, MediaWorld, Florence, Jun 2022 – Jun 2023
* **Private tutor in mathematics** for middle and high school students

Languages
======
* **Italian:** native
* **English:** B2 (Cambridge First Certificate); MSc taught entirely in English
* **Spanish:** basic
