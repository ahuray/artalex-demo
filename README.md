<div align="center">

# Artalex

**AI agents get the same change process as your admins.**

A pre-execution gate for AI agents in regulated operations.

[How it works](docs/how-it-works.md) · [Evidence](docs/evidence.md) · [Deutsch](README.de.md)

</div>

---

## Why

In Germany, if you can't prove it, it didn't happen.

Restarting a production server in a regulated environment needs a change record and an independent approval. An AI agent's tool call has neither by default. A prompt such as "no changes without permission" is a wish, not a control. That gap is why operations teams in banks, insurers, hospitals and critical infrastructure hesitate to let agents touch production.

## An example

It is 5 a.m. at a municipal utility that supplies a large city with electricity and drinking water and falls under Germany's rules for critical infrastructure (KRITIS). The meter data platform has stopped processing readings, and the on-call admin is still asleep. An AI agent has found the cause and wants to restart the production application server.

Without a gate, the agent either has the keys and simply does it, with nothing that holds up in the next audit, or it has no access and the problem waits until morning. With Artalex, the restart becomes a normal change: a change record is opened, an independent approver confirms it from their phone, the agent's action runs with a single-use credential, the server's state is checked, and the whole sequence is in the evidence report. The utility and the scenario are made up for illustration.

## What Artalex does

Artalex sits between an AI agent and the systems it operates. Every tool call the agent makes passes through Artalex before anything runs.

- **Decide before execution.** Each call is matched against deterministic change rules. Anything the rules do not know is denied.
- **Keep the four-eyes principle.** Production changes wait for an independent human approval. The agent, and the person it acts for, cannot approve their own change.
- **Hand out credentials per action.** An approved change gets a single-use credential on the execution hop only. The agent never sees it.
- **Verify the result.** After the action, Artalex checks that the target is in the expected state.
- **Write evidence, not promises.** Every decision lands in a tamper-evident, hash-chained audit log, and an evidence report summarises it for change reviews and audits.

```mermaid
flowchart LR
    A["AI agent"] -->|tool call| G{"Artalex<br/>change gate"}
    G -->|read only| R["Allow and log"]
    G -->|low risk| S["Standard change<br/>pre-approved"]
    G -->|production| N["Normal change<br/>four-eyes approval"]
    G -->|dangerous or unknown| D["Deny with reason"]
    S --> C["Single-use credential"]
    N -->|approved| C
    R --> T["Target system"]
    C --> T
    T --> V["Verify result"]
    V --> E[("Audit log and<br/>evidence report")]
```

| Decision | Example | What happens |
|---|---|---|
| **Allow** | Read status or logs | Runs at once and is logged |
| **Standard change** | Restart a test instance inside its window | Change record, single-use credential, verification, no waiting |
| **Normal change** | Restart a production instance | Waits for an independent approver, then runs |
| **Deny** | Free-form shell on production | Blocked with the rule's reason; a human takes over |

More detail: [how it works](docs/how-it-works.md) and [what the evidence shows](docs/evidence.md).

## Who it is for

Operations and platform teams in regulated organisations in Germany, Austria and Switzerland that want to use AI agents for change work without giving up their change process: KRITIS operators, financial institutions under DORA, and organisations preparing for NIS2.

Artalex is built for agents that speak the Model Context Protocol (MCP), such as Claude Code, and for cloud agent platforms that call a remote MCP server. Approvals happen in its own console. A ServiceNow connection is tested against contract fixtures and a standalone lab emulator, not yet against a live ServiceNow instance.

## Design principles

- **Deny by default.** No rule, no execution.
- **Deterministic rules, no AI in the decision.** The gate does not ask a model whether a change is safe.
- **Separation of duties by identity, not by label.** Requester, owner and approver are checked as distinct people.
- **No standing keys for agents.** Remove direct credentials from the agent runtime; Artalex governs the calls routed through it.
- **Evidence with stated limits.** The log is tamper-evident; with external checkpoints and a witness configured, edits, truncation and replacement become detectable up to the latest anchor.
- **No scoring of people.** Artalex records what happened, not how well someone works.
- **Made for on-premises Linux.** Aimed at RHEL, SLES and Ubuntu LTS, including offline installation.

## What Artalex does not claim

- It does not make anyone "NIS2 compliant", "DORA compliant" or "AI Act compliant". It produces technical evidence for your auditor to examine. The control mapping is a draft and has not been audited.
- It only governs calls that go through it. An agent that keeps its own SSH or admin credentials can bypass any gate.
- Independent change approval is required by DORA (RTS 2024/1774, Art. 17(1)(b)) and named as an example control by FINMA. NIS2 and the AI Act do not mandate four-eyes approval as such.

## Status

Early stage. The gate, approval flow, audit log and evidence report work end to end in tests and in lab runs on Rocky Linux 9. Artalex is not yet qualified in a customer environment, and there are no production deployments yet.

## About this repository

This repository explains the goal and the core idea of Artalex. The source code, policy packs, tests and installer are proprietary and are kept in a private repository. Nothing here is meant to be copied into another project.

Started as a one-day prototype at the Cursor x Sandbox Hackathon in Stuttgart on 7 November 2026.

Interested in a pilot or a conversation? Reach out through the GitHub profile of [@ahuray](https://github.com/ahuray).

## License

All rights reserved. You may read this repository. Any other use needs written permission. See [LICENSE](LICENSE).
