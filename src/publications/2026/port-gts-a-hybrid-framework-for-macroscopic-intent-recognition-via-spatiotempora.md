---
_hidden: false
title: "Port_GTS: A Hybrid Framework for Macroscopic Intent Recognition via Spatiotemporal Waypoint Prediction in Port Truck Operations"
authors:
  - 林斌勋
  - Liu, Qianyu
  - Tan, Jian
  - Hu, Kehan
  - Jin, Heng
  - Kwong, Chiew Foong
authors_orcid:
  - 0009-0004-8620-9215
  - null
  - null
  - null
  - 0000-0002-5415-5775
  - 0000-0001-7857-511X
year: 2026
doi: https://doi.org/10.1061/jtepbs.teeng-9576
openalex_id: W7241946393
venue: "Journal of Transportation Engineering, Part A: Systems"
abstract_screenshot: 
keywords:
  - terminal operating systems
  - sparse sensor data
  - traffic congestion prediction
  - Ningbo Port
---

Spatiotemporal waypoint prediction for port container trucks is essential for optimizing terminal logistics and resource scheduling. However, conventional data-driven paradigms often treat waypoint generation as pure coordinate regression, failing to capture the deterministic, task-driven nature of port operations. To address these limitations, we propose Port_GTS, a novel decoupled architecture that utilizes waypoint prediction as a proxy for proactive macrointent recognition. Specifically, the framework is designed to support terminal operating systems (TOSs) in minute-level resource synchronization by decoding high-level movement intents from sparse sensor data. The model integrates a GRU-Transformer backbone designed to capture volatile stop-and-go patterns and global task dependencies under sparse sampling intervals. Crucially, we introduce a topological constraint layer (TCL) that functions as a deterministic rectification mechanism. Unlike heuristic adjustments, this module employs graph-based reachability analysis and semantic masking to strictly enforce road network connectivity and physical plausibility. Validated on a large-scale dataset from Ningbo Port, comparative experiments demonstrate that Port_GTS achieves statistically significant improvements (p < 0.05) over recent state-of-the-art models. It reduces the root mean square error (RMSE) by approximately 11% compared to CT-HybridNet (2025) while ensuring 100% physical plausibility. Spatial density analysis confirms that this precision is highly effective for identifying future congestion hotspots within the 200–300 m scale of functional yard blocks. Diagnostic analysis of internal gating dynamics further confirms that the backbone adaptively captures kinematic transitions rather than simple coordinate smoothing. These results establish Port_GTS as a robust solution for macrointent prediction in large-scale industrial port logistics management.
