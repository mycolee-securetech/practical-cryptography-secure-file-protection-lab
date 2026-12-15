# Exercise 5: Password-Based Encryption and PBKDF2

## 1. Introduction

This exercise demonstrates password-based encryption using OpenSSL and the Password-Based Key Derivation Function 2 (PBKDF2).

PBKDF2 helps derive cryptographic key material from a password or passphrase. It uses a salt and repeated processing to make password-based key derivation more computationally expensive.

## 2. Objectives

- Understand the purpose of PBKDF2.
- Generate a secure random demonstration password.
- Encrypt a file using AES-256-CBC and PBKDF2.
- Understand the purpose of a salt and iteration count.
- Decrypt the encrypted file.
- Verify that the recovered file matches the original.

## 3. Practical Implementation

### Step 1: Create a demonstration message

A sample plaintext file was created to demonstrate password-based encryption.

### Step 2: Generate a random password

OpenSSL generated a random password using:

`openssl rand -hex 24`

The password was stored in a protected temporary file with permissions set to `600`.

**Note:** The password itself is intentionally excluded from this documentation.

### Step 3: Encrypt the file

The demonstration file was encrypted using AES-256-CBC with PBKDF2, 200,000 iterations, and SHA-256 as the digest.

The encryption command used was:

`openssl enc -aes-256-cbc -salt -pbkdf2 -iter 200000 -md sha256 -in /tmp/cryptography-pbkdf2-demo.txt -out /tmp/cryptography-pbkdf2-demo.enc -pass file:/tmp/cryptography-pbkdf2-password.txt`

The encryption completed successfully.

### Step 4: Verify the encrypted file

The encrypted output was inspected using `ls`, `file`, and `xxd`.

The file was identified as OpenSSL encrypted data with a salted password. Its header contained the `Salted__` marker.

### Step 5: Decrypt the file

The encrypted file was decrypted using the same password file and matching PBKDF2 settings.

The recovered plaintext matched the original demonstration message.

### Step 6: Verify file integrity

The original and recovered files were compared using `cmp`.

The comparison returned:

`SUCCESS: Original and recovered files are identical.`

Their SHA-256 hashes also matched:

`d02575f7ee625ef8c5fca1330d1f9e8d3958e366c8789cba6a3e94924178de60`

This confirms that the recovered file was byte-for-byte identical to the original.

## 4. Understanding PBKDF2

PBKDF2 is a key derivation function, not an encryption algorithm.

In this exercise:

- **PBKDF2:** Derives key material from the password and salt.
- **Salt:** A value used during key derivation. It is not a secret and helps prevent identical passwords from automatically producing identical derived keys.
- **Iteration count:** The derivation was repeated 200,000 times, increasing the computational work required.
- **SHA-256:** Used as the PBKDF2 pseudorandom function digest.
- **AES-256-CBC:** The actual symmetric encryption algorithm.

The salt is stored in the OpenSSL encrypted file format, which uses the `Salted__` header.

## 5. File Permissions and Security

Sensitive temporary files were protected using Linux file permissions set to `600`.

This restricts access to the file owner for reading and writing.

The demonstration password was kept private and was not uploaded to GitHub.

## 6. Evidence Screenshot

The screenshot below shows the original message, encrypted file information, recovered message, file comparison, matching SHA-256 hashes, and recovered file permissions.

![Password-Based Encryption Using PBKDF2](../screenshots/pbkdf2-password-based-encryption.png)

## 7. Conclusion

This exercise demonstrated how PBKDF2 works with AES-256-CBC to provide password-based file encryption.

The encrypted file was successfully decrypted, and both the file comparison and SHA-256 checks confirmed that the recovered content was identical to the original.

This practical exercise strengthened my understanding of password-based key derivation, salts, iteration counts, symmetric encryption, and secure file handling.

**Project:** Practical Cryptography and Secure File Protection Lab  
**Author:** Mycolee SecureTech
