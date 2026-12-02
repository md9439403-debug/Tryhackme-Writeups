# TryHackme

TryHackMe: Hashing Basics

**Date:** 02-12-2026
**Room Link:** [https://tryhackme.com/room/hashingbasics](https://tryhackme.com/room/hashingbasics)

**Category:** Cryptography / Password Security & File Integrity

---

## 🎯 Summary

Learning the fundamentals of cryptographic hash functions, why plaintext or unsalted password storage is insecure, how salting and slow hashing algorithms protect stored credentials, recognizing different hash formats, password cracking techniques, and verifying file integrity using checksums.

---

## 🔑 Key Concepts & Notes

1. **Hash Functions:** One-way mathematical algorithms that convert input data of any size into a fixed-length string (digest), designed to be deterministic and collision-resistant (irreversible).
2. **Insecure vs. Secure Password Storage:** Storing passwords in plaintext or with fast, unsalted hashes (like raw MD5/SHA-1) leaves them vulnerable to rainbow tables and brute-force attacks; secure storage requires unique random **Salts** and computationally slow hashing algorithms (e.g., bcrypt, Argon2, PBKDF2).
3. **Recognising Password Hashes:** Identifying hash algorithms based on output character length, character set (hexadecimal vs. Base64), or modular crypt format prefixes (e.g., `$1$` for MD5, `$2a$`/`$2b$` for bcrypt, `$6$` for SHA-512).
4. **Password Cracking:** Recovering original passwords from hashes using dictionary attacks, brute-force attacks, or rule-based attacks with tools like `John the Ripper` and `Hashcat`.
5. **Hashing for Integrity Checking:** Generating and comparing cryptographic checksums (like SHA-256) to verify that downloaded files or backups have not been corrupted or tampered with.

---

## 🛠️ Algorithms, Formats & Commands

| Algorithm / Tool | Format / Command Example | Description |
| --- | --- | --- |
| MD5 (128-bit) | `md5sum file.txt` (32 hex chars) | Legacy fast hash; cryptographically broken and insecure for passwords |
| SHA-1 (160-bit) | `sha1sum file.txt` (40 hex chars) | Deprecated hash function vulnerable to collision attacks |
| SHA-256 (256-bit) | `sha256sum file.txt` (64 hex chars) | Secure SHA-2 family standard widely used for file integrity verification |
| bcrypt | `$2b$12$<22-char-salt><31-char-hash>` | Adaptive, salted, slow hashing algorithm designed specifically for passwords |
| Hash Identification | `hashid <hash>` / `hash-identifier` | Identifies potential hash algorithms from a given hash string |
| John the Ripper | `john --wordlist=rockyou.txt hash.txt` | Cracks password hashes using wordlists and mangling rules |
| Hashcat | `hashcat -m 0 -a 0 hash.txt rockyou.txt` | High-speed GPU/CPU password recovery tool (`-m` sets hash mode) |

---

## 🚩 Flag / Lab Solution Notes

- **Task 1 (Introduction):** Read the room overview introducing cryptographic hashing functions and their security applications.
- **Task 2 (Hash Functions):**
    - Explored the core properties of cryptographic hashes: fixed output size, deterministic behavior, avalanche effect, and one-way irreversibility.
- **Task 3 (Insecure Password Storage for Authentication):**
    - Analyzed why storing cleartext passwords or unsalted hashes allows attackers to compromise entire user databases instantly upon a breach.
- **Task 4 (Using Hashing for Secure Password Storage):**
    - Learned how adding a unique **Salt** defeats precomputed rainbow tables and why slow key-derivation functions (bcrypt, Argon2) mitigate high-speed cracking.
- **Task 5 (Recognising Password Hashes):**
    - Practiced identifying various hash types by analyzing digest lengths and Linux `/etc/shadow` hash prefixes (`$1$`, `$5$`, `$6$`, `$y$`).
- **Task 6 (Password Cracking):**
    - Used `john` and `hashcat` alongside wordlists (`rockyou.txt`) to crack sample hashes and retrieve hidden flags.
- **Task 7 (Hashing for Integrity Checking):**
    - Calculated file checksums using `sha256sum` and `md5sum` to detect modified/tampered files and verify official software integrity.
- **Task 8 (Conclusion):** Completed the Hashing Basics room overview.

---

## 💡 What I Learned

- How one-way hash functions differ from encryption and why they cannot be decrypted.
- Why salting and slow hashing algorithms (bcrypt/Argon2) are essential for defending stored passwords against rainbow tables and brute-force attacks.
- How to identify hash formats, crack weak password hashes using John the Ripper/Hashcat, and verify file integrity using `sha256sum`.