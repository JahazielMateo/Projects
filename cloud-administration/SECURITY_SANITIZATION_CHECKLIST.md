# Cloud Portfolio Sanitization Checklist

Review before switching your repository from **Private** to **Public**:

- [ ] **Blur personal email in Module 01 captures:** Screenshots `01-entra-external-guest-portal.png`, `02-entra-b2b-invitation-email.png`, and `03-entra-it-lab-admins-group.png` were taken inside an authorized lab tenant and display a personal Gmail address used for the B2B guest invitation test. Crop or blur that address before making the repository public.
- [ ] **Verify ephemeral sandbox IDs:** All subscription IDs, tenant names (`firstaad58234812.onmicrosoft.com`), and public IPs (`20.85.177.224`, `52.188.218.66`) belonged strictly to temporary Microsoft Learn / LODS lab sandboxes destroyed immediately after completion.
- [ ] **No credentials or SAS tokens:** Never commit Azure service principal secrets, storage account keys, or `.pfx` certificates.
