---
tags: [pentesting, report-writing, pen-200]
source: https://portal.offsec.com/courses/pen-200-44065/learning/report-writing-for-penetration-testers-38648/writing-effective-technical-penetration-testing-reports-38715/technical-summary-38660
---
# Technical Summary (Pentest Report)

**PEN-200 → Report Writing for Penetration Testers → Writing Effective Technical Penetration Testing Reports → Technical Summary**
https://portal.offsec.com/courses/pen-200-44065/learning/report-writing-for-penetration-testers-38648/writing-effective-technical-penetration-testing-reports-38715/technical-summary-38660

Related: [[Ressources]] · [[RoE]]

## Where it sits in the report
1. Executive Summary (for management, non-technical)
2. Testing Environment Considerations
3. **Technical Summary** ← this section
4. Technical Findings & Recommendations (each vulnerability in detail, with steps to reproduce)
5. Appendices / Further Information / References

## What it is
The Technical Summary is a **list of all the key findings**, each with a short **summary and recommendation**, written for a **technical reader** (sysadmins, security team, developers).

It sits between the Executive Summary and the detailed findings:
- **Executive Summary:** business risk in plain language.
- **Technical Summary:** what's broken, at a glance, in technical terms.
- **Technical Findings:** host-by-host and vuln-by-vuln detail, with proof.

A technical reader should be able to read **only this section** and understand the main weaknesses and what to fix first.

## How to write it
- **Group findings by common area** (root cause / theme), not by host. This shows *systemic* problems (e.g., "patching is broken across the board") instead of a scattered list of CVEs.
- For each group, write a **short paragraph** covering:
  - **What** was found (and roughly where)
  - **Why it matters** (impact: code execution, data theft, DoS, privilege escalation…)
  - **What to do** (high-level remediation; the detailed fix goes in Technical Findings)
- Stay concise. No exploitation steps or screenshots here.

### Typical groupings

| Area | Examples of issues |
| --- | --- |
| User & Privilege Management | Excessive rights, shared/default accounts, weak password policy, no MFA |
| Architecture | Flat network, no segmentation, internal services exposed to the perimeter |
| Authorization | Broken access control, IDOR, horizontal/vertical privilege escalation |
| Patch Management | Outdated OS/software with public exploits, end-of-life systems |
| Integrity & Signatures | Unsigned code/packages, weak hashes (MD5/SHA-1), tampering possible |
| Authentication | Weak/cleartext creds, credential reuse, missing lockout |
| Access Control | Over-permissive shares/files/ACLs |
| Audit / Log Management | Attacks not logged or detected |
| Traffic & Data Encryption | Cleartext protocols, weak TLS, unencrypted sensitive data |
| Security Misconfigurations | Default configs, unnecessary services, verbose errors |

### Example entry (style used in the course)
> **Patch Management**
> Windows and Ubuntu operating systems that are not up to date were identified. These are vulnerable to publicly available exploits and could result in malicious code execution, theft of sensitive information, or denial of service impacting the infrastructure. Outdated applications increase the chance of an intruder gaining unauthorized access through known vulnerabilities. Patch management should be improved, and updates should be applied in conjunction with change management.

## Risk heat map
End the section with a **risk heat map** based on the **severity** of the vulnerabilities:
- Severity should be **adjusted to the client's context** (a "High" CVE on an isolated test box may be lower risk for this client).
- Ideally **agreed upon with a client security/risk representative**.
- Gives the reader an instant visual of where the risk concentrates (Likelihood × Impact).

| Impact ↓ / Likelihood → | Low | Medium | High |
| --- | --- | --- | --- |
| **High** | Medium | High | Critical |
| **Medium** | Low | Medium | High |
| **Low** | Info | Low | Medium |

## Key takeaways
- Audience: **technical staff**, not executives.
- **All key findings**, each with a summary and recommendation.
- **Group by theme** to expose root causes.
- **Brief**: details belong in *Technical Findings & Recommendations*.
- **Finish with a context-adjusted risk heat map.**
