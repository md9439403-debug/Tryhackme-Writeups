# TryHackme

# TryHackMe: Public Key Cryptography Basics

**Date:** 30-11-2026
**Room Link:** [https://tryhackme.com/room/publickeycrypto](https://tryhackme.com/room/publickeycrypto)

**Category:** Cryptography / Asymmetric Encryption

---

## 🎯 Summary

Exploring how public key ciphers work to secure modern communications, covering the practical uses of asymmetric encryption, the mathematical foundations of RSA, secure key sharing via Diffie-Hellman Key Exchange, SSH authentication, Digital Signatures and Certificates, and PGP/GPG usage.

---

## 🔑 Key Concepts & Notes

1. **Asymmetric Encryption:** Uses a mathematically linked key pair — a **Public Key** (shared openly for encrypting data or verifying signatures) and a **Private Key** (kept strictly secret for decrypting data or creating signatures).
2. **RSA (Rivest–Shamir–Adleman):** A widely used public-key cryptosystem whose security relies on the practical difficulty of factoring the product of two large prime numbers ($n = p \times q$).
3. **Diffie-Hellman Key Exchange:** A method that allows two parties to securely establish a shared secret key over an insecure public communication channel without transmitting the secret itself.
4. **Digital Signatures & Certificates:** Digital signatures verify message authenticity and integrity using the sender's private key, while SSL/TLS Certificates bind a public key to an entity's identity via a trusted Certificate Authority (CA).
5. **PGP & GPG:** Pretty Good Privacy (PGP) and GNU Privacy Guard (GPG) provide cryptographic privacy and authentication for encrypting emails, files, and signing data.

---

## 🛠️ Algorithms, Protocols & Commands

| Algorithm / Tool | Formula / Command Example | Description (কাজের বিবরণ) |
| --- | --- | --- |
| RSA Encryption / Decryption | $C = M^e \pmod{n}$, $M = C^d \pmod{n}$ | Encrypts message $M$ with public exponent $e$ and decrypts with private exponent $d$ |
| Euler's Totient Function | $\phi(n) = (p - 1)(q - 1)$ | Used in RSA key generation to compute private key $d$ from public key $e$ |
| Diffie-Hellman Exchange | $A = g^a \pmod{p}$, $S = B^a \pmod{p}$ | Establishes a shared symmetric secret $S$ over an untrusted network |
| SSH Key Generation | `ssh-keygen -t rsa -b 4096` | Generates a public/private key pair for passwordless SSH login |
| SSH Login with Key | `ssh -i id_rsa user@<IP>` | Authenticates to a remote server using a private key file |
| GPG Decrypt / Verify | `gpg --decrypt file.gpg` / `gpg --import key.asc` | Imports public keys and decrypts or verifies GPG-protected files |

---

## 🚩 Flag / Lab Solution Notes

- **Task 1 (Introduction):** Read the room overview introducing public key ciphers and their real-world applications.
- **Task 2 (Common Use of Asymmetric Encryption):**
    - Explored how asymmetric cryptography solves the key distribution problem by combining public-key key exchange with fast symmetric bulk encryption.
- **Task 3 (RSA):**
    - Practiced calculating RSA variables ($n$, $\phi(n)$, $d$) from given prime numbers ($p$, $q$) and public exponent ($e$) to decrypt ciphertext.
- **Task 4 (Diffie-Hellman Key Exchange):**
    - Worked through modular exponentiation steps to derive a shared secret key between two communicating parties.
- **Task 5 (SSH):**
    - Reviewed how SSH uses public-key challenge-response authentication (`authorized_keys` on the server vs. private key on the client) and inspected SSH private key formats.
- **Task 6 (Digital Signatures and Certificates):**
    - Understood how signing hashes proves authenticity/non-repudiation and how Certificate Authorities (CAs) validate HTTPS server identities.
- **Task 7 (PGP and GPG):**
    - Imported a GPG public key and decrypted an encrypted message file using `gpg` to retrieve the hidden flag.
- **Task 8 (Conclusion):** Completed the Public Key Cryptography Basics room overview.

---

## 💡 What I Learned

- How public and private key pairs work together to solve key distribution and authentication challenges.
- The core mathematics behind RSA key generation and Diffie-Hellman shared secret derivation.
- Practical application of asymmetric cryptography in SSH authentication, TLS certificates, and GPG file decryption.