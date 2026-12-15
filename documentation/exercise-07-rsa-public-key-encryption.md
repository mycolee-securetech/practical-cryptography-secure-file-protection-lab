# Exercise 7: RSA Public-Key Encryption

## 1. Introduction

This exercise demonstrates how to encrypt a confidential message using RSA public-key cryptography and OpenSSL.

RSA is an asymmetric encryption algorithm that uses a public key and a mathematically related private key.

In this exercise, the public key generated in Exercise 6 was used to encrypt a message. The corresponding private key will be used in Exercise 8 to decrypt it.

## 2. Objectives

- Create a confidential plaintext message.
- Encrypt the message using an RSA public key.
- Understand RSA-OAEP padding.
- Use SHA-256 with OAEP and MGF1.
- Verify the encrypted output.
- Understand the difference between plaintext and ciphertext.

## 3. Practical Implementation

### Step 1: Create a confidential message

A sample message was created and saved as:

`/tmp/cryptography-rsa-message.txt`

The message contained:

"This is a confidential message for my RSA public-key encryption laboratory. Only the holder of the matching private key should be able to decrypt it."

The original file size was 150 bytes.

### Step 2: Encrypt the message

The message was encrypted using the RSA public key generated in Exercise 6.

The command used was:

`openssl pkeyutl -encrypt -pubin -inkey /tmp/cryptography-rsa-public.pem -in /tmp/cryptography-rsa-message.txt -out /tmp/cryptography-rsa-encrypted.bin -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 -pkeyopt rsa_mgf1_md:sha256`

The encryption completed successfully.

### Step 3: Understand the encryption settings

The encryption used the following settings:

| Setting | Configuration |
|---|---|
| Algorithm | RSA |
| Key size | 2048 bits |
| Padding | OAEP |
| OAEP digest | SHA-256 |
| MGF1 digest | SHA-256 |

OAEP (Optimal Asymmetric Encryption Padding) adds randomized padding before RSA encryption. SHA-256 was selected for the OAEP digest and MGF1.

### Step 4: Verify the encrypted file

The encrypted output was inspected using:

- `ls -lh` to inspect the file size and permissions.
- `file` to identify the output as binary data.
- `wc -c` to calculate the exact file size.
- `xxd` to display a hexadecimal preview of the ciphertext.

The encrypted file was exactly 256 bytes.

This is expected for a 2048-bit RSA key because:

2048 bits ÷ 8 = 256 bytes.

### Step 5: Protect file permissions

The original message and encrypted output were assigned permissions of `600`.

This restricts reading and writing to the file owner.

## 4. Evidence Screenshots

### Screenshot 1: Original Message and Ciphertext

This screenshot shows the original plaintext message alongside a hexadecimal preview of the encrypted ciphertext.

![RSA Public-Key Encryption Message](../screenshots/rsa-public-key-encryption-message.png)

### Screenshot 2: Encryption Verification

This screenshot shows the encrypted file information, file size, RSA encryption settings, and final verification.

![RSA Public-Key Encryption Verification](../screenshots/rsa-public-key-encryption-verification.png)

## 5. Security Considerations

- The public key is used for encryption.
- The corresponding private key is required for decryption.
- The private key must remain confidential.
- OAEP padding with SHA-256 provides a stronger encryption padding scheme than older RSA PKCS#1 v1.5 encryption padding.
- RSA is suitable for relatively small messages, not large files. Hybrid encryption is a better approach for protecting large files.

## 6. Conclusion

This exercise successfully demonstrated RSA public-key encryption using OpenSSL.

A confidential message was encrypted using a 2048-bit RSA public key with OAEP padding, SHA-256, and MGF1-SHA-256.

The resulting ciphertext was verified as binary data with the expected 256-byte size.

The next exercise will demonstrate how the matching RSA private key decrypts the ciphertext and recovers the original message.

**Project:** Practical Cryptography and Secure File Protection Lab  
**Author:** Mycolee SecureTech
