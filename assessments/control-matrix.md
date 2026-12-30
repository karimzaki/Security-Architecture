# Control matrix

This table connects each security control to the frameworks and to a query, script or guide that can prove it. Use it to prepare for an audit or to review your own environment.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| MFA | Multifactor authentication: a second proof besides the password |
| NTLM | Old Windows sign-in method that attackers can misuse |
| LDAP | The protocol that applications use to read Active Directory |
| EDR | Endpoint detection and response: watches computers for attacks |
| BYOD | Bring your own device: private devices used for work |
| WAF | Well-Architected Framework: how to judge the design of a system |
| CAF | Cloud Adoption Framework: how to plan and run cloud adoption |
| MCSB | Microsoft cloud security benchmark: a list of recommended controls |

</details>

Use this as the index for an assessment. Open the evidence, record the date and the result, and name an owner.

| Control | WAF | CAF | MCSB domain | ISO 27001:2022 | Evidence |
|---|---|---|---|---|---|
| Emergency access accounts | SE:05 | Ready | PA | A.8.2 | [Microsoft-Entra-ID](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/identity-protection/hunting/emergency-account-activity.kql) |
| MFA for all users | SE:05 | Secure | IM | A.8.5 | [Microsoft-Entra-ID](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/identity-protection/hunting/signins-without-policy.kql) |
| Risk-based access | SE:05, SE:10 | Secure | IM, LT | A.8.5 | [Microsoft-Entra-ID](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/identity-protection/README.md) |
| Least privilege roles | SE:05 | Govern | PA | A.5.18, A.8.2 | [Microsoft-Entra-ID](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/scripts/Get-EntraRoleAudit.ps1) |
| Application permissions | SE:05, SE:09 | Govern | IM, PA | A.5.15 | [Security-Automation](https://github.com/karimzaki/Security-Automation/blob/main/graph-api/Get-GraphAppPermissionAudit.ps1) |
| Device hardening | SE:01, SE:08 | Secure | PV, ES | A.8.9 | [Microsoft-Intune](https://github.com/karimzaki/Microsoft-Intune/blob/main/security-baselines/configuration-progress.kql) |
| BYOD protection | SE:03, SE:05 | Secure | DP, ES | A.8.1 | [Microsoft-Intune](https://github.com/karimzaki/Microsoft-Intune/blob/main/docs/byod-app-protection.md) |
| LDAP and NTLM hardening | SE:05, SE:08 | Secure | IM, PV | A.8.5 | [Active-Directory](https://github.com/karimzaki/Active-Directory/blob/main/assessment/hardening-coverage.kql) |
| Vulnerability management | SE:08 | Manage | PV | A.8.8 | [Microsoft-Defender-XDR](https://github.com/karimzaki/Microsoft-Defender-XDR/blob/main/advanced-hunting/exploitable-critical-by-product.kql) |
| EDR coverage | SE:08, SE:10 | Manage | ES | A.8.7 | [Microsoft-Defender-XDR](https://github.com/karimzaki/Microsoft-Defender-XDR/blob/main/advanced-hunting/sensor-coverage-gaps.kql) |
| Data classification | SE:03 | Govern | DP | A.5.12, A.5.13 | [Microsoft-Purview](https://github.com/karimzaki/Microsoft-Purview/blob/main/sensitivity-labels/README.md) |
| Data loss prevention | SE:03, SE:10 | Secure | DP | A.8.12 | [Microsoft-Purview](https://github.com/karimzaki/Microsoft-Purview/blob/main/docs/hunting/label-removed-or-changed.kql) |
| Mail authentication | SE:06, SE:08 | Secure | NS | A.5.14 | [exchangeonline](https://github.com/karimzaki/exchangeonline/blob/main/scripts/Test-MailDomainAuthentication.ps1) |
| Logging coverage | SE:10 | Manage | LT | A.8.15 | [Microsoft-Sentinel](https://github.com/karimzaki/Microsoft-Sentinel/blob/main/analytics-rules/log-source-went-silent.kql) |
| Threat detection | SE:10 | Manage | LT | A.8.16 | [Microsoft-Sentinel](https://github.com/karimzaki/Microsoft-Sentinel/blob/main/analytics-rules/README.md) |
| Incident response | SE:12 | Secure | IR | A.5.24, A.5.26 | [isoc](https://github.com/karimzaki/isoc/blob/main/README.md) |

## Score

| Score | Meaning |
|---|---|
| 0 | Not in place |
| 1 | Configured for some, no evidence |
| 2 | Configured for all in scope |
| 3 | Measured, with an owner and a regular review |
| 4 | Tested by an exercise or an attack simulation |

The target is 3 for most controls and 4 for the ones that stop ransomware and account takeover.

**Limits:** these mappings show relationship, not compliance. An auditor decides conformity. Check national and industry rules that apply to you.

## References

- [WAF security checklist](https://learn.microsoft.com/azure/well-architected/security/checklist)
- [Benchmark v2 domains](https://learn.microsoft.com/security/benchmark/azure/overview)

[Repository home](../README.md)
