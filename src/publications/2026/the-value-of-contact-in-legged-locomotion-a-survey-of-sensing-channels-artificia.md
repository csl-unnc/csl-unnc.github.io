---
_hidden: false
title: "The value of contact in legged locomotion: a survey of sensing channels, artificial intelligence and control"
authors:
  - Jia, Fuhua
  - Yang, Xiaoying
  - Cui, Tianxiang
  - Lin, Qiao
  - Ye, Yujian
  - Rushworth, Adam George Antrum
  - Ijaz, Salman
  - Kwong, Chiew Foong
  - Xue, Ning
  - Hong, Libin
  - Wang, Ding
authors_orcid:
  - 0009-0002-6693-9371
  - 0000-0002-4062-6724
  - 0000-0002-0102-2581
  - null
  - 0000-0002-9278-9218
  - 0000-0003-3803-7549
  - 0000-0003-1483-4754
  - 0000-0001-7857-511X
  - null
  - 0000-0003-2579-0523
  - 0000-0002-7149-5712
year: 2026
doi: https://doi.org/10.1007/s10462-026-11644-0
openalex_id: W7169683802
venue: Artificial Intelligence Review
abstract_screenshot: 
keywords:
  - legged locomotion
  - haptic feedback
  - legged robots
  - unstructured terrain
  - proprioception
  - center of pressure
  - uncertainty-aware control
  - safety constraints
---

Legged robots traverse unstructured terrain through brief, intermittent foot–ground contacts whose support conditions are difficult to perceive and predict in real time. In such regimes, haptic feedback provides early and trustworthy evidence of traction limits, partial support, and incipient slip. This structured survey asks two questions: first, what locomotion-relevant contact evidence can be acquired and preserved under real deployment constraints; and second, how that evidence is translated into controller-facing products and consumed under uncertainty and safety constraints. Using a PRISMA-informed search methodology, we organise the literature into three complementary sensing channels—D1 interface fields (pressure/shear and contact geometry), D2 near-foot wrenches and vibro-acoustic transients, and D3 proprioceptive inference through joint and body dynamics—and into three controller-facing feedback targets—F1 contact events and modes, F2 realised interaction state (wrench/CoP), and F3 feasibility-envelope updates with uncertainty. For each channel we summarise transduction mechanisms, representative implementations, validation maturity, and learning-based representations that yield task-sufficient products under latency, bandwidth, and durability constraints. We then synthesise how these products enter estimation, planning, and control across model-based, hybrid, and policy-centric pipelines (A/B/C), and how safety overlays such as feasibility-aware optimisation, uncertainty-aware constraint tightening, and barrier-/shield-based run-time filters consume them. Building on this synthesis, we offer an information-centred perspective that interprets each footfall as an action-conditioned update over latent contact and terrain variables, using this lens to discuss the outlook of controller-oriented sensor layout, morphology–sensing–representation co-design, active haptic exploration, and information-health monitoring under long-term deployment.
