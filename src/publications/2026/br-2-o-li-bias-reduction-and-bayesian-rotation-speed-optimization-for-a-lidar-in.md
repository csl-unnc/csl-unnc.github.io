---
_hidden: false
title: "BR$^{2}$O-LI: Bias Reduction and Bayesian Rotation- Speed Optimization for a LiDAR-Inertial System Toward Indoor Panoramic Reconstruction"
authors:
  - Yang, Mengshen
  - Jia, Fuhua
  - Hou, Ningning
  - Rushworth, Adam George Antrum
  - Sun, Xu Song
  - Hou, Xing
  - Chen, Silu
  - Yang, Guilin
  - Zhao, Li
  - Tang, Jianing
authors_orcid:
  - 0000-0002-8355-2227
  - 0009-0002-6693-9371
  - 0000-0002-0220-1274
  - 0000-0003-3803-7549
  - 0000-0002-2340-7095
  - 0009-0005-1388-4057
  - 0000-0003-2548-7196
  - 0000-0001-6144-3401
  - 0000-0003-1254-2280
  - 0009-0004-3859-7778
year: 2026
doi: https://doi.org/10.1109/jispin.2026.3741403
openalex_id: W7220952119
venue: IEEE Journal of Indoor and Seamless Positioning and Navigation
abstract_screenshot: 
keywords:
  - LiDAR-inertial SLAM
  - Bayesian optimization
  - point cloud density
  - pose graph optimization
  - building information modeling
---

Mechanical light detection and ranging (LiDAR), which generate point clouds by spinning internal laser modules and timing their reflections, have gained significant interest from both academia and industry. However, their application in dense scanning scenarios, such as building information modeling and reconstruction, is limited by their narrow vertical field of view (FOV) and vertical resolution. Current methods increase the vertical FOV of LiDAR and improve resolution by rotating the LiDAR device. Although effective, they typically employ a fixed rotation speed based on prior experience, which may lead to suboptimal performance under varying environmental conditions during surveying. To address this challenge, we employ a simulation-assisted Bayesian optimization approach to dynamically adjust the rotation speed, ensuring superior point cloud density and uniformity within dynamic inspection settings. Moreover, we find that rotational movement inherently aids in the self-correction of IMU bias. Building on this, we develop a simultaneous localization and mapping (SLAM) framework that integrates a robust Kalman filter for high-rate motion tracking and a pose-graph optimization backend for prolonged stability. In addition, we introduce a novel rotation-modulated IMU preintegration factor, which effectively reduces IMU bias effects, further enhancing the accuracy and reliability of LiDAR-inertial SLAM for pose estimation and map construction. Comprehensive experiments are conducted in real-world settings to validate the effectiveness of the proposed method. In a dense panoramic mapping test of a $\text{5000}\,\text{m}^{2}$ underground parking area, the system improves the spatial coverage, density, and uniformity of the point-cloud by $1.5\times$, $2.1\times$, and $1.6\times$, respectively, while achieving an absolute positioning error of $\text{0.37}\,\text{m}$.
