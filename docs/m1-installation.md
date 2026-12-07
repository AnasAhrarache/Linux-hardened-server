# Milestone 1 — Secure installation

**Status:** complete — all 17 requirements done (GRUB `e` interactive test still to be observed). Baseline reports in `reports/baseline/` (redacted), sanitized Kickstart in `kickstart/ks.cfg`.
**Objective:** an encrypted, minimal, fully patched system with SELinux enforcing and hardened mount options, plus a recorded security baseline.

## 1. Environment

| Item | Value |
|---|---|
| Hypervisor | VMware Workstation 25H2 (hardware version 22), Windows workstation |
| Firmware | UEFI, Secure Boot enabled |
| vCPU / RAM / disk | 2 / 4 GB / 50 GB NVMe (single disk) |
| Distribution | Rocky Linux 9.9 (Blue Onyx), Minimal ISO, "Minimal Install" |
| Kernel | 5.14.0-741.22.1.el9_9 at install → 5.14.0-741.29.1.el9_9 after updates |
| Hostname | `srv01.lab.internal` |
| NIC 1 — ens160 | NAT (VMnet8), DHCP, `192.168.40.167/24` — outbound only |
| NIC 2 — ens224 | Host-only (VMnet1), static `192.168.159.10/24`, no gateway, no DNS, IPv6 disabled |
| Workstation (VMnet1) | `192.168.159.1` — the only admin source |

**Why UEFI + Secure Boot:** the firmware verifies the signature of shim → GRUB → kernel, so an unsigned bootloader or kernel will not run. The GUI option was locked in VMware; it was set by editing the `.vmx` (`firmware = "efi"`, `uefi.secureBoot.enabled = "TRUE"`).

**Why two NICs:** management (SSH, HTTPS) is separated from outbound traffic. The host-only network is reachable only from the workstation; NAT is used only for updates, DNS and NTP. Only one default route (via NAT) — a gateway on ens224 would break outbound routing.

## 2. Disk layout (M1-03, M1-05, M1-07)

```
nvme0n1 (50 GiB)
├─ nvme0n1p1  /boot/efi  600 MiB  vfat   (plain — UEFI must read it)
├─ nvme0n1p2  /boot      1 GiB    xfs    (plain — GRUB loads the kernel from it)
└─ nvme0n1p3  crypto_LUKS 2
    └─ luks-df621ccd-…  LVM2_member → VG vg_sys (48.39 GiB, 8.39 GiB free)
        ├─ lv_root    10G  /               ├─ lv_varlog  4G  /var/log
        ├─ lv_home     2G  /home           ├─ lv_audit   2G  /var/log/audit
        ├─ lv_tmp      2G  /tmp            ├─ lv_backup  8G  /srv/backup
        ├─ lv_var      8G  /var            └─ lv_swap    2G  swap
        └─ lv_vartmp   2G  /var/tmp
```

**Why:** LUKS2 protects data at rest (a copied `.vmdk` is unreadable). Separate volumes contain disk-filling incidents (logs cannot fill `/`) and allow per-volume mount options. LVM allows online growth and snapshots; ~17 % of the VG is kept free.

### Verification
```
$ sudo vgs
  VG     #PV #LV #SN Attr   VSize  VFree
  vg_sys   1   9   0 wz--n- 48.39g 8.39g        → 8.39/48.39 = 17.3 % free (M1-07 ≥ 15 %) ✅

$ lsblk -f   → nvme0n1p3 crypto_LUKS 2; all LVs xfs except lv_swap (swap) ✅

$ mokutil --sb-state
SecureBoot enabled                               ✅ (M1-02)

$ ip -br a
lo      UNKNOWN 127.0.0.1/8 ::1/128
ens160  UP      192.168.40.167/24 fe80::…/64
ens224  UP      192.168.159.10/24                ✅ (M1-08)
```

## 3. Mount options (M1-05, M1-06)

