# Anurag Paudel — Cybersecurity & Risk Portfolio 🔐

Cybersecurity practitioner with an engineering background and an MBA, working where security
meets the business: risk, governance, third-party assurance and vulnerability management.
Before this I co-founded and ran a technology company that won 13 government contracts in
Nepal, which is where I learned what a control actually costs the people who have to live
with it.

**Currently seeking roles in GRC, third-party risk, security analysis or vulnerability management.**

---

## 🛡️ Vulnerability Management

**[Vulnerability Remediation Cycle](https://github.com/paudel01anurag/vulnerability-remediation-cycle)** — Tenable, Windows Server 2025

One full remediation cycle on a deliberately vulnerable lab server: seven credentialed scans,
six remediation rounds, and a rescan after every fix. 21 of 24 baseline findings closed,
including every critical and high. Grouping by root cause showed that 17 of the 24 traced
back to one end-of-life application.

**[Windows 11 DISA STIG Remediation](https://github.com/paudel01anurag/windows-11-stig-remediation)** — PowerShell

Ten findings from credentialed Tenable compliance scans against the DISA Windows 11 STIG,
each closed with its own remediation script and confirmed by a rescan. Registry policy,
audit policy and Kerberos settings, one script per STIG ID with built-in verification.

**[Statue Capital Inc. Vulnerability Management Program](https://github.com/paudel01anurag/statue-capital-vulnerability-management)** — *in progress*

A vulnerability management program run end to end for a fictional 18-person ecommerce
company: written policy, asset inventory, scanning, risk-based prioritisation,
change-managed remediation, risk exceptions and metrics. The plan and the policy are
published: criticality tiers, remediation deadlines, an exception process and a mapping to
NIST SP 800-53, CIS Controls and PCI DSS. The lab is built: four hosts in Azure (two
Ubuntu, two Windows Server), each with documented weaknesses, a scanning account and a
snapshot. The asset register and the baseline are done: four credentialed scans returned
1,165 findings, 247 of them Critical by CVSS. Prioritisation is done: with EPSS and the
CISA KEV catalog applied under the policy, 363 findings are Critical, and the 1,165
findings come down to 20 fixes. Remediation is under way: seven change-managed updates
took both web servers from 522 findings each to 9 reported, the finance server from 29
to 5 and the workstation from 92 to 4, each confirmed by a rescan. One more change was a
planned failure, to test the rollback: the server was restored from its snapshot in under
four minutes. On the first deadline, 271 of 311 Critical findings were closed and
confirmed; the 8 that were missed are recorded in an overdue report with a dated plan,
and 7 of them have been closed since. The last one, a database past end of support,
cannot be patched: it is covered by a 30-day risk exception with a compensating control,
a firewall restriction that failed its first test and was corrected before approval. The
second deadline was missed: the workstation's 52 Critical findings were closed four days
late, and that is reported too. Settings fixes and metrics are next.

## 🔍 Digital Forensics & Incident Response

**[MySQL Database Extortion Case Study](https://github.com/paudel01anurag/mysql-dfir-case-study)**

Full incident response lifecycle on a controlled lab compromise, investigated with KQL,
Microsoft Defender for Endpoint and MySQL audit logs, and taken through containment,
credential rotation, hardening, verified backup restoration and recovery validation.

The report deliberately separates confirmed findings from investigative leads and evidence
gaps. It does not claim exfiltration or host persistence, because the telemetry does not
support either.

## 🎯 Threat Hunting

**[Threat Hunting Lab](https://github.com/paudel01anurag/threat-hunting-lab)** — KQL in
Microsoft Sentinel and Defender for Endpoint

Fourteen completed hunts on the LogN Pacific and Cyber Range platforms, 392 flags, each
worked from a brief alone with no dashboards or starting indicators. They span
phishing to domain compromise and source-code theft, MFA fatigue to business email
compromise and wire fraud, malware hidden inside legitimate services, two intrusions driven
by an autonomous AI agent, a double-extortion ransomware crew that took a Windows domain
overnight, a malware-free state-sponsored APT found only because a proactive hunt went
looking, and an internet-facing AI agent builder turned into an execution service while
its alerts fired all night into a queue nobody was reading.

## 🌐 Web Security Research

**[Multi-Vector Web Risk Analysis — 99,987 Domain Study](https://github.com/paudel01anurag/web-security-header-analysis)** — master's final project

A passive five-vector risk assessment of 99,987 domains from the Tranco list, scoring HTTP
security headers, DNS and email authentication, TLS, attack surface and third-party
dependency integrity under CVSS-inspired weighting. 99.99% scan coverage.

> **94.2% of sites loading external JavaScript ship no Subresource Integrity hashes.** Of
> 35,083 sites pulling in third-party code, only 315 verify it. That is an unguarded
> supply-chain path across almost the entire sample.
>
> **95.1% of sites would look at least 20 points safer under any single-vector audit** than
> under the composite score. One tool is not an assessment.

DNSSEC sits at 4.9% adoption and Content-Security-Policy at 16.4%, while TLS 1.3 reaches
88.3% and not a single domain negotiated TLS 1.1 or below. TLS modernisation succeeded.
Everything else stalled.

[Full findings report](https://github.com/paudel01anurag/web-security-header-analysis/blob/main/analysis/findings.md)
· [Figures](https://github.com/paudel01anurag/web-security-header-analysis/tree/main/analysis/figures)
· [Data tables](https://github.com/paudel01anurag/web-security-header-analysis/tree/main/analysis/tables)

## 💻 Software & Product

**[DueKhata — Subscription Tracker](https://github.com/paudel01anurag/duekhata-subscription-tracker)**

A Windows desktop app I built and ship: single-file executable, 135 unit tests on every
push, changelog, MIT licence. Fully local by design — no account, no server, no network
access.

---

## 🎓 Education

- **M.S. Informatics**, concentration in Cybersecurity — University of Louisiana at Lafayette, 2026
- **MBA, Information Technology** — Tribhuvan University, Nepal, 2022
- **B.E. Computer Engineering** — Tribhuvan University, Nepal, 2019

## 🛠️ Tools & Technologies

`Microsoft Sentinel` · `Defender for Endpoint` · `KQL` · `Tenable` · `Azure` · `Entra ID` ·
`Python` · `PowerShell` · `SQL` · `MITRE ATT&CK` · `NIST CSF`

---

## 🤝 Connect

- 📧 paudel01anurag@gmail.com
- 💼 [LinkedIn](https://www.linkedin.com/in/paudel01anurag/)
