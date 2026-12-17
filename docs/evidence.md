# What the evidence shows

[Back to the overview](../README.md)

Artalex produces evidence for change reviews and audits. It is technical evidence for your security officer and auditor to examine, not an audit, a certification or a compliance label.

## Per change

The evidence report answers the questions an auditor asks about a change:

- Who asked for what, on whose behalf, and why.
- Which rule decided, and which version of the rules was in force.
- Who approved, and that the approver was not the requester or the owner.
- What ran, with which single-use credential, and when that credential was consumed. The credential itself is never shown.
- Whether the target reached the expected state afterwards.

## The audit log

Every decision, approval and result is appended to a hash-chained log. Each entry commits to the one before it, so a change in the middle of the chain breaks verification.

```mermaid
flowchart LR
    E1["Entry 1"] --> E2["Entry 2"] --> E3["Entry 3"] --> E4["Entry n"]
    E3 -.->|signed checkpoint| C["Checkpoint<br/>kept elsewhere"]
    E4 -.->|witness record| W["Witness<br/>append-only store"]
```

A chain alone cannot stop someone with full write access from rewriting everything. That is why Artalex adds two external anchors:

- **Signed checkpoints** of the chain head, with the signing key held by someone other than the gate, for example the security or audit team.
- **A witness**, an append-only file or syslog collector outside the gate, that receives a fingerprint of every lifecycle step.

With both configured, edits, truncation and replacement of the log become detectable up to the latest anchor. Entries written after that anchor are protected only once the next checkpoint or witness record exists.

## The report says what it checked

The report states plainly which checks passed. A healthy log without checkpoints is labelled as internally consistent only. If verification fails, the report says **Integrity violated** and no change outcome is presented as established.

## Mapping to controls

A draft mapping links the evidence to § 30 BSIG (NIS2 implementation in Germany), ISO/IEC 27001:2022 Annex A, BSI IT-Grundschutz and ITIL 4. It is a starting point to validate with your auditor, not an audited result.

## Personal data

The log needs to say who did what, which makes it personal data. Artalex keeps identities and free text apart from the chain where configured, uses keyed pseudonyms on the chain, and is designed so that expired personal data can be deleted without breaking verification. Deletion in production is still switched off until it is qualified. It ships no built-in retention periods and makes no legal-compliance claim; deployments still need their own data protection assessment and, in Germany, the works council.