| Option | Effect |
|---|---|
| `nodev` | device files on the volume are ignored |
| `nosuid` | SUID/SGID bits are ignored |
| `noexec` | nothing on the volume can be executed |

Applied in `/etc/fstab` (original kept at `/etc/fstab.orig`). `x-systemd.device-timeout=0` (installer default) kept so systemd waits for the LUKS unlock. `/dev/shm` added as a tmpfs entry. Swap line: `defaults,sw,…` (Lynis FILE-6336, cosmetic).

### Verification (after reboot)
```
$ sudo findmnt --verify
Success, no errors or warnings detected

$ findmnt -l -t xfs,tmpfs -o TARGET,OPTIONS | grep -E '^/(boot|home|tmp|var|srv|dev/shm)'
/dev/shm       rw,nosuid,nodev,noexec,seclabel,inode64
/boot          rw,nosuid,nodev,relatime,seclabel,…
/home          rw,nosuid,nodev,relatime,seclabel,…
/srv/backup    rw,nosuid,nodev,noexec,relatime,seclabel,…
/tmp           rw,nosuid,nodev,noexec,relatime,seclabel,…
/var           rw,nosuid,nodev,relatime,seclabel,…
/var/log       rw,nosuid,nodev,noexec,relatime,seclabel,…
/var/tmp       rw,nosuid,nodev,noexec,relatime,seclabel,…
/var/log/audit rw,nosuid,nodev,noexec,relatime,seclabel,…

$ cp /usr/bin/true /tmp/testexec && /tmp/testexec; echo "exit=$?"
-bash: /tmp/testexec: Permission denied
exit=126                                          ✅ noexec enforced
```

## 4. LUKS recovery key slot (M1-04)

The volume key is random and never exposed; each key slot holds a copy of it locked by a different passphrase. Slot 0 = daily boot passphrase (password manager). Slot 1 = recovery passphrase (≥ 20 characters, stored offline, separate from slot 0).

### Verification
```
$ sudo cryptsetup luksDump /dev/nvme0n1p3
Version: 2
Data segment: cipher aes-xts-plain64, sector 512
Keyslots:
  0: luks2   Key 512 bits, PBKDF argon2id (time cost 4, memory 521635 KiB, 2 threads)
  1: luks2   Key 512 bits
                                                  ✅ 2 key slots (M1-04)
$ sudo cryptsetup open --test-passphrase --key-slot 1 /dev/nvme0n1p3 && echo "slot 1 OK"
slot 1 OK                                         ✅ recovery passphrase tested
```
(Salts and digests from `luksDump` intentionally not reproduced.)

## 5. Installer defaults verified (M1-01, M1-08, M1-09, M1-15)

| Check | Why it matters |
|---|---|
| Default target | No GUI starts → fewer running programs, smaller attack surface |
| Hostname (FQDN) | Identifies the server in logs, audit records and the TLS certificate |
| Time sync (chrony) | Log timestamps are evidence; correlation and TLS validity depend on a correct clock |
| SELinux enforcing / targeted | Mandatory access control: confined services are blocked from touching what the policy does not allow, even as root |
| auditd active | Security events recorded from the first boot |

### Verification
```
$ systemctl get-default
multi-user.target                                 ✅ M1-01

$ hostnamectl
 Static hostname: srv01.lab.internal              ✅ M1-08
  Virtualization: vmware
Operating System: Rocky Linux 9.9 (Blue Onyx)
          Kernel: Linux 5.14.0-741.22.1.el9_9.x86_64

$ chronyc tracking
Reference ID    : 55A3A8E3 (z.cincura.net)
Stratum         : 2
System time     : 0.001713349 seconds slow of NTP time
Leap status     : Normal                          ✅ M1-08

$ getenforce
Enforcing
$ sestatus
SELinux status:                 enabled
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing         ✅ M1-09 (persists across reboot)

$ systemctl is-active auditd
active                                            ✅ M1-15

$ getent ahostsv4 srv01.lab.internal
192.168.159.10  STREAM srv01.lab.internal         (/etc/hosts entry, Lynis NAME-4404)
$ hostname -f
srv01.lab.internal
```

