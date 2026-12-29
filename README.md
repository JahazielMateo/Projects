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

## Screenshot Checklist

Place sanitized captures inside `./images/`:
- `01-fim-hashes-diff.png`: Side-by-side comparison of `hashes.txt` and `hashes.bak`
- `02-bash-sha512-script.png`: Automated Bash SHA-512 matching script
- `03-gpg-keyring-structure.png`: `~/.gnupg` directory listing highlighting `pubring.kbx`
- `04-gpg-encrypt-decrypt.png`: Ciphertext output and Bob's successful decryption
- `05-gpg-key-lists.png`: `gpg --list-keys` for Alice and Bob
- `06-jtr-gpg-passphrase.png`: Sanitized John the Ripper GPG passphrase audit capture
