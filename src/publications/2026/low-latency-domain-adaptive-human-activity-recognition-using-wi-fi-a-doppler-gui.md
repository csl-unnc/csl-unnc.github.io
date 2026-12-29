---
_hidden: false
title: "Low-latency domain-adaptive human activity recognition using Wi-Fi: A Doppler-guided raw CSI contrastive learning approach"
authors:
  - Li, Yeqin
  - Chieng, David Heng Tze
  - Lee, B. C.
  - Kwong, Chiew Foong
  - You, Minglei
authors_orcid:
  - 0000-0002-9174-3656
  - 0000-0002-9674-3436
  - 0000-0001-5743-1010
  - 0000-0001-7857-511X
  - 0000-0002-7445-1571
year: 2026
doi: https://doi.org/10.1016/j.asoc.2026.116674
openalex_id: W7222626858
venue: Applied Soft Computing
abstract_screenshot: 
keywords:
  - channel state information
  - supervised contrastive learning
  - knowledge distillation
  - domain adaptation
  - low-latency inference
  - device-free sensing
  - privacy-preserving sensing
---

Existing Wi-Fi networks are being transformed into intelligent sensing platforms, which enable device-free, passive, and privacy-preserving wireless human activity recognition (WHAR). Despite this potential, real-world deployments of Wi-Fi-based HAR systems are still hindered by two primary challenges: environment-induced domain shifts and high post-window processing latency. These factors increase prediction errors in previously unseen environments and also introduce significant delays in post-incident detection. To address these issues, this work proposes a framework that integrates supervised contrastive learning (SCL), knowledge distillation (KD), and domain adaptation (DA). Specifically, Doppler traces derived from channel state information (CSI) are combined with raw CSI to create contrastive pairs, enabling the CSI encoder to fuse activity-discriminative information into its representations. Following the SCL module, a KD module is developed to transfer both intra-class and inter-class relational structures from the Doppler-trace-based teacher model to the raw CSI-based student model, and DA then adapts the CSI-based model to target domains. During inference, the framework operates directly on the CSI amplitude and phase, eliminating the need for computationally expensive preprocessing. Experimental results show that the proposed framework reduces the post-window processing latency from 8.60 s to 0.14 s by eliminating Doppler-trace computation. Under this low-latency setting, the proposed framework outperforms state-of-the-art approaches, achieving average accuracies of 86.80% and 97.21% with only 1% and 5% labeled target-domain data for DA. By achieving real-time inference, the proposed framework paves the way for practical deployments of WHAR in time-critical applications, such as healthcare monitoring, smart homes, and real-time human-machine interaction.