## 6. GRUB password and login banners (M1-10, M1-14)

**GRUB password — why:** without it, anyone at the console can press `e` at the GRUB menu and add `rd.break` or `init=/bin/bash` to the kernel line to get a root shell without a password. With `grub2-setpassword`, booting the default entries stays unattended, but editing an entry or opening the GRUB command line requires the GRUB superuser (`root`, unrelated to the Linux root account) and its password. Only a PBKDF2-SHA512 hash is stored.

**Banners — why:** the default `/etc/issue` uses escape codes (`\S`, `\r`) that print the OS name and kernel version before login — free reconnaissance. Both `/etc/issue` (console) and `/etc/issue.net` (SSH, enabled in M3) now show a legal authorised-use warning and no system information.

### Verification
```
$ sudo ls -l /boot/grub2/user.cfg
-rw-------. 1 root root 298 Dec  4 23:59 /boot/grub2/user.cfg      ✅ M1-10 (root-only)
$ sudo cat /boot/grub2/user.cfg
GRUB2_PASSWORD=grub.pbkdf2.sha512.10000.<hash redacted>              (hash only, no clear password)

$ cat /etc/issue /etc/issue.net
Authorized use only. All activity on this system is logged and monitored.
Unauthorized access is prohibited and may lead to legal action.
(same text in both files)                                            ✅ M1-14
$ grep -E '\\[mrsv]' /etc/issue /etc/issue.net || echo "no OS info codes"
no OS info codes                                                     ✅ no OS version leaked
```
Pending: interactive test — press `e` at the GRUB menu, credentials must be requested.

## 7. Software sources and updates (M1-11, M1-12)

**Why signatures:** every package is signed with the publisher's private key; dnf verifies it with the public key on the server and refuses anything unsigned or modified. Chain of trust: verified ISO → Rocky public key → Rocky packages → `epel-release` → EPEL public key → EPEL packages.

**Why EPEL:** fail2ban, google-authenticator, Lynis and ShellCheck are not in Rocky's repositories. EPEL (Fedora project) adds packages without replacing Rocky's own. CRB not enabled (minimalism); `epel-cisco-openh264` (video codec) disabled.

**Why security-only automatic updates:** new vulnerabilities are published weekly; RHEL-family fixes are backported into the same version (e.g. openssh 9.9p1-16 → 9.9p1-17), so breakage risk is low. dnf identifies security updates from signed advisories (RLSA) in the repository `updateinfo`. `reboot = never` because an unattended reboot would stop at the LUKS prompt; kernel updates are rebooted manually. The timer runs daily at 06:00 + random delay ≤ 60 min, and catches up after downtime (`Persistent=true`).

### Verification
```
$ grep -H '^gpgcheck' /etc/dnf/dnf.conf /etc/yum.repos.d/*.repo
/etc/dnf/dnf.conf:gpgcheck=1
… every section of rocky*.repo, rocky-security.repo, epel*.repo: gpgcheck=1     ✅ no gpgcheck=0

$ dnf repolist
appstream   Rocky Linux 9 - AppStream
baseos      Rocky Linux 9 - BaseOS
epel        Extra Packages for Enterprise Linux 9 - x86_64
extras      Rocky Linux 9 - Extras                                            ✅ M1-12

Importing GPG key 0x350D275D: "Rocky Enterprise Software Foundation - Release key 2022"
Fingerprint: 21CB 256A E16F C54C 6E65 2949 702D 426D 350D 275D  (from local /etc/pki/rpm-gpg/RPM-GPG-KEY-Rocky-9)

$ rpm -q kernel
kernel-5.14.0-741.22.1.el9_9.x86_64
kernel-5.14.0-741.29.1.el9_9.x86_64
$ uname -r
5.14.0-741.29.1.el9_9.x86_64                                                   ✅ running the new kernel
$ sudo dnf check-update; echo "exit=$?"
exit=0                                                                          ✅ fully patched

$ grep -E '^(upgrade_type|apply_updates|reboot =)' /etc/dnf/automatic.conf
upgrade_type = security
apply_updates = yes
reboot = never
$ systemctl is-enabled dnf-automatic.timer
enabled                                                                         ✅ M1-11
$ systemctl list-timers dnf-automatic.timer
NEXT                        LEFT     LAST PASSED UNIT                ACTIVATES
Tue 2026-12-08 06:42:34 +00 16h left -    -      dnf-automatic.timer dnf-automatic.service
```

