# Portfolio Security and Sanitization Checklist

Complete this checklist before committing screenshots or notes, and especially before ever switching the GitHub repository from **Private** to **Public**:

- [ ] **No raw credentials or hashes:** Replace plaintext lab passwords, NTLM/LM hashes, and CTF/scoreboard flag strings with placeholders (`<REDACTED_PASSWORD>`, `<REDACTED_HASH>`, `<REDACTED_FLAG>`).
- [ ] **No real-world targets:** Confirm that every IP address, domain, and hostname documented in active testing sections belongs to isolated lab subnets (`192.168.x.x`, `172.16.x.x`, `173.58.10.x`) or authorized public demonstration sites (`chuckeasttom.com`, `hacksplaining.com`).
- [ ] **Crop or blur screenshots:** Remove NBCC portal session tokens, D2L URLs, student IDs, browser bookmarks, or personal email addresses from VM captures.
- [ ] **No executable payloads or malware builders:** Never upload `.exe`, `.vbs`, RAT clients, `.rt` rainbow tables, or carrier `.wav` steganography files to GitHub. Keep only sanitized Markdown documentation and verified screenshots.
- [ ] **Private repository first:** Keep the repository set to **Private** until an instructor or mentor confirms no course answer keys, grading rubrics, or teammate PII are exposed.
- [ ] **Teammate consent:** For the HackMePlease Inc. capstone (`09-capstone-hackmeplease-pentest/`), obtain teammate permission before adding any classmate names or LinkedIn profiles.
