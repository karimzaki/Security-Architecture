# Change and exception process

A security control can break normal work, so it needs a careful start. Sometimes a person or a system must be excluded from it. This page describes both processes: six steps to introduce a control, and the rules for an exception, which always has an owner and an end date.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| Report-only | The rule records what it would do, but does not block |

</details>

## A control goes live in six steps

| Step | Evidence |
|---|---|
| 1. Propose | [Decision record](../designs/decision-record-template.md) |
| 2. Measure | Report-only, audit or simulation results |
| 3. Pilot | Named users and devices, with success test |
| 4. Approve | Service owner accepts remaining impact |
| 5. Enforce | Change window, watcher, way back ready |
| 6. Confirm | Query result after 24 hours and 7 days |

## Exception request

| Field | Rule |
|---|---|
| Who and what | Smallest scope possible |
| Reason | Business need, not "the user asked" |
| Risk | What an attacker could do with it |
| Compensating control | At least one |
| Owner | A person, not a team |
| End date | 90 days at most, then review |
| Evidence | Link to approval |

## Monthly review

1. List every exclusion group and its members.
2. Remove expired entries.
3. Ask owners to renew with a fresh reason.
4. Report the number of exceptions and the oldest one.

Two or more exceptions for the same reason mean the design is wrong. Fix the design.

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | Operational Excellence; Security SE:01 and SE:11 |
| Cloud Adoption Framework | Govern and Manage |
| Zero Trust | Least privilege |
| Microsoft cloud security benchmark | Posture and Vulnerability Management (PV) |
| ISO/IEC 27001:2022 Annex A | A.5.1, A.8.9, A.8.32 |

## References

- [CAF Govern](https://learn.microsoft.com/azure/cloud-adoption-framework/govern/)
- [WAF security baseline](https://learn.microsoft.com/azure/well-architected/security/establish-baseline)

[Repository home](../README.md)
