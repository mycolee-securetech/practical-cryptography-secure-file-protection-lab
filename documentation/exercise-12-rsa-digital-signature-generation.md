# Exercise 12: RSA Digital Signature Generation

## 1. Objective

The objective of this exercise was to generate a digital signature using RSA and SHA-256.

A digital signature helps establish the authenticity and integrity of a message. It is created using the sender's private key and can later be verified using the matching public key.

## 2. Lab Environment

- Operating System: Kali Linux
- Cryptography Tool: OpenSSL
- OpenSSL Version: 3.6.2
- Asymmetric Algorithm: RSA
- Hash Algorithm: SHA-256
- RSA Key Size: 2048 bits
- Working Directory: `~/cryptography-lab`

## 3. RSA Key Preparation

I reused the RSA key pair generated in Exercise 8.

The private key was protected with a passphrase, and both keys were checked using OpenSSL.

Private key verification:

```bash
openssl pkey -in ~/cryptography-lab/cryptography-rsa-private.pem -check -noout
```

Result:

```text
Key is valid
```

Public key verification:

```bash
openssl pkey -pubin -in ~/cryptography-lab/cryptography-rsa-public.pem -pubcheck -noout
```

Result:

```text
Key is valid
```

## 4. Creating the Message

I created a sample message to use for the digital signature exercise.

File: `digital-signature-message.txt`

Message:

```text
This is a confidential cybersecurity message protected by an RSA digital signature using SHA-256.
```

## 5. Generating the Digital Signature

I used the RSA private key to sign the message with SHA-256.

Command:

```bash
openssl dgst -sha256 \
-sign ~/cryptography-lab/cryptography-rsa-private.pem \
-out ~/cryptography-lab/digital-signature.bin \
~/cryptography-lab/digital-signature-message.txt
```

OpenSSL requested the private-key passphrase and completed the signing operation successfully.

The resulting signature was saved as:

`digital-signature.bin`

## 6. SHA-256 Message Digest

I calculated the SHA-256 digest of the original message.

Command:

```bash
openssl dgst -sha256 ~/cryptography-lab/digital-signature-message.txt
```

Result:

```text
95b1e8d03b1cdedbc20ba87e31655018bb6104e252ed4daa72b2b539f85dcbe2
```

## 7. Digital Signature File Details

The signature file was inspected using:

```bash
file ~/cryptography-lab/digital-signature.bin
ls -lh ~/cryptography-lab/digital-signature.bin
```

Results:

- File: `digital-signature.bin`
- File type: Binary data
- Size: 256 bytes

The signature size is expected because a 2048-bit RSA signature occupies 256 bytes.

## 8. File Permissions

I restricted access to the message and signature files:

```bash
chmod 600 ~/cryptography-lab/digital-signature-message.txt
chmod 600 ~/cryptography-lab/digital-signature.bin
```

Final permissions:

| File | Permissions | Size |
|---|---|---:|
| `digital-signature-message.txt` | 600 | 98 bytes |
| `digital-signature.bin` | 600 | 256 bytes |

Permission `600` means only the file owner has read and write access.

## 9. Screenshot Evidence

The screenshot below shows the final verification output, including the message, SHA-256 digest, signature file details, file size, and permissions.

![RSA Digital Signature Generation](../screenshots/rsa-digital-signature-generation.png)

## 10. Security Lessons Learned

- RSA digital signatures use a private key to create a signature.
- The corresponding public key is used to verify that signature.
- SHA-256 produces a digest of the message.
- A digital signature helps detect changes to signed content.
- Digital signatures support authenticity and integrity, but do not encrypt the original message or provide confidentiality.
- The private key must be protected because anyone who obtains it may be able to create signatures in the owner's name.

## 11. Conclusion

I successfully generated an RSA digital signature using OpenSSL 3.6.2 and SHA-256.

The signature was created using my protected RSA private key and saved as a 256-byte binary file.

This exercise improved my understanding of public-key cryptography, message hashing, and digital signatures.

Signature verification and tampering tests will be performed in Exercise 13.
