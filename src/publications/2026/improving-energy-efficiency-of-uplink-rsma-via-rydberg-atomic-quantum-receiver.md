---
_hidden: false
title: Improving Energy Efficiency of Uplink RSMA via Rydberg Atomic Quantum Receiver
authors:
  - Shen, Xinya
  - Chu, Zheng
  - Chieng, David
  - Kwong, Chiew Foong
  - Peng, Qihao
  - Zhu, Zhengyu
  - Xiao, Pei
  - Zhu, Jianyue
authors_orcid:
  - null
  - 0000-0001-9715-3190
  - null
  - 0000-0001-7857-511X
  - 0000-0002-7305-4646
  - null
  - 0000-0002-7886-5878
  - 0000-0003-0823-1391
year: 2026
doi: https://doi.org/10.48550/arxiv.2610.39615
openalex_id: W7224935745
venue: arXiv
abstract_screenshot: improving-energy-efficiency-of-uplink-rsma-via-rydberg-atomic-quantum-receiver.png
keywords:
  - rate-splitting multiple access
  - energy efficiency
  - uplink transmission
  - phase alignment
  - direct readout
  - power allocation
  - fractional programming
  - Dinkelbach method
  - Karush-Kuhn-Tucker conditions
  - block coordinate descent
  - Lambert W function
  - user pairing
  - Internet of Things
  - quantum communication
---

This paper investigates an uplink rate-splitting multiple access (RSMA) network empowered by a Rydberg atomic quantum receiver (RAQR) to maximize energy efficiency (EE). To overcome the amplitude-only measurement limitation of the considered direct readout RAQR, we devise a phase alignment mechanism that linearizes the received signal while retaining full channel energy, thereby enabling tractable optimization. The resulting non-convex fractional EE problem is transformed via Dinkelbach's method. For IoT scenarios with symmetric rate requirements, we derive exact closed-form power allocation from the Karush-Kuhn-Tucker (KKT) conditions, which yields a globally optimal bisection search with negligible computational latency. For asymmetric rate requirements, we develop a generalized block coordinate descent-based power allocation (BCD-PA) framework that eliminates reliance on expensive interior-point solvers. We further propose a low-complexity paired allocation (LC-Paired) that exploits user pairing and closed-form bandwidth solutions via the Lambert-W function. Simulation results confirm that the KKT-based scheme attains the highest EE, while the BCD-PA offers a flexible complexity-performance trade-off. The LC-Paired scheme drastically reduces computational cost with only moderate EE degradation.
