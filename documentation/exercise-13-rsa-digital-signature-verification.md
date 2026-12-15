# Exercise 13: RSA Digital Signature Verification

## 1. Objective

The objective of this exercise was to verify an RSA digital signature using the corresponding public key and demonstrate how signature verification detects unauthorized message modifications.

I tested the original message, modified a separate copy, and verified the restored original message.

## 2. Lab Environment

- Operating System: Kali Linux
- Cryptography Tool: OpenSSL
- OpenSSL Version: 3.6.2
- Asymmetric Algorithm: RSA
- Hash Algorithm: SHA-256
- RSA Key Size: 2048 bits
- Working Directory: `~/cryptography-lab`

## 3. Files Used

The following files were created or reused:

| File | Purpose |
|---|---|
| `digital-signature-message.txt` | Original signed message |
| `digital-signature.bin` | RSA digital signature |
| `cryptography-rsa-public.pem` | Public key used for verification |
| `digital-signature-tampered.txt` | Separate modified test copy |

The original message and signature were generated in Exercise 12.

## 4. Verifying the Original Message

I used the RSA public key to verify the digital signature against the original message.

Command:

```bash
openssl dgst -sha256 \
-verify ~/cryptography-lab/cryptography-rsa-public.pem \
-signature ~/cryptography-lab/digital-signature.bin \
~/cryptography-lab/digital-signature-message.txt
```

Result:

```text
Verified OK
```

This confirmed that the signature was valid for the original message and matched the corresponding RSA public key.

## 5. Simulating Message Tampering

I created a separate copy of the original message and appended unauthorized text.

Command:

```bash
cp ~/cryptography-lab/digital-signature-message.txt ~/cryptography-lab/digital-signature-tampered.txt

echo "UNAUTHORIZED MESSAGE MODIFICATION" >> ~/cryptography-lab/digital-signature-tampered.txt
```

The original message and signature were preserved.

## 6. Verifying the Tampered Message

I attempted to verify the modified copy using the original digital signature.

Command:

```bash
openssl dgst -sha256 \
-verify ~/cryptography-lab/cryptography-rsa-public.pem \
-signature ~/cryptography-lab/digital-signature.bin \
~/cryptography-lab/digital-signature-tampered.txt
```

Result:

```text
Verification failure
```

The verification failed because the modified message no longer matched the original signed content.

This demonstrated that RSA digital signatures can detect unauthorized changes to signed messages.

## 7. Restoring and Rechecking the Original Message

I restored the original message and verified it again.

The result was:

```text
Verified OK
```

This confirmed that the original message still matched the existing digital signature.

## 8. SHA-256 Hash Verification

The original message SHA-256 digest was:

```text
95b1e8d03b1cdedbc20ba87e31655018bb6104e252ed4daa72b2b539f85dcbe2
```

This matched the digest recorded during Exercise 12.

## 9. File Sizes and Permissions

| File | Size | Permissions |
|---|---:|---|
| `digital-signature-message.txt` | 98 bytes | 600 |
| `digital-signature-tampered.txt` | 132 bytes | 600 |
| `digital-signature.bin` | 256 bytes | 600 |

The tampered copy was larger because additional text was appended.

## 10. Screenshot Evidence

The screenshot below shows the final verification results, including successful verification of the original message and rejection of the tampered copy.

![RSA Digital Signature Verification](../screenshots/rsa-digital-signature-verification.png)

## 11. Security Lessons Learned

- A digital signature can be verified using the corresponding public key.
- A valid signature confirms that the signed content has not changed since it was signed, assuming the signing key and verification key are trusted.
- Changing even a small part of the signed message causes verification to fail.
- The private key must remain confidential.
- The public key must be obtained from a trusted source so that the signer's identity can be established.
- Digital signatures provide authenticity and integrity, not message confidentiality.

## 12. Conclusion

I successfully verified an RSA digital signature using OpenSSL 3.6.2 and SHA-256.

The original message returned `Verified OK`, while the modified copy returned `Verification failure`. After restoring the original message, verification succeeded again.

This exercise demonstrated how digital signatures help protect the authenticity and integrity of digital information.
