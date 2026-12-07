# Findings register (Lynis / OpenSCAP)

Every audit finding gets a written decision: fixed in a milestone, quick win, or exception (X-09, section 2.2).

## Lynis baseline — 2026-12-07

- Lynis 3.1.7 (EPEL), `sudo lynis audit system --no-colors | tee ~/lynis-baseline.txt`
- **Hardening index: 73**, tests performed: 245, **warnings: 0**, suggestions: 33
- Context: measured after the M1 hardening items (partitions, mount options, GRUB password, banners, updates, service review) — not a pristine default install.
- Target (section 2.2): final index ≥ 80, each remaining item fixed or justified.

| Test ID | Lynis suggestion (short) | Decision | Where / status |
|---|---|---|---|
| BOOT-5264 | Harden system services | Planned | M4-08 / M4-18 systemd sandboxing |
| KRNL-5820 | Disable core dumps in limits.conf | Planned | M6-04 |
| AUTH-9229 | Password hashing rounds | Planned | M2-10 |
| AUTH-9282 | Expire dates for password accounts | Planned | M2-11 |
| AUTH-9286 | Minimum password age (login.defs) | Planned | M2-11 |
| AUTH-9286 | Maximum password age (login.defs) | Planned | M2-11 |
| AUTH-9328 | Default umask 027 | Planned | M2-12 |
| FILE-6336 | Swap mount options in fstab | **Fixed 2026-12-07** | `sw` added to swap options (cosmetic; Lynis expects `sw`/`swap` in field 4) |
| USB-1000 | Disable USB storage driver | Planned | M6-03 |
| STRG-1846 | Disable firewire storage driver | Planned | M6-03 |
| NAME-4404 | IP + FQDN in /etc/hosts | **Fixed 2026-12-07** | `192.168.159.10 srv01.lab.internal srv01` added |
| NETW-3200 | dccp not needed | Planned | M6-03 |
| NETW-3200 | sctp not needed | Planned | M6-03 |
| NETW-3200 | rds not needed | Planned | M6-03 |
| NETW-3200 | tipc not needed | Planned | M6-03 |
| SSH-7408 (×9) | Harden SSH configuration | Planned | M3-07 to M3-15 |
| LOGG-2154 | External logging host | Proposed exception | Out of scope (3.2: single server); mitigated by M7-03 sealed journal, M7-10 off-host AIDE copy |
| ACCT-9622 | Process accounting | To decide (M7) | Likely exception: auditd execution rules (M7-05) cover privileged commands |
| ACCT-9626 | sysstat accounting | To decide (M7) | Monitoring via Netdata/node_exporter (M7-12) |
| ACCT-9630 | auditd has empty ruleset | Planned | M2-15, M7-05 |
| TOOL-5002 | Automation tools present | Planned | M8 (Ansible) |
| FILE-7524 | Restrict file permissions | Planned | M6-06, M6-07 |
| KRNL-6000 | sysctl values differ from profile | Planned | M6-01 |
| HRDN-7222 | Restrict compilers to root | Planned | M6 (identify the compiler/assembler present; remove or restrict) |
| HRDN-7230 | Install a malware scanner | Proposed exception | Not in spec; integrity covered by AIDE (M7-09), SELinux, noexec mounts. Re-evaluate (ClamAV = MAY) |

Note: the baseline score (73) stays the recorded baseline; the two quick wins are reflected in the next Lynis run.

## OpenSCAP baseline — 2026-12-07

- OpenSCAP 1.3.16, scap-security-guide (AppStream), content `ssg-rl9-ds.xml`
- Profile: `xccdf_org.ssgproject.content_profile_cis_server_l1` (CIS RHEL 9 Benchmark, Level 1 – Server; reused for Rocky 9)
- Command: `sudo oscap xccdf eval --profile …cis_server_l1 --results ~/oscap-baseline-results.xml --report ~/oscap-baseline-report.html ssg-rl9-ds.xml` (no `--fetch-remote-resources`, no remediation)
- Files: `reports/baseline/oscap-baseline-report.html`, `reports/baseline/oscap-baseline-results.xml`

| Result | Count |
|---|---|
| pass | 178 |
| fail | 100 |
| notapplicable | 17 |
| notselected | 1245 (rules in the data stream outside this profile — not part of the score) |

**Pass rate = pass / (pass + fail) = 178 / 278 = 64.0 %** (target at M8: ≥ 90 %, each failed rule fixed or registered as an exception).

Failed rules: triage by area pending (most expected to map to M2 PAM/passwords, M3 SSH/firewall, M6 sysctl/modules/permissions, M7 audit rules/AIDE/journald).
