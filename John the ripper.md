# TryHackme

# TryHackMe: John the Ripper: The Basics

**Date:** 04-12-2026
**Room Link:** [https://tryhackme.com/room/johntheripperbasics](https://tryhackme.com/room/johntheripperbasics)

**Category:** Cryptography / Password Cracking & Hash Analysis

---

## 🎯 Summary

Learning the fundamentals of **John the Ripper** (`john`) to crack raw password hashes, Windows NTLM authentication hashes, Linux `/etc/shadow` hashes, password-protected ZIP/RAR archives, and SSH private keys using wordlists, Single Crack mode, and custom mangling rules.

---

## 🔑 Key Concepts & Notes

1. **John the Ripper (`john`):** A fast, flexible, open-source offline password cracking tool supporting hundreds of hash and cipher types across Linux, Windows, and macOS.
2. **Cracking Modes:**
    - **Wordlist Mode:** Tests candidate passwords from a wordlist (like `rockyou.txt`) against target hashes.
    - **Single Crack Mode (`-single`):** Generates candidate passwords automatically using username/GECOS information from the hash file.
    - **Rule-Based Cracking (`-rules`):** Applies character mutations (appending numbers, symbols, capitalization) to wordlist entries via `john.conf`.
3. **System Authentication Hashes:** Cracking Windows **NTHash / NTLM** hashes (`-format=NT`) and Linux `/etc/shadow` entries by combining `/etc/passwd` and `/etc/shadow` with `unshadow`.
4. **File & Key Hash Extraction (`2john` Utilities):** Converting password-protected files (`zip2john`, `rar2john`, `ssh2john`) into hash formats that John the Ripper can crack.

---

## 🛠️ Commands, Utilities & Flags

| Tool / Flag | Syntax / Example | Description (কাজের বিবরণ) |
| --- | --- | --- |
| Basic Wordlist Crack | `john --wordlist=rockyou.txt hash.txt` | Cracks hashes using a specified wordlist |
| Specify Hash Format | `john --format=raw-md5 --wordlist=rockyou.txt hash.txt` | Explicitly defines the hash type when auto-detection needs guidance |
| Windows NTLM Crack | `john --format=NT --wordlist=rockyou.txt ntlm.txt` | Cracks Windows NTHash / NTLM authentication hashes |
| Unshadow Linux Files | `unshadow passwd.txt shadow.txt > unshadowed.txt` | Merges `/etc/passwd` and `/etc/shadow` into a crackable format for John |
| Single Crack Mode | `john --single --format=raw-sha256 hash.txt` | Uses username/metadata fields to generate targeted password guesses |
| Custom Rules | `john --wordlist=rockyou.txt --rules=KoreLogic hash.txt` | Applies word-mangling rules defined in `/etc/john/john.conf` |
| Extract ZIP / RAR Hash | `zip2john file.zip > zip.hash` / `rar2john file.rar > rar.hash` | Extracts crackable hashes from password-protected ZIP or RAR archives |
| Extract SSH Key Hash | `ssh2john id_rsa > ssh.hash` | Converts an encrypted SSH private key passphrase into a John-compatible hash |
| Show Cracked Passwords | `john --show hash.txt` | Displays previously cracked passwords stored in `john.pot` |

---

## 🚩 Flag / Lab Solution Notes

- **Task 1 (Introduction):** Read the room overview introducing John the Ripper and offline hash cracking.
- **Task 2 (Basic Terms):**
    - Reviewed core terminology including hashes, salts, dictionary attacks, brute-force, and rule-based mangling.
- **Task 3 (Setting Up Your System):**
    - Verified `john` installation, located the `rockyou.txt` wordlist (`/usr/share/wordlists/rockyou.txt`), and reviewed `2john` helper scripts.
- **Task 4 (Cracking Basic Hashes):**
    - Identified raw hash types (MD5, SHA-1, SHA-256, Whirlpool) and cracked them using `-format=` with `rockyou.txt`.
- **Task 5 (Cracking Windows Authentication Hashes):**
    - Cracked NTHash/NTLM hashes using `-format=NT` to recover Windows user passwords.
- **Task 6 (Cracking /etc/shadow Hashes):**
    - Combined `passwd` and `shadow` files using `unshadow` and cracked Linux SHA-512 (`$6$`) password hashes.
- **Task 7 (Single Crack Mode):**
    - Formatted hash files with username prefixes (`user:hash`) and used `-single` to crack passwords derived from user metadata.
- **Task 8 (Custom Rules):**
    - Added custom mangling rules inside `john.conf` (e.g., appending digits and symbols) and ran `-rules` to crack complex passwords.
- **Task 9 (Cracking Password Protected Zip Files):**
    - Used `zip2john` to extract the archive hash and cracked the ZIP password with `john`.
- **Task 10 (Cracking Password-Protected RAR Archives):**
    - Used `rar2john` to extract the RAR hash and recovered the archive password to access the flag.
- **Task 11 (Cracking SSH Keys with John):**
    - Converted a passphrase-protected `id_rsa` private key using `ssh2john` and cracked its passphrase.
- **Task 12 (Further Reading):** Completed the John the Ripper: The Basics room overview.

---

## 💡 What I Learned

- How to identify and crack raw hashes, Windows NTLM hashes, and Linux `/etc/shadow` hashes using John the Ripper.
- Leveraging `-single` crack mode and custom `john.conf` mangling rules to crack mutated passwords efficiently.
- Extracting hashes from protected ZIP archives, RAR files, and SSH private keys using `zip2john`, `rar2john`, and `ssh2john`.