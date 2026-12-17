# How Artalex works

[Back to the overview](../README.md)

## Where it sits

Artalex is a gate on the path between an AI agent and the systems the agent operates. The agent talks to Artalex as if it were the target. Artalex decides, asks for approval when needed, runs the action through a separate executor and records everything.

```mermaid
flowchart LR
    Agent["AI agent"] -->|tool call| Gate["Artalex gate"]
    Human["Approver"] -->|console or ITSM| Gate
    Gate -->|single-use credential| Executor["Executor<br/>(separate account)"]
    Executor --> Target["Target system<br/>e.g. meter data server"]
    Gate --> Log[("Hash-chained<br/>audit log")]
    Log --> Anchor["External checkpoints<br/>and witness"]
```

The executor runs under its own account. The agent never holds the credential that changes the target.

## The four decisions

Every tool call is matched against a set of change rules. The first rule that matches decides. If no rule matches, the call is denied.

| Decision | Meaning |
|---|---|
| **Allow** | Read-only calls run at once. They are still logged. |
| **Standard change** | A known, low-risk change. It is pre-approved inside its maintenance window and denied outside it. |
| **Normal change** | A change to production. It waits for an independent approver. |
| **Deny** | The call is blocked and the agent receives the reason, so a human can take over. |

Rules describe which tools, which targets and which time windows belong to which decision. They are written by the operations team, reviewed like any other change, and can be tested against a set of known-good and known-bad calls before they go live.

## A production change, step by step

The example from the [overview](../README.md#an-example): at 5 a.m., an AI agent at a municipal utility wants to restart the production server of its meter data platform.

```mermaid
sequenceDiagram
    autonumber
    participant Agent
    participant Gate as Artalex
    participant Approver
    participant Target
    Agent->>Gate: 5 a.m.: restart the meter data server
    Gate->>Gate: Rules say normal change, open a change record
    Gate-->>Agent: Pending, with a change ID
    Gate-->>Approver: Request with plan, rollback and test plan
    Approver->>Gate: The requester tries to approve
    Gate-->>Approver: Refused, separation of duties
    Approver->>Gate: An independent reviewer approves
    Agent->>Gate: Ask for the result of the change ID
    Gate->>Target: Run with a single-use credential
    Gate->>Target: Check the expected state
    Gate->>Gate: Record outcome and evidence
    Gate-->>Agent: Result, never the credential
```

Two properties matter here:

1. **The approval is bound to the change.** An approval for one change cannot be reused for another, and the credential is consumed when the action runs.
2. **Uncertain outcomes stop the line.** If Artalex cannot tell whether an action ran, the target is blocked for further writes until a human reconciles it.

## Emergencies

Real operations need a way around the process when production is on fire. Artalex treats break-glass access as a two-person decision with a time limit. Where the organisation turns it on, Artalex can capture what happens during the session and bring it back into the same change record for review afterwards. Late evidence is accepted, but it is marked as late.

## What Artalex does not replace

- Your ITSM tool. Artalex is designed to use the change records and approvals you already have there; the ServiceNow connection has not yet run against a live instance.
- Your identity provider. Approvers sign in through your existing single sign-on (OpenID Connect) with multi-factor authentication.
- Your judgement. Artalex enforces the rules you write; it does not decide what is safe.
