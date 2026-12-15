# Exercise 1: Cryptography Lab Setup and Environment Preparation

**Project:** Practical Cryptography and Secure File Protection Lab  
**Subtitle:** Hands-on Implementation of Symmetric Encryption, Asymmetric Encryption, Hashing, Digital Signatures and Hybrid Cryptography  
**Author:** Mycolee SecureTech  
**Tagline:** Cybersecurity Student | SOC Analyst in Training

---

## 1. Introduction

Before performing practical cryptographic operations, it is important to prepare and verify the laboratory environment.

This exercise establishes the working environment for the Practical Cryptography and Secure File Protection Lab using Kali Linux and OpenSSL.

The Windows computer will serve as the permanent storage location for project documentation, screenshots, sample files, and scripts. Kali Linux will be used only to execute practical cryptographic commands.

## 2. Objectives

The objectives of this exercise are to:

- Verify that OpenSSL is installed and working correctly.
- Identify the Kali Linux working directory.
- Check available disk space.
- Create an organized project folder structure on Windows.
- Prepare the environment for subsequent cryptographic exercises.

## 3. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Cryptography Tool | OpenSSL |
| OpenSSL Version | 3.6.2 |
| Virtualization Platform | Oracle VirtualBox |
| Permanent Project Storage | Windows Computer |

## 4. OpenSSL Installation Verification

The following command was executed in the Kali Linux terminal:

```bash
openssl version
```

**Observed output:**

```text
OpenSSL 3.6.2 7 Apr 2026
```

This confirmed that OpenSSL was installed and available for the practical cryptographic exercises.

### Screenshot 1: OpenSSL Environment Verification

The screenshot below provides evidence of the OpenSSL version, Kali Linux working directory, and available disk space.

![OpenSSL Version Verification](../screenshots/openssl-version.png)

## 5. Working Directory Verification

The following command was used to identify the current working directory:

```bash
pwd
```

**Observed output:**

```text
/home/abayomi
```

This confirmed the Kali Linux user's home directory.

## 6. Disk Space Verification

The following command was executed:

```bash
df -h ~
```

**Observed results:**

| Storage Information | Result |
|---|---|
| Total Disk Space | 47 GB |
| Used Space | 17 GB |
| Available Space | 28 GB |
| Disk Usage | 38% |

The available disk space was sufficient for the planned laboratory activities.

## 7. Windows Project Folder Structure

A permanent project directory was created on the Windows Desktop to organize all project materials.

The folder structure is:

```text
Mycolee-Cybersecurity-Projects/
└── Practical-Cryptography-Secure-File-Protection-Lab/
    ├── documentation/
    ├── final-report/
    ├── sample-files/
    ├── screenshots/
    └── scripts/
```

Each folder has a specific purpose:

- **documentation:** Exercise write-ups and technical explanations.
- **final-report:** Completed project report.
- **sample-files:** Files used for encryption and decryption experiments.
- **screenshots:** Practical evidence captured during exercises.
- **scripts:** Supporting cryptographic scripts.

### Screenshot 2: Windows Project Folder Structure

The screenshot below shows the project directory and its five subfolders.

![Windows Project Folder Structure](../screenshots/project-folder-structure.png)

## 8. Security and Storage Considerations

The Windows computer is the permanent storage location for project documentation and evidence.

Kali Linux is used as the practical execution environment.

Sensitive cryptographic materials, including private keys, secret keys, passwords, and unencrypted confidential files, must not be uploaded to a public GitHub repository.

## 9. Exercise Outcome

The following activities were successfully completed:

1. Verified OpenSSL version 3.6.2.
2. Checked the Kali Linux working directory.
3. Verified available disk space.
4. Created the permanent Windows project directory.
5. Created the five project subfolders.
6. Captured and saved two screenshots as evidence.

## 10. Conclusion

The cryptography laboratory environment has been successfully prepared.

OpenSSL was verified, the Kali Linux environment was checked, available storage was confirmed, and the permanent project folder structure was established on Windows.

The laboratory is now ready for the next exercise, which will focus on understanding cryptography and generating secure random keys.

---

**Project Author:** Mycolee SecureTech  
**Project:** Practical Cryptography and Secure File Protection Lab
