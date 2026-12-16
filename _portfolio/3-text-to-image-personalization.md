---
title: "Personalizing Text-to-Image Diffusion Models"
excerpt: "DreamBooth, LoRA and Custom Diffusion compared on image quality, prompt fidelity and GPU cost. Stable Diffusion · Diffusers · PyTorch"
collection: portfolio
permalink: /portfolio/text-to-image-personalization/
header:
  teaser: projects/t2i.jpg
---

**Teaching Stable Diffusion a specific subject from just 3–5 photos**, and measuring what each method costs.

<p align="center"><img src="/images/projects/t2i_results.jpg" alt="Generated images for the three methods" width="760"/></p>

| Method | CLIP-T (prompt) | CLIP-I (identity) | DINO | GPU memory | Training time |
|---|:---:|:---:|:---:|:---:|:---:|
| DreamBooth | **0.285** | 0.746 | 0.599 | 11.39 GB | ~33 min |
| LoRA | 0.245 | **0.813** | **0.673** | **4.36 GB** | **~11 min** |
| Custom Diffusion | 0.235 | 0.810 | 0.582 | 7.64 GB | ~18 min |

**Takeaways:** LoRA preserves the subject's identity best while being the cheapest to train; DreamBooth follows the prompt best. Custom Diffusion was also trained jointly on two concepts to place both in one image.

**Engineering:** training fit in free GPU tiers with gradient checkpointing, mixed precision and 8-bit Adam; Custom Diffusion was ported to a single NVIDIA H200 (CUDA stack upgrade for `sm_90`, patched multi-GPU training pipeline).

[Code and details on GitHub](https://github.com/andrericc/text-to-image-personalization) · Course project, *Neural Networks*, Sapienza, with F. Musumeci and A. Crespi.
