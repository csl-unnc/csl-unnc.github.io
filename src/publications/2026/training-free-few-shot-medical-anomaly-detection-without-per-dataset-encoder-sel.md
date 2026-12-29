---
_hidden: false
title: Training-Free Few-Shot Medical Anomaly Detection Without Per-Dataset Encoder Selection
authors:
  - Chen, Junchen
  - Kwong, Chiew Foong
  - Zhou, Ning
  - Yang, Sen
authors_orcid:
  - 0000-0002-6555-6582
  - 0000-0001-7857-511X
  - 0000-0001-8589-3001
  - 0000-0003-2642-6408
year: 2026
doi: https://doi.org/10.3390/bioengineering13121468
openalex_id: W7241665776
venue: Bioengineering
abstract_screenshot: 
keywords:
  - medical anomaly detection
  - few-shot learning
  - training-free detection
  - multi-scale fusion
  - rare diseases
  - chorus
---

At a new clinical site or for a rare disease, only a few normal scans may be available, and abnormalities are not known in advance. Our main contribution is CHORUS, a training-free detector that needs only K normal images and no per-dataset encoder selection: it fuses a high-resolution anchor branch and a multi-encoder, multi-scale ensemble after rescaling each score with support-image statistics. Designed on four datasets from the Benchmarks for Medical Anomaly Detection (BMAD) and frozen, it was compared with five baselines on these and two held-out datasets at K=2, 4 and 8 (five support sets each). At K=4, its mean image-level area under the receiver operating characteristic curve was 80.04% on the development datasets (strongest training-free baseline 77.40%; MediCLIP, trained on the support images, 79.38%) and 86.10% on the held-out datasets (strongest baseline 79.13%). Averaged over K, its largest deficit to the best method on any dataset was 4.13 points, against at least 13.03 for every baseline. On the development datasets, fusion improved pixel-level average precision and the area under the per-region overlap curve over the anchor branch by 2.83 and 1.33 points. CHORUS thus avoided large dataset-specific drops in performance, but only one held-out dataset represented an unseen modality.
