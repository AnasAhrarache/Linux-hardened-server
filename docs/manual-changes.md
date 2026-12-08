# Manual changes log (X-06)

Every manual change made during M1–M7, recorded so it can be ported to Ansible in M8.
Format: date | milestone | change (command/file) | requirement | verification

| Date | Milestone | Change | Requirement | Verification |
|---|---|---|---|---|
| 2026-12-01 | M0 | VMware VM: firmware switched to UEFI + Secure Boot by adding `firmware = "efi"` and `uefi.secureBoot.enabled = "TRUE"` to the `.vmx` (GUI option was locked) | M1-02 | Options → Advanced shows UEFI + Secure Boot |
| 2026-12-01 | M0 | VM hardware: 2 vCPU, 4 GB RAM, 50 GB NVMe single disk, NIC1 NAT (VMnet8), NIC2 host-only (VMnet1); USB controller and sound card removed | 4.1, 2.3 minimalism | VM Settings → Hardware |
| 2026-12-01 | M0 | Snapshot `M0-vm-configured` | X-04 | Snapshot Manager |
| 2026-12-02 | M1 | Installed Rocky Linux 9.9 Minimal (minimal ISO), English (US), keyboard us, timezone Africa/Casablanca, network time on, kdump disabled | M1-01, M1-08, M6-09 | Installer summary |
| 2026-12-02 | M1 | Hostname `srv01.lab.internal`; ens160 = NAT/DHCP (192.168.40.x); ens224 = static `192.168.159.10/24`, no gateway, no DNS, IPv6 disabled; both "connect automatically" | M1-08 | `ip -br a` |
| 2026-12-02 | M1 | Custom partitioning per Appendix A: `/boot/efi` 600 MiB vfat, `/boot` 1 GiB xfs (plain); rest in LUKS2 → PV → VG `vg_sys` (size policy "as large as possible") → 9 LVs | M1-03, M1-05, M1-07 | `lsblk -f`, `vgs` |
| 2026-12-02 | M1 | Root password set (account not locked, no root SSH password login); user `admin1` created as administrator (wheel) | M2-01, M2-02 | Installer |
| 2026-12-02 | M1 | `/etc/fstab`: added `nodev,nosuid` to `/boot`, `/home`, `/var`; `nodev,nosuid,noexec` to `/tmp`, `/var/tmp`, `/var/log`, `/var/log/audit`, `/srv/backup` (via `sed -i`, backup at `/etc/fstab.orig`, `restorecon`) | M1-05 | `findmnt --verify` clean; `findmnt -l` after reboot |
| 2026-12-02 | M1 | `/etc/fstab`: appended `tmpfs /dev/shm tmpfs defaults,nodev,nosuid,noexec 0 0` | M1-06 | `findmnt -l` after reboot; noexec test exit=126 |
| 2026-12-04 | M1 | `cryptsetup luksAddKey /dev/nvme0n1p3` → recovery passphrase in key slot 1 (stored offline, separate from slot 0) | M1-04 | `luksDump` shows slots 0 and 1; `cryptsetup open --test-passphrase --key-slot 1` → OK |
| 2026-12-04 | M1 | `grub2-setpassword` → GRUB superuser `root` with PBKDF2-SHA512 hash in `/boot/grub2/user.cfg` (0600 root:root) | M1-10 | `ls -l /boot/grub2/user.cfg`; `e` at GRUB menu asks for credentials (test pending) |
| 2026-12-06 | M1 | `/etc/issue` and `/etc/issue.net` replaced with an authorised-use warning, no OS/kernel escape codes (originals kept as `*.orig`) | M1-14 | `cat`; `grep '\\[mrsv]'` → none |
| 2026-12-06 | M1 | Verified `gpgcheck=1` in `/etc/dnf/dnf.conf` and every `/etc/yum.repos.d/*.repo`; enabled repos: baseos, appstream, extras | M1-12 | `grep -H '^gpgcheck'`; `dnf repolist` |
| 2026-12-06 | M1 | `dnf install epel-release` (from extras, signed by Rocky); Rocky release key 0x350D275D imported (fingerprint `21CB 256A E16F C54C 6E65 2949 702D 426D 350D 275D`, from local `/etc/pki/rpm-gpg/RPM-GPG-KEY-Rocky-9`). CRB **not** enabled (minimalism — enable only if an EPEL package needs it) | M1-12 | `dnf repolist` shows epel; `epel.repo` gpgcheck=1 |
| 2026-12-06 | M1 | Disabled `epel-cisco-openh264` repo (video codec, not needed): `sed -i 's/^enabled=1/enabled=0/'` on its `.repo` (backup `.orig`) | M1-12, 2.3 minimalism | `dnf repolist` → appstream, baseos, epel, extras only |
| 2026-12-07 | M1 | `dnf upgrade --refresh` (snapshot `M1-before-updates` first); new kernel 5.14.0-741.29.1 installed; rebooted | M1-11 | `uname -r` = 5.14.0-741.29.1; `dnf check-update` exit=0 |
| 2026-12-07 | M1 | `dnf install dnf-automatic`; `/etc/dnf/automatic.conf`: `upgrade_type = security`, `apply_updates = yes`, `reboot = never` kept (backup `.orig`); `systemctl enable --now dnf-automatic.timer` | M1-11 | `is-enabled` = enabled; `list-timers` next run Tue 2026-12-08 06:42 |
| 2026-12-07 | M1 | `systemctl disable --now bluetooth.service` + `systemctl mask bluetooth.service` (no Bluetooth on a server) | M1-13 | `is-enabled` = masked, `is-active` = inactive |
| 2026-12-07 | M1 | `systemctl disable nis-domainname.service nvmefc-boot-connections.service systemd-boot-update.service` (legacy NIS, no FC SAN, GRUB not systemd-boot) | M1-13 | `is-enabled` = disabled ×3 |
| 2026-12-07 | M1 | Decision: `crond` kept enabled — no jobs (only `0hourly`/`0anacron` plumbing, empty daily/weekly/monthly, no user crontabs); project jobs use systemd timers only (M5-02); kept for CIS "cron daemon enabled" rule, locked down in M6-07 | M1-13 | `ls /etc/cron.*`, `crontab -l` → no jobs |
| 2026-12-07 | M1 | `dnf install lynis` (EPEL; EPEL key 0x3228467C imported from `/etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-9`); baseline audit saved to `~/lynis-baseline.txt` | M1-16 | Hardening index 73, 0 warnings, 33 suggestions |
| 2026-12-07 | M1 | `/etc/hosts`: appended `192.168.159.10   srv01.lab.internal   srv01` (backup `/etc/hosts.orig`) | Lynis NAME-4404 | `getent ahostsv4 srv01.lab.internal` → 192.168.159.10; `hostname -f` → srv01.lab.internal |
| 2026-12-07 | M1 | `/etc/fstab` swap line: `defaults,sw,x-systemd.device-timeout=0` (backup `/etc/fstab.pre-swap`) — cosmetic, matches convention | Lynis FILE-6336 | `findmnt --verify` clean; `swapoff` + `swapon -a` → `/dev/dm-2 partition 2G` active |
| 2026-12-07 | M1 | `dnf install openscap-scanner scap-security-guide` (AppStream); CIS L1 Server baseline scan, results + HTML report in `~` | M1-16 | 178 pass / 100 fail / 17 n/a → 64.0 % |
| 2026-12-07 | M1 | Workstation: Git repo created at `D:\Linux Hardening` (structure per 14.1, `.gitignore` for secrets); baseline reports copied with `scp` to `reports/baseline/` | X-01, X-02, M1-16 | `git status`; files present |
| 2026-12-08 | M2 | Removed unredacted audit reports from admin1's home (`rm ~/oscap-baseline-* ~/lynis-baseline.txt`); rotation of admin1, root and GRUB passwords after hash exposure (to confirm) | X-02 | see `docs/exceptions.md` incident |
| 2026-12-08 | M2 | `groupadd sshusers`; `groupadd developers`; `usermod -aG sshusers admin1` | M2-01 | `getent group`, `id admin1` |
| 2026-12-08 | M2 | `useradd -m -c "Developer One" -G developers,sshusers dev1`; `passwd dev1` | M2-01 | `id dev1` (no wheel) |
| 2026-12-08 | M2 | `useradd -r -s /sbin/nologin -M -d /srv/app -c "Application service account" app`; same for `backup` (`-d /srv/backup`); no passwords (locked) | M2-01 | `getent passwd`, `passwd -S` = LK, `su - app` → not available |
| 2026-12-08 | M2 | `/etc/sudoers.d/00-defaults` (0440 root:root): `use_pty`, `logfile="/var/log/sudo.log"`, `timestamp_timeout=5` — built in /tmp, `visudo -cf`, `install`, `restorecon` | M2-04 | `visudo -c` OK; `sudo -l -U admin1` shows the 3 defaults; entries in `/var/log/sudo.log` |
| 2026-12-08 | M2 | `/etc/sudoers.d/10-developers` (0440 root:root): `Cmnd_Alias APP_OPS` (restart / `--no-pager status` / `journalctl --no-pager -u` app.service), `%developers ALL=(root) NOEXEC: APP_OPS` | M2-05 | `sudo -l -U dev1`; as dev1: stop sshd, pager-form journalctl, `sudo -i` → "command not allowed" in sudo.log |

