# Exercise 15: Security Assessment and Final Verification

## 1. Objective

The objective of this exercise was to review the cryptographic controls implemented throughout the Practical Cryptography and Secure File Protection Lab, identify security limitations, and perform final verification of important cryptographic operations.

## 2. Laboratory Environment

| Component | Details |
|---|---|
| Operating system | Kali Linux |
| Cryptography tool | OpenSSL 3.6.2 |
| RSA key sizes | 2048-bit and 3072-bit |
| Symmetric encryption | AES-256-CBC |
| Key derivation | PBKDF2 |
| Hash algorithm | SHA-256 |
| Digital signature | RSA with SHA-256 |

## 3. RSA Key Security Assessment

Both RSA private keys were checked using OpenSSL.

- RSA-2048 private key: `Key is valid`
- RSA-3072 private key: `Key is valid`
- Both corresponding public keys passed their validity checks.
- The public-key fingerprints matched the public components derived from their corresponding private keys.

**RSA-2048 fingerprint:**

`2588e46ece54cde26ce22c10b0c62da9630d520d7f7fbbb9209c3afb09cb9413`

**RSA-3072 fingerprint:**

`4f9e584073e3bf5c7dcbb82e2267a0a0725877644596c8e9afdaa865d79d93e4`

The private keys were protected with passphrases and restrictive file permissions. The private key files used permission `600`, while public key files used permission `644`.

## 4. Cryptographic Security Controls

The following controls were reviewed:

| Security control | Assessment |
|---|---|
| AES-256-CBC | Encryption and decryption successfully tested |
| PBKDF2 | Password-based key derivation demonstrated |
| RSA-OAEP | Public-key encryption and private-key decryption tested |
| RSA key protection | Private keys passphrase-protected |
| SHA-256 | Hash generation and checksum verification successful |
| Digital signatures | Original message verified successfully |
| Tampering detection | Modified message rejected during signature verification |
| Hybrid encryption | AES key protected using RSA-OAEP |

## 5. Final Practical Verification

The final verification produced these results:

1. OpenSSL version confirmed as 3.6.2.
2. RSA-2048 private key validation passed.
3. RSA-3072 private key validation passed.
4. Original RSA digital signature returned `Verified OK`.
5. Hybrid encryption recovery comparison passed.
6. SHA-256 checksum verification returned `OK`.

The tampered digital-signature test also produced the expected verification failure, demonstrating that the modified message did not match the original signature.

## 6. Final Verification Evidence

![Final Cryptography Security Verification](../screenshots/final-cryptography-security-verification.png)

This screenshot documents the final verification summary, including OpenSSL version, RSA key validation, digital signature verification, hybrid encryption recovery, and SHA-256 checksum verification.

## 7. Security Weaknesses Identified

- **AES-CBC:** Provides confidentiality but does not independently authenticate ciphertext. AES-GCM or another authenticated-encryption mode is recommended for production use.
- **SHA-256:** Detects changes when compared with a trusted hash, but a plain hash does not prove who created the file.
- **Private keys:** Must remain confidential and should be protected with strong passphrases and secure storage.
- **Password-based encryption:** Security depends on password strength and suitable key-derivation parameters.
- **Hybrid encryption:** The encrypted data should also be authenticated to detect unauthorized modification.

## 8. Recommendations

1. Prefer authenticated encryption such as AES-GCM for new applications.
2. Protect private keys with strong passphrases and restrictive permissions.
3. Keep trusted checksums in a protected location.
4. Use RSA-OAEP rather than legacy RSA PKCS#1 v1.5 padding for new RSA encryption implementations.
5. Maintain secure backups of important cryptographic keys.
6. Never publish private keys, secret AES keys, IV/key material intended to remain confidential, or passphrases.

## 9. Conclusion

This exercise reviewed the security controls used throughout the laboratory and confirmed that the major cryptographic operations passed their final verification tests.

The project demonstrated practical understanding of encryption, decryption, key management, hashing, digital signatures, tampering detection, and hybrid encryption.

Completing this assessment reinforced the importance of choosing appropriate cryptographic algorithms, protecting secret keys, and verifying the integrity and authenticity of information.

**Project:** Practical Cryptography and Secure File Protection Lab  
**Author:** Mycolee SecureTech
