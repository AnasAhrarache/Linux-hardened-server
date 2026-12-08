# Milestone 2 — Users, authentication and permissions

**Status:** in progress (M2-01, M2-03, M2-04, M2-05, M2-10 done)
**Objective:** each person and service has its own account with least privilege, strong password and lockout policies, and restricted sudo.

## 1. Role matrix (Appendix C)

| Account | Type | UID | Groups | Shell | sudo | SSH | Purpose |
|---|---|---|---|---|---|---|---|
| `root` | built-in | 0 | — | bash | — | denied | Console emergencies only |
| `admin1` | human | 1000 | `wheel`, `sshusers` | bash | full, with password | key + TOTP (M3) | Administration |
| `dev1` | human | 1001 | `developers`, `sshusers` | bash | app restart/status/logs only, NOEXEC (step 3) | key + TOTP (M3) | Deploy and operate the app |
| `app` | system | 996 | `app` | `/sbin/nologin` | none | denied | Runs the application (M4) |
| `backup` | system | 995 | `backup` | `/sbin/nologin` | none | denied | Runs backup jobs (M5) |

Groups created: `sshusers` (GID 1001 — only members may use SSH, M3-12), `developers` (GID 1002 — write access to the release directory, M2-14).

**Why separate accounts:** a compromised service only gets its own minimal rights; logs attribute every action to a person. **Why groups:** permissions are granted to groups, people are added to groups.

**Root:** may log in only at the console (emergency mode, broken SSH, lost admin). Over SSH, administrators arrive as their own account and escalate with `sudo` — two locks (SSH login, then `wheel` membership + own password) and per-person accountability. Rocky default `PermitRootLogin prohibit-password` already refuses root password logins; M3-07 sets `no`.

**Service accounts:** `-r` (system UID < 1000, no ageing), `-s /sbin/nologin` (no interactive shell even when no password is needed, e.g. from root), `-M` (no home created), no password set (locked `LK`). systemd starts the services as these users (`User=app`) — no login involved.

## 2. Verification

```
$ awk -F: '$3==0 {print $1}' /etc/passwd
root                                                         ✅ M2-03 only root has UID 0
$ sudo awk -F: '$2=="" {print $1}' /etc/shadow
(nothing)                                                    ✅ M2-03 no empty password
$ grep ^ENCRYPT_METHOD /etc/login.defs
ENCRYPT_METHOD SHA512                                        ✅ M2-10

$ getent group sshusers developers wheel
sshusers:x:1001:admin1
developers:x:1002:
wheel:x:10:admin1
$ id admin1
uid=1000(admin1) gid=1000(admin1) groups=1000(admin1),10(wheel),1001(sshusers)
$ id dev1
uid=1001(dev1) gid=1003(dev1) groups=1003(dev1),1001(sshusers),1002(developers)   (not in wheel)
$ getent passwd app backup
app:x:996:995:Application service account:/srv/app:/sbin/nologin
backup:x:995:994:Backup service account:/srv/backup:/sbin/nologin
$ sudo passwd -S app; sudo passwd -S backup
app LK 2026-12-08 -1 -1 -1 -1 (Password locked.)
backup LK 2026-12-08 -1 -1 -1 -1 (Password locked.)
$ sudo su - app
su: warning: cannot change directory to /srv/app: No such file or directory   (created in M2-14)
This account is currently not available.                    ✅ nologin enforced

As dev1: sudo su - admin1
dev1 is not in the sudoers file.                             ✅ escalation refused (and logged)
```

## 3. sudo (M2-04, M2-05)

Rules live in drop-ins under `/etc/sudoers.d/` (never in `/etc/sudoers`, which package updates may replace). Each file was written to `/tmp`, checked with `visudo -cf`, installed with `install -o root -g root -m 0440` (sudo ignores writable or non-root files), relabelled with `restorecon`, then the whole configuration re-checked with `visudo -c`.