## To port to Ansible / Kickstart (M8)
- Kickstart: `part`/`logvol` lines with `--fsoptions` for every mount option above (swap: `defaults,sw`); `--encrypted --luks-version=luks2` on the PV.
- Kickstart: network lines for ens160 (dhcp) and ens224 (static, no gateway, IPv6 off), hostname.
- Ansible `base` role: ensure `/dev/shm` mount entry (`ansible.posix.mount`).
- LUKS recovery slot: manual, interactive — stays a documented procedure, not automated (secret).
- GRUB password: Kickstart `bootloader --iscrypted --password=<grub.pbkdf2 hash>` (hash from Ansible Vault, never in Git in clear), or Ansible task writing `/boot/grub2/user.cfg` from a vaulted variable.
- Ansible `base` role: template `/etc/issue` and `/etc/issue.net` with the banner text.
- Ansible `base` role: install `epel-release`, disable `epel-cisco-openh264` (`community.general.ini_file` or `dnf config-manager`), assert `gpgcheck=1` everywhere.
- Ansible `base` role: install `dnf-automatic`, set `upgrade_type`/`apply_updates` with `ini_file`, enable `dnf-automatic.timer`.
- Ansible `base` role: `ansible.builtin.systemd` — mask `bluetooth`; disable `nis-domainname`, `nvmefc-boot-connections`, `systemd-boot-update`.
- Ansible `base` role: `/etc/hosts` entry for the host FQDN (`ansible.builtin.lineinfile`).
- Ansible `users` role: groups `sshusers`, `developers`; `admin1` (wheel, sshusers), `dev1` (developers, sshusers) with vaulted password hashes; system users `app`, `backup` (`system: true`, `shell: /sbin/nologin`, `create_home: false`).
- Ansible `users` role: deploy `/etc/sudoers.d/00-defaults` and `10-developers` with `ansible.builtin.copy` + `validate: /usr/sbin/visudo -cf %s`, mode 0440.
- Audit tools (lynis, openscap-scanner, scap-security-guide): installed by the `base` role so final reports can be produced on the rebuilt server (M8-13, M8-14).
