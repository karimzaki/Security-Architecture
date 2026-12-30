# Zero Trust roadmap for a hybrid organization

Zero Trust means that no user, device or network is trusted automatically. Every request is checked. I divide the work into six stages, and a stage is finished when its test passes.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| Conditional Access | Rules in Entra ID that decide who can sign in, from where and with what proof |
| MFA | Multifactor authentication: a second proof besides the password |
| PIM | Privileged Identity Management: administrator rights only when needed and for a limited time |
| NTLM | Old Windows sign-in method that attackers can misuse |
| LDAP | The protocol that applications use to read Active Directory |
| Credential Guard | Windows feature that protects passwords in memory |
| DLP | Data loss prevention: rules that stop sensitive data from leaving |
| EDR | Endpoint detection and response: watches computers for attacks |

</details>

## Six stages

| Stage | Outcome | Main work | Exit test |
|---|---|---|---|
| 0. Recover | We cannot be locked out | Emergency access, backup of configuration, log coverage | Emergency sign-in tested and alerted |
| 1. Identity | A password alone is not enough | MFA, legacy block, risk policies, admin roles | No successful sign-in outside policy without a reason |
| 2. Devices | Access depends on device state | Onboarding, compliance, hardening profiles | Unmanaged devices take the browser path only |
| 3. Directory | On-premises is not the weak side | LDAP, NTLM, delegation, Credential Guard | Coverage query above the agreed target |
| 4. Data | Protection follows the content | Labels, DLP, Endpoint DLP | Label-loss test is caught |
| 5. Operations | We find failures before attackers use them | Rules with owners, cases, exercises | One tabletop exercise per quarter |

Stages overlap. The exit tests do not. I do not call a stage finished because a policy is on.

## Why identity before network

Most cloud access does not cross a company firewall. Identity and device state are the controls that are always present. The network still matters: segmentation limits what an attacker reaches after a mistake.

## Principle to control

| Principle | Control | Evidence |
|---|---|---|
| Verify explicitly | Conditional Access with risk and device state | [Sign-ins without policy](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/identity-protection/hunting/signins-without-policy.kql) |
| Least privilege | PIM, scoped roles, application scoping | [Role audit](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/scripts/Get-EntraRoleAudit.ps1) |
| Assume breach | EDR, identity sensors, segmentation, rehearsed response | [Sensor gaps](https://github.com/karimzaki/Microsoft-Defender-XDR/blob/main/advanced-hunting/sensor-coverage-gaps.kql) |

## Report progress to management

| Say | Do not say |
|---|---|
| "96% of admin sign-ins used phishing-resistant MFA" (use your own number) | "MFA is enabled" |
| "Four servers still need NTLM; owners and dates are named" | "NTLM project 80% done" |
| "We restored access with the emergency account in nine minutes" (use your own number) | "Break-glass exists" |

Secure Score helps find work. It does not measure risk, so I do not use it as the target.

## Framework alignment

| Framework | Mapping |
|---|---|
| Well-Architected Framework | All pillars, led by Security SE:01 |
| Cloud Adoption Framework | Strategy, Plan, Secure and Manage |
| Zero Trust | All three principles |
| Microsoft cloud security benchmark | All domains |
| ISO/IEC 27001:2022 Annex A | A.5.1, A.5.4 |

## References

- [Zero Trust adoption framework](https://learn.microsoft.com/security/zero-trust/adopt/zero-trust-adoption-overview)
- [Zero Trust guidance](https://learn.microsoft.com/security/zero-trust/zero-trust-overview)
- [Microsoft Secure Score](https://learn.microsoft.com/defender-xdr/microsoft-secure-score)

[Repository home](../README.md)
