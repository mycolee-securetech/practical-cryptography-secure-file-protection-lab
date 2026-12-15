# Exercise 14: Hybrid Encryption Using AES-256 and RSA

## 1. Introduction

This exercise demonstrates hybrid encryption by combining symmetric and asymmetric cryptography to protect a confidential message.

Hybrid encryption uses:

- **AES-256-CBC:** Encrypts and decrypts the actual message.
- **RSA-2048 with OAEP and SHA-256:** Protects the AES encryption key.
- **SHA-256:** Verifies that the recovered message matches the original.

AES is used for message encryption because it is efficient for processing data. RSA protects the AES key so that only someone with the matching private key can recover it.

## 2. Lab Environment

| Component | Details |
|---|---|
| Operating system | Kali Linux |
| Cryptographic tool | OpenSSL 3.6.2 |
| Symmetric encryption | AES-256-CBC |
| Asymmetric encryption | RSA-2048 |
| RSA padding | OAEP |
| OAEP digest | SHA-256 |
| Integrity comparison | SHA-256 and `cmp` |

## 3. Files Created

The practical exercise used the following files in `~/cryptography-lab/`:

| File | Purpose |
|---|---|
| `hybrid-encryption-message.txt` | Original plaintext |
| `hybrid-aes-key.bin` | Random 32-byte AES key |
| `hybrid-aes-iv.bin` | Random 16-byte initialization vector |
| `hybrid-encrypted-message.bin` | AES-encrypted message |
| `hybrid-aes-key-encrypted.bin` | AES key encrypted with RSA |
| `hybrid-aes-key-recovered.bin` | AES key recovered with RSA private key |
| `hybrid-decrypted-message.txt` | Recovered plaintext |

The original RSA key pair was reused from the earlier RSA exercises.

## 4. Generating the AES Key and IV

A cryptographically secure random 32-byte key was generated:

```bash
openssl rand -out ~/cryptography-lab/hybrid-aes-key.bin 32
```

A random 16-byte initialization vector was also generated:

```bash
openssl rand -out ~/cryptography-lab/hybrid-aes-iv.bin 16
```

The AES key is 256 bits, while the IV is 128 bits, matching the AES block size.

Both files were protected with owner-only permissions.

## 5. Encrypting the Message with AES-256-CBC

The original message was encrypted using AES-256-CBC:

```bash
openssl enc -aes-256-cbc \
-in ~/cryptography-lab/hybrid-encryption-message.txt \
-out ~/cryptography-lab/hybrid-encrypted-message.bin \
-K "$(xxd -p -c 256 ~/cryptography-lab/hybrid-aes-key.bin)" \
-iv "$(xxd -p -c 256 ~/cryptography-lab/hybrid-aes-iv.bin)"
```

The resulting encrypted message was 112 bytes.

The AES key and IV were supplied directly to OpenSSL. The key itself was not displayed in the verification output.

## 6. Encrypting the AES Key with RSA-OAEP

The AES key was encrypted using the recipient's RSA public key.

```bash
openssl pkeyutl -encrypt \
-pubin \
-inkey ~/cryptography-lab/cryptography-rsa-public.pem \
-in ~/cryptography-lab/hybrid-aes-key.bin \
-out ~/cryptography-lab/hybrid-aes-key-encrypted.bin \
-pkeyopt rsa_padding_mode:oaep \
-pkeyopt rsa_oaep_md:sha256 \
-pkeyopt rsa_mgf1_md:sha256
```

The encrypted AES key was 256 bytes, which is the expected ciphertext size for RSA-2048.

OAEP with SHA-256 was used as the RSA encryption padding configuration.

## 7. Recovering the AES Key with RSA

The matching RSA private key was used to decrypt the protected AES key.

```bash
openssl pkeyutl -decrypt \
-inkey ~/cryptography-lab/cryptography-rsa-private.pem \
-in ~/cryptography-lab/hybrid-aes-key-encrypted.bin \
-out ~/cryptography-lab/hybrid-aes-key-recovered.bin \
-pkeyopt rsa_padding_mode:oaep \
-pkeyopt rsa_oaep_md:sha256 \
-pkeyopt rsa_mgf1_md:sha256
```

