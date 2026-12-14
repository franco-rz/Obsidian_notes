---
tags: [pentesting, report-writing, pen-200]
source: https://portal.offsec.com/courses/pen-200-44065/learning/report-writing-for-penetration-testers-38648/writing-effective-technical-penetration-testing-reports-38715/technical-summary-38660
---
# Technical Summary (Pentest Report)

**PEN-200 → 5. Report Writing for Penetration Testers → 5.2 Writing Effective Technical Penetration Testing Reports → 5.2.5 Technical Summary**
https://portal.offsec.com/courses/pen-200-44065/learning/report-writing-for-penetration-testers-38648/writing-effective-technical-penetration-testing-reports-38715/technical-summary-38660

Up: [[Reporting]] · Related: [[RoE]]

## Where it sits in the report
1. **Executive Summary** (5.2.3): for management. Covers scope, timeframe, RoE, trends, and what the client did well.
2. **Testing Environment Considerations** (5.2.4): the first section of the full report. Lists limitations or extenuating circumstances (positive / neutral / negative outcome).
3. **Technical Summary** (5.2.5) ← this section
4. **Technical Findings and Recommendations** (5.2.6): full technical details of each finding, usually in a table. Includes evidence, steps to replicate, and remediation.
5. **Appendices, Further Information, and References** (5.2.7)

## What it is
> "A list of all the key findings in the report, written out with a summary and recommendation for a technical person, like a security architect, to briefly learn what needs to be done."

- **Audience:** a technical reader (e.g., a **security architect**). This matches the course's second audience: technical staff who implement the fixes (5.2.2).
- **Content:** **all key findings**, each with a **summary** and a **recommendation**.
- **Goal:** let the reader *briefly* learn what needs to be done. The full details belong in *Technical Findings and Recommendations*.

## Group findings into common areas
Findings are grouped by **common area**, not in the order they were found.
> Example from the course: all weak account password issues are grouped together, **regardless of the testing timeline**.

Example structure given in the course:
1. User and Privilege Management
2. Architecture
3. Authorization
4. Patch Management
5. Integrity and Signatures
6. Authentication
7. Access Control
8. Audit, Log Management and Monitoring
9. Traffic and Data Encryption
10. Security Misconfigurations

## Example: Patch Management (Listing 8)
> **4. Patch Management**
> Windows and Ubuntu operating systems that are not up to date were identified. These are shown to be vulnerable to publicly-available exploits and could result in malicious execution of code, theft of sensitive information, or cause denial of services which may impact the infrastructure. Using outdated applications increases the possibility of an intruder gaining unauthorized access by exploiting known vulnerabilities. Patch management ought to be improved and updates should be applied in conjunction with change management.

How the example is built:

| Part | In the example |
| --- | --- |
| What was found | Out-of-date Windows and Ubuntu systems |
| Impact | Public exploits → code execution, theft of sensitive info, DoS, unauthorized access |
| Recommendation | Improve patch management; apply updates in conjunction with change management |

## End with a risk heat map
> "The section should finish with a risk heat map based on vulnerability severity adjusted as appropriate to the client's context, and as agreed upon with a client security risk representative if possible."

- Base it on **vulnerability severity**.
- **Adjust** severity to the **client's context**.
- If possible, **agree on it with a client security risk representative**.

Context from the rest of the module:
- **Technical severity ≠ business risk** (5.2.6). A vulnerability score only reflects technical severity, even when adjusted for likelihood. To reflect business risk, work with the client's risk team.
- **Same finding, different risk** (5.2.1). A missing patch at a hospital (Client A) might be handled by isolating devices on their own subnet. At a bank (Client B), the same missing patch could be a foothold and may need to be reported as **critical**.

## Key takeaways
- A list of **all key findings**, each with a **summary + recommendation**.
- Written for a **technical person** (e.g., a security architect) to **briefly** learn what needs to be done.
- **Group findings by common area**, regardless of the testing timeline.
- **Finish with a risk heat map**, adjusted to the client's context and ideally agreed upon with the client's risk representative.
