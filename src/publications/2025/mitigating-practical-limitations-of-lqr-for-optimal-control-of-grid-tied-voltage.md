---
_hidden: false
title: Mitigating Practical Limitations of LQR for Optimal Control of Grid-Tied Voltage Source Inverter via LQG(MEE) Integration
authors:
  - Ibrahim, Sara
  - Guenter, Sandro
  - Yang, Jiajun
  - Ijaz, Salman
  - Nasr, Ahmed
  - Buticchi, Giampaolo
authors_orcid:
  - 0009-0004-1771-1180
  - 0000-0001-8277-3522
  - 0000-0002-4186-6615
  - 0000-0003-1483-4754
  - 0000-0002-7700-278X
  - 0000-0003-0470-3259
year: 2025
doi: https://doi.org/10.1109/ojies.2025.3633704
openalex_id: W4416286286
venue: IEEE Open Journal of the Industrial Electronics Society
abstract_screenshot: mitigating-practical-limitations-of-lqr-for-optimal-control-of-grid-tied-voltage.png
keywords:
  - linear quadratic regulator
  - LQG control
  - grid-connected inverter
  - voltage source inverter
  - total harmonic distortion reduction
  - power quality
  - LCL filter
  - dq-frame control
  - sensorless control
  - disturbance rejection
  - optimal state estimation
  - separation theorem
  - Lyapunov stability
  - sliding mode control comparison
---

Although the Linear Quadratic Regulator (LQR) has been adopted as an optimal control strategy for some grid-connected inverters (GCI) studies, certain critical practical challenges are not addressed for real world applications such as noisy measurements, background harmonic voltage, grid impedance variations under weak grid operation, partial state availability and higher power quality. To address this gap, this paper proposes the integration of linear quadratic Gaussian minimum energy estimator LQG (MEE) control with LQR, combining optimal state estimation and feedback control to enhance the performance which in turn resulting in lower total harmonic distortion (THD) in the grid current, guaranteeing improved power quality in a three-phase GCI with an LCL filter in dq frame. In addition, this approach effectively decouples control performance from sensor inaccuracies and grid side disturbances, leading to improved harmonic attenuation, enhanced disturbance rejection, and reduced dependence on additional sensors, reducing hardware costs. To reduce the computational burden of tuning controller parameters, the sensitivity analysis has been illustrated. A simple integral action is presented to guarantee optimal set point (OSP). Then, the augmented state-space model is built by applying the separation theorem to facilitate studying stability analysis. It was validated for the linearized model and the actual nonlinear system, based on eigenvalue trajectories and Lyapunov theorem, respectively. After that, simulation and experimental results validate the performance of the suggested control scheme. A comparative analysis between the proposed method and the sliding mode control (SMC) has been investigated experimentally in this article. The experimental findings emphasize that the proposed solution not only overcomes the practical limitations of LQR but also mitigates THD in the current of the grid by 30%, even under varying operating conditions.
