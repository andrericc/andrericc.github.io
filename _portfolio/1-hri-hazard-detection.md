---
title: "Semantic Hazard Detection for a TIAGo Robot"
excerpt: "A graph autoencoder on 3D scene graphs that refuses dangerous commands before the robot executes them. ROS 2 · PyTorch Geometric · LLMs"
collection: portfolio
permalink: /portfolio/hri-hazard-detection/
header:
  teaser: projects/hri.jpg
---

**A TIAGo robot that refuses dangerous commands.** Before executing a request like *"put the hair dryer in the bathtub"*, the robot inserts the action into a 3D scene graph of the room and scores it with a graph autoencoder trained only on safe interactions. It then executes the action, asks for confirmation, or refuses and explains why.

<p align="center"><img src="/images/projects/hri_demo.gif" alt="TIAGo demo" width="280"/></p>

**How it works**
- An LLM labels 8,258 candidate object interactions **once, offline**: at runtime no LLM is called, and the commonsense knowledge is distilled into a small graph model that runs on CPU.
- A GraphSAGE-based Relational Graph Autoencoder learns how objects normally relate in a room; hazards show up as a high reconstruction error.
- A three-band decision policy adapts to the user: an adult can confirm an ambiguous request, a child cannot.

**Results:** ROC-AUC 0.854, precision 0.83, recall 0.72 on a balanced held-out set.

**System:** speech-to-text with faster-whisper, deterministic command parsing, spoken explanations, all on ROS 2. Validated on the real robot, and extended in a Gazebo simulation with Nav2 navigation and YOLOv8 object verification.

[Code and details on GitHub](https://github.com/andrericc/semantic-hazard-detection-hri) · Course project, *Human-Robot-AI Interaction*, Sapienza, with F. Musumeci and F. Ficarola.
