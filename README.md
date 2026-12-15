# Practical Cryptography and Secure File Protection Lab

A hands-on cybersecurity portfolio project demonstrating cryptographic techniques for protecting sensitive information, securing keys, verifying file integrity, and authenticating digital messages using OpenSSL.

**Author:** Mycolee SecureTech  
**Platform:** Kali Linux  
**Tool:** OpenSSL 3.6.2  
**Project Exercises:** 15

## Project Overview

This laboratory explores practical applications of symmetric encryption, asymmetric encryption, password-based key derivation, hashing, digital signatures, and hybrid encryption.

The exercises were completed using OpenSSL commands in a Kali Linux environment, with verification results and screenshots documented throughout the project.

## Learning Objectives

- Understand symmetric and asymmetric cryptography.
- Generate and protect cryptographic keys.
- Encrypt and decrypt files using AES-256-CBC.
- Apply PBKDF2 for password-based key derivation.
- Generate and use RSA public and private keys.
- Compare RSA-2048 and RSA-3072.
- Understand RSA padding methods.
- Generate and verify SHA-256 hashes.
- Detect unauthorized file modifications.
- Create and verify RSA digital signatures.
- Implement hybrid AES and RSA encryption.
- Assess cryptographic security controls and limitations.

## Completed Exercises

| No. | Exercise |
|---:|---|
| 01 | Laboratory Setup and OpenSSL Verification |
| 02 | Secure Random Key Generation |
| 03 | AES-256-CBC Encryption |
| 04 | AES-256-CBC Decryption and File Recovery |
| 05 | Password-Based Encryption Using PBKDF2 |
| 06 | RSA Private and Public Key Generation |
| 07 | RSA Public-Key Encryption |
| 08 | RSA Private-Key Decryption |
| 09 | RSA Padding and Key Security |
| 10 | SHA-256 Hashing and File Integrity Verification |
| 11 | File Integrity and Tampering Detection |
| 12 | RSA Digital Signature Generation |
| 13 | RSA Digital Signature Verification |
| 14 | Hybrid AES and RSA Encryption |
| 15 | Security Assessment and Final Verification |

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Kali Linux | Laboratory environment |
| OpenSSL | Cryptographic operations |
| AES-256-CBC | Symmetric encryption |
| PBKDF2 | Password-based key derivation |
| RSA-2048 / RSA-3072 | Public-key cryptography |
| RSA-OAEP | RSA encryption padding |
| SHA-256 | Hashing and integrity verification |
| Linux terminal | Command execution and file management |

## Key Results

- Successfully encrypted and recovered files using AES-256-CBC.
- Generated and validated RSA-2048 and RSA-3072 key pairs.
- Tested RSA-OAEP and PKCS#1 v1.5 padding.
- Detected file modifications using SHA-256 comparisons.
- Verified an original RSA digital signature and rejected a tampered message.
- Successfully completed hybrid encryption using AES-256 and RSA-OAEP.
- Completed final security verification of the laboratory.

## Repository Structure

```text
practical-cryptography-secure-file-protection-lab/
│
├── documentation/
│   ├── exercise-01-...
│   ├── exercise-02-...
│   └── exercise-15-security-assessment.md
│
├── screenshots/
│   └── final-cryptography-security-verification.png
│
└── README.md
```

The documentation folder contains the exercise write-ups, while the screenshots folder contains practical evidence captured during the laboratory.

## Security Considerations

This project also demonstrates important cryptographic limitations:

- AES-CBC does not provide built-in authentication; AES-GCM is recommended for many new applications.
- A plain SHA-256 hash does not prove the identity of a file's creator.
- Private keys and secret encryption material must be protected.
- Trusted checksums must be stored securely.

## Final Verification Evidence

![Final Cryptography Security Verification](screenshots/final-cryptography-security-verification.png)

The final verification confirmed valid RSA private keys, successful digital signature verification, successful hybrid encryption recovery, and a passing SHA-256 checksum.

## Project Outcome

Completing these 15 exercises strengthened practical knowledge of cryptography, secure file protection, key management, integrity verification, and digital authentication.

**GitHub Organization:** `mycolee-securetech`  
**Career Focus:** Cybersecurity Student | SOC Analyst in Training
