# Implementation guide — identities, RBAC, Key Vault and Conditional Access

> Reference configuration, not evidence of deployment. Replace all names and IDs. Validate feature availability, connector authentication, licensing and networking in your tenant.

## Simple project flow

```mermaid
flowchart TD
 U[Authorized employee] -->|Entra sign-in + CA| P[Power Apps / SharePoint upload]
 P --> F[Power Automate - secured flow]
 F -->|Entra protected API connection| A[Azure Function]
 A -->|Managed identity + data-plane RBAC| D[Azure AI Document Intelligence OCR]
 A -->|Managed identity - only if needed| K[Azure Key Vault secret]
 A -->|Scoped data-plane RBAC| S[Private Blob Storage]
 A -->|Redacted telemetry| L[Log Analytics / Sentinel]
 O[Privileged admin via PIM] -->|Azure Resource Manager control plane| R[Manage resources, RBAC and network]
 DEV[Model developer] -->|Scoped model build permissions| D
```

**Management/control plane**: Azure Resource Manager (ARM) creates/configures resources, assigns RBAC and controls networking; logs generally in AzureActivity. **Data plane**: invoking OCR analysis, accessing blob contents and reading Key Vault secrets; logs require service diagnostics. A management role can sometimes indirectly expose data (for example by listing keys), so audit exact `Actions`, `DataActions` and key-based access.

## Step 1 — Identify principals and separate duties
| Principal | Purpose | Access | Must not have |
|---|---|---|---|
| End user (Entra group SG-IDOCR-Users) | Submit their own approved documents | Power App/SharePoint site or library upload only | Azure subscription RBAC, Key Vault, OCR keys |
| Flow owner/service account | Operate cloud flow and connection | Power Platform environment and approved backend invocation | Key Vault secrets, Azure Owner |
| Azure Function system-assigned managed identity | OCR inference, blob operations, optional secret read | Narrow resource/data-plane role assignments | Subscription Contributor/Owner, model training |
| OCR model developer | Train and test custom models | Scoped Document Intelligence model-build permissions and training storage | Production secret read, production RBAC administration |
| Azure platform operator | Deploy/configure resources | PIM-eligible scoped Contributor where needed | Standing Owner; production ID content |
| RBAC/security administrator | Approve and assign privileged access | PIM-eligible User Access Administrator / RBAC Administrator as approved | Routine document processing |
| SOC analyst | Investigate alerts | Sentinel Reader/Responder as applicable | ID document access or Key Vault secret values |

**Important:** Azure AI Document Intelligence built-in role capabilities vary by operation, SDK and service. Check the documented `Cognitive Services User` and `Cognitive Services Contributor` permissions, and test model-build and analyze calls with a non-production identity before finalizing assignments. A resource management role is not proof of least-privilege inference.

## Step 2 — Create and secure resources
1. Create separate resource groups for dev/test/prod; provision Azure AI Document Intelligence, Storage, Key Vault, Function and Log Analytics in approved regions.
2. Configure VNet integration for Function, private endpoints/private DNS for supported Azure resources, deny public access where connectivity has been proven. Power Automate is SaaS: do not assume it can directly access private endpoints; use a documented integration boundary.
3. Enable Function system-assigned managed identity; capture its principal object ID. Separate deployment identity and runtime identity.
4. Restrict storage to the minimum containers; prefer `Storage Blob Data Contributor` only where runtime must upload/delete and `Storage Blob Data Reader` where read-only. Storage account `Contributor` is not a substitute for data-plane RBAC.
5. Prefer Microsoft Entra token authentication for Document Intelligence, with correct resource audience and endpoint; disable local/key authentication only after compatibility testing.
6. Configure application-level authorization: verify caller, object ID, audience, allowed operation, file type/size, upload count and correlation ID. Do not trust an identity string in request body.

## Step 3 — Key Vault secret-sharing pattern (only if an API key is unavoidable)
**Recommended:** no shared secret in Power Automate. Use an Entra-protected backend and managed identity for OCR. If the service integration still needs a key, the Function retrieves it from Key Vault, never the flow or employee.

