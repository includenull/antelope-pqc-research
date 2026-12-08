# Comparing Post-Quantum Signature Schemes

[Home](README.md)

| Scheme | Basis | NIST security category | Public key | Signature |
| --- | --- | --- | ---: | ---: |
| secp256k1 baseline (Antelope K1 payload) | Elliptic curve | ~128-bit classical security | 33 B | 65 B |
| Falcon-512 | NTRU lattice | 1 | 897 B | 666 B padded |
| Falcon-1024 | NTRU lattice | 5 | 1,793 B | 1,280 B padded |
| ML-DSA-44 | Module lattice | 2 | 1,312 B | 2,420 B |
| ML-DSA-65 | Module lattice | 3 | 1,952 B | 3,309 B |
| ML-DSA-87 | Module lattice | 5 | 2,592 B | 4,627 B |
| SLH-DSA-SHA2-128s or SLH-DSA-SHAKE-128s | Stateless hash-based | 1 | 32 B | 7,856 B |
| SLH-DSA-192s (SHA2 or SHAKE) | Stateless hash-based | 3 | 48 B | 16,224 B |

ML-DSA and SLH-DSA are finalized in FIPS 204 and 205. NIST selected Falcon for FN-DSA (FIPS 206), which remained under development with no published public draft as of 8 December 2026. The Falcon figures are padded reference sizes, and deployed variants can use other formats. The K1 figures are payload sizes. Spring adds a one-byte variant tag to each serialized K1 key or signature, producing 34 B and 66 B before any container or transaction overhead. [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) · [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) · [NIST PQC publications](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/publications) · [Falcon reference](https://falcon-sign.info/) · [Spring serialization](https://github.com/AntelopeIO/spring/blob/main/libraries/libfc/include/fc/io/raw.hpp)
