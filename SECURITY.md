# Security Policy

QAZTECH (AISC Technologies Ltd) builds network-security instruments and embedded firmware. We treat vulnerability reports as engineering input and handle them under coordinated disclosure.

This file is the organization-wide default. A repository may add its own `SECURITY.md` with a narrower scope; that file takes precedence for its repository.

## Reporting a vulnerability

Do not open a public issue, discussion or pull request for a suspected vulnerability.

Use one of these private channels:

1. **GitHub private vulnerability reporting**: open the affected repository, then *Security → Report a vulnerability*.
2. **Email**: [rd@qaz.tech](mailto:rd@qaz.tech) with the subject line `SECURITY: <repository or product> <short summary>`.

The same contact is published at [https://qaz.tech/.well-known/security.txt](https://qaz.tech/.well-known/security.txt) (RFC 9116).

Please include:

- Affected repository, component, commit hash or release tag; for devices, firmware version and hardware revision.
- ESP-IDF version and target chip (`esp32s3`, `esp32c6`, `esp32p4`, ...) where relevant.
- Vulnerability class and impact as you understand it.
- Minimal steps or a proof of concept to reproduce.
- Whether you want to be credited, and under which name.

Reports are accepted in English.

## Our process and response targets

| Step | Target |
|---|---|
| Acknowledgement of receipt | 5 business days |
| Initial assessment (validity, severity, affected versions) | 15 business days |
| Status updates to the reporter | At least every 30 days until resolution |
| Coordinated public disclosure | Within 90 days of the report, or earlier once a fix is released; extended by mutual agreement for hardware or silicon-level issues |

Severity is rated with CVSS v4.0. Where a fix is released we publish a GitHub Security Advisory and request a CVE through GitHub when the issue qualifies.

Issues that originate in ESP-IDF, esptool, LVGL or Espressif silicon are reported by us to the upstream maintainer (for Espressif: the process referenced in the [ESP-IDF security policy](https://github.com/espressif/esp-idf/blob/master/SECURITY.md)), and we coordinate disclosure with them.

## Scope

In scope:

- Source code, build scripts and CI workflows in public repositories of this organization.
- The website `qaz.tech` and its subdomains operated by AISC Technologies Ltd.
- QAZTECH device firmware behaviour observable without modifying the hardware, on the latest released firmware.

Out of scope:

- Findings that depend on the absence of Secure Boot, flash encryption or debug lock on **prototype** hardware. Current prototypes (firmware v21) run without these features by design; they are planned for production units. Reports showing a practical impact beyond that known state are in scope.
- Physical attacks requiring decapsulation, fault injection or side-channel equipment against development hardware (we still welcome them as research; contact us first).
- Denial of service by volumetric traffic or radio jamming.
- Social engineering, phishing or physical intrusion against staff, partners or facilities.
- Third-party services and dependencies not maintained by us; report those upstream.
- Reports from automated scanners without a demonstrated impact.

## Safe harbour

We will not pursue legal action or file a complaint against research that:

- is carried out in good faith within the scope above;
- uses only devices, accounts and networks you own or are explicitly authorized to test;
- avoids privacy violations, data destruction and service degradation;
- stops at the minimum access needed to demonstrate the issue and does not retain data obtained;
- gives us a reasonable time to fix the issue before any public disclosure.

If in doubt whether an activity is covered, contact us before you start.

## Supported versions

| Component | Supported |
|---|---|
| Latest release (or `main` where no release exists) of each public repository | Yes |
| Older releases | Best effort; fixes are made on the latest release |
| Prototype device firmware (pre-production) | Fixes delivered in the next prototype build |

## Recognition

With your agreement, we credit reporters in the published advisory. We do not currently run a paid bug bounty.

---

AISC Technologies Ltd · Registered in England &amp; Wales, Company No. 16665302 · 71-75 Shelton Street, Covent Garden, London, WC2H 9JQ, United Kingdom
