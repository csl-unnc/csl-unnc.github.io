---
_hidden: false
title: "Forward-Looking Sonar Based 6D Pose Estimation Using Acoustic-Yolo6D Detection and AnP Inversion: A Case Study for Subsea Christmas Tree Panel"
authors:
  - Yu, Jinxing
  - Song, S
  - Li, Li
  - Lu, Yuyang
  - Wang, Taofeng
  - Hairui, Cao
  - Dong, Jiaxin
  - Zang, Weilin
  - Rushworth, Adam George Antrum
  - Si, Bailu
  - Chen, Miaomou
authors_orcid:
  - null
  - 0009-0000-6856-9023
  - 0009-0001-3077-8273
  - null
  - null
  - null
  - 0000-0003-0666-3254
  - 0000-0003-0357-9436
  - 0000-0003-3803-7549
  - 0000-0002-0260-3433
  - null
year: 2026
doi: https://doi.org/10.3390/jmse14111014
openalex_id: W7162808769
venue: Journal of Marine Science and Engineering
abstract_screenshot: 
keywords:
  - forward-looking sonar
  - 6D pose estimation
  - subsea Christmas tree
  - speckle noise
  - object segmentation
  - limited training data
---

Subsea Christmas trees are often deployed in turbid coastal waters or seabed environments. During manipulator operations on Christmas tree panels, conventional optical servoing is severely limited by rapid electromagnetic attenuation and strong scattering from suspended particles, resulting in reduced visibility. Forward-looking sonar (FLS) provides stable imaging, but its unique imaging geometry and low resolution make direct 6D pose estimation challenging. To address this issue, this paper proposes a 6D object pose estimation method for FLS images, in which conventional optical control-point-based pose estimation is restructured to resolve the mismatch between optical-centric network assumptions and acoustic imaging characteristics, and is further integrated with acoustic projection-based pose inversion. First, to address the limited diversity of target appearances and the scarcity of training data, we construct an FLS imaging model based on primary truncation for image simulation, providing data for model pretraining. Second, a multi-task acoustic control-point detection network, Acoustic-Yolo6D, is designed to mitigate localization degradation caused by heavy speckle noise, low boundary contrast, and resolution variations associated with polar-coordinate imaging, through heatmap regression, auxiliary object segmentation, and explicit range-bearing positional encoding. An Acoustic-n-Point (AnP) model is then used to recover the target 6D pose. Finally, simulation and water-tank experiments on the socket target verify the feasibility and robustness of the proposed method under limited-data conditions. The method achieves a 3.1 cm mean translation error, a 10.88° mean orientation error, and 52 FPS in real underwater acoustic environments.
