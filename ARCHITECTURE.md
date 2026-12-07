# Architecture (public overview)

This note describes the lab at a capability and operating-principles level. It is not a deployment guide. Implementation, hardware, model names, hostnames, addresses, and internal identifiers are intentionally omitted.

This lab is run by an application architect with about 20 years in Korean enterprise systems, mostly payments, settlement and large-scale web platforms. For more background, see the [README](README.md).

## Context

The system is a small, self-hosted AI lab spread across several machines on a private network. A human operator sets policy and approves sensitive changes. A role-split agent team does the day-to-day operational work. Local inference sits behind a gateway that is allowed to refuse work. Logs and session closeouts are first-class outputs, not afterthoughts.

The design problem is the same one I have spent a long time on in enterprise systems: how to let work move quickly without pretending a component is healthy, without mixing experimental and production paths, and without letting an assistant silently change production.

## Logical view

```mermaid
flowchart TB
  subgraph People["People"]
    Human[Human operator]
    Approve[Approval gates]
  end

  subgraph Agents["Agent team"]
    Front[Front-door agent]
    Mon[Monitoring agent]
    Research[Scheduling and research agents]
  end

  subgraph Control["Control plane"]
    GW[AI gateway]
    Git[Git governance]
    Logs[LogCraft pipeline]
    Alert[Alerts]
    CB[Context Bridge]
  end

  subgraph Runtime["Runtime"]
    WS[Workstation]
    Infer[Private inference host]
  end

  Human --> Front
  Human --> Approve
  Mon -->|hands off issues| Front
  Research -.->|no production authority| Front
  Front --> GW
  Front --> Git
  Front --> Logs
  Front --> CB
  WS --> GW
  GW -->|admit or refuse| Infer
  Logs --> Alert
  Logs --> GW
  Git --> GW
  Approve -.->|destructive, production, or spend| Front
```

Dotted lines are authority limits, not missing wiring. Research and scheduling agents have no production role. Destructive changes, production promotions, and anything that spends money wait for a human.

## Design principles

1. **Fail closed.** If a model is not actually loaded, or a maintenance window is in effect, the gateway refuses the request. A false "healthy" response is treated as worse than a clean refusal.
2. **Isolate production from experiment.** New models are qualified in isolation. They do not share the production serving path until that qualification is done.
3. **Git is the source of truth** for machine inventory, serving profiles, and agent rules. A change is not "done" until it is recorded there.
4. **Read-only by default.** Agents do not touch secrets. They stop at an approval gate before a destructive or production change.
5. **Write down what was verified.** Every unit of work ends with a closeout: what changed, what was checked, what is still open, and what must not be inferred beyond the evidence.
6. **Separate collection from inference.** Log collection should continue when inference is temporarily unavailable. A failed refine or merge is an alert and a recovery problem, not a reason to drop the raw day.
7. **Recover a bounded unit of work.** A day of logs can be re-merged on its own. The aim of the redesign in progress is to retry a failed chunk without redoing work that already succeeded.

## Control-plane responsibilities

| Piece | Responsibility | What it deliberately does not do |
| --- | --- | --- |
| AI gateway | Authenticate, apply policy, resolve aliases, admit or refuse, relay, bound the queue | It does not claim a model is ready if it is not loaded. It does not own credential storage. |
| LogCraft | Collect and redact operational and agent logs, refine in chunks, merge a daily summary, alert on merge failure, recover a day | It does not become the system of record for secrets, and it does not train models from collected traces by default. |
| Git governance | Inventory, serving profiles, agent rules | It is not a place to store secrets or raw session content. |
| Context Bridge | Session closeouts, open human decisions, shared facts for the next agent | It is not a complete transcript dump and not an automatic source of truth for production state. |
| Agent team | Operate the above under the rules in the README | Monitoring and research agents do not change production. |

## Reliability and operations

The lab is personal, but it is run as a small production service rather than a pile of scripts:

- **Health is explicit.** Admission and readiness are separate from "the process is up".
- **Alerts are bounded.** Operational failures go to a central channel, with cooldowns so a tight loop does not become noise.
- **Recovery is a designed path.** A merge failure is raised, and that day can be recovered and re-merged without inventing a one-off procedure each time.
- **Change control is boring on purpose.** Governance changes are proposed, approved where required, committed, and closed out in writing.
- **Data rights stay conservative.** Collected traces are for operations and evaluation, not an implied training corpus. Credentials belong in a vault, not in logs or Git.

## What this overview is not

- Not a claim that every related experiment (mobile client, vault rollout, app builder, portal) is a production product.
- Not a network diagram, capacity plan, or model card.
- Not a customer SLA. If I were designing a customer-facing counterpart, the same principles would apply — fail closed, explicit routing, visible retention rules, and no silent fallback — but that would be a separate, qualified offering.

## Related public material

- [README.md](README.md) — background, walkthrough outline, and project status.
