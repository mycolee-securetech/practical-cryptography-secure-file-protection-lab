# Exercise 6: RSA Private and Public Key Generation

## 1. Introduction

This exercise demonstrates how to generate an RSA private and public key pair using OpenSSL.

RSA is an asymmetric cryptographic algorithm. It uses two mathematically related keys: a private key that must remain secret and a public key that can be shared.

## 2. Objectives

- Understand the difference between symmetric and asymmetric cryptography.
- Generate a 2048-bit RSA private key.
- Protect the private key with AES-256-CBC passphrase encryption.
- Extract the corresponding public key.
- Validate both keys.
- Apply appropriate file permissions.
- Compare public-key fingerprints to confirm that both keys belong to the same pair.

## 3. Practical Implementation

### Step 1: Generate the RSA private key

The following command generated an encrypted 2048-bit RSA private key:

`openssl genpkey -algorithm RSA -aes-256-cbc -pkeyopt rsa_keygen_bits:2048 -out /tmp/cryptography-rsa-private.pem`

A strong passphrase was entered and confirmed during generation.

The private key was saved as:

`/tmp/cryptography-rsa-private.pem`

### Step 2: Validate the private key

The private key was checked using:

`openssl pkey -in /tmp/cryptography-rsa-private.pem -check -noout`

OpenSSL returned:

`Key is valid`

### Step 3: Protect private key permissions

The private key permissions were set to `600`:

`chmod 600 /tmp/cryptography-rsa-private.pem`

This restricts reading and writing to the file owner.

### Step 4: Extract the public key

The corresponding public key was extracted using:

`openssl pkey -in /tmp/cryptography-rsa-private.pem -pubout -out /tmp/cryptography-rsa-public.pem`

The public key was saved separately.

### Step 5: Validate the public key

The public key was checked using:

`openssl pkey -pubin -in /tmp/cryptography-rsa-public.pem -pubcheck -noout`

OpenSSL returned:

`Key is valid`

### Step 6: Set public key permissions

The public key permissions were set to `644`:

`chmod 644 /tmp/cryptography-rsa-public.pem`

This allows the owner to read and write the file while other users can read it.

## 4. RSA Key Pair Fingerprint Verification

SHA-256 fingerprints were calculated from the public component of the private key and from the extracted public key.

Both fingerprints matched:

`dbd5c07946f286a107f99c3a5498cca525afd23471b43ba7d0b07d04f76cf44c`

This confirms that the extracted public key corresponds to the generated private key.

## 5. Final Verification Results

| Verification | Result |
|---|---|
| RSA private key generation | Successful |
| Private key validation | Valid |
| Private key permissions | 600 |
| Public key extraction | Successful |
| Public key validation | Valid |
| Public key permissions | 644 |
| Fingerprint comparison | Matching |

## 6. Evidence Screenshot

The screenshot below shows the generated key files, their permissions, successful key validation, and matching SHA-256 fingerprints.

![RSA Private and Public Key Generation](../screenshots/rsa-private-public-key-generation.png)

## 7. Security Considerations

- The RSA private key must remain confidential.
- The private key is protected with a passphrase.
- Private key permissions are restricted to the owner.
- The public key can be shared when needed.
- The private key and its passphrase must never be uploaded to a public GitHub repository.

The key files were created in Kali Linux's temporary `/tmp` directory for practical testing. The private key itself was not included in the project repository.

## 8. Conclusion

This exercise successfully demonstrated RSA key-pair generation using OpenSSL.

Both keys were validated, appropriate file permissions were applied, and matching SHA-256 fingerprints confirmed that the public and private keys belong to the same pair.

This practical work strengthened my understanding of asymmetric cryptography and secure key management.

**Project:** Practical Cryptography and Secure File Protection Lab  
**Author:** Mycolee SecureTech
