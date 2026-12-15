# Exercise 9 — RSA Padding and Key Security

## 1. Introduction

In this exercise, I explored RSA encryption padding methods and examined how RSA key sizes affect security and ciphertext size.

I tested two RSA padding methods:

- RSA-OAEP with SHA-256.
- RSA PKCS#1 v1.5.

I also compared 2048-bit and 3072-bit RSA keys using OpenSSL.

## 2. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Cryptographic Tool | OpenSSL |
| OpenSSL Version | 3.6.2 |
| RSA Key Sizes | 2048-bit and 3072-bit |
| Encryption Algorithm | RSA |
| OAEP Hash | SHA-256 |
| Interface | Linux Terminal |

## 3. Learning Objectives

The objectives of this exercise were to:

1. Understand why padding is required in RSA encryption.
2. Compare RSA-OAEP and PKCS#1 v1.5 padding.
3. Encrypt and decrypt a test message using both padding methods.
4. Compare 2048-bit and 3072-bit RSA keys.
5. Verify successful decryption using file comparison and SHA-256 hashes.
6. Understand basic RSA private-key security practices.

## 4. Understanding RSA Padding

RSA padding prepares plaintext before RSA encryption. It provides the structure and security properties required for safe RSA encryption.

### RSA-OAEP

OAEP stands for Optimal Asymmetric Encryption Padding.

It is a modern padding scheme recommended for new RSA encryption applications.

In this exercise, I used SHA-256 for both the OAEP hash and MGF1 hash.

### RSA PKCS#1 v1.5

PKCS#1 v1.5 is an older RSA encryption padding scheme.

It is still supported in many systems, but implementations must handle decryption errors carefully because poorly designed systems can expose padding-oracle vulnerabilities.

**Security observation:** OAEP is the preferred option for new RSA encryption implementations.

## 5. RSA Test Message

I created a test message in Kali Linux:

```bash
echo "RSA OAEP padding test using SHA-256." > ~/cryptography-lab/rsa-padding-test.txt
```

The same message was used to test both padding methods and the larger RSA key.

## 6. RSA-OAEP Encryption and Decryption

### Encryption

I encrypted the test message using the RSA public key and OAEP with SHA-256.

```bash
openssl pkeyutl -encrypt \
-pubin \
-inkey ~/cryptography-lab/cryptography-rsa-public.pem \
-in ~/cryptography-lab/rsa-padding-test.txt \
-out ~/cryptography-lab/rsa-padding-oaep-encrypted.bin \
-pkeyopt rsa_padding_mode:oaep \
-pkeyopt rsa_oaep_md:sha256 \
-pkeyopt rsa_mgf1_md:sha256
```

### Decryption

I decrypted the encrypted file using the matching RSA private key.

```bash
openssl pkeyutl -decrypt \
-inkey ~/cryptography-lab/cryptography-rsa-private.pem \
-in ~/cryptography-lab/rsa-padding-oaep-encrypted.bin \
-out ~/cryptography-lab/rsa-padding-oaep-decrypted.txt \
-pkeyopt rsa_padding_mode:oaep \
-pkeyopt rsa_oaep_md:sha256 \
-pkeyopt rsa_mgf1_md:sha256
```

### Verification

I compared the original message with the decrypted message:

```bash
cmp -s ~/cryptography-lab/rsa-padding-test.txt ~/cryptography-lab/rsa-padding-oaep-decrypted.txt
```

**Result:** The files matched successfully. RSA-OAEP encryption and decryption worked as expected.

## 7. RSA PKCS#1 v1.5 Encryption and Decryption

I also tested the older PKCS#1 v1.5 padding method.

### Encryption

```bash
openssl pkeyutl -encrypt \
-pubin \
-inkey ~/cryptography-lab/cryptography-rsa-public.pem \
-in ~/cryptography-lab/rsa-padding-test.txt \
-out ~/cryptography-lab/rsa-padding-v15-encrypted.bin \
-pkeyopt rsa_padding_mode:pkcs1
```

### Decryption

```bash
openssl pkeyutl -decrypt \
-inkey ~/cryptography-lab/cryptography-rsa-private.pem \
-in ~/cryptography-lab/rsa-padding-v15-encrypted.bin \
-out ~/cryptography-lab/rsa-padding-v15-decrypted.txt \
-pkeyopt rsa_padding_mode:pkcs1
```

### Verification

```bash
cmp -s ~/cryptography-lab/rsa-padding-test.txt ~/cryptography-lab/rsa-padding-v15-decrypted.txt
```

**Result:** The original and decrypted files matched successfully.

This confirmed that PKCS#1 v1.5 encryption and decryption also worked in the lab.

## 8. SHA-256 Hash Verification

I used SHA-256 to verify that the original message and decrypted files contained identical data.

```bash
sha256sum \
~/cryptography-lab/rsa-padding-test.txt \
~/cryptography-lab/rsa-padding-v15-decrypted.txt
```

The SHA-256 hash for both files was:

