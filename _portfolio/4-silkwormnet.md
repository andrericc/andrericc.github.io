---
title: "SilkwormNet"
excerpt: "Lightweight computer vision for silkworm rearing: feeding detection and annotation-free segmentation. PyTorch · OpenCV · SAM"
collection: portfolio
permalink: /portfolio/silkwormnet/
header:
  teaser: projects/silkwormnet.jpg
---

**From a photo of the rearing bed, the system answers two questions:** do the silkworms need to be fed, and where are the silkworms and the leaves?

<p align="center"><img src="/images/projects/silkworm_samples.jpg" alt="Feeding and no-feeding samples" width="760"/></p>

**Feeding classification.** Four models compared on 1,351 images: **MobileViTv2 reaches 96.3% accuracy with only 4.4M parameters**, more accurate than ResNet18 and EfficientNetV2-M while being 2.5× and 12× smaller.

**Segmentation without labels.** No pixel annotations exist, so a U-Net (MobileNetV2 encoder) is trained on pseudo-labels from three generators. Simple CLAHE + HSV thresholding gives the best masks (mean IoU 0.78) and is the fastest: 4 minutes for the whole dataset, against more than 7 hours for SAM.

[Code and details on GitHub](https://github.com/andrericc/silkwormnet) · Course project, *Computer Vision*, Sapienza, with F. Musumeci and G. Adam.
