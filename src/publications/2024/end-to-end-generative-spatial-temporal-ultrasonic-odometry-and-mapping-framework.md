---
_hidden: false
title: End-to-end Generative Spatial-Temporal Ultrasonic Odometry and Mapping Framework
authors:
  - Jia, Fuhua
  - Yang, Xiaoying
  - Yang, Mengshen
  - Li, Yang
  - Xu, Hang
  - Rushworth, Adam George Antrum
  - Ijaz, Salman
  - Yu, Heng
  - Cui, Tianxiang
authors_orcid:
  - 0009-0002-6693-9371
  - 0000-0002-4062-6724
  - 0000-0002-8355-2227
  - null
  - 0000-0002-6784-5863
  - 0000-0003-3803-7549
  - 0000-0003-1483-4754
  - 0000-0002-2158-862X
  - 0000-0002-0102-2581
year: 2024
doi: https://doi.org/10.48550/arxiv.2412.17343
openalex_id: W4405767802
venue: arXiv
abstract_screenshot: end-to-end-generative-spatial-temporal-ultrasonic-odometry-and-mapping-framework.png
keywords:
  - ultrasonic sensor array
  - low-visibility environments
  - spatiotemporal encoding
  - point cloud generation
  - robot pose estimation
  - map building
---

Performing simultaneous localization and mapping (SLAM) in low-visibility conditions, such as environments filled with smoke, dust and transparent objets, has long been a challenging task. Sensors like cameras and Light Detection and Ranging (LiDAR) are significantly limited under these conditions, whereas ultrasonic sensors offer a more robust alternative. However, the low angular resolution, slow update frequency, and limited detection accuracy of ultrasonic sensors present barriers for SLAM. In this work, we propose a novel end-to-end generative ultrasonic SLAM framework. This framework employs a sensor array with overlapping fields of view, leveraging the inherently low angular resolution of ultrasonic sensors to implicitly encode spatial features in conjunction with the robot's motion. Consecutive time frame data is processed through a sliding window mechanism to capture temporal features. The spatiotemporally encoded sensor data is passed through multiple modules to generate dense scan point clouds and robot pose transformations for map construction and odometry. The main contributions of this work include a novel ultrasonic sensor array that spatiotemporally encodes the surrounding environment, and an end-to-end generative SLAM framework that overcomes the inherent defects of ultrasonic sensors. Several real-world experiments demonstrate the feasibility and robustness of the proposed framework.
