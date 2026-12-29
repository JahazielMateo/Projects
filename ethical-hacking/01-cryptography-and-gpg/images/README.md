# Extracted Screenshots for `01-cryptography-and-gpg`

Total screenshots included: **9**

- `01-fim-hashes-diff.png`: Side-by-side comparison of hashes.bak and hashes.txt detecting tampered files in protectedfiles
- `02-bash-sha512-script.png`: Automated Bash SHA-512 hash-matching script on CYSTU16-Kali01
- `03-gpg-keyring-structure.png`: Listing of ~/.gnupg showing newly created pubring.kbx, trustdb.gpg, private-keys-v1.d, and openpgp-revocs.d
- `04-gpg-encrypted-ciphertext.png`: Alice encrypting secretforbob.txt with Bob's public key and inspecting ciphertext
- `05-gpg-bob-decryption.png`: Bob decrypting encryptedforbob.txt with his private key and verifying plaintext contents
- `06-gpg-list-keys-alice.png`: gpg --list-key output for Alice showing both Alice and imported Bob public keys
- `07-gpg-list-keys-bob.png`: gpg --list-keys output for Bob showing both Bob and imported Alice public keys
- `08-gpg2john-wordlist-setup.png`: Generating targeted wordlist and initiating gpg2john passphrase extraction workflow
- `09-jtr-gpg-passphrase-cracked.png`: John the Ripper recovering exported GnuPG private key passphrase via gpg2john
