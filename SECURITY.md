# Security Policy

This policy covers the **Bisq 2 Node package for StartOS**, including its build
scripts, any patches it carries, and how it runs the node, displays pairing
codes, and backs up or restores node data.

For vulnerabilities in Bisq 2 itself, follow the
[Bisq 2 security policy](https://github.com/bisq-network/bisq2/security/policy).

## Reporting a vulnerability

[Report a StartOS package vulnerability privately to the Bisq maintainers](https://github.com/bisq-network/bisq2-startos/security/advisories/new).
Use this form even if you installed the package from the StartOS Community
Registry. Keep vulnerability details out of public issues, pull requests, and
discussions.

Please include the following details in your report.

- The exact package version shown in StartOS, including the revision
  (for example, `2.1.16.0:0`), and your StartOS version.
- What access an attacker needs and what they could do or learn.
- Steps to reproduce the issue, ideally from a fresh install. If it only occurs
  after an upgrade or restore, include the previous package version.
- Whether you would like credit in the release notes and which name to use.

A pairing code can grant control of the node. Redact pairing codes, QR images,
private keys, and other credentials from logs and screenshots before sharing them.
Please coordinate public disclosure with the maintainers so users have time to
update.
