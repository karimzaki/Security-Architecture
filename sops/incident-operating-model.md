# Incident operating model for a small team

Books describe security teams with three levels of analysts working day and night. Many companies have three or four people. This page shows how a small team can handle an incident: who does what, how fast, and what must be true before the case is closed.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| RACI | Responsible, Accountable, Consulted, Informed |

</details>

## Roles

| Code | Role | Does |
|---|---|---|
| SO | Security Operator | Watches the queue, validates, adds first evidence |
| IR | Incident Response Lead | Investigates, contains, leads the timeline |
| SA | Security Admin | Changes controls, checks indicators, follows up fixes |
| SH | Section Head | Sets priority, informs management, approves closure |

One person can hold two roles. The person who investigates should not be the one who approves closure.

## Severity

| Level | Meaning | First action | Update |
|---|---|---|---|
| P0 | Active attack on critical service, or ransomware | Immediately, call people | Every hour |
| P1 | Confirmed compromise, limited scope | 30 minutes | Every 4 hours |
| P2 | Likely true, no confirmed impact | 4 hours | Daily |
| P3 | Low risk or policy event | 1 working day | At closure |

Times are starting points for agreement with the business.

## RACI

| Activity | SO | IR | SA | SH |
|---|---|---|---|---|
| Triage | R | C | I | A |
| Investigation | C | R | C | A |
| Containment | I | R | R | A |
| Recovery | I | C | R | A |
| Management contact | I | C | I | R/A |
| Rule tuning | C | C | R | A |
| Closure | C | R | C | A |

## Seven phases

Prepare, detect, triage, contain, eradicate, recover, learn. **Preserve evidence before you contain** when delay is safe. Export sign-ins, device timeline and mail trace first.

## Closure gate

A case closes only when all are true:

- [ ] Cause is stated, or stated as unknown with the reason
- [ ] Scope is proven by a query, not by memory
- [ ] Account, device and mail checks are complete
- [ ] For hybrid users, the cloud password date is newer than the incident
- [ ] Indicators are added with expiry, or a reason not to
- [ ] Management contact is recorded
- [ ] One improvement has an owner and date

## Work in Defender cases

Use a case for each incident that needs people, and give every task one owner. Discuss false positives in a separate generic case, so the lesson is not lost in a closed incident. Task emails are described in [Microsoft-Defender-XDR](https://github.com/karimzaki/Microsoft-Defender-XDR/blob/main/docs/case-task-notifications.md).

## Measures

Time to acknowledge, time to contain, reopened cases, false positive rate by rule, and improvements finished on time.

Runbooks for phishing, password spray, ransomware and more are in [isoc](https://github.com/karimzaki/isoc).

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Security SE:12; Operational Excellence |
| Cloud Adoption Framework | Secure and Manage |
| Zero Trust | Assume breach |
| Microsoft cloud security benchmark | Incident Response (IR) |
| ISO/IEC 27001:2022 Annex A | A.5.24, A.5.25, A.5.26, A.5.27, A.5.28 |

## References

- [Microsoft incident response playbooks](https://learn.microsoft.com/security/operations/incident-response-playbooks)
- [Case management](https://learn.microsoft.com/defender-xdr/manage-cases)
- [WAF incident response](https://learn.microsoft.com/azure/well-architected/security/incident-response)

[Repository home](../README.md)
