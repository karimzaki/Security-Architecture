# Azure AI Document Intelligence in Foundry Tools | ID extraction with Power Automate

Reference design for a fixed ID layout. Use synthetic samples only.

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

**Management/control plane**: Azure Resource Manager (ARM) creates/configures resources, assigns RBAC and controls networking; logs generally in AzureActivity. **Data plane**: invoking OCR analysis, accessing blob contents and reading Key Vault secrets; logs require service diagnostics. A management role can sometimes indirectly expose data (for example by listing keys), so audit exact `Actions`, `DataActions` and key-based access.

## How do we build the custom template?

1. Create a Document Intelligence resource for development. In the Azure portal, open Identity, enable System assigned and save. Create a Storage Account with anonymous blob access disabled and a private container named `id-training`. Keep production uploads outside this account.
2. Under Access control (IAM), grant the Document Intelligence managed identity Storage Blob Data Reader for training reads. For Studio with network-restricted storage, follow Microsoft’s additional Storage Blob Data Contributor and network configuration requirements. Test the Studio client and service paths separately. RBAC alone cannot open a firewall.
3. Give the model developer Cognitive Services User on the development Document Intelligence resource and Storage Blob Data Contributor on the training container for labeling. Provide Reader access for required resource discovery. Review inherited permissions, including the ability to list keys. Keep developers out of production by default.
4. Upload at least five synthetic examples of the same layout with different dates. In Document Intelligence Studio, open Custom extraction model → Create project. Choose the subscription, resource group and Document Intelligence resource. Under training data source, select the Storage Account, container and folder. Review and create the project.
5. Label `ExpiryDate` consistently. Choose Train → Template, assign a versioned model ID such as `id-expiry-v1` and test on unseen samples. Include a blurred date and a different layout. Route missing, ambiguous or low-confidence values for authorized review. Set the threshold using validation results.
6. Use a controlled release identity to copy the approved model to the production Document Intelligence resource. Verify the destination model ID and endpoint with a synthetic document. Keep the previous model ID for rollback.

## Which identity needs the secret?

1. In the production Document Intelligence resource, open Keys and Endpoint. Record the endpoint and approved model ID as configuration. Have the authorized custodian put Key 1 directly into a dedicated Azure Key Vault under Secrets → Generate/Import → `ocr-api-key`. Keep local authentication enabled for this key-based design.
2. Enable the Azure Function’s system-assigned managed identity. Grant it Key Vault Secrets User in the dedicated vault. The Document Intelligence identity reads training blobs. The Function identity reads the secret. These are separate role assignments.
3. In Power Automate, use the Power Apps (V2) trigger with a file input. Restrict run-only access, validate the file and use a delegated Entra-authenticated connector to call the Function. Require the caller’s token, check issuer, audience, scope and user authorization, and reject unapproved files before OCR. Protect sensitive inputs and outputs throughout the flow.
4. The Function reads the current secret version and sends the validated bytes to the fixed Document Intelligence endpoint. Set `Ocp-Apim-Subscription-Key` in memory. Send `POST {endpoint}/documentintelligence/documentModels/{modelId}:analyze?api-version=2024-11-30`. On HTTP 202, validate the Operation-Location host against that endpoint before polling it with the same authentication. Bound retries and handle failed operations.
5. On success, validate the requested field, save only the approved value in the restricted business record and return a status and opaque reference to Power Automate. Exclude headers, document bytes, OCR text and service responses from telemetry. Apply an approved deletion schedule to all retained copies.

A resource key can authorize more than one model. Restrict the Function to approved operations and model IDs, isolate the production resource and protect deployment rights. Anyone who can change Function code could misuse its identity. Where Entra authentication is supported end to end, migrate to it and disable local authentication after testing.

## What if Power Automate calls Document Intelligence directly?

This is a separate design. Use the Azure Key Vault connector’s Get secret action with a dedicated connection authorized as Key Vault Secrets User on an isolated vault. Pass its value directly to the HTTP header for both analyze and polling. Secure the secret output and every consuming action’s inputs and outputs. Restrict editors, connector destinations and connection sharing. Verify licensing and network reachability. A flow editor could redirect the value even when run history is masked. That is why I chose the Function for this project.

## How do we rotate without breaking the flow?

Publish Key 2 as a new version of the same secret. Refresh the Function cache, test analysis and polling with synthetic data, and confirm all callers have switched before regenerating Key 1. If the test fails, restore the still-valid previous value as a new version. Alternate keys on the next rotation. Changing a vault version alone does not revoke a service key.

