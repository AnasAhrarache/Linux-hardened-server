# Exceptions register (X-09)

Every deviation from a requirement, and every accepted CIS / Lynis exception, with its reason and compensating controls.

| Date | Requirement | Deviation | Reason | Compensating controls | Review |
|---|---|---|---|---|---|
| 2026-12-07 | X-02 (gitleaks scan before every push), M1-17, M4-07, M8-07, M8-09 (verify "gitleaks clean") | gitleaks is not installed on the workstation; the automated secret scan is not used | Owner's decision not to install the tool | `.gitignore` blocks secret file types (`*.key`, `*.pem`, `.vault_pass*`, `*.google_authenticator`, `secrets/`, `*.raw.cfg`); pattern scan of staged content **and full history** (`$6$`/`$y$` hashes, GRUB PBKDF2 hashes, private keys) before each push; audit reports redacted before commit; secrets kept only in the password manager / offline / Ansible Vault; any leaked secret is rotated, not just deleted | Re-evaluate at M8 |

## Incidents

### 2026-12-07 — Password hashes in OpenSCAP baseline reports (caught before push)
- **What:** `oscap-baseline-report.html` and `oscap-baseline-results.xml` embed the evidence of checked rules, including the `/etc/shadow` lines of `root` and `admin1` (SHA-512 hashes) and the GRUB PBKDF2 hash. They were committed locally (2 commits, never pushed).
- **Detection:** full-history pattern scan before the first push.
- **Response:** reports redacted in place (hashes replaced with `<REDACTED>`, 13 occurrences); local history discarded and recreated (`.git` removed, single clean commit); staged content and history re-scanned (0 matches); root, admin1 and GRUB passwords rotated because the hashes had been exposed outside the server.
- **Lesson / new control:** every audit report (OpenSCAP, Lynis, future `systemd-analyze`/`testssl.sh` output) is redacted before it enters the repository, and the full history is scanned before every push.
