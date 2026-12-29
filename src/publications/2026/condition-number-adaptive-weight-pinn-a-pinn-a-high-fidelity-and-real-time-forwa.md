---
_hidden: false
title: "Condition-Number Adaptive-Weight PINN (A-PINN): A High-Fidelity and Real-Time Forward Kinematics Solver for Stewart Platforms"
authors:
  - Tian, Xinyu
  - Xiao, Junlin
  - Xu, Hang
  - Hou, Xing
  - Jia, Fuhua
  - Yang, Xiaoying
  - Ijaz, Salman
  - Rushworth, Adam George Antrum
  - Sun, Donglei
authors_orcid:
  - 0009-0006-0715-4602
  - 0009-0001-5233-4665
  - 0009-0005-3504-186X
  - 0009-0005-1388-4057
  - 0009-0002-6693-9371
  - 0000-0002-4062-6724
  - 0000-0003-1483-4754
  - 0000-0003-3803-7549
  - 0000-0001-9141-0790
year: 2026
doi: https://doi.org/10.1109/lra.2026.3692332
openalex_id: W7160945863
venue: IEEE Robotics and Automation Letters
abstract_screenshot: 
keywords:
  - forward kinematics
  - Stewart platform
  - parallel kinematic mechanism
  - physics-informed neural networks
  - condition number
  - singular configurations
  - adaptive loss weighting
---

Parallel kinematic mechanisms (PKMs) are widely adopted in precision and heavy-load applications, yet obtaining the requisite forward kinematics (FK) for closed-loop control remains a challenge. FK in PKMs typically lack a unique closed-form solution, necessitating iterative numerical solvers that are prone to ill-conditioning near singular configurations. This letter proposes a condition-number adaptive physics-informed neural network that uses the normalized Jacobian condition number to modulate physics-based loss terms. The training objective enforces an implicit Sobolev-type regularization via operator consistency, encouraging kinematic feasibility while avoiding explicit supervision that depends on unstable Jacobian inversion in ill-conditioned regions. Real-world experiments verify 1 kHz operation as a kinematic observer for real-time velocity estimation, confirming the method's foundation for high-rate feedback and gradient-based control pipelines.