**`/etc/sudoers.d/00-defaults`**
```
Defaults use_pty
Defaults logfile="/var/log/sudo.log"
Defaults timestamp_timeout=5
```
- `use_pty`: each sudo command runs in its own pseudo-terminal, so a leftover background process cannot inject keystrokes into the administrator's terminal (TIOCSTI attack); required for session I/O logging.
- `logfile`: every sudo command (who, when, TTY, directory, command) in one file; watched by audit rules in M7.
- `timestamp_timeout=5`: password re-asked after 5 minutes.
- `%wheel ALL=(ALL) ALL` (Rocky default, password required, no `NOPASSWD`) kept as is. Rocky defaults `env_reset`, `secure_path`, `!visiblepw` kept.

**`/etc/sudoers.d/10-developers`**
```
# M2-05: developers may only restart, check and read logs of app.service, as root, without a pager
Cmnd_Alias APP_OPS = /usr/bin/systemctl restart app.service, \
                     /usr/bin/systemctl --no-pager status app.service, \
                     /usr/bin/journalctl --no-pager -u app.service
%developers ALL=(root) NOEXEC: APP_OPS
```
- Granted to the `developers` group (currently dev1) so new developers only need group membership.
- Pager escape (GTFOBins): `systemctl status` and `journalctl` open `less`, and `!sh` in `less` run via sudo gives a root shell. Two locks: `--no-pager` is part of the allowed command (sudo matches arguments exactly, so the pager form is refused), and `NOEXEC:` prevents the allowed programs from executing any other program.
- Full paths only, so a fake program of the same name in the user's `PATH` cannot be substituted.

### Verification
```
$ sudo visudo -c
/etc/sudoers: parsed OK
/etc/sudoers.d/00-defaults: parsed OK
/etc/sudoers.d/10-developers: parsed OK
$ sudo -l -U admin1 | grep -oE 'use_pty|logfile=[^,]*|timestamp_timeout=[0-9]+'
use_pty
logfile=/var/log/sudo.log
timestamp_timeout=5                                                   ✅ M2-04
$ sudo -l -U dev1
User dev1 may run the following commands on srv01:
    (root) NOEXEC: /usr/bin/systemctl restart app.service, /usr/bin/systemctl --no-pager status
        app.service, /usr/bin/journalctl --no-pager -u app.service   ✅ M2-05
```

Tests as dev1 (`sudo su - dev1`), from `/var/log/sudo.log`:
```
dev1 : TTY=pts/1 ; PWD=/home/dev1 ; USER=root ; COMMAND=/usr/bin/systemctl restart app.service        (allowed — unit not yet created)
dev1 : command not allowed ; TTY=pts/1 ; PWD=/home/dev1 ; USER=root ; COMMAND=/bin/systemctl stop sshd     ✅ refused
dev1 : command not allowed ; TTY=pts/1 ; PWD=/home/dev1 ; USER=root ; COMMAND=/bin/journalctl -u app.service ✅ pager form refused
dev1 : command not allowed ; TTY=pts/1 ; PWD=/root ; USER=root ; COMMAND=/bin/bash                    ✅ sudo -i refused
```
Exit criterion met for dev1: every attempt to exceed the role is refused **and** logged with the user, terminal and exact command.

## 4. Requirement status

| ID | Requirement | Status |
|---|---|---|
| M2-01 | Accounts and groups per role matrix | ✅ |
| M2-02 | Root: strong password offline, console only; root SSH denied (M3) | 🟡 password set and stored; SSH denial in M3 |
| M2-03 | Only root UID 0; no empty password | ✅ |
| M2-04 | sudo for wheel with password, use_pty, logfile, timeout 5, drop-ins | ✅ |
| M2-05 | dev1 limited sudo, NOEXEC | ✅ |
| M2-06 | su restricted to wheel (pam_wheel) | ⬜ |
| M2-07 | pwquality | ⬜ |
| M2-08 | faillock via authselect | ⬜ |
| M2-09 | Password history 24 | ⬜ |
| M2-10 | SHA-512 hashing | ✅ |
| M2-11 | Password ageing | ⬜ |
| M2-12 | umask 027 | ⬜ |
| M2-13 | TMOUT 900 | ⬜ |
| M2-14 | /srv/app ACLs, /etc/app/app.env | ⬜ |
| M2-15 | Identity audit rules | ⬜ |
