# TryHackme

TryHackMe: Cryptography Basics

**Date:** 28-11-2026
**Room Link:** [https://tryhackme.com/room/cryptographybasics](https://tryhackme.com/room/cryptographybasics)

**Category:** Cryptography / Security Fundamentals

---

## 🎯 Summary

Learning the core principles of cryptography and symmetric encryption, including why cryptography is essential for data protection, converting plaintext to ciphertext, historical substitution ciphers, symmetric vs. asymmetric encryption types, and foundational cryptographic mathematics (XOR and Modulo).

---

## 🔑 Key Concepts & Notes

1. **Cryptography:** The practice and study of techniques for secure communication in the presence of adversaries, ensuring Confidentiality, Integrity, and Authentication.
2. **Plaintext & Ciphertext:** Plaintext is readable, unencrypted data; Ciphertext is the scrambled, unreadable output produced after applying an encryption algorithm (cipher) and a key.
3. **Historical Ciphers:** Early encryption methods like the Caesar Cipher (shifting letters by a fixed key) that demonstrate substitution principles but are easily broken today.
4. **Symmetric vs. Asymmetric Encryption:** Symmetric encryption uses a single shared secret key for both encryption and decryption (e.g., AES, DES), whereas Asymmetric encryption uses a mathematically linked Public and Private key pair (e.g., RSA, ECC).
5. **Basic Cryptographic Math:** Fundamental operations like Modulo (`%` — finding the remainder after division) and XOR (`⊕` — bitwise exclusive OR) form the backbone of modern cryptographic algorithms.

---

## 🛠️ Ciphers, Algorithms & Math Operations

| Concept / Algorithm | Type / Formula | Description (কাজের বিবরণ) |
| --- | --- | --- |
| Caesar Cipher | $E(x) = (x + n) \pmod{26}$ | Historical shift cipher replacing each letter by a fixed number of positions |
| Symmetric Encryption | AES, ChaCha20, DES | Uses the same shared key to encrypt and decrypt data (fast for bulk data) |
| Asymmetric Encryption | RSA, Diffie-Hellman, ECC | Uses a Public Key to encrypt and a Private Key to decrypt |
| XOR Operation ($\oplus$) | `A ^ B = C`, `C ^ B = A` | Bitwise operation returning `1` only when inputs differ; reversible with the same key |
| Modulo Operation ($\pmod{n}$) | `a mod n` | Returns the remainder when `a` is divided by `n` (essential for clock-style wrap-around math) |

---

## 🚩 Flag / Lab Solution Notes

- **Task 1 (Introduction):** Read the room overview introducing cryptography and symmetric encryption fundamentals.
- **Task 2 (Importance of Cryptography):**
    - Explored real-world scenarios where encryption protects sensitive communications, banking transactions, and stored credentials.
- **Task 3 (Plaintext to Ciphertext):**
    - Reviewed core terminology: Plaintext, Cipher, Encryption, Key, Ciphertext, and Decryption.
- **Task 4 (Historical Ciphers):**
    - Practiced decrypting a Caesar Cipher message by shifting alphabet characters back by the given key value to uncover the flag.
- **Task 5 (Types of Encryption):**
    - Compared Symmetric encryption (single shared key, high speed) with Asymmetric encryption (public/private key pair, secure key exchange).
- **Task 6 (Basic Math):**
    - Solved modulo arithmetic problems (`a % n`) and bitwise XOR operations (`^`) used in cryptographic transformations.
- **Task 7 (Summary):** Completed the Cryptography Basics room overview[cite: 36, 37].

---

## 💡 What I Learned

- How plaintext is transformed into ciphertext using ciphers and cryptographic keys.
- The mechanics and weaknesses of historical substitution ciphers like the Caesar Cipher.
- The fundamental differences between Symmetric and Asymmetric encryption, along with how Modulo and XOR math power encryption algorithms.