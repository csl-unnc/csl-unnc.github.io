---
_hidden: false
title: Evidential Deep Learning for Open-Set Wi-Fi-Based Human Activity Recognition With Semi-Supervised Domain Adaptation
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
doi: https://doi.org/10.1109/tmc.2026.3755262
openalex_id: W7236357202
venue: IEEE Transactions on Mobile Computing
abstract_screenshot: 
keywords:
  - open-set recognition
  - evidential deep learning
  - semi-supervised domain adaptation
  - channel state information
  - adversarial learning
  - domain generalization
---

Most existing research on wireless human activity recognition (WHAR) algorithms operates under a closed-set assumption. This limits their applicability in real-world scenarios where the presence of unseen or unknown activities is inevitable. To address this limitation, distance-based and prototype-based approaches have been proposed to detect the unknown activity classes. However, these approaches assume that all known activity classes remain in-distribution across domains, which is not the case in WHAR. This paper introduces an open-set Wi-Fi-based HAR framework, Wi-EDL, based on evidential deep learning (EDL). The framework quantifies categorical evidence to accurately discriminate between known and unknown channel state information patterns. Instead of just predicting probabilities, Wi-EDL learns to predict evidence for each activity class. A novel adversarial learning approach is applied between the feature extractor and domain classifier to enhance generalization performance in both closed-set and open-set recognition tasks. Furthermore, a semi-supervised domain adaptation technique (SSDA) adapts the model trained on source domains to target domains. This enhances cross-domain robustness and reduces overconfidence in false predictions. To eliminate the need for manual threshold adjustment and enable accurate rejection of unknown activities in each target domain, an adaptive threshold determination mechanism (ATDM) is proposed to dynamically establish class-specific thresholds. Experimental results demonstrate that Wi-EDL exhibits superior performance in both closed-set (approximately 98.43%) and open-set scenarios across six target domains, with average AURC of 0.0749 and AUROC of 0.8376. Compared with three state-of-the-art methods, Wi-EDL achieves the highest AURC reductions of 0.5862, 0.3740, and 0.3104, respectively, in target domains.