## 8. Enabled services (M1-13)

**Principle:** every service enabled at boot has a written reason; anything unneeded is disabled. Network-listening services matter most.

### Service register

| Service | Decision | Reason |
|---|---|---|
| `auditd` | Keep | Security event recording (M1-15, M7) |
| `chronyd` | Keep | Time sync — reliable log timestamps |
| `dbus-broker` | Keep | System message bus required by systemd, NetworkManager |
| `getty@` | Keep | Console login — emergency access (X-07) |
| `irqbalance` | Keep | Interrupt distribution across vCPUs, no network exposure |
| `lvm2-monitor` | Keep | Monitoring of LVM volumes and snapshots |
| `microcode` | Keep | CPU microcode security fixes at boot |
| `NetworkManager` | Keep | Network management |
| `NetworkManager-dispatcher` | Keep | Network event hooks (used by chrony) |
| `NetworkManager-wait-online` | Keep | Network up before network services start (M4) |
| `rsyslog` | Keep | Classic text logs (M7-01) |
| `selinux-autorelabel-mark` | Keep | SELinux relabel safety net |
| `sshd` | Keep | Only remote administration path (hardened in M3) |
| `systemd-network-generator` | Keep | Harmless; only acts on kernel command-line network settings |
| `systemd-pstore` | Keep | Saves kernel crash data for analysis |
| `firewalld` | Keep until M3 | Replaced by native nftables in M3-01 (never leave the host without a firewall) |
| `sssd` | Keep until M2 | Local accounts only; decided with the `authselect` profile in M2 |
| `crond` | Keep (justified) | No jobs (only `0hourly`/`0anacron` plumbing, empty daily/weekly/monthly, no user crontabs). Project jobs use systemd timers only (M5-02). Kept for the CIS "cron daemon enabled" rule; locked down in M6-07 (`cron.allow` = root, 0700). No network exposure. |
| `bluetooth` | **Disabled + masked** | No Bluetooth on a server; wireless attack surface |
| `nis-domainname` | **Disabled** | Legacy NIS directory, not used |
| `nvmefc-boot-connections` | **Disabled** | NVMe over Fibre Channel — no SAN |
| `systemd-boot-update` | **Disabled** | Server boots with GRUB, not systemd-boot |

No mail server, print service (cups) or file sharing (samba/nfs) installed.

### Verification
```
$ systemctl list-unit-files --type=service --state=enabled   → 22 before review, 18 after
$ systemctl is-enabled bluetooth.service; systemctl is-active bluetooth.service
masked
inactive                                                                        ✅
$ systemctl is-enabled nis-domainname.service nvmefc-boot-connections.service systemd-boot-update.service
disabled
disabled
disabled                                                                        ✅

$ sudo ls -la /etc/cron.d /etc/cron.{hourly,daily,weekly,monthly}
/etc/cron.d/0hourly, /etc/cron.hourly/0anacron — daily/weekly/monthly empty
$ sudo crontab -l -u root; crontab -l
no crontab for root
no crontab for admin1

$ sudo ss -tulpn
Netid State  Local Address:Port  Process
udp   UNCONN 127.0.0.1:323       chronyd     (local only)
udp   UNCONN [::1]:323           chronyd     (local only)
tcp   LISTEN 0.0.0.0:22          sshd        (all interfaces — restricted by firewall; nftables in M3)
tcp   LISTEN [::]:22             sshd
                                                                                ✅ M1-13: only sshd reachable from the network
```

