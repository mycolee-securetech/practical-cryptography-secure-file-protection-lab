# Exercise 10 — SHA-256 Hashing and File Integrity Verification

## 1. Introduction

In this exercise, I explored SHA-256 hashing and learned how cryptographic hashes help verify file integrity.

I generated SHA-256 hashes for an original file and a modified copy, compared their hashes, and used a saved checksum to verify that the original file had not changed.

This exercise demonstrated how hashing can help detect unexpected file modifications.

## 2. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Cryptographic Tool | OpenSSL |
| OpenSSL Version | 3.6.2 |
| Hashing Algorithm | SHA-256 |
| Command-line Utility | `sha256sum` |
| Working Directory | `~/cryptography-lab` |

## 3. Learning Objectives

The objectives of this exercise were to:

1. Understand cryptographic hashing.
2. Generate SHA-256 hashes for files.
3. Verify hash consistency.
4. Observe how file modifications affect hash values.
5. Compare original and modified files.
6. Save a checksum for future verification.
7. Use checksum verification to detect file changes.

## 4. Understanding SHA-256

SHA-256 stands for Secure Hash Algorithm 256-bit.

It is a cryptographic hashing algorithm that takes input data of different sizes and produces a fixed-length hash value of 256 bits.

A SHA-256 hash is normally represented as 64 hexadecimal characters.

Important properties include:

- **Deterministic:** The same input produces the same hash.
- **Fixed-length output:** The output is always 256 bits.
- **One-way operation:** It is computationally infeasible to recover the original data from its hash.
- **Avalanche effect:** A small change in input produces a substantially different hash.
- **Collision resistance:** It is computationally difficult to find two different inputs that produce the same hash.

Unlike encryption, hashing does not use a decryption key to recover the original data.

## 5. Creating the Original Sample File

I created a sample text file in my Kali Linux environment.

Command:

```bash
echo "This is a sample file for SHA-256 hashing and file integrity verification." > ~/cryptography-lab/sha256-original.txt
```

The file was saved as:

`sha256-original.txt`

I displayed its contents using:

```bash
cat ~/cryptography-lab/sha256-original.txt
```

Output:

```text
This is a sample file for SHA-256 hashing and file integrity verification.
```

## 6. Generating the Original SHA-256 Hash

I used the `sha256sum` command to calculate the SHA-256 hash of the original file.

Command:

```bash
sha256sum ~/cryptography-lab/sha256-original.txt
```

Result:

```text
20136490e0e1f960a51f20c6dbabfea7c9a9cda0466650a1821a914f22da46d7
```

This hash represents the contents of the original sample file.

## 7. Verifying Hash Consistency

I generated the SHA-256 hash again without modifying the original file.

Command:

```bash
sha256sum ~/cryptography-lab/sha256-original.txt
```

The hash remained:

```text
20136490e0e1f960a51f20c6dbabfea7c9a9cda0466650a1821a914f22da46d7
```

**Result:** Both calculations produced the same hash.

This demonstrated that an unchanged file produces a consistent SHA-256 hash.

## 8. Creating a Modified File

To demonstrate how file changes affect hash values, I created a second file containing different text.

Command:

```bash
echo "This is a modified version for SHA-256 integrity testing." > ~/cryptography-lab/sha256-modified.txt
```

The new file was saved as:

`sha256-modified.txt`

## 9. Generating the Modified File Hash

I calculated the SHA-256 hash of the modified file.

Command:

```bash
sha256sum ~/cryptography-lab/sha256-modified.txt
```

Result:

```text
1fb35f1135555b2d26f5c281b8bb18f1d4f348f8840ed053b7e25330dab9bc61
```

The modified file produced a different hash from the original file.

### Hash Comparison

| File | SHA-256 Hash |
|---|---|
| Original | `20136490e0e1f960a51f20c6dbabfea7c9a9cda0466650a1821a914f22da46d7` |
| Modified | `1fb35f1135555b2d26f5c281b8bb18f1d4f348f8840ed053b7e25330dab9bc61` |

