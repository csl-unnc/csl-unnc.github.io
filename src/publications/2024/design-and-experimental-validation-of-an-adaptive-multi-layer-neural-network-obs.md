---
_hidden: false
title: Design and Experimental Validation of an Adaptive Multi-Layer Neural Network Observer-Based Fast Terminal Sliding Mode Control for Quadrotor System
authors:
  - Akhtar, Zainab
  - Naqvi, Syed Abbas Zilqurnain
  - Khan, Yasir Ali
  - Hamayun, Mirza Tariq
  - Ijaz, Salman
authors_orcid:
  - null
  - 0000-0002-9543-2281
  - null
  - 0000-0003-0535-5356
  - 0000-0003-1483-4754
year: 2024
doi: https://doi.org/10.3390/aerospace11100788
openalex_id: W4402759556
venue: Aerospace
abstract_screenshot: design-and-experimental-validation-of-an-adaptive-multi-layer-neural-network-obs.png
keywords:
  - quadrotor
  - fast terminal sliding mode control
  - Luenberger observer
  - state estimation
  - adaptive observer
  - back-propagation algorithm
  - dynamic inversion
  - attitude tracking
  - location tracking
  - disturbance rejection
  - parameter uncertainty
  - hardware-in-the-loop
---

This study considers the numerical design and practical implementation of a new multi-layer neural network observer-based control design technique for unmanned aerial vehicles systems. Initially, an adaptive multi-layer neural network-based Luenberger observer is designed for state estimation by employing a modified back-propagation algorithm. The proposed observer’s adaptive nature aids in mitigating the impact of noise, disturbance, and parameter variations, which are usually not considered by conventional observers. Based on the observed states, a nonlinear dynamic inversion-based fast terminal sliding mode controller is designed to attain the desired attitude and position tracking control. This is done by employing a two-loop control structure. Numerical simulations are conducted to demonstrate the effectiveness of the proposed scheme in the presence of disturbance, parameter uncertainty, and noise. The numerical results are compared with current approaches, demonstrating the superiority of the proposed method. In order to assess the practical effectiveness of the proposed method, hardware-in-loop simulations are conducted by utilizing a Pixhawk 6X flight controller that interfaces with the mission planner software. Finally, experiments are conducted on a real F450 quadrotor in a secured laboratory environment, demonstrating stability and good tracking performance of the proposed MLNN observer-based SMC control scheme.