## Access matrix — Identify principals and separate duties
| Principal | Purpose | Access | Must not have |
|---|---|---|---|
| End user (Entra group SG-IDOCR-Users) | Submit their own approved documents | Power App/SharePoint site or library upload only | Azure subscription RBAC, Key Vault, OCR keys |
| Flow owner/service account | Operate cloud flow and connection | Power Platform environment and approved backend invocation | Key Vault secrets, Azure Owner |
| Azure Function system-assigned managed identity | Read the Document Intelligence API key | Key Vault Secrets User on isolated vault | Subscription Contributor/Owner, model training |
| Document Intelligence managed identity | Read training samples | Storage Blob Data Reader, plus Contributor for restricted Studio scenario | Production uploads and secrets |
| OCR model developer | Train and test custom models | Scoped Document Intelligence model-build permissions and training storage | Production secret read, production RBAC administration |
| Azure platform operator | Deploy/configure resources | PIM-eligible scoped Contributor where needed | Standing Owner; production ID content |
| RBAC/security administrator | Approve and assign privileged access | PIM-eligible User Access Administrator / RBAC Administrator as approved | Routine document processing |
| SOC analyst | Investigate alerts | Sentinel Reader/Responder as applicable | ID document access or Key Vault secret values |

**Important:** Azure AI Document Intelligence built-in role capabilities vary by operation, SDK and service. Check the documented `Cognitive Services User` and `Cognitive Services Contributor` permissions, and test model-build and analyze calls with a non-production identity before finalizing assignments. A resource management role is not proof of least-privilege inference.

## Infrastructure and vault controls

Use separate environments and an RBAC-enabled vault with soft delete, purge protection and audit diagnostics. Activate Key Vault Secrets Officer only for approved custodians. Use Function VNet integration, private DNS and private endpoints where supported. Verify each connector path before blocking public access. Restrict deployment and key listing privileges through PIM.

## Conditional Access
1. Entra admin center → Protection → Conditional Access → New policy. Target `SG-IDOCR-Users`, select the relevant Power Apps/SharePoint cloud apps (or All resources when appropriate); require MFA/authentication strength and, for managed employee devices, compliant device. Start in report-only, evaluate sign-in logs, then enable.
2. For developers and admins, require phishing-resistant MFA for privileged roles, compliant/approved admin devices and PIM activation. Review break-glass exclusions and service impact.
3. CA applies to supported **Entra sign-ins/token issuance**, not automatically to every Azure Function HTTP request, managed identity token or service API key. Enforce backend authorization and network controls independently.
4. Power Platform: use environment security groups, least-privilege maker roles, approved connection references, data policies to restrict connectors, and secure inputs/outputs for sensitive actions. Test run-history visibility, export and ownership.

## RBAC portal implementation and negative tests
- Azure portal → resource → Access control (IAM) → Check access → Add role assignment → select principal and least-privilege role at the smallest resource scope.
- Use resource-level assignments for Function identity; avoid inherited subscription permissions.
- For model training, separate non-production model development and production deployment approvals.
- Validate as **user**: upload allowed, direct Key Vault and OCR access denied.
- Validate as **runtime identity**: vault read allowed, Azure role assignment denied. Test that the API rejects arbitrary model IDs and training operations.
- Validate as **developer**: model build only in authorized environment, production secret read denied.
- Validate as **administrator**: management change requires approved privilege and produces AzureActivity evidence.

## Sentinel evidence and alert coverage
- Configure diagnostic settings for Key Vault, Storage and Document Intelligence supported categories; send to Log Analytics.
- Collect AzureActivity, Entra SigninLogs/AuditLogs and sanitized application events. Table names vary by diagnostic destination and connector.
- Deploy and tune [queries.kql](sentinel/queries.kql) for denied secret reads, unusual secret access, control-plane changes and role assignments.
- Validate that each alert generates the intended incident, owner, severity, entity mapping and playbook. Do not ingest ID images, extracted IDs or OCR request bodies.

## Framework mapping

Apply WAF SE:05 at each handoff. In MCSB v1, map MFA and Conditional Access to IM-6 and IM-7, managed identities to IM-3, key isolation and rotation to IM-8, and investigation logs to LT-3. Keep the role assignment, denied test and redacted event as evidence.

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

- [Document Intelligence Studio](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/quickstarts/get-started-studio)
- [Custom template](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-template)
- [Storage and managed identity](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/authentication/managed-identities)
- [Analyze document](https://learn.microsoft.com/en-us/rest/api/aiservices/document-models/analyze-document-from-stream)
- [Key Vault connector](https://learn.microsoft.com/en-us/connectors/keyvault/)
- [MCSB identity controls](https://learn.microsoft.com/en-us/security/benchmark/azure/mcsb-identity-management)
