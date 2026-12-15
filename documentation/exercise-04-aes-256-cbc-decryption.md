# Exercise 4: AES-256-CBC Decryption and File Recovery

**Project:** Practical Cryptography and Secure File Protection Lab  
**Author:** Mycolee SecureTech  
**Technology:** Kali Linux and OpenSSL 3.6.2

## 1. Objective

The objective of this exercise was to decrypt a file previously encrypted using AES-256-CBC and recover the original plaintext using the correct secret passphrase.

The exercise also verified the integrity of the recovered file by comparing it with the original file and checking their SHA-256 checksums.

## 2. AES-256-CBC Decryption

The encrypted file created in Exercise 3 was decrypted using OpenSSL and the same secret passphrase file.

**Command used:**

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -md sha256 -in /tmp/cryptography-lab-encrypted.bin -out /tmp/cryptography-lab-decrypted.txt -pass file:/tmp/cryptography-lab-secret.key
```

**Explanation:**

- `enc -d`: Performs decryption.
- `-aes-256-cbc`: Specifies the AES-256-CBC encryption algorithm.
- `-pbkdf2`: Uses Password-Based Key Derivation Function 2.
- `-iter 200000`: Specifies 200,000 PBKDF2 iterations.
- `-md sha256`: Uses SHA-256 as the derivation digest.
- `-in`: Specifies the encrypted input file.
- `-out`: Specifies the recovered plaintext file.
- `-pass file:` Supplies the same secret passphrase file used during encryption.

The decryption command completed successfully without displaying an error.

## 3. Recovered Plaintext Message

The recovered file was opened using the Linux `cat` command.

**Command:**

```bash
cat /tmp/cryptography-lab-decrypted.txt
```

**Recovered message:**

> This is a confidential message created for my AES-256 encryption laboratory. Only an authorized person with the correct secret key should be able to recover this information.

The original confidential message was successfully recovered.

## 4. Original and Decrypted File Comparison

The Linux `cmp` command was used to compare the original plaintext file and the decrypted file byte by byte.

**Command used:**

```bash
cmp -s /tmp/cryptography-lab-message.txt /tmp/cryptography-lab-decrypted.txt && echo "SUCCESS: Original and decrypted files are identical." || echo "ERROR: Files differ."
```

**Result:**

```text
SUCCESS: Original and decrypted files are identical.
```

This confirmed that the original and recovered files were exactly identical.

## 5. SHA-256 Checksum Verification

SHA-256 checksums were calculated for both files to provide additional verification.

**Command used:**

```bash
sha256sum /tmp/cryptography-lab-message.txt /tmp/cryptography-lab-decrypted.txt
```

**Results:**

| File | SHA-256 checksum |
|---|---|
| Original plaintext | `e1820f87e118e7e0258f893e30e55ffab8984b0aea06c593a48acdb65a1a9c13` |
| Decrypted plaintext | `e1820f87e118e7e0258f893e30e55ffab8984b0aea06c593a48acdb65a1a9c13` |

Both files produced the same SHA-256 hash.

This provided additional evidence that the decrypted file matched the original file.

## 6. Recovered File Permission Security

The recovered plaintext file was assigned restricted permissions.

**Command used:**

```bash
chmod 600 /tmp/cryptography-lab-decrypted.txt
```

**Verification command:**

```bash
ls -l /tmp/cryptography-lab-decrypted.txt
```

**Result:**

```text
-rw------- 1 abayomi abayomi 175 Dec 15 13:53 /tmp/cryptography-lab-decrypted.txt
```

Permission `600` means that only the file owner has read and write access.

This helps prevent unauthorized local users from accessing the recovered plaintext file.

## 7. Practical Evidence

The screenshot below contains the recovered plaintext, successful file comparison, matching SHA-256 checksums, and recovered file permissions.

![AES-256-CBC Decryption and File Recovery](../screenshots/aes-256-cbc-decryption.png)

**Screenshot filename:** `aes-256-cbc-decryption.png`

## 8. Key Learning Outcomes

Through this exercise, I learned how to:

1. Decrypt an AES-256-CBC encrypted file using OpenSSL.
2. Recover original plaintext using the correct secret passphrase.
3. Compare files byte by byte using the Linux `cmp` command.
4. Verify file equality using SHA-256 checksums.
5. Apply restricted file permissions using `chmod 600`.
6. Understand the importance of protecting recovered confidential information.

## 9. Conclusion

This exercise successfully demonstrated symmetric decryption and secure file recovery using AES-256-CBC and OpenSSL.

The decrypted file was successfully recovered and verified against the original file. Both the byte-by-byte comparison and SHA-256 checksum verification confirmed that the two files were identical.

The exercise also demonstrated the importance of restricting access to recovered plaintext files through appropriate file permissions.

**Exercise 4 Status: Successfully Completed.**

**Author:** Mycolee SecureTech  
**Project:** Practical Cryptography and Secure File Protection Lab
