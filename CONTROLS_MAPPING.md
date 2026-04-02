# CIS / NIST Control Mapping — ansible-ubuntu-mini-hardening

This document maps each Ansible role from
[ansible-ubuntu-mini-hardening](https://github.com/MickaxL/ansible-ubuntu-mini-hardening)
to the corresponding CIS Benchmark (Ubuntu Linux) and NIST SP 800-53 controls.

The goal is to demonstrate the link between technical hardening implementation and
compliance frameworks — showing not just *what* each role does, but *why* it matters
from a governance perspective.

**References:**
- [CIS Ubuntu Linux Benchmark v2.0.0](https://www.cisecurity.org/benchmark/ubuntu_linux)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)

---

## Role: ssh-hardening

Hardens the SSH daemon configuration to prevent unauthorized remote access.

| Configuration applied | CIS Control | NIST 800-53 | Rationale |
|----------------------|-------------|-------------|-----------|
| PermitRootLogin no | 5.2.4 — Ensure SSH root login is disabled | AC-6 (Least Privilege) | Direct root login bypasses accountability. Administrators should use named accounts and sudo for traceability. |
| PasswordAuthentication no | 5.2.8 — Ensure SSH password authentication is disabled | IA-2 (Identification and Authentication) | Password-based authentication is vulnerable to brute-force attacks. Key-based authentication provides stronger assurance of identity. |
| KbdInteractiveAuthentication no | 5.2.8 — (same control) | IA-2 | Disabling keyboard-interactive authentication closes an alternative path that could bypass the PasswordAuthentication setting. |
| sshd_config permissions 0600 | 5.2.1 — Ensure permissions on /etc/ssh/sshd_config are configured | AC-3 (Access Enforcement) | Restricting read/write access to root only prevents unauthorized users from viewing or modifying SSH security settings. |
| Configuration validated before apply (sshd -t) | — | CM-3 (Configuration Change Control) | Validating configuration before applying prevents service disruption from syntax errors — a change management best practice. |
| Backup created before overwrite | — | CM-3 (Configuration Change Control) | Creating a backup before modifying critical configuration files enables rollback in case of issues. |

---

## Role: perm-hardening

Enforces strict file permissions on critical system files to limit unauthorized access.

| Configuration applied | CIS Control | NIST 800-53 | Rationale |
|----------------------|-------------|-------------|-----------|
| /etc/passwd — root:root, 0644 | 6.1.3 — Ensure permissions on /etc/passwd are configured | AC-3 (Access Enforcement) | /etc/passwd contains user account information. World-readable is acceptable (applications need it), but only root should modify it. |
| /etc/shadow — root:root, 0600 | 6.1.4 — Ensure permissions on /etc/shadow are configured | AC-3 (Access Enforcement), IA-5 (Authenticator Management) | /etc/shadow contains password hashes. If readable by non-root users, hashes can be extracted and cracked offline. Mode 0600 restricts access to root only. |
| /etc/ssh/sshd_config — root:root, 0600 | 5.2.1 — Ensure permissions on /etc/ssh/sshd_config are configured | AC-3 (Access Enforcement) | SSH daemon configuration controls remote access security. Unauthorized modification could weaken authentication or open backdoors. |

---

## Role: disable_ipv6

Disables IPv6 at the kernel level via GRUB boot parameters.

| Configuration applied | CIS Control | NIST 800-53 | Rationale |
|----------------------|-------------|-------------|-----------|
| ipv6.disable=1 in GRUB | 3.1.1 — Ensure IPv6 status is identified | CM-7 (Least Functionality) | If IPv6 is not required by the organization, disabling it reduces the network attack surface. IPv6 can introduce additional complexity and potential misconfigurations that attackers may exploit. |
| System reboot after GRUB change | — | CM-3 (Configuration Change Control) | Kernel parameters modified via GRUB only take effect after reboot. The automated reboot ensures the hardening is actually applied, not just configured. |

**Note:** Disabling IPv6 is a trade-off. CIS recommends identifying whether IPv6 is in use before disabling it. In environments where IPv6 is required (dual-stack networks, modern cloud infrastructure), this role should not be applied. This is documented here as a conscious decision, not a blanket recommendation.

---

## Role: update-system

Automates system patching to ensure known vulnerabilities are remediated promptly.

| Configuration applied | CIS Control | NIST 800-53 | Rationale |
|----------------------|-------------|-------------|-----------|
| apt update + upgrade | 1.9 — Ensure updates, patches, and additional security software are installed | SI-2 (Flaw Remediation) | Unpatched systems are the most common attack vector. Regular patching closes known vulnerabilities before they can be exploited. |
| autoremove + autoclean | — | CM-7 (Least Functionality) | Removing unused packages reduces the attack surface. Orphaned packages may contain unpatched vulnerabilities. |
| Conditional reboot if required | — | SI-2 (Flaw Remediation) | Some patches (especially kernel updates) only take effect after reboot. Checking /var/run/reboot-required and rebooting when needed ensures patches are fully applied. |
| cache_valid_time: 3600 | — | CM-3 (Configuration Change Control) | Avoiding redundant cache refreshes when the playbook runs multiple times within a short period reduces unnecessary load and network traffic. |

---

## Role: useless_services

Removes unnecessary and potentially insecure services to reduce the attack surface.

| Configuration applied | CIS Control | NIST 800-53 | Rationale |
|----------------------|-------------|-------------|-----------|
| Remove telnet | 2.3.4 — Ensure telnet client is not installed | CM-7 (Least Functionality), SC-8 (Transmission Confidentiality) | Telnet transmits data including credentials in cleartext. Its presence — even as a client — indicates a potential for insecure practices. |
| Remove rsh-client | 2.3.2 — Ensure rsh client is not installed | CM-7 (Least Functionality), SC-8 (Transmission Confidentiality) | Remote shell (rsh) uses no encryption. It has been superseded by SSH and has no legitimate use on modern systems. |
| Remove xinetd | 2.1.1 — Ensure xinetd is not installed | CM-7 (Least Functionality) | xinetd is a legacy super-server daemon that manages network services. Most of the services it manages are insecure by modern standards. Removing it eliminates a class of potential vulnerabilities. |
| Packages purged (not just removed) | — | CM-7 (Least Functionality) | Using purge instead of remove also deletes configuration files, ensuring no residual configuration could be leveraged to reinstall or reactivate the service. |

---

## Summary Matrix

| Role | CIS Controls | NIST Families |
|------|-------------|---------------|
| ssh-hardening | 5.2.1, 5.2.4, 5.2.8 | AC-3, AC-6, IA-2, CM-3 |
| perm-hardening | 5.2.1, 6.1.3, 6.1.4 | AC-3, IA-5 |
| disable_ipv6 | 3.1.1 | CM-7, CM-3 |
| update-system | 1.9 | SI-2, CM-7, CM-3 |
| useless_services | 2.1.1, 2.3.2, 2.3.4 | CM-7, SC-8 |

**Total: 11 CIS controls addressed across 6 NIST 800-53 families (AC, IA, CM, SI, SC).**