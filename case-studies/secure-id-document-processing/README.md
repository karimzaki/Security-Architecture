# Who Needs the Key? Securing Azure AI Document Intelligence in Microsoft Foundry with Power Automate and Key Vault

If the developer trained the model yesterday, why should they still have access to the IDs uploaded today?

Let’s take a practical example. A user uploads an ID through Power Apps. The business needs the expiry date. The developer asks for access to the Storage Account and the key to connect Power Automate. Before assigning any role, I would ask two questions. Which container? And which key?

We are using Azure AI Document Intelligence in Microsoft Foundry Tools. OCR reads the text. A custom template learns where the expiry date appears on a consistent layout. Reading that date does not prove that the ID is genuine.

The Storage Account holds the training samples and labels in Azure Blob Storage. The secret in this example is the Document Intelligence API key. The flow has no reason to use a Storage Account access key.

This anonymized reference project uses Power Automate to call an Entra-protected Azure Function. Its managed identity retrieves the Document Intelligence API key from Key Vault. Users receive a status and reference.

- [Studio setup, permissions, Power Automate, API calls and rotation](IMPLEMENTATION.md)
- [Microsoft Sentinel queries and alert settings](sentinel/queries.kql)
- [Read the case study on ProfAdmins](https://profadmins.com/2026/12/31/secure-id-document-processing-azure-ai-waf-se05-mcsb-sentinel/)

## Two paths to Document Intelligence

```mermaid
flowchart TD
 subgraph Training
 D[Model developer] -->|Label samples| B[Training Blob container]
 B -->|Managed identity read| T[Document Intelligence Studio]
 T -->|Train and test| M[Custom template]
 end
 subgraph Production
 U[Power Apps upload] --> F[Power Automate]
 F -->|Entra token| A[Azure Function]
 K[Key Vault] -->|API key via managed identity| A
 A -->|Analyze and poll| I[Document Intelligence]
 I --> V{Date validated?}
 V -->|Yes| R[Restricted record]
 V -->|No| H[Authorized review]
 end
 M -->|Approved model copy| I
 A -.->|Redacted events| S[Microsoft Sentinel]
```

Apply WAF SE:05 at each handoff. In MCSB v1, map MFA and Conditional Access to IM-6 and IM-7, managed identities to IM-3, key isolation and rotation to IM-8, and investigation logs to LT-3. Keep the role assignment, denied test and redacted event as evidence.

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
- Allow only analysis and polling in Function code. Keep key authentication enabled until migration to Entra is complete.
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
3. The Function rejects user-selected models and build requests. Its identity cannot read unrelated secrets. Test key privileges separately.
4. Denied Key Vault read and unauthorized RBAC change create auditable events.
5. No ID image or ID number appears in Flow run history, Function logs, Sentinel or App Insights.
6. Storage retention and deletion tests pass; incident response and key rotation are exercised.

## Official references
- [WAF SE:05 Identity and access management](https://learn.microsoft.com/en-us/azure/well-architected/security/identity-access)
- [Microsoft Cloud Security Benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/overview)
- [Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/)
- [Azure Key Vault security](https://learn.microsoft.com/en-us/azure/key-vault/general/security-features)
- [Microsoft Sentinel scheduled analytics rules](https://learn.microsoft.com/en-us/azure/sentinel/detect-threats-custom)
- [Power Platform data policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention)

- [Document Intelligence Studio](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/quickstarts/get-started-studio)
- [Custom template](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-template)
- [Storage and managed identity](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/authentication/managed-identities)
- [Analyze document](https://learn.microsoft.com/en-us/rest/api/aiservices/document-models/analyze-document-from-stream)
- [Key Vault connector](https://learn.microsoft.com/en-us/connectors/keyvault/)
- [MCSB identity controls](https://learn.microsoft.com/en-us/security/benchmark/azure/mcsb-identity-management)
