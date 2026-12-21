# `rattle-mlkem`

**NIST FIPS 203** Post-Quantum Module-Lattice Key-Encapsulation Mechanism (**`ML-KEM-512`**, **`ML-KEM-768`**, **`ML-KEM-1024`**) and IETF **`X25519MLKEM768`** hybrid key exchange written in 100% pure Rattle.

## Features

- **Complete NIST FIPS 203 Arithmetic**: Ring $R_q = \mathbb{Z}_{3329}[X]/(X^{256}+1)$, 128-point forward/inverse Number-Theoretic Transform (`NTT` / `InvNTT` with $\zeta = 17$), `MultiplyNTTs` (`BaseCaseMultiply`), `SampleNTT` (`SHAKE128` rejection sampling), `SamplePolyCBD` (`SHAKE256` centered binomial sampling), `ByteEncode` / `ByteDecode`, and division-free constant-time `Compress` / `Decompress`.
- **All Three Standardized Parameter Sets (`ML-KEM-512`, `ML-KEM-768`, `ML-KEM-1024`)**: Deterministic key generation (`keygen_deterministic`), encapsulation (`encaps_deterministic`) with §7.2 encapsulation-key modulus validation, and IND-CCA2 decapsulation (`decaps`) with §7.3 hash validation and constant-time `SHAKE256(z || c)` implicit rejection — verified bit-for-bit against official NIST ACVP FIPS 203 test vectors.
- **Hybrid `X25519MLKEM768`**: Combines `ML-KEM-768` (`1184`-byte `ek`, `1088`-byte `ct`) with `X25519` ECDH (`32`-byte share) per `draft-ietf-tls-ecdhe-mlkem`, deriving both the raw 64-byte concatenated TLS 1.3 secret and a domain-separated 32-byte `SHA3-256` hybrid shared key.

## License

Apache-2.0
