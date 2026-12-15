# Exercise 11: File Integrity and Tampering Detection

## 1. Objective

The objective of this exercise was to demonstrate how SHA-256 checksums can detect unauthorized changes to files.

I created a copy of an original file, modified the copy, and compared their SHA-256 hashes to identify the change.

## 2. Lab Environment

- Operating System: Kali Linux
- Cryptography Tool: OpenSSL
- OpenSSL Version: 3.6.2
- Hash Algorithm: SHA-256
- Working Directory: `~/cryptography-lab`

## 3. Original File and Baseline Hash

The original file was:

`sha256-original.txt`

Its SHA-256 hash was:

```text
20136490e0e1f960a51f20c6dbabfea7c9a9cda0466650a1821a914f22da46d7
```

A trusted checksum reference was also maintained using the checksum file created in Exercise 10.

The original checksum verification returned:

```text
sha256-original.txt: OK
```

This confirmed that the original file still matched its saved checksum.

## 4. Creating a Test Copy

I created a separate copy of the original file:

```bash
cp ~/cryptography-lab/sha256-original.txt ~/cryptography-lab/tampering-test.txt
```

Initially, both files had identical SHA-256 hashes.

## 5. Simulating Unauthorized Modification

I simulated file tampering by appending an unauthorized message to the test copy:

```bash
echo "UNAUTHORIZED MODIFICATION DETECTED" >> ~/cryptography-lab/tampering-test.txt
```

The original file was not modified.

## 6. Comparing SHA-256 Hashes

After modification, the hashes were:

**Original file:**

```text
20136490e0e1f960a51f20c6dbabfea7c9a9cda0466650a1821a914f22da46d7
```

**Tampered file:**

```text
78297a175b20914b6995ce5cfdb849b9bc6d31146012152dd706ae8f5b2c0719
```

The hashes were different, demonstrating that the file contents had changed.

## 7. Tampering Detection

I compared the tampered file against the original trusted checksum reference.

The verification returned:

```text
tampering-test.txt: FAILED
```

The result confirmed that the modified file no longer matched the original checksum.

The terminal verification also confirmed:

```text
SUCCESS: Unauthorized modification detected
SUCCESS: Files are different
```

## 8. File Size Comparison

| File | Size |
|---|---:|
| Original file | 75 bytes |
| Tampered file | 110 bytes |

The increase in file size resulted from the appended unauthorized message.

## 9. Screenshot Evidence

The screenshot below shows the final practical verification, including the original and tampered hashes, checksum verification, file comparison, and file sizes.

![File Integrity and Tampering Detection](../screenshots/file-integrity-and-tampering-detection.png)

## 10. Security Lessons Learned

- SHA-256 generates a fixed-length hash representing file contents.
- Even a small file modification produces a different hash.
- Comparing a file against a trusted checksum can reveal unauthorized changes.
- A checksum does not encrypt a file or prove who created it.
- If an attacker can modify both a file and its checksum, they may replace both. The trusted checksum must therefore be protected.
- Digital signatures and message authentication codes (HMACs) provide stronger ways to verify authenticity and integrity.

## 11. Conclusion

I successfully demonstrated file integrity verification and tampering detection using SHA-256.

The original file passed checksum verification, while the modified copy failed against the trusted baseline. This exercise strengthened my understanding of cryptographic hashing and its importance in cybersecurity investigations and file integrity monitoring.
