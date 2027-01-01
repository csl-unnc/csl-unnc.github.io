---
_hidden: false
title: RGB‐D SLAM with moving object tracking in dynamic environments
authors:
  - Dai, Weichen
  - Zhang, Yu
  - Zheng, Yuxin
  - Sun, Donglei
  - Ping, Li
authors_orcid:
  - 0000-0002-5019-2755
  - 0000-0002-0043-4904
  - 0000-0002-2336-2560
  - 0000-0001-9141-0790
  - 0000-0002-4933-5093
year: 2021
doi: https://doi.org/10.1049/csy2.12019
openalex_id: W3161233433
venue: IET Cyber-Systems and Robotics
abstract_screenshot: 
keywords:
  - RGB-D SLAM
  - moving object tracking
  - dynamic environments
  - dynamic maps
  - camera motion estimation
  - 3D mapping
  - robot localization
---

Simultaneous localization and mapping methods are fundamental to many robotic applications. In dynamic environments, SLAM methods focus on eliminating the influence of moving objects to construct a static map since they assume a static world. To improve localization robustness in dynamic environments, an RGB‐D SLAM method is proposed to build a complete 3D map containing both static and dynamic maps, the latter of which consists of the trajectories and points of the moving objects. Without any prior knowledge of the moving targets, the proposed method uses only the correlation between map points to discriminate between the static scene and the moving objects. After the static points are determined, camera motion estimation is performed only on reliable static map points to eliminate the influence of moving objects. The motion of the moving objects will then be estimated with the obtained camera motion by tracking their dynamic points in subsequent frames. Moreover, multiple groups of dynamic points that belong to the same moving object are fused by a volume overlap checking step. Experimental results are presented to demonstrate the feasibility and performance of the proposed method.
