# Who Can Access Your Cloud? Understanding Identity, Data Plane and Control Plane (WAF SE:05)

*Security Architecture Series — Identity and Zero Trust | Part 1*

An application needs to read a secret from Azure Key Vault. Should it also be allowed to change the vault configuration? This is where identity architecture becomes more important than simply enabling MFA.

## Why SE:05 matters

Microsoft's Azure Well-Architected Framework recommendation SE:05 asks us to implement strict, conditional and auditable identity and access management for people and workloads. Identity is the primary security perimeter, including the connections between internal components. We need to identify who is accessing what, what action they need, and how we prove that access is appropriate.

## Data plane vs control plane

The data plane handles use of a service's data: reading a blob, retrieving a Key Vault secret, or writing records to a database. The control plane handles resource management: creating a storage account, changing resource settings, or deleting a vault. A user or application can require one plane without needing the other. Permissions must be evaluated separately; some service-specific management operations can also expose data, so review exact role actions and dataActions.

## Follow the identity flow

Outside-in: a human signs in to the application using Microsoft Entra ID and receives an application authorization decision. Inside-out: the application uses its managed identity or federated workload identity to obtain tokens for downstream services. Each destination separately enforces its permissions. An operator uses a separate, tightly scoped management path to administer Azure resources.

## A practical example

Consider a reporting portal hosted in Azure App Service. Employees sign in through Microsoft Entra ID using OpenID Connect. The application uses a managed identity with only the required data-plane role on its storage account and permission to read a specific Key Vault secret. Its runtime identity has no Contributor or Owner assignment on the subscription. Deployment automation uses a separate identity with narrowly scoped control-plane permissions. Administrators activate privileged roles only when required. This separation limits damage if the application is compromised.

## How I would implement and validate

1. Inventory human, service, workload and emergency identities, including inside-out and outside-in flows.
2. Identify required operations and classify them as data plane, control plane or both.
3. Use Microsoft Entra ID, managed identities where supported, built-in least-privilege Azure RBAC roles and narrow scopes.
4. Apply appropriate Conditional Access to human sign-ins; use PIM for eligible privileged roles and protect emergency access.
5. Remove unnecessary secrets; where unavoidable, store and rotate them securely.
6. Test allowed and denied actions for each identity and collect Entra sign-in logs, Azure Activity Logs and supported resource data-plane logs. Do not assume Activity Logs capture every data-plane operation.
7. Review assignments, identity lifecycle, exceptions and evidence regularly.

## What this means for Zero Trust

Verify explicitly: authenticate each caller and evaluate appropriate context. Use least privilege: separate application data access from resource administration. Assume breach: limit privilege scope and duration, isolate components, and make access auditable. SE:05 is an architecture recommendation, not a single product configuration.

## Microsoft reference

https://learn.microsoft.com/en-us/azure/well-architected/security/identity-access

### Architecture at a glance

```mermaid
flowchart LR
 U[Employee] -->|Sign in| E[Microsoft Entra ID]
 U -->|Application access| A[Azure App Service]
 A -->|Managed identity token| E
 A -->|Data plane: read data| S[Azure Storage]
 A -->|Data plane: get secret| K[Azure Key Vault]
 O[Operator / Deployment] -->|PIM and scoped RBAC| M[Azure Resource Manager]
 M -->|Control plane: configure resources| S
 M -->|Control plane: configure resources| K
```

*Conceptual diagram. Authentication, authorization and token enforcement depend on each service's implementation.*

**Previous series:** [CAF](https://profadmins.com/2026/12/31/understanding-microsoft-caf-cloud-adoption-framework/) · [WAF](https://profadmins.com/2026/12/31/understanding-microsoft-well-architected-framework-waf/) · [MCSB](https://profadmins.com/2026/12/31/understanding-microsoft-cloud-security-benchmark-mcsb/)
