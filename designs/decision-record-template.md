# Decision record template

A decision record is one page that says what was decided and why. Two years later, a new engineer can read it and understand. Copy this template for your own decisions.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| WAF | Well-Architected Framework: how to judge the design of a system |

</details>

```markdown
# <NUMBER>: <DECISION_IN_ONE_SENTENCE>

- Status: proposed | accepted | replaced by <NUMBER>
- Date and owner:
- Review trigger:

## Context
What is true today? What must not break?

## Options
| Option | For | Against | Cost | Risk left |

## Decision
We will ... because ...

## WAF tradeoffs
Reliability | Security | Cost Optimization | Operational Excellence | Performance Efficiency

## Test
One normal case, one attack case, one failure case.

## Way back
Trigger, steps, owner, time limit.
```

Keep a replaced record. The old reason is part of the evidence. See the [remote access decision](remote-access-for-unmanaged-devices.md) for a full example.

[Repository home](../README.md)
