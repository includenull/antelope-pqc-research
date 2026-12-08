# Current Cryptography in Antelope

[Home](README.md)

| Key type | Cryptography | Public key prefix | Signature prefix |
| --- | --- | --- | --- |
| K1 | ECDSA over secp256k1, also used by Bitcoin and Ethereum | `PUB_K1_` or legacy `EOS` | `SIG_K1_` |
| R1 | ECDSA over secp256r1 (NIST P-256) | `PUB_R1_` | `SIG_R1_` |
| WA | WebAuthn authenticator signatures backed by P-256 | `PUB_WA_` | `SIG_WA_` |

The public Spring source supports K1, R1 and WA account keys and stores public keys directly in account authorities. P-384 (secp384r1) is absent from the account key types, and secp384k1 is outside the SECG curve set. Vaulta's Spring-based Savanna consensus uses BLS12-381 finalizer signatures. A sufficiently capable quantum computer running Shor's algorithm could break the elliptic-curve assumptions behind both the account keys and the finalizer keys. [Spring key types](https://github.com/AntelopeIO/spring/blob/main/libraries/libfc/include/fc/crypto/public_key.hpp) · [Spring authorities](https://github.com/AntelopeIO/spring/blob/main/libraries/chain/include/eosio/chain/authority.hpp) · [SEC 2 curve parameters](https://www.secg.org/sec2-v2.pdf) · [Vaulta protocol](https://www.vaulta.com/protocol)