**Result:** The two files produced different SHA-256 hashes because their contents were different.

This demonstrated the avalanche effect of cryptographic hashing.

## 10. Comparing the Original and Modified Files

I used the Linux `cmp` command to compare the two files directly.

Command:

```bash
cmp ~/cryptography-lab/sha256-original.txt ~/cryptography-lab/sha256-modified.txt
```

Output:

```text
/home/abayomi/cryptography-lab/sha256-original.txt /home/abayomi/cryptography-lab/sha256-modified.txt differ: byte 11, line 1
```

**Result:** The command identified a difference between the files.

This confirmed that the original and modified files did not contain identical data.

## 11. Creating a Checksum File

I saved the original file's SHA-256 hash into a separate checksum file.

Command:

```bash
sha256sum ~/cryptography-lab/sha256-original.txt > ~/cryptography-lab/sha256-checksum.txt
```

The checksum was saved as:

`sha256-checksum.txt`

I inspected the file using:

```bash
cat ~/cryptography-lab/sha256-checksum.txt
```

Saved checksum:

```text
20136490e0e1f960a51f20c6dbabfea7c9a9cda0466650a1821a914f22da46d7  /home/abayomi/cryptography-lab/sha256-original.txt
```

## 12. Verifying the Saved Checksum

I used `sha256sum -c` to verify the original file against its saved checksum.

Command:

```bash
sha256sum -c ~/cryptography-lab/sha256-checksum.txt
```

Output:

```text
/home/abayomi/cryptography-lab/sha256-original.txt: OK
```

**Result:** Checksum verification succeeded.

This confirmed that the original file still matched the hash stored in the checksum file.

## 13. Files Created

The following files were created during this exercise:

| Filename | Size | Description |
|---|---:|---|
| `sha256-original.txt` | 75 bytes | Original sample file |
| `sha256-modified.txt` | 58 bytes | Modified sample file |
| `sha256-checksum.txt` | 117 bytes | Saved SHA-256 checksum |

All three files were confirmed present in the `~/cryptography-lab` directory.

## 14. Practical Verification Results

| Test | Result |
|---|---|
| OpenSSL version verification | Passed |
| Original SHA-256 generation | Passed |
| Hash consistency verification | Passed |
| Modified file hash generation | Passed |
| Original and modified hash comparison | Passed |
| File comparison using `cmp` | Passed |
| Checksum file creation | Passed |
| Saved checksum verification | Passed |
| File existence and size verification | Passed |

## 15. Screenshot Evidence

The screenshot below shows the final practical verification results from my Kali Linux terminal.

![SHA-256 Hashing and File Integrity Verification](../screenshots/sha256-hashing-and-integrity-verification.png)

## 16. Security Lessons Learned

From this exercise, I learned that:

1. SHA-256 produces a fixed-length 256-bit hash.
2. The same file produces the same hash when its contents remain unchanged.
3. Modifying a file changes its hash with overwhelming probability.
4. Hash comparisons can help identify unexpected file modifications.
5. Saved checksums can be used to verify files later.
6. SHA-256 is useful for file integrity monitoring and security investigations.

**Important security note:** A checksum alone does not prove that a file is authentic. If an attacker can modify both the file and its checksum, they may replace both. A trusted checksum, digital signature, or authenticated mechanism is needed for stronger assurance.

## 17. Conclusion

Exercise 10 was successfully completed.

I generated SHA-256 hashes, verified hash consistency, created a modified file, compared the resulting hashes, and successfully checked the original file against its saved checksum.

This practical exercise improved my understanding of cryptographic hashing and its importance in file integrity verification, cybersecurity investigations, and digital forensics.

**Project:** Practical Cryptography and Secure File Protection Lab  
**Author:** Mycolee SecureTech  
**Role:** Cybersecurity Student | SOC Analyst in Training
