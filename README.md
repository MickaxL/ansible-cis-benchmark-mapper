# Ansible CIS Benchmark Mapper

Compliance mapping between the Ansible roles in
[ansible-ubuntu-mini-hardening](https://github.com/MickaxL/ansible-ubuntu-mini-hardening)
and industry-standard security frameworks.

## Purpose

This project bridges the gap between technical hardening implementation and security
governance. Each Ansible role is mapped to specific CIS Benchmark (Ubuntu Linux) and
NIST SP 800-53 Rev. 5 controls, with documented rationale explaining *why* each
configuration matters from a compliance perspective.

## What's inside

- **[CONTROLS_MAPPING.md](CONTROLS_MAPPING.md)** — Full mapping of 5 Ansible roles
  to 11 CIS controls across 6 NIST 800-53 control families (AC, IA, CM, SI, SC).

## Frameworks referenced

- **CIS Ubuntu Linux Benchmark v2.0.0** — Prescriptive configuration guidelines for
  Ubuntu systems, widely used for compliance auditing.
- **NIST SP 800-53 Rev. 5** — Comprehensive security and privacy control catalog
  used by organizations worldwide, originally developed for U.S. federal systems
  but adopted internationally (including in EU contexts via ISO 27001 alignment).

## Why this matters

In consulting and enterprise environments, security teams don't just harden systems —
they justify every configuration against a recognized framework. This mapping
demonstrates the ability to:

- Translate technical controls into governance language
- Identify which compliance requirements a hardening measure addresses
- Document security decisions with clear rationale
- Bridge the gap between technical implementation and audit/compliance teams

## Related project

The Ansible roles being mapped are implemented in:
[ansible-ubuntu-mini-hardening](https://github.com/MickaxL/ansible-ubuntu-mini-hardening)

## Author

**Mickaël Paquet** — [GitHub](https://github.com/MickaxL) |
[LinkedIn](https://www.linkedin.com/in/mickael-paquet-7a0638312)