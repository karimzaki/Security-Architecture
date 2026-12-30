# Security Architecture

My other repositories contain settings, queries and scripts for single products. This one explains the thinking that connects them: which framework to use, how to choose between options, how a small team responds to an incident, and the lessons that matter most.

## Portfolio and publishing

- [Project and concept showcase](portfolio/README.md) — curated project briefs, WordPress article outlines and LinkedIn descriptions.
- [Master portfolio catalog](https://github.com/karimzaki/Security-Architecture/blob/main/portfolio/catalog.md) — cross-repository project index and publication workflow.

Technical resources remain the source of truth. Portfolio entries are drafts for review, not claims of public release or production validation.

## Where to start

1. Read the [framework model](docs/framework-model.md) to see how WAF, CAF, Zero Trust and the benchmark work together.
2. Follow the [Zero Trust roadmap](zero-trust/README.md).
3. Study the [remote access decision](designs/remote-access-for-unmanaged-devices.md).
4. Read the [field notes](docs/field-notes.md) for 15 short lessons.

## Contents

| Area | What is there |
|---|---|
| [Framework model](docs/framework-model.md) | Which framework answers which question |
| [Field notes](docs/field-notes.md) | 15 short lessons, with pictures |
| [Visual flows](visuals/README.md) | 12 pictures, one lesson each |
| [Zero Trust roadmap](zero-trust/README.md) | Six stages with exit tests |
| [Remote access design](designs/remote-access-for-unmanaged-devices.md) | Unmanaged devices, options and decision |
| [Decision record template](designs/decision-record-template.md) | One page per decision |
| [Incident operating model](sops/incident-operating-model.md) | Severity, roles and RACI for a small team |
| [Change and exception process](sops/change-and-exception.md) | How a control goes live and how it is excused |
| [Control matrix](assessments/control-matrix.md) | Control to WAF, CAF, benchmark, ISO 27001 and evidence |
| [Workload review](assessments/waf-security-review.md) | Twelve questions from the WAF security checklist |

## Before you use it

Replace the values in `<ANGLE_BRACKETS>` with your own and try everything in a test environment first. The queries are checked with Microsoft's KQL parser and the scripts with the PowerShell parser (December 2026), but they have not been run in your tenant.

I write these guides from my experience with Microsoft security. The examples are general and do not describe a specific organization. I also check designs against the Well-Architected Framework, the Cloud Adoption Framework, Zero Trust and the Microsoft cloud security benchmark; [Security-Architecture](https://github.com/karimzaki/Security-Architecture) explains how.

## My other repositories

| Repository | Subject |
|---|---|
| [isoc](https://github.com/karimzaki/isoc) | SOC runbooks, hunting and practical scenarios |
| [Microsoft-Entra-ID](https://github.com/karimzaki/Microsoft-Entra-ID) | Identity, Conditional Access and privileged roles |
| [Microsoft-Intune](https://github.com/karimzaki/Microsoft-Intune) | Device hardening, remediations and BYOD |
| [Active-Directory](https://github.com/karimzaki/Active-Directory) | AD hardening and domain controller modernization |
| [Microsoft-Sentinel](https://github.com/karimzaki/Microsoft-Sentinel) | Analytics rules, cost and coverage |
| [Microsoft-Defender-XDR](https://github.com/karimzaki/Microsoft-Defender-XDR) | Exposure, custom detections and XDR operations |
| [Microsoft-Purview](https://github.com/karimzaki/Microsoft-Purview) | Labels, DLP and Endpoint DLP |
| [exchangeonline](https://github.com/karimzaki/exchangeonline) | Mail security and migrations |
| [Security-Automation](https://github.com/karimzaki/Security-Automation) | Safe automation patterns and scripts |

Karim Zaki, Microsoft security architect. These are my own views. Corrections are welcome: open an issue.
