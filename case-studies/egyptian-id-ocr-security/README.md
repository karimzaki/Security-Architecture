# Secure Egyptian National ID OCR — Reference Security Architecture

**Project: Egyptian National ID OCR — Secure AI Document Processing**

**One project, multiple workstreams:** Azure AI Document Intelligence custom model, Power Apps/Power Automate upload workflow, Azure Function integration, Key Vault, Entra ID, RBAC, Conditional Access, network/data protection, Microsoft Sentinel and compliance mapping. All controls, scripts and articles below belong to this same Egyptian ID project.

**Case study | Azure AI Document Intelligence + Power Apps/Power Automate + Azure Key Vault + Microsoft Sentinel**

> Reference design, not a deployed production solution. Never upload real national ID images, credentials, or extracted PII to this public repository.

**Project documents:**
- [Architecture, technical steps, management/data planes, identities, RBAC, Key Vault, Conditional Access and diagram](IMPLEMENTATION.md)
- [Microsoft Sentinel KQL detections and alert candidates](sentinel/queries.kql)
- [Published WordPress project case study](https://profadmins.com/2026/12/31/secure-egyptian-id-ocr-azure-ai-waf-se05-mcsb-sentinel/)

**Implementation walkthrough:** [Technical implementation, RBAC, Key Vault, Conditional Access and flowchart](IMPLEMENTATION.md).

## The challenge
Employees upload Egyptian national ID images for approved verification. A custom Azure AI Document Intelligence extraction model identifies requested fields; the organization must secure identity, secrets, sensitive data, network access and monitoring.

## Trust boundaries and flow
1. Entra-authenticated employee → Power Apps/SharePoint controlled upload; enforce Conditional Access, authorized group, file type/size and malware scanning.
2. Power Automate invokes an Entra-protected Azure Function/Logic App with an approved connection identity; apply environment DLP policies and secure inputs/outputs. Do not expose a public anonymous HTTP trigger.
3. Backend uses **managed identity** to call Document Intelligence using Entra authentication where supported; use a narrowly scoped runtime identity. Custom model training/build and inference are separated.
4. If an API key is unavoidable, only the backend managed identity reads the secret from Key Vault via RBAC; never put keys in flows, URLs, code, or logs. Rotation and expiry alerting are mandatory.
5. Restrict Blob storage, Key Vault and Document Intelligence using private endpoints where supported; Function VNet integration and private DNS; validate actual Power Platform connector/network capabilities before claiming end-to-end private connectivity.
6. Return minimum required extracted fields to authorized storage. Mask national ID in logs and UI; apply defined retention, secure deletion and privacy review.
7. Send diagnostic logs and selected workload audit events to Log Analytics; deploy Sentinel rules only after confirming schemas and ingestion.

## Control matrix
| Control | Implementation / evidence | Framework alignment |
|---|---|---|
| Identity verification | Entra ID, CA, MFA, user group review | WAF SE:05; MCSB IM; Zero Trust |
| Workload authorization | Managed identity, RBAC scoped to resource, separate training role | WAF SE:05; MCSB PA/IM |
| Secrets | Key Vault RBAC, private endpoint, audit, rotation; avoid secrets by default | MCSB DP/PA |
| Data protection | Encryption, classification, minimal fields, retention and deletion | MCSB DP; privacy obligations |
| Network | Private endpoints, restricted public network, egress restrictions | MCSB NS |
| Application | File validation, malware scanning, throttling, input validation | MCSB PV; WAF Security |
| Logging | Key Vault and Azure activity logs; backend structured security events | MCSB LT |
| Response | Sentinel alerts, incident owner, playbooks and test evidence | MCSB IR/LT |
| Governance | Data owner, DPIA/privacy review, residency decision, periodic access reviews | CAF Govern; SOC 2 CC6/CC7; ISO 27001:2022 Annex A |

Framework mappings are **design interpretations**, not compliance certification. Verify licensing, supported authentication methods and connector limitations before deployment.

## Minimum security baseline
- Separate dev/test/prod and Azure resource groups; use IaC and approval gates.
- Restrict model training datasets to synthetic or properly authorized samples; review training data retention.
- Assign inference-only permissions to runtime; disable local auth where supported and tested.
- Use Key Vault soft delete and purge protection; enable audit logs; restrict secrets read access.
- Enable storage private access, short retention and lifecycle policies; do not store raw ID in flow run history.
- Enforce Power Platform DLP connector grouping and least-privilege connection ownership.
- Disable verbose PII logging and redact headers, payloads and OCR text in telemetry.
- Route Azure Activity, Key Vault audit and application security events to the intended workspace.
- Establish alert tuning, incident response, break-glass and evidence review.

## Sentinel analytics
See [sentinel/queries.kql](sentinel/queries.kql) for sample detections and deployment prerequisites. **KQL is illustrative; verify category names, ingestion and schema in your workspace before enabling alerts.**

## Suggested validation and acceptance
1. Unauthorized employee cannot upload or run flow.
2. Flow cannot retrieve Key Vault secrets directly.
3. Runtime identity cannot build models, enumerate unrelated resources or read unrelated secrets.
4. Denied Key Vault read and unauthorized RBAC change create auditable events.
5. No ID image or national ID number appears in Flow run history, Function logs, Sentinel or App Insights.
6. Storage retention and deletion tests pass; incident response and key rotation are exercised.

## Official references
- [WAF SE:05 Identity and access management](https://learn.microsoft.com/en-us/azure/well-architected/security/identity-access)
- [Microsoft Cloud Security Benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/overview)
- [Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/)
- [Azure Key Vault security](https://learn.microsoft.com/en-us/azure/key-vault/general/security-features)
- [Microsoft Sentinel scheduled analytics rules](https://learn.microsoft.com/en-us/azure/sentinel/detect-threats-custom)
- [Power Platform data policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention)