1. Create Key Vault with **Azure RBAC permission model**, soft-delete, purge protection and diagnostic logs.
2. Store the key as a versioned secret, e.g. `ocr-api-key`. Never place its value in GitHub, Power Automate parameters, application settings or screenshots.
3. Azure portal → Key Vault → **Access control (IAM)** → Add role assignment → `Key Vault Secrets User` → select **Function managed identity** → scope to the particular secret if operationally appropriate; otherwise vault scope with strict isolation. This role reads secret values; `Key Vault Reader` reads metadata only.
4. Developers receive no production secret-read role. Use separate dev vault and synthetic data. Administrators managing RBAC use PIM-eligible `Key Vault Data Access Administrator` or an approved scoped RBAC role; `Key Vault Secrets Officer` can manage secrets and is not appropriate for ordinary users.
5. Backend uses Azure Identity `DefaultAzureCredential` / managed identity and Key Vault Secrets SDK, retrieves secret server-side, caches briefly where safe, and redacts error telemetry. Prefer the explicitly selected managed identity in production.
6. Rotate compromised/expiring keys using a documented runbook; alert on secret retrieval anomalies and expiry. Audit secret reads; avoid broad `list` permissions.
7. **Do not share a Key Vault secret URL as authorization**: a secret URI identifies a secret but the caller still needs Entra authentication and RBAC. Never share the secret value.

## Step 4 — Conditional Access
1. Entra admin center → Protection → Conditional Access → New policy. Target `SG-IDOCR-Users`, select the relevant Power Apps/SharePoint cloud apps (or All resources when appropriate); require MFA/authentication strength and, for managed employee devices, compliant device. Start in report-only, evaluate sign-in logs, then enable.
2. For developers and admins, require phishing-resistant MFA for privileged roles, compliant/approved admin devices and PIM activation. Review break-glass exclusions and service impact.
3. CA applies to supported **Entra sign-ins/token issuance**, not automatically to every Azure Function HTTP request, managed identity token or service API key. Enforce backend authorization and network controls independently.
4. Power Platform: use environment security groups, least-privilege maker roles, approved connection references, data policies to restrict connectors, and secure inputs/outputs for sensitive actions. Test run-history visibility, export and ownership.

## Step 5 — RBAC portal implementation and negative tests
- Azure portal → resource → Access control (IAM) → Check access → Add role assignment → select principal and least-privilege role at the smallest resource scope.
- Use resource-level assignments for Function identity; avoid inherited subscription permissions.
- For model training, separate non-production model development and production deployment approvals.
- Validate as **user**: upload allowed, direct Key Vault and OCR access denied.
- Validate as **runtime identity**: analyze allowed, secret read only if needed, resource delete/RBAC assignment/model training denied.
- Validate as **developer**: model build only in authorized environment, production secret read denied.
- Validate as **administrator**: management change requires approved privilege and produces AzureActivity evidence.

## Step 6 — Sentinel evidence and alert coverage
- Configure diagnostic settings for Key Vault, Storage and Document Intelligence supported categories; send to Log Analytics.
- Collect AzureActivity, Entra SigninLogs/AuditLogs and sanitized application events. Table names vary by diagnostic destination and connector.
- Deploy and tune [queries.kql](sentinel/queries.kql) for denied secret reads, unusual secret access, control-plane changes and role assignments.
- Validate that each alert generates the intended incident, owner, severity, entity mapping and playbook. Do not ingest ID images, extracted IDs or OCR request bodies.

## Framework mapping
| Decision | WAF | MCSB | Other alignment |
|---|---|---|---|
| User CA + authorization | SE:05 | IM, PA | Zero Trust verify explicitly; SOC 2 CC6 |
| Managed identity + least privilege | SE:05 | IM, PA | ISO 27001:2022 A.5.15/A.8.2 |
| Secret isolation and rotation | SE:05 | DP, PA | ISO A.8.24; SOC 2 CC6 |
| Data classification and retention | Security / SE:05 | DP | ISO A.5.12/A.8.10; privacy review |
| Diagnostic monitoring and response | Security | LT, IR | SOC 2 CC7; ISO A.8.15/A.8.16 |
| Change approval and environment separation | Security | GS, PA | CAF Govern; SOC 2 CC8 |

Mapping is illustrative; confirm exact controls and evidence requirements with auditors.

## Microsoft documentation
- [WAF SE:05](https://learn.microsoft.com/en-us/azure/well-architected/security/identity-access)
- [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Key Vault Azure RBAC](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
- [Managed identity for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
- [Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [Power Platform data policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention)