The private-key passphrase was entered locally and was not included in the project documentation.

The recovered AES key was compared with the original:

```bash
cmp -s ~/cryptography-lab/hybrid-aes-key.bin \
~/cryptography-lab/hybrid-aes-key-recovered.bin
```

**Result:** Original and recovered AES keys matched successfully.

## 8. Decrypting the Message with the Recovered AES Key

The recovered AES key and original IV were used to decrypt the encrypted message:

```bash
openssl enc -d -aes-256-cbc \
-in ~/cryptography-lab/hybrid-encrypted-message.bin \
-out ~/cryptography-lab/hybrid-decrypted-message.txt \
-K "$(xxd -p -c 256 ~/cryptography-lab/hybrid-aes-key-recovered.bin)" \
-iv "$(xxd -p -c 256 ~/cryptography-lab/hybrid-aes-iv.bin)"
```

The original and recovered messages were compared:

```bash
cmp -s ~/cryptography-lab/hybrid-encryption-message.txt \
~/cryptography-lab/hybrid-decrypted-message.txt
```

**Result:** Original and decrypted messages matched byte-for-byte.

## 9. SHA-256 Integrity Verification

SHA-256 hashes were calculated for both files:

```bash
sha256sum \
~/cryptography-lab/hybrid-encryption-message.txt \
~/cryptography-lab/hybrid-decrypted-message.txt
```

Both files produced the same hash:

```text
be5f6ef6657327fbdf5d17ea7a5c059863549150395b9dd29ec53dbb918987c9
```

This confirms that the recovered message has the same contents as the original.

## 10. File Permissions

Sensitive files were restricted to owner-only access using `chmod 600`.

The final verification showed permissions of `600` for:

- Original AES key
- Initialization vector
- RSA-encrypted AES key
- Recovered AES key
- Original plaintext
- Encrypted message
- Decrypted plaintext

The AES key and private key must be protected carefully. The IV is not secret, but it should be stored or transmitted with the ciphertext and must be generated appropriately for each CBC encryption.

## 11. Final Verification Results

| Verification | Result |
|---|---|
| OpenSSL version | 3.6.2 |
| AES key size | 32 bytes |
| IV size | 16 bytes |
| AES-encrypted message | 112 bytes |
| RSA-encrypted AES key | 256 bytes |
| RSA AES-key recovery | Successful |
| Original and recovered AES keys | Match |
| AES message decryption | Successful |
| Original and decrypted messages | Match |
| SHA-256 comparison | Identical |
| File permissions | Restricted to owner |

## 12. Security Observations

1. AES-256 provides symmetric encryption for the message.
2. RSA-OAEP protects the AES key using the recipient's public key.
3. The corresponding private key is required to recover the AES key.
4. The AES key is separate from the RSA key pair.
5. The IV is required for CBC decryption but is not a secret key.
6. SHA-256 comparison provides evidence that the recovered file matches the original.

**Important limitation:** AES-CBC provides confidentiality but does not authenticate ciphertext. Matching hashes in this exercise verify the recovered file against the original; they do not prove that an encrypted message has not been maliciously modified in transit. Production systems should use authenticated encryption such as AES-GCM, or securely combine CBC encryption with an HMAC.

## 13. Conclusion

This exercise successfully demonstrated hybrid encryption using AES-256-CBC and RSA-2048.

The message was encrypted using AES, the AES key was protected using RSA-OAEP with SHA-256, and the matching RSA private key recovered the AES key.

The recovered key successfully decrypted the original message. Both byte-for-byte comparison and SHA-256 verification confirmed that the recovered message matched the original.

This exercise demonstrates how symmetric and asymmetric cryptography can work together to protect confidential information.

## 14. Screenshot Evidence

![Hybrid AES-256 and RSA encryption verification](../screenshots/hybrid-aes-rsa-encryption-verification.png)

