# Module 01: Cryptography, Hashing, FIM, and GnuPG

> **Controlled Environment Notice:** Conducted inside an isolated NBCC Kali Linux lab VM (`SECS 1082 - Lab 01: Cryptography`, score: **97% / 113 of 116**). All lab passphrases and secret contents are redacted.

## Lab Objective

Validate core cryptographic concepts hands-on: fixed-length hashing, the avalanche effect, hash-based file integrity monitoring (FIM), automated SHA-512 brute-force scripting in Bash, asymmetric key lifecycle management with GnuPG (key generation, ASCII-armored export, revocation certificates, encryption, decryption, digital signatures), and risks of exposed private keyrings.

## Environment Specifics

| Component | Detail |
| :--- | :--- |
| **Platform** | Kali Linux (`VSJ_SECS1082_CYSTU216-Kali01`) |
| **Tools Used** | `md5sum`, `sha512sum`, Bash scripting, GnuPG (`gpg`), FileZilla (lab FTP), John the Ripper |
| **Test Accounts** | Local lab users `alice`, `bob`, and isolated keyring profile `mwaddams` |

## Methodology and Execution

### 1. Hashing Fundamentals and File Integrity Monitoring (FIM)
- Calculated MD5 digests (`md5sum`) for identical files (`file1`, `file2`), a slightly modified file pair (`file3`, `file4`), and a binary image (`swingline.jpg`). Confirmed identical content produces matching 32-hex-character (128-bit) digests, while a single trailing character change produces an entirely different hash (avalanche effect).
- Built a baseline hash manifest (`hashes.bak`) across five text files inside `protectedfiles/`, tampered with `file1.txt` and `file2.txt`, regenerated `hashes.txt`, and compared outputs to detect modified files.
- Analyzed FIM bypass risks: storing `hashes.txt` in the same writable directory as monitored files lets an attacker tamper with files and recompute the baseline manifest to conceal changes.

### 2. Automated SHA-512 Hash Auditing (Bash)
- Given a known prefix and two trailing digits, wrote a Bash loop using `printf '%s' ... | sha512sum` to match a target SHA-512 digest without relying on external crackers.
- Successfully matched the target digest (`<REDACTED_PASSWORD>`) and verified deterministic hashing behavior.

### 3. Asymmetric Encryption and Signatures with GnuPG
- Provisioned separate local accounts (`alice`, `bob`) and generated OpenPGP keypairs (`gpg --gen-key`), verifying new keyring storage inside `~/.gnupg/` (specifically `pubring.kbx` keybox storage and legacy `pubring.gpg` fallback).
- Generated revocation certificates (`gpg --output revoke.asc --gen-revoke <KEY_ID>`) for key compromise or forgotten passphrase recovery.
- Exported ASCII-armored public keys (`gpg --armor --export`), exchanged and imported them across accounts, encrypted a message to Bob's public key, confirmed Alice could not decrypt her own ciphertext (no matching private key), and verified successful decryption as Bob.
- Digitally signed `tobesigned.doc` as Alice (`gpg --sign`) and verified authenticity and integrity as Bob using Alice's public key.

### 4. Exposed Private Keyring Risk Analysis
- Retrieved a lab user's `.gnupg/` directory and encrypted payload from the internal lab FTP share, corrected restrictive directory permissions (`chmod 700 .gnupg`), and invoked `gpg --homedir` to demonstrate decryption once both private key material and a weak passphrase are compromised.
- Researched John the Ripper passphrase auditing workflows against exported GnuPG secret keys to quantify offline guessing risk on weak key passphrases.

## Defensive Takeaways and Remediation

- **Isolate FIM Baselines:** Store cryptographic integrity manifests on immutable, write-once, or remote centralized systems (e.g., SIEM or dedicated FIM agent) outside attacker-writable directories.
- **Upgrade Legacy Hash Algorithms:** Migrate away from MD5 for integrity verification and password storage in favor of SHA-256/SHA-512 (integrity) and Argon2id or bcrypt (passwords).
- **Protect Private Key Material:** Enforce `chmod 700 ~/.gnupg`, strong passphrases on private keys, offline revocation certificates, and disk encryption.

## MITRE ATT&CK Mapping

- **T1552.004** (Unsecured Credentials: Private Keys)
- **T1110.002** (Brute Force: Password Cracking)

## Verified Lab Evidence

> **Privacy Note:** Keep this repository **Private** or blur/crop lab passphrases, raw hashes, and cleartext lab credentials in the screenshots below before switching to Public (see `../SECURITY_SANITIZATION_CHECKLIST.md`).

### Figure 1: Side-by-side comparison of hashes.bak and hashes.txt detecting tampered files in protectedfiles
![Side-by-side comparison of hashes.bak and hashes.txt detecting tampered files in protectedfiles](./images/01-fim-hashes-diff.png)

### Figure 2: Automated Bash SHA-512 hash-matching script on CYSTU16-Kali01
![Automated Bash SHA-512 hash-matching script on CYSTU16-Kali01](./images/02-bash-sha512-script.png)

### Figure 3: Listing of ~/.gnupg showing newly created pubring.kbx, trustdb.gpg, private-keys-v1.d, and openpgp-revocs.d
![Listing of ~/.gnupg showing newly created pubring.kbx, trustdb.gpg, private-keys-v1.d, and openpgp-revocs.d](./images/03-gpg-keyring-structure.png)

### Figure 4: Alice encrypting secretforbob.txt with Bob's public key and inspecting ciphertext
![Alice encrypting secretforbob.txt with Bob's public key and inspecting ciphertext](./images/04-gpg-encrypted-ciphertext.png)

### Figure 5: Bob decrypting encryptedforbob.txt with his private key and verifying plaintext contents
![Bob decrypting encryptedforbob.txt with his private key and verifying plaintext contents](./images/05-gpg-bob-decryption.png)

### Figure 6: gpg --list-key output for Alice showing both Alice and imported Bob public keys
![gpg --list-key output for Alice showing both Alice and imported Bob public keys](./images/06-gpg-list-keys-alice.png)

### Figure 7: gpg --list-keys output for Bob showing both Bob and imported Alice public keys
![gpg --list-keys output for Bob showing both Bob and imported Alice public keys](./images/07-gpg-list-keys-bob.png)

### Figure 8: Generating targeted wordlist and initiating gpg2john passphrase extraction workflow
![Generating targeted wordlist and initiating gpg2john passphrase extraction workflow](./images/08-gpg2john-wordlist-setup.png)

### Figure 9: John the Ripper recovering exported GnuPG private key passphrase via gpg2john
![John the Ripper recovering exported GnuPG private key passphrase via gpg2john](./images/09-jtr-gpg-passphrase-cracked.png)
