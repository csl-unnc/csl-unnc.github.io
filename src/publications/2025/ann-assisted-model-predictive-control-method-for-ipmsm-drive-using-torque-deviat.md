---
_hidden: false
title: ANN-Assisted Model Predictive Control Method for IPMSM Drive Using Torque-Deviations Mapping
authors:
  - Nasr, Ahmed
  - Gu, Chunyang
  - Li, Jing
  - Tesema, Fiseha B.
  - Buticchi, Giampaolo
  - Gerada, Chris
  - Zhang, He
authors_orcid:
  - 0000-0002-7700-278X
  - 0000-0003-1283-1701
  - 0000-0003-1070-790X
  - 0000-0002-7472-4007
  - 0000-0003-0470-3259
  - 0000-0003-4707-4480
  - 0000-0002-1184-014X
year: 2025
doi: https://doi.org/10.1109/tte.2025.3592882
openalex_id: W4412719002
venue: IEEE Transactions on Transportation Electrification
abstract_screenshot: 
keywords:
  - model predictive control
  - interior permanent magnet synchronous motor
  - artificial neural networks
  - model-free control
  - magnetic saturation
  - cross-coupling effects
  - electric drives
  - hardware-in-the-loop
---

The high performance of conventional model predictive control (CMPC) for electric drives depends on the fidelity of the machine’s parametric model. However, the parameters of the interior permanent magnet synchronous motor (IPMSM) exhibit nonlinear variations with operating conditions, such as magnetic saturation and cross-coupling effects, leading to machine-model mismatch and degradation in CMPC performance. To solve this problem, the model-free predictive concept has been investigated to increase the reliability of torque and flux predictions. Nevertheless, the computational complexity and memory requirements are the main inconveniences of this strategy. This article proposes an artificial neural network (ANN)-assisted MPC technique for the IPMSM using torque-deviations mapping. First, the raw torque and flux maps are obtained by the finite-element analysis (FEA) to directly calculate the torque deviation caused by the possible control actions, considering the motor’s nonlinear characteristics. Then, these control actions are filtered to omit those unnecessary from the point of view of MPC with a duty modulator, resulting in an ANN with excellent training performance and a simple structure of trained nets. The proposed ANN-based MPC is evaluated in both simulations and hardware-in-the-loop (HIL) experiments using an 80-kW IPMSM to verify its feasibility and effectiveness.
