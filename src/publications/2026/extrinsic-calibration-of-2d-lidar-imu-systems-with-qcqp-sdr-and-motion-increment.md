---
_hidden: false
title: Extrinsic Calibration of 2D LiDAR-IMU Systems with QCQP-SDR and Motion-Increment Pairing
authors:
  - Yang, Mengshen
  - Jia, Fuhua
  - Hou, Xing
  - Zhao, Li
  - Chen, Yunhao
  - Yan, Yunhai
  - Yang, Jingkai
  - Tang, Jianing
authors_orcid:
  - 0000-0002-8355-2227
  - 0009-0002-6693-9371
  - 0009-0005-1388-4057
  - 0000-0003-1254-2280
  - null
  - null
  - 0000-0001-7775-0334
  - 0009-0004-3859-7778
year: 2026
doi: https://doi.org/10.1109/wrcsara71458.2026.11732526
openalex_id: W7223003887
venue: WRC Symposium on Advanced Robotics and Automation (WRC SARA)
abstract_screenshot: 
keywords:
  - extrinsic calibration
  - 2D LiDAR
  - inertial measurement unit
  - quadratically constrained quadratic programming
  - semidefinite relaxation
  - hand-eye calibration
  - inertial drift
  - zero velocity update
  - targetless calibration
---

Accurate extrinsic calibration between a 2D LiDAR and an IMU is important for planar localization and mapping, yet remains challenging in practice because the calibration objective is non-convex and the available motion estimates are often degraded by motion degeneracy, scanmatching failures, and inertial drift. This paper presents a targetless, egomotion-based calibration pipeline for 2D LiDAR-IMU systems. We derive a planar hand-eye-style formulation from per-sensor motion increments, cast the estimation problem as a quadratically constrained quadratic program (QCQP), and solve its semidefinite relaxation (SDR). To improve the quality of the optimization input, we combine GICP-based LiDAR odometry, IMU integration with zero-velocity updates and planar-motion constraints, and segment-level rejection of low-information or inconsistent motion windows. Simulations and real-platform experiments show that the proposed method achieves lower translation and yaw errors than an analytical baseline, and produces usable extrinsic estimates when the optimization is restricted to informative motion segments selected by the frontend checks.
