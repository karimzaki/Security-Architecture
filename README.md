# Security Architecture

Private Microsoft security engineering knowledge repository for reusable, sanitized resources.

## Repository structure

| Directory | Purpose |
|---|---|
| [zero-trust/](zero-trust/) | Zero Trust architecture and maturity assessments |
| [designs/](designs/) | Logical and technical architecture designs |
| [assessments/](assessments/) | Gap assessments and security roadmaps |
| [sops/](sops/) | Standard operating procedures and governance |

## Contribution and security standards

- Never commit credentials, secrets, personal data, customer names or live tenant identifiers.
- Use sanitized samples and document prerequisites, permissions, supported versions and expected results.
- Test changes in a non-production environment; document validation, exceptions and rollback where applicable.
- Review changes and verify product guidance against [Microsoft Learn](https://learn.microsoft.com/security/).
- Treat examples as draft until tested and approved for deployment.
