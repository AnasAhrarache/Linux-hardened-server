# Hardened Single-Server Linux Infrastructure

A Rocky Linux 9 server **hardened from its first boot**: it hosts a web application and its database, monitors itself, and can be rebuilt from code (Kickstart + Ansible). Every security claim is backed by a command output or an audit report.

Hands-on project to master Linux system administration with an infrastructure-security focus — storage, users, networking, services, kernel, logging, recovery and automation, each learned because a milestone needs it.

## Architecture

```
 Workstation (Windows, 192.168.159.1)
        │  host-only network (admin only): SSH 22, later HTTPS 443
        ▼
 srv01.lab.internal — Rocky Linux 9.9, UEFI + Secure Boot, SELinux enforcing
   ├─ ens224 192.168.159.10/24 (static, admin)     ├─ ens160 NAT/DHCP (outbound: updates, DNS, NTP)
   ├─ Disk: /boot/efi + /boot plain │ everything else in LUKS2 → LVM vg_sys → 9 volumes
   │        nodev / nosuid / noexec per volume (CIS layout)
   └─ Planned: Nginx (TLS) → Gunicorn app (127.0.0.1:8080) → PostgreSQL (local only)
```

## Security scores

| Measure | Tool | Baseline (M1) | Target (M8) | Final |
|---|---|---|---|---|
| Hardening index | Lynis 3.1.7 | **73** (0 warnings) | ≥ 80 | — |
| CIS RHEL 9 Level 1 – Server | OpenSCAP 1.3.16 | **64.0 %** (178 pass / 100 fail) | ≥ 90 % | — |
| Network exposure | `ss -tulpn` | sshd only | 22 + 443 only | — |

Reports: [`reports/baseline/`](reports/baseline/) (redacted). Every finding has a written decision in [`docs/findings-register.md`](docs/findings-register.md).

## Milestones

| # | Milestone | Status |
|---|---|---|
| M1 | Secure installation — LUKS2, LVM, mount options, Secure Boot, GRUB password, signed repos, automatic security updates, service review, baseline | 🟢 done (17/17) |
| M2 | Users, authentication, PAM, sudo, permissions | ⬜ |
| M3 | SSH (key + TOTP) and nftables firewall | ⬜ |
| M4 | Hosted services — PostgreSQL, app, Nginx, systemd sandboxing | ⬜ |
| M5 | Automation and encrypted backups | ⬜ |
| M6 | Kernel and system hardening | ⬜ |
| M7 | Logging, auditing, integrity (AIDE), monitoring | ⬜ |
| M8 | Recovery drills and Infrastructure as Code (Kickstart + Ansible) | ⬜ |

## Repository structure

```
docs/        milestone write-ups, change log, findings & exceptions registers, specification
kickstart/   sanitized installer file (ks.cfg)
ansible/     configuration as code (M8)
configs/     reference copies of key config files
scripts/     backup, health check, reports (M5)
systemd/     units, timers, drop-ins
app/         minimal application (M4)
reports/     baseline/ and final/ audit reports
```

Start with [`docs/m1-installation.md`](docs/m1-installation.md) and the [specification](docs/requirements-specification.pdf).

## Secrets policy

No secret is ever committed: passwords, keys, LUKS passphrases, TOTP secrets and vault passwords stay offline or in a password manager. Audit reports are redacted before commit, and history is scanned before every push — see [`docs/exceptions.md`](docs/exceptions.md).

## Author

Anas Ahrarache — Master's student, IT Security and Big Data (FST Tanger).
