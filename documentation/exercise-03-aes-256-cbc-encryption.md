# Exercise 3: Symmetric Encryption Using AES-256-CBC

**Project:** Practical Cryptography and Secure File Protection Lab  
**Author:** Mycolee SecureTech

## 1. Introduction

Symmetric encryption is a cryptographic method that uses the same secret key for both encryption and decryption.

In this exercise, OpenSSL was used to encrypt a sample confidential message using AES-256-CBC.

AES (Advanced Encryption Standard) is widely used to protect sensitive information. AES-256 uses a 256-bit encryption key.

## 2. Objectives

- Understand symmetric encryption.
- Create a sample plaintext file.
- Encrypt the file using AES-256-CBC.
- Apply PBKDF2 key derivation.
- Verify the encrypted output.
- Inspect the encrypted file's salt header.
- Restrict access to the original and encrypted files.

## 3. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Cryptography Tool | OpenSSL 3.6.2 |
| Encryption Algorithm | AES-256-CBC |
| Key Derivation | PBKDF2 |
| Iterations | 200,000 |
| Digest | SHA-256 |
| File Storage | Kali temporary directory (`/tmp`) |

## 4. Creating the Sample Plaintext File

The following command created a sample confidential message:

```bash
echo "This is a confidential message created for my AES-256 encryption laboratory. Only an authorized person with the correct secret key should be able to recover this information." > /tmp/cryptography-lab-message.txt
```

The file was checked using:

```bash
cat /tmp/cryptography-lab-message.txt
```

The original message was displayed successfully.

## 5. AES-256-CBC Encryption

The sample message was encrypted using the following command:

```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -iter 200000 -md sha256 -in /tmp/cryptography-lab-message.txt -out /tmp/cryptography-lab-encrypted.bin -pass file:/tmp/cryptography-lab-secret.key
```

### Explanation of the command

| Option | Purpose |
|---|---|
| `enc` | Invokes OpenSSL encryption functionality |
| `-aes-256-cbc` | Selects AES-256-CBC |
| `-salt` | Adds a random salt |
| `-pbkdf2` | Uses PBKDF2 for key derivation |
| `-iter 200000` | Sets 200,000 derivation iterations |
| `-md sha256` | Uses SHA-256 in key derivation |
| `-in` | Specifies the plaintext input file |
| `-out` | Specifies the encrypted output file |
| `-pass file:` | Reads the passphrase from the temporary key file |

The command completed without errors.

The Base64-encoded random value generated in Exercise 2 was used as the passphrase. OpenSSL derives the AES encryption key from this passphrase using PBKDF2.

## 6. Verifying the Encrypted File

The encrypted file was checked using:

```bash
ls -lh /tmp/cryptography-lab-encrypted.bin
```

**Observed result:**

```text
-rw-rw-r-- 1 abayomi abayomi 192 Dec 15 13:37 /tmp/cryptography-lab-encrypted.bin
```

The encrypted file was successfully created with a size of 192 bytes.

The file type was also checked using:

```bash
file /tmp/cryptography-lab-encrypted.bin
```

**Observed result:**

```text
/tmp/cryptography-lab-encrypted.bin: openssl enc'd data with salted password
```

This confirmed that the output was recognized as OpenSSL encrypted data.

## 7. Inspecting the Salt Header

The first 16 bytes of the encrypted file were inspected using:

```bash
xxd -l 16 /tmp/cryptography-lab-encrypted.bin
```

**Observed output:**

```text
00000000: 5361 6c74 6564 5f5f 277c dd22 0a90 6d09
```

The hexadecimal sequence `53 61 6c 74 65 64 5f5f` represents the text `Salted__`.

This confirms the presence of OpenSSL's salted file format header.

## 8. Securing File Permissions

The original and encrypted files were restricted using:

```bash
chmod 600 /tmp/cryptography-lab-message.txt /tmp/cryptography-lab-encrypted.bin
```

Permissions were verified with:

```bash
stat -c "Permissions: %a | File: %n" /tmp/cryptography-lab-message.txt /tmp/cryptography-lab-encrypted.bin
```

**Observed results:**

```text
Permissions: 600 | File: /tmp/cryptography-lab-message.txt
Permissions: 600 | File: /tmp/cryptography-lab-encrypted.bin
```

Permission `600` allows only the file owner to read and write the files.

## 9. Screenshot Evidence

### AES-256-CBC Encryption and Verification

The screenshot below provides practical evidence of the original message, encrypted file, OpenSSL file type, salt header, and file permissions.

![AES-256-CBC Encryption Evidence](../screenshots/aes-256-cbc-encryption.png)

## 10. Security Considerations

- Secret keys and passphrases must remain confidential.
- PBKDF2 was used instead of OpenSSL's older default key derivation method.
- A random salt helps prevent identical passphrases from producing identical derived keys.
- File permissions were restricted to protect the sample data.
- AES-CBC provides confidentiality but does not independently authenticate encrypted data or detect tampering. An authenticated encryption mode such as AES-GCM or a separate authentication mechanism is needed for integrity protection.
- The temporary working files are not permanent project storage.

## 11. Conclusion

AES-256-CBC symmetric encryption was successfully performed using OpenSSL.

A sample plaintext message was created and encrypted using PBKDF2 with 200,000 iterations and SHA-256. The encrypted output, salted file format, and file permissions were verified.

This exercise demonstrated how symmetric encryption protects readable information and established the foundation for the next exercise: decrypting the encrypted file and recovering the original message.

**Project Author:** Mycolee SecureTech
