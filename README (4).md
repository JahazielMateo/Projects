# Module 03: Audio Steganography (LSB) and Custom Rainbow Tables

> **Controlled Environment Notice:** Completed for **Assignment 3 (Password Guessing and Data Hiding)** on an isolated Windows 11 laboratory VM (`VSJ_SECS1082_CYSTU216-Win11A`). All test accounts were temporary local accounts created specifically for this lab and never represented real user credentials.

## Lab Objective

1. Demonstrate covert data hiding inside uncompressed audio files using Least Significant Bit (LSB) audio steganography (`DeepSound 2.3`).
2. Compare time-memory trade-off password auditing using precomputed and custom-generated rainbow tables (`RainbowCrack 1.4` with `rtgen`) against `Ophcrack` using controlled local Windows NTLM hashes.

## Environment Specifics

| Component | Detail |
| :--- | :--- |
| **Lab VM** | `VSJ_SECS1082_CYSTU216-Win11A` (Windows 11, NBCC Pod 16) |
| **Tools Used** | DeepSound 2.3, RainbowCrack 1.4 (`rtgen`, GUI lookup), Ophcrack, Windows PowerShell (`net user`) |
| **Carrier File** | Uncompressed `.wav` audio file (65.9 MB, ~16.5 MB available payload capacity) |
| **Test Accounts** | Temporary local accounts `user1`, `user2`, `user3`, `user4` (numeric, alphanumeric, and mixed with a special symbol) |

## Methodology and Execution

### Part 1: LSB Audio Steganography with DeepSound 2.3
- Loaded a 65.9 MB carrier `.wav` file into DeepSound 2.3 (`16.5 MB` free space available at normal output quality).
- Embedded a plaintext sample file (`this is a test with malware code in.txt`, `< 0.1 MB`) into the carrier audio stream.
- Repeated the process in a separate carrier copy to conceal a PNG screenshot (`0.3 MB`).
- **Mechanism Analysis:** DeepSound uses **Least Significant Bit (LSB) substitution**, replacing the lowest-order bit of individual audio samples with binary payload bits. Because a 1-bit change introduces amplitude shifts far below human auditory perception, the carrier plays normally while remaining fully extractable by a receiver using the same tool.

### Part 2: Custom Rainbow Tables (`rtgen`) vs. Ophcrack
- Provisioned four controlled local accounts with increasing password complexity (`numeric-only`, `uppercase + numeric`, and `uppercase + numeric + special symbol`) so test complexity isolated tool behavior without exhausting VM compute on long random passphrases.
- Extracted NTLM hashes (`aad3b435b51404eeaad3b435b51404ee` blank LM placeholder confirming modern NTLM-only Windows 11 storage; actual test hashes sanitized as `<REDACTED_HASH>`).
- **Custom Table Generation (`rtgen`):**
  - Hit default charset validation constraints when supplying custom inline characters, resolved by defining a custom charset entry (`custom-user3`, length 37: `A-Z`, `0-9`, and symbol) inside `charset.txt`.
  - Generated custom NTLM tables via:
    ```cmd
    rtgen ntlm alpha-numeric 1 8 0 4000 200000 0
    rtgen ntlm custom-user3 1 6 0 4000 200000 0
    ```
  - Verified chain generation metrics (`200,000` chains, ~1 minute per table run on VM CPU).
- **Tool Comparison (`RainbowCrack 1.4` vs. `Ophcrack`):**
  - **RainbowCrack 1.4:** Using `ntlm_loweralpha-numeric#1-5_0_2400x40000_0.rt`, recovered the 5-digit numeric hash in **0.89 seconds** (0.61 s chain traverse, 0.25 s alarm check, 14.17 million/s traverse speed), demonstrating massive lookup speed once tables exist, at the cost of precomputation time and disk storage.
  - **Ophcrack:** Required manually installing external lookup tables and took noticeably longer to initialize and output recovered values, though its bundled GUI tables recovered both `user1` (5-digit numeric) and `user2` (8-char alphanumeric) without writing custom `rtgen` definitions.

### Why Rainbow Tables Do Not Scale to 12+ Mixed-Case Passwords
A 12-character `mixalpha-numeric` (`a-z`, `A-Z`, `0-9`, 62 symbols) password produces 62^12 (~3.22 x 10^21) combinations, exceeding RainbowCrack's 64-bit keyspace limit and requiring petabytes to exabytes of storage. That mathematical boundary explains why salting and 15+ character passphrases neutralize precomputed tables in enterprise defenses.

## Defensive Takeaways and Remediation

- **Enforce Salted Slow Hashing:** Modern password storage (Argon2id, bcrypt, scrypt, PBKDF2) pairs unique per-user random salts with adjustable work factors, rendering precomputed rainbow tables mathematically impractical.
- **Mandate Length Over Complexity Myths:** Require 14 to 15+ character passphrases and enable `NoLMHash` on legacy Windows systems to prevent weak LM hash storage.
- **Detect Steganographic Exfiltration:** Monitor unusually large uncompressed audio/media file transfers, run DLP file-type inspection, and baseline endpoints against unauthorized steganography binaries.

## MITRE ATT&CK Mapping

- **T1027.003** (Obfuscated Files or Information: Steganography)
- **T1110.002** (Brute Force: Password Cracking)

## Verified Lab Evidence

### Figure 1: DeepSound 2.3 embedding a text file inside a 65.9 MB WAV carrier
![DeepSound 2.3 embedding a text file inside a 65.9 MB WAV carrier](./images/01-deepsound-hide-txt.png)

### Figure 2: DeepSound 2.3 embedding a PNG image inside a WAV carrier
![DeepSound 2.3 embedding a PNG image inside a WAV carrier](./images/02-deepsound-hide-png.png)

### Figure 3: Controlled local test accounts provisioned via PowerShell net user on Win11A
![Controlled local test accounts provisioned via PowerShell net user on Win11A](./images/03-win11-test-accounts.png)

### Figure 4: rtgen generating alpha-numeric and custom-user3 NTLM rainbow tables
![rtgen generating alpha-numeric and custom-user3 NTLM rainbow tables](./images/04-rtgen-custom-tables.png)

### Figure 5: RainbowCrack 1.4 hash lookup completing in 0.89 seconds
![RainbowCrack 1.4 hash lookup completing in 0.89 seconds](./images/05-rainbowcrack-lookup-stats.png)

### Figure 6: Ophcrack GUI lookup comparison against the same controlled test hashes
![Ophcrack GUI lookup comparison against the same controlled test hashes](./images/06-ophcrack-comparison.png)
