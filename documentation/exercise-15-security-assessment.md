# Practical Cryptography and Secure File Protection Lab

## Final Project Report

**Author:** Mycolee SecureTech  
**Project:** Practical Cryptography and Secure File Protection Lab  
**Platform:** Kali Linux  
**Cryptography Tool:** OpenSSL 3.6.2

## 1. Project Overview

This project demonstrates practical cryptography techniques for protecting information, securing encryption keys, verifying file integrity, and authenticating digital messages.

The exercises were performed using OpenSSL on Kali Linux, with practical demonstrations involving symmetric encryption, asymmetric encryption, hashing, digital signatures, and hybrid encryption.

## 2. Project Objectives

- Understand fundamental cryptographic concepts.
- Generate and protect cryptographic keys.
- Encrypt and decrypt files using AES-256-CBC.
- Understand password-based key derivation with PBKDF2.
- Generate and use RSA public and private keys.
- Compare RSA-2048 and RSA-3072.
- Understand RSA padding methods.
- Calculate and verify SHA-256 hashes.
- Detect unauthorized file modifications.
- Generate and verify RSA digital signatures.
- Implement hybrid AES and RSA encryption.
- Evaluate cryptographic security controls and limitations.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Laboratory environment |
| OpenSSL 3.6.2 | Cryptographic operations |
| RSA | Public-key cryptography |
| AES-256-CBC | Symmetric encryption |
| PBKDF2 | Password-based key derivation |
| SHA-256 | Hashing and integrity verification |
| Linux terminal | Command execution and file management |

## 4. Exercises Completed

1. Laboratory setup and OpenSSL verification.
2. Secure random key generation.
3. AES-256-CBC encryption.
4. AES-256-CBC decryption and file recovery.
5. Password-based encryption using PBKDF2.
6. RSA private and public key generation.
7. RSA public-key encryption.
8. RSA private-key decryption.
9. RSA padding and key security comparison.
10. SHA-256 hashing and file integrity verification.
11. File integrity and tampering detection.
12. RSA digital signature generation.
13. RSA digital signature verification.
14. Hybrid AES and RSA encryption.
15. Security assessment and final verification.

## 5. Key Practical Results

The laboratory successfully demonstrated:

- AES-256-CBC encryption and recovery of original plaintext.
- PBKDF2-based password key derivation.
- RSA-2048 and RSA-3072 key generation and validation.
- Successful RSA-OAEP encryption and decryption.
- Comparison of RSA-OAEP and PKCS#1 v1.5 padding.
- SHA-256 checksum generation and verification.
- Detection of modified files through hash comparison.
- Successful digital signature verification.
- Rejection of a tampered digitally signed message.
- Successful hybrid encryption using AES-256 and RSA-OAEP.

The final verification confirmed that both RSA private keys were valid, the original digital signature verified successfully, the hybrid-encrypted file was recovered correctly, and the SHA-256 checksum passed.

## 6. Final Verification Evidence

![Final Cryptography Security Verification](../screenshots/final-cryptography-security-verification.png)

The screenshot provides evidence of the final verification checks, including:

- OpenSSL version confirmation.
- RSA-2048 and RSA-3072 private-key validation.
- Original digital signature verification.
- Hybrid encryption file recovery comparison.
- SHA-256 checksum verification.

## 7. Security Lessons Learned

The project highlighted several important security principles:

- Private keys must be protected with strong passphrases and restrictive file permissions.
- Public keys can be shared, but private keys must remain confidential.
- RSA-OAEP is preferred over older RSA PKCS#1 v1.5 padding for new encryption implementations.
- SHA-256 can detect file changes when compared against a trusted checksum.
- Digital signatures provide integrity verification and authentication of the signing key.
- AES-CBC provides confidentiality but does not independently authenticate encrypted data.
- Hybrid encryption combines the efficiency of symmetric encryption with the key-sharing advantages of asymmetric cryptography.

## 8. Limitations and Recommendations

Although the laboratory successfully demonstrated the cryptographic techniques, some limitations remain:

- AES-CBC does not provide built-in authentication. AES-GCM or authenticated encryption should be preferred for production systems.
- A plain SHA-256 checksum cannot establish the identity of the person who created a file.
- Trusted checksums and private keys must be securely stored.
- Password-based encryption depends on the strength of the chosen password and appropriate key derivation settings.

## 9. Conclusion

The Practical Cryptography and Secure File Protection Lab provided hands-on experience with essential cryptographic techniques used in information security.

Through 15 exercises, I gained practical experience in encryption, decryption, key management, hashing, digital signatures, integrity verification, and hybrid encryption.

This project strengthened my understanding of how cryptography helps protect sensitive information and supports secure communication.

## 10. Portfolio

**GitHub:** `mycolee-securetech`

**Author:** Mycolee SecureTech  
**Career Focus:** Cybersecurity Student | SOC Analyst in Training
