# Linux server hardening — cheat sheet (what we did so far)

## 1. Platform and boot
1. **UEFI + Secure Boot** — only signed bootloader and kernel can start.
2. **GRUB password** — nobody can edit boot options to get a root shell.
3. **Minimal install, no GUI** — fewer packages and services = smaller attack surface.

## 2. Disk
4. **Encrypt the disk (LUKS2)** — a stolen disk is unreadable.
5. **Recovery key in a second slot, stored offline** — never lose access.
6. **Separate volumes (LVM)** for /tmp, /var, /var/log, /var/log/audit, /home, backups — one full volume cannot crash the system.
7. **Mount options** — `nodev`, `nosuid` everywhere possible; `noexec` on /tmp, /var/tmp, logs, backups, /dev/shm — no malware execution from writable places.
8. **Keep free space in the volume group** — grow volumes and take snapshots later.

## 3. Network
9. **Separate management network from outbound traffic** — admin access only from one trusted network.
10. **Static IP, real hostname (FQDN), name in /etc/hosts** — stable rules and clear logs.
11. **Disable what you don't use (IPv6 on the admin link)**.

## 4. Base security services
12. **SELinux enforcing** — even a hacked service is confined.
13. **auditd running from first boot** — security events recorded.
14. **Time synchronised (chrony)** — logs are reliable evidence.
15. **Login banner, no OS version shown** — legal warning, no free reconnaissance.

## 5. Software and patching
16. **Only signed repositories (`gpgcheck=1`)** — no tampered packages.
17. **Only needed repositories enabled** (EPEL added, unused codec repo disabled).
18. **Apply all updates, reboot into the new kernel.**
19. **Automatic security updates (dnf-automatic, security only, no auto-reboot).**

## 6. Services
20. **Review every enabled service; disable/mask what isn't needed** (Bluetooth masked, legacy NIS and unused helpers disabled).
21. **Check what listens on the network (`ss -tulpn`)** — only SSH reachable.

## 7. Measure
22. **Baseline audit before hardening further** — Lynis (index 73) and OpenSCAP CIS Level 1 (64 %); every finding gets a decision.

## Always
- **Snapshot / backup before every risky change.**
- **Back up a config file before editing it.**
- **Verify every change with a command, and record it.**

## One-sentence answer
"I start from a minimal, encrypted, Secure-Boot install with separate hardened partitions, keep SELinux enforcing and auditing on, restrict network exposure, install only signed packages, patch automatically, disable every unneeded service, and measure, verify and document every change."
