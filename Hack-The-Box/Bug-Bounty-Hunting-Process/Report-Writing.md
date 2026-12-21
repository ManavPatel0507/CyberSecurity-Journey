# Writing a Good Report

## Anatomy of a Bug Report

A clear, concise, reproducible report. If the triage team can't follow it in 5 minutes, it's not good enough.

| Element | Purpose |
|---------|---------|
| **Title** | Vuln type + affected endpoint/domain + impact (one line) |
| **CWE & CVSS** | Standardized weakness class + severity score |
| **Description** | Root cause of the vulnerability |
| **Proof of Concept** | Step-by-step reproduction (the most critical part) |
| **Impact** | What an attacker achieves + business impact / max damage |
| **Remediation** | *(Optional)* Suggested fix |

> 📌 For less-mature companies: **translate tech → business language.** "RCE on the payment endpoint" > "stack-based buffer overflow in `auth_handler.c`."

## CWE — Common Weakness Enumeration

- Community-developed list of software/hardware weakness types (MITRE).
- Acts as a **common language** between hunters and vendors.
- For a vulnerability chain → cite the CWE of the **initial** vuln.
- Reference: [cwe.mitre.org](https://cwe.mitre.org)

## CVSS v3.1 — Base Score

> The published standard for communicating vulnerability severity worldwide. Use the [CVSS Calculator](https://www.first.org/cvss/calculator/3.1) — only the **Base Score** matters for reports.

| Metric | Options | What it means |
|--------|---------|---------------|
| **Attack Vector (AV)** | N / A / L / P | How the vuln is reached (Network → Physical) |
| **Attack Complexity (AC)** | L / H | Special prep needed? Low = repeatable, High = specific conditions |
| **Privileges Required (PR)** | N / L / H | Unauthenticated → Admin |
| **User Interaction (UI)** | N / R | Attacker acts alone vs. victim must click/visit |
| **Scope (S)** | U / C | Affected component only vs. bleeds into other components |
| **Confidentiality (C)** | N / L / H | Info disclosure: none → partial → full control |
| **Integrity (I)** | N / L / H | Data modification: none → limited → full control |
| **Availability (A)** | N / L / H | Service impact: none → degraded → DoS |

### Quick Cheat-Sheet
N = Network L = Low / Local N = None U = Unchanged
A = Adjacent H = High R = Required C = Changed


## Worked Examples

### ① RCE — Cisco ASA Buffer Overflow (CVE-2016-1287)

| Metric | Value | Why |
|--------|-------|-----|
| AV | Network | Exposed to the internet via VPN |
| AC | Low | Run the public exploit, done |
| PR | None | Unauthenticated |
| UI | None | No user involved |
| Scope | Unchanged | Pivots possible but vuln itself is contained |
| C / I / A | High / High / High | Full reverse shell → read, write, deny service |

**→ 9.8 (Critical)**

### ② Stored XSS — Admin Panel (Malicious Admin → Other Admins)

| Metric | Value | Why |
|--------|-------|-----|
| AV | Network | Over the internet |
| AC | Low | Just store the payload in the DB |
| PR | **High** | Needs admin access to the panel |
| UI | None | Other admins hit it by visiting a regular page |
| Scope | **Changed** | Vuln in webserver, impact in browser |
| C / I | Low / Low | DOM access; minor data tampering |
| A | None | Can't DoS via XSS |

**→ 5.5 (Medium)**

> ⚠️ Notice the drop from 9.8 → 5.5 purely from **Privileges: High** + **Scope: Changed** + lower CIA impact. Always justify each metric in your report.

## Reference Reports

- [SSRF in Exchange → ROOT on all instances](https://hackerone.com/reports) (HackerOne)
- [RCE in Slack desktop apps](https://hackerone.com/reports)
- [XSS on HackerOne careers page](https://hackerone.com/reports)
- HackerOne → **Submitting Reports** docs for the actual submission flow.
