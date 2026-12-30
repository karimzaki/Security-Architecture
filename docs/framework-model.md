# One model from five frameworks

Microsoft and ISO publish several security frameworks, and they seem to overlap. In my work each one answers a different question. CAF: who does what, and in which order? WAF: is this design good, and what does it cost us? Zero Trust: what should we never assume? MCSB: which control should exist? ISO 27001: can we prove it? This page shows how I use them together.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| Conditional Access | Rules in Entra ID that decide who can sign in, from where and with what proof |
| KQL | Kusto Query Language: used to search logs in Sentinel and Defender |
| WAF | Well-Architected Framework: how to judge the design of a system |
| CAF | Cloud Adoption Framework: how to plan and run cloud adoption |
| MCSB | Microsoft cloud security benchmark: a list of recommended controls |

</details>

<img src="../visuals/12-frameworks.png" alt="Five frameworks and five questions" width="560">

## The model

```mermaid
flowchart TB
  A["CAF: how does the organization adopt and run this?"] --> B["Zero Trust: what do we assume and verify?"]
  B --> C["WAF: is this workload designed well?"]
  C --> D["MCSB: which control must exist?"]
  D --> E["Product configuration and KQL evidence"]
  E --> F["ISO 27001 / audit: can we prove it?"]
  F --> A
```

| Question | Framework | Output I expect |
|---|---|---|
| Who owns it and when? | Cloud Adoption Framework (CAF) | Roles, plan, governance, operations |
| What do we trust? | Zero Trust | Verify explicitly, least privilege, assume breach |
| Is the design sound? | Well-Architected Framework (WAF) | Tradeoffs across five pillars |
| Which control? | Microsoft cloud security benchmark (MCSB) | Control domain and recommendation |
| Can we prove it? | ISO/IEC 27001, internal audit | Evidence with date and owner |

## CAF, used for security work

CAF is written for Azure. I use its foundation areas as a delivery structure for Microsoft 365 and hybrid security too. That extension is my practice, not a Microsoft statement.

| CAF area | Security question | Example in this suite |
|---|---|---|
| Strategy | Which business risk are we reducing? | [Remote access decision](../designs/remote-access-for-unmanaged-devices.md) |
| Plan | In what order, with whom? | [Zero Trust roadmap](../zero-trust/README.md) |
| Ready | Are identity, logging and recovery in place? | [Emergency access](https://github.com/karimzaki/Microsoft-Entra-ID/blob/main/privileged-access/README.md) |
| Adopt | How do we move without new risk? | [Exchange migrations](https://github.com/karimzaki/exchangeonline/blob/main/migration/README.md) |
| Govern | Who may make an exception? | [Exception process](../sops/change-and-exception.md) |
| Secure | How do we modernize posture and respond? | All technical repositories |
| Manage | Is it still working today? | [Sentinel health queries](https://github.com/karimzaki/Microsoft-Sentinel/blob/main/hunting-queries/README.md) |

## WAF: every security control has a price

| Pillar | Question before approval | Example tradeoff |
|---|---|---|
| Reliability | Can this control lock us out? | Conditional Access needs emergency accounts |
| Security | Which attack does it stop? | Device code flow block |
| Cost Optimization | Is this signal worth its ingestion? | Filter a noisy event, or pay for all of it |
| Operational Excellence | Who runs it on a holiday? | Rule owner and review date |
| Performance Efficiency | Does it slow people or systems? | Session proxy and scanning |

## Rule for this suite

A guide is not finished until it states the problem, the decision, the test, the way back and the framework mapping. A mapping shows alignment. It is not a certification or an audit result.

MCSB version 2 is in preview, so I map to control domains, not to numbered controls that may change.

## References

- [Cloud Adoption Framework](https://learn.microsoft.com/azure/cloud-adoption-framework/overview)
- [CAF Secure](https://learn.microsoft.com/azure/cloud-adoption-framework/secure/overview)
- [Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/what-is-well-architected-framework)
- [WAF security checklist](https://learn.microsoft.com/azure/well-architected/security/checklist)
- [Zero Trust adoption framework](https://learn.microsoft.com/security/zero-trust/adopt/zero-trust-adoption-overview)
- [Microsoft cloud security benchmark v2](https://learn.microsoft.com/security/benchmark/azure/overview)

[Repository home](../README.md)
