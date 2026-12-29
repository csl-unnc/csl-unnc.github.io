---
_hidden: false
title: Securing 5G User Plane Using Post-Quantum DTLS Protocol
authors:
  - Zhang, Ximing
  - Kar, Pushpendu
  - Kwong, Chiew Foong
  - Chieng, David Heng Tze
  - Tsiftsis, Theodoros
  - Guerra-Manzanares, Alejandro
authors_orcid:
  - 0009-0008-4995-2244
  - 0000-0002-0896-0650
  - 0000-0001-7857-511X
  - 0000-0002-9674-3436
  - null
  - 0000-0002-3655-5804
year: 2026
doi: https://doi.org/10.1109/iscc70364.2026.11739959
openalex_id: W7224916322
venue: IEEE Symposium on Computers and Communications (ISCC)
abstract_screenshot: 
keywords:
  - post-quantum cryptography
  - IPsec
  - hybrid key exchange
  - X25519
  - quantum computing threats
  - harvest now decrypt later
  - handshake latency
  - CPU utilization
  - quantum-resistant security
---

The rapid advances in quantum computing pose a threat to classical cryptographic schemes such as Elliptic Curve Cryptography (ECC) and RSA. In the 5G user plane, the N3 interface between the gNodeB (gNB) and the User Plane Function (UPF) typically relies on IPsec for security, which often suffers from deployment challenges, including limited flexibility and significant performance overhead. To overcome both the quantum threat and these challenges, we propose a quantum-resistant security layer by integrating the Post-Quantum Datagram Transport Layer Security (PQ-DTLS) 1.3 protocol into the 5G N3 interface. The proposed solution supports hybrid key exchange schemes that combine classical key exchange and Post-Quantum Key Encapsulation Mechanisms (PQ-KEM), ensuring confidentiality against both classical and quantum adversaries. Benchmarks of key exchange schemes show that ML-KEM-512 and X25519 achieve the minimum DTLS handshake latency of only 2.5 ms. Moreover, ML-KEM-512 exhibits the lowest CPU utilization time of 1.32 ms. Furthermore, the proposed solution maintains throughput and RTT comparable to the lightweight WireGuard protocol. Finally, we provide a formal security analysis of the hybrid key exchange, demonstrating its robustness against both classical attacks and future quantum "Harvest Now, Decrypt Later" threats.