```text
22204c45ba03bb25f84009890a0a2530736801c0922ecccfe21616ceccd4ca9d
```

**Result:** Both files produced the same SHA-256 hash.

The OAEP decrypted file was also verified to match the original file.

## 9. RSA 2048-bit and 3072-bit Key Comparison

I compared two RSA key sizes.

- RSA 2048-bit
- RSA 3072-bit

The 3072-bit private key was generated with:

```bash
openssl genpkey -algorithm RSA -aes-256-cbc \
-pkeyopt rsa_keygen_bits:3072 \
-out ~/cryptography-lab/rsa-3072-private.pem
```

I extracted its public key:

```bash
openssl pkey \
-in ~/cryptography-lab/rsa-3072-private.pem \
-pubout \
-out ~/cryptography-lab/rsa-3072-public.pem
```

### RSA 3072-bit OAEP Encryption

```bash
openssl pkeyutl -encrypt \
-pubin \
-inkey ~/cryptography-lab/rsa-3072-public.pem \
-in ~/cryptography-lab/rsa-padding-test.txt \
-out ~/cryptography-lab/rsa-3072-encrypted.bin \
-pkeyopt rsa_padding_mode:oaep \
-pkeyopt rsa_oaep_md:sha256 \
-pkeyopt rsa_mgf1_md:sha256
```

### RSA 3072-bit OAEP Decryption

```bash
openssl pkeyutl -decrypt \
-inkey ~/cryptography-lab/rsa-3072-private.pem \
-in ~/cryptography-lab/rsa-3072-encrypted.bin \
-out ~/cryptography-lab/rsa-3072-decrypted.txt \
-pkeyopt rsa_padding_mode:oaep \
-pkeyopt rsa_oaep_md:sha256 \
-pkeyopt rsa_mgf1_md:sha256
```

**Result:** RSA 3072-bit encryption and decryption completed successfully, and the decrypted file matched the original.

### Key Size and Ciphertext Comparison

| RSA Key Size | Ciphertext Size |
|---|---:|
| 2048-bit | 256 bytes |
| 3072-bit | 384 bytes |

A larger RSA key produces a larger ciphertext and generally requires more processing.

RSA 2048-bit remains a widely used security baseline, while RSA 3072-bit provides a higher security margin. The appropriate key size depends on the application's security requirements and applicable standards.

## 10. Private-Key Security and File Permissions

I checked the permissions of the RSA private and public key files.

| File | Permission | Purpose |
|---|---|---|
| `cryptography-rsa-private.pem` | 600 | Private key |
| `cryptography-rsa-public.pem` | 644 | Public key |
| `rsa-3072-private.pem` | 600 | Private key |
| `rsa-3072-public.pem` | 644 | Public key |

Private keys were protected with restrictive permissions so that only the file owner could read and modify them.

The private keys were also encrypted with AES-256-CBC protection.

**Important security practices:**

- Never share or publish private keys.
- Protect private-key passphrases.
- Restrict access to private-key files.
- Use OAEP for new RSA encryption applications.
- Keep cryptographic software updated.
- Use secure key storage and backups.

## 11. Practical Results

The following checks were completed successfully:

| Test | Result |
|---|---|
| OpenSSL version check | Passed |
| RSA 2048-bit key verification | Passed |
| RSA 3072-bit key verification | Passed |
| RSA-OAEP encryption and decryption | Passed |
| RSA PKCS#1 v1.5 encryption and decryption | Passed |
| SHA-256 hash comparison | Passed |
| RSA 3072-bit encryption and decryption | Passed |
| Ciphertext size comparison | Passed |
| Private-key permission verification | Passed |

## 12. Screenshot Evidence

The screenshot below shows the final practical verification results for Exercise 9.

![RSA Padding and Key Security Verification](../screenshots/rsa-padding-and-key-security-verification.png)

## 13. Security Lessons Learned

From this exercise, I learned that:

1. RSA padding is important for secure RSA encryption.
2. OAEP with SHA-256 is preferred for new RSA encryption applications.
3. Older padding schemes such as PKCS#1 v1.5 require careful implementation.
4. RSA key size affects security strength, processing requirements, and ciphertext size.
5. Private keys must be protected using strong access controls and secure passphrases.
6. SHA-256 can help verify whether decrypted data matches the original data.

I also learned that RSA is not designed to encrypt large files directly. In practical systems, hybrid encryption is commonly used: AES encrypts the data, while RSA protects the AES key.

## 14. Conclusion

Exercise 9 was successfully completed.

I tested RSA-OAEP and PKCS#1 v1.5 padding, verified successful encryption and decryption, compared RSA 2048-bit and 3072-bit keys, checked ciphertext sizes, and reviewed private-key permissions.

This exercise improved my understanding of RSA encryption security, padding schemes, key management, and secure cryptographic practices.

**Project:** Practical Cryptography and Secure File Protection Lab  
**Author:** Mycolee SecureTech  
**Role:** Cybersecurity Student | SOC Analyst in Training
