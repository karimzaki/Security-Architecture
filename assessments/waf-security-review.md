# Workload review in twelve questions

Microsoft publishes a security checklist with twelve points for any application or system. I turned each point into a simple question. Ask them in a 90-minute meeting with the people who own and run the system.

<details>
<summary><b>Words used on this page</b></summary>

| Word | Meaning |
|---|---|
| WAF | Well-Architected Framework: how to judge the design of a system |

</details>

The codes come from the Microsoft WAF security checklist. The questions are mine, for a 90-minute workshop.

| Code | Question | Answer | Evidence | Owner |
|---|---|---|---|---|
| SE:01 | Is there a written baseline, and when was drift last measured? | | | |
| SE:02 | Is security part of design and code review? | | | |
| SE:03 | Is every data store classified by its owner? | | | |
| SE:04 | If one account or server falls, what stops the next step? | | | |
| SE:05 | Which identity could change everything, and how is it activated? | | | |
| SE:06 | Which flows are open that nobody can explain? | | | |
| SE:07 | Where is data readable without a key? | | | |
| SE:08 | What is installed or exposed but not needed? | | | |
| SE:09 | Where are secrets, and when were they last rotated? | | | |
| SE:10 | Which attack on this workload would we *not* see? | | | |
| SE:11 | When was a control last tested by trying to break it? | | | |
| SE:12 | Who decides at 2 a.m., and have they practiced? | | | |

## Run the session

1. Invite the workload owner, an engineer, an operator and one person who uses it.
2. Draw identities, data and flows in ten minutes.
3. Ask the twelve questions. Write "unknown" when nobody knows. It is the most useful answer.
4. Choose three actions, not thirty.
5. Check each action against the other four pillars before approval.

Then record results in the [control matrix](control-matrix.md).

## References

- [WAF security checklist](https://learn.microsoft.com/azure/well-architected/security/checklist)
- [Well-Architected Review](https://learn.microsoft.com/assessments/azure-architecture-review/)

[Repository home](../README.md)
