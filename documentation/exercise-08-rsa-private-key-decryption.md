# Exercise 8: RSA Private-Key Decryption

## 1. Introduction

This exercise demonstrates how to decrypt a message encrypted with an RSA public key using its corresponding RSA private key.

RSA is an asymmetric cryptographic algorithm that uses two mathematically related keys:

- **Public key:** Used to encrypt information.
- **Private key:** Used to decrypt information.

The objective was to recover the original confidential message and verify that the decrypted file was identical to the original.

## 2. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Cryptographic Tool | OpenSSL 3.6.2 |
| Algorithm | RSA |
| RSA Key Size | 2048 bits |
| Padding Scheme | RSA-OAEP |
| OAEP Digest | SHA-256 |
| MGF1 Digest | SHA-256 |

## 3. RSA Key Preparation

After the previous temporary RSA files were cleared, a new RSA key pair was generated and stored in a persistent working directory:

`~/cryptography-lab/`

The private key was generated with AES-256-CBC protection and verified successfully.

The corresponding public key was extracted and verified.

Both public-key fingerprints matched, confirming that the public key belonged to the regenerated private key.

## 4. RSA Encrypted Message

The original message used for this exercise was:

> This is a confidential message for my RSA public-key encryption laboratory. Only the holder of the matching private key should be able to decrypt it.

The message was encrypted using the RSA public key with OAEP padding and SHA-256.

The resulting ciphertext was stored as:

`cryptography-rsa-encrypted.bin`

The encrypted file size was **256 bytes**, which is expected for a 2048-bit RSA key.

## 5. RSA Private-Key Decryption

The ciphertext was decrypted using the matching RSA private key.

The decryption operation used:

- RSA private key
- OAEP padding
- SHA-256 OAEP digest
- SHA-256 MGF1 digest

The recovered message was saved as:

`cryptography-rsa-decrypted.txt`

The original message was successfully recovered.

## 6. Exact File Comparison

The Linux `cmp` command was used to compare the original message with the decrypted message.

Command:

```bash
cmp -s ~/cryptography-lab/cryptography-rsa-message.txt ~/cryptography-lab/cryptography-rsa-decrypted.txt && echo "SUCCESS: Original and decrypted files are identical." || echo "FAILED: Files do not match."
```

Result:

```text
SUCCESS: Original and decrypted files are identical.
```

This confirmed that both files were identical byte for byte.

## 7. SHA-256 Integrity Verification

SHA-256 hashes were calculated for the original and decrypted files.

Both files produced the same hash:

```text
163a3d848eab29fa9a150bc977bcaab3508cd4ab48bd1dab8ff61b59aaefc19f
```

The matching hashes provided additional evidence that the original message was successfully recovered without changes.

## 8. File Permission Security

Appropriate Linux file permissions were applied.

| File | Permission | Purpose |
|---|---|---|
| RSA private key | 600 | Restricts access to the owner |
| RSA public key | 644 | Allows public read access |
| Original message | 600 | Protects the original file |
| Encrypted message | 600 | Restricts access to the ciphertext |
| Decrypted message | 600 | Protects recovered information |

The private key remained confidential throughout the exercise.

## 9. Practical Evidence

The following screenshot documents the successful RSA private-key decryption and verification process.

![RSA Private-Key Decryption Verification](../screenshots/rsa-private-key-decryption-verification.png)

## 10. What I Learned

Through this exercise, I learned:

1. How RSA private-key decryption works.
2. Why the matching private key is required to decrypt RSA-encrypted information.
3. How RSA-OAEP padding works with SHA-256.
4. How to recover an encrypted message using OpenSSL.
5. How to compare files byte for byte using `cmp`.
6. How to verify file contents using SHA-256 hashes.
7. Why private-key protection and file permissions are important.

## 11. Conclusion

This exercise successfully demonstrated RSA public-key encryption and private-key decryption.

The encrypted message was recovered using the matching RSA private key. Exact file comparison and SHA-256 verification confirmed that the recovered message was identical to the original.

This practical exercise strengthened my understanding of asymmetric cryptography, RSA-OAEP, private-key security, and cryptographic verification.

**Project:** Practical Cryptography and Secure File Protection Lab  
**Author:** Mycolee SecureTech  
**Focus:** Cybersecurity | Cryptography | OpenSSL | RSA