## 9. Security baseline (M1-16)

Measured on 2026-12-07, after the M1 hardening items above (not a pristine default install). Reports in `reports/baseline/`; every finding triaged in `docs/findings-register.md`.

| Tool | Profile / scope | Baseline | Target (M8) |
|---|---|---|---|
| Lynis 3.1.7 | Full system audit, 245 tests | **Hardening index 73**, 0 warnings, 33 suggestions | ≥ 80, each remaining item fixed or justified |
| OpenSCAP 1.3.16 | CIS RHEL 9 Level 1 – Server (`cis_server_l1`, `ssg-rl9-ds.xml`) | **178 pass / 100 fail → 64.0 %** (17 not applicable) | ≥ 90 %, each failed rule fixed or registered |

```
$ sudo lynis audit system --no-colors | tee ~/lynis-baseline.txt
  Hardening index : 73 [##############      ]
  Tests performed : 245

$ sudo oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_cis_server_l1 \
    --results ~/oscap-baseline-results.xml --report ~/oscap-baseline-report.html \
    /usr/share/xml/scap/ssg/content/ssg-rl9-ds.xml
$ grep -oE '<result>[a-z]+</result>' ~/oscap-baseline-results.xml | sort | uniq -c
    100 <result>fail</result>
     17 <result>notapplicable</result>
   1245 <result>notselected</result>
    178 <result>pass</result>
```

Files: `reports/baseline/lynis-baseline.txt`, `oscap-baseline-report.html`, `oscap-baseline-results.xml` (copied from the server with `scp`).

## 10. Requirement status

| ID | Requirement | Status |
|---|---|---|
| M1-01 | Minimal install, `multi-user.target` | ✅ |
| M1-02 | UEFI + Secure Boot | ✅ |
| M1-03 | `/boot/efi`, `/boot` plain; rest in LUKS2 → `vg_sys` | ✅ |
| M1-04 | LUKS passphrase ≥ 20 chars + recovery slot | ✅ |
| M1-05 | LVs and mount options per Appendix A | ✅ |
| M1-06 | `/dev/shm` nodev,nosuid,noexec | ✅ |
| M1-07 | ≥ 15 % of vg_sys free | ✅ 17.3 % |
| M1-08 | Static IP, FQDN, chrony | ✅ |
| M1-09 | SELinux enforcing | ✅ |
| M1-10 | GRUB password | ✅ (interactive `e` test pending) |
| M1-11 | Updates + dnf-automatic | ✅ |
| M1-12 | gpgcheck=1, EPEL with key | ✅ |
| M1-13 | Enabled services justified | ✅ |
| M1-14 | Login banners | ✅ |
| M1-15 | auditd running | ✅ |
| M1-16 | Baseline Lynis + OpenSCAP | ✅ reports in `reports/baseline/`, scores in README |
| M1-17 | Sanitized Kickstart in Git | ✅ `kickstart/ks.cfg` — root/admin1 hashes replaced by placeholders; raw file ignored (`*.raw.cfg`) and deleted |

Files: `reports/baseline/*` were redacted before commit (OpenSCAP embeds `/etc/shadow` and GRUB hashes as evidence) — see `docs/exceptions.md`.

## 11. Snapshots
- `M0-vm-configured` — VM hardware fixed, before install
- `M1-installed-clean` — after install (to confirm taken)
- `M1-mount-options` — after fstab changes (to confirm taken)
- `M1-before-grub` — before GRUB password (to confirm taken)
- `M1-before-updates` — before `dnf upgrade`
